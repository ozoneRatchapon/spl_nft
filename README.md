# SPL Token & NFT (Q2 2026)

SPL token minting and NFT creation on Solana devnet using `@solana/kit` and `@metaplex-foundation/mpl-core`.

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Solana CLI](https://docs.solanalabs.com/cli/install) (`solana --version`)
- TypeScript (`npm install -g typescript`)

## Project Setup

### 1. Initialize project

```bash
npm init -y
```

### 2. Install dependencies

#### 2.1 Solana Kit

```bash
npm install @solana/kit @solana/kit-plugin-rpc @solana/kit-plugin-signer @solana-program/system @solana-program/token
```

> Docs: [solanakit.com/docs](https://www.solanakit.com/docs)

#### 2.2 Metaplex Core (for NFT)

```bash
npm install @metaplex-foundation/mpl-core @metaplex-foundation/umi-bundle-defaults @metaplex-foundation/umi-uploader-irys
```

> Docs: [metaplex.com/docs/smart-contracts/core/sdk/javascript](https://www.metaplex.com/docs/smart-contracts/core/sdk/javascript)

### 3. Initialize TypeScript

```bash
npx tsc -init
```

### 4. Configure `tsconfig.json`

Replace the generated file with:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "types": ["node"]
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### 5. Create source directories

```bash
mkdir -p src/spl src/nft
```

Add files under `src/spl/`:

| File | Purpose |
|---|---|
| `spl_init.ts` | Initialize a new SPL token mint |
| `spl_metadata.ts` | Attach metadata to an SPL token |
| `spl_mint.ts` | Mint tokens to a destination |
| `spl_transfer.ts` | Transfer SPL tokens |

Add files under `src/nft/`:

| File | Purpose |
|---|---|
| `nft_mint.ts` | Mint an NFT using MPL Core |

## Devnet Wallet Setup

### 6. Generate a wallet keypair

```bash
solana-keygen new --outfile devnet-wallet.json
```

### 7. Fund with devnet SOL

```bash
solana airdrop 2 $(solana-keygen pubkey devnet-wallet.json) --url devnet
```

#### 7.1 Airdrop failed?

If the airdrop request fails, use the faucet manually:

1. Go to [faucet.solana.com](https://faucet.solana.com/)
2. Paste your **public key** (from step 7 output)
3. Set the amount
4. Click **Submit**

#### 7.2 Get your public key

```bash
solana-keygen pubkey devnet-wallet.json
```

### 8. Check balance

```bash
solana balance <YOUR-PUBKEY>
```

## Project Structure

```
spl_nft_q2_26/
├── devnet-wallet.json
├── package.json
├── tsconfig.json
├── src/
│   ├── spl/
│   │   ├── spl_init.ts        # Initialize SPL token mint
│   │   ├── spl_metadata.ts    # Token metadata
│   │   ├── spl_mint.ts        # Mint tokens
│   │   └── spl_transfer.ts    # Transfer tokens
│   └── nft/
│       └── nft_mint.ts        # Mint NFT (MPL Core)
└── dist/                      # Compiled output
```

## Usage

### SPL Token — Initialize Mint

```bash
npx tsx src/spl/spl_init.ts
```

This creates a new SPL token with 6 decimals and prints the **mint address** and **transaction signature**.

### SPL Token — Add Metadata

```bash
npx tsx src/spl/spl_metadata.ts
```

### SPL Token — Mint Tokens

```bash
npx tsx src/spl/spl_mint.ts
```

### SPL Token — Transfer

```bash
npx tsx src/spl/spl_transfer.ts
```

### NFT — Mint via MPL Core

```bash
npx tsx src/nft/nft_mint.ts
```

## References

- [Solana Kit Docs](https://www.solanakit.com/docs)
- [Metaplex Core SDK](https://www.metaplex.com/docs/smart-contracts/core/sdk/javascript)
- [Solana Faucet](https://faucet.solana.com/)
- [Solana CLI Docs](https://docs.solanalabs.com/cli/)

## License

ISC
