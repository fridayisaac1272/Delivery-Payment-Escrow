# 🚚 Delivery Payment Escrow Smart Contract

A secure escrow system for delivery-based transactions on the Stacks blockchain. This contract ensures safe payments between buyers and sellers with built-in dispute resolution.

## 🌟 Features

- 💰 **Secure Escrow**: Hold payments until delivery confirmation
- 📦 **Delivery Tracking**: Track shipment and delivery status
- ⚖️ **Dispute Resolution**: Built-in dispute handling system
- ⭐ **Rating System**: Rate transaction participants
- 🕒 **Deadline Management**: Automatic refunds for expired deliveries
- 💳 **Platform Fees**: Configurable platform fee structure

## 🏗️ Contract Architecture

The contract manages escrow transactions with the following states:
- `pending` - Waiting for seller acceptance
- `accepted` - Seller has accepted the order
- `shipped` - Item has been shipped
- `completed` - Delivery confirmed and payment released
- `disputed` - Dispute initiated
- `cancelled` - Cancelled by buyer
- `expired` - Deadline passed without delivery

## 🚀 Usage

### Creating an Escrow

```clarity
(contract-call? .delivery-payment-escrow create-escrow 
  'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 
  u1000 
  "iPhone 15 Pro Max - Brand New")
```

### Seller Workflow

1. **Accept Order**: `(contract-call? .delivery-payment-escrow accept-escrow u1)`
2. **Mark as Shipped**: `(contract-call? .delivery-payment-escrow mark-shipped u1)`

### Buyer Workflow

1. **Confirm Delivery**: `(contract-call? .delivery-payment-escrow confirm-delivery u1 u5)`
2. **Cancel Order** (if pending): `(contract-call? .delivery-payment-escrow cancel-escrow u1)`

### Dispute Management

**Initiate Dispute**:
```clarity
(contract-call? .delivery-payment-escrow initiate-dispute 
  u1 
  "Item never arrived after 2 weeks")
```

**Resolve Dispute** (Admin only):
```clarity
(contract-call? .delivery-payment-escrow resolve-dispute u1 true)
```

## 📋 Read-Only Functions

### Get Escrow Details
```clarity
(contract-call? .delivery-payment-escrow get-escrow u1)
(contract-call? .delivery-payment-escrow get-escrow-summary u1)
```

### Check User Ratings
```clarity
(contract-call? .delivery-payment-escrow get-user-rating 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
(contract-call? .delivery-payment-escrow get-user-stats 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

### Platform Information
```clarity
(contract-call? .delivery-payment-escrow get-platform-fee-rate)
(contract-call? .delivery-payment-escrow calculate-platform-fee u1000000)
(contract-call? .delivery-payment-escrow get-contract-balance)
```

## ⚙️ Admin Functions

### Update Platform Fee
```clarity
(contract-call? .delivery-payment-escrow update-platform-fee u300)
```

### Emergency Withdrawal
```clarity
(contract-call? .delivery-payment-escrow emergency-withdraw u1)
```

## 🔧 Development

### Testing the Contract

```bash
# Check contract syntax
clarinet check

# Run tests
npm install
npm test
```

### Deployment

```bash
# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## 📊 Platform Economics

- **Default Platform Fee**: 2.5% (250 basis points)
- **Maximum Platform Fee**: 10% (1000 basis points)
- **Rating Scale**: 1-5 stars
- **Automatic Refund**: After delivery deadline expires

## 🛡️ Security Features

- ✅ Owner-only admin functions
- ✅ State validation for all transitions
- ✅ Automatic deadline enforcement
- ✅ Secure fund handling with STX transfers
- ✅ Dispute resolution mechanism

## 📈 Error Codes

| Code | Description |
|------|-------------|
| u100 | Unauthorized access |
| u101 | Resource not found |
| u102 | Invalid state transition |
| u103 | Insufficient funds |
| u104 | Resource already exists |
| u105 | Operation expired |
| u106 | Invalid amount |


## 📄 License

This project is open source and available under the MIT License.
