# QuantumCrypto

QuantumCrypto is a synthetic assets smart contract platform that tracks quantum-resistant cryptography and security technologies on the Stacks blockchain. The contract enables creation, trading, and management of synthetic assets representing various quantum-resistant cryptographic technologies.

## Features

- **Synthetic Asset Creation**: Create tokenized representations of quantum-resistant cryptography technologies
- **Price Management**: Dynamic pricing system with historical price tracking
- **Quantum Security Metrics**: Track security levels, algorithm types, and resistance scores for each asset
- **Token Trading**: Transfer tokens between users with built-in balance management
- **Asset Purchase**: Buy synthetic assets with STX tokens
- **Audit Trail**: Comprehensive tracking of price changes and security updates
- **Access Control**: Owner-only functions for asset creation and price updates

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity
- **Version**: 1.0.0
- **Precision**: 6 decimal places (1,000,000 units)
- **Security Scale**: 1-10 security level rating system

## Installation

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager
- Clarinet CLI for Stacks development
- Stacks wallet for deployment

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd QuantumCrypto
```

2. Install dependencies:
```bash
cd QuantumCrypto_contract
npm install
```

3. Run tests:
```bash
npm test
```

4. Watch mode for development:
```bash
npm run test:watch
```

## Usage Examples

### Creating a New Quantum Asset

```clarity
(contract-call? .QuantumCrypto create-asset
  "Post-Quantum RSA"
  "PQRSA"
  "RSA implementation resistant to quantum computer attacks"
  u1000000
  u50000000
  u8
  "Lattice-based")
```

### Updating Asset Price

```clarity
(contract-call? .QuantumCrypto update-price u1 u55000000)
```

### Transferring Tokens

```clarity
(contract-call? .QuantumCrypto transfer u1 u1000 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

### Purchasing Assets with STX

```clarity
(contract-call? .QuantumCrypto buy-asset u1 u1000000)
```

## Contract Functions

### Public Functions

#### `create-asset`
Creates a new quantum-resistant crypto asset (owner only).

**Parameters:**
- `name` (string-ascii 64): Asset name
- `symbol` (string-ascii 16): Asset symbol
- `description` (string-ascii 256): Asset description
- `initial-supply` (uint): Initial token supply
- `initial-price` (uint): Initial price in micro-STX
- `security-level` (uint): Security level (1-10)
- `algorithm-type` (string-ascii 32): Type of quantum-resistant algorithm

**Returns:** Asset ID

#### `update-price`
Updates the price of an existing asset (owner only).

**Parameters:**
- `asset-id` (uint): ID of the asset to update
- `new-price` (uint): New price in micro-STX

#### `transfer`
Transfers tokens between users.

**Parameters:**
- `asset-id` (uint): ID of the asset to transfer
- `amount` (uint): Amount of tokens to transfer
- `recipient` (principal): Recipient address

#### `buy-asset`
Purchase synthetic asset tokens with STX.

**Parameters:**
- `asset-id` (uint): ID of the asset to purchase
- `stx-amount` (uint): Amount of STX to spend

#### `update-security-metrics`
Updates quantum security metrics for an asset (owner only).

**Parameters:**
- `asset-id` (uint): ID of the asset
- `security-level` (uint): New security level (1-10)
- `resistance-score` (uint): New resistance score

### Read-Only Functions

#### `get-asset`
Retrieves complete asset information.

#### `get-balance`
Gets user balance for a specific asset.

#### `get-quantum-metrics`
Retrieves quantum security metrics for an asset.

#### `get-current-price`
Gets the current price of an asset.

#### `get-total-assets`
Returns the total number of created assets.

#### `calculate-asset-value`
Calculates the STX value of a given amount of tokens.

## Data Structures

### Asset Metadata
- `name`: Asset name (up to 64 characters)
- `symbol`: Trading symbol (up to 16 characters)
- `description`: Detailed description (up to 256 characters)
- `total-supply`: Current total token supply
- `current-price`: Current price in micro-STX
- `last-updated`: Block height of last update
- `is-active`: Asset status flag

### Quantum Metrics
- `security-level`: Security rating (1-10 scale)
- `algorithm-type`: Cryptographic algorithm category
- `resistance-score`: Quantum resistance score
- `last-audit`: Block height of last security audit

## Deployment Guide

### Local Development

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy contract:
```clarity
::deploy_contracts
```

3. Test contract functions:
```clarity
(contract-call? .QuantumCrypto get-total-assets)
```

### Testnet Deployment

1. Configure Clarinet.toml for testnet
2. Deploy using Clarinet:
```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

### Mainnet Deployment

1. Prepare deployment plan:
```bash
clarinet deployments generate --mainnet
```

2. Review and apply:
```bash
clarinet deployments apply --mainnet
```

## Security Notes

### Access Control
- Only the contract owner can create new assets
- Only the contract owner can update prices and security metrics
- All users can transfer tokens and purchase assets

### Input Validation
- All amounts must be greater than zero
- Security levels must be between 1 and 10
- Asset must be active for most operations
- Sufficient balance required for transfers

### Precision Handling
- 6-decimal precision (1,000,000 = 1.0)
- Proper rounding in price calculations
- Integer arithmetic prevents precision loss

### Best Practices
- Always check return values when calling contract functions
- Verify asset existence before operations
- Monitor quantum security metrics for asset valuation
- Keep private keys secure for owner functions

## Error Codes

- `u100`: ERR-NOT-AUTHORIZED - Unauthorized access attempt
- `u101`: ERR-ASSET-NOT-FOUND - Asset does not exist or inactive
- `u102`: ERR-INVALID-AMOUNT - Invalid amount specified
- `u103`: ERR-INSUFFICIENT-BALANCE - Insufficient token balance
- `u104`: ERR-ASSET-ALREADY-EXISTS - Asset already exists
- `u105`: ERR-INVALID-PRICE - Invalid price specified

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and add tests
4. Ensure all tests pass
5. Submit a pull request

## License

This project is licensed under the ISC License.

## Support

For questions and support, please open an issue in the project repository.