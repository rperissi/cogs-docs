# CoGS documentation for builders

These books cover the standard CoGS slot card in the Apple II and Apple ///. Firmware 1.55 recognizes both computers and keeps protocol v0.5.

Start with Chapter 18 of the Owner's Manual for [Apple /// startup](https://a2cogs.com/iii/#boot) and Chapter 17 for the [SOS printing preview](https://a2cogs.com/iii/#printing). The Technical Reference describes the SOS clock request in Chapter 4 and network startup in Chapter 6.

- `techref.md`: the Technical Reference, the book a program is written against.
- `owners.md`: the Owner's Manual, what the user sees and the share protocol a LAN server speaks.
- `AGENTS.md`: register and timing rules for client code. Copy it into your project as `AGENTS.md`, `CLAUDE.md`, or a `.cursor/rules` file.

The files are regenerated from the manual sources on every manual build and match https://a2cogs.com/docs/ (HTML and PDF there, `llms.txt` at the site root). Check the firmware version before using a feature added in a later release.

Licenses. The two books are Creative Commons Attribution-NoDerivatives 4.0 (`LICENSE`): copy, quote, mirror, and hand to an assistant freely, with credit; do not publish modified versions. `AGENTS.md` and any example or data files are MIT (`LICENSE-MIT`) so you can edit them into your own project. CoGS is a trademark of Rob Perissi; neither license grants trademark rights.

Bug reports, technical questions, and corrections go to Rob at info@a2cogs.com, or #cogs on the Apple2Infinitum Slack.

---


> CoGS is a co-processor and network card for the Apple II and Apple ///. A Raspberry Pi Pico 2 W provides Wi-Fi or wired Ethernet and handles TLS 1.2 on the card. Firmware 1.55 detects the host at startup. The Apple /// uses its own SOS disk catalog. The GS/OS desk accessory and audio tools are for the IIGS. Site: https://a2cogs.com

This index links to the full CoGS manuals. Use the Technical Reference for the card's register map, commands and timing rules. Check the minimum firmware version before using a feature. Current firmware 1.55 (12/25/2026), manual revision 52.

## Documentation

- [CoGS Technical Reference (Markdown)](https://a2cogs.com/docs/techref.md): the whole book. Bus interface and register map, frame protocol, every command and event with its payload, the network disk, injected desk accessory and tool sets, bus timing rules host code must follow, a programming guide with 65816, ORCA/C and cc65 examples, hardware, the emulator, and appendices of error codes, URL and catalog formats, and a glossary. Read this before writing code for the card.
- [Notes for coding assistants](https://a2cogs.com/docs/cogs-agent-notes.md): one page of the rules that go wrong when code is written from the book without debugging on a real Apple II. Copy it into a project as `AGENTS.md` or `CLAUDE.md`. MIT.
- [CoGS Owner's Manual (Markdown)](https://a2cogs.com/docs/owners.md): installing and using the card. The power-on menu, Browse and boot, drives, audio, pictures, the Game Room, GS/OS and the CoGS Config desk accessory, the CoGS Image Manager Mac app that shares a folder to the card, updating, troubleshooting, specifications. Useful for what the user sees and for the share protocol a LAN server speaks.
- [Documentation page](https://a2cogs.com/docs/): the same two books as HTML and PDF.
- [Firmware notes](https://a2cogs.com/firmware/): what changed in each firmware, for users. Cards update themselves from About / Update.
- [Apple /// startup](https://a2cogs.com/iii/#boot): with Apple's ROM use the CoGS startup floppy and hold Solid Apple for the menu. With SOSHDBoot hold Space instead. Update an older slot card in an Apple II before moving it. Turn both machines off before moving hardware.
- [SOS printing](https://a2cogs.com/iii/#printing): R on the card sets up a printer. Text from an application requires the CoGS .PRINTER driver on its SOS startup disk.

## Code and examples

- [CoGS SDK](https://a2cogs.com/sdk/llms.txt): the free, MIT-licensed kit for writing Apple II and IIGS programs for the card. A C89 client library, seven example programs, offline tests and a Makefile for cc65, ca65, ORCA/C and ORCA/Pascal. Start here to write a program.
- [cogs-gameroom](https://github.com/rperissi/cogs-gameroom): the Game Room lobby for two-player network play through the card. Lobby spec, the card protocol subset a client needs, a porting guide, a worked ORCA/Pascal network layer, a Python reference. The place to start for a networked game.
- [cogs-fujinet-lib](https://github.com/rperissi/cogs-fujinet-lib): fujinet-lib with a CoGS card bus (GPL-3). A program written against fujinet-lib links against it and runs from a CoGS card with no source change. Worked example of HTTP, JSON and appkeys on an 8-bit Apple II.
- [RetroWRITE (CoGS Share fork)](https://github.com/rperissi/RetroWRITE): a ProDOS 8 word processor with Send and Open to a CoGS share, in cc65 C. Worked example of HTTP PUT in pieces, GET with the retained-document stream, and running from a volume the card itself serves.
- [iigs-doom](https://github.com/rperissi/iigs-doom), [iigs-fly](https://github.com/rperissi/iigs-fly), [iigs-llm](https://github.com/rperissi/iigs-llm), [iigs-bitcoin-miner](https://github.com/rperissi/iigs-bitcoin-miner): IIGS programs that use the card (deathmatch over the internet, neurons over TLS, an LLM client, a Stratum miner).

## Catalogs and services the card reads

- [Apple /// catalog](https://disks.a2cogs.com/iii/cogs-hub.json): `programs` counts titles. `total` also includes collection menus. Files on Your source must be suitable for SOS.

- [Disk catalog](https://a2cogs.com/disks/cogs-hub.json): the hub the card's Browse Disks reads; the page and search shapes are in Technical Reference Appendix B. A LAN share (the Image Manager, or any HTTP server with range requests) serves the same shapes.
- Game Room lobby at `https://lobby.a2cogs.com/`: the matchmaking service, plain HTTPS with flat JSON. Endpoints and the client contract are in Technical Reference Chapter 10 and the cogs-gameroom repo.

## Optional

- [Full text, both books](https://a2cogs.com/llms-full.txt): the Owner's Manual followed by the Technical Reference in one file.
- [a2cogs.com](https://a2cogs.com): the card, the project, and the interest list.
- [cogs-docs](https://github.com/rperissi/cogs-docs): these files as a repository to clone beside a project (`AGENTS.md`, `techref.md`, `owners.md`), updated with each manual build. Books CC BY-ND 4.0, notes MIT.
- Bug reports, technical questions, and corrections go to Rob at info@a2cogs.com, or #cogs on the Apple2Infinitum Slack.
