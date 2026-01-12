# 🚀 How to Run the Disaster Relief Stablecoin System

This guide will help you set up and run the project locally.

## Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)
- [MetaMask](https://metamask.io/) browser extension

## 1. Install Dependencies

Open a terminal in the project root and run:

```bash
npm install
```

## 2. Start the Local Blockchain

You need a local blockchain running to deploy contracts. Open a **new terminal** and run:

```bash
npm run node
```

> **Keep this terminal open!** It will show you the local accounts and private keys.

## 3. Deploy Contracts

Open a **third terminal** (or use the first one) to deploy the smart contracts to your local blockchain:

```bash
npm run deploy:local
```

This script will:
- Deploy `ReliefStablecoin` and `ReliefFundManager`.
- Link the contracts together.
- Setup demo data (beneficiaries, merchants, and initial minting).
- Automatically update `frontend/config.js` with the new addresses.

## 4. Start the Frontend

In the same terminal, start the web server:

```bash
npm run frontend
```

This will run `serve` on port 3000. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 5. Connect MetaMask

1.  Open MetaMask and switch to **Localhost 8545**.
    - If you don't see it, go to Settings > Networks > Add Network > Add a network manually.
    - **RPC URL**: `http://127.0.0.1:8545`
    - **Chain ID**: `31337`
    - **Currency Symbol**: `ETH`
2.  Import an account from the "Start the Local Blockchain" terminal output using its **Private Key**.
    - **Account #0** is the **Admin** (Deployer).
    - **Account #1** is a **Beneficiary** (User).
    - **Account #2** is another **Beneficiary**.

## Troubleshooting

-   **"Nonce too high"**: If you restart the local node, you must reset your MetaMask account (Settings > Advanced > Clear activity tab data).
-   **"Connection Refused"**: Ensure `npm run node` is running.
