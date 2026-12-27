<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-light.svg" width="880" alt="Aryan Chaudhary, above a row of 64 thin bars drawn from the SHA-256 hash of arynothic">
</picture>

**I build storage systems, onchain protocols and developer tools in Rust and TypeScript.**<br>
Meerut, India

Most of my work is about state that has to stay correct: a commit history anyone can verify, an upload that survives a refresh, a pool whose accounting holds under fuzzing. Right now I'm building sdoc, a documentation browser for the terminal.

## Selected work

**[Forge](https://github.com/Anax-Labs/Forge)** &nbsp;·&nbsp; [live explorer](https://forge-web-wheat-beta.vercel.app)<br>
Version control anchored on Solana. History and authorship are recorded onchain, files sit in content-addressed storage, and the explorer recomputes the history hash in your browser instead of trusting the RPC.<br>
<sub>Rust · Anchor · IPFS</sub>

**[CloudVault](https://github.com/arynothic/arynovault)**<br>
File storage with resumable uploads. Chunks go straight from the browser to S3, so an interrupted upload sends only its missing parts. Versions are immutable and quotas are enforced in Postgres transactions.<br>
<sub>TypeScript · PostgreSQL · Redis</sub>

**[sdoc](https://github.com/arynothic/servo-cli)**<br>
A terminal documentation browser built on the Servo engine. It runs a page's real JavaScript and CSS, then reflows the result as readable text. Pages you have read stay available offline.<br>
<sub>Rust · Servo</sub>

**[ArynX](https://github.com/arynothic/ARYNX)**<br>
A testnet exchange with two AMM engines, constant-product and concentrated liquidity. Contracts are fuzz and invariant tested, and the event indexer recovers from chain reorgs.<br>
<sub>Solidity · Foundry · TypeScript</sub>

**[ArynoDraw](https://github.com/arynothic/arynodraw)**<br>
A collaborative whiteboard with live cursors and per-person undo. Edits merge through Yjs, boards keep working offline, and Redis keeps rooms in sync across servers.<br>
<sub>TypeScript · Yjs · PostgreSQL · Redis</sub>

**[Chessnothic](https://github.com/arynothic/chessnothic)** &nbsp;·&nbsp; [play it](https://chessnothic.vercel.app)<br>
A chess workspace with its own engine, written in plain TypeScript and run in a Web Worker. Ten bots, game review and tactics puzzles.<br>
<sub>TypeScript · Next.js</sub>

## Toolkit

**Languages** &nbsp; Rust, TypeScript, Solidity<br>
**Systems** &nbsp; PostgreSQL, Redis, S3, Docker, Bun<br>
**Onchain** &nbsp; Anchor, Foundry<br>
**Interface** &nbsp; React, Next.js, Tailwind CSS

## Elsewhere

[ytmusic-tui on npm](https://www.npmjs.com/package/ytmusic-tui) &nbsp;·&nbsp; [All repositories](https://github.com/arynothic?tab=repositories)
