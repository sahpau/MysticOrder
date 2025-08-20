# MysticOrder Smart Contract

A multi-signature governance system for magical guilds requiring elder consensus for ritual execution on the Stacks blockchain. This contract implements a themed multisig wallet with time-locked proposals and reputation tracking.

## 🔮 Overview

The MysticOrder contract enables a group of "elders" (authorized signers) to collectively approve and execute "rituals" (transactions) through a consensus mechanism. Only when sufficient "blessings" (approvals) are gathered can a ritual be completed or mana (STX tokens) be transferred.

## ✨ Features

- **Multi-signature governance**: Requires multiple elder approvals before executing transactions
- **Time-locked proposals**: Rituals expire after a configurable duration
- **Reputation system**: Tracks elder wisdom (participation count)
- **Flexible thresholds**: Configurable harmony threshold for approvals
- **Emergency controls**: Archmage (contract owner) emergency functions
- **STX transfers**: Built-in token transfer functionality with approval requirements

## 🏛️ Architecture

### Roles

- **Archmage**: Contract deployer with administrative privileges
  - Add/remove elders
  - Set harmony thresholds
  - Emergency controls

- **Elders**: Authorized guild members who can:
  - Invoke new rituals (create proposals)
  - Bless rituals (approve proposals) 
  - Complete approved rituals
  - Execute mana transfers

### Core Concepts

- **Rituals**: Proposals that require elder consensus
- **Blessings**: Individual elder approvals on rituals
- **Harmony Threshold**: Minimum blessings required for ritual completion
- **Wisdom**: Reputation score tracking elder participation
- **Mana**: STX tokens managed by the contract

## 📋 Contract Interface

### Read-Only Functions

```clarity
(get-harmony-threshold) → uint
(is-elder (mage principal)) → bool
(get-elder-wisdom (elder principal)) → uint
(get-ritual (ritual-id uint)) → (optional ritual-data)
(has-blessed (ritual-id uint) (elder principal)) → bool
(get-active-rituals) → uint
(is-ritual-faded (ritual-id uint)) → bool
```

### Administrative Functions (Archmage Only)

```clarity
(initiate-elder (new-elder principal)) → (response bool uint)
(banish-elder (elder-to-banish principal)) → (response bool uint)
(set-harmony-threshold (new-threshold uint)) → (response bool uint)
(emergency-seal) → (response bool uint)
```

### Elder Functions

```clarity
(invoke-ritual (incantation string) (blessed-one optional-principal) (mana-cost optional-uint)) → (response uint uint)
(bless-ritual (ritual-id uint)) → (response bool uint)
(complete-ritual (ritual-id uint)) → (response bool uint)
(channel-mana-transfer (ritual-id uint)) → (response bool uint)
```

## 🚀 Usage Examples

### Setting Up the Guild

1. **Deploy the contract** (you become the Archmage)
2. **Add elders to the circle**:
   ```clarity
   (contract-call? .mystic-order initiate-elder 'SP1234...ELDER1)
   (contract-call? .mystic-order initiate-elder 'SP5678...ELDER2)
   ```

3. **Set harmony threshold** (e.g., require 2 out of 3 elders):
   ```clarity
   (contract-call? .mystic-order set-harmony-threshold u2)
   ```

### Creating and Approving Rituals

1. **Invoke a ritual** (as an elder):
   ```clarity
   (contract-call? .mystic-order invoke-ritual "blessing" none none)
   ;; Returns ritual-id: u1
   ```

2. **Other elders bless the ritual**:
   ```clarity
   (contract-call? .mystic-order bless-ritual u1)
   ```

3. **Complete the ritual** once threshold is met:
   ```clarity
   (contract-call? .mystic-order complete-ritual u1)
   ```

### STX Transfers

1. **Create a transfer ritual**:
   ```clarity
   (contract-call? .mystic-order invoke-ritual 
     "transfer" 
     (some 'SP9999...RECIPIENT) 
     (some u1000000)) ;; 1 STX in microSTX
   ```

2. **Gather blessings** from other elders
3. **Execute the transfer**:
   ```clarity
   (contract-call? .mystic-order channel-mana-transfer u2)
   ```

## ⚙️ Configuration

### Default Settings

- **Harmony Threshold**: 3 blessings required
- **Ritual Duration**: 1440 blocks (~24 hours)
- **Initial Ritual Counter**: 0

### Customizable Parameters

- **Harmony Threshold**: Adjustable by Archmage
- **Ritual Duration**: Fixed at deployment (1440 blocks)

## 🛡️ Security Features

### Access Controls
- Only elders can invoke, bless, and complete rituals
- Only Archmage can manage elder membership and thresholds
- Elders cannot bless their own rituals multiple times

### Time Locks
- Rituals expire after the configured duration
- Faded rituals cannot be blessed or completed

### Validation Checks
- Prevents double-blessing by the same elder
- Ensures sufficient approvals before execution
- Validates ritual parameters and state

## ⚠️ Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | `err-archmage-only` | Function requires Archmage privileges |
| 101 | `err-not-elder` | Caller is not an elder |
| 102 | `err-invalid-harmony` | Invalid harmony threshold value |
| 103 | `err-already-blessed` | Elder already blessed this ritual |
| 104 | `err-invalid-ritual` | Ritual not found or invalid |
| 105 | `err-insufficient-blessings` | Not enough blessings to complete |
| 106 | `err-ritual-faded` | Ritual has expired |
| 107 | `err-ritual-completed` | Ritual already completed |
| 108 | `err-elder-exists` | Elder already in the circle |
| 109 | `err-elder-not-found` | Elder not found in circle |

## 🔍 Data Structures

### Ritual Structure
```clarity
{
    invoker: principal,           ;; Who created the ritual
    incantation: (string-ascii 50), ;; Ritual type/description
    blessed-one: (optional principal), ;; Transfer recipient
    mana-cost: (optional uint),   ;; Transfer amount
    summoned-at: uint,           ;; Block height when created
    completed: bool,             ;; Whether ritual is completed
    blessing-count: uint         ;; Number of blessings received
}
```

## 📊 Monitoring

### Track Guild Activity
- Use `get-active-rituals` to see total rituals created
- Check `get-elder-wisdom` to view participation scores
- Monitor `get-ritual` for specific ritual status

### Ritual Lifecycle
1. **Invoked** - Elder creates ritual (gets first blessing)
2. **Gathering** - Other elders add blessings
3. **Ready** - Threshold met, can be completed
4. **Completed** - Ritual executed successfully
5. **Faded** - Expired before completion (if applicable)

## 🚨 Emergency Procedures

The Archmage can call `emergency-seal` in critical situations, though the current implementation only validates access. Additional emergency logic should be implemented based on specific requirements.

## 📝 Development Notes

This contract is built for the Stacks blockchain using Clarity smart contract language. It demonstrates:
- Multi-signature wallet patterns
- Time-locked governance proposals
- Role-based access control
- Reputation/participation tracking
- Native STX token transfers

## 🤝 Contributing

When extending this contract, consider:
- Adding more ritual types beyond transfers
- Implementing ritual cancellation mechanisms
- Adding delegation features
- Enhanced emergency controls
- Batch operations for efficiency