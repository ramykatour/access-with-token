# BSC Wallet Verification Server

A small Express server that answers one question over HTTP: does this wallet hold at least a given amount of a BEP-20 token on BNB Smart Chain?

It reads the token balance from BscScan and returns a boolean, so a site or a bot can gate access on token holdings without talking to a node itself.

## Requirements

- Node.js 18 or newer (the project is ESM, `"type": "module"`)
- A free [BscScan API key](https://bscscan.com/myapikey)

## Setup

1. Install the dependencies:

```bash
npm install
```

2. Create `.env` from the included example and fill it in:

```bash
cp example.env .env
```

| Variable | Meaning |
|---|---|
| `PORT` | Port the server listens on. Defaults to `3000`. |
| `CONTRACT_ADDRESS` | The BEP-20 token contract whose balance is checked. |
| `BSCSCAN_API_KEY` | Your BscScan API key. |
| `MIN_BALANCE` | The amount of tokens that counts as access, in whole tokens. |

3. Start it:

```bash
npm start
```

## API

`POST /verify`

Request body:

```json
{ "address": "0x0000000000000000000000000000000000000000" }
```

Response when the address is valid:

```json
{ "access": true }
```

- `400` with `{ "errors": [...] }` when `address` is missing or is not a 0x-prefixed 40-hex-character address.
- `500` with `{ "error": "Server error" }` when the BscScan request fails or returns an error status.

Example:

```bash
curl -X POST http://localhost:3000/verify \
  -H 'Content-Type: application/json' \
  -d '{"address":"0x0000000000000000000000000000000000000000"}'
```

## How it works

The server calls BscScan's `account/tokenbalance` action for `CONTRACT_ADDRESS` and the address in the request, divides the raw balance by `1e18`, and compares it with `MIN_BALANCE`.

Requests are limited to 100 per 15 minutes per client, and `helmet`, `cors` and `morgan` are enabled. The endpoint is unauthenticated, so put it behind your own gateway if it needs to stay private.
