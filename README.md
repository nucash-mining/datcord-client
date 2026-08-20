# Datcord

A Discord client whose messages are end-to-end encrypted and carried on the
[WATTx](https://wattxchange.app) blockchain.

Discord provides identity — your username, avatar and server list. It never sees your
message text. Messages are sealed on your device with secp256k1 ECDH + AES-256-GCM, using
the same format the WATTx wallet uses, so a conversation is readable from either.

**[Download for Linux, Windows and Android →](https://datcord.wattxchange.app/download/)**

## What each platform runs

| Platform | App |
|---|---|
| Linux, Windows | The Discord client — real Discord, with your text encrypted before it leaves the machine |
| Android | The standalone client — Discord sign-in, Datcord's own channels and DMs on WATTx |

Android has to differ: Electron has no Android target, and Discord's own mobile app cannot
be patched. Same protocol and the same keys either way.

## Built on

- [GoofCord](https://github.com/Milkshiift/GoofCord) — the privacy-minded Discord client this forks
- [datcord.js](https://github.com/nucash-mining/datcord.js) — the Discord API layer
- WATTx Core's encrypted-messaging primitives

Datcord is an independent project, not affiliated with or endorsed by Discord Inc.

## Links

- [Terms of Service](https://datcord.wattxchange.app/terms/)
- [Privacy Policy](https://datcord.wattxchange.app/privacy/)
