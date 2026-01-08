# 💳 Payment Gateway Service API Documentation

## Overview

The **Payment Gateway Service** handles payment processing, refunds, and transaction management for the e-commerce platform.

* **Base URL:** `https://api.ecommerce.example.com/payments/v1`
* **Protocol:** HTTPS
* **Data Format:** JSON
* **Authentication:** JWT Bearer Token + API Key
* **Rate Limit:** 300 requests/minute per API key
* **PCI Compliance:** PCI DSS Level 1 Certified

---

## Authentication

All endpoints require both JWT and API key authentication.

### Header Format

| Header Name     | Value Example          |
| --------------- | ---------------------- |
| `Authorization` | `Bearer <JWT_TOKEN>`   |
| `X-API-Key`     | `<API_KEY>`            |
| `Idempotency-Key` | `<UNIQUE_KEY>` (for POST requests) |

---

## Common HTTP Status Codes

| Status Code | Meaning                      |
| ----------- | ---------------------------- |
| `200`       | Success                      |
| `201`       | Payment created              |
| `400`       | Bad request                  |
| `401`       | Unauthorized                 |
| `402`       | Payment required             |
| `409`       | Duplicate transaction        |
| `422`       | Payment declined             |
| `500`       | Internal server error        |

---

# 💰 Payment APIs

## 1. Create Payment Intent

### Endpoint

```http
POST /payment-intents
```

### Description

Creates a payment intent for collecting payment. Returns client secret for frontend payment confirmation.

### Request Body

| Field          | Type    | Required | Description                    |
| -------------- | ------- | -------- | ------------------------------ |
| `amount`       | integer | Yes      | Amount in cents (USD)          |
| `currency`     | string  | Yes      | Currency code (USD, EUR, etc.) |
| `orderId`      | string  | Yes      | Associated order ID            |
| `customerId`   | string  | Yes      | Customer ID                    |
| `paymentMethod`| string  | No       | Payment method ID (if saved)   |
| `metadata`     | object  | No       | Additional metadata            |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/payments/v1/payment-intents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789" \
  -H "Idempotency-Key: unique-request-id-12345" \
  -d '{
    "amount": 176578,
    "currency": "usd",
    "orderId": "ord_xyz789abc",
    "customerId": "cus_abc123",
    "metadata": {
      "orderNumber": "ORD-2024-001234"
    }
  }'
```

### Response Body

```json
{
  "paymentIntentId": "pi_abc123xyz789",
  "amount": 176578,
  "currency": "usd",
  "status": "requires_payment_method",
  "clientSecret": "pi_abc123xyz789_secret_def456",
  "orderId": "ord_xyz789abc",
  "customerId": "cus_abc123",
  "createdAt": "2024-01-16T10:00:00Z"
}
```

---

## 2. Confirm Payment

### Endpoint

```http
POST /payment-intents/{paymentIntentId}/confirm
```

### Description

Confirms a payment intent with payment method details. Processes the payment.

### Request Body

| Field             | Type   | Required | Description                  |
| ----------------- | ------ | -------- | ---------------------------- |
| `paymentMethodId` | string | Yes      | Payment method ID            |
| `savePaymentMethod` | boolean | No    | Save for future use          |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/payments/v1/payment-intents/pi_abc123xyz789/confirm \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789" \
  -d '{
    "paymentMethodId": "pm_card_visa_4242",
    "savePaymentMethod": true
  }'
```

### Response Body

```json
{
  "paymentIntentId": "pi_abc123xyz789",
  "status": "succeeded",
  "amount": 176578,
  "currency": "usd",
  "paymentMethod": {
    "id": "pm_card_visa_4242",
    "type": "card",
    "card": {
      "brand": "visa",
      "last4": "4242",
      "expMonth": 12,
      "expYear": 2025
    }
  },
  "chargeId": "ch_xyz789abc123",
  "receiptUrl": "https://pay.ecommerce.com/receipts/ch_xyz789abc123",
  "confirmedAt": "2024-01-16T10:01:30Z"
}
```

---

## 3. Get Payment Status

### Endpoint

```http
GET /payment-intents/{paymentIntentId}
```

### Description

Retrieves the current status and details of a payment intent.

### Example Request (cURL)

```bash
curl -X GET https://api.ecommerce.example.com/payments/v1/payment-intents/pi_abc123xyz789 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "paymentIntentId": "pi_abc123xyz789",
  "status": "succeeded",
  "amount": 176578,
  "currency": "usd",
  "orderId": "ord_xyz789abc",
  "customerId": "cus_abc123",
  "paymentMethod": {
    "type": "card",
    "card": {
      "brand": "visa",
      "last4": "4242"
    }
  },
  "charges": [
    {
      "chargeId": "ch_xyz789abc123",
      "amount": 176578,
      "status": "succeeded",
      "createdAt": "2024-01-16T10:01:30Z"
    }
  ]
}
```

---

## 4. Cancel Payment Intent

### Endpoint

```http
POST /payment-intents/{paymentIntentId}/cancel
```

