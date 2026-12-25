# CoGS Owner's Manual

*Using the CoGS card in an Apple II or Apple ///.*

Describes firmware 1.55 (12/25/2026). Manual revision 52, built 2026-12-25.

This is the complete book as one Markdown file, the same text as the HTML and PDF editions at https://a2cogs.com/docs/ (`owners.html`, and the PDF linked there). It exists for people who want to feed the book to an AI assistant or keep it beside their own code; `https://a2cogs.com/llms.txt` indexes this and the other CoGS documents. Bug reports, technical questions and corrections to info@a2cogs.com.

---
# About This Manual
This manual describes the CoGS card running firmware 1.55 (12/25/2026). For the Apple II, start with Chapters 1 and 2. For the Apple ///, read the precautions in Chapter 1 and follow Chapter 18.

It is written for anyone who owns a CoGS card. No programming knowledge is needed. Programmers who want the register map, the protocol, and the firmware internals should read the companion book, the *CoGS Technical Reference*.

## How this manual is organized
Chapters 1 through 5 cover installation and network disks on the Apple II. The IIGS chapters also cover audio and pictures. See Chapter 13 before updating the card. Chapter 16 covers the separate MegaFlash product for the IIc and IIc Plus. Chapter 17 covers printing and screenshots. Chapter 18 explains how to start SOS on the Apple ///.

## Conventions
Keys you press are written as they appear on the keyboard: Return, Esc, the arrow keys, and combinations such as Ctrl-OpenApple-Esc. Menu items, buttons, and screen names are in **bold**. Text you type, file names, and anything the screen shows verbatim are in `monospace`.

> **Note.**
> A note gives information that helps but is not required to complete the task.

> **Tip.**
> A tip is a shortcut or an easier way to do something.

> **Warning.**
> A warning tells you about something that can lose data, damage the card or the computer, or is hard to undo.

