# EHB Mini — Hand-off for Claude Code

## Who I am and why we're doing this

I'm Haris, a full-stack developer (Node.js/Express, React/Next.js, MySQL, JWT auth). I did an Ethereum/Solidity final-year project, but I'm **new to Rust and the Polkadot SDK (Substrate)**.

I'm starting a blockchain role at a company building on **Mosaic Chain** (a Polkadot parachain built with the Polkadot SDK) and **Highway Protocol** (a cross-chain messaging protocol that connects Mosaic with Ethereum, BSC and Solana through a committee of relayers). Their product idea is one blockchain layer under many apps: an ecosystem coin and wallet, tamper-proof document and certificate verification, and payments across apps.

**Goal:** build a small learning project, "EHB Mini", that touches the same stack end to end, so I gain hands-on confidence before and during my first weeks. **Learning matters more than polish.**

## How I want you to work

- **Teach as you build.** Before each phase, explain in plain language what we're about to do and how it maps to the real system (Polkadot, Mosaic, Highway). After each phase, summarize what I should now understand.
- **Let me type the key code myself** where it's short and educational (especially the Rust pallet). Write the boilerplate and glue for me.
- **Go phase by phase.** Stop at the end of each phase, show me how to test it, and wait for my go-ahead before the next one.
- **Use current docs.** Polkadot tooling changes fast. Check https://docs.polkadot.com and the polkadot-sdk repo for current templates, crate versions and commands. Don't rely on old Substrate tutorials (substrate.io-era instructions are often outdated). If something is deprecated, tell me and use the current way.
- **Check my machine first.** Ask my OS and check RAM, disk, and whether Rust, Node and Git are installed. Install what's missing.
- **Keep it simple.** Prefer the smallest working version, then add extras only if I ask.

## Safety rules

- **Testnets and local chains only.** Never touch real funds.
- **Never commit private keys or seed phrases.** Use `.env` files listed in `.gitignore`, and dev accounts (Alice, Bob) on the local chain.
- Use a fresh test wallet for Sepolia, funded only from a faucet.

## Repo structure (suggested)

```
ehb-mini/
  chain/      # Polkadot SDK node (our mini "Mosaic")
  web/        # Next.js dApp
  bridge/
    contracts/  # Solidity bridge contract (Foundry or Hardhat)
    relayer/    # Node.js relayer(s) (our mini "Highway")
  docs/       # my notes: what I learned in each phase
```

Commit at the end of each phase with a clear message.

## Phases

### Phase 0: setup and concepts (short)
- Check and install the toolchain: Rust (with the wasm target the current template needs), Node LTS, Git, and the browser wallet extension (Talisman or SubWallet).
- Give me a 10-minute explanation of: node vs runtime, pallets, extrinsics, accounts and keys, finality, and where a parachain differs from a solochain.

**Done when:** the toolchain is ready and I can explain those terms back.

### Phase 1: our own chain plus the EHB coin
- Clone the current **Polkadot SDK solochain template** (or the parachain template if you think it's better for learning; explain the trade-off). Build and run it locally in dev mode.
- Warn me that the first build is slow (about 20–40 min, needs 8GB+ RAM). Start it early and explain concepts while it compiles.
- Connect **Polkadot.js Apps** (polkadot.js.org/apps) to the local node.
- Make sure the **assets pallet** is in the runtime (add it if the template lacks it). Create an asset called **EHB Coin**, mint some to Alice, and transfer some to Bob.

**Done when:** I can see the EHB Coin balances for Alice and Bob in Polkadot.js Apps, and I understand what happened at each step.

### Phase 2: custom `certificates` pallet (Rust)
- Write a small custom pallet:
  - `issue_certificate(hash)`: stores a document hash, with the issuer account and block number. Rejects duplicates.
  - `revoke_certificate(hash)`: only the original issuer can revoke it.
  - Storage map: hash → (issuer, block, revoked flag). Emits events.
- Add it to the runtime, rebuild, and test it through Polkadot.js Apps.
- Add basic unit tests for the pallet.
- Explain each part of the pallet macro structure (config, storage, events, errors, calls, weights) as we go.

**Done when:** I can issue, look up and revoke a certificate on my chain, and the tests pass.

### Phase 3: Next.js dApp
- Next.js (App Router) with TypeScript. Use **polkadot-api (PAPI)** or `@polkadot/api`; recommend whichever is current best practice and say why.
- Connect the Talisman or SubWallet extension.
- Pages:
  1. **Wallet:** shows the connected account's EHB Coin balance and has a form to send EHB Coin.
  2. **Issue certificate:** upload a file, hash it in the browser (SHA-256 or blake2), and submit `issue_certificate`.
  3. **Verify certificate:** upload a file, hash it, and show the issuer and date, or "not found / revoked".
- Keep the UI clean and simple. Function over design.

**Done when:** I can do all three flows from the browser against my local chain.

### Phase 4: mini Highway (cross-chain bridge)
- **Solidity (Foundry or Hardhat):** a `Bridge.sol` contract on **Sepolia** (or a local Anvil chain first, then Sepolia):
  - The user calls `lock(amount, substrateAddress)` with a test ERC-20 (deploy a simple test token too).
  - It emits `Locked(user, amount, substrateAddress, nonce)`.
- **Relayer (Node.js plus viem):**
  - Listens for `Locked` events.
  - Submits an extrinsic on our chain to mint or transfer EHB Coin to the target Substrate address.
  - Tracks processed nonces so nothing is minted twice.
- **Bonus, Highway-style committee:** run 3 relayers. Each signs the message, and minting happens only when 2 of 3 have signed. Design the simplest version: either a small pallet that collects relayer approvals, or an off-chain aggregator. Explain the trade-off and how this mirrors Highway's relayer committee (Highway uses 128 relayers with an 86-signature threshold and BLS threshold signatures).
- Add a **Bridge** page to the dApp: connect MetaMask, lock test tokens, and watch EHB Coin arrive on the Substrate side.

**Done when:** locking tokens on the EVM side results in EHB Coin arriving on my chain, with no double-mints.

### Optional Phase 5 (only if I ask): XCM
- Use **Zombienet** or **Chopsticks** to run a relay chain plus two parachains, and send a basic XCM transfer between them.

## At the end

Write `docs/LEARNINGS.md`: a short glossary of every concept we used, a diagram (Mermaid is fine) of how the pieces connect, and a section on how this maps to Polkadot, Mosaic and Highway in my real job.