### Description

Cancels a payment intent that hasn't been confirmed yet.

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/payments/v1/payment-intents/pi_abc123xyz789/cancel \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "paymentIntentId": "pi_abc123xyz789",
  "status": "canceled",
  "canceledAt": "2024-01-16T10:05:00Z"
}
```

---

# 🔄 Refund APIs

## 5. Create Refund

### Endpoint

```http
POST /refunds
```

### Description

Creates a refund for a successful charge. Supports full and partial refunds.

### Request Body

| Field      | Type    | Required | Description                    |
| ---------- | ------- | -------- | ------------------------------ |
| `chargeId` | string  | Yes      | Charge ID to refund            |
| `amount`   | integer | No       | Amount to refund (cents). Defaults to full amount |
| `reason`   | string  | Yes      | Refund reason: duplicate, fraudulent, requested_by_customer |
| `metadata` | object  | No       | Additional metadata            |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/payments/v1/refunds \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789" \
  -H "Idempotency-Key: refund-unique-id-67890" \
  -d '{
    "chargeId": "ch_xyz789abc123",
    "amount": 176578,
    "reason": "requested_by_customer",
    "metadata": {
      "returnId": "ret_abc123xyz"
    }
  }'
```

### Response Body

```json
{
  "refundId": "re_abc123xyz789",
  "chargeId": "ch_xyz789abc123",
  "amount": 176578,
  "currency": "usd",
  "status": "succeeded",
  "reason": "requested_by_customer",
  "receiptNumber": "RF-2024-001234",
  "createdAt": "2024-01-21T10:00:00Z"
}
```

---

## 6. Get Refund Status

### Endpoint

```http
GET /refunds/{refundId}
```

### Description

Retrieves the status and details of a refund.

### Example Request (cURL)

```bash
curl -X GET https://api.ecommerce.example.com/payments/v1/refunds/re_abc123xyz789 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "refundId": "re_abc123xyz789",
  "chargeId": "ch_xyz789abc123",
  "amount": 176578,
  "currency": "usd",
  "status": "succeeded",
  "reason": "requested_by_customer",
  "receiptNumber": "RF-2024-001234",
  "createdAt": "2024-01-21T10:00:00Z",
  "expectedArrival": "2024-01-28T23:59:59Z"
}
```

---

# 💳 Payment Method APIs

## 7. Save Payment Method

### Endpoint

```http
POST /payment-methods
```

### Description

Saves a payment method for future use. Requires customer consent.

### Request Body

| Field        | Type   | Required | Description                    |
| ------------ | ------ | -------- | ------------------------------ |
| `customerId` | string | Yes      | Customer ID                    |
| `type`       | string | Yes      | Payment type: card, bank_account |
| `card`       | object | Yes*     | Card details (*if type=card)   |
| `billingDetails` | object | No   | Billing address                |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/payments/v1/payment-methods \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789" \
  -d '{
    "customerId": "cus_abc123",
    "type": "card",
    "card": {
      "number": "4242424242424242",
      "expMonth": 12,
      "expYear": 2025,
      "cvc": "123"
    },
    "billingDetails": {
      "name": "John Doe",
      "email": "john@example.com"
    }
  }'
```

### Response Body

```json
{
  "paymentMethodId": "pm_card_visa_4242",
  "customerId": "cus_abc123",
  "type": "card",
  "card": {
    "brand": "visa",
    "last4": "4242",
    "expMonth": 12,
    "expYear": 2025,
    "fingerprint": "fp_abc123xyz"
  },
  "billingDetails": {
    "name": "John Doe",
    "email": "john@example.com"
  },
  "createdAt": "2024-01-16T10:00:00Z"
}
```

---

## 8. List Payment Methods

### Endpoint

```http
GET /customers/{customerId}/payment-methods
```

### Description

Lists all saved payment methods for a customer.

### Query Parameters

| Parameter | Type   | Required | Description                    |
| --------- | ------ | -------- | ------------------------------ |
| `type`    | string | No       | Filter by type: card, bank_account |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/payments/v1/customers/cus_abc123/payment-methods?type=card" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "paymentMethods": [
    {
      "paymentMethodId": "pm_card_visa_4242",
      "type": "card",
      "card": {
        "brand": "visa",
        "last4": "4242",
        "expMonth": 12,
        "expYear": 2025
      },
      "isDefault": true
    },
    {
      "paymentMethodId": "pm_card_mastercard_5555",
      "type": "card",
      "card": {
        "brand": "mastercard",
        "last4": "5555",
        "expMonth": 6,
        "expYear": 2026
      },
      "isDefault": false
    }
  ]
}
```

---

## 9. Delete Payment Method

### Endpoint

```http
DELETE /payment-methods/{paymentMethodId}
```

### Description

Removes a saved payment method.

### Example Request (cURL)

```bash
curl -X DELETE https://api.ecommerce.example.com/payments/v1/payment-methods/pm_card_visa_4242 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "paymentMethodId": "pm_card_visa_4242",
  "deleted": true,
  "deletedAt": "2024-01-16T11:00:00Z"
}
```

