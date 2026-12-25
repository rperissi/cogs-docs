# Building for the CoGS card: notes for coding assistants

Copy this file into your project as `AGENTS.md`, `CLAUDE.md`, or a rule in `.cursor/rules/`, next to the Technical Reference (https://a2cogs.com/docs/techref.md). Use the Technical Reference for register definitions and the command payloads.

CoGS is a slot card for the Apple II and Apple ///. A program talks to it through sixteen registers at `$C080 + slot*16` and a frame protocol over two FIFOs. The card supports Wi-Fi or Ethernet and handles TLS 1.2. TLS 1.3 isn't implemented.

## Native Apple ///

- Firmware 1.55 detects both machines. PING returns `01 37 05 FF` as the four payload bytes. Check major and minor for SOS support. Protocol v0.5 (`$05`) hasn't changed. CONFIG machine code 7 identifies native Apple /// mode. It has run on a physical Apple ///, a //e and a IIGS. The SOS printing tests used emulation.
- Update in an Apple II before moving an older card. From 1.31 or earlier, install 1.42 first. The Apple /// updater hides older releases. The HALT screen confirms staging only. Wait at least 15 seconds and until the LED stops flickering, then power off and back on. Turn both computers off before moving the card.
- The two hosts share D1. Force the menu to choose a compatible disk. Use Solid Apple with the [CoGS startup floppy](https://a2cogs.com/iii/#boot) in the internal drive on Apple's original ROM, Space with SOSHDBoot, or M on the Apple II. SOS uses `.PROFILE` and `.PB2` for the CoGS disks. `.D1` and `.D2` are floppies. For writable images use an `iii` folder under the Image Manager share.
- Select 1 MHz for slot I/O. Finish FIFO exchanges before SOS disk or clock calls. LOCALTIME with no payload returns six bytes. Send ASCII `3` (`$33`) for ten BCD bytes in PCLOCK order. Zero century means use the native clock. Preserve preferences beyond byte 14 (Technical Reference Chapter 4).
- [SOS text printing](https://a2cogs.com/iii/#printing) is in preview. The `.PRINTER` driver on the Writer and BASIC test disks checks PRN_STAT at OPEN. The catalog disks don't include it. The card's own test page doesn't exercise this driver.

## The frame

An ordinary command is `opcode, LEN_LO, LEN_HI, payload`, written one byte at a time to DATA (+0). Every reply and event comes back the same way. Command payloads are at most 2048 bytes. A `$91` DATA event payload is at most 1024 bytes; other replies have no cap (STREAM_READ can return 6 + 4096), so read the two length bytes first and discard what you cannot keep. Frames don't interleave. Drain large replies while they arrive. For printer data only, after checking PRN_STAT, send PRN_CH as `$76` and one byte without a length or reply.

Replies to network commands are deferred: the command is accepted at once, the reply arrives when the work is done, and events (`$91` DATA, `$93` ERROR, `$95` HTTP_DONE, link state) can arrive before it. Read frames until you see the opcode you are waiting for, and consume or discard everything else. Never assume the next frame is your reply.

## Register rules that bite

- Check STATUS (+1) bit 7 before every pop of DATA, or RXLO/RXHI for a count. A pop with nothing queued returns `$00` and your parser is now off by one.
- Check STATUS bit 6 before writing. The host-to-card FIFO is 4 KB, so a whole command fits.
- On the 65816, never read a card register with `abs,X` or `abs,Y` while the index register is 16 bits wide (x = 0). The processor adds a dummy read of the same address and the FIFO pops twice; you see every second byte. Use `sep #$30` and 8-bit indexes around register access, `lda [dp]` long indirect, or a long absolute `lda $E0C0n0`. Some accelerator cores and emulators do not show the fault, so passing there proves nothing.
- `sta DATA,x` is fine. The card compensates for the indexed-store dead-cycle read. Read-modify-write instructions on DATA (`inc`, `asl`) are not compensated and have no use.
- Detect the card with three reads and no timing: ID (+5) is `$A2`, VERSION (+6) is nonzero, STATUS is not `$FF`. Never probe by sending a frame to an unknown slot.
- One context owns the card at a time. If an interrupt handler (the card's background audio heartbeat, your own) can touch the FIFO, bracket each foreground round trip with `sei`/`cli`. Do not wait for a key with interrupts masked on a IIGS; mask only around the round trip.
- Code that executes from `$C800` must not let an interrupt handler touch another slot's `$CnXX` or `$CFFF`.
- After a parse error (`$93` with socket `$FF`), resynchronize: CONTROL (+4) bit 3, then bit 2, then read SYNC (+A) and wait for it to change.

## HTTP

The HTTP command (`$20`) takes socket, flags, method, URL, extra headers, and a body under 2 KB. Flags: STREAM (deliver as it arrives), HDRECHO (header lines in the first DATA event), RETAIN (keep the body on the card for JSON_GET, up to 32 KB), KEEPALIVE (park the connection), DISCARD. The body arrives as `$91` DATA events of up to 1024 bytes and ends with `$95` HTTP_DONE carrying the status. A body bigger than 32 KB with RETAIN set ends with ERROR 9, BUF_OVERRUN.

To pull one value out of a JSON reply, make the request with RETAIN and call JSON_GET (`$32`) with a path like `pl[0].n`. The whole document never crosses the bus.

Uploads over 2 KB go in pieces: repeat the PUT with `Content-Range: bytes a-b/total` on each, 1 KB at a time. A server that understands this (the CoGS Image Manager's `files/` folder does) joins them.

## Programs that run from a disk the card serves

When the user booted from the card or mounted your program's volume from it, the ProDOS disk driver and your program share the FIFO. Every disk read or write is a frame round trip. So:

- Drain every frame whole before any disk I/O, and never do disk I/O between the frames of one response.
- Do not take a streamed body (`$91` DATA events) while writing it to disk. Make the GET with RETAIN and then read the retained document through STREAM_READ (`$71`) on handle 2, one piece at a time, writing each piece between reads. Handle 2 needs no STREAM_OPEN; END (flags bit 1) marks the last piece; STREAM_CLOSE (`$72`) handle 2 when done. This limits a download to 32 KB.
- Expect frames that are not yours (an event, a reply to the driver's own command) and skip them by length.

An emulator that serves the disk from a file will not show any of this. Test on a volume the card actually serves.

## A TCP/IP stack of your own over the link layer

A packet driver, a Marinetti link layer, an IP65 driver, or any stack with its own ARP, DHCP and TCP uses five commands: LINK_OPEN (`$40`), LINK_FRAME (`$41`), LINK_CLOSE (`$42`), LINK_IP (`$43`), LINK_POLL (`$44`). Technical Reference Chapter 9, "Your own TCP/IP stack over the link layer", has the full rules. The ones that cost a day when missed:

- Open with mode `$80` (bridge, poll mode, firmware 1.26 or later). Receive by reading LINKQ at +4 and, when it is not zero, sending LINK_POLL; the `$C4` reply is one Ethernet frame or empty. On BAD_FRAME reopen with `$00` and read `$96` events.
- The MAC is the six bytes at NETINFO offset 21, read after the open. Use it as the Ethernet source and the ARP sender. Never invent a MAC for the Ethernet layer; on Wi-Fi the access point drops a foreign source.
- On Wi-Fi the stack and the card share that one MAC and are told apart by IP. The card's DHCP client uses the plain MAC and no client identifier, so a stock DHCP client behind the link layer is the same client to the server and is offered the card's own address. The symptom is a lease that "works" and then no reply to anything, because the card never passes the stack unicast addressed to the card's IP.
- The fix is inside the DHCP messages only. Set bit `$02` in the first byte of the MAC to make a virtual MAC. Put it in `chaddr` and in option 61 (`$3D $07 $01` + 6 bytes). Set the BOOTP broadcast flag (`$8000`), because a unicast reply to the virtual MAC is never delivered. Accept replies only for your `xid` and the virtual `chaddr`. Keep the real MAC as the Ethernet source and in ARP.
- Send the leased address with LINK_IP. Then compare NETINFO `ip` (the card) with `gs_ip` (the stack). Equal means the identity did not reach the server.
- The card passes ARP, IPv4 broadcast, and IPv4 unicast to the stack's address. It does not pass IPv4 multicast, IPv6, or unicast to the card's own IP.
- If the stack's DHCP client cannot be changed: a typed-in address outside the router's pool, NAT mode (`$81`; the host is 192.168.42.2/24, gateway and DNS 192.168.42.1, bare IP datagrams with no Ethernet header), or the wired port, where the host has its own MAC and a stock client gets its own lease.
- A stack over the link layer gets no TLS from the card. For HTTPS use the card's own commands.

## Platform

- 8-bit hosts (][+, //e, //c) and the IIGS in emulation mode have 8-bit indexes and none of the 16-bit index rule applies. Everything else does.
- Apple II slot I/O runs at 1 MHz, even on an accelerated IIGS.
- GS/OS programs can use `cogslib` (ORCA/C). 8-bit programs in cc65 use the same frame protocol; the Technical Reference has a cc65 host and the RetroWRITE fork (https://github.com/rperissi/RetroWRITE, `src/ovl_net.c`) is a complete 8-bit client for GET, PUT, and the retained stream. Programs written against fujinet-lib link against cogs-fujinet-lib (https://github.com/rperissi/cogs-fujinet-lib) with no source change. Two-player network games use the Game Room lobby (https://github.com/rperissi/cogs-gameroom).
- Error codes are in Technical Reference Appendix A. The ones you will meet first: 1 NOT_JOINED, 2 DNS_FAIL, 3 CONN_TIMEOUT, 4 CONN_REFUSED (also a non-2xx on STREAM_OPEN), 6 CERT_VERIFY, 9 BUF_OVERRUN, 10 BAD_FRAME, 11 UNSUPPORTED, 13 NO_RETAINED, 14 JSON_NOPATH.

## Things not to do

- Do not claim or rely on TLS 1.3, HTTP/2, or any command not in the Technical Reference for the firmware you are targeting. WebSocket exists only as CONNECT flag bit 3 (firmware 1.36, used by the Game Room lockstep tier); there is no WebSocket API beyond that socket. PING reports the firmware version and a caps byte; gate features on it.
- Do not poll DATA in a loop as a wait. Poll STATUS.
- Do not send a second command on the same socket before the first has resolved.
- Do not treat the card's User-Agent, card ID, or the a2cogs.com catalog JSON as stable API for your own server unless the Technical Reference documents the shape.

Bug reports, technical questions, and corrections go to Rob at info@a2cogs.com, or #cogs on the Apple2Infinitum Slack. If something in the card does not match the book, that is a report he wants.