## Revision history
| Revision | Firmware | Change |
|:-----|:-----|:----------------------------|
| 1 | 1.03 | First draft chapters. |
| 5 | 1.14 | Launch edition. Menu keys, boot menu, late CDA, one disk image per drive, recent disks on Browse R and Disk Drives R, Image Manager, update, and troubleshooting filled against the shipping screens. |
| 7 | 1.14 | Recent list: TR and B come over with the title, X and A wait if the disk image is still mounted, Your Source rows refuse when the share is gone. |
| 8 | 1.20 | Shipping edition. Support Snapshot (About, D) and asking for help, WPA2/WPA3 wording, drive count by operating system, Ethernet on autoneg. |
| 9 | 1.21 | Card ID on About and the Support Snapshot; player footers. |
| 10 | 1.25 | Pre-production edition. Finder Eject unmounts the disk image, mount hint on Disk Drives, more free memory on a full desktop. |
| 30 | 1.36 | Production edition. Changing drives from the CDA on a live desktop, the lock badge follows the share's Writable switch, a share that stops answering empties its drives. MC and HD bundle tags, MECC titles in Educate & learn. SoundSmith plays once in a queue. Marinetti on the wire with the GS's own MAC, link layer 1.3 poll mode, NAT notes. Image Manager 1.6. Shut Down keeps the drives, Finder Eject still empties one, and CoGS Config is back in the menu after Shut Down + Restart. MECC menus jump by letter and search with L. Quick power cycle, boot hotkeys on 8-bit machines. Troubleshooting: why an 8-bit program built for the Uthernet does not see the card. The Game Room chapter (Doom, Milestones). |
| 31 | 1.38 | Link layer 1.4: streaming audio and a Marinetti connection at the same time no longer crash the GS; how to copy it onto your own disk. |
| 32 | 1.39 | AppleSqueezer with an SD card: slot 5 stays Smart Port, startup device by choice, ASSDDriver on the streamed disks and on cogsutil. CoGS Config and EasyAccess. |
| 33 | 1.39 | Games with their own servers (Independence, trail-net) and the FujiNet tables (5 Card Stud, Texas Hold'em, Fujitzee, Battleship, Fujirkle as CoGS builds) in the Game Room chapter. The files folder in Image Manager 1.8 and RetroWrite II's CoGS Share (Chapter 10). |
| 34 | 1.41 | Two disks with the same name: the card holds the second one empty and Browse and Disk Drives say which drive has the name (Chapter 5). Mounting a disk while the radio plays and a network program is connected (Chapter 13). |
| 35 | 1.41 | ACIM, the text edition of Image Manager, for Macs from Tiger onward, Linux, a NAS and Windows (Chapter 10). |
| 36 | 1.42 | CoGS Catalog Local R/W: the whole disk catalog downloaded to your own computer and served writable, with its own row on Browse Disks (Chapters 4, 5 and 10). Favorites on the Browse hub (Chapter 4). Image/Audio Source has four slots; C edits the fourth and X clears (Chapter 4). Image Manager 1.9 and ACIM 0.3: the log, the File Types row, and the Yours, Newer and Added marks (Chapter 10). |
| 37 | 1.50 | CoGS Web, a web browser for the IIGS and the IIe, has its own chapter (Chapter 11); Updating, Troubleshooting and Specifications are now Chapters 12 to 14. Updating a card on 1.31 or older in two steps (Chapter 12). How much memory a IIGS needs for disks, **CoGS Config** and the audio player (Chapters 1, 2, 5, 6, 9 and 13). |
| 38 | 1.50 | CoGS Web 1.03: the arrow keys move a cursor through a typed address or text box, and on the IIGS a click in the address puts the cursor there (Chapter 11). CoGS Boot + Squeezer has CoGS Web on it (Chapter 11). |
| 39 | 1.50 | K and J move up and down in the card's menus on an Apple ][ and a ][+, which have no Up and Down arrow keys (Chapters 2 and 4). |
| 40 | 1.51 | The radio's Now Playing page shows the song and artist a station sends (Chapter 6). On an Apple ][ and a ][+ the Left and Right arrows move up and down, and Browse Disks lists what runs on the machine the card is in (Chapters 2 and 4). The card rejoins Wi-Fi after the network drops, with J on the Wi-Fi page to try at once, and Card Status marks an address another machine is using (Chapters 4 and 13). CoGS Web says what a file is before saving one a IIGS cannot use (Chapter 11). A disk read that gets no answer (Chapter 13). |
| 41 | 1.51 | Image Manager 1.11 remembers Start and Stop Sharing and starts the share when it opens. Lists for an Apple ][+ and an unenhanced //e from CoGS Catalog Local R/W need Image Manager 1.11 or ACIM 0.5 (Chapter 10). |
| 42 | 1.51 | CoGS Web on an Apple IIe needs 128K. Chapter 11 says where the memory is and what the program shows on a IIe with 64K and on a ][ or ][+, and Chapter 13 has a row for it. |
| 43 | 1.51 | The disk for the IIe is CoGS Web 8-bit in the card's catalog and is the third row of Featured. It was CoGS Web IIe before (Chapters 11 and 13). |
| 44 | 1.51 | No change to this book. Its revision number keeps step with the Technical Reference. |
| 45 | 1.51 | CoGS Community Messenger 1.10, a live chat for card owners with private chats and files between friends, has its own chapter (Chapter 12). It covers the IIGS desk accessory and the program for the ][+ and //e. Updating, Troubleshooting and Specifications are now Chapters 13 to 15. |
| 46 | 1.51 | CoGS for MegaFlash, firmware that puts CoGS on an Apple IIc or IIc Plus with a MegaFlash board, has its own chapter (Chapter 16). It covers installing and unlocking the firmware, the two streamed drives, the keys at power-on, Install to Flash, Uthernet II emulation, CoGS Web 8-bit and updating. |
| 47 | 1.51 | Make Pictures Disk in Image Manager 1.12 and ACIM 0.6 writes a folder's converted pictures to a ProDOS disk image as standard super hi-res files (Chapter 10). The scanned pictures can be downloaded from a2cogs.com/catalog, one picture or a week as a disk (Chapter 7). |
| 48 | 1.52 | Printing to an AirPrint printer on your network and screenshots kept on the card have their own chapter (Chapter 17). It covers picking a printer, the settings, printing from a ProDOS 8 disk and from GS/OS, and the card's screenshot web page. The main menu has two new rows, R Printing and S Screenshot (Chapter 4). The CoGS boot disks and the util kit have the printing files (Chapter 9). |
| 49 | 1.53 | Paper is a new setting on the Printing page, for a printer that names the wrong paper, and A4 paper has its own section in Chapter 17: a GS/OS page set to A4 Letter runs the length of the sheet, and a ProDOS 8 page stays 66 lines. The test page's last line names the sheet. Specifications names A4 as a page the card makes. |
| 50 | 1.53 | The two-step update from 1.31 or older names the current firmware (Chapter 13). The credits say what the CoGS SDK is and how it is licensed (Appendix A). |
| 51 | 1.54 | Five more GS/OS printer drivers, installation from the CoGS Util Kit and paper choices (Chapters 14, 15 and 17). Saving to a share, Last Session and ProDOS 8 startup on an Apple //e (Chapters 5 and 14). Long podcast names (Chapter 6), repeating a slideshow (Chapter 7) and Wikipedia (Chapter 11). |
| 52 | 1.55 | Apple /// startup, choosing SOS disks and saving work (Chapters 1 to 5, 10 and 18). CoGS Web for SOS (Chapter 11), updating before moving the card (Chapters 13 to 15) and SOS text printing (Chapter 17). |

: Manual revisions

# Read This First

CoGS is a network card and co-processor for the Apple II and Apple ///. Firmware 1.55 recognizes the computer at startup. For an Apple ///, see Chapter 18 before moving the card.

**A disk library on the network.** The card appears to the Apple II as an ordinary disk drive. The disk it serves is a disk image file fetched over the network, one block at a time, from the a2cogs.com catalog of about 2,400 boot-tested titles or from a folder you share from your own computer. Your Apple II boots from it the way it boots from a floppy or hard disk. Nothing is installed on the Apple II and no storage card is needed.

**Modern internet access.** The card carries the parts of the modern internet that an Apple II cannot run itself. It performs TLS encryption, fetches pages and API responses over HTTPS, resolves names, and keeps the clock set from network time. Programs on the Apple II talk to it through a few slot registers and receive plain text.

**Audio and pictures on the IIGS.** On an Apple IIGS the card also plays music and internet radio through the Ensoniq sound chip and shows box art and title screens in Super Hi-Res, HGR, and double hi-res, all served from the network. This part is IIGS only, and it runs from the **CoGS Config** desk accessory once GS/OS is at the Finder. The startup menu and the 8-bit machines have disks and networking, not audio or pictures.

On the Apple II, the card supplies the menu at startup. You do not install a program on a boot disk before you can use disks, Wi-Fi, or the card menu. On a IIGS the card also puts a desk accessory named **CoGS Config** on the machine after GS/OS reaches the Finder. Chapter 9 covers the optional Control Panel files and Marinetti.

![The CoGS card](https://a2cogs.com/docs/img/cogs-card-v32-production.jpg){width=75%}

## The card

The board is a single slot card. The edge connector goes into the slot. The Raspberry Pi Pico 2 W sits on the card and is the processor and the Wi-Fi radio. The Ethernet jack is on the front edge, the end toward the keyboard. The large arrow printed on the card points at that edge; the small picture next to it is a keyboard, not a row of ports. Do not press on the Pico or on the small parts around it.

## What you need

- An Apple /// with a free slot (1 through 4) and the CoGS startup floppy for Apple's ROM, or Rob Justice's SOSHDBoot ROM (Chapter 18).
- For Apple II use, an Apple ][+, Apple //e, or Apple IIGS with a free slot. On a IIGS, any slot from 1 to 7 works. Slot 7 is a good default because nothing built into the IIGS uses it. Slot 3 works, but the card then presents four drives instead of eight. If an A2FPGA HDMI card is in the machine, use slot 5 (Chapter 3 explains why).
- On a IIGS, enough memory for what you plan to run. The card menu and every 8-bit disk (Total Replay and the MECC volumes among them) run on any IIGS, however little memory it has. A disk that starts GS/OS needs at least 1 MB, and the audio player needs 2 MB or more. A ROM 3 has a little over 1 MB built in. A ROM 01 has 256K built in and gets the rest from a memory card. Chapter 5 lists what each kind of disk needs.
- A Wi-Fi network on 2.4 GHz, or a wired Ethernet connection with a spare cable. The card supports both. When both are up, the card uses Ethernet. Wi-Fi joins WPA2 and WPA2/WPA3 mixed networks. A WPA3-only network will not join.
- The name and password of your Wi-Fi network, if you are using Wi-Fi.

An Apple II can start directly from the card without a boot disk. Neither computer needs an SD card.

## What is in the box

- The CoGS card, already assembled.
- This manual, or a card pointing to it at a2cogs.com/manual.

A finished card ships with firmware on it, and later versions arrive over the air from the CoGS menu. Chapter 13 covers updating.

## Before you install

> **Warning.**
> Turn the computer off and unplug it before you open the lid or touch a slot. Installing a card with the power on can damage the card and the computer.
>
> Check the orientation before you press the card in. The card fits the slot either way round, and it does not survive being powered up backwards. The Ethernet jack goes toward the keyboard. The arrow on the card points the same way.

Handle the card by its edges.

# Quick Start

For an Apple ///, use the startup instructions in Chapter 18. This chapter covers Apple II startup. It assumes an Apple IIGS. The differences on an Apple //e or ][+ are noted where they occur. Read Chapter 1 first if you have not.

## 1. Install the card

1. Turn the computer off and unplug it.
2. Open the lid. On a IIGS, press the two latches at the rear corners and lift.
3. Choose a slot. Slot 7 is the usual choice on a IIGS and a //e. If slot 7 is taken, any free slot from 1 to 7 works. With an A2FPGA HDMI card in the machine, use slot 5 (Chapter 3). Remember the number.
4. Turn the card so the Ethernet jack is toward the keyboard. The large arrow printed on the card points toward the keyboard too, and the clipped corner of the board is at the front. The card fits the slot either way round, so check this before you press. If the jack faces the back panel, the card is backwards. The photo below shows a seated card.
5. Hold the card by its top edge, line the edge connector up with the slot, and press straight down until it seats.
6. If you are using wired Ethernet, bring the cable in through one of the openings in the back panel, loop it forward inside the case, and plug it into the jack on the card's front edge, the end toward the keyboard. A cable with a slim, low-profile plug fits the openings more easily. Chapter 3 has the details and a tidier option.
7. Close the lid, plug the computer in, and turn it on.

![Seated in slot 7 of a IIGS. The Ethernet jack and the arrow point toward the keyboard, away from the back panel.](https://a2cogs.com/docs/img/cogs-card-seated-iigs.jpg){width=48%}

> **Warning.**
> Turn the computer off and unplug it before you touch a slot, and look at the orientation again before you power up. A card installed backwards is damaged the moment the power comes on.

## 2. Tell the IIGS about the card

On a IIGS the slot has to be set to **Your Card** in the Control Panel before the card is visible. Skip this step on a //e or ][+.

1. Hold Ctrl-OpenApple and press Esc to open the Desk Accessories menu, then choose **Control Panel**.
2. Choose **Slots**.
3. Set the slot you installed the card in to **Your Card**.
4. Set **Startup Slot** to the same slot number. This makes the computer boot from the card.
5. Press Return, then Esc until you are back at the menu, and restart with Ctrl-OpenApple-Reset.

## 3. Join your network

When the computer starts from the card for the first time, the card has no network to join and no disk to boot, so it shows its own menu (Chapter 4 has a picture of it and covers every page).

1. Press 1 for **Wi-Fi/Network**, then Return to scan. The card lists the networks it hears, strongest first.
2. Press the number of your network.
3. Type the password and press Return. Passwords are case sensitive.
4. When the screen shows the card is connected with an address, the card is online. It saves the network and rejoins it every time it starts. Press Esc to return to the menu. The **Status** column now shows the link.

If you plugged in an Ethernet cable, the card uses it in preference to Wi-Fi and no Wi-Fi setup is needed. **Card Status** (press 8) shows which connection is active.

> **Tip.**
> If you missed the menu because a disk was already configured, hold M while the computer starts from the card. The menu opens before anything boots. C does the same, and leaves M free if a CFFA3000 is still in the machine.

## 4. Boot a disk

1. Press 3 for **Browse Disks**. The card fetches the a2cogs.com catalog and asks what you want to do. Press F for Featured, G for a game, or another letter for a shelf. A is the full list A to Z. L finds by name.
2. Move through the list with the Up and Down arrow keys (the Left and Right arrows on a ][ or ][+, which have no Up and Down; K and J work on every machine). Press V on an entry that shows a V to see its box art (IIGS only).
3. Press Return on an entry. The card makes it the boot disk, mounts it in drive 1, and the computer boots from it.

That is the whole procedure. The disk image streams over the network as the program runs.

On a IIGS with less than 1 MB of memory, pick an 8-bit title such as Total Replay. A disk that starts GS/OS stops with a system error on a machine that small. Chapter 5 lists what each kind of disk needs.

## 5. The next time you turn it on

The disk you booted stays set as the boot disk. The next time the computer starts from the card it boots that disk without stopping at the menu. To boot something else, hold M as the computer starts, press 3, and pick again. Or hold the drive number 1 through 8 (1 through 4 on an 8-bit machine) through power-on to boot that drive.

**Disk Drives** (press 6) shows what is mounted in each drive. From there you can point any drive at a disk image, clear it, move it to another drive with that drive's number, pick one from the last twelve you used (R) and put it on the selected drive, or turn on a short boot menu that lists the drives at power-on. Browse Disks has the same twelve under Featured (R), as a list like Featured. On that list, 0 unmounts, X drops one row, and A clears the list, after you unmount anything still on a drive.

## Where to go next

- Chapter 4 covers every screen of the card's menu.
- Chapter 5 covers disks in depth: several drives, your own disk images, writable volumes.
- On a IIGS, Chapter 6 (Audio) and Chapter 7 (Pictures) cover what the card can do from the GS/OS desktop. Wait about ten seconds after the Finder appears, then open **CoGS Config** with Ctrl-OpenApple-Esc.

# Installing the Card

For the Apple ///, use slots 1 through 4 and follow Chapter 18. Update older cards in an Apple II first (Chapter 13).

The card fits any slot of an Apple ][+, Apple //e, or Apple IIGS. This chapter covers the physical installation in each machine, the Ethernet connection, the IIGS slot settings, and how to check that the computer sees the card.

## Choosing a slot

Any slot from 1 to 7 works.

On a IIGS, slot 7 is the usual choice. Nothing built into the machine uses it, and it is easy to reach. Slot 5 is also common. Slot 3 works, but the card then presents four drives instead of eight, because slot 3 is the slot ProDOS treats as a four-drive card.

Some cards answer the bus for slots they are not plugged into, and CoGS cannot share a slot number with one of those. The A2FPGA (A2N20v2) HDMI card is the one we have met. Its standard firmware emulates a Super Serial Card in slot 2, a Mockingboard in slot 4, and a SuperSprite in slot 7, and it answers reads to all three from wherever it sits (slot 3 on a ROM 01). CoGS in slot 2, 4, or 7 then competes with it for every byte, and a GS/OS boot from the card restarts its progress bar over and over. With an A2FPGA in the machine, put CoGS in slot 5, 6, or 1, or flash the A2FPGA with one of its builds that leaves the slot free (MB4, SSC2, SSC2-MB4, or VIDEO-ONLY). Chapter 14 has the symptoms.

An AppleSqueezer with an SD card wants CoGS in any slot but 5. The IIGS's ROM Disk is a unit on the built-in slot 5 SmartPort firmware, and the Squeezer's SD boot rides on it. Setting slot 5 to **Your Card** switches that firmware off, so **Startup = ROM Disk** has nothing to boot, with CoGS in the slot or with the slot empty. Keep slot 5 on **Smart Port**, put CoGS in 7 (or 6, 4, 2, 1), and pick the startup device on purpose. **Startup = Scan** walks 7 down to 1 and finds the CoGS card before the SD, so set **Startup = ROM Disk** when the SD should boot and **Startup = the CoGS slot** when the card should. The SD partitions mount from a CoGS boot too; Chapter 14 has the driver note.

On a //e or ][+, slot 7 is again the usual choice. The Autostart ROM looks for a bootable disk from slot 7 down to slot 1. If you want the machine to boot from CoGS without typing a command, put the card in the highest-numbered slot that has a disk controller. If another disk card sits in a higher slot, that card wins the boot scan. You can still start CoGS with `PR#n` from BASIC, where n is the slot number.

Do not put two cards in the same slot. Do not force the card. If it does not seat, pull it, check the connector, and try again.

## Installing in an Apple IIGS

1. Turn the computer off and unplug it.
2. Press the two latches at the rear corners of the lid and lift the lid off.
3. Hold the card by its top edge. Turn it so the Ethernet jack is toward the keyboard. The large arrow printed on the card points toward the keyboard, and the clipped corner is at the front. The card fits the slot either way round, and it is damaged if it is powered up backwards, so check this before you press.
4. Line the gold edge connector up with the slot and press straight down until the connector is fully in. A seated card sits level with the other cards.
5. If you are using Ethernet, connect the cable now (see below) before you close the lid.
6. Put the lid back on, plug the computer in, and turn it on.

![A seated card. The jack faces the keyboard; the back panel is behind the card.](https://a2cogs.com/docs/img/cogs-card-seated-iigs.jpg){width=48%}

Then set the slot in the IIGS Control Panel.

1. Hold Ctrl-OpenApple and press Esc. Choose **Control Panel**, then **Slots**.
2. Set the CoGS slot to **Your Card**. Any other setting leaves the slot's I/O closed and the card is invisible.
3. To boot from the card, set **Startup Slot** to that same number.
4. Leave the Control Panel with Return and Esc, then restart with Ctrl-OpenApple-Reset.

> **Warning.**
> If the slot is not **Your Card**, the IIGS will not talk to the card. The boot menu will not appear, Browse will not run, and GS/OS will not see the drives. This is the first thing to check when a new install looks dead.

## Installing in an Apple //e or ][+

1. Turn the computer off and unplug it.
2. Remove the lid. On a //e, pull the lid toward you and lift. On a ][+, lift the lid off the case.
3. Seat the card the same way as on a IIGS. The Ethernet jack and the printed arrow go toward the keyboard.
4. Connect Ethernet if you are using it, close the lid, plug the computer in, and turn it on.

There is no **Your Card** setting on these machines. If the card is the highest disk controller, the machine boots from it. Otherwise type `PR#n` from BASIC, where n is the slot, or hold C or M as the machine starts from the card to open the menu.

Audio and pictures are IIGS only. An 8-bit machine still gets disks, Wi-Fi, Ethernet, Browse, the clock, and firmware update.

## Connecting Ethernet

The Ethernet jack is on the card's front edge, facing the keyboard, so the cable enters at the back of the case and loops forward to the card.

1. Choose one of the openings in the back panel. On an Apple //e and IIGS these are covered by plastic plates that pull out from inside. They are old and brittle, so work them loose gently. Tape the plate to the inside of the case so it is not lost.
2. Thread the cable through the opening. The openings are sized for D-sub connectors, and a standard RJ45 boot can be a tight fit. A cable with a slim, low-profile plug fits easily.
3. Loop the cable forward inside the case and plug it into the jack on the card. If the cable reaches the jack without looping back, the card is in backwards.
4. Close the lid. The cable can be plugged in or unplugged with the computer running. The card notices the link within a few seconds either way.

> **Tip.**
> If you expect to connect and disconnect the cable often, a short panel-mount Ethernet extension (Adafruit product 909 is one) puts a jack in a back-panel opening so the lid stays closed. On its own the panel mount sits in front of a slot. A DB25 back plate with a small opening (JCM sells one) mounts the jack over the power supply without covering any slot.

When both Ethernet and Wi-Fi are available the card uses Ethernet. **Card Status** shows `Path: Ethernet (Wi-Fi is fallback)`. Unplug the cable and the card falls back to the saved Wi-Fi network.

## Checking that the card is seen

On a IIGS with **Startup Slot** set to the CoGS slot and no boot disk saved, the card menu appears as the machine starts. On a later visit, hold M through power-on to force the menu. C does the same.

On a //e or ][+, `PR#n` from BASIC opens the same menu if the card is answering. With nothing to boot, the card does not stop the Autostart scan on these machines; hold M through power-on for the menu (firmware 1.32 or later).

Once you are in the menu, press 8 for **Card Status**. A live card shows the slot number, the firmware version on **About / Update** (press 0), and either a Wi-Fi or Ethernet address after you join a network.

If the menu never appears, work through Chapter 14, starting with the slot setting and the seating of the card.

# The CoGS Menu

On the Apple /// the Main Menu groups **Browse Disks**, **Disk Drives** and **Disk Source** under **SOS disks**. Press **R** for Printing. Chapter 18 covers the startup keys and which settings the card shares with the Apple II.

The rest of this chapter describes the Apple II menu. The menu appears when the computer starts from the card's slot and has nothing to boot, and at any time you hold M while it starts from the card. If the boot only passed through the card on its way down the slots (a IIGS with **Startup Slot** set to another card, or a //e or ][+ scanning from slot 7), the card stays quiet and lets the scan go on to the next slot; hold M for the menu there (firmware 1.32 or later). Esc on the main menu with nothing to boot also hands the boot to the next slot down. C opens the same menu. M is the CFFA3000 key, so it stays familiar if you move off that card. If you keep both, start from the CFFA and hold M for that menu. Start from CoGS and hold C, and M stays with the CFFA. On a IIGS the same pages are also in **CoGS Config** after the Finder is up (Chapter 9).

![The main menu at startup, from the card's ROM](https://a2cogs.com/docs/img/shots/rom/01-rom-main-menu.png){width=80%}

The menu is in three groups. **Network** holds Wi-Fi/Network, Network Tools and Printing. **Media** holds Browse Disks, Disk Drives, and Image/Audio Source, and on a IIGS under GS/OS also Browse Audio, Browse Pictures and Screenshot. **System** holds Card Status, Clock & Time, About / Update, and Factory Reset. The column on the right shows the link, the card's address, and the slot.

The same menu comes up in two places, and they are not quite the same. The startup menu runs from the card's ROM on any Apple II, before anything has booted. On a IIGS the menu is also the **CoGS Config** desk accessory, opened with Ctrl-OpenApple-Esc once GS/OS has reached the Finder. The desk accessory carries two rows the startup menu does not, **4 Browse Audio** and **5 Browse Pictures**. Audio and pictures run only there, and only on a IIGS. **S Screenshot** saves and prints from the desk accessory too. A IIGS shows that row on the startup menu as well, where its page says how to get to it. The startup menu cannot play or view, and an 8-bit machine has no sound chip or Super Hi-Res to use, so the rows do not appear in either case. The other items keep the same numbers everywhere.

![The same menu as the CoGS Config desk accessory under GS/OS, with the Audio and Pictures rows](https://a2cogs.com/docs/img/shots/rom/27-cda-main-menu.png){width=80%}

## Moving around

Press the item's digit (or X for Factory Reset), or move with the Up and Down arrows and press Return. Esc leaves a page. From the main menu, Esc on a machine that was about to boot continues the boot.

An Apple ][ and a ][+ have no Up and Down arrow keys. On those machines the Left arrow moves up and the Right arrow moves down, and the line at the foot of each page says `<- ->` where it would say Up/Dn. Esc is the way back there. K moves up and J moves down on every machine and on every page with a list. On a machine that has Up and Down keys the Left arrow goes back the way Esc does.

| Key | Opens |
|:----|:------|
| 1 | Wi-Fi/Network |
| 2 | Network Tools |
| 3 | Browse Disks |
| 4 | Browse Audio (CoGS Config on a IIGS) |
| 5 | Browse Pictures (CoGS Config on a IIGS) |
| 6 | Disk Drives |
| 7 | Image/Audio Source |
| 8 | Card Status |
| 9 | Clock & Time |
| 0 | About / Update |
| R | Printing |
| S | Screenshot (IIGS) |
| X | Factory Reset |

: Main menu keys

## Wi-Fi/Network

![Picking a network](https://a2cogs.com/docs/img/shots/rom/03-wifi-scan.png){width=80%}

This page shows the network the card is on, or that it is not joined. Return starts a scan. The card lists the networks it hears, strongest first. Pick one, type the password (case sensitive), and Return. The card saves the network and rejoins it on every start.

If the network goes away while the card is running, the card keeps trying the saved network until it is back. Nothing has to be restarted. While the card is off its network this page shows `J: join <name> again`, and J starts a try at once.

F forgets the saved network. That does not erase mounts or the catalog source.

Press I for the **Card IP** page. That is the card's own address, not the Apple's. The top of the page shows the address, mask, gateway, and DNS the card holds right now and how it got them. The card takes an address from your router (DHCP) unless you set one here. M switches the mode between DHCP and Static. Rows 1 to 5 hold the IP, mask, gateway, and two DNS servers. Press the row number and type digits and dots. Return sets the row. Tab sets it and moves to the next row. DNS1 empty means the gateway answers DNS. DNS2 is an optional backup. S saves and applies. One static address covers both ways onto the network. Wi-Fi uses it, and if a cable is plugged into the wired port the wired port takes it over until the cable comes out.

> **Note.**
> On a IIGS that also runs Marinetti, the GS has its own address (Chapter 9). Do not set that address to the same numbers as the card. Two stacks on one address break both.

## Network Tools

![Network Tools](https://a2cogs.com/docs/img/shots/rom/08-network-tools.png){width=80%}

These tools run on the card. They need a live network (Wi-Fi joined or Ethernet with an address).

| Key | Tool |
|:----|:-----|
| L | DNS Lookup |
| P | Ping (four echoes) |
| T | Ping, continuous, until Esc |
| R | Traceroute |
| C | TCP port check |
| S | Connectivity self-test (DNS, TCP, TLS) |
| D | Speed test, 256 KB HTTPS to the card. This is the card's WAN path, not the Apple II bus. |

: Network Tools

Each tool asks for a host name or address if it needs one. A good self-test ends with DNS, TCP, and TLS all working. Use these before you chase a Browse or boot failure that is really a network problem.

## Browse Disks

![The Browse hub](https://a2cogs.com/docs/img/shots/rom/14-browse-hub.png){width=80%}

Browse Disks opens on **What do you want to do?** The first letters are the keys.

| Key | Shelf |
|:----|:------|
| F | Featured |
| R | Recent (the last twelve disks you mounted or booted). Return boots, 1-8 mounts, 0 unmounts. |
| * | Favorites (the disks you marked with * in any list) |
| G | Play a game |
| M | Music and art |
| E | Educate and learn |
| O | Go online |
| U | Utilities and work |
| D | Demos and odds |
| S | GS titles (IIGS only) |
| 8 | 8-bit titles (IIGS only) |
| A | All disks A to Z |
| L | Find by name (searches the a2cogs catalog) |
| C | CoGS Catalog Local R/W, when you have saved one (Chapter 10) |
| Y | Your source, when you have saved one (Chapter 10) |

: Browse Disks hub

On an 8-bit machine the list is already limited to titles that machine can run, and the GS / 8-bit extra rows are omitted. The card goes by the machine it is in. An Apple ][ or ][+ gets the titles that run without a //e, an unenhanced //e gets the ones that do not need the enhanced ROMs, and the counts on the hub are for that machine.

C opens the copy of the whole catalog that Image Manager keeps on your own computer (Chapter 10). It is the same hub with the same shelves, read from your computer, and every disk on it is writable. The number on the C row is how many titles the copy holds. It reads `none` when that share has no copy yet and `?` when the share does not answer.

Y opens your share's folders as categories when the share offers them (Image Manager does; Chapter 10), numbered 1 through 9, then 0, X, Z, with All A-Z and Find below. A share without folders opens as the plain A-Z list.

Inside a list, Up and Down move, N and P turn the page, G jumps to a page, L finds. Return on a B row makes it the boot disk. The footer says boot on those rows and mnt when the row has no B (Return still will not boot a data disk). A digit 1 through 8 (1 through 4 in slot 3) mounts that disk image on that drive without changing the boot disk. 0 unmounts the selected image from whichever drive it is on. V shows box art when the row has a V (IIGS).

Marks sit on the right of the row, in this order: size, then 8b or Dn, then a bundle tag, then V, then B. A B means the disk image boots. An 8b mark is 8-bit software. A Dn mark means that disk image is already on drive n (it paints over 8b). The bundle tag says the title lives inside a larger collection image: TR is a Total Replay title, MC a title on one of the MECC volumes, HD a title inside some other collection (a hard disk image of a series, a compilation). The mount is the parent image, so Dn can appear on every row of one bundle at once. A row reads `800K 8b TR B`, `32M D1 MC B`, or `32M HD B`. A standalone disk image has no tag. Chapter 5, *Reading the catalog*, has the full table of marks and what Return does on each kind of row.

When you pick a bundled title, the card mounts the parent and the picked screen names it, then says `Then pick from its menu:` with the title, because the collection's own menu is where you start the program.

![Recent, under Featured on the hub](https://a2cogs.com/docs/img/shots/rom/14c-browse-recent.png){width=80%}

On **Recent**, the title you picked comes over (ALF, not Total Replay), and so do the bundle tag (TR, MC, or HD) and B. X drops that row. A clears the list. Neither key works while that disk image (or, for A, any disk image on the list) is still mounted. Unmount with 0 first. A disk image you mounted from Your Source is on this list too. If that share is no longer the saved Image Source, Return and 1-8 say `Your source changed or no longer available.` and do not mount it.

![A marked row in a list](https://a2cogs.com/docs/img/shots/rom/30-list-favorite-mark.png){width=80%}

**Favorites** is the list you make yourself. In any disk list (Featured, Recent, a shelf, A to Z, Find results, Your source, the local catalog) press * on a row to add it, and * again to take it off. F does the same. A marked row has a * at its left edge, and the line above the footer says which way the key will go on the highlighted row. The * row on the hub opens the list. When it is full the line reads `Favorites is full. Remove one first.`

![Favorites](https://a2cogs.com/docs/img/shots/rom/31-favorites.png){width=80%}

Favorites holds up to 18 disks, A to Z, with the same Return, digit and 0 keys as any list. X takes the highlighted row off and A empties the list after a Y. Neither touches the disk. A favorite remembers where you marked it. One marked in the local catalog mounts the copy on your computer and reads `local`, one marked under Your source reads `yours`, and one marked in Browse streams from a2cogs.com. A `local` or `yours` row mounts only while that share is still the saved source, the same as on Recent. The list is kept on the card through power-off, firmware updates and Factory Reset. Requires firmware 1.42 or later.

> **Note.**
> The card will not put the same disk image on two drives. GS/OS cannot hold one volume twice. If you try, the card leaves the first mount alone and tells you which drive already has it.

Chapter 5 covers sources, several drives, and writing.

## Disk Drives

![Disk Drives](https://a2cogs.com/docs/img/shots/rom/17-disk-drives.png){width=80%}

This page is the table of drives the card is presenting. Eight drives in most slots, four in slot 3. Under ProDOS 8 1.x only the first two are reachable; the page says so.

The boot drive is drive 1. Return on a later drive that has a disk image swaps it with drive 1 so that disk image becomes the boot disk. A digit moves the selected disk image to that drive, the same keys the Browse lists use. If the other drive already holds an image the two trade places. 0 unmounts it, the same as X. The digit of the drive it is already on does nothing, and digits do nothing on an empty drive. The cursor follows the image, and the line under the list says what happened (`Moved S7D2 to S7D3`, `Swapped S7D1 and S7D3`). E edits the URL on the selected drive. R opens the last twelve disks you mounted or booted and puts the one you pick on the selected drive. X clears the drive. D jumps to Browse Disks. Firmware 1.32 or later; before that a digit only moved the cursor.

![Recent Disks](https://a2cogs.com/docs/img/shots/rom/17b-recent-disks.png){width=80%}

The recent list is newest first. A name comes from Browse when the card had one, otherwise from the filename in the URL. Press 1 through 9 (0, A, B if there are more) or Return to mount. X forgets that row unless it is still mounted. Esc goes back. A Your Source row that no longer matches the saved Image Source is refused with `Your source changed or no longer available.` Factory Reset clears the list.

B turns the power-on **Boot Menu** on or off. Off (the default) boots drive 1 at once. On, the card shows **CoGS Boot Menu** for 5, 10, or 15 seconds (B cycles those times). Press 1 through 8, or move and press Return, to boot that drive. M opens the full CoGS menu. Up and Down pause the countdown so a cursor move cannot boot drive 1 under you. Holding a drive number through power-on still works when the countdown is off.

A change to a mount is live for GS/OS. ProDOS 8 needs a restart from the CoGS slot before it sees a new drive.

## Image/Audio Source

The catalog you see in Browse comes from a2cogs.com unless you point a source at your own share. This page has four slots: disks, audio, pictures, and CoGS Catalog Local R/W. Each is a base URL. One Image Manager share can fill all four. S scans the LAN for Image Manager shares and asks what to use the one you pick for: D, A, or P for one kind, C for the local catalog, B for disks, audio and pictures together, T for all four. D, A, P, and C edit a slot by hand, and X clears all four. Save a slot empty to remove it. When a share is saved, Browse grows a Y row for it, and Y opens on the share's folders when it has them.

![Image/Audio Source with all four slots set](https://a2cogs.com/docs/img/shots/rom/32-source-four.png){width=80%}

The fourth slot is the share that keeps a downloaded copy of the a2cogs.com disk catalog (Chapter 10). It can be the same share as the other three or a different one. The page shows what that share answered: a title count, or `no copy` with a line telling you to download the catalog in Image Manager first. With the slot set, Browse Disks has a C row.

> **Note.**
> Through firmware 1.41, C on this page cleared the slots. From 1.42 C edits the fourth slot and X clears.

Chapter 10 lists the file types Image Manager accepts and what it converts (MP3 to PCM, JPEG to SHR, disks as-is).

## Printing and Screenshot

**R** opens the Printing page, where you pick a network printer and set how pages are drawn. **S** opens the Screenshot page, which saves or prints the screen that was up when you opened CoGS Config. Chapter 17 covers both.

## Card Status

![Card Status](https://a2cogs.com/docs/img/shots/rom/07-card-status.png){width=80%}

Read-only. The top row has the firmware version and the card's ID (the same `ID XXXX-XXXX` as About / Update). Below it, link, address, mask, gateway, DNS, MAC, and whether the path is Ethernet or Wi-Fi. Public address if the lookup works. Clock sync (HTTPS waits on it). If Marinetti is up, a line for the GS address. The lower block is the card itself, free memory, temperature, the +5V rail (an estimate from the card's own sensor, shown with a ~; a meter on the slot will read within a few hundredths of it), uptime, and how it last booted. Come here first when something looks offline.

If the address row ends with `DUPLICATE`, another machine on your network is using the card's address. That happens with a static address that sits inside the range your router hands out. Give the card a different one on the Card IP page (Wi-Fi/Network, then I), or switch it to DHCP.

The card block and the ID show before any network exists, so a card fresh out of the box can be looked over here before you join Wi-Fi or plug in a cable. With no connection the page says so and points at Wi-Fi Setup, and the address rows stay empty until there is one.

## Clock & Time

![Clock and time](https://a2cogs.com/docs/img/shots/rom/18-clock-time.png){width=80%}

The card gets time from the network (NTP, or HTTP if NTP is blocked). TLS and HTTPS wait until that clock is set, so a Browse failure right after join can be "time not synced yet" rather than a bad catalog.

O sets the offset from UTC (`-5`, `+1`, `+9:30`). A turns auto-write of the Apple clock on or off when Wi-Fi connects. W writes the network time to the IIGS clock now (Y to confirm). On a machine with no clock the page still keeps the offset for the Local line.

## About / Update

![About / Update](https://a2cogs.com/docs/img/shots/rom/19-about-update.png){width=80%}

Firmware version and date, the services this card has, and the streaming faces. U opens the updater (Chapter 13). D opens the Support Snapshot, one screen with everything a support question needs: slot, host, firmware, the card's ID, link and address, clock source, uptime, memory (total free and the largest single block), pool and connection counts, and an Errs line that only appears when something has failed and names the cause. Take a photo of it and send it to info@a2cogs.com, or post it in #cogs on the Apple2Infinitum Slack.

The top line of the About page shows the card's ID, eight characters derived from the chip inside the card. It identifies this card if you ever write in for help, and the card sends it along with its firmware version when it talks to a2cogs.com so we can see how many cards are in use and which versions are out there. Nothing else is sent, and there is no account to create.

## Factory Reset

![Factory Reset](https://a2cogs.com/docs/img/shots/rom/21-factory-reset.png){width=80%}

X from the main menu, then Y to confirm. This clears saved Wi-Fi, clock prefs, boot and mount URLs, the recent-disk list, and all four Image/Audio Source slots. Browse goes back to a2cogs.com. Favorites stay; A on the Favorites page removes the entries shown for the current computer. It does not reflash the Pico and it does not change the firmware. There is no undo other than joining the network and mounting disks again.

# Disks

The card presents itself to the Apple II as a disk controller with several drives. Each drive holds a disk image that the card fetches over the network, block by block, as the computer reads it. This chapter covers where disk images come from, how to mount and boot them, how several drives work at once, and how writing to a disk works.

For the Apple /// catalog and the two SOS drives, see Chapter 18. The disk names and boot instructions below apply to the Apple II.

## Where disk images come from

Three places, all HTTP or HTTPS with range requests.

**The a2cogs.com catalog.** Read-only, boot-tested, about 2,400 titles. Browse Disks opens on it unless you have replaced the disk source. About half the rows are disk images of their own; the other half are programs that live inside a larger collection image and are listed by name so you can find them. The marks on each row (B, 8b, TR, MC, HD) tell you which is which and what Return will do. They are explained in *Reading the catalog* below. The catalog itself and about three quarters of its disk images are served from a2cogs.com. The rest fetch from where they are published: the Total Replay rows from its GitHub releases, and a few dozen from the Asimov mirror. Those titles need a path to that host as well, which on a home connection is not a distinction you will notice.

**Your own share.** A folder on a Mac running CoGS Image Manager (Chapter 10), or any web server that can serve the disk image files and a small catalog. Those disk images appear under **Your source** (Y), sorted into your own folders when the share offers them. They can be writable.

**A copy of the catalog on your own computer.** Image Manager can download the whole a2cogs.com disk catalog, about 2 GB, and serve it from your computer (Chapter 10). Browse Disks then has a **CoGS Catalog Local R/W** row (C) that opens the same hub and shelves as the catalog, read from your copy. Every disk on it is writable, so high scores, saved games and changes to a GS/OS volume stay. Requires firmware 1.42 or later.

The card does not keep a copy of the whole disk image. It fetches the blocks the Apple II asks for and remembers recent ones so a warm boot of the same disk image is fast.

## Browsing the catalog

From the card menu press 3, or open **CoGS Config** and choose Browse Disks. The hub and list keys are in Chapter 4.

L finds by name. Type part of a title. The list is the matches, same Return and digit keys as the A to Z list.

If the hub cannot be fetched (no path to a2cogs.com), Browse falls back for that session. With Your source saved it opens on your folders, or on the plain A to Z list of the share when the share has no folders to offer.

## Reading the catalog

Every row in Browse is a name on the left and a few marks on the right. The marks answer three questions: can this row boot, is it 8-bit or IIGS software, and is it a disk of its own or a program inside a bigger disk.

| Mark | Meaning |
|:-----|:--------|
| **B** | The image boots. Return makes it the boot disk and starts the machine from it. No B means a data disk: Return will not boot it, a digit key mounts it on that drive. |
| **8b** | 8-bit software (Apple II, II Plus, //e). Shown on a IIGS, where both kinds are listed. A //e or II Plus never sees IIGS-only rows, so the mark is not shown there. |
| **Dn** | Already mounted on drive n. Paints over 8b. |
| **TR** | A game inside Total Replay. |
| **MC** | A product inside one of the two MECC volumes. |
| **HD** | A program inside some other collection image (a 32 MB hard disk image from the What is the Apple IIGS? collection). |
| **V** | Box art or a title screen to view (IIGS, CoGS Config only). |
| letter | The category, on the A to Z, GS, 8-bit and Find lists. G game, C music and art, E educate and learn, T go online, S utilities and work, D demos. |

: Browse row marks

A row with no TR, MC or HD is a disk image of its own: an 800K game, a ProDOS floppy, a 32 MB hard disk volume. Return boots it if it has a B; a digit mounts it.

**Two-disk games (firmware 1.33 or later).** A GS game that came on two 800K disks is one row, named `... (2 disks)`: Deja Vu, Deja Vu II, Uninvited, Shadowgate, Keef the Thief, Silpheed, Chessmaster 2100, The Third Courier. Return boots disk 1 and puts disk 2 on D2 at the same time, so the game finds its second disk without a swap prompt. A digit puts disk 1 on that drive and disk 2 on the next one up. The picked page says where each disk went (`Disk 1 on D1, disk 2 on D2.`). If the next drive already holds something else, the card asks before replacing it: Y replaces it, N keeps that drive and tries the next, Esc leaves the other drives as they were (disk 1 is mounted either way). A disk 2 that is already on some drive stays there; the page says `Disk 1 on D1; disk 2 already online.` Recent remembers disk 1 only, so a set picked from Recent mounts disk 1 and the page says `Disk 1 only; Browse mounts the set.`; pick the row in Browse to get both. On older firmware these rows mount disk 1 only; put disk 2 on D2 yourself from Browse with a digit.

A row with TR, MC or HD is a program that lives inside a collection image. There is no separate disk for it. Return or a digit mounts the whole collection, and because one image holds many titles, every row from that collection shows Dn at once. After the mount you start the program from inside the collection. How depends on the kind:

| Collection | Tag | Return, then what |
|:-----------|:----|:------------------|
| Total Replay | TR | Boots Total Replay (8-bit). Find the game in Total Replay's own menu, or type its name there. |
| MECC Vol1, MECC Vol2 | MC | Boots the MECC volume (ProDOS, any Apple II). A letter jumps to that letter, L searches, or use the arrows. |
| 8-bit Games, System 6.0.4 and Free Games, Communications | HD | Boots the volume into GS/OS (IIGS only: these have a GS/OS SYSTEM folder). Open the volume in the Finder and double-click the program (on 8-bit Games, the game's folder under GAMES, PRODOSHACKGAMES or DISKBASEDGAMES). Communications has the CoGS link layer installed and already selected; Connect in the TCP/IP control panel and the comms programs go online through the card (Chapter 9). |
| 8-bit Eduware, 8-bit Creative | HD | Boots the volume (ProDOS, any Apple II). Pick from the launcher menu on the volume. |
| Odds and Ends, Audio and Utilities, Productivity and Graphics, Sports and Unreleased Games, Hardware Apps, Reading Writing and Maths, Social History and Computers, Board Games and RPGs, Adventure and Sim Games, Graphics & Animation, Action Games, Games with Path Mods, HyperCard | HD, no B | Nothing boots; the card says `Not a bootable image` and tells you to mount it with a digit. Boot GS/OS from another drive (System 6.0.4 from the catalog, or your own), press the digit on the row to put the collection on D2 through D8, and open the program's folder in the Finder. |

: What a tagged row does

The picked screen repeats this: after a TR or MC row it says `Then pick from its menu:` with the title you chose, so you know what to look for once the collection is up.

Names are the program's real title, not the folder on the disk. Defender of the Crown is listed as Defender of the Crown even though its folder is DOTC. Search (L) matches the title, not the folder name.

Some collection images stay single rows on purpose. Fonts, Music Library, Clip Art n Sounds and System Addons are libraries of files, not programs; mount them as a data disk and browse them in the Finder. Hyperstudio and the System Taifun boot volume are complete environments and are listed once.

**GS titles and 8-bit titles.** The hub's two machine rows split the catalog by what can run it. 8-bit titles (about 1,000) run on any Apple II, including a IIGS. GS titles (about 1,460) need a IIGS. An Apple II Plus or //e lists only the 8-bit half, so a MECC product or a Total Replay game shows there and the GS/OS collections do not. On a IIGS everything is listed and 8b marks the 8-bit rows. The 8-bit Games collection is GS-only despite its name: the games on it are 8-bit, but the volume itself boots GS/OS, so a //e cannot start it. Total Replay is the 8-bit copy of those games.

**Read-only.** Every catalog image is served read-only. Programs run, saves do not stick. A game that insists on writing a high score or a save file to its own disk needs a writable copy: the same title from CoGS Catalog Local R/W, or a disk image on your own share (Chapter 10). The MECC volumes on the catalog carry a one-byte patch to MECC's menu so its products start from the read-only mount. On that menu a letter jumps to the first title starting with it, the same letter again goes to the next, and L searches. Saving student records or a top-ten list still needs your own copy.

## Booting a disk image

Return on a Browse row does three things. It mounts the disk image on drive 1, it marks that mount as the boot disk, and it starts the computer from it.

The first time after you pick a new boot disk, the card may spend a few seconds opening the disk image while Wi-Fi finishes joining. If you just powered on, wait for **Card Status** to show an address before you decide the catalog is empty.

Holding a drive number through power-on boots that drive. If that drive is empty, nothing boots and the card menu opens instead, so a wrong digit costs you nothing. Holding M opens the menu. Both work the same on a //e and a ][+ as on a IIGS. The optional Boot Menu on Disk Drives (Chapter 4) lists the drives for a few seconds so you can pick without holding a key.

## How much memory a IIGS needs

Streaming a disk takes none of the computer's memory. The disk image stays on the network and the card hands over one block at a time. How much memory you need depends on the system and the program on the disk, the same as it would from a floppy or a hard disk.

| What you run | Memory |
|:-------------|:-------|
| The card menu (Wi-Fi/Network, Browse Disks, Disk Drives and the rest) | Any IIGS. The menu runs from the card. |
| 8-bit disks: Total Replay, MECC Vol1 and Vol2, 8-bit Eduware, 8-bit Creative, and rows marked 8b | Any IIGS. They run as they do on a //e. |
| A GS game on its own disk | Whatever the game was written for. Many early titles ran in 512K. Later ones want 1 MB or more. |
| A disk that starts GS/OS: `cogsall.2mg`, 8-bit Games, System 6.0.4 and Free Games, Communications | 1 MB at the least, which is Apple's minimum for System 6. |
| A collection with no B, opened from the Finder | GS/OS has to be running first, so 1 MB at the least, plus what the program wants. |
| **CoGS Config** and the CoGS Control Panel files | GS/OS at the Finder, so 1 MB at the least. |
| The audio player (Chapter 6) | 2 MB or more. |

: Memory on a IIGS

A ROM 3 has a little over 1 MB on the main board. A ROM 01 has 256K on the main board, so it needs a memory card for anything that starts GS/OS. A 1 MB card brings it to 1.25 MB, which starts GS/OS and opens **CoGS Config** but is not enough for audio. A 4 MB card covers everything in this manual.

On a IIGS with less than 1 MB, a disk that starts GS/OS loads for a while and then stops with a box that says `Sorry, system error $0201 occurred while loading the desk accessory ControlPanel`, or a line like it, and a Restart button. `$0201` is GS/OS reporting that it has run out of memory. The card is working and nothing is damaged. Hold M through power-on to open the card menu, then boot an 8-bit disk. The 8-bit Games collection will not help here, because that volume starts GS/OS. Total Replay has the same games and runs on any IIGS.

## Several drives at once

Most slots present eight drives, D1 through D8. Slot 3 presents four. GS/OS and ProDOS 8 2.x (2.0.3 and later, including 2.4) see all eight on any Apple II. ProDOS 8 1.x sees D1 and D2.

The eight belong to the card, not the computer. Other disk devices (a CFFA in another slot set to Your Card, a Floppy Emu on the disk port, the built-in drives) add their own drives on top, and GS/OS mounts them all. ProDOS 8 is the tighter one. It holds fourteen devices in total, two per slot, and places a card's third and later drives into slots that have no disk device of their own, so with several cards full of images a ProDOS 8 program may not reach every drive that GS/OS shows.

D1 is the boot disk when the computer starts from the card. D2 through D8 are extra volumes. On a IIGS they show up on the Finder desktop once GS/OS has seen them. Mount a data disk from Browse with a digit, type a URL on Disk Drives with E, or press R on Browse (under Featured) or on Disk Drives for the last twelve disks you used. A pick from Your source or from the local catalog lands on that list too, marked `yours` or `local`. If you later change or drop the share, picking it from Recent does not mount it. The card says the source changed or is no longer available.

One disk image, one drive. The card refuses a second mount of the same URL. To move an image, select its drive on Disk Drives and press the number of the drive you want it on (firmware 1.32 or later). If that drive is taken, the two images trade places. On older firmware, eject or clear the first drive and mount it again on the other.

The same disk from two places is the other case, and a title streamed from a2cogs beside its own copy in the local catalog is the commonest way to meet it. The card compares URLs, so a copy of SYSTEM.DISK on your share and the one on a2cogs look different to it, and before firmware 1.41 both mounted and GS/OS put up "There are two disks named SYSTEM.DISK", with Eject on that dialog freezing the Finder. From 1.41 the card reads the disk's own volume name as the drive comes up and holds the second one empty for the session. Browse tells you at the pick: "Same name as drive 3:" with the disk's title, "Its volume SYSTEM.DISK is on D3.", whether the drive you picked kept its old disk or stays empty, and "Clear D3 on Disk Drives (X) first." A Disk Drives pick by URL or from Recent says "S5D5 not set: same name as S5D3." on the note row. If both names were already in the card's memory at power-on, the second drive's row shows "Same name as D3: SYSTEM.DISK (held)" when you select it. Clear the drive that has the name, or pick a different disk. A pick the card refuses is undone, so the drive keeps whatever it had before.

Eject in the Finder (drag the disk to the trash, or Eject on the Disk menu) unmounts the disk image from the card. The drive goes empty on Disk Drives and in Image Manager and stays empty across a reboot, the same as pressing X on its row.

Shut Down does not. GS/OS's Shut Down ejects every removable disk on its way out, the card's drives included, and firmware before 1.29 took that as eight Finder Ejects and emptied the drives, so the next power-on landed in the CoGS menu with nothing to boot. From 1.30 the card waits to see what follows an eject. After a Finder Eject the GS looks at the drive again straight away and the mount is removed; after a Shut Down the next thing the card hears from the GS is the next boot, and the drives come back as they were. The power switch, Control-Reset and the Restart button on the "You may now switch off" screen all count as that boot, in any slot. Requires firmware 1.30 or later; the fix is partly in the card's slot ROM, so an update from About / Update brings it with it.

The Restart button had a second problem, fixed in 1.31: after Shut Down + Restart the Desk Accessories menu had no CoGS Config until the next power cycle. That Restart does not reset the cards, so the card still believed its desk accessory was installed. From 1.31 the card sees GS/OS start up again and installs it into the new session, and it does this only for a GS/OS start, so launching a ProDOS 8 program from the Finder and coming back does not give you two copies in the menu.

You can change drives from **CoGS Config** while the desktop is up: open the CDA, press X on a drive, mount something else on it, and Esc back to the Finder. GS/OS first sees the old disk leave the drive and takes it off the desktop, then sees the new disk and puts it on. That holds for any number of drives changed in one visit, so you can empty several and refill them in a different order without the Finder asking you to rename a disk. A drive that stays empty shows no icon. Requires firmware 1.26 or later.

A disk image from your own share also follows the share. If the share turns its **Writable** switch off, the disk's lock badge appears on the desktop within a few seconds of the desk being idle, and clears the same way when the switch comes back on. If the share stops answering (Stop Sharing, the Mac asleep, Image Manager quit), the card empties that drive after about fifteen seconds and the Finder dims the icon like an ejected floppy. Drag the dim icon to the Trash to clear it. Starting the share again does not put the disk back; mount it again from Recent or Your source.

The Finder reads every mounted volume's Icons folder when it starts. On a IIGS with the standard 1.25 MB, several volumes with large icon files (some hobbyist collections carry one) can be more than the Finder has room for, and the last volumes to arrive show generic icons or the Finder reports it is out of memory. Mount fewer of those at once, or take the icon file off your own copy of the image; GS/OS falls back to its built-in icons.

Some images boot but do not mount on the GS/OS desktop: 5.25 game disks with their own loader, DOS 3.3 disks, anything that is not a ProDOS or HFS volume. After you mount one, Disk Drives says so (`Not ProDOS/HFS. GS/OS can't mount it;` or `DOS 3.3 disk. GS/OS can't mount it;`) and tells you to boot it instead: Return on its row makes it D1, then restart. GS/OS's own reaction to such a disk is the "not a recognized disk" dialog; Eject there unmounts it from the card too.

> **Tip.**
> A title that wants a data disk in drive 2 is a Browse pick on the program, Return, then Browse again and press 2 on the data disk image.

## Your own disk images

Share a folder with CoGS Image Manager and save that URL as the disk source (Chapter 10). Browse then has a Y row. Those disk images boot the same way catalog disk images do. Image Manager does not convert disk files. Drop `.2mg`, `.po`, or `.hdv`.

With a writable share, the card saves changes in the disk image on your computer. The last blocks can still be on their way when a program says it has finished. Leave the computer and share running for a few seconds after a save. If a save fails, see Last Session in Chapter 14. Keep a copy of anything you care about. The card does not grow a disk image and does not create a new file. It only writes blocks inside a disk image that already exists.

## Writing to a disk

Catalog disk images from a2cogs.com are read-only. The Finder may try to write a desktop database. That write does not stick, and it is harmless.

A writable share accepts those writes, and so does the local catalog. The first write to a local catalog image marks it **Yours (Local)** in Image Manager, and from then on a sync leaves that file alone (Chapter 10). If you replace a disk image file on the share with another file of the same size and the same name, the card may keep serving the old blocks until you wipe its cache from the USB console (the `w` key) or power the card off long enough to lose that cache. Prefer a new name, or a new size, when you replace a file.

## Disk image formats

The card serves ProDOS-order disk images.

| Kind | Typical name | Notes |
|:-----|:-------------|:------|
| 2MG | `.2mg` | Header plus ProDOS blocks. Usual GS/OS size. |
| PO | `.po` | Raw ProDOS order. |
| HDV | `.hdv` | Same as PO under another name. |

: Disk image formats the card serves

Volume size is up to 32 MB per disk image. DOS 3.3 and nibble disk images are not supported. A file that is not a ProDOS volume will not show a B and will not boot.

# Audio (IIGS)

On an Apple IIGS the card plays music and internet radio through the computer's Ensoniq sound chip. The player is part of **CoGS Config** and works from the GS/OS desktop or from any program that allows the Desk Accessories menu. This chapter covers the audio catalog, the player controls, internet radio, and background play.

![Browsing the audio catalog](https://a2cogs.com/docs/img/shots/gsos-cda-01-browse-audio.png){width=80%}

Audio is IIGS only and needs GS/OS and the desk accessory. The Browse Audio row is not on the card's startup menu, and an 8-bit machine never shows it; it appears in **CoGS Config** after the Finder is up. Wait about ten seconds after the desktop appears, then open the Desk Accessories menu.

The player needs a IIGS with 2 MB or more of memory. On a ROM 01 with a 1 MB card (1.25 MB in all) the catalog opens and Play ends with `Player failed: not enough memory.` Disks and the rest of the menu are not affected.

## Opening the player

1. From the Finder (or from a program that yields), hold Ctrl-OpenApple and press Esc.
2. Choose **CoGS Config**.
3. Press 4 for **Browse Audio**, or choose it with the arrows and Return.

You do not put Tool 226 or Tool 219 in `System:Tools`. The card supplies them when play needs them. They stay loaded until you restart.

## The audio catalog

Browse Audio opens on **What do you want to hear?**

| Key | Shelf |
|:----|:------|
| S | SoundSmith misc |
| D | Demos and scene |
| P | Pop covers |
| H | Holiday |
| M | PCM songs |
| A | All tracks A to Z |
| L | Find by name (searches the a2cogs catalog) |
| Y | Your source, when you have saved an audio URL |
| R | Internet radio |
| C | Podcasts |

: Browse Audio hub

Y opens on the share's folders that hold audio, then All tracks A-Z and Find (Chapter 10).

![Your source on the Audio hub](https://a2cogs.com/docs/img/shots/rom/24-your-source-audio.png){width=80%}

PCM tracks and SoundSmith songs both just play. You do not pick an engine. The list footer tells you PCM is streamed audio and SoundSmith is DOC.

Your own folder uses the same Image Manager share as disks (Chapter 10). Drop an MP3, WAV, or the other formats that chapter lists. Image Manager converts each one to the PCM the player wants. If those files are skipped, open **Conversion tools...** in Image Manager and Copy the ffmpeg line. Save the share URL on the Audio slot of **Image/Audio Source**.

## Playing a track

![Now playing](https://a2cogs.com/docs/img/shots/gsos-cda-02-now-playing.png){width=80%}

Return on a track starts it. The Now Playing page shows the title, time, and volume bar.

| Key | Action |
|:----|:-------|
| Space | Pause and resume |
| Esc | Stop |
| Plus or minus | Volume, the IIGS system volume |
| N / P | Next or previous in the list or playlist |
| . / , | Skip about 15 seconds, catalog tracks |
| B | Keep playing after you leave the desk accessory |
| E | Bass and treble |
| G | Graphic equalizer |

: Player keys

Mark tracks in the list and press Return to play the marked set in list order, or S to shuffle that set.

A SoundSmith song picked on its own loops, the way a SoundSmith player does. In a shuffled or marked queue it plays once and the queue moves on. The player shows `Length m:ss  once` on that row while it plays. A PCM track ends when the file ends in either case.

## Volume and equalizer

![The graphic equalizer](https://a2cogs.com/docs/img/shots/gsos-cda-04-graphic-eq.png){width=80%}

The card's + and - keys are the same volume the IIGS Control Panel uses. A change you make here is the system volume.

E opens bass and treble. G opens eight bands from 60 Hz to 10 kHz, each in 2 dB steps. Esc leaves the equalizer and keeps the settings for the session.

Play forces the IIGS to Fast for the session and puts your System Speed back when you stop. Leave System Speed on Fast if you want the rest of the machine that way too.

Stereo tracks play in stereo when a stereo card is present and the machine is fast enough. On a stock IIGS, high-rate stereo is mixed down to mono so it does not drop out. An accelerator keeps real stereo.

## Internet radio

![Internet radio](https://a2cogs.com/docs/img/shots/gsos-cda-05-internet-radio.png){width=80%}

R on the audio hub opens the station list. Search from that list. Play is the same Now Playing page. The card decodes the stream. Buffering shows as the load bar filling before sound starts.

When a station sends the name of what it is playing, Now Playing shows it under the station's name and changes it with each song. Most stations send artist and title. A long one takes a second line, and anything past 76 characters is cut. A station that sends nothing, or only its own name, says `Live stream` there.

## Podcasts

Press **C** in Browse Audio. Pick a show from **Top shows**, browse by genre or use **Find by name**. Press Return on a show to list its episodes, then Return on an episode to play it. Firmware 1.54 fixes a problem displaying show names longer than 29 characters.

## Playing in the background

B from Now Playing leaves **CoGS Config** and keeps the music going. Open **CoGS Config** again and you land on Now Playing, not the hub. S stops. Esc goes to the main menu with the music still playing (firmware 1.32 or later), so Browse Disks, Disk Drives, Clock and Card Status work while you listen; the Browse Audio row reads Now Playing and brings the player page back. Q leaves the music playing and closes **CoGS Config**. Browse Pictures and box art work while the music plays (firmware 1.32 or later); the card fetches the still over a second connection and keeps the stream going. Firmware updates still wait until the music stops. A program that takes the sound chip for itself will interrupt playback. Stop from the player before you launch something that needs the Ensoniq.

Stop the player before you launch a ProDOS 8 program from the Finder, too. Background play runs on the toolbox, and switching to ProDOS 8 shuts the toolbox down. With the player running, that switch fails with a system error ($0201) and the computer has to be restarted. GS/OS programs are not affected. Total Replay is a ProDOS 8 program.

## Sound tools

Programs that call Tool 226 (PCM) or Tool 219 (SoundSmith) work on a boot disk that does not have those files, once the card has loaded them. They stay in memory until restart. You do not copy them onto every boot volume.

# Pictures (IIGS)

The card serves box art and title screens for the disks in the catalog and shows them on the IIGS in Super Hi-Res, HGR, and double hi-res. This chapter covers viewing the picture for a disk, browsing the picture catalog, and running a slideshow.

Pictures, like audio, are IIGS only and run from **CoGS Config** after the Finder is up. The Browse Pictures row is not on the card's startup menu. Wait about ten seconds, then Ctrl-OpenApple-Esc and choose **CoGS Config**. Press 5 for **Browse Pictures**.

## Box art for a disk

From Browse Disks, press V on a row that shows a V. The still opens in the viewer. Esc or Return leaves it and you are still in Browse Disks.

That is the fast way to see whether a title is the one you meant, without leaving the disk list.

## The picture catalog

Browse Pictures opens on **What do you want to see?**

| Key | Shelf |
|:----|:------|
| B | Box art |
| T | Title screens |
| S | SHR 320 by 200 |
| H | HGR 280 by 192 |
| D | DHGR 560 by 192 |
| A | All pictures A to Z |
| L | Find by name (searches the a2cogs catalog) |
| Y | Your source, when you have saved a pictures URL |
| M | Misc scanned images, by week |

: Browse Pictures hub

Y opens on the share's folders that hold pictures, then All pictures A-Z and Find (Chapter 10).

![Your source on the Pictures hub](https://a2cogs.com/docs/img/shots/rom/25-your-source-pictures.png){width=80%}

Return or V opens the still. N and P walk the list. Esc returns to the list.

M is its own store (scanned pictures grouped by week), not part of Find or the A to Z index. Open a week, then N or P to the next week. L from the week list searches every week.

The same pictures are on the web at a2cogs.com/catalog. There every picture has a **Download for the Apple II** link that saves it as a single file, and each week has one that saves the whole week as a ProDOS disk image.

## Slideshow

S on a list starts a show. With nothing marked it runs the whole folder from the row you are on to the last picture, fetching the later pages as it goes, so the full A to Z plays through without stopping at a page edge. Inside a week of scanned images the show keeps going into the next week when the current one ends, so S on week 01 runs every scanned image the card knows about (the prompt gives the count). Mark stills with Space first and the show walks the marks instead. The prompt before the show says which it will do. At the prompt, Return plays the show once. L repeats it. After the last picture the show starts again from the first mark, or from the row you started on, and keeps going until you press Esc. Esc stops it and puts you back on the list, on the page the show reached.

## Picture formats

The viewer speaks SHR, HGR, and DHGR. Those are the three format rows on the hub. 3200-color stills are not shown. An 8-bit machine does not have this menu.

Your own stills use the same Image Manager share (Chapter 10). Drop a JPEG, PNG, or the other formats that chapter lists. Image Manager converts each one to a 320 by 200 SHR. If those files are skipped, open **Conversion tools...** in Image Manager and Copy the python3 line. Save the share URL on the Pictures slot of **Image/Audio Source**. Native `.shr` files go through as-is. To have the converted pictures as files on the Apple II, make a pictures disk (Chapter 10).

# The Game Room

The Game Room is a lobby at `lobby.a2cogs.com` that pairs two players of the same game and carries their moves between them. With a CoGS card in each machine, two Apple II owners anywhere play each other head to head. This chapter covers what the lobby does, how to start a network game, room codes, the leaderboard, and the two games that use it: a card game that takes turns, and Doom.

Requires firmware 1.34 or later. Doom requires 1.36 or later.

## What the lobby does

A game that supports the Game Room has a network play option in its own menu. When you choose it, the game asks the card to join the lobby under your name. The lobby holds you in a queue until a second player of the same game arrives, then seats you both at a table. From that point the two copies of the game run in step. Each move you make goes through the card to the lobby and on to the other machine, and theirs come back the same way. When the match ends, or either player leaves, the table closes.

A turn-based game sends a line per move. A real-time game such as Doom keeps one connection open for the whole match and sends every player's controls many times a second; the card carries that too, and the game runs at the pace of the slower machine.

Nothing is installed on the Apple II for this, and nothing runs on a Mac or PC. There are no accounts. The card does the HTTPS; the game talks to the card through its slot.

Each player sees only their own screen. In a card game your hand is on your machine and theirs is on theirs; the lobby carries moves, not hands.

## Starting a network game

The exact menu item is the game's. In Milestones 2000 it is **Network Game** on the **Game** menu.

1. Make sure the card is online. The card menu's status line shows the link and an address (Chapter 4). A game started before the card has joined Wi-Fi tells you it cannot reach the lobby.
2. Choose the game's network play item and type a name when asked. Up to 12 characters; the other player sees it.
3. Wait. The game shows that it is waiting for an opponent. When another player of the same game joins the lobby, play begins and the game shows their name.
4. A click or Esc while waiting leaves the queue. If nobody has joined after an hour the game gives up on its own.

The lobby page at `https://lobby.a2cogs.com/` shows who is waiting and who is playing, per game. Open it in any browser to see whether someone is at the table before you boot.

## Playing with a friend

Without a code you are in the public queue for your game and play the next person who shows up. To play a particular person, agree on a room code (letters and digits, up to 16) and both enter it. Players with the same code match only each other.

How you enter the code is up to the game. Milestones 2000 needs no code and no file to play the public queue. To play a friend, you each create a text file named `MSNET` in the same folder as the game, with one line, the word `code` followed by a space and the code you agreed on, for example `code ROB-JOE`. Any letters and digits work. The catalog copy is read-only, so make the file on your own copy of the game. A game may ask for the code in a dialog instead.

## The leaderboard

A game can send results to the lobby when a match ends. Milestones 2000 sends your rally score and, if you won, a win. The lobby keeps the best score per name and adds up the wins. The lobby page links each game to its leaderboard; Milestones' is at `https://lobby.a2cogs.com/top?g=milestones`.

Names are whatever players type, so two people with the same name share a row. Pick something distinctive if that matters to you.

## Milestones 2000 Network Version

Ken Franklin's Milestones 2000 (1990), the Mille Bornes card game for the IIGS, is the first game on the Game Room. It is in the disk catalog as **Milestones 2000 Network Version**, a 32 MB hard drive image that boots GS/OS straight into the game. Boot it from Browse Disks (Chapter 5), then **Game**, **Network Game**.

![Milestones 2000: the Network Game item](https://a2cogs.com/docs/img/gameroom-milestones-menu.jpg){width=70%}

The rules are the original game's. Drive to the checkpoint (1500 km, or 2000 if you choose to extend when you reach 1500), hand out flat tires and speed limits, play a safety as a coup fourre when it answers a hazard just played on you. A rally runs to 5000 points over several hands. Your opponent's name shows in the hazard messages ("Rob has a flat tire") and on the score sheet in place of the computer's.

![Milestones 2000 in play against a remote opponent](https://a2cogs.com/docs/img/gameroom-milestones-play.jpg){width=70%}

Without a card, or when nobody comes to the table, the game plays against the computer as it always did.

> **Note.**
> The catalog copy of the game is served read-only, like every catalog disk (Chapter 5). The Hall of Fame and the saved game do not persist between boots, and the game asks your name each time it starts. Copy the game to a writable volume if you want those kept.

## Doom

Doom for the IIGS is Webifi's port of id Software's game to an accelerated IIGS. The Game Room version is in the disk catalog as **Doom CoGS Deathmatch**, a bootable hard drive image. It needs an accelerator (a TransWarp GS, a ZipGS or an AppleSqueezer) and a card on firmware 1.36 or later. Boot it from Browse Disks, open the menu with Esc, and pick **Network Game**.

![Doom's main menu with Network Game](https://a2cogs.com/docs/img/doom-menu.png){width=70%}

The Network Game page is in Doom's own menu style. Left and right change a row, up and down move the skull, Return on **FIND PLAYERS** starts the join.

- **GAME**: Deathmatch or Cooperative.
- **SKILL** and **MAP**: the five skills and E1M1 to E1M9 of the shareware episode.
- **MONSTERS**: on or off. A deathmatch has no monsters whatever this row says; the row counts in a cooperative game.
- **YOUR NAME**: up to 8 letters, shown to the other player and on the leaderboard. Blank is DOOMGUY.
- **ROOM CODE**: blank for the public queue, or a code you and a friend both type.

![The Network Game page](https://a2cogs.com/docs/img/doom-page.png){width=70%}

The join reports under the page: the slot the card is in, joining the lobby, `ATTEMPTING TO FIND ALL PLAYERS...`, then `FOUND ALL PLAYERS.` and the level loads on both machines at once. Esc backs out at any point. The first player's choices are the game both machines play, whatever the second player's page said.

In a deathmatch the status bar counts frags where the ARMS box was, and the intermission at the end of the level is Doom's deathmatch one, a row per player under the names you typed. Both machines post frags and the win to the leaderboard at `https://lobby.a2cogs.com/top?g=doom`. In a cooperative game the two of you start side by side and the bar is the usual one.

![The deathmatch intermission](https://a2cogs.com/docs/img/doom-intermission.png){width=70%}

**END GAME** in the menu leaves the match and returns to Doom's title; the other player sees "the other player left the game" and returns to the title on a key. **QUIT** does the same and exits Doom. If the other machine's moves stop arriving for 30 seconds, or a move cannot be recovered, the game ends with a message rather than hanging.

Both machines run at the pace of the slower one. The game is Webifi's; the second player and the network are described, with the source, at `https://github.com/rperissi/iigs-doom`.

## Games with their own servers

Not every network game goes through the lobby. Some authors run a server of their own and use the card only for the connection, the way a program on a modern machine opens a socket. The card does the DNS lookup and the TCP connection on the game's behalf, so the game needs no TCP/IP stack and no driver of its own.

**Independence** (Scott Whitney, Whitney Design Labs, 2026) is the first of these in the catalog. It is a graphic text adventure for a 128K Apple IIe or a IIGS, one 800K bootable image under Games in Browse Disks. Boot it from the card and the game finds the card in its slot by itself. Parties that set out east sign a register wall on the author's server with their names, their route (river or road) and their days, notes can be left in a room for the next player, and the game shows a count of who has gone before. Without a network the game is single-player and complete. The game writes saved games to its own disk, so a saved game needs a writable copy of the image on your share (chapter 10, Image Manager); the catalog copy is read-only.

The author's server, trail-net, is a small plaintext protocol on TCP port 6502 and is published under the MIT licence at `github.com/WhitneyDesignLabs/trail-net`, with the Apple II drivers for the CoGS card, an Uthernet II and a Super Serial Card relay. The lobby page at `https://lobby.a2cogs.com` shows the wall's count beside the lobby games.

## FujiNet tables

The FujiNet community has a lobby of its own at `lobby.fujinet.online`, with multiplayer games for the Apple II played against Eric Carr's servers. Five of them are in the disk catalog as CoGS builds: **5 Card Stud (FujiNet)**, **Texas Hold'em (FujiNet)**, **Fujitzee (FujiNet)** (a dice game in the Yahtzee family), **Battleship (FujiNet)** and **Fujirkle (FujiNet)** (Rich Stephens' Farkle). Type `FujiNet` in the catalog search to list the set. Each is a 140K ProDOS disk that boots on a //e or a IIGS from Browse Disks and needs nothing else.

The game programs are the FujiNet community's, unchanged. They are written against fujinet-lib, the library FujiNet programs use to talk to their device, and these copies were built with a version of that library that talks to a CoGS card instead. The card does the HTTPS and the JSON; the game sees the same answers it would from a FujiNet. A CoGS owner and a FujiNet owner at the same table are playing the same game.

![5 Card Stud at the six-bot table, with another player seated](https://a2cogs.com/docs/img/fujinet-5card.png){width=70%}

Boot the disk, type a name when asked (it is shown to the other players), and pick a table. Each game has AI rooms, where bots fill the other seats and a hand starts as soon as you sit, and open tables for people. The table screen refreshes itself; the keys are on the screen.

![Fujitzee, your turn](https://a2cogs.com/docs/img/fujinet-fujitzee.png){width=70%}

The games keep your name (and their own settings) in a FujiNet "app key", which these builds store as a small file on the game's own disk. The catalog copy is read-only, so from the catalog the name is asked at every boot. For a copy that remembers you, download the disk from `https://a2cogs.com/download/` and put it on a writable volume, a CIM or a share (chapter 10, Image Manager), and boot it from there. The games' FujiNet-only extras (a server address handed over by their lobby program) are not used; pick the table from the game's own list.

![Battleship, waiting for players at High Seas](https://a2cogs.com/docs/img/fujinet-battleship.png){width=70%}

Two more FujiNet games, Royal Game of Ur and Syn-Ack Wire, talk to their servers over a raw TCP socket rather than HTTPS and are not in the catalog yet.

## Other games

The lobby does not know the rules of any game, so any two-player game can use it once its author adds network play: card games, board games, word games and turn-based strategy on the IIGS or an 8-bit Apple II over the turn-based tier, and lockstep action games over the real-time one Doom uses. Games appear in the catalog and on the lobby page as they arrive. The Technical Reference describes the lobby for developers, and the developer kit at `github.com/rperissi/cogs-gameroom` has the Milestones network code as a worked example.

# Using the Card from GS/OS

On an Apple IIGS running GS/OS the card is also present on the desktop. This chapter covers **CoGS Config**, the CoGS device in the Control Panels window, the CoGS Status desk accessory, and using the card as the network interface for Marinetti. CoGS Web, the web browser, is Chapter 11, and CoGS Community Messenger, the chat, is Chapter 12.

Everything in this chapter needs GS/OS running, and GS/OS needs a IIGS with at least 1 MB of memory. Chapter 5 has the amounts for each kind of disk.

![The CoGS control panel](https://a2cogs.com/docs/img/shots/gsos-02-cdev.png){width=80%}

## CoGS Config

The card installs a classic desk accessory named **CoGS Config**. It is not a file on the boot disk. About ten seconds after the Finder desktop settles, it appears in the Desk Accessories menu (Ctrl-OpenApple-Esc).

If you open that menu too early, **CoGS Config** is not there yet. Leave the menu, wait at the desktop, and open it again. Sitting in the Desk Accessories list will not install it. The card needs the machine to be polling the slot, and the list is a modal that stops that.

The pages inside **CoGS Config** are the same card menu as Chapter 4, plus play for audio and pictures. Use this face for Browse Audio, Browse Pictures, Network Tools, and everyday disk work while GS/OS is up.

> **Warning.**
> An older file named `COGS.CDA` ("CoGS Config Console") in `System:Desk.Accs` predates the card-installed accessory. Delete it. Two CoGS entries in the menu fight each other, and the file one is the obsolete face.

## The CoGS Control Panel device

The **CoGS** CDev lives in `System:CDevs` on a boot volume. It is a file. The ready-to-boot disk `cogsall.2mg` already has it. The install kit `cogsutil.2mg` has it for copying onto your own boot disk. `Read.Me` on the kit lists the destinations. The kit's `Drivers` folder holds `ASSDDriver` for an AppleSqueezer SD card (Chapter 14).

Open **Control Panels** from the Apple menu and choose **CoGS**. The panel is the GS/OS home for status and a few settings. You do not need it for the card to work. **CoGS Config** is enough for disks, audio, and Wi-Fi.

## The CoGS Status desk accessory

**CoGS Status** is a new desk accessory in the Apple menu, file type for `System:Desk.Accs`. It is a small live-status window (link, address, clock) over whatever you are running. Config stays in **CoGS Config** or the CDev.

## Marinetti

![Marinetti link layer setup](https://a2cogs.com/docs/img/shots/gsos-05-marinetti-linklayer.png){width=80%}

The card is a slot-native alternative to an Uthernet II for the Marinetti TCP/IP stack. Existing Marinetti programs then run over the card.

1. Copy the CoGS link layer into `System:TCPIP` from `cogsall.2mg` or the install kit.
2. Open the **TCP/IP** control panel.
3. Set the link layer to **CoGS** and Connect.

The IIGS gets its own address on the LAN (the card is a second host). **Card Status** shows an LL line with that address when the link layer is up.

The link layer rides whichever connection the card is using. With the Ethernet cable in and an address on it, Marinetti's frames go out the wire and the GS shows up on your router as its own device with its own MAC address (`06:A2:...`). On Wi-Fi the GS shares the card's radio address and the router tells the two hosts apart by IP. The choice is made when Marinetti connects; plugging or unplugging the cable mid-session is a disconnect to the GS stack, so Disconnect and Connect again.

> **Warning.**
> Give the GS a different address from the card. If both use the same numbers, each stack resets the other's connections. DHCP on both, or a static on the GS that is not the card's static, is fine.

Spectrum, browsers, mail, and other Marinetti programs then use the card. They do not need a change.

The streamed GS/OS volumes that carry Marinetti also carry the CoGS link layer, the CDev, and the status desk accessory: `cogsall.2mg`, the Communications collection, the Demoscene GS/OS volume, and the GS FLY disk. They come up with CoGS already chosen as the link layer and DHCP on, so after booting one from the catalog you open the TCP/IP control panel and click Connect. On the Communications volume the Comms folder (Spectrum, SAFE2, SAM2, SNAP, VNCview) then goes straight online. The catalog is read-only, so anything you change in TCP/IP lasts until the next restart, when the volume's own defaults come back. The CoGS Boot Disk family (cogsall, cogsasq, GS FLY) has a Read.Me at the root that lists what is on the volume; Teach is there too, so it opens with a double-click.

Link layer 1.4 (on `cogsall.2mg` and the util kit) pairs with firmware 1.26 or later. Inbound frames wait on the card until the link layer asks for them, so a busy desktop (Finder polling the drives, a disk streaming) can no longer lose them. Telnet bursts and FTP directory listings that used to time out arrive. An older card still works with 1.4 (it falls back to the old path), and an older link layer still works on 1.26.

1.4 also fixes a crash with 1.3 when streaming audio from CoGS Config and a Marinetti connection were up at the same time; the two shared the card and stepped on each other. If you copied the 1.3 link layer onto your own GS/OS disk, copy `TCPIP/COGS` from the util kit over `System:TCPIP:CoGS` and reboot. The TCP/IP control panel's Link Layer menu shows the version. Nothing on the card changes for this.

The link layer's **NAT** option puts the GS behind the card's own address instead of giving it a LAN address. Use it when your router will not hand out a second lease to the card. Programs that tell the other end their own address (an FTP client in active mode, for example) will not work through NAT; use passive mode where the program offers it.

## The ready-to-boot disk

`cogsall.2mg` from the Downloads page is a GS/OS volume with the CDev, the Status NDA, and the Marinetti link layer already in place. Boot it from the card (Browse, or a saved boot disk). The card still installs **CoGS Config** itself. You do not add a CDA file to that disk. `CoGS.Web`, the web browser (Chapter 11), is at the top level of the disk, and **CoGS Messenger** (Chapter 12) is in the Apple menu. The disk is set up to print through the card: `CoGS.Card` and Apple's ImageWriter driver are in `System:Drivers`, and ImageWriter on CoGS.Card is already chosen in **DC Printer** (Chapter 17).

It is a lean System 6.0.4 (fewer inits, fonts and desk accessories than a full install, so it boots quickly through the slot), but its `System:Tools` folder is complete. That is deliberate. The volume streams read-only, so you cannot drop a missing tool onto it the way you would on your own disk. Boot cogsall, mount another volume from Browse or **Disk Drives**, and a program on that volume finds the tool it asks for.

| On cogsall | Tool sets |
|---|---|
| Apple System 6.0.4, every set | 014 to 023, 025 Note Synthesizer, 026 Note Sequencer, 027, 028, 029 ACE, 032 MIDI, 033 Video Overlay, 034 TextEdit, 035 MIDI Synth, 038 Media Control |
| Networking | 054 Marinetti 3.0, 056 Time Zone, 128 HashTool, 130 HTML Tool, 131 FTPTool, 132 Undo Manager |
| Music players | 219 SoundSmith, 220 NoiseTracker, 221 NinjaTracker, 222 NinjaTrackerPlus |

GS/OS reads a tool file only when a program asks for that tool, so the full folder costs nothing at boot. Tool226, the CoGS stream tool, is not a file on the disk; the card installs it when you play. A program that asks for a tool that is not in this list (a 1987 speech tool a particular game shipped with, for instance) still needs that tool on a volume you can write to. Mount the game's own volume, or build a disk of your own with Image Manager and boot that instead.

# Sharing Your Own Disks

The CoGS Image Manager is a program for your Mac that shares one folder, subfolders included, with the card over your local network. The folder can hold three kinds of files: disk images, audio, and pictures. Image Manager converts the modern audio and picture files so **CoGS Config** can play and show them. Disks appear under Browse Disks, tracks under Browse Audio, stills under Browse Pictures, all as **Your source**.

Image Manager can also keep a copy of the whole a2cogs.com disk catalog on your computer, with every disk in it writable. That is **CoGS Catalog Local R/W**, covered later in this chapter.

![The CoGS Image Manager](https://a2cogs.com/docs/img/shots/imagemanager-iigs-theme.png){width=100%}

## Installing the Image Manager

Download **CoGS Image Manager** from a2cogs.com (the Downloads page points at the current build). Open the `.app`. There is no installer and nothing is copied into `/Applications` unless you drag it there yourself.

The first time macOS may refuse an unidentified developer. Control-click the app, choose Open, then Open again.

The window has two looks, switched with the **8-BIT** and **IIGS** buttons in the title bar. IIGS is the platinum Finder look; 8-bit is green phosphor text on black, in the style of a II+ or IIe screen. The choice is appearance only and is remembered between launches. Nothing about what is shared or how the card sees it changes.

![The 8-bit look](https://a2cogs.com/docs/img/shots/imagemanager-8bit-theme.png){width=100%}

Disk images work with no extra software. Audio and picture conversion use tools on the Mac. Image Manager does not install those for you. It shows a **Conversion tools** sheet with the commands and a Copy button.

## Tools for conversion

Open **Conversion tools...** in the title bar, or Help > Conversion Tools. The sheet also opens the first time you launch Image Manager if ffmpeg or the picture converter is missing. Yellow skip lines in the file list open the same sheet.

Each row is Ready or Need. Copy the Need line, paste it in Terminal, wait until that command finishes, then click **Recheck**. You do not have to quit Image Manager. Disks stay Ready with nothing extra.

Image Manager looks in `/opt/homebrew/bin` and `/usr/local/bin` first, so Homebrew's copies are the ones it will see. Apple's `/usr/bin/python3` is skipped. It is often a stub that asks for Xcode.

### 1. Homebrew, if the sheet says Need

The sheet copies this:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

When it finishes, follow the "Next steps" it prints so `brew` is on your PATH (on Apple silicon that is usually two lines that add `/opt/homebrew/bin` to `~/.zprofile`). Open a new Terminal window, then Recheck.

### 2. Audio (MP3, WAV, and the rest)

```
brew install ffmpeg
```

Recheck. The yellow line for skipped mp3/wav should be gone, and those files convert to PCM.

### 3. Pictures (JPEG, PNG, and the rest)

```
brew install python3 && python3 -m pip install numpy Pillow
```

Recheck. The yellow line for skipped jpg/png should be gone, and those files convert to SHR.

> **Tip.**
> The sheet also has one line for both conversions after Homebrew is installed:
>
> ```
> brew install ffmpeg python3 && python3 -m pip install numpy Pillow
> ```
>
> Then Recheck.

Without ffmpeg, only `.pcm` audio is shared. Without python3 plus numpy and Pillow, only `.shr` pictures are shared. Disks are not affected.

## Sharing your library

1. Choose the folder. Subfolders are included, so point it at the top of the collection you already keep. Mix disk images, audio, and pictures anywhere under it; the type comes from the file, not the folder.
2. Click **Start Sharing**. Conversion of new audio and pictures runs in the background. A row stays dim until it is ready.
3. Copy the URL the window shows, for example `http://192.168.1.50:8271/`.

From Image Manager 1.11 the Start Sharing and Stop Sharing button is remembered. When the program opens it starts sharing by itself if sharing was on the last time, so a Mac that restarts after a crash or a power cut and reopens the program has the share up again with nobody at the keyboard. If the library is on an external or network drive that has not mounted yet, the program looks for it every 5 seconds for 5 minutes and starts sharing when it is there. Earlier versions always open with sharing stopped. To have the program open after a restart, add it to Login Items in System Settings.

The program builds the catalogs the card already understands. Bootable disks get a B in Browse. Writes go back into existing disk images only. **Writable** is a switch; turn it off if you do not want that.

The **File Types** row at the top of the window lists what the share accepts: `.po`, `.hdv` and `.2mg` disk images in ProDOS order up to 32 MB (not `.dsk` or `.woz`), the audio types, and the picture types. The tables later in this chapter have the detail.

The sidebar lists the library by kind (All, Disk Images, Audio, Pictures) and then your folders, as they are on disk. Click one to see only that part; the card always gets the whole library as one A-Z list per kind. If two disk images in different folders would show the same name, the one in the subfolder gets the folder in parentheses on the Apple II, so "Work Disk" and "Work Disk (Project 17)" stay apart. Find on the card matches folder names too.

## Your disks on the Apple ///

Put SOS images in a top-level folder named `iii` (lowercase). Share the library's root address. On the Apple ///, press **7** for **Disk Source** to set that address, then use **3 Browse Disks** and **Y Your source**. The Apple II **CoGS Catalog Local R/W** copy doesn't supply SOS disks. To save your work, enable writes and mount a data disk on D2, or boot a writable SOS copy on D1 (Chapter 18).

## Your folders on the Apple II

Your folders can be categories on the Apple II. Press Y on any Browse hub and Your source opens on them, one row per folder with a count, then **All A-Z** and **Find by name**. Rows are numbered 1 through 9, then 0, X, Z; the number opens the row, Return opens the highlighted one. A folder lists everything in it and below it, flattened, so `Utilities/Project 17/Disk 1` sits under Utilities. Only folders that hold that kind of file appear, so a folder of pictures is on the Pictures hub and not the Disks hub. Esc from a list returns to your folders; Esc again returns to the a2cogs.com hub.

![Your source opens on your folders](https://a2cogs.com/docs/img/shots/rom/22-your-source-folders.png){width=80%}

![A folder, listed and mountable like any catalog page](https://a2cogs.com/docs/img/shots/rom/23-your-source-folder.png){width=80%}

Out of the box every top-level folder is a category and deeper folders are not. The purple `][` chip in the sidebar marks the folders the card will show. Click a chip to take that folder off; hover a folder without one and click the outline to put it on. Right-click a folder for the same switch.

![Apple II Categories](https://a2cogs.com/docs/img/shots/imagemanager-categories.png){width=70%}

**Apple II Categories** (the `][` button above the folder list, or Help > Apple II Categories) is the full list. Each row has the label the card draws, prefilled with the folder name, so type over it to rename ("Project 17" can read "Work"). A renamed folder shows its label in quotes beside the folder name in the sidebar. The up and down buttons set the order the card shows, **Add Folder** brings in a nested folder, and **Prefix subfolder in names** makes items below a category carry their subfolder ("Project 17: Disk 1"). The card shows twelve rows, so keep the list to what you reach for; the sheet dims rows past that. **Reset to Defaults** goes back to the top-level folders.

Requires firmware 1.13 or later. Older firmware ignores the categories and Y opens the plain A-Z list.

Right-click a disk image for **Show in Finder** and **Snapshot**. Snapshot copies the disk image next to itself with the date and time in the name, a cheap save point before you try something on the Apple II. The small light beside each row is the drive LED: green while the card reads that file, amber while it writes.

The **log** under the file list shows each request as the card makes it: catalog pages, the disk image being read, a write, a sync. The bar above it rolls it up to a single line and back down, and the strip between the list and the log drags to resize it. Image Manager 1.9 or later.

If your router renumbers the Mac, the URL the card saved stops answering. The card notices on the first fetch: it looks for the share on the LAN while it waits, and when the share turns up at a new address the page says so and Return re-points every saved slot at it. If nothing turns up (Image Manager not running, or the LAN blocks Bonjour), press S on that page to open Image/Audio Source and scan again. A DHCP reservation for the Mac avoids the question. On the Source page, D, A, P, and C edit the disk, audio, picture, and local catalog URLs by hand, and X clears all four (firmware 1.42; before that there were three slots and C cleared them).

> **Note.**
> The share is for your LAN. It is not an internet server. Keep the a2cogs.com catalog for anything you want reachable off your own network.

## What Image Manager converts

The card never sees an MP3 or a JPEG. Image Manager turns those into the formats **CoGS Config** already plays and blits. Conversion happens once on the Mac. The original file stays in your folder. Change the original and Image Manager converts it again.

### Disks (no conversion)

| You drop in | The card gets |
|:------------|:--------------|
| `.2mg` | That disk image, block by block |
| `.po` | That disk image |
| `.hdv` | That disk image (same as `.po`) |

: Disk files Image Manager shares

ProDOS-order images only, up to 32 MB. Image Manager does not translate DOS 3.3 or nibble files. A volume that actually boots gets a B in Browse.

### Audio (to PCM)

The player wants unsigned 8-bit mono PCM at 21973 Hz, the rate Tool 226 uses. A `.pcm` file that is already that format is served as-is.

| You drop in | The card gets |
|:------------|:--------------|
| `.mp3` | PCM, same title |
| `.m4a` | PCM |
| `.wav` | PCM |
| `.aif` or `.aiff` | PCM |
| `.flac` | PCM |
| `.ogg` | PCM |
| `.pcm` | Served as-is |

: Audio files Image Manager shares

Browse Audio lists the track. Return plays it like a catalog PCM. Stereo sources become mono. The length you see is the PCM length.

### Pictures (to SHR)

The viewer blits a 32712-byte Super Hi-Res still (320 by 200, sixteen palettes). A `.shr` file that is already that blob is served as-is. Everything else is converted to that SHR.

| You drop in | The card gets |
|:------------|:--------------|
| `.jpg` or `.jpeg` | SHR 320 by 200 |
| `.png` | SHR |
| `.gif` | SHR |
| `.webp` | SHR |
| `.bmp` | SHR |
| `.tif` or `.tiff` | SHR |
| `.shr` | Served as-is |

: Picture files Image Manager shares

Browse Pictures lists the still. Return or V opens it like catalog box art. The conversion fits the picture into 320 by 200 and reduces it to the IIGS palette. You can tweak saturation, contrast, and dither in Image Manager and reconvert one still without leaving the app.

Image Manager's share is SHR. HGR and DHGR stills in the a2cogs.com catalog are a different source. Drop those native files on a2cogs, not in this folder, if you want those formats.

## Pictures disks

A picture you drop in the library is converted for the card's viewer, and the converted picture stays in Image Manager's cache, where nothing on the Apple II can reach it as a file. **Make Pictures Disk** writes a folder's converted pictures to a ProDOS disk image as standard super hi-res screen files (type `$C1`, 32,768 bytes), the kind IIGS paint programs and picture viewers open. Requires Image Manager 1.12.

Select a folder in the sidebar and click **Make Pictures Disk**, next to Rescan above the list. The button is there when the list is showing pictures and the folder has converted ones. The same command is on a folder's right-click menu and in the Help menu. The disk gets every converted picture in that folder and in the folders under it, and those folders are directories on the disk. With the library's own row selected it gets every picture in the library. To put only some pictures on a disk, put them in a folder of their own first.

The disk is written at the top of the library and named for the folder. A folder named Vacation makes `Vacation Pictures.po` with the volume name `/VACATION`, and the whole library makes `All Pictures.po`. When two folders of pictures have the same name, each takes the name of the folder above it as well, as in `Games Box Art Pictures.po`. The disk lists with your other disk images. On the Apple II it is on Browse Disks under Your source. Mount it and the pictures are files on the desktop. CiderPress opens the same `.po`.

| Pictures | What is written |
|:---------|:----------------|
| 24 or fewer | An 800K disk image, which also fits a 3.5 inch disk |
| 25 to about 1,000 | One disk image as large as it needs to be, up to 32 MB |
| More than that | A set, `Vacation Pictures Disk 1.po`, `Disk 2.po` and so on |

: Size of a pictures disk

A pictures disk is an ordinary disk image once it is written. It follows the Writable switch like the rest of the share, and Image Manager does not change it again. Pictures added to the folder later are not added to the disk, so choose Make Pictures Disk again for a new one. If a disk of that name is already in the library, Image Manager asks first. **Replace** writes over it. **Keep Both** writes a second disk with the next number in its file name and its volume name (`Vacation Pictures 2.po`, `/VACATION.2`), so both can be mounted together.

A name on the disk is the picture's file name in ProDOS form, 15 characters at most, so `Sunset at the beach.jpg` is `SUNSET.AT.THE.B`. Pictures that are still converting are left out, and so is a `.shr` file that is not one plain 320 by 200 screen. The message when the disk is written counts them. The disk is not a startup disk.

## Pointing the card at your share

1. Open the card menu (hold M at power-on) or **CoGS Config**.
2. Press 7 for **Image/Audio Source**.
3. Press S to scan. The card lists the Image Manager shares it finds on your network. Pick yours, then B to use it for disks, audio and pictures, or T to use it for those and for CoGS Catalog Local R/W as well. To type the URL instead, press D, A, or P and enter it on that row. One URL serves all of them.
4. Open Browse Disks, Browse Audio, or Browse Pictures and press Y. Your folders come up first; A is the whole share A-Z.

The card remembers the sources across restarts. Save a row empty to remove Your source for that kind and go back to a2cogs.com only. A disk image you mounted from Y stays on Recent. After you change or clear the share, that row will not mount again until the same host is the disk source.

## The CoGS catalog on your own computer

**CoGS Catalog Local R/W** is a copy of the whole a2cogs.com disk catalog kept on your computer: about 2,400 titles in about 630 disk images, a little under 2 GB. The card lists it as its own row on Browse Disks with the same shelves, A to Z and Find as the streaming catalog, and every disk in it is writable. A high score stays, a saved game stays, and a GS/OS volume you rearrange stays the way you left it. The streaming catalog on a2cogs.com is unchanged and always has the read-only original.

It stays apart from your library. Your own folders are still **Your source**; this is a second section in the sidebar with a folder of its own. Requires Image Manager 1.9 (or ACIM 0.3) and firmware 1.42.

On an Apple ][, a ][+ and an unenhanced //e the card lists only the titles that machine can run (Chapter 4). For the local copy that needs firmware 1.51 with Image Manager 1.11 or ACIM 0.5, and a sync after you install it. With an older Image Manager or ACIM those machines see every 8-bit title in the copy, including ones that need a //e.

![CoGS Catalog Local R/W in Image Manager](https://a2cogs.com/docs/img/shots/imagemanager-local-catalog.png){width=100%}

### Downloading it

Click **CoGS Catalog Local R/W** in the sidebar, then **Download**. Nothing is downloaded until you ask. The copy goes into a folder named `CoGS Catalog Local` beside your library; **Change...** on that page picks another place before you start. The download takes a while on the first run and can be stopped and picked up again. **Show in Finder** opens the folder, where the disk images are ordinary `.2mg` and `.po` files in `disks`.

### On the Apple II

Open **Image/Audio Source** (7 in the card menu), press S to scan, pick this computer, then C for CoGS Catalog Local R/W or T for all four slots. Browse Disks then has a row for it.

![The C row on Browse Disks](https://a2cogs.com/docs/img/shots/rom/33-hub-local-row.png){width=80%}

C opens the same hub you know, read from your copy. Featured, the shelves, GS and 8-bit titles, A to Z and Find all work the same way, and so do Return, the digits and 0. Recent on this hub lists only what you mounted from the copy. A disk you mount from here shows `local` on the main hub's Recent and on Favorites.

![The local catalog's own hub](https://a2cogs.com/docs/img/shots/rom/34-local-hub.png){width=80%}

If the row's count reads `none`, that share has not downloaded the catalog yet. If it reads `?`, the share did not answer; check that Image Manager is running and sharing.

A title from the local catalog and the same title streamed from a2cogs.com are two disks with one volume name, so the card will put only one of them on a drive at a time (Chapter 5).

### Yours, newer, and added

Image Manager marks each disk image in the copy, in the list and in the sidebar filters.

| Mark | Meaning |
|:-----|:--------|
| none | The disk image is the same as the one on a2cogs.com. |
| **Yours (Local)** | You wrote to it, from the Apple II or on your computer. A sync never replaces it. |
| **Newer on a2cogs** | A Yours (Local) disk image whose original has changed on a2cogs.com since you took it. Yours is kept until you reset it. |
| **Added (Local)** | A disk image you put in the `disks` folder yourself. It is listed and writable like the rest, and Sync, Reset and Remove leave it alone. |

: Local catalog marks

**Reset This Image...** takes a fresh copy of the selected disk image from a2cogs.com in place of the one you changed. With nothing selected the button reads **Reset All Yours (Local)...** and does it for every one. What you wrote to those disk images is gone after a reset, so copy the file somewhere first if you want to keep it.

A `.po`, `.hdv` or `.2mg` you drop into the `disks` folder shows up within a few seconds as **Added (Local)**, in its own color, named after the file. On the card it is in A to Z and Find on the local hub.

### Staying in step with a2cogs.com

Image Manager syncs the copy when it opens, once a day while it is running, and when you click **Sync**. A sync fetches titles that were added to the catalog, replaces disk images that changed on a2cogs.com, and leaves every Yours (Local) and Added (Local) disk image alone. When a title is taken out of the catalog, its disk image is removed from the copy at the next sync if you never wrote to it. If you did, your disk image stays and the title stays listed until you reset it.

A disk image you delete from the folder by hand is fetched again at the next sync.

### Removing it

**Remove Local Catalog...** deletes the whole copy from your computer, Yours (Local) disk images included, after asking twice. Disk images you added yourself stay in the folder. The streaming catalog is not affected, and you can download the copy again later.

> **Warning.**
> The local catalog is as easy to overwrite as a floppy, and Remove deletes your saves with it. Copy any Yours (Local) disk image you care about somewhere else first.

The Mac app and ACIM can share one `CoGS Catalog Local` folder. Either one serves a copy the other downloaded, a mark made in one shows in the other within a few seconds, and only one of them syncs at a time.

## Writable disks

With writes allowed, Finder copies, preference files, and game saves land in the disk image on the Mac. Image Manager will not grow a file and will not create one. If a program needs more blocks than the disk image has, use a larger disk image.

The **Writable** switch works while disks are mounted. Turn it off and every mounted disk from the share shows the lock badge on the GS/OS desktop within a few seconds of the desktop being idle; turn it back on and the lock clears. The card checks the share every five seconds while a mounted disk is not being read, so a switch you flip mid-copy shows up after the copy. Requires firmware 1.26 or later.

**Stop Sharing** takes the disks away. About fifteen seconds after the share stops answering, the card empties every drive that came from it, and the Finder dims those icons the way it dims an ejected floppy. Drag a dim icon to the Trash to clear it. **Start Sharing** does not bring them back: open **CoGS Config** and mount the disk again from Recent or Your source. The same happens when the Mac sleeps or Image Manager quits with disks mounted, so stop sharing before you close the lid.

Audio and pictures on the share are not written back. Only disk images accept PUTs.

Back up the folder. A share is as easy to overwrite as a floppy.

## The files folder

A folder named `files` inside your library is for single documents, not disk images. An Apple II program that moves one file at a time uses it. RetroWrite II's CoGS Share (the "RetroWrite II (CoGS Share)" disk in the Browse Disks catalog) is the first: Send puts the document you just saved into the folder, where the Mac sees a normal `.odt` to double-click in Pages, Word, or LibreOffice; Open lists the `.odt` files there, downloads one and opens it on the Apple II. Sending needs Writable on. The status strip shows how many files the folder holds. Files you drop there are documents, not share items, so a `.txt` or a JPEG in `files` does not appear in Browse. Image Manager 1.8 or later.

## ACIM, the text edition

The Mac app needs macOS 12 or later. For every other machine there is **ACIM**, the text edition: the same share as one Python program with a text screen, on the Downloads page as `cim-text`. It speaks the same protocol as the Mac app, so the card cannot tell the two apart; Browse, Your Source, Writable, the lock badge, Bonjour, the `files` folder and the eject-when-gone behavior above all apply.

It runs on a Mac from 10.4 Tiger onward (PowerPC or Intel), on Linux, a Raspberry Pi, a NAS with Python, and on Windows 10 or 11 with Python 3 installed. The zip holds **CIM Text** (an app for Macs on 10.13 or later, signed and notarized), **CIM Text.command** (older Macs), `cim-text.sh` (Linux) and `cim-text.bat` (Windows). Each one opens a terminal window and asks for your disk image folder the first time, or uses a folder named `Disk Images` placed next to it. Leopard and later Macs have Python on board; Tiger needs the 2.7 installer from python.org; Windows gets Python from python.org or the Microsoft Store.

![ACIM, the text edition](https://a2cogs.com/docs/img/shots/acim-tui.png){width=100%}

The screen shows the **Image Source URL** to type on the card (or press S on the card's Image Source page to find it), the folder tree with `][` on the folders the card shows as categories, the items in the selected folder with a B on the ones that boot, and a log of what the card is fetching. Keys: **Tab** between the tree and the list, arrows to move, **C** marks or unmarks a folder as a category, **P** prefixes subfolder names inside a category, **W** flips Writable, **E** makes a pictures disk, **B** starts or stops sharing (ACIM starts with sharing on every time it runs), **R** rescans, **L** shows the full log, **?** help, **Q** quits.

CoGS Catalog Local R/W works the same way in ACIM 0.3 or later. **M** downloads the catalog the first time and jumps to its section after that. **S** syncs, **X** resets the selected disk image or all of Yours (Local), **O** sorts by name or by status, and **D** removes the copy after asking twice. In the lists `*` is Yours (Local), `!` is Newer on a2cogs and `+` is Added (Local). `--local-dir` puts the copy in a folder you name, and `--no-auto-sync` leaves syncing to the S key. In line mode the same commands start with `m`: `m download`, `m sync`, `m list`, `m reset`, `m remove`.

Pictures disks work the same way in ACIM 0.6 or later. **E** on a folder writes the disk, and with the top row of the tree selected it takes every picture in the library. If a disk of that name is already there, **Y** replaces it and **K** keeps both. In line mode it is `e` and the folder's name, and `?` lists the other forms. Both programs write the same disk from the same folder.

Disk images need nothing extra. Audio converts through ffmpeg if it is installed, or through the Mac's own `afconvert` on any Mac; pictures convert when Python 3 with Pillow and numpy is present, through the `img2shr.py` in the zip. Without those, `.pcm` and `.shr` files you already have still share as they are. Conversions are cached under `~/Library/Caches/CoGSImageManager` on a Mac, `~/.cache/cogs-image-manager` on Linux and `%LOCALAPPDATA%\CoGSImageManager\cache` on Windows, so a folder converts once.

Windows Python has no curses, so ACIM runs there in a line mode: type `?` at the `cim>` prompt for the same commands as single letters. `pip install windows-curses` gives the full screen. On a NAS or a Pi that should share all the time, `--headless` runs with no screen and logs to standard output, under systemd or `screen`.

## Using another web server

Any HTTP or HTTPS server that supports range requests can host files the card already understands (the disk images, the PCM, the SHR). The catalog shape is in the *CoGS Technical Reference*. For a folder of MP3s and JPEGs on a Mac, Image Manager is the path that does the conversion so you do not have to.

# CoGS Web

For the Apple ///, see *CoGS Web for SOS* below. Chapter 18 explains how to start the card on that machine.

The GS/OS edition of CoGS Web runs on the Apple IIGS. It needs a CoGS card. The card fetches a page over Wi-Fi or Ethernet, reads its HTML and style sheets, lays it out with the IIGS's own fonts and draws it. The IIGS shows the result and sends back your keys and clicks.

This chapter describes version 1.03 of the program. A second program, CoGS Web 8-bit, runs on an Apple IIe and on a IIGS in its 8-bit mode. It is described under *CoGS Web 8-bit* at the end of the chapter.

## What you need

- An Apple IIGS, ROM 01 or ROM 3, running GS/OS System 6.
- A CoGS card with firmware 1.50 or later. If the card's firmware is older, the program says so when it starts. Chapter 13 covers updating.
- The card joined to a network. Join one in **CoGS Config** (Ctrl-OpenApple-Esc) or in the CoGS control panel. The browser never changes the network settings.

Memory is not a concern on most machines. In the emulator the program ran on a ROM 01 with 1.25 MB and on a ROM 3 with 1 MB.

An accelerator is not needed. Laying out the page and decoding pictures happen on the card, so what the IIGS's speed changes is how fast a screen is copied.

## Starting it

Double-click **CoGS.Web** in the Finder. The program is one file. It needs no fonts and no folder of its own, so you can copy it to any disk.

The card's catalog has it three ways, under Browse Disks:

- **CoGS Web** is an 800K volume with the program and a Read.Me. Mount it next to your boot disk and open the program from there, or drag it to your hard disk.
- **CoGS Boot Disk (cogsall)**, **CoGS Boot + Squeezer (cogsasq)** and **Communications** have the program at the top level.
- **CoGS Web Boot Disk** starts the IIGS straight into the browser, with no Finder. It is under Featured as well. Q on that disk brings up the System 6 Program Launcher, where CoGS.Web can be opened again.

L in Browse Disks, then `cogs web`, lists them. The same disk images can be downloaded from whatisthe2gs.com/cogs-web.

The home page opens first. It has a search box, a link to an AI you can ask questions with no account, and a list of sites that are known to read well.

![The home page.](https://a2cogs.com/docs/img/cogsweb/home-2.png){width=80%}

## The screen

The menu bar is at the top with the page's title at its right. Under it is the address bar. It has back, forward and reload buttons and the page's address. While a page loads, reload turns into stop, the bar says what the card is doing, and the field fills from the left.

The page is under that, with a scroll bar at the right.

**Show Address Bar** in the View menu puts the address bar away to give the page 13 more rows. It then comes down by itself while a page loads and when you click the page's title.

## Getting around

With the mouse:

- Click a link to follow it.
- Click the address to type a new one.
- Click a box or button on a form to pick it.
- Use the scroll bar's arrows, track and thumb the way any GS window works.

With the keyboard:

| Key | What it does |
|---|---|
| Space, Down | Scroll down a screen, or a few lines |
| Up, Delete, - | Scroll back up |
| Tab | Pick the next link or form field |
| Shift-Tab | Pick the previous one |
| Return | Follow the picked link, or work the picked field |
| G | Go to an address |
| B or [ | Back |
| ] | Forward |
| H | Home page |
| R | Reload |
| Esc | Stop a page that is loading |
| F | Download the picked link, or this page |
| L | Load the large pictures on this page |
| C | Style sheets off and on |
| T | Go round the AppleSqueezer GS Turbo pages |
| Q | Quit |

: CoGS Web keys on a IIGS

Every key has a menu item, and the menu items show their Open Apple keys.

![The View menu on a machine with no GS Turbo.](https://a2cogs.com/docs/img/cogsweb/menu-view.png){width=80%}

You can type an address without `https://`. The History menu lists the last ten pages you opened, newest first, and keeps them between runs.

A click on the address, or G, picks the whole address. Type to replace it, or press an arrow key to keep it and change part of it. The Left and Right arrows move the cursor, Up takes it to the start and Down to the end. Delete rubs out the character before the cursor, and what you type goes in at the cursor. A second click in the address puts the cursor at the character you clicked. Ctrl-X empties the line. Esc, or a click anywhere else, leaves the address as it was. A form's text box is typed the same way.

## Forms

Tab picks a form's boxes and buttons along with the page's links. Return on a text box lets you type into it. Return on a check box ticks it, on a list steps to its next choice, and on a button sends the form. A click does the same.

![A search, with its form at the top of the results.](https://a2cogs.com/docs/img/cogsweb/duckduckgo.png){width=80%}

The card keeps a site's cookies for as long as the browser is open, so a sign-in that is a plain form followed by a cookie works.

## Pictures

JPEG, PNG and GIF pictures are shown. On the normal 640 x 200 screen each band of a picture gets its own palette, so a photograph has many more colors than the 16 a single line allows.

![NASA's Astronomy Picture of the Day on the 640 x 200 screen.](https://a2cogs.com/docs/img/cogsweb/apod.png){width=80%}

A picture file over 1 MB is left out when the page loads, with its size shown in its place. Press L to load the large pictures on the page.

SVG and WebP pictures are not shown. An animated GIF shows its first frame.

## Downloading files

A link to something that is not a page (a zip, a disk image, a ShrinkIt archive) opens a page about the file with its name and size. The links on that page do the saving:

- Download the file as it is.
- For a zip, download one of the files in it, unzipped, or all of them into a new folder.
- For a ProDOS disk image (`.po`, `.2mg`, `.hdv`), download the files on it into a new folder. They keep their types, dates and resource forks.

![The page for a zip, with what is inside it.](https://a2cogs.com/docs/img/cogsweb/zip.png){width=80%}

Each choice opens the standard GS/OS save dialog, so you can pick any disk GS/OS has mounted. Esc stops a save that is running.

![The save dialog. The desktop pattern is behind it while it is open.](https://a2cogs.com/docs/img/cogsweb/save.png){width=80%}

F opens the same page for the picked link, or for the page you are on. That is how you save a picture or a page's HTML.

When a link leads to a file a IIGS has no use for, the page says what it is before you save anything. That covers video and video playlists, sound files, PDF and Office documents, programs for Windows, a Mac or a phone, and archives CoGS Web does not unpack. You can still save the file as it is.

Files get a ProDOS type from their name. A `.shk` is saved as a ShrinkIt archive, a `.2mg` as a disk image, a `.txt` as text.

## Settings

The Settings menu has:

- **Style Sheets** turns a page's style sheets off when they hide what you want to read. It stays off until you turn it on again.
- **Dark Mode** shows white text on black.
- **Set Home Page to This Page** and **Use Default Home Page** do what they say.

![Dark Mode.](https://a2cogs.com/docs/img/cogsweb/dark.png){width=80%}

Settings are kept in a file named `COGSWEB.CFG` next to the program, and the History list in `COGSWEB.HIST`. On a disk that can't be written, such as one streamed from the CoGS catalog, they last until you quit and the browser tells you so.

## AppleSqueezer GS Turbo

With an AppleSqueezer GS Turbo (core 27 or later) the View menu has three more screens, all on the Turbo's HDMI output:

- **640 x 400** has twice the rows of the normal screen.
- **640 x 480** fills the HDMI screen.
- **320 x 240 in 256 colors** shows pictures in colors of their own.

T goes round them and back to 640 x 200. On a machine without a Turbo these three items are gray.

![Wikipedia at 640 x 480.](https://a2cogs.com/docs/img/cogsweb/turbo-480-wikipedia.png){width=80%}

![A photograph on the 256-color screen.](https://a2cogs.com/docs/img/cogsweb/turbo-256-apod.png){width=80%}

## CoGS Web 8-bit

CoGS Web 8-bit is a second program, for ProDOS 8. It runs on an Apple IIe with 128K and on a IIGS in its 8-bit mode. The card draws the same pages for the double hi-res screen and the Apple II copies the rows it is sent. It has run on a real IIe with a composite color monitor, and on a IIGS.

What it needs:

- An Apple IIe with 128K of memory. A IIe has 64K on its main board, and the other 64K is on the Extended 80-Column Card in the auxiliary slot. The plain 80-column card has no memory on it and is not enough. The IIe can be enhanced or not.
- A CoGS card with firmware 1.50 or later. The program looks for the card in every slot. On a real IIe it has run with the card in slot 7, and in the emulator in slots 1 to 5 and 7.
- The card joined to a network. `COGS.SYSTEM` on the same disk is the card's console, and joining is done there.

Half of the double hi-res screen is in the Extended 80-Column Card's memory, so the program checks for it before it draws anything. On a IIe with 64K it stops at a screen of plain 40-column text. The screen says the machine has 64K, that CoGS Web needs the Extended 80-Column Card, and which of two things it found. One is an 80-column card with no extra memory. The other is no card answering in the auxiliary slot. If a card is fitted there, turn the power off and press it down into the slot. On an Apple ][ or ][+ the screen says CoGS Web needs an Apple IIe with 128K or an Apple IIGS. Press a key and the program ends.

![What the program says on a IIe with 64K.](https://a2cogs.com/docs/img/cogsweb/iie-64k-1.png){width=80%}

A copy of the disk from before 2026-11-30 can show that screen as 80-column text with every second letter missing. The card's catalog and whatisthe2gs.com/cogs-web have the current disk.

The disk is **CoGS Web 8-bit** in the card's catalog, a 140K ProDOS disk that starts the browser when it boots. It is under Featured as well, in the row below CoGS Web Boot Disk. Before 2026-12-02 the row was named CoGS Web IIe. From another ProDOS disk, run `COGSWEB.SYSTEM` with the file `COGSWEB` beside it. A IIe with the card in slot 7 boots the disk straight from the card, with no floppy.

![The home page on a color monitor.](https://a2cogs.com/docs/img/cogsweb/iie-home-3.png){width=80%}

There are no menus and no mouse. The top line has the keys for forward, back and reload (`F/B  R`), the page's address, how far down the page you are, and a `?` as a reminder of the key that lists the keys. Messages, and anything you type, use four lines of text at the foot of the screen.

| Key | What it does |
|---|---|
| Space | The next screen |
| Delete or U | The screen before |
| Down, Up | A few lines down or up |
| Tab, N or Right | Pick the next link or form field |
| P | Pick the one before |
| Return | Follow the picked link, or work the picked field |
| G | Type an address, or words to search for |
| Left or B | Back |
| F or ] | Forward |
| H or Esc | Home page |
| R | Reload |
| L | Load the large pictures on this page |
| C | Style sheets off and on |
| I | About the file a link leads to |
| W | Wide text or small text |
| M | Pictures in color or in black and white |
| D | Dark page or light |
| ? | List the keys |
| Q | Quit |

: CoGS Web 8-bit keys

**W** is for the monitor you have. A color monitor turns single dots into colors, so the browser starts in wide text, about 40 columns, where every pixel is two dots. On a monochrome monitor press W for small text at 560 dots across, about 80 columns. D, the dark page, gives green or amber text on black there.

![Small text on a green screen, with the dark page.](https://a2cogs.com/docs/img/cogsweb/iie-green-wikipedia-3.png){width=80%}

**M** changes how pictures are drawn. In color the card picks every dot for the color a composite monitor makes from it and the dots beside it. In black and white the dots are placed for brightness alone, which is the one to use on a monochrome monitor. A color picture takes the card a few seconds longer.

![A photograph in the 16 double hi-res colors.](https://a2cogs.com/docs/img/cogsweb/iie-apod-3.png){width=80%}

![A photograph in dots on a green screen.](https://a2cogs.com/docs/img/cogsweb/iie-green-dots-3.png){width=80%}

Return on a text box, or G, asks for a line at the foot of the screen. Return sends it and Esc leaves it. The Left and Right arrows move the cursor along the line, Up takes it to the start and Down to the end. Delete rubs out the character before the cursor, what you type goes in at the cursor, and Ctrl-X empties the line.

![Typing into a search box.](https://a2cogs.com/docs/img/cogsweb/iie-search-4.png){width=80%}

The 8-bit program does not save files to disk. A link to a zip or a disk image opens the page about the file, and the browser says it can't save it.

The same disk runs on a IIGS in its 8-bit mode. There it starts in small text with pictures in dots, which the IIGS's RGB monitor shows cleanly, and M brings the color back.

## CoGS Web for SOS

On the Apple ///, press **3** for **Browse Disks**, then **F** for Featured. Select **CoGS Web** and press Return twice. It starts as a native SOS program.

Press **G** to enter an address. **Control-L** swaps the case of the letters you type. Tab selects the next link, **P** the previous one. Press Return to follow a link and **B** to go back. Space advances one screen and **U** goes back one screen.

The browser opens in 280 by 192 color. **W** switches to 560 by 192 monochrome and back. **?** lists the keys. **Q** returns to the CoGS menu. This edition doesn't download files to disk or run JavaScript.

## Music

The CoGS card's radio and the browser both want the same memory on the card, so pages do not open while music is playing. The browser says so. Stop the music in **CoGS Config** (Chapter 6), then open the page again.

## What it can't do

- No JavaScript runs. A site that builds its page with scripts shows little or nothing, and the browser says the page has nothing on it until its scripts have run.
- The card speaks TLS 1.2. Most sites still accept it. One that accepts only TLS 1.3 will not open.
- There is no sound or video.
- Files can't be uploaded, and pages can't be printed.
- The 8-bit program has no menus, no mouse and no saving of files.

Style sheets are read for what this screen can show, such as what is hidden, bold and italic, and alignment. Colors, widths and positions from a style sheet are not used, so a page reads as a column of text and pictures and not as a copy of its desktop layout.

## Messages

| The browser says | What to do |
|---|---|
| No CoGS card found in slots 1 to 7. | Check that the card's slot is set to Your Card in the Control Panel. |
| The card is not on a network. | Join one in CoGS Config, then press R. |
| This card's firmware has no CoGS Web. | Update the firmware from **About / Update** (Chapter 13). |
| Music is playing. Stop the music, then open the page again. | Stop the radio in CoGS Config. |
| The page has nothing on it until its scripts have run. | The site needs JavaScript. Try a text or lite version of it. |
| The site answered 403 (or another number). | The site refused the request. Some sites turn away anything that is not a current desktop browser. |
| Done, but the disk would not take COGSWEB.CFG, so it lasts until Q. | The disk is locked or streamed. Copy the program to a disk you can write. |
| The Turbo pages need an AppleSqueezer GS Turbo (core 27). | T was pressed on a machine without one. |
| Waiting for the card... | Shown for a few seconds when the browser is the first program after a boot, while the card finishes installing CoGS Config. |
| This Apple IIe has 64K of memory. | The 8-bit program needs 128K, which is the Extended 80-Column Card in the auxiliary slot. See *CoGS Web 8-bit* in this chapter. |
| This is an Apple ][ or ][+. | The 8-bit program needs an Apple IIe with 128K, or a IIGS. |

: CoGS Web messages

## Sites that read well

The home page lists them. Text and "lite" editions are the fastest: text.npr.org, lite.cnn.com, cbc.ca/lite, plaintextsports.com. Wikipedia, Hacker News, the Apple II sites, NASA's picture pages and DuckDuckGo's HTML search all work. Large front pages such as cnn.com and nytimes.com open, and take longer because the card has to read several megabytes to find the text.

Wikipedia sometimes refused the first page of a session. Starting with firmware 1.54, CoGS Web identifies itself to Wikimedia sites. If a site asks it to wait 1 to 20 seconds before fetching a page again (HTTP 429), it waits and tries once more.

# CoGS Community Messenger

CoGS Community Messenger is a live chat for people who own a CoGS card, and you use it from the Apple II. Everyone who is signed in is in one room, the Lobby. Two people who agree to be friends also get a private chat and can send each other files.

This chapter describes version 1.10. On an Apple IIGS the program is a desk accessory. A second program runs on an Apple ][+ and a //e. It is described under *On an Apple \]\[+ or //e* at the end of the chapter.

> **Note.**
> Messages go through the a2cogs server and are stored there, so they could be read by an admin. The program says so the first time it opens.

## What you need

- An Apple IIGS, ROM 01 or ROM 3, running GS/OS System 6. The desk accessory has run on System 6.0.4 and on System 6.1.
- A CoGS card with firmware 1.51 or later. Chapter 13 covers updating.
- The card joined to a network. Join one in **CoGS Config** (Ctrl-OpenApple-Esc) or in the CoGS control panel.

There is no account to make and no password. The card signs you in, and the server knows you by your card. The name you pick belongs to the card, so it is the same from any boot disk and from either program.

## Opening it

Choose **CoGS Messenger** from the Apple menu. It is a desk accessory, so it opens on top of whatever desktop program is running. The desktop has to be in 640 mode, as the Finder's is. In a program with a 320 mode desktop the window asks you to close it and open it from the Finder.

Four boot disks in the card's catalog have the accessory in place. Under Browse Disks they are **CoGS Boot Disk (cogsall)**, **CoGS Boot (System 6.1)**, **CoGS Boot + Squeezer (cogsasq)** and **GS FLY 40th Anniversary Boot (gsfly)**. Boot one and it is in the Apple menu.

For a GS/OS disk of your own, the file is `Desk.Accs/CoGS.Messenger` on **CoGS Util Kit (cogsutil)**, which is under Featured. Copy it into `System:Desk.Accs` on your boot disk and restart.

The first time, the window shows the notice about the server. Click OK, and it asks for a name. A name is 3 to 12 letters, digits, dots or dashes. Type one and press Return. A name someone else already has is refused. So is one that only looks different from theirs, such as the same letters in the other case or a 0 for an O. Until you pick a name the others see you as `CoGS-` and four characters.

## The window

![The Lobby, with the list of people in it open.](https://a2cogs.com/docs/img/messenger/lobby.png){width=80%}

The left side is the list. Your name and your status are at the top. Under them is the Lobby row with the number of people signed in, then **Friends**, with the ones who are online above the ones who are offline. **Mute** and **Options** are at the bottom.

The right side is the conversation. It has a tab for the Lobby and a tab for each friend you have open, the lines themselves, the line you type and the **Send** button.

The triangle on the Lobby row opens a list of everyone in the Lobby. The dot beside a name is green when that person is online, yellow when away and red when busy. A second click on the triangle shuts the list. The triangles beside **Online** and **Offline** do the same for your friends. Each part of the list gets a scroll bar when it has more rows than fit.

A number in a yellow box at the right of a row counts the lines there that you have not seen.

## Chatting

Type a line and press Return, or click **Send**. A line can be 200 characters long. It goes to the tab in front, so a line typed in the Lobby is read by everyone and a line typed in a friend's tab is read by that friend alone.

| Key | What it does |
|---|---|
| Return | Send the line |
| Left, Right | Move the cursor along the line |
| Delete | Rub out the character before the cursor |
| Esc | Empty the line, or put away a box |
| Up, Down | Scroll the conversation three lines |

: CoGS Messenger keys on a IIGS

The conversation has a scroll bar as well. When its first line is showing, Up fetches older lines from the server. The server keeps the last 200 lines of the Lobby, and the lines of a private chat for 30 days.

A line that starts with `*` is news from the server. It tells you that someone joined, went away with a note, is busy or is back.

Click a friend's row to open the private chat in a tab of its own. A line from a friend opens the tab by itself. A message to a friend who is not signed in waits on the server, and the friend sees it the next time the program opens.

![A private chat. The **File...** button is there in a friend's tab.](https://a2cogs.com/docs/img/messenger/chat.png){width=80%}

The box at the left of a friend's tab closes the tab. The conversation is still there when you open it again.

## Friends

To ask someone to be friends, click the name in the Lobby's list, or click the name at the start of one of that person's lines in the Lobby. A box asks whether to ask. Click **Ask**.

![Asking someone in the Lobby's list.](https://a2cogs.com/docs/img/messenger/ask.png){width=80%}

The other person sees a box with **Accept** and **Decline**. Esc leaves the question for later, and it waits 7 days for an answer.

![Someone asks you.](https://a2cogs.com/docs/img/messenger/wants.png){width=80%}

When the answer is Accept, each of you is in the other's Friends list and a line says you are friends now. When it is Decline, a line tells the one who asked.

To drop a friend, open that friend's tab, click **Options** and then **Forget Friend**. You leave each other's lists. The other person is not told.

## Away, Busy and Offline

The pop-up beside your name sets how the others see you.

![The status pop-up.](https://a2cogs.com/docs/img/messenger/status-menu.png){width=80%}

- **Online** is the green dot.
- **Away** is the yellow dot. The line at the bottom then takes a note of up to 40 characters, such as `soldering`, and the others see it in the line that says you are away. Press Return with the note, or with nothing typed for no note.
- **Busy** is the red dot. The sound for a new line is off while you are busy and goes back to how it was afterward.
- **Offline** shows you to the others as signed out. You still read and write as before.

![Away, with the note being typed.](https://a2cogs.com/docs/img/messenger/away.png){width=80%}

## Sending a file

Files go between friends. Open the friend's tab and click **File...**. The standard GS/OS file dialog opens. Pick the file, and a box asks whether to send it. Click **Send**.

![The question before a file is sent.](https://a2cogs.com/docs/img/messenger/send.png){width=80%}

A box shows how far the file has gone, and **Stop** ends it. You can go on chatting while it moves.

![A file on its way.](https://a2cogs.com/docs/img/messenger/sending.png){width=80%}

- A file can be as big as 34 MB, which is enough for a 32 MB hard disk image.
- The friend does not have to be signed in. The file waits on the server for 7 days.
- Three of your files can be waiting at one time. A fourth has to wait until one of them is saved, declined or runs out.
- The file keeps its ProDOS type and auxiliary type. Only the data fork is sent, so a file with a resource fork is refused. Pack it with GS-ShrinkIt and send the archive.

The file's line in the conversation says how it stands. It reads `Waiting` with the days left, then that your friend saved it or declined it, or that it ran out after 7 days.

A stock IIGS saves a file at about 14 KB a second and sends one at about 16, so an 800K disk image takes about a minute. With an AppleSqueezer a save runs at about 35 KB a second.

Leave the window open until the file is done. It can be any of its three sizes. Closing it stops the file.

## Saving a file a friend sends

A file a friend sends shows as a box in that friend's tab, with the file's name, size and kind and how many days it is kept.

![A file from a friend.](https://a2cogs.com/docs/img/messenger/offer.png){width=80%}

**Save...** opens the standard GS/OS save dialog, so the file can go on any disk GS/OS has mounted. **Decline** refuses it, and your friend's line says so. While the file is being saved, **Stop** ends the save and leaves the file waiting for you.

The disk has to be one you can write to. A boot disk streamed from the card's catalog is read-only, so pick another disk in the dialog.

## Sound and Options

A line from someone else plays a sound when it arrives. **Mute** turns the sound off, and the button then reads **Unmute**.

**Options** opens a box in the conversation.

![Options, in a friend's tab.](https://a2cogs.com/docs/img/messenger/options.png){width=80%}

- **Change...** lets you pick a new name. So does a click on your name at the top of the list. A name can be changed once every 10 minutes. Sooner than that, the program says how many minutes to wait.
- **Sound** picks what a new line plays. The choices are the program's own sound, the system beep and none.
- **Clear Conversation** empties the conversation in front on this IIGS. The server still has the lines, and Up at the top brings them back.
- **Forget Friend** is described under *Friends*. It is gray in the Lobby.

The program's version is at the bottom of the box. **Done**, Return or Esc puts the box away.

Mute, the sound and whether the Lobby's list is open are kept in `System:Preferences:CCM.Prefs` on the boot disk. On a boot disk streamed from the card's catalog, which is read-only, they are not kept.

## Three sizes

The zoom box at the right of the title bar goes round three sizes.

The first is the whole window. The second is the list alone, a narrow window titled `CCM` that leaves the rest of the desktop free. A click on a row there opens the whole window on that conversation.

![The list alone.](https://a2cogs.com/docs/img/messenger/list.png){width=80%}

The third is a strip one line high along the bottom of the screen. It shows the newest line and where the lines you have not read are. Click it to open the whole window.

![The strip.](https://a2cogs.com/docs/img/messenger/strip.png){width=80%}

## Music

Messenger and the card's radio do not use the card at the same time. While music plays, the window says `Paused while the radio plays` and nothing is sent or fetched. Stop the music in **CoGS Config** (Chapter 6) and the lines that were said in the meantime arrive.

## On an Apple ][+ or //e

A second program runs under ProDOS 8 on an Apple ][+, a //e and a IIGS. It is a 40-column text program with no mouse. It signs in to the same Lobby as the IIGS accessory, and friends, private chats, files and the Away and Busy states are all there. It has no list of the people in the Lobby. The top line shows how many are there.

The disk is **CoGS Messenger 8-bit** in the card's catalog, a 140K ProDOS disk that starts the program when it boots. It is under Featured as well. From another ProDOS disk, run `CCM.SYSTEM`. `COGS.SYSTEM` on the same disk is the card's console, and joining a network is done there.

The first time, the program shows the notice about the server. Press Return, type a name and press Return again.

![The Lobby on a //e.](https://a2cogs.com/docs/img/messenger/a2-lobby.png){width=80%}

There are two screens. One is a conversation, with the line you type at the bottom. The other is the list, with the Lobby in its first row and a row for each friend. Esc goes from one to the other, and the bottom rows of each screen name its keys.

![The list.](https://a2cogs.com/docs/img/messenger/a2-list.png){width=80%}

| Key | What it does |
|---|---|
| Up, Down | Move the bar. On a ][+ use Left and Right |
| Return | Open the Lobby or the friend on the bar |
| A | Ask someone to be friends. Type the name |
| F | Forget the friend on the bar |
| S | Set your status, then 1 Online, 2 Away, 3 Busy or 4 Offline |
| M | Mute on and off |
| N | Change your name |
| Ctrl-N | Go to the next conversation with new lines |
| Esc | Back to the conversation |
| Q | Quit |

: Keys on the list

| Key | What it does |
|---|---|
| Return | Send the line |
| Left or Delete | Rub out the last character |
| Ctrl-X | Empty the line |
| Up, Down | Scroll. Up at the top fetches older lines. On a ][+ use Ctrl-K and Ctrl-J |
| Ctrl-N | Go to the next conversation with new lines |
| Ctrl-A | Ask someone to be friends |
| Ctrl-F | In a friend's chat, send a file or answer one that is waiting |
| Ctrl-C | Stop the file that is moving |
| Esc | The list |
| Ctrl-Q | Quit |

: Keys in a conversation

In the Lobby, Ctrl-A fills in the name of the last person who spoke and is not a friend yet. Press Return to ask that person, or type another name. When someone asks you, a line near the bottom says so. Press Esc for the list, where the question is the first row, then Return, then Y or N.

Away asks for a note. Press Return alone for none.

A file is sent and saved by its ProDOS path, such as `/DISK/FOLDER/NAME`. Press Ctrl-F in a friend's chat and type the path of the file to send. `?` lists the files in the folder typed so far, or the disks when the path is `/` alone, and `?` again shows the next page of a long folder. Return takes the path, and Y sends the file.

![`?` lists the folder while a path is typed.](https://a2cogs.com/docs/img/messenger/a2-path.png){width=80%}

When a file from the friend is waiting, Ctrl-F shows it with four keys. S saves it and asks for a path, D declines it, O goes to the next file that is waiting, and F sends one of your own. One file moves at a time, and Ctrl-C stops it.

![A file waiting, with its keys.](https://a2cogs.com/docs/img/messenger/a2-file.png){width=80%}

On a ][+ everything is in upper case.

![The Lobby on a \]\[+.](https://a2cogs.com/docs/img/messenger/a2-plus-lobby.png){width=80%}

Mute is kept in a file named `CCM.PREFS` on the program's disk. The card streams the catalog copy of the disk read-only, so that copy can't save a file a friend sends and does not keep the setting. To have both, boot the disk from **CoGS Catalog Local R/W**, the copy of the catalog that Image Manager keeps on your own computer, or put the disk image on your own share and boot it from **Your source** (Chapter 5).

## Messages

| The program says | What to do |
|---|---|
| No CoGS card found | On a IIGS, check that the card's slot is set to Your Card in the Control Panel. |
| The card is not on a network | Join one in **CoGS Config**. The program signs in by itself once the card has an address. |
| This card is not on the list yet | The server has no record of this card. Write to info@a2cogs.com (Chapter 14, *Asking for help*). |
| The server is closed for now | The server is not taking sign-ins. Try again later. |
| Cannot find the server, or No answer from the server | The card could not reach the server. The program keeps trying. Check **Card Status** for an address. |
| That name is taken. Try another | Someone else has that name. |
| That name will not do. Try another | A name is 3 to 12 letters, digits, dots or dashes. A few names are kept back. |
| Too soon. Try again in 8 minutes (or another number) | A name can be changed once every 10 minutes. |
| Too fast. Wait a moment and send again | Lines were sent faster than the server takes them. |
| You two are not friends. Ask in the Lobby | A private line or a file needs the two of you to be friends. The other person may have forgotten you. |
| Three of your files are still waiting | One has to be saved, declined or run out before you send another. |
| That file is too big to send | A file can be 34 MB at most. |
| That file has a resource fork | Pack it with GS-ShrinkIt and send the archive. |
| The file stopped coming | The server stopped answering during a save. The file still waits for you. Save it again. |
| No answer from the server. The file was not sent | The server stopped answering during a send. Send the file again. |
| That disk is full | Save the file to a disk with more room. It still waits for you. |
| Paused while the radio plays | Stop the music in **CoGS Config**. |
| CoGS Messenger needs the 640 mode desktop | Close the window and open it from the Finder. |

: CoGS Community Messenger messages

# Updating the Firmware

Update the standard CoGS slot card over the network. Your network settings and drive assignments stay on the card. For MegaFlash, use Chapter 16 instead.

## Finding the installed version

Press **0** for **About / Update** in the startup menu or in **CoGS Config** on a IIGS. The page shows the firmware version and date.

![About and Update](https://a2cogs.com/docs/img/shots/rom/19-about-update.png){width=80%}

## Choosing a version

**Before moving the card to an Apple ///**, install 1.55 in the Apple II if the card has older firmware. If the installed version is **1.31 or older**, install **1.42** first. The older updater doesn't have room for 1.55. Finish the restart and check that About shows 1.42, then repeat the steps below for 1.55. From **1.32 or later**, select 1.55 directly.

## Updating from the menu

1. Join the network. In **About / Update**, press **U**.
2. Highlight the version you need. Press Return for details and Return again to install. Esc cancels during the download.
3. Wait for the download and verification. **Update staged and verified** means the card is about to restart and install the update. The menu stops responding during installation.
4. Leave the power on for at least **15 seconds** after that message. If the LED is still flickering, wait until it stops. Then turn the computer off and back on. Control-Reset won't do.
5. Reopen **About / Update** and check the installed version.

![Firmware update list](https://a2cogs.com/docs/img/shots/rom/20-firmware-update-list.png){width=80%}

Turn both computers off and unplug them before moving the card. Force the menu on the first start in the other computer and choose a compatible disk. Both use the same D1 (Chapter 18).

## Updating on the Apple ///

Once 1.55 is installed, you can update from the Apple ///. The menu hides versions before 1.55 because they can't start the Apple ///. The Apple II still lists older versions when available. If you install one there, update again before moving back. See [firmware notes](https://a2cogs.com/firmware/) for the changes in each version.

## If an update fails

If the download or verification fails before installation, the previous firmware stays in place. Check the connection and follow the restart directions on the screen. If the menu won't open or the installed version is blank after restarting, write to info@a2cogs.com with the computer model and the last message you saw.

# Troubleshooting

This chapter lists the problems you are most likely to meet, what causes them, and what to do. Start with the first section, which covers the checks that solve most problems.

## Apple /// startup and printing

| Symptom | What to check |
|:---|:---|
| `RETRY` with Apple's original ROM | Leave the CoGS startup floppy in the internal drive. Hold Solid Apple at startup for the menu. See [startup options](https://a2cogs.com/iii/#boot). |
| The card just came from an Apple II and won't start SOS | Check for firmware 1.55 or later on the Apple II. Force the menu on the Apple /// (Solid Apple with the floppy or Space with SOSHDBoot). Replace the Apple II disk on D1 with an SOS startup disk. |
| A document won't save | Use a writable SOS disk on D2, named `.PB2` in SOS. A program that writes to D1 needs its own writable startup image. See Chapter 18. |
| The test page works but Writer won't print | The card sends the test page. Boot the Writer disk with the CoGS `.PRINTER` driver, and check that Printing is on (Chapter 17). |

: Apple /// checks

## First checks

1. The computer is off when you reseat the card. Then power on.
2. On a IIGS, the CoGS slot is **Your Card** and, if you want to boot from it, **Startup Slot** is that number.
3. **Card Status** (press 8, or hold M at power-on first) shows a Wi-Fi or Ethernet address.
4. **Clock & Time** shows time synced if you are about to use Browse or HTTPS.
5. You are not waiting inside the Desk Accessories list for **CoGS Config**. Leave it, wait at the Finder, open it again.

## The computer does not see the card

| What you see | What to do |
|:-------------|:-----------|
| IIGS starts from another slot | Set **Your Card** and **Startup Slot**. Restart. |
| No menu when you hold M or C | Reseat the card. Confirm the slot number. Try `PR#n` on a //e. |
| Menu appears, About shows no version | Power cycle the computer. If it stays blank, see Chapter 13 for help. |
| GS/OS desktop, no CoGS drives | The boot disk is not the card, or the mounts are empty. Hold M, check Disk Drives. |
| AppleSqueezer: Startup = ROM Disk stops booting the SD | Slot 5 is set to Your Card. Set it back to Smart Port and move CoGS to another slot. See "AppleSqueezer with an SD card". |
| AppleSqueezer: booted from CoGS, only the first SD partition shows | The boot disk needs `ASSDDriver`. The streamed disks have it since 2026-10-29; for your own disk, copy it from cogsutil. |
| CoGS Config draws its menu and takes no keys | Firmware before 1.39 with EasyAccess in System.Setup. Power cycle, then update from About / Update. |
| Garbage on the screen after a quick off and on | Power off, count to five, power on. A very short power cycle does not give the computer's memory or the card time to restart, most visibly on a //e. |

: Card not seen

## The card cannot join Wi-Fi

The radio is 2.4 GHz. It joins WPA2 and WPA2/WPA3 mixed networks. A WPA3-only network will not join, and a 5 GHz-only network will not appear. A hidden SSID can be typed on the Wi-Fi page after a scan fails.

Wrong password is the usual miss. Passwords are case sensitive. F forgets the saved network so you can join again.

If the network drops while the card is running (a router restart, a mesh node going away), the card rejoins by itself once the network is back. Give it a minute or two after the router is up. On the Wi-Fi page J starts a try at once while the card is off its network.

Ethernet with a link and an address skips Wi-Fi. Unplug the cable if you meant to test radio.

## Browse shows no catalog

Join the network first. If **Card Status** says time is still syncing, wait. HTTPS waits on that clock.

If a2cogs.com is blocked on your LAN, set **Image/Audio Source** to a local share (Chapter 10). Browse then uses Your source. The hub may fall back to a plain list.

## A disk will not boot

| What you see | What to do |
|:-------------|:-----------|
| No B on the row | That disk image is not a self-booting ProDOS volume. Mount it as data with a digit. |
| Boot starts, then hangs | Try another title. Confirm **Card Status** still has an address. |
| A pause of several seconds, or a read error, part way through a boot | The server holding the disk image stopped answering. The card waits 8 seconds, asks again on a new connection, and reports a read error if that gets no answer either. Check that the server or Image Manager is running and start again. |
| Same disk image on two drives | Clear one. The card will not mount a duplicate. |
| Browse says "Same name as drive 3" | Another drive already holds a disk with that volume name, maybe the same image from a different source. Clear that drive (X on Disk Drives) and pick again. Firmware 1.41 or later; before that GS/OS asked you to rename one of them. |
| GS/OS "can't read" a disk you just mounted while music plays and a network program is connected | Fixed in firmware 1.41. The card ran out of buffers with the radio, a Marinetti connection and the boot disk all holding one. Update from About / Update. On older firmware, stop the music or mount before connecting. |
| Saving to a disk on your share sometimes ends in I/O ERROR, or you read old data after a save or a change of disk | Update to 1.55. Older firmware could mix up a read and a write or use a reply for the previous disk. Check the saved file against a good copy. |
| ProDOS 8 stops at the Monitor on an Apple //e during startup, sometimes with `2885-` or `2886-` and a `*` | Update to 1.55. If you can't get to the menu, turn the computer off and on and try again. |
| 8-bit machine, GS title | Use the 8-bit list, or a title marked 8b. |
| CoGS Web 8-bit stops at a screen that says the IIe has 64K, or shows text with every second letter missing | The program needs 128K, which is the Extended 80-Column Card in the auxiliary slot. With the power off, check that the card is the extended one and is pressed down into its slot. Chapter 11 has more. |
| IIGS: `system error $0201` and a Restart button while GS/OS is starting | The computer has less memory than GS/OS needs, which is 1 MB at the least. The card is working. Hold M through power-on and boot an 8-bit disk such as Total Replay, or add a memory card. Chapter 5 lists what each kind of disk needs. |
| ProDOS 8 does not see a new drive | Restart from the CoGS slot. GS/OS sees live mounts. |
| GS/OS progress bar keeps starting over, A2FPGA in the machine | Another card is answering for the CoGS slot. See the next section. |

: Disk will not boot

## Other cards in the machine

An A2FPGA (A2N20v2) HDMI card with its standard firmware emulates a Super Serial Card in slot 2, a Mockingboard in slot 4, and a SuperSprite in slot 7, and it answers reads to those slots no matter which slot it is plugged into. CoGS in slot 2, 4, or 7 then shares its slot with an emulated card. The GS/OS boot from CoGS restarts its progress bar over and over and never reaches the Finder, and the HDMI picture may break up at the same time. Move CoGS to slot 5, 6, or 1, or flash the A2FPGA with a build that leaves the slot free (MB4, SSC2, SSC2-MB4, or VIDEO-ONLY).

With the A2FPGA on its VIDEO-ONLY build and CoGS in slot 5, we have also seen a rare lost byte during long transfers (a slideshow with music playing stopped after a few slides, and **CoGS Config** reported `CoGS card not answering` about 30 seconds later). Press a key to return to the Finder; the card and the music keep running. The same tests run clean with the A2FPGA removed. This is being looked at with the A2FPGA developer.

## AppleSqueezer with an SD card

Two things about an AppleSqueezer v2 with an SD card (core 14 or later), both of them settings rather than faults.

**Startup = ROM Disk stops booting.** The IIGS's ROM Disk is a unit on the built-in slot 5 SmartPort firmware, and the Squeezer's SD boot rides on it. Slot 5 set to **Your Card** switches that firmware off, so the machine stops at `Check Startup Device` whether CoGS is in slot 5 or the slot is empty. Set slot 5 back to **Smart Port** and put CoGS in another slot. **Startup = Scan** finds the CoGS card (7 down to 1) before the SD, so choose **ROM Disk** or the CoGS slot as the startup device rather than Scan.

**Only the first SD partition shows after a CoGS boot.** The first partition mounts through the slot 5 firmware; the others need Antoine Vignau's `ASSDDriver` in `System:Drivers` on the disk you booted. `cogsall.2mg`, `cogsasq.2mg`, `gsfly.2mg`, `Demoscene_GSOS_r2.2mg` and `Communications.hdv` in Browse Disks carry it since 2026-10-29. For your own boot disk, copy `ASSDDriver` from the `Drivers` folder on `cogsutil.2mg` into `System:Drivers` and restart. On a machine without an AppleSqueezer the driver finds nothing at startup and GS/OS leaves it out.

**CoGS Config took no keys with EasyAccess installed.** The Squeezer's SD System image ships with `System.Setup:EasyAccess` (Apple's sticky keys). Firmware before 1.39 waited for a key with interrupts off, and EasyAccess delivers the keyboard through an interrupt, so the menu drew and then nothing happened, Ctrl-OpenApple-Reset included. 1.39 fixes it; power cycle and update from **About / Update**.

## Asking for help

Open **About / Update** (press 0) and press **D**. The Support Snapshot is one screen with the card's firmware, card ID, link, address, uptime, memory, and, when something has failed, an **Errs** line naming what failed and why. Take a photo of the screen right after the problem happens and send it to info@a2cogs.com with a sentence on what you were doing, or post it in the **#cogs** channel on the Apple2Infinitum Slack. That one picture usually answers the question. If you photograph the About page instead, the ID is on its top line.

After restarting, open **About / Update** and press **D** twice for **Last Session**. Firmware 1.54 saves up to eight disk errors or late replies from the previous session. A late reply was ignored. `WRITE-BEHIND FAULT` means the share didn't receive all the changes. Check the file before replacing a backup.

## Audio problems

Wait for **CoGS Config** to appear, then open Browse Audio from there, not from a file CDA.

If play is choppy, System Speed was Normal. Play forces Fast for the session. After you stop, set Fast in the IIGS Control Panel if you want it to stay.

A program that owns the Ensoniq will cut off background play. Stop from the player first.

A system error $0201 when you launch a program with the radio or a track playing in the background means the program is ProDOS 8 (Total Replay is one). Switching to ProDOS 8 shuts down the toolbox the player runs on. Restart, and stop the player before you launch that program.

Delete `COGS.CDA` if both that file and **CoGS Config** are in the menu.

## Network game problems

The game says it cannot reach the lobby. The card is not online, or its clock is not set yet. Check the card menu's status line for an address, and wait for `Time` to stop saying `syncing`. HTTPS waits on the clock.

Nobody comes to the table. Open `https://lobby.a2cogs.com/` in a browser. If nobody else is waiting for your game, there is nobody to play. Arrange a time with a friend and use a room code. If you both entered a code and still do not match, compare the codes character for character; they must be identical and you must be running the same version of the game.

The game says the connection dropped. The other player left, their machine went away, or the table sat idle for ten minutes with no move from either side. Start a new network game.

Your opponent appears as "Opponent". The other player's game did not send a name. Nothing is wrong with the connection.

## An 8-bit program wants an Uthernet

A ProDOS 8 program that reports an adaptor error, or says it cannot find the network card, was built for the Uthernet or Uthernet II. It looks for that card's chip in the slot and stops when it does not find one. CoGS does not answer as an Uthernet, and that does not change with a setting. 8bit-Slicks in Total Replay II is one example; ADTPro and the stock IP65 programs are others.

Why the two machines differ. On the IIGS, Marinetti has a pluggable link layer, so the CoGS link layer makes existing Marinetti programs run over the card with no change to them. On 8-bit machines the IP65 network stack is built into each program along with its card driver. A program picks up the CoGS driver when its author builds it that way, the same relink that gives it an Uthernet II or a LANceGS build. Telnet, wget, and a clock have been built this way as a proof of concept.

If a program you want has not been built for CoGS, ask its author. The driver is small, the build is a relink against a different driver library, and we will help (Chapter 9 of the Technical Reference, and info@a2cogs.com).

## CoGS Config is missing

This is expected for about ten seconds after the Finder appears, and the whole time you sit in the Desk Accessories menu. Go back to the desktop. Open the menu again.

If it never appears, the card is not being polled (wrong slot setting, or the machine never reached a desktop that talks to the slot). Boot a disk from the card so GS/OS sees the drives.

## Printing problems

Open **Printing** (R on the card's menu) and press T for a test page. If it prints, check the program's setup. In ProDOS 8 choose an ImageWriter II in the card's slot. In GS/OS check that **DC Printer** has **CoGS.Card** as the port for your driver (Chapter 17).

| Symptom | Check |
|:--------|:------|
| Find/Connect lists no printers | The printer is on, on the same network as the card, and takes AirPrint. Type its address with S if it still does not show. |
| The test page never comes out | Read the line at the bottom of the Printing page. Chapter 17 lists each message. |
| A ProDOS 8 program finds no printer | Printing is ON on the Printing page, and the computer has been started again since it was turned on. The disk was started from the card. |
| `PR#n` prints, and nothing shows on the screen | That is how the card's printer works. Type `PR#0` to get the screen back. |
| A few lines of text do not print right away | The card holds a page of text for a minute in case more is coming. A form feed sends it at once. |
| A GS/OS program says no printer is picked | Pick one on the Printing page. GS/OS and the card's menu share the same printer. |
| Only ImageWriter works | Update to 1.55 and replace the port driver with `Harmonie/CoGS.Card` from cogsutil. For Harmonie, copy both files for your driver and choose Internal rendering. |
| LaserWriter says `No network-not supported` | Click OK. CoGS.Card prints without AppleTalk. |
| `The print job was not confirmed.` | Check the printer before printing again. It may have received the job. |
| Print Shop GS says its disk is write protected | The catalog's disk cannot be written to. It is set up for the card in slot 7 (Chapter 17). |
| Colors in a printed picture show fine lines | Set Dots to BLENDED on the Printing page. |

: Printing checks

## Messages

These are the lines you will see most often.

| Message | Meaning |
|:--------|:--------|
| `Wi-Fi connected` with an address | Join succeeded. |
| `Time: syncing... (HTTPS waits on it)` | Clock is not set yet. Wait before Browse. |
| `Path: Ethernet (Wi-Fi is fallback)` | The cable is the live path. |
| `Not saved: that image is on drive n` | Duplicate mount refused. |
| `Not a bootable image` | Return on a data disk. Mount it with a digit. |
| `CoGS settings cleared` | Factory Reset finished. Firmware is unchanged. |
| `LL: ... = CARD IP! use another` | Marinetti and the card share one address. Change one of them. |
| `DUPLICATE` after the address on Card Status | Another machine on the network is using the card's address. Give the card a different one on the Card IP page, or switch it to DHCP. |
| `Player failed: not enough memory.` | The audio player needs a IIGS with 2 MB or more. Disks and the rest of the menu still work. |
| `Error 12` on play | The card ran out of a resource. Open the Support Snapshot (About, then D); its Errs line names which one. Send the photo. |
| `Your source moved` | The Mac's address changed. Save the new URL. |
| `No local copy on this share.` | CoGS Catalog Local R/W points at a share that has not downloaded the catalog. Download it in Image Manager (Chapter 10), then press Return to retry. |
| `none` or `?` on the Browse Disks C row | `none`: that share has no copy of the catalog. `?`: the share did not answer; check that Image Manager is running and sharing. |

: Common messages

# Specifications

## Card

| Item | Specification |
|:----------|:------------------------------------|
| Host computers | Apple ][+, Apple //e, Apple IIGS (slots 1 to 7). Apple /// (slots 1 to 4, firmware 1.55 or later) |
| Processor | Raspberry Pi Pico 2 W (RP2350, 200 MHz, 520 KB SRAM, 4 MB flash) |
| Wi-Fi | 802.11n, 2.4 GHz. WPA2 and WPA2/WPA3 mixed. WPA3-only will not join |
| Ethernet | 10/100BASE-T, RJ45 (W5500) |
| Bus interface | Three 74LVC245 transceivers, sixteen I/O registers, slot and shared ROM |
| Update | About / Update over the network. Apple /// requires 1.55 or later |

: Card specifications

## Disk

| Item | Specification |
|:----------|:------------------------------------|
| Interface presented | SmartPort / ProDOS block device. SOS via its block driver |
| Disk image formats | 2MG, ProDOS-order PO and HDV |
| Volume size | Up to 32 MB per disk image |
| Drives | Apple II: eight units, four in slot 3. SOS: two, `.PROFILE` and `.PB2` |
| Sources | a2cogs.com catalog, any HTTP(S) server with range requests, Image Manager |

: Disk specifications

## Printing and screenshots

| Item | Specification |
|:----------|:------------------------------------|
| Printers | Network printers that take AirPrint (IPP with Apple Raster), found by Bonjour or by address |
| SOS | Text printing preview on Apple Writer and Business BASIC test disks with the CoGS `.PRINTER` driver |
| ProDOS 8 | ImageWriter II on a Super Serial Card in the card's slot |
| GS/OS | `CoGS.Card` port with CoGS Native, ImageWriter, LaserWriter (System 6.0.4), LaserJet III, DeskJet 560C or Epson LQ |
| Page | US Letter or A4. ImageWriter draws at 300 dpi. CoGS Native offers up to 1200 dpi. Actual resolution and color depend on the printer. DeskJet 560C and Epson LQ also support US Legal |
| LaserWriter | PostScript if the printer accepts it. Limited grayscale draft on portrait US Letter for Apple Raster printers without PostScript |
| Text | The ImageWriter II's draft and correspondence faces at its pitches, MouseText |
| Connection | IPP on port 631. Encrypted (TLS 1.2) when the printer asks for it or Encrypt is on. The printer's certificate is not checked |
| Screens printed and saved | Super hi-res 320 and 640. Text 40 and 80 columns, lo-res, double lo-res, hi-res, double hi-res |
| Screenshots kept | Four, on the card. PNG download from the card's web page (HTTP, port 80), with an optional password |

: Printing and screenshot specifications

## Audio and pictures (IIGS)

| Item | Specification |
|:----------|:------------------------------------|
| Audio output | Ensoniq DOC through the IIGS audio output. Stereo with a stereo card |
| Audio formats | SoundSmith songs. PCM tracks. Internet radio decoded on the card |
| Tool sets | Tool 226 and Tool 219, supplied by the card |
| Picture viewer | Super Hi-Res 320 by 200, HGR 280 by 192, double hi-res 560 by 192 |
| Not shown | 3200-color stills |

: Audio and picture specifications

# CoGS for MegaFlash on the Apple IIc

An Apple IIc has no slots, so a CoGS card cannot go in one. MegaFlash is a board that fits inside the IIc and carries a Raspberry Pi Pico 2 W, the same processor and Wi-Fi radio the CoGS card has. CoGS for MegaFlash is firmware for that Pico. It adds the CoGS menu, the disk catalog and CoGS Web to the IIc. MegaFlash's flash drives, boot menu, control panel and clock are still available.

This chapter covers what is different on a IIc. The rest of the manual is written for the CoGS card. The Apple /// instructions in Chapter 18 don't apply to MegaFlash.

| Chapter | On a IIc |
|:--------|:---------|
| 3, Installing the Card | Does not apply. See *Installing the firmware* below. |
| 4, The CoGS Menu | The same pages, with a **Settings** row and a **Boot** row added. |
| 5, Disks | The same catalog and the same marks on each row. There are two streamed drives, D1 and D2, and MegaFlash's flash drives come after them. |
| 6, 7 and 9, Audio, Pictures and GS/OS | IIGS only. |
| 8 and 12, The Game Room and Messenger | Not on a IIc. Those programs look for a CoGS card in a slot. |
| 10, Sharing Your Own Disks | The same. A share is saved on **Image/Audio Source** and opens from Browse Disks. |
| 11, CoGS Web | The 8-bit program, **CoGS Web 8-bit**, runs on a IIc. See *CoGS Web* below. |
| 13, Updating the Firmware | From the menu, with one more step. See *Updating* below. |

: The other chapters on a IIc

## What you need

- An Apple IIc or IIc Plus with a MegaFlash board installed and working. MegaFlash needs its own ROM chip in the IIc. If the IIc has a ROMX in the ROM socket, the MegaFlash ROM chip has to go in instead.
- A Raspberry Pi Pico 2 W on the board. The firmware does not run on the older Pico W.
- A Wi-Fi network on 2.4 GHz and its password. Wi-Fi joins WPA2 and WPA2/WPA3 mixed networks. A WPA3-only network will not join. MegaFlash has no Ethernet port, so Wi-Fi is the only way onto the network.
- The unlock code from your order email.

## What changes from the stock MegaFlash firmware

CoGS for MegaFlash replaces the firmware the board came with. The flash drives and what is on them are kept.

- There is no RAM disk and no Slinky memory card emulation. CoGS uses that memory for secure connections.
- Disk images are not transferred over Wi-Fi by TFTP. Browse Disks and the streamed drives do that job. Transfer over USB in terminal mode is still in the control panel.
- Network time comes from CoGS. Set the offset from UTC on **Clock & Time** in the CoGS menu. MegaFlash's own Network Time Sync and time zone settings are not used.
- The Wi-Fi test in MegaFlash's control panel answers that there is no Wi-Fi. Join the network from the CoGS menu.
- Uthernet II emulation is off until you switch it on. See *Uthernet II emulation* below.

## Installing the firmware

Use the installation instructions supplied with your MegaFlash order. Keep the IIc off while installing the firmware. The firmware for the standard CoGS slot card won't work on MegaFlash. For later updates, use the MegaFlash menu as described under *Updating* below.

## Unlocking

The firmware is locked until it has been unlocked once with the code from your order email. Until then the flash drives and the CoGS menu are off, and every power-on opens the Unlock page. One code unlocks one MegaFlash.

```
 CoGS for MegaFlash is locked.

 Unlock it once with the code from
 your order email.


>1 Join Wi-Fi       Not joined
 2 Enter the code   Join Wi-Fi first
```

1. Press Return on **Join Wi-Fi**. The Wi-Fi page opens. Press Return to scan, press the digit next to your network, type its password and press Return.
2. When the page says the network is saved, press Esc. The code entry opens.
3. Type the ten characters of the code and press Return. Lower case is fine, and the dash goes in by itself. Delete backs up.
4. The page says "Checking the code with a2cogs.com." for a few seconds, then "Unlocked."
5. Press Return. The CoGS menu opens.

The board is now registered with a2cogs.com, and the code will not unlock any other board. It does not ask again after an update or a reinstall. Keep the order email. If MegaFlash's settings are ever erased, the same code unlocks the same board again.

Esc on the Unlock page starts the IIc from its own disk drive for that one power-on.

The page shows the Board ID near the bottom. Include it when you write to info@a2cogs.com about a code.

## The first start

The unlock saves your Wi-Fi network, so most boards never show the lines below. On an unlocked board with no Wi-Fi network saved, the IIc says so under "Apple //c".

```
       No Wi-Fi network is set up
           Starting F3 in 8 s

      Press a key for the CoGS menu
```

Tap any key and the CoGS menu opens. Press 1 for **Wi-Fi/Network**, press Return to scan, pick your network and type its password. Chapter 4 covers that page.

If you do nothing, the count runs down and the first flash drive starts as it did before. If no flash drive can start the IIc, there is no count and the CoGS menu opens by itself. Esc on the menu then goes on to the IIc's own disk drive.

These lines stop showing once a network is saved. They also do not show when a flash drive is the boot drive, which is the setting for a IIc that will not use Wi-Fi.

## Drives

| Name | What it is |
|:-----|:-----------|
| D1, D2 | The two streamed drives. Each holds a disk image that MegaFlash fetches over Wi-Fi as the IIc reads it. |
| F3, F4 and up | MegaFlash's flash drives, in their usual order. |

: Drive names on a IIc

The names match the digit keys, and they are the same on every CoGS page and in MegaFlash's control panel (Drives Enable, Format).

A streamed drive from the a2cogs.com catalog is read-only, as Chapter 5 describes. A disk installed on a flash drive is a copy the IIc can write to, so saved games and high scores stay.

## Keys at power-on

Tap, don't hold.

- Do nothing and the IIc starts from the boot drive.
- When "Apple //c" is on the screen, tap a digit to start from that drive. 1 and 2 are the streamed drives, 3 and up are the flash drives, and 0 is drive 10.
- Tap M or C for the CoGS menu. MegaFlash's control panel opens from **Settings** in that menu.
- A key held down from before the power switch also opens the CoGS menu, whatever key it is. At power-on the IIc's keyboard can say that a key is down but not which one, so a held 3 does not start drive 3.

The CoGS menu also opens from MegaFlash's own boot menu. Hold Closed Apple and Control and press Reset, then press C for **Control Panel**. An older MegaFlash ROM such as 1.0.2 lists it as **7) Control Panel**, and C works there too. A IIc Plus has no Closed Apple key. The key in its place is labeled Option.

## Starting from a streamed drive

When the boot drive is D1 or D2, MegaFlash has to join Wi-Fi and open the disk image before the IIc can start from it. The screen shows this while it does.

```
         Starting D1 over Wi-Fi
         Waiting for Wi-Fi  7 s

    Press a key to start F3 instead
         Press M for CoGS Menu
```

The number counts seconds. Joining usually takes 5 to 10 seconds from power-on. When Wi-Fi is up, the second line changes to `Wi-Fi connected. Opening D1`, and the IIc starts the moment the disk image is open.

Tap any key but M to stop waiting. The IIc starts from the first flash drive two seconds later, and the key is not typed into the program that starts. Tap M and the CoGS menu opens.

| The screen says | What happened |
|:----------------|:--------------|
| `Wi-Fi not connected. Starting F3` | Wi-Fi did not join in 45 seconds. The first flash drive starts. |
| `D1 not reachable. Starting F3` | Wi-Fi is up and the disk image did not open. Its address is wrong or its server is down. |
| `Press a key to skip D1` | No flash drive can start the IIc, so there is nothing to start in D1's place. |

: Lines at power-on

F3 in these lines is whichever flash drive comes first. None of this shows when a flash drive is the boot drive. The IIc then starts from flash at once.

## The CoGS menu on a IIc

Tap M or C at "Apple //c", or hold any key at power-on. The pages are the ones in Chapter 4. Browse Audio and Browse Pictures are not there. Under Network, Media and System there is a fourth group, headed **MegaFlash**, with two rows of its own. They read `M Settings` and `B Boot`, and the Boot row goes on to name the drive it starts, such as `B Boot F3` and the volume's name.

| Key | Opens |
|:----|:------|
| 1 | Wi-Fi/Network |
| 2 | Network Tools |
| 3 | Browse Disks |
| 6 | Disk Drives |
| 7 | Image/Audio Source |
| 8 | Card Status |
| 9 | Clock & Time |
| 0 | About / Update |
| X | Factory Reset |
| M | Settings (in the MegaFlash group) |
| B | Boot, which starts the drive named on the row (in the MegaFlash group) |

: Main menu keys on a IIc

### Browse Disks

The hub, the lists and the marks are in Chapters 4 and 5. Three keys act on a row.

- Return puts the disk image on D1, makes D1 the boot drive and starts the IIc from it.
- 1 or 2 puts it on that streamed drive without starting it.
- I installs it on a flash drive.

On Recent and Favorites the I key is named on the line above the footer.

### Install to Flash

I on a Browse row opens **Install to Flash**, with the title and its size at the top and a list of the flash drives under `Copy it to which flash drive?`

1. Move to a flash drive and press Return.
2. If the drive is not blank, the page names what is on it and asks before replacing it. Y replaces everything on that drive. N goes back.
3. The page counts blocks while MegaFlash copies the disk image. Esc stops the copy.
4. `Installed to F3.` means the copy is whole. Return starts the IIc from it now.

To start from that drive every time, select it on **Disk Drives** and press Return.

| The page says | What to do |
|:--------------|:-----------|
| `F3 is not complete. Install again.` | The copy was stopped or the download failed. Install the disk again. |
| `The image is too big for F3.` | Pick a smaller disk image. |
| `F3 is switched off. O on Disk Drives switches it on.` | Switch the drive on, then install. |
| `It has no boot block. Start it from a disk that boots.` | The disk is a data disk. It is installed, and it will not start the IIc by itself. |

: Install to Flash messages

### Disk Drives

D1 and D2 are at the top and work as Chapter 4 describes. E edits the address, R opens the recent list, and X or 0 clears the drive. The flash drives are listed under them. Down from D2 moves into the flash rows.

A `*` marks the boot drive. With a flash drive selected, the page shows its volume name and size and how ProDOS sees it.

| Key | On a flash drive |
|:----|:-----------------|
| Return | Makes it the boot drive. |
| O | Switches the drive on or off. It is the same switch as Drives Enable in MegaFlash's control panel. ProDOS does not see a drive that is off. |
| Esc | Back to the menu. |

: Disk Drives keys on a flash row

Return on D1 makes D1 the boot drive again. If D1 is the boot drive and has nothing on it, the first flash drive starts.

B turns the power-on **CoGS Boot Menu** on or off, as in Chapter 4. On a IIc it lists D1, D2 and the flash drives, counts down to the boot drive, and shows whether Wi-Fi is connected. A digit, or Up and Down with Return, starts that drive. M opens the CoGS menu.

### Settings

M on the main menu. Up and Down select a row, Return changes it, and Esc goes back.

**Boot from the CoGS mounted disk.** On, the IIc starts from the drive with the `*` on Disk Drives. Off, it starts from its own drives, like a IIc without the board. Closed Apple-Control-Reset then opens MegaFlash's boot menu, where **MegaFlash (Drv 1)** starts the CoGS disk and **Control Panel** opens the CoGS pages. On a IIc Plus that is Option-Control-Reset.

**Uthernet II emulation.** On or Off. A change takes effect the next time the IIc is switched on.

**MegaFlash control panel.** Return opens it. Applesoft FPU, Format, Erase All Settings and MegaFlash's own Boot and Drives Enable switches are there. Esc in the control panel comes back to Settings.

## Uthernet II emulation

MegaFlash can answer as an Uthernet II card in slot 4, so programs written for that card reach the network through MegaFlash's Wi-Fi. This is a MegaFlash feature. A CoGS card in a slot does not do it (Chapter 14).

It is off after the initial CoGS firmware flash, even on a board that had it on with the stock firmware.

1. Open **Settings** in the CoGS menu.
2. Move to **Uthernet II emulation** and press Return so it reads On.
3. Switch the IIc off and on.

An ip65 program then finds the card in slot 4. A program that reads its slot from an `ETHERNET.SLOT` file needs that file to say 4. Without the file, ip65 programs look in slot 3 and report no device. It has run on a real IIc with WGET65, which looked up a name, connected, and saved a page to disk while a streamed drive was open.

Uthernet II emulation takes about 56K of MegaFlash's memory while it is on. Switch it off when it is not needed, so CoGS Web has more room.

## CoGS Web

The IIc runs **CoGS Web 8-bit**, the 8-bit CoGS Web program. It is in the catalog under that name. Chapter 11 has its keys and its screens under *CoGS Web 8-bit*.

CoGS Web runs from a streamed drive, D1 or D2. More of MegaFlash's memory is free when it runs from a flash drive (F3, F4 and up), so more pictures load as you browse.

To run it from a flash drive, install it there and start the IIc from the copy.

1. In Browse Disks, press I on **CoGS Web 8-bit** and install it on a flash drive.
2. On Disk Drives, clear D1 and D2 with X.
3. Start the IIc from the flash copy.

A streamed drive keeps a secure connection open for as long as its disk image is mounted, and that takes memory a page could use. With the program running from D1, a long page with many pictures can come back as a page that says there is no room. Uthernet II emulation takes memory as well, so leave it off while you browse.

## Updating

1. Open the CoGS menu and press 0 for **About / Update**.
2. Press U. MegaFlash fetches the list of versions over Wi-Fi.
3. Pick a version and press Return to read its notes, then Return again to install.
4. MegaFlash downloads the file and checks it. Nothing is changed until the check passes. Esc during the download stops it.
5. The page says to wait 30 seconds. MegaFlash restarts by itself and rewrites its firmware in that time. Leave the power on.
6. After 30 seconds, switch the IIc off and on.

Wi-Fi settings, MegaFlash settings and every drive are kept, and the board stays unlocked. If the download fails or the check does not pass, the page says so and the firmware that was running stays.

About / Update shows the version. A firmware file for the CoGS card does not run on MegaFlash, and the list on this page holds MegaFlash versions only.

## If something goes wrong

**The menu won't open.** Check the installation instructions supplied with your order or write to info@a2cogs.com.

**"Invalid code."** a2cogs.com does not know that code. The code has no I, L, O or U, and a 0 in it is a zero. Check it against the order email and press Return to type it again.

**"Code already used."** That code unlocked another MegaFlash. If the code is yours, write to info@a2cogs.com with the Board ID.

**"Wi-Fi did not join."** The code is checked with a2cogs.com, so the board has to be on Wi-Fi. Check the network name and the password. The network has to be 2.4 GHz with WPA2.

**"a2cogs.com did not answer."** Wi-Fi is joined, and the code was not checked and is not used up. Wait a minute and press Return.

**"Too many tries."** After ten wrong codes in an hour, a2cogs.com stops checking codes from that board for an hour. Check the code against the order email and try again later.

**A network program fails in an odd way.** Switch the IIc off and press the MegaFlash board down into its socket. A board that is a little loose can start the IIc from its drives and still make a network program fail to connect.

**An ip65 program says no device.** Uthernet II emulation is off, or the program is looking in slot 3. See *Uthernet II emulation*.

**`D1 not reachable` at power-on.** The address on D1 is wrong or its server is down. The IIc starts from the first flash drive. Open Browse Disks and pick the disk again.

**`Wi-Fi not connected` at power-on.** Open the CoGS menu and look at **Wi-Fi/Network**. Chapter 14 has the checks for a network that will not join.

**CoGS Web leaves pictures out, or says a page has no room.** Run the program from a flash drive with D1 and D2 empty and Uthernet II emulation off. See *CoGS Web*.

**MegaFlash's Wi-Fi test says there is no Wi-Fi.** That test is not used with this firmware. **Card Status** in the CoGS menu shows the network.

# Printing and Screenshots

The card prints directly to a printer on your network. GS/OS programs can use CoGS Native for color or black at up to 1200 dpi, Apple's ImageWriter or LaserWriter driver, or a Harmonie driver. ProDOS 8 programs see an ImageWriter II in the card's slot.

It also saves the screen. From CoGS Config on a IIGS you print the screen that was up, or keep it on the card and download it from a web browser as a picture.

## What you need

- A CoGS card joined to a network. ImageWriter and screenshots need firmware 1.52 or later. The other GS/OS drivers need 1.54 and the new `CoGS.Card` file. Update the card first (Chapter 13).
- A printer on the same network that takes AirPrint. Most network printers sold in the last ten years do. A printer that works only with a driver from its maker does not.
- For printing from GS/OS, the printing files on your boot disk. The CoGS boot disks have them. *Printing from GS/OS* below lists them for a disk of your own.

## Printing text from the Apple ///

On an Apple /// with firmware 1.55 or later, press **R** for **Printing** in the Main Menu. Press **F** to find an AirPrint printer and select it by number, or **S** to enter its IPv4 address. Choosing a printer turns printing on. If it's already selected but off, press **O**. The card remembers the same printer in either computer.

Press **T** to send a test page directly from the card. You don't need an SOS disk for that. Paper choices on the Apple /// are Auto, US Letter and A4. A saved GS/OS DJ/LQ Legal setting reads as Auto here until you change Paper.

[SOS text printing](https://a2cogs.com/iii/#printing) is in preview. The examples below require an Apple Writer or Business BASIC test disk with the CoGS `.PRINTER` driver on D1. These disks aren't available for download. The regular catalog disks don't include the driver.

In Apple Writer, type a line, press Control-P, type `NP` and press Return. In Business BASIC, enter these lines and type `RUN`:

```
10 OPEN #1, ".PRINTER"
20 PRINT #1;"HELLO"
30 CLOSE #1
```

These programs send text only. The test page and the SOS driver have been checked in emulation. The remaining instructions in this chapter cover the Apple II.

## Picking a printer

Open the card's menu and press **R** for **Printing**. The page is the same in the startup menu and in the CoGS Config desk accessory.

![The Printing page with a printer picked](https://a2cogs.com/docs/img/print/cda-printing.png){width=80%}

Press **F** for **Find/Connect**. The card looks on the network for a few seconds and lists the printers that take AirPrint, each with its address. Press a printer's number. Picking one saves it and turns printing on.

![Find/Connect lists the printers on the network](https://a2cogs.com/docs/img/print/cda-printing-find.png){width=80%}

The card then asks the printer what it takes, and the top of the page shows the answer.

| Row | What it shows |
|:----|:--------------|
| Printer | The name the printer gives itself |
| Address | The printer's address on your network and the port the card prints to |
| Pages | The page the card sends: dots an inch, color or black, US Letter or A4 |

: The top of the Printing page

If the printer is on and does not show in the list, press **S** for **Set manually** and type its address as the printer's own panel shows it. The card prints to port 631 at that address.

Press **T** for a **Test page**. It prints the firmware version, the printer, your settings, both type faces, the MouseText characters and the seven colors. The line at the bottom of the page follows it from `Sending to the printer...` to `Printed 1 page.` The last line on the paper names the sheet, US Letter or A4, and is the last line of text that fits it.

![The test page](https://a2cogs.com/docs/img/print/test-page.png){width=60%}

**X**, **Clear printer**, forgets the printer and turns printing off. The settings stay.

## Settings

Each key changes one setting and saves it. Dots and Colors affect ImageWriter output.

| Key | Setting | Choices |
|:----|:--------|:--------|
| O | Printing | **ON** or **OFF**. It decides whether a ProDOS 8 disk started from the card finds a printer in the card's slot. A change takes effect the next time the computer starts |
| D | Dots | **BLENDED** blends the dots of a picture into even color and leaves text as it is. **DOT PATTERN** prints each dot where the program put it. **RIBBON** prints each dot the size an ImageWriter II makes it, so dots run together as they do on paper from that printer |
| C | Colors | **SCREEN** prints colors closer to the screen's. **RIBBON** prints the ribbon's own cyan, magenta and yellow and the colors they mix to |
| E | Encrypt | **ON** sends pages over an encrypted connection. The card asks the printer first, and changes the setting only when the printer answers that way |
| P | Paper | **AUTO** uses the paper the printer says it has. **US LETTER** and **A4** set the paper yourself, for a printer that names the wrong one. **DJ/LQ LEGAL** is for US Legal with DeskJet 560C or Epson LQ. Other drivers treat it as AUTO |

: Printing settings

A card starts with Dots BLENDED, Colors SCREEN and Paper AUTO. That suits a laser or inkjet printer. On DOT PATTERN, a picture from a GS/OS paint program shows fine lines in its filled areas, because the program's printer driver draws a color as a pattern of dots.

> **Note.**
> Encrypt keeps a page from being read off your network. The card does not check the printer's certificate, so it does not prove which printer answered. Some printers offer only an older kind of encrypted connection that the card does not make. With one of those, E says `The card could not make an encrypted connection to this printer. Encrypt stays off.` and pages go as before.

## A4 paper

On AUTO the card asks the printer which paper is loaded, and the Pages row shows `US Letter` or `A4`. If the row names the wrong paper, press **P** until it shows the right one. The setting is saved and is used by the next page.

An A4 sheet is a little narrower than US Letter and close to two thirds of an inch longer. For ImageWriter output the card trims about 3 mm from each side of the page, which is white margin in most programs.

- With ImageWriter under GS/OS, choose **A4 Letter** in the program's **Page Setup**. The page then runs the length of the sheet. With US Letter chosen there, the page is 11 inches long and the rest of the sheet is white.
- From a ProDOS 8 disk, a page is 66 lines, 11 inches, as it is on US Letter. It prints from the top of the sheet and the rest is white. Print Shop and AppleWorks need no change. A program set to a page longer than 11 inches prints its last lines on a second sheet.

## Printing from a ProDOS 8 disk

With Printing **ON** and a printer picked, a ProDOS 8 disk started from the card finds an ImageWriter II on a Super Serial Card in the card's slot. The card is still the disk it booted from. The Printing page names the slot.

- From BASIC, `PR#7` sends what follows to the printer when the card is in slot 7, and `PR#0` ends it. The text does not show on the screen while it prints.
- In a program, choose an ImageWriter II, or an ImageWriter, and give the card's slot as the printer's slot. In AppleWorks, add an Apple ImageWriter II on that slot. In Print Shop GS, choose the ImageWriter II with a color ribbon and a Super Serial Card in that slot.

Text prints in the ImageWriter II's own draft and correspondence faces at its pitches, with MouseText. Graphics print in the ribbon's seven colors.

![A Print Shop GS sign, as the card sends it to the printer](https://a2cogs.com/docs/img/print/print-shop-sign.png){width=60%}

A page of text is held on the card until the program ends the page, the sheet is full, or a minute goes by with nothing more. So a few `PRINT` lines come out together a minute after the last one. A form feed sends the page at once.

> **Note.**
> A disk from the card's catalog cannot be written to. A program that keeps its printer choice on its own disk cannot save one there. **Print Shop GS (CoGS)** in the catalog has its setup saved for slot 7, so it prints with the card in slot 7. To print from another slot, run the program from a disk it can write to: **CoGS Catalog Local R/W**, or a disk image on your own share opened from **Your source** (Chapter 5).

A disk that boots GS/OS is not changed by this setting. Printing from GS/OS is next.

This way of printing has run on an Apple IIGS and on a 128K Apple //e, where AppleWorks 3.0 printed with the card in slot 7.

## Printing from GS/OS

Pick your network printer on the card's **Printing** page. In GS/OS, **DC Printer** chooses the driver that draws the page. Leave the port set to **CoGS.Card** whichever driver you choose. Printing ON or OFF on the card applies only to ProDOS 8.

The CoGS boot disks start with **ImageWriter** on **CoGS.Card** selected. You can print right away from Teach or a paint program. The System 6.0.4 disks include all six drivers. **CoGS Boot (System 6.1)** has all except LaserWriter.

### Choosing a driver

Open **Control Panels**, then **DC Printer**. Choose the driver and **CoGS.Card**. Open **Page Setup** in your program after changing drivers. Each has its own settings.

| Driver | When to use it |
|:------------------|:--------------------------------------------------------------|
| CoGS Native | Black or color on US Letter or A4, at 300, 600 or 1200 dpi |
| ImageWriter | Programs set up for an ImageWriter II. Try Standard or Best, in color or black and white |
| LaserWriter | PostScript output on a printer that accepts it, or a limited grayscale draft on a raster printer |
| LaserJet III | Black at up to 300 dpi |
| DeskJet 560C | Black or color up to 300 dpi. For 600 x 600, choose **600 x 300** and **B&W** |
| Epson LQ | Up to 360 dpi |

: GS/OS drivers on CoGS.Card

**CoGS Native.** Choose 300 dpi or **More...** in Page Setup. Choose the same paper as on the card's Printing page. Both sizes print upright. In **Print** you can change the resolution, check **Color**, choose 1 to 99 copies or set a page range with **From** and **To**. Command-period cancels the job. Sheets already sent may still print.

Leave **Fit single pictures** checked to print a single 320 by 200 picture from Platinum Paint 8 inches wide and 5 inches high. Uncheck it for the original size. The setting doesn't enlarge pictures placed in a document.

Higher resolutions can take longer. A printer that offers 600 dpi but not 1200 prints a 1200 dpi request at 600. Black text may look darker that way. The fonts are still bitmaps. Try 300 dpi first for text.

**ImageWriter.** With Dots set to BLENDED, firmware 1.54 keeps fine black strokes in Best mode that could print gray before.

**LaserWriter.** The title `No network-not supported` means Apple's driver isn't using AppleTalk. Click **OK** to print. You don't need to change Paper on the card. The GS holds the document in memory until the last page is ready.

A PostScript printer gets the document unchanged. If the printer lists Apple Raster without PostScript, the card can draw a grayscale draft on upright US Letter, up to eight pages. Type may look different. A complex picture can exceed the limit even on one page. If the card can't draw the draft it prints none of the pages. Choose CoGS Native or ImageWriter instead.

**Harmonie.** LaserJet III, DeskJet 560C and Epson LQ are Vitesse drivers. The name describes the printer the driver was written for. You can use any of the three with the network printer you picked. Choose **Internal** rendering in the print dialog and check the resolution. It may start low. These copies work only through CoGS.Card. For a printer on the GS printer port, use the original Harmonie disk.

For Legal paper with DeskJet 560C or Epson LQ, choose **US Legal** in Page Setup and press **P** on the card's Printing page until it shows **DJ/LQ LEGAL**. Press **P** again after the job to return to AUTO.

### Installing on your own GS/OS disk

Start from your writable boot disk and mount **CoGS Util Kit (cogsutil)**. In the Finder, open **Harmonie** on the kit. Its **Read.Me** lists the files. Back up your old `CoGS.Card`, then copy the new port driver and the printer drivers you want.

| File or folder on cogsutil | Where it belongs on your boot disk |
|:------------------------------------|:---------------------------------------------|
| `Harmonie/CoGS.Card` | `System:Drivers`. The copy in `Drivers` on the kit is the same port driver |
| `Harmonie/CoGS.Native` | `System:Drivers` |
| `Harmonie/Fonts` | Copy the files inside to `System:Fonts`. Keep any fonts you already have with the same names |
| `Harmonie/LaserWriter` | `System:Drivers` on System 6.0.4 only |
| `Harmonie/LaserJetIII.HAR` and `Harmonie/LaserJetIII.FL` | Copy both to `System:Drivers` |
| `Harmonie/DeskJet560C.HAR` and `Harmonie/DeskJet560C.FL` | Copy both to `System:Drivers` |
| `Harmonie/EpsonLQ.HAR` and `Harmonie/EpsonLQ.FL` | Copy both to `System:Drivers` |
| `Drivers/ImageWriter` | `System:Drivers` if missing on System 6.0.4 |
| `CDevs/DirectConnect` | `System:CDevs` if missing on System 6.0.4. This supplies DC Printer |

: Printing files for your own GS/OS disk

For CoGS Native, copy the fonts as well as the driver. On System 6.1 use that system's own ImageWriter and DirectConnect. Don't copy Apple's System 6.0.4 files to a 6.1 disk. Restart the GS and choose the driver in **DC Printer**.

> **Note.**
> If the alert says `The print job was not confirmed`, check the printer before printing again. A sheet may already have printed. The card doesn't send the job a second time.

## Screenshots

**S** on the main menu of CoGS Config opens the **Screenshot** page. It works on the screen that was up when you opened CoGS Config, and the first lines of the page say what kind of screen that was.

![The Screenshot page](https://a2cogs.com/docs/img/print/cda-screenshot.png){width=80%}

| Key | What it does |
|:----|:-------------|
| S | Saves the screen on the card |
| P | Prints the screen on the printer you picked |
| C | Deletes the screenshots on the card |
| W | Sets or removes the password for the card's screenshot web page |

: Screenshot keys

The card saves and prints super hi-res screens in 320 and 640 mode with every palette on the screen, and the Apple II screens of a ProDOS 8 program started from the Finder: text in 40 and 80 columns, lo-res, double lo-res, hi-res, double hi-res, and graphics with four lines of text under them.

The card keeps four screenshots. A fifth replaces the oldest. They stay on the card through a power cycle.

To get them, type the address the page shows after **In a browser** into a web browser on a computer, phone or tablet on the same network. It is the card's own address, for example `http://192.168.1.60/`. The page shows each screenshot with a link that downloads it as a PNG file and a link that deletes it.

Anyone on your network can open that page. To keep it to yourself, press **W** and type a password of up to 15 characters, with no spaces and no colon. The browser then asks for a name and a password. Any name will do. Saving an empty password opens the page again.

The Screenshot page is in the CoGS Config desk accessory, so it needs a IIGS running GS/OS. On the startup menu of a IIGS the row is there and the page tells you where to go. An Apple //e and a ][+ do not have it, and neither does a IIGS that booted ProDOS 8 directly.

## Messages

| Message | Meaning |
|:--------|:--------|
| `No printers found.` | No printer on the network answered as an AirPrint printer. Check that the printer is on and on the same network as the card, then press F again or type its address with S |
| `The printer does not list AirPrint.` | The printer answered and does not say it takes the page the card makes. Pages are still sent, and the printer may turn them down |
| `The printer did not answer. Is it on, and is the address right?` | Nothing answered at that address. A printer that is asleep can take a few seconds to wake. Try again |
| `Sent to the printer.` | The printer has the page and has not started on it |
| `The printer stopped. Check it.` | The printer has the page and has stopped: no paper, a jam or an open door |
| `The printer canceled the page.` | The printer dropped the page. Look at the printer's own panel for the reason |
| `It is busy with another page. Try again when that one is out.` | The printer was still busy when the card ran out of time to wait |
| `A print job is running. Try again when it is done.` | The card is in the middle of a program's page |
| `Pick a printer first, with F or S.` | A setting or the test page needs a printer |
| `The card is printing something else.` | A screen cannot go while a program's page is being sent. Try again when the page is out |
| `No network connection.` | The card is not on a network. Join one on the Wi-Fi/Network page |

: Printing and screenshot messages

If you press T while the printer is still working on the page before, the Printing page can take up to about 20 seconds to answer the next key. The card is waiting for the printer to accept the new page.

# CoGS on the Apple ///

Firmware 1.55 lets the standard CoGS slot card start SOS over the network. The card recognizes an Apple II or a native Apple /// at startup. You use the same firmware in both computers. There's no separate registration for the Apple ///.

The card keeps its drive assignments when you move it. Start with the menu key for your ROM so you can choose an SOS disk.

## Moving the card

1. If the card has older firmware, update it **in the Apple II** first. Press **0** for **About / Update**, then **U**. On 1.31 or earlier, install 1.42 first. Follow Chapter 13 through the restart after each update. Check that About shows 1.55 before moving the card.
2. Turn both computers off and unplug them. Install the card in a free Apple /// slot, 1 through 4. Check the orientation before applying power (Chapter 1).
3. Force the menu on the first start, using the key for your ROM below. The drives stay with the card. An Apple II disk can still be on D1 even though Browse now lists Apple /// software. Check **6 Disk Drives** and choose an SOS startup disk for D1.

When moving back, turn both machines off and unplug them again. Hold **M** as the Apple II starts from CoGS and choose an Apple II disk. Check D2 as well. Drives above D2 stay saved while the card is in the Apple ///.

## Starting the Apple ///

**Apple's original ROM.** Get the [CoGS startup floppy and instructions](https://a2cogs.com/iii/#boot). Write `cogs-iii.dsk` to a floppy and leave it in the internal drive, even after choosing a network disk. With the drive empty you can get `RETRY`. Hold **Solid Apple** at power-on for the menu. Release it when the menu appears.

**Rob Justice's SOSHDBoot ROM.** This optional replacement ROM starts from the slot without a floppy. Hold **Space** at power-on for the menu and release it when the menu appears.

With either ROM, an empty CoGS D1 opens the menu. Once you've picked a working D1, a normal start boots it. Allow time for Wi-Fi to join. **Esc** at the Main Menu restarts the Apple ///.

## Joining Wi-Fi and typing

If the card already has your network saved, you don't need to enter it again. Otherwise press **1** for **Wi-Fi/Network**, then Return to scan. Pick your network by number and type the password. **Control-V** shows or hides it. Press Return to join, then Esc to return to the menu.

In a text field, `abc` or `ABC` tells you how the next letter will appear. With Alpha Lock off, type normally for lowercase. Shift or Alpha Lock gives capitals. **Control-L** swaps upper and lowercase for the letters you type next. Press it again to switch back. **Control-X** clears the field. These are menu keys. In Apple Writer, Control-L loads a document.

## Choosing an SOS disk

Press **3** for **Browse Disks**, then **F** for **Featured** or **L** for **Find by name**. The catalog and search are for the Apple ///. Try **B** for Business or **P** for Programming. The A-Z count includes collection menus, so it can be higher than the number of titles.

Select a program and press Return to put it on D1. Check the disk name and any advice about saving. Press Return again to boot. A program listed separately on a collection disk starts directly. Choose the collection's own row if you want its menu.

**Recent** and **Favorites** show shortcuts for the machine you're using. Both machines share the space for those lists. A shortcut to a program on a collection remembers which program to start.

## Saving your work

SOS calls CoGS D1 `.PROFILE` and D2 `.PB2`. The names `.D1` and `.D2` still mean floppy drives. The catalog is read-only. Here's how to keep Apple Writer on D1 and save a document on D2.

1. Put a formatted SOS disk image with the volume name `WORK` in a folder named `iii` at the top of your CoGS Image Manager library. Use lowercase for the folder name so shortcuts appear on the Apple ///. Turn on **Writable** in Image Manager (Chapter 10).
2. In the CoGS menu press **7** for **Disk Source**, then **D**. Enter the share's root address, including its port. Don't add `iii` to the address.
3. Press Esc, then **3** and **Y** for **Your source**. Open the folder and select WORK. Check for **Writable**, then press **2** to mount it on D2. Return on a data disk shows help.
4. Press Esc back to the catalog. Choose Apple Writer /// from Featured and press Return twice. Type your document. Press **Control-S** and enter `/WORK/HELLO`. To read it later, press **Control-L** in Writer and enter the same name.

Some programs save only on their startup disk. Put a writable copy of the SOS startup image in `iii`. In **Your source**, press **1** on that copy, then Esc back to the Main Menu and Esc again to restart. Use a disk prepared for SOS hard disk startup. A raw floppy image won't do, and Image Manager's Apple II boot check can't tell you whether a disk starts SOS.

## Setting the time

Press **9** for **Clock & Time**. **O** sets the offset from UTC for both computers. **A** switches **Use network time in SOS** on or off without changing the IIGS auto-sync setting. CoGS SOS disks with clock support use network time when it's available and enabled. Otherwise SOS uses its own clock. CoGS doesn't set the Apple /// battery clock.

## Browsing the web and printing

Choose **CoGS Web** in Featured for the native SOS browser. Press **G** to type an address or **?** for keys. Chapter 11 covers the display modes.

Press **R** on the Main Menu to set up a printer. The card can send a test page without SOS. [SOS text printing](https://a2cogs.com/iii/#printing) is in preview. The examples in Chapter 17 require special test disks with a CoGS `.PRINTER` driver. The catalog editions don't include it.

## Returning to the menu

Save first. Reset ends the program. In Apple Writer and Business BASIC:

1. Press Control-Reset and release both keys.
2. Wait for `Insert startup disk; press CTRL-RESET`. With Apple's ROM, leave the CoGS floppy in place.
3. Hold **Solid Apple** with Apple's ROM or **Space** with SOSHDBoot. Press Control-Reset again. Release Reset and Control, then release the held key when the menu appears.

For example, if Writer is on D1 and BASIC on D2, press **6** for **Disk Drives**. Move down to D2 and press **1** to swap the disks. Check that D1 now shows BASIC. Press Esc twice to start it.

# Appendix A. Credits and Licenses
## The CoGS project

CoGS is built on the open A2Pico hardware platform. The firmware source is not published. The CoGS SDK, for writing programs that use the card, is free under the MIT license at a2cogs.com/sdk. Commercial use of the firmware, including boards sold with CoGS installed, is licensed separately. CoGS is a trademark of Rob Perissi. Designed and developed by Rob Perissi.

## Hardware

The bus interface follows the A2Pico design: firmware library by Oliver Schmidt (MIT), hardware by Ralle Palaveev. The a2cogs catalog is built on the What is the Apple IIGS? collection and 4am's Total Replay.

## Software included on the card

| Component | Author | License |
|:--------------------------------|:------------------------------------------------------------|:-----------------------------|
| Tool 219, SoundSmith player | Huibert Aalbers and FTA; v2.1 by Brutal Deluxe Software | Freeware, unmodified |
| Tool 226, PCM player | Derived from Petar Puskarich's Tool225, on NinjaTracker Plus (Ninjaforce, Brutal Deluxe, FTA) | Used with permission |
| pico-sdk, lwIP, mbedTLS, minimp3 | Raspberry Pi, the lwIP project, Arm, Lion | BSD-3, BSD-3, Apache-2.0, CC0 |

: Included software

## Apple /// startup

The Apple /// startup floppy and the SOS hard disk startup code use Rob Justice's SOSHDBoot. See [Apple /// startup options](https://a2cogs.com/iii/#boot).

## Catalog content

Disk images in the a2cogs.com catalog are mirrored from public archives and identified by source in the Browse screen. Audio tracks carry their attributions in the audio catalog.
