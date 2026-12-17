# Check balances and network selection

## Test the read path first

With the backend running, substitute a public Sepolia address for the example below. The API needs only the public address and chain ID.

```sh
curl --get http://localhost:3001/getTokens \
  --data-urlencode 'userAddress=0x0000000000000000000000000000000000000001' \
  --data-urlencode 'chain=0xaa36a7'
```

The [route handler](../backend/index.js) combines three Moralis calls into one JSON response.

| Field | Meaning |
| --- | --- |
| `tokens` | Raw fungible token balances |
| `nfts` | Image URLs extracted from NFT media records |
| `balance` | Native balance divided by 10 to the power of 18 |

If the port is unreachable, check Moralis initialization and the backend key. If a request fails for a particular address, inspect the NFT mapping. It expects nested high-resolution media fields that some records may lack.

## Compare the browser and API

Create a new test wallet. In [WalletView.js](../mwallet/src/components/WalletView.js), the holdings request uses the selected chain and wallet address. Compare the browser request with the curl example using the same public address. A new account can have zero balance and empty holdings.

The network selector includes Ethereum, Sepolia, Polygon and Avalanche. The [RPC map](../mwallet/src/chains.js) defines only Ethereum (`0x1`) and Sepolia (`0xaa36a7`). A successful holdings lookup does not establish that a network has an RPC configuration for transfers.

## Check a Sepolia transfer

Use two disposable addresses and test ETH. Confirm Sepolia is selected, verify the recipient and leave room for gas. Send a small test amount and check the transaction hash on Sepolia before retrying. If balances load but sending fails, inspect the configured RPC connection separately from the Moralis service.

Wallet state lives in memory. Reloading resets the session. Use only a test phrase you created for this exercise when checking the recovery screen.
