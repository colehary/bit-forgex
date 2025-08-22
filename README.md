# BitForgeX: Predictive STX Futures Exchange

[![Clarity Version](https://img.shields.io/badge/Clarity-3.0-blue.svg)](https://docs.stacks.co/clarity)
[![License](https://img.shields.io/badge/License-ISC-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Vitest-yellow.svg)](package.json)

A decentralized, on-chain prediction exchange built on the Stacks blockchain where users stake STX to forecast Bitcoin's price direction. Markets are time-bound, oracle-resolved, and feature transparent reward distribution.

## 🚀 Overview

BitForgeX enables participants to take directional positions ("up" or "down") on BTC price movement over defined block intervals. Users stake STX into prediction markets with configurable minimum thresholds. Upon market resolution by a designated oracle, winnings are distributed proportionally among accurate predictors, minus a configurable protocol fee.

### Key Features

- **Decentralized Prediction Markets**: Time-bound markets for Bitcoin price direction
- **STX-Based Staking**: Users stake STX tokens to participate in predictions
- **Oracle-Driven Resolution**: Trusted oracle system for accurate market resolution
- **Proportional Rewards**: Fair distribution based on stake size and market participation
- **Configurable Parameters**: Admin-controlled minimum stakes, fees, and oracle addresses
- **Transparent Fee Structure**: Clear protocol fees with admin withdrawal capabilities

## 🏗️ Architecture

### Smart Contract Components

#### Data Structures

#### Markets Map

```clarity
{
  start-price: uint,     ; Bitcoin price at market start
  end-price: uint,       ; Bitcoin price at market end (oracle-provided)
  total-up-stake: uint,  ; Total STX staked on "up" predictions
  total-down-stake: uint,; Total STX staked on "down" predictions
  start-block: uint,     ; Block height when market opens
  end-block: uint,       ; Block height when market closes
  resolved: bool         ; Market resolution status
}
```

#### User Predictions Map

```clarity
{
  prediction: string-ascii, ; "up" or "down"
  stake: uint,             ; Amount of STX staked
  claimed: bool            ; Reward claim status
}
```

#### Core Functions

- **`create-market`**: Create new prediction markets (admin only)
- **`make-prediction`**: Submit predictions with STX stakes
- **`resolve-market`**: Resolve markets with final prices (oracle only)
- **`claim-winnings`**: Claim rewards from resolved markets

## 📋 Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Stacks smart contract development tool
- [Node.js](https://nodejs.org/) (v16+) - For running tests
- [Git](https://git-scm.com/) - Version control

## 🛠️ Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/colehary/bit-forgex.git
   cd bit-forgex
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify Clarinet installation**

   ```bash
   clarinet --version
   ```

## 🧪 Testing

### Run All Tests

```bash
npm test
```

### Run Tests with Coverage Report

```bash
npm run test:report
```

### Watch Mode (Auto-rerun on file changes)

```bash
npm run test:watch
```

### Contract Syntax Check

```bash
clarinet check
```

## 🚀 Deployment

### Local Development

```bash
clarinet console
```

### Testnet Deployment

```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

### Mainnet Deployment

```bash
clarinet deployments generate --mainnet
clarinet deployments apply --mainnet
```

## 📖 Usage Guide

### Creating a Market (Admin Only)

```clarity
(contract-call? .bit-forgex create-market 
  u45000000    ; start-price (45,000 USD in micro-units)
  u1000        ; start-block
  u2000        ; end-block
)
```

### Making a Prediction

```clarity
(contract-call? .bit-forgex make-prediction
  u1           ; market-id
  "up"         ; prediction ("up" or "down")
  u1000000     ; stake amount (1 STX in micro-STX)
)
```

### Resolving a Market (Oracle Only)

```clarity
(contract-call? .bit-forgex resolve-market
  u1           ; market-id
  u46000000    ; end-price (46,000 USD in micro-units)
)
```

### Claiming Winnings

```clarity
(contract-call? .bit-forgex claim-winnings u1) ; market-id
```

### Querying Market Data

```clarity
;; Get market information
(contract-call? .bit-forgex get-market u1)

;; Get user prediction
(contract-call? .bit-forgex get-user-prediction u1 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Get contract balance
(contract-call? .bit-forgex get-contract-balance)
```

## ⚙️ Configuration

### Default Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `minimum-stake` | 1,000,000 µSTX (1 STX) | Minimum stake required for predictions |
| `fee-percentage` | 2% | Protocol fee taken from winnings |
| `oracle-address` | `ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM` | Trusted oracle address |

### Admin Functions

```clarity
;; Update oracle address
(contract-call? .bit-forgex set-oracle-address 'NEW-ORACLE-ADDRESS)

;; Update minimum stake (in micro-STX)
(contract-call? .bit-forgex set-minimum-stake u2000000)

;; Update fee percentage (0-100)
(contract-call? .bit-forgex set-fee-percentage u3)

;; Withdraw accumulated fees
(contract-call? .bit-forgex withdraw-fees u1000000)
```

## 🔐 Security Features

- **Owner-only functions**: Market creation and parameter updates restricted to contract owner
- **Oracle authentication**: Only designated oracle can resolve markets
- **Input validation**: Comprehensive parameter validation and error handling
- **Reentrancy protection**: Safe transfer patterns and state management
- **Balance checks**: Ensures sufficient balance before operations

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | `err-owner-only` | Function restricted to contract owner |
| u101 | `err-not-found` | Market or prediction not found |
| u102 | `err-invalid-prediction` | Invalid prediction parameter |
| u103 | `err-market-closed` | Market is closed or already resolved |
| u104 | `err-already-claimed` | Winnings already claimed |
| u105 | `err-insufficient-balance` | Insufficient STX balance |
| u106 | `err-invalid-parameter` | Invalid function parameter |

## 🔮 Economic Model

### Reward Calculation

For winning predictions, rewards are calculated as:

```text
winnings = (user_stake * total_market_stake) / total_winning_stake
fee = winnings * fee_percentage / 100
payout = winnings - fee
```

### Example Scenario

- Market: BTC price prediction
- Total "up" stakes: 100 STX
- Total "down" stakes: 200 STX
- User stakes 10 STX on "up"
- BTC price rises (winners: "up" predictors)
- User winnings: `(10 * 300) / 100 = 30 STX`
- Fee (2%): `30 * 2 / 100 = 0.6 STX`
- User payout: `30 - 0.6 = 29.4 STX`

## 🧾 Project Structure

```text
bit-forgex/
├── contracts/
│   └── bit-forgex.clar      # Main smart contract
├── tests/
│   └── bit-forgex.test.ts   # Test suite
├── settings/
│   ├── Devnet.toml         # Devnet configuration
│   ├── Testnet.toml        # Testnet configuration
│   └── Mainnet.toml        # Mainnet configuration
├── Clarinet.toml           # Clarinet project configuration
├── package.json            # Node.js dependencies and scripts
├── tsconfig.json           # TypeScript configuration
├── vitest.config.js        # Vitest test configuration
└── README.md               # Project documentation
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Development Guidelines

- Follow Clarity best practices and conventions
- Add comprehensive tests for new features
- Update documentation for API changes
- Ensure all tests pass before submitting PRs

## 🔍 Audit Status

⚠️ **This contract has not been audited.** Use at your own risk in production environments.

Recommended audit areas:

- Economic model validation
- Oracle dependency risks
- Access control mechanisms
- State transition logic

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built on the [Stacks](https://www.stacks.co/) blockchain
- Developed with [Clarinet](https://github.com/hirosystems/clarinet)