---

# 🔐 Fraud Detection APIs

## 10. Analyze Transaction Risk

### Endpoint

```http
POST /fraud/analyze
```

### Description

Analyzes a transaction for fraud risk. Returns risk score and recommendation.

### Request Body

| Field           | Type    | Required | Description                    |
| --------------- | ------- | -------- | ------------------------------ |
| `amount`        | integer | Yes      | Transaction amount (cents)     |
| `customerId`    | string  | Yes      | Customer ID                    |
| `paymentMethodId` | string | Yes    | Payment method ID              |
| `ipAddress`     | string  | Yes      | Customer IP address            |
| `deviceFingerprint` | string | No   | Device fingerprint             |

### Example Request (cURL)

```bash
curl -X POST https://api.ecommerce.example.com/payments/v1/fraud/analyze \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789" \
  -d '{
    "amount": 176578,
    "customerId": "cus_abc123",
    "paymentMethodId": "pm_card_visa_4242",
    "ipAddress": "192.168.1.100",
    "deviceFingerprint": "df_xyz789abc"
  }'
```

### Response Body

```json
{
  "riskScore": 0.15,
  "riskLevel": "low",
  "recommendation": "approve",
  "factors": [
    {
      "factor": "customer_history",
      "impact": "positive",
      "description": "Customer has 15 successful transactions"
    },
    {
      "factor": "transaction_amount",
      "impact": "neutral",
      "description": "Amount within normal range"
    }
  ],
  "analyzedAt": "2024-01-16T10:00:00Z"
}
```

---

# 📊 Transaction APIs

## 11. List Transactions

### Endpoint

```http
GET /transactions
```

### Description

Lists all transactions with filtering and pagination. Admin only.

### Query Parameters

| Parameter    | Type    | Required | Description                    |
| ------------ | ------- | -------- | ------------------------------ |
| `customerId` | string  | No       | Filter by customer             |
| `status`     | string  | No       | Filter by status               |
| `startDate`  | string  | No       | Start date (ISO 8601)          |
| `endDate`    | string  | No       | End date (ISO 8601)            |
| `page`       | integer | No       | Page number (default: 1)       |
| `limit`      | integer | No       | Results per page (default: 20) |

### Example Request (cURL)

```bash
curl -X GET "https://api.ecommerce.example.com/payments/v1/transactions?status=succeeded&startDate=2024-01-01&endDate=2024-01-31&page=1&limit=20" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "transactions": [
    {
      "transactionId": "txn_abc123xyz789",
      "type": "charge",
      "amount": 176578,
      "currency": "usd",
      "status": "succeeded",
      "customerId": "cus_abc123",
      "orderId": "ord_xyz789abc",
      "createdAt": "2024-01-16T10:01:30Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalTransactions": 1247,
    "totalPages": 63
  }
}
```

---

## 12. Get Transaction Details

### Endpoint

```http
GET /transactions/{transactionId}
```

### Description

Retrieves detailed information about a specific transaction.

### Example Request (cURL)

```bash
curl -X GET https://api.ecommerce.example.com/payments/v1/transactions/txn_abc123xyz789 \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "X-API-Key: sk_live_abc123xyz789"
```

### Response Body

```json
{
  "transactionId": "txn_abc123xyz789",
  "type": "charge",
  "amount": 176578,
  "currency": "usd",
  "status": "succeeded",
  "customerId": "cus_abc123",
  "orderId": "ord_xyz789abc",
  "paymentMethod": {
    "type": "card",
    "card": {
      "brand": "visa",
      "last4": "4242"
    }
  },
  "fees": {
    "processingFee": 5297,
    "platformFee": 0,
    "totalFees": 5297
  },
  "netAmount": 171281,
  "riskScore": 0.15,
  "ipAddress": "192.168.1.100",
  "createdAt": "2024-01-16T10:01:30Z",
  "settledAt": "2024-01-17T08:00:00Z"
}
```

---

## Error Response Format

All error responses follow this structure:

```json
{
  "errorCode": "PAYMENT_DECLINED",
  "message": "Your card was declined",
  "declineCode": "insufficient_funds",
  "timestamp": "2024-01-16T15:00:00Z",
  "requestId": "req_xyz123abc"
}
```

### Common Error Codes

| Error Code                | Description                          |
| ------------------------- | ------------------------------------ |
| `PAYMENT_DECLINED`        | Card declined by issuer              |
| `INSUFFICIENT_FUNDS`      | Insufficient funds in account        |
| `INVALID_CARD_NUMBER`     | Card number is invalid               |
| `EXPIRED_CARD`            | Card has expired                     |
| `INVALID_CVC`             | CVC code is invalid                  |
| `DUPLICATE_TRANSACTION`   | Duplicate idempotency key            |
| `AMOUNT_TOO_LARGE`        | Amount exceeds maximum               |
| `REFUND_FAILED`           | Refund processing failed             |
| `FRAUD_DETECTED`          | Transaction flagged as fraudulent    |

---
