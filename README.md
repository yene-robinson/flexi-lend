# FlexiLend Protocol

**Intelligent Asset Liquidity Engine on Stacks**

[![Clarity Version](https://img.shields.io/badge/Clarity-3.0-blue.svg)](https://docs.stacks.co/docs/clarity/)
[![License](https://img.shields.io/badge/License-ISC-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Vitest-yellow.svg)](https://vitest.dev/)

## 🚀 Overview

FlexiLend is a cutting-edge decentralized liquidity protocol that transforms how digital assets are utilized for borrowing, offering dynamic collateral management and intelligent risk assessment to maximize capital efficiency while preserving asset ownership rights.

### Key Features

- **🧠 Adaptive Collateral Engine** - Smart ratio calculations that respond to real-time market conditions and volatility patterns
- **📊 Predictive Risk Analytics** - Machine learning-inspired algorithms that anticipate market movements and adjust lending parameters proactively
- **🔗 Multi-Source Oracle Network** - Decentralized price aggregation ensuring tamper-resistant and highly accurate asset valuations
- **⚡ Dynamic Interest Optimization** - Self-adjusting rate mechanisms that balance borrower costs with protocol sustainability
- **🔧 Extensible Asset Framework** - Modular design enabling rapid integration of new digital assets across various blockchain networks

## 📋 Table of Contents

- [Architecture](#-architecture)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Smart Contract Reference](#-smart-contract-reference)
- [Testing](#-testing)
- [Development](#-development)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)

## 🏗 Architecture

FlexiLend Protocol is built on the Stacks blockchain using Clarity smart contracts, providing institutional-grade security while maintaining decentralization principles.

### Core Components

```
┌─────────────────────────────────────────────────────┐
│                FlexiLend Protocol                   │
├─────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │   Lending   │  │ Collateral  │  │    Risk     │  │
│  │   Engine    │  │   Manager   │  │ Assessment  │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
│                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │   Oracle    │  │ Liquidation │  │ Governance  │  │
│  │  Interface  │  │   System    │  │   Module    │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────┘
```

### Supported Assets

- **BTC** - Bitcoin collateral support
- **STX** - Native Stacks token support
- *More assets coming soon through the extensible framework*

## 📦 Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yene-robinson/flexi-lend.git
   cd flexi-lend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Initialize Clarinet environment**
   ```bash
   clarinet check
   ```

## 🚀 Quick Start

### 1. Deploy the Contract

```bash
# Check contract syntax and types
clarinet check

# Run in development mode
clarinet console
```

### 2. Initialize the Platform

```clarity
;; In Clarinet console
(contract-call? .flexi-lend initialize-platform)
```

### 3. Set Asset Prices (Owner Only)

```clarity
;; Update BTC price (in microunits)
(contract-call? .flexi-lend update-price-feed "BTC" u5000000000)

;; Update STX price (in microunits)  
(contract-call? .flexi-lend update-price-feed "STX" u2000000)
```

### 4. Request a Loan

```clarity
;; Request loan with 1 BTC collateral for 2000 STX
(contract-call? .flexi-lend request-loan u100000000 u200000000)
```

### 5. Monitor Loan Status

```clarity
;; Get loan details by ID
(contract-call? .flexi-lend get-loan-details u1)

;; Get user's active loans
(contract-call? .flexi-lend get-user-loans tx-sender)
```

## 📚 Smart Contract Reference

### Core Functions

#### Lending Operations

| Function | Description | Access |
|----------|-------------|---------|
| `initialize-platform()` | Bootstrap the FlexiLend protocol | Owner Only |
| `deposit-collateral(amount)` | Secure asset backing system | Public |
| `request-loan(collateral, loan-amount)` | Smart lending with risk assessment | Public |
| `repay-loan(loan-id, amount)` | Loan settlement with collateral release | Borrower Only |

#### Risk Management

| Function | Description | Access |
|----------|-------------|---------|
| `update-collateral-ratio(new-ratio)` | Adjust collateral requirements | Owner Only |
| `update-liquidation-threshold(new-threshold)` | Set liquidation trigger point | Owner Only |
| `update-price-feed(asset, new-price)` | Update oracle price data | Owner Only |

#### Data Access

| Function | Description | Returns |
|----------|-------------|---------|
| `get-loan-details(loan-id)` | Comprehensive loan information | Loan struct |
| `get-user-loans(user)` | User's active loans portfolio | Loan IDs list |
| `get-platform-stats()` | Real-time protocol metrics | Stats object |
| `get-valid-assets()` | Supported collateral assets | Assets list |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | `ERR-NOT-AUTHORIZED` | Insufficient permissions |
| 101 | `ERR-INSUFFICIENT-COLLATERAL` | Collateral below minimum requirement |
| 102 | `ERR-BELOW-MINIMUM` | Amount below protocol minimum |
| 103 | `ERR-INVALID-AMOUNT` | Invalid numerical input |
| 104 | `ERR-ALREADY-INITIALIZED` | Platform already initialized |
| 105 | `ERR-NOT-INITIALIZED` | Platform not yet initialized |
| 106 | `ERR-INVALID-LIQUIDATION` | Invalid liquidation attempt |
| 107 | `ERR-LOAN-NOT-FOUND` | Loan ID does not exist |
| 108 | `ERR-LOAN-NOT-ACTIVE` | Loan is not in active state |
| 109 | `ERR-INVALID-LOAN-ID` | Loan ID out of valid range |
| 110 | `ERR-INVALID-PRICE` | Price outside acceptable range |
| 111 | `ERR-INVALID-ASSET` | Asset not supported by protocol |

### Protocol Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| Minimum Collateral Ratio | 150% | Required over-collateralization |
| Liquidation Threshold | 120% | Automatic liquidation trigger |
| Platform Fee Rate | 1% | Protocol service fee |
| Annual Interest Rate | 5% | Base lending rate |
| Maximum Active Loans | 10 | Per-user loan limit |

## 🧪 Testing

FlexiLend uses Vitest with Clarinet SDK for comprehensive testing.

### Run Tests

```bash
# Run all tests
npm test

# Run tests with coverage and cost analysis
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Categories

- **Unit Tests** - Individual function testing
- **Integration Tests** - Multi-contract interactions
- **Scenario Tests** - Real-world usage patterns
- **Security Tests** - Edge cases and attack vectors

### Sample Test Structure

```typescript
import { describe, it, expect } from 'vitest';
import { Cl } from '@stacks/transactions';

describe('FlexiLend Protocol', () => {
  it('should initialize platform successfully', () => {
    const { result } = simnet.callPublicFn(
      'flexi-lend',
      'initialize-platform',
      [],
      address1
    );
    expect(result).toBeOk(Cl.bool(true));
  });

  it('should request loan with sufficient collateral', () => {
    // Test implementation
  });
});
```

## 💻 Development

### Project Structure

```
flexi-lend/
├── contracts/
│   └── flexi-lend.clar          # Main protocol contract
├── tests/
│   └── flexi-lend.test.ts       # Comprehensive test suite
├── settings/
│   ├── Devnet.toml              # Development configuration
│   ├── Testnet.toml             # Testnet configuration
│   └── Mainnet.toml             # Production configuration
├── Clarinet.toml                # Clarinet project configuration
├── package.json                 # Node.js dependencies
├── tsconfig.json                # TypeScript configuration
└── vitest.config.js             # Test configuration
```

### Development Workflow

1. **Make Changes**
   ```bash
   # Edit contracts/flexi-lend.clar
   code contracts/flexi-lend.clar
   ```

2. **Validate Changes**
   ```bash
   # Check syntax and types
   clarinet check
   
   # Format code
   clarinet fmt --in-place
   ```

3. **Test Changes**
   ```bash
   # Run comprehensive tests
   npm run test:report
   ```

4. **Deploy to Testnet**
   ```bash
   # Deploy to testnet
   clarinet deployments generate --testnet
   clarinet deployments apply --testnet
   ```

### Code Style Guidelines

- Follow [Clarity best practices](https://docs.stacks.co/docs/clarity/guidelines)
- Use descriptive function and variable names
- Include comprehensive documentation
- Implement proper error handling
- Add unit tests for all public functions

## 🔒 Security

### Security Features

- **Multi-layered Validation** - Input sanitization and business logic checks
- **Overflow Protection** - Safe arithmetic operations throughout
- **Access Control** - Role-based permissions for sensitive operations
- **State Consistency** - Atomic operations prevent inconsistent states
- **Oracle Security** - Price manipulation resistance

### Audit Status

- [ ] Internal Security Review
- [ ] External Security Audit
- [ ] Bug Bounty Program
- [ ] Formal Verification

### Responsible Disclosure

If you discover a security vulnerability, please email security@flexilend.io with:

- Description of the vulnerability
- Steps to reproduce
- Potential impact assessment
- Suggested mitigation (if any)

**Please do not disclose security vulnerabilities publicly until they have been addressed.**

## 🤝 Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Process

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Test** your changes (`npm test`)
5. **Push** to the branch (`git push origin feature/amazing-feature`)
6. **Open** a Pull Request

### Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.
