# PerpBrain SDK

Read Hyperliquid market data, simulate an order under defined limits, and verify the simulation from its inputs. This repository contains TypeScript SDK source, a read-and-simulate MCP server, examples, and receipt fixtures. It does not place orders.

## Install a published package

```sh
npm install @perpbrain/sdk
```

```sh
pip install perpbrain
```

See the published releases on [npm](https://www.npmjs.com/package/@perpbrain/sdk) and [PyPI](https://pypi.org/project/perpbrain/). The [quickstart](https://perpbrain.com/docs/quickstart/) covers install and usage.

## Check a receipt with Node.js 22+

No wallet or API key needed for these examples. They read files in this repository without calling Hyperliquid.

```sh
git clone https://github.com/PERPBRAIN/perpbrain-sdk.git
cd perpbrain-sdk
node --experimental-strip-types examples/verify-receipt.ts fixtures/receipts/good
node --experimental-strip-types examples/verify-receipt.ts fixtures/receipts/tampered-result
```

The first example returns `VERIFIED`. The second returns `MISMATCH`, reports the mismatched result hash and fill price, and exits with status 1. The check is for the simulation receipt, not a claim that any order filled.

To check the same kind of files without a CLI, use the [browser verifier](https://perpbrain.com/verify/).
