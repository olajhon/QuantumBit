# QuantumBit (QBIT) Token

A SIP-010 compliant fungible token implemented in Clarity for the Stacks blockchain. QuantumBit is a quantum-themed token designed for advanced blockchain operations with a total supply of 10 billion QBIT.

## Overview

**Token Name:** QuantumBit  
**Symbol:** QBIT  
**Decimals:** 6  
**Total Supply:** 10,000,000,000 QBIT (10,000,000,000.000000)  
**Standard:** SIP-010 Fungible Token  
**Metadata URI:** https://quantumbit.tech/quantum-metadata.json

## Features

- **SIP-010 Compliant**: Fully implements the SIP-010 fungible token standard
- **Minting Capability**: Admin can mint new tokens to any address
- **Burning Mechanism**: Users can burn their own tokens
- **Allowance System**: Supports approved spending via `approve` and `transfer-from`
- **Event Logging**: All major operations emit structured print events
- **Access Control**: Administrative functions protected by owner-only access

## Contract Architecture

### Constants

- `system-admin`: The contract deployer with administrative privileges
- `total-qubits`: Initial token supply (10B with 6 decimals)
- Error codes for various failure scenarios (300-303)

### Data Structures

- **`bit-storage`**: Maps principals to their token balances
- **`processing-rights`**: Maps processor-operator pairs to approved allowances
- **`quantum-supply`**: Tracks the current total supply (mutable)

## Core Functions

### SIP-010 Standard Functions

#### `transfer`
```clarity
(transfer (qubits uint) (processor principal) (receiver principal) (protocol (optional (buff 34))))
```
Transfers tokens from one address to another. Must be called by the token owner.

**Parameters:**
- `qubits`: Amount to transfer (in base units)
- `processor`: Sender address (must be tx-sender)
- `receiver`: Recipient address
- `protocol`: Optional memo (up to 34 bytes)

**Returns:** `(response bool uint)`

---

#### `get-name`
```clarity
(get-name)
```
Returns the token name: "QuantumBit"

---

#### `get-symbol`
```clarity
(get-symbol)
```
Returns the token symbol: "QBIT"

---

#### `get-decimals`
```clarity
(get-decimals)
```
Returns the number of decimals: 6

---

#### `get-balance`
```clarity
(get-balance (processor principal))
```
Returns the token balance for a given address.

---

#### `get-total-supply`
```clarity
(get-total-supply)
```
Returns the current total token supply.

---

#### `get-token-uri`
```clarity
(get-token-uri)
```
Returns the token metadata URI.

### Extended Functions

#### `mint` (Admin Only)
```clarity
(mint (qubits uint) (receiver principal))
```
Creates new tokens and assigns them to a receiver. Only callable by the system admin.

**Parameters:**
- `qubits`: Amount to mint
- `receiver`: Address to receive new tokens

**Access:** Admin only  
**Events:** Emits `quantum-generation` event

---

#### `burn`
```clarity
(burn (qubits uint))
```
Destroys tokens from the caller's balance, reducing total supply.

**Parameters:**
- `qubits`: Amount to burn

**Events:** Emits `quantum-collapse` event

---

#### `approve`
```clarity
(approve (operator principal) (qubits uint))
```
Authorizes an operator to spend tokens on behalf of the caller.

**Parameters:**
- `operator`: Address authorized to spend
- `qubits`: Maximum amount authorized

**Events:** Emits `operator-authorization` event

---

#### `transfer-from`
```clarity
(transfer-from (qubits uint) (processor principal) (receiver principal))
```
Transfers tokens using a previously granted allowance.

**Parameters:**
- `qubits`: Amount to transfer
- `processor`: Token owner's address
- `receiver`: Recipient address

**Requirements:**
- Caller must have sufficient allowance
- Processor must have sufficient balance

**Events:** Emits `authorized-quantum-transfer` event

---

#### `get-allowance`
```clarity
(get-allowance (processor principal) (operator principal))
```
Returns the amount an operator is authorized to spend on behalf of a processor.

---

#### `get-contract-owner`
```clarity
(get-contract-owner)
```
Returns the contract admin address.

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 300 | `err-admin-access-denied` | Caller is not the admin |
| 301 | `err-unauthorized-processor` | Caller is not the token owner |
| 302 | `err-insufficient-bits` | Insufficient balance or allowance |
| 303 | `err-invalid-quantum-state` | Invalid amount (e.g., zero) |

## Events

The contract emits structured print events for tracking:

- **quantum-transfer**: Basic token transfers
- **quantum-generation**: Token minting
- **quantum-collapse**: Token burning
- **authorized-quantum-transfer**: Allowance-based transfers
- **operator-authorization**: Allowance approvals

## Usage Examples

### Transfer Tokens
```clarity
(contract-call? .quantumbit transfer u1000000 tx-sender 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 none)
```

### Check Balance
```clarity
(contract-call? .quantumbit get-balance 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

### Approve Spending
```clarity
(contract-call? .quantumbit approve 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 u500000)
```

### Burn Tokens
```clarity
(contract-call? .quantumbit burn u100000)
```

### Mint Tokens (Admin Only)
```clarity
(contract-call? .quantumbit mint u1000000000 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

## Security Considerations

1. **Admin Control**: The contract deployer has unlimited minting power
2. **No Transfer Restrictions**: Anyone can transfer their tokens freely
3. **Allowance System**: Operators should be trusted as they can spend approved amounts
4. **Immutable Admin**: The admin address cannot be changed after deployment
5. **No Pause Mechanism**: Transfers cannot be halted once deployed

## Deployment

The contract initializes with the entire supply assigned to the deployer (`system-admin`). The deployer can then distribute tokens as needed through transfers or targeted minting.