# Sui MEV Bot

A bot for extracting MEV (Maximal Extractable Value) opportunities on the Sui blockchain.

## Features

- Automated MEV strategies for supported DEXs and protocols
- Relay service for mempool transaction forwarding
- Easy configuration and setup

## Supported Protocols

- BlueMove
- FlowX
- Aftermath
- Cetus
- Kriya
- Abex
- Navi
- Turbos
- Deepbook
- Shio

## Getting Started

### Prerequisites

- Rust (latest stable version)
- Sui node access (RPC endpoint)
- Your private key

### Run the Bot

Start the bot with your private key:

```bash
cargo run -r --bin arb start-bot -- --private-key <YOUR_PRIVATE_KEY>
```

### Run the Relay

If you operate a validator, you can forward mempool transactions to your relay, which will send them to the bot:

```bash
cargo run -r --bin relay
```

## Configuration

You can configure additional options via CLI flags or environment variables. See the documentation or use `--help` for more details.

## Contributing

Pull requests and issues are welcome! Please open an issue to discuss your ideas.

##