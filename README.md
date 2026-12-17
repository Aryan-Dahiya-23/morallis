# Morallis wallet prototype

The React app creates or recovers an EVM wallet using ethers.js. An Express service queries Moralis for native balances, fungible tokens and NFT images. The browser signs native transfers through a separate RPC connection.

> For development, create a disposable wallet and select **Sepolia Testnet**. The app starts on Ethereum mainnet. Keep real recovery phrases, private keys and funds out of this prototype.

## Run both services

Use Node.js and npm. Supply your own Moralis API key through the backend process environment. Keep it out of the client bundle and version control. The following example prompts for it in Bash without echoing the value.

```bash
cd backend
npm ci
read -rs -p "Moralis API key: " MORALIS_KEY
export MORALIS_KEY
node index.js
```

The [API](backend/index.js) starts listening on port 3001 after Moralis initializes. In a second terminal, start from the repository root.

```sh
cd mwallet
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000). Select Sepolia before testing, then follow [Check balances and network selection](docs/wallet-checks.md). The wallet view calls `http://localhost:3001/getTokens` directly.

## Project layout

- [App.js](mwallet/src/App.js) manages the selected network, wallet address and recovery phrase in React state.
- [Wallet components](mwallet/src/components) handle creation, recovery, holdings and transfers.
- [Chain configuration](mwallet/src/chains.js) maps network IDs to RPC settings.

Run `npm run build` in `mwallet/` to generate the client bundle. In `backend/`, run `node --check index.js` for a syntax check. The backend test script is a placeholder.
