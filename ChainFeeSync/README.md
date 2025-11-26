# ChainFeeSync 🔄

**Real-Time Fee Synchronization Protocol for Stacks Blockchain**

ChainFeeSync is a decentralized network for tracking and synchronizing transaction fees across the Stacks blockchain. By leveraging a distributed validator network and real-time network status monitoring, ChainFeeSync ensures users always have access to accurate, up-to-date fee information for optimal transaction execution.

## 🌟 Core Features

- **Real-Time Rate Tracking**: Monitor transaction rates across three priority levels (basic, standard, premium)
- **Network Status Monitoring**: Track blockchain network status for intelligent timing decisions
- **Personalized User Profiles**: Configure rate ceilings and priority preferences
- **Transaction Logging**: Comprehensive logging with automated rate suggestions
- **Decentralized Validator Network**: Multiple independent validators ensure data accuracy
- **Rate Estimation**: Calculate total transaction rates before execution

## 🏗️ System Architecture

ChainFeeSync is implemented as a Clarity smart contract on Stacks with these components:

### Core Modules

1. **Rate Checkpoint System**: Captures and stores transaction rates at various priority levels
2. **Validator Network**: Decentralized network of rate validators
3. **User Profiles**: Customizable settings for individual users
4. **Transaction Log**: Complete record of transactions with rate recommendations

### Priority Levels

- **Basic**: Best for non-time-sensitive transactions (~1x base rate)
- **Standard**: Balanced priority and cost (~2x base rate)
- **Premium**: Highest priority for urgent transactions (~3x base rate)

## 🚀 Quick Start

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) for contract development
- Stacks wallet for blockchain interactions
- Basic understanding of Clarity smart contracts

### Installation

```bash
# Clone the repository
git clone https://github.com/PreshyOKAM/chainfeesync.git
cd chainfeesync

# Verify contract
clarinet check

# Run tests
clarinet test

# Deploy to testnet
clarinet deploy --testnet
```

## 📖 Usage Examples

### For Users

#### Fetch Active Rates

```clarity
(contract-call? .chainfeesync fetch-active-rates)
```

#### Get Rate for Priority Level

```clarity
(contract-call? .chainfeesync fetch-priority-rate "standard")
```

#### Update User Profile

```clarity
(contract-call? .chainfeesync update-user-profile 
  u5000000   ;; rate ceiling
  true       ;; enable optimization
  "standard" ;; priority level
)
```

#### Add Transaction Log

```clarity
(contract-call? .chainfeesync add-transaction-log 
  0x4d5e6f...  ;; log identifier
  "basic"      ;; priority tier
)
```

### For Validators

#### Join as Validator

```clarity
(contract-call? .chainfeesync join-validators)
```

#### Publish Rate Checkpoint

```clarity
(contract-call? .chainfeesync publish-rate-checkpoint
  u1000   ;; basic rate
  u2000   ;; standard rate
  u3000   ;; premium rate
  u90     ;; network status (0-100)
)
```

### For Contract Governor

#### Modify Base Rate

```clarity
(contract-call? .chainfeesync modify-base-rate u1200)
```

#### Suspend Validator

```clarity
(contract-call? .chainfeesync suspend-validator 'SP5678...)
```

## 🔧 Complete API

### Read-Only Functions

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `fetch-active-rates` | None | Rate structure | Current rates for all priority levels |
| `fetch-priority-rate` | priority-tier: string | uint | Rate for specified priority |
| `fetch-user-profile` | user: principal | Profile object | User configuration |
| `estimate-transaction-rate` | priority-tier: string, scale: uint | uint | Total estimated rate |
| `fetch-network-status` | None | uint | Current network status (0-100) |
| `validate-participant` | address: principal | bool | Check validator status |

### Public Functions

| Function | Parameters | Access | Description |
|----------|------------|--------|-------------|
| `join-validators` | None | Anyone | Register as rate validator |
| `publish-rate-checkpoint` | basic, standard, premium, status | Validators | Submit rate data |
| `update-user-profile` | ceiling, optimize, priority-tier | Users | Update user settings |
| `add-transaction-log` | log-id, priority-tier | Users | Log transaction with rate |
| `mark-transaction-processed` | log-id | Users | Mark transaction as processed |
| `modify-base-rate` | new-rate | Governor | Update base rate |
| `suspend-validator` | validator | Governor | Suspend a validator |

## 🧪 Testing

Run the test suite:

```bash
clarinet test
```

Execute integration tests:

```bash
clarinet integrate
```

Generate coverage report:

```bash
clarinet test --coverage
```

**Synchronizing fees across the blockchain in real-time** 🔄