<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-light.svg" width="416" alt="Aryan">
</picture>

**I rebuild software people take for granted, to learn what makes it hard.**<br>
So far that means version control, a chess engine, a music player, a multiplayer whiteboard and an exchange.<br>
I work in Rust, TypeScript and Solidity from Delhi, India.

## Projects

**[Forge](https://github.com/Anax-Labs/Forge)** · [live explorer](https://forge-web-wheat-beta.vercel.app)<br>
Git-style version control anchored on Solana. Commit history and authorship are recorded onchain, while the files live on IPFS.
The explorer recomputes the history hash in your browser, so you don't have to trust the server that sent it.

**[Chessnothic](https://github.com/arynothic/chessnothic)** · [play it](https://chessnothic.vercel.app)<br>
A chess app with an engine I wrote in plain TypeScript, running in a Web Worker so the board never waits for it.
Play ten bots rated from 250 to 2400, review your games move by move, or train on tactics puzzles.

**[ytmusic-tui](https://github.com/arynothic/ytmusic-tui)** · [npm](https://www.npmjs.com/package/ytmusic-tui)<br>
YouTube Music without leaving the terminal: search, queues, synced lyrics and a full-screen player, no account needed.
Playback runs in the background, so any shell can pause or skip. Try `npx ytmusic-tui tui`.

**[ArynoDraw](https://github.com/arynothic/arynodraw)**<br>
A whiteboard several people can draw on at once, with live cursors and a separate undo history for each person.
Edits merge through Yjs, so you can keep drawing when the network drops and sync when it returns.

**[ArynX](https://github.com/arynothic/ARYNX)**<br>
A decentralized exchange for Ethereum test networks, with two engines: constant-product pools and concentrated liquidity.
The contracts are fuzz and invariant tested, and the indexer behind the charts recovers when the chain reorganizes.
