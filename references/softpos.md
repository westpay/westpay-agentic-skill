# Westpay SoftPOS Reference

Use this when implementing Android App2App integrations with Westpay SoftPOS for purchases, refunds, reversals, transaction history, last transaction lookup, or SoftPOS error handling.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- SoftPOS uses Android intents. Preserve documented action strings, extras, result fields, status values, and denial/error handling exactly.

## Table of contents

- [Overview](#overview-frontend-content-docs-soft-pos-overview-md) - `frontend/content/docs/soft-pos/overview.md` - Overview of the Westpay SoftPOS Android App2App integration
- [Getting Started](#getting-started-frontend-content-docs-soft-pos-getting-started-md) - `frontend/content/docs/soft-pos/getting-started.md` - How to integrate your Android application with WestPay SoftPOS
- [Transaction Requests](#transaction-requests-frontend-content-docs-soft-pos-transaction-requests-index-md) - `frontend/content/docs/soft-pos/transaction-requests/index.md` - Overview of purchase, refund, and reversal operations available through WestPay SoftPOS
- [Purchase](#purchase-frontend-content-docs-soft-pos-transaction-requests-purchase-md) - `frontend/content/docs/soft-pos/transaction-requests/purchase.md` - Initiate a contactless card payment through WestPay SoftPOS
- [Refund](#refund-frontend-content-docs-soft-pos-transaction-requests-refund-md) - `frontend/content/docs/soft-pos/transaction-requests/refund.md` - Initiate a refund transaction through WestPay SoftPOS
- [Reversal](#reversal-frontend-content-docs-soft-pos-transaction-requests-reversal-md) - `frontend/content/docs/soft-pos/transaction-requests/reversal.md` - Reverse the last processed transaction through WestPay SoftPOS
- [Reporting](#reporting-frontend-content-docs-soft-pos-reporting-index-md) - `frontend/content/docs/soft-pos/reporting/index.md` - Overview of transaction history and last transaction reporting through WestPay SoftPOS
- [Transaction History](#transaction-history-frontend-content-docs-soft-pos-reporting-transaction-history-md) - `frontend/content/docs/soft-pos/reporting/transaction-history.md` - Retrieve a list of transactions for a date range from WestPay SoftPOS
- [Last Transaction](#last-transaction-frontend-content-docs-soft-pos-reporting-last-transaction-md) - `frontend/content/docs/soft-pos/reporting/last-transaction.md` - Retrieve the details of the most recently processed transaction from WestPay SoftPOS
- [Error Handling](#error-handling-frontend-content-docs-soft-pos-error-handling-md) - `frontend/content/docs/soft-pos/error-handling.md` - Error codes, denial reasons, and transaction status values returned by WestPay SoftPOS

## Endpoint and action index

| Method | Endpoint / action | Document | Source |
|---|---|---|---|
| `INTENT` | `se.westpay.softpos.PURCHASE` | Purchase | `frontend/content/docs/soft-pos/transaction-requests/purchase.md` |
| `INTENT` | `se.westpay.softpos.REFUND` | Refund | `frontend/content/docs/soft-pos/transaction-requests/refund.md` |
| `INTENT` | `se.westpay.softpos.REVERSAL` | Reversal | `frontend/content/docs/soft-pos/transaction-requests/reversal.md` |
| `INTENT` | `se.westpay.softpos.VIEW_HISTORY` | Transaction History | `frontend/content/docs/soft-pos/reporting/transaction-history.md` |
| `INTENT` | `se.westpay.softpos.GET_LAST_TRANSACTION` | Last Transaction | `frontend/content/docs/soft-pos/reporting/last-transaction.md` |

## Source documents

### Overview {#overview-frontend-content-docs-soft-pos-overview-md}

**Source:** `frontend/content/docs/soft-pos/overview.md`
**Description:** Overview of the Westpay SoftPOS Android App2App integration

```yaml
title: "Overview"
lastUpdated: "2026-03-13"
description: "Overview of the Westpay SoftPOS Android App2App integration"
type: "page"
```

## Welcome to Westpay SoftPOS

WestPay SoftPOS is a contactless payment processing Android application that allows other POS applications to initiate payment transactions through Android Intents. Your application communicates with SoftPOS using the standard Android App2App pattern — launching SoftPOS as an Activity and receiving results via the Activity Result API.

## Key Capabilities

- **Purchase** — Process contactless card payments.
- **Refund** — Initiate refund transactions.
- **Reversal** — Reverse the last processed transaction.
- **Transaction History** — Retrieve a list of transactions for a given date range.
- **Last Transaction** — Get the details of the most recently processed transaction.

## How It Works

1. Your Android application creates an `Intent` with the appropriate SoftPOS action and any required extras.
2. You launch the Intent using the Activity Result API (`registerForActivityResult`).
3. SoftPOS processes the request (card tap, PIN entry, etc.).
4. SoftPOS returns a result with `RESULT_OK` or `RESULT_CANCELED`.
5. Your application reads the response extras from the returned Intent to determine the outcome.

## Minimum Requirements

- Android SDK 21 (Android 5.0) or higher
- WestPay SoftPOS application installed on the target device

## Intent Actions

All integration is done through Android Intents. `Intent.CATEGORY_DEFAULT` must be included in every Intent.

| Intent Action | Description |
|---|---|
| `se.westpay.softpos.PURCHASE` | Initiate a purchase transaction. |
| `se.westpay.softpos.REFUND` | Initiate a refund transaction. |
| `se.westpay.softpos.REVERSAL` | Reverse the last transaction. |
| `se.westpay.softpos.VIEW_HISTORY` | Retrieve transaction history. |
| `se.westpay.softpos.GET_LAST_TRANSACTION` | Get details of the last transaction. |

### Getting Started {#getting-started-frontend-content-docs-soft-pos-getting-started-md}

**Source:** `frontend/content/docs/soft-pos/getting-started.md`
**Description:** How to integrate your Android application with WestPay SoftPOS

```yaml
title: "Getting Started"
lastUpdated: "2026-03-13"
description: "How to integrate your Android application with WestPay SoftPOS"
type: "page"
```

## Prerequisites

Before integrating with WestPay SoftPOS you will need:

1. Android SDK 21 (Android 5.0) or higher.
2. WestPay SoftPOS installed on the target Android device.
3. Android Studio or equivalent Android development environment.
4. Basic familiarity with Android Intents and the Activity Result API.

No additional library dependencies are required. The integration uses standard Android APIs only.

## Step 1 — Check SoftPOS is Installed

Before launching any Intent, verify that SoftPOS is installed on the device to avoid an `ActivityNotFoundException`:

```kotlin
fun isSoftPOSInstalled(): Boolean {
    val intent = Intent("se.westpay.softpos.PURCHASE").apply {
        addCategory(Intent.CATEGORY_DEFAULT)
    }
    return intent.resolveActivity(packageManager) != null
}
```

## Step 2 — Register the Activity Result Launcher

In your `Activity` or `Fragment`, register a launcher to receive results from SoftPOS. This must be done before `onStart()` — typically at class instantiation time:

```kotlin
private val resultLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    handleSoftPOSResult(result)
}
```

> Use `registerForActivityResult` — the older `startActivityForResult` is deprecated.

## Step 3 — Create and Launch an Intent

Build an Intent with the target action and required extras, then launch it:

```kotlin
fun initiatePurchase(amount: String, currencyId: Int) {
    val intent = Intent("se.westpay.softpos.PURCHASE").apply {
        putExtra("amount", amount)           // e.g. "100,00"
        putExtra("currencyId", currencyId)   // e.g. 752 for SEK
        addCategory(Intent.CATEGORY_DEFAULT)
    }
    if (intent.resolveActivity(packageManager) != null) {
        resultLauncher.launch(intent)
    } else {
        showError("WestPay SoftPOS is not installed")
    }
}
```

> All Intents must include `Intent.CATEGORY_DEFAULT`.

> Amounts use a **comma** as the decimal separator: `"100,50"` not `"100.50"`.

## Step 4 — Handle the Result

Inspect the `resultCode` and read the extras from the returned Intent:

```kotlin
private fun handleSoftPOSResult(result: ActivityResult) {
    when (result.resultCode) {
        Activity.RESULT_OK -> {
            val data = result.data
            val success = data?.getBooleanExtra("isSuccess", false) ?: false

            if (success) {
                val transactionId = data?.getStringExtra("transactionId")
                showSuccess("Payment successful: $transactionId")
            } else {
                val error = data?.getStringExtra("error")
                val denialReason = data?.getStringExtra("denialReason")
                showError("Payment failed: $error")
            }
        }
        Activity.RESULT_CANCELED -> {
            // Check both "error" and "Error" (capital E) for compatibility
            val error = result.data?.getStringExtra("error")
                ?: result.data?.getStringExtra("Error")
            showError("Operation cancelled: ${error ?: "Unknown reason"}")
        }
    }
}
```

> When handling `RESULT_CANCELED`, always check both `"error"` and `"Error"` (capital E) to ensure compatibility across SoftPOS versions.

## Currency Codes

Amounts are expressed using ISO 4217 numeric currency codes:

| Currency | Code |
|---|---|
| Swedish Krona (SEK) | `752` |
| Euro (EUR) | `978` |
| US Dollar (USD) | `840` |
| British Pound (GBP) | `826` |

For a complete list, refer to the ISO 4217 standard.

## Support

For additional support, contact the WestPay support team.

### Transaction Requests {#transaction-requests-frontend-content-docs-soft-pos-transaction-requests-index-md}

**Source:** `frontend/content/docs/soft-pos/transaction-requests/index.md`
**Description:** Overview of purchase, refund, and reversal operations available through WestPay SoftPOS

```yaml
title: "Transaction Requests"
lastUpdated: "2026-03-13"
description: "Overview of purchase, refund, and reversal operations available through WestPay SoftPOS"
type: "page"
```

## Available Operations

| Operation | Intent Action | Description |
|---|---|---|
| [Purchase](purchase) | `se.westpay.softpos.PURCHASE` | Process a contactless card payment. |
| [Refund](refund) | `se.westpay.softpos.REFUND` | Refund a previous payment. |
| [Reversal](reversal) | `se.westpay.softpos.REVERSAL` | Reverse the last processed transaction. |

## Common Response Extras

All transaction intents return the following extras on `RESULT_OK`:

| Extra | Type | Description |
|---|---|---|
| `isSuccess` | boolean | `true` if the transaction was approved. |
| `amount` | string | Transaction amount (comma decimal separator, e.g. `"100,50"`). |
| `currencyId` | string | ISO 4217 numeric currency code. |
| `transactionId` | string | Unique transaction identifier. |
| `terminalId` | string | ID of the terminal that processed the transaction. |
| `acqRefNumber` | long | Acquirer reference number. |
| `cardType` | string | Card network name (e.g. `Visa`, `Mastercard`). |
| `maskedCardPan` | string | Masked card number (e.g. `****1234`). |
| `type` | string | Transaction type (e.g. `Purchase`, `Refund`). |
| `status` | string | Transaction status. See [Error Handling](../error-handling). |
| `time` | string | Transaction timestamp. |
| `denialReason` | string | Denial reason if the transaction failed. See [Error Handling](../error-handling). |
| `error` | string | Error code. See [Error Handling](../error-handling). |
| `receiptDetails` | string | JSON string containing receipt data for printing. |

## Receipt Details

The `receiptDetails` extra is a JSON string containing fields such as:

```json
{
  "acqRef": 123456789,
  "terminalId": "T001",
  "transactionDateTime": "2025-01-06T10:30:00",
  "formattedAmount": "100,50 SEK",
  "card": "****1234",
  "paymentNetwork": "Visa",
  "txnStatus": "Approved",
  "transactionType": "Purchase"
}
```

Parse it safely with a try-catch block:

```kotlin
fun parseReceiptDetails(jsonString: String?): ReceiptDetails? {
    return try {
        jsonString?.let { Gson().fromJson(it, ReceiptDetails::class.java) }
    } catch (e: Exception) {
        Log.e("SoftPOS", "Error parsing receipt details", e)
        null
    }
}
```

### Purchase {#purchase-frontend-content-docs-soft-pos-transaction-requests-purchase-md}

**Source:** `frontend/content/docs/soft-pos/transaction-requests/purchase.md`
**Description:** Initiate a contactless card payment through WestPay SoftPOS

```yaml
title: "Purchase"
lastUpdated: "2026-03-13"
description: "Initiate a contactless card payment through WestPay SoftPOS"
type: "api-endpoint"
method: "INTENT"
endpoint: "se.westpay.softpos.PURCHASE"
bodyParameters:
  - name: amount
    type: string
    required: true
    description: "Payment amount using a comma as the decimal separator, e.g. 100,50 for 100.50. Must be greater than zero."
  - name: currencyId
    type: int
    required: true
    description: "ISO 4217 numeric currency code, e.g. 752 for SEK, 978 for EUR."
  - name: gratuityAmount
    type: string
    required: false
    description: "Tip/gratuity amount in the same comma-decimal format as amount. Only used when gratuity is enabled."
  - name: gratuity_enabled
    type: boolean
    required: false
    description: "When true, enables the tip/gratuity prompt on the SoftPOS terminal."
statusCodes:
  - code: "RESULT_OK"
    description: "The operation completed. Check isSuccess in the response extras to determine if the transaction was approved."
  - code: "RESULT_CANCELED"
    description: "The operation was cancelled or could not complete. Check the error / Error extra for the reason."
examples:
  kotlin: |
    private val resultLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val data = result.data
            val success = data?.getBooleanExtra("isSuccess", false) ?: false
            if (success) {
                val transactionId = data?.getStringExtra("transactionId")
                val amount = data?.getStringExtra("amount")
                val cardType = data?.getStringExtra("cardType")
                // Handle successful payment
            } else {
                val error = data?.getStringExtra("error")
                val denialReason = data?.getStringExtra("denialReason")
                // Handle failure
            }
        } else {
            val error = result.data?.getStringExtra("error")
                ?: result.data?.getStringExtra("Error")
            // Handle cancellation
        }
    }

    fun initiatePurchase(amount: String, currencyId: Int) {
        val intent = Intent("se.westpay.softpos.PURCHASE").apply {
            putExtra("amount", amount)           // e.g. "100,50"
            putExtra("currencyId", currencyId)   // e.g. 752 for SEK
            addCategory(Intent.CATEGORY_DEFAULT)
        }
        if (intent.resolveActivity(packageManager) != null) {
            resultLauncher.launch(intent)
        } else {
            showError("WestPay SoftPOS is not installed")
        }
    }

    // With tip/gratuity
    fun initiatePurchaseWithTip(amount: String, currencyId: Int, tipAmount: String? = null) {
        val intent = Intent("se.westpay.softpos.PURCHASE").apply {
            putExtra("amount", amount)
            putExtra("currencyId", currencyId)
            tipAmount?.let { putExtra("gratuityAmount", it) }
            putExtra("gratuity_enabled", true)
            addCategory(Intent.CATEGORY_DEFAULT)
        }
        resultLauncher.launch(intent)
    }
  java: |
    private final ActivityResultLauncher<Intent> resultLauncher = registerForActivityResult(
        new ActivityResultContracts.StartActivityForResult(),
        result -> {
            if (result.getResultCode() == Activity.RESULT_OK) {
                Intent data = result.getData();
                if (data != null) {
                    boolean success = data.getBooleanExtra("isSuccess", false);
                    if (success) {
                        String transactionId = data.getStringExtra("transactionId");
                        // Handle successful payment
                    } else {
                        String error = data.getStringExtra("error");
                        String denialReason = data.getStringExtra("denialReason");
                        // Handle failure
                    }
                }
            } else {
                Intent data = result.getData();
                String error = data != null ? data.getStringExtra("error") : null;
                if (error == null && data != null) error = data.getStringExtra("Error");
                // Handle cancellation
            }
        }
    );

    public void initiatePurchase(String amount, int currencyId) {
        Intent intent = new Intent("se.westpay.softpos.PURCHASE");
        intent.putExtra("amount", amount);           // e.g. "100,50"
        intent.putExtra("currencyId", currencyId);   // e.g. 752 for SEK
        intent.addCategory(Intent.CATEGORY_DEFAULT);
        if (intent.resolveActivity(getPackageManager()) != null) {
            resultLauncher.launch(intent);
        }
    }
response: |
  {
    "isSuccess": true,
    "amount": "100,50",
    "currencyId": "752",
    "transactionId": "TX123456",
    "terminalId": "T001",
    "acqRefNumber": 123456789,
    "cardType": "Visa",
    "maskedCardPan": "****1234",
    "type": "Purchase",
    "status": "Approved",
    "time": "2025-01-06T10:30:00",
    "denialReason": "None",
    "error": "None",
    "receiptDetails": "{...}"
  }
```



### Refund {#refund-frontend-content-docs-soft-pos-transaction-requests-refund-md}

**Source:** `frontend/content/docs/soft-pos/transaction-requests/refund.md`
**Description:** Initiate a refund transaction through WestPay SoftPOS

```yaml
title: "Refund"
lastUpdated: "2026-03-13"
description: "Initiate a refund transaction through WestPay SoftPOS"
type: "api-endpoint"
method: "INTENT"
endpoint: "se.westpay.softpos.REFUND"
bodyParameters:
  - name: amount
    type: string
    required: true
    description: "Refund amount using a comma as the decimal separator, e.g. 50,00 for 50.00. Must not exceed the original transaction amount."
  - name: currencyId
    type: int
    required: true
    description: "ISO 4217 numeric currency code, e.g. 752 for SEK, 978 for EUR."
statusCodes:
  - code: "RESULT_OK"
    description: "The operation completed. Check isSuccess in the response extras to determine if the refund was approved."
  - code: "RESULT_CANCELED"
    description: "The operation was cancelled or could not complete. Check the error / Error extra for the reason."
examples:
  kotlin: |
    private val resultLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val data = result.data
            val success = data?.getBooleanExtra("isSuccess", false) ?: false
            if (success) {
                val transactionId = data?.getStringExtra("transactionId")
                // Handle successful refund
            } else {
                val error = data?.getStringExtra("error")
                val denialReason = data?.getStringExtra("denialReason")
                // Handle failure
            }
        } else {
            val error = result.data?.getStringExtra("error")
                ?: result.data?.getStringExtra("Error")
            // Handle cancellation
        }
    }

    fun initiateRefund(amount: String, currencyId: Int) {
        val intent = Intent("se.westpay.softpos.REFUND").apply {
            putExtra("amount", amount)           // e.g. "50,00"
            putExtra("currencyId", currencyId)   // e.g. 752 for SEK
            addCategory(Intent.CATEGORY_DEFAULT)
        }
        if (intent.resolveActivity(packageManager) != null) {
            resultLauncher.launch(intent)
        } else {
            showError("WestPay SoftPOS is not installed")
        }
    }
  java: |
    private final ActivityResultLauncher<Intent> resultLauncher = registerForActivityResult(
        new ActivityResultContracts.StartActivityForResult(),
        result -> {
            if (result.getResultCode() == Activity.RESULT_OK) {
                Intent data = result.getData();
                if (data != null) {
                    boolean success = data.getBooleanExtra("isSuccess", false);
                    if (success) {
                        String transactionId = data.getStringExtra("transactionId");
                        // Handle successful refund
                    } else {
                        String error = data.getStringExtra("error");
                        // Handle failure
                    }
                }
            }
        }
    );

    public void initiateRefund(String amount, int currencyId) {
        Intent intent = new Intent("se.westpay.softpos.REFUND");
        intent.putExtra("amount", amount);           // e.g. "50,00"
        intent.putExtra("currencyId", currencyId);   // e.g. 752 for SEK
        intent.addCategory(Intent.CATEGORY_DEFAULT);
        if (intent.resolveActivity(getPackageManager()) != null) {
            resultLauncher.launch(intent);
        }
    }
response: |
  {
    "isSuccess": true,
    "amount": "50,00",
    "currencyId": "752",
    "transactionId": "TX789012",
    "terminalId": "T001",
    "acqRefNumber": 987654321,
    "cardType": "Visa",
    "maskedCardPan": "****1234",
    "type": "Refund",
    "status": "Approved",
    "time": "2025-01-06T11:00:00",
    "denialReason": "None",
    "error": "None",
    "receiptDetails": "{...}"
  }
```



### Reversal {#reversal-frontend-content-docs-soft-pos-transaction-requests-reversal-md}

**Source:** `frontend/content/docs/soft-pos/transaction-requests/reversal.md`
**Description:** Reverse the last processed transaction through WestPay SoftPOS

```yaml
title: "Reversal"
lastUpdated: "2026-03-13"
description: "Reverse the last processed transaction through WestPay SoftPOS"
type: "api-endpoint"
method: "INTENT"
endpoint: "se.westpay.softpos.REVERSAL"
statusCodes:
  - code: "RESULT_OK"
    description: "The operation completed. Check isSuccess in the response extras to determine if the reversal was successful."
  - code: "RESULT_CANCELED"
    description: "The operation was cancelled or could not complete. Check the error / Error extra for the reason."
examples:
  kotlin: |
    private val resultLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val data = result.data
            val success = data?.getBooleanExtra("isSuccess", false) ?: false
            if (success) {
                val transactionId = data?.getStringExtra("transactionId")
                // Handle successful reversal
            } else {
                val error = data?.getStringExtra("error")
                // Handle failure
            }
        } else {
            val error = result.data?.getStringExtra("error")
                ?: result.data?.getStringExtra("Error")
            // Handle cancellation
        }
    }

    fun initiateReversal() {
        val intent = Intent("se.westpay.softpos.REVERSAL").apply {
            addCategory(Intent.CATEGORY_DEFAULT)
        }
        if (intent.resolveActivity(packageManager) != null) {
            resultLauncher.launch(intent)
        } else {
            showError("WestPay SoftPOS is not installed")
        }
    }
  java: |
    private final ActivityResultLauncher<Intent> resultLauncher = registerForActivityResult(
        new ActivityResultContracts.StartActivityForResult(),
        result -> {
            if (result.getResultCode() == Activity.RESULT_OK) {
                Intent data = result.getData();
                if (data != null) {
                    boolean success = data.getBooleanExtra("isSuccess", false);
                    if (success) {
                        String transactionId = data.getStringExtra("transactionId");
                        // Handle successful reversal
                    } else {
                        String error = data.getStringExtra("error");
                        // Handle failure
                    }
                }
            }
        }
    );

    public void initiateReversal() {
        Intent intent = new Intent("se.westpay.softpos.REVERSAL");
        intent.addCategory(Intent.CATEGORY_DEFAULT);
        if (intent.resolveActivity(getPackageManager()) != null) {
            resultLauncher.launch(intent);
        }
    }
response: |
  {
    "isSuccess": true,
    "amount": "100,50",
    "currencyId": "752",
    "transactionId": "TX123456",
    "terminalId": "T001",
    "acqRefNumber": 123456789,
    "cardType": "Visa",
    "maskedCardPan": "****1234",
    "type": "Reversal",
    "status": "Approved",
    "time": "2025-01-06T10:35:00",
    "denialReason": "None",
    "error": "None",
    "receiptDetails": "{...}"
  }
```



### Reporting {#reporting-frontend-content-docs-soft-pos-reporting-index-md}

**Source:** `frontend/content/docs/soft-pos/reporting/index.md`
**Description:** Overview of transaction history and last transaction reporting through WestPay SoftPOS

```yaml
title: "Reporting"
lastUpdated: "2026-03-13"
description: "Overview of transaction history and last transaction reporting through WestPay SoftPOS"
type: "page"
```

## Available Operations

| Operation | Intent Action | Description |
|---|---|---|
| [Transaction History](transaction-history) | `se.westpay.softpos.VIEW_HISTORY` | Retrieve a list of transactions for a date range. |
| [Last Transaction](last-transaction) | `se.westpay.softpos.GET_LAST_TRANSACTION` | Get the details of the most recently processed transaction. |

## Notes

- Date ranges for transaction history must use the `yyyy-MM-dd` format.
- Transaction history response is returned as a JSON string in the `txnHistoryResponse` extra.
- The last transaction response uses the same extras as a standard transaction result.

## Parsing Transaction History

The `txnHistoryResponse` extra is a JSON string with the following structure:

```json
{
  "status": "OK",
  "transactionList": [
    {
      "acqRef": 123456789,
      "terminalId": "T001",
      "transactionDateTime": "2025-01-06T10:30:00",
      "formattedAmount": "100,50 SEK",
      "card": "****1234",
      "paymentNetwork": "Visa",
      "txnStatus": "Approved",
      "transactionType": "Purchase"
    }
  ],
  "transactionSummary": {
    "totalPurchaseAmount": 100.50,
    "totalRefundAmount": 0.00
  }
}
```

Parse it safely with a try-catch block:

```kotlin
fun handleTransactionHistoryResult(data: Intent?) {
    val historyJson = data?.getStringExtra("txnHistoryResponse")
    try {
        val history = Gson().fromJson(historyJson, TransactionHistoryResponse::class.java)
        history?.transactionList?.forEach { transaction ->
            // Process each transaction
        }
        history?.transactionSummary?.let { summary ->
            Log.d("Summary", "Total Purchases: ${summary.totalPurchaseAmount}")
        }
    } catch (e: Exception) {
        Log.e("SoftPOS", "Error parsing transaction history", e)
    }
}
```

### Transaction History {#transaction-history-frontend-content-docs-soft-pos-reporting-transaction-history-md}

**Source:** `frontend/content/docs/soft-pos/reporting/transaction-history.md`
**Description:** Retrieve a list of transactions for a date range from WestPay SoftPOS

```yaml
title: "Transaction History"
lastUpdated: "2026-03-13"
description: "Retrieve a list of transactions for a date range from WestPay SoftPOS"
type: "api-endpoint"
method: "INTENT"
endpoint: "se.westpay.softpos.VIEW_HISTORY"
bodyParameters:
  - name: startDate
    type: string
    required: false
    description: "Start of the date range. Format: yyyy-MM-dd, e.g. 2025-01-01."
  - name: endDate
    type: string
    required: false
    description: "End of the date range. Format: yyyy-MM-dd, e.g. 2025-01-31."
statusCodes:
  - code: "RESULT_OK"
    description: "The operation completed. Check isSuccess and parse the txnHistoryResponse extra."
  - code: "RESULT_CANCELED"
    description: "The operation was cancelled or could not complete. Check the error / Error extra for the reason."
examples:
  kotlin: |
    private val resultLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val historyJson = result.data?.getStringExtra("txnHistoryResponse")
            try {
                val history = Gson().fromJson(historyJson, TransactionHistoryResponse::class.java)
                history?.transactionList?.forEach { transaction ->
                    Log.d("History", "Transaction: ${transaction.transactionDateTime}")
                }
                history?.transactionSummary?.let { summary ->
                    Log.d("Summary", "Total Purchases: ${summary.totalPurchaseAmount}")
                    Log.d("Summary", "Total Refunds: ${summary.totalRefundAmount}")
                }
            } catch (e: Exception) {
                Log.e("SoftPOS", "Error parsing transaction history", e)
            }
        }
    }

    fun getTransactionHistory(startDate: String, endDate: String) {
        val intent = Intent("se.westpay.softpos.VIEW_HISTORY").apply {
            putExtra("startDate", startDate)   // e.g. "2025-01-01"
            putExtra("endDate", endDate)       // e.g. "2025-01-31"
            addCategory(Intent.CATEGORY_DEFAULT)
        }
        if (intent.resolveActivity(packageManager) != null) {
            resultLauncher.launch(intent)
        } else {
            showError("WestPay SoftPOS is not installed")
        }
    }

    // Get today's transactions
    fun getTodaysHistory() {
        val dateFormat = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault())
        val today = dateFormat.format(Date())
        getTransactionHistory(today, today)
    }
  java: |
    private final ActivityResultLauncher<Intent> resultLauncher = registerForActivityResult(
        new ActivityResultContracts.StartActivityForResult(),
        result -> {
            if (result.getResultCode() == Activity.RESULT_OK) {
                Intent data = result.getData();
                if (data != null) {
                    String historyJson = data.getStringExtra("txnHistoryResponse");
                    try {
                        TransactionHistoryResponse history =
                            new Gson().fromJson(historyJson, TransactionHistoryResponse.class);
                        // Process history
                    } catch (Exception e) {
                        Log.e("SoftPOS", "Error parsing transaction history", e);
                    }
                }
            }
        }
    );

    public void getTransactionHistory(String startDate, String endDate) {
        Intent intent = new Intent("se.westpay.softpos.VIEW_HISTORY");
        intent.putExtra("startDate", startDate);   // e.g. "2025-01-01"
        intent.putExtra("endDate", endDate);       // e.g. "2025-01-31"
        intent.addCategory(Intent.CATEGORY_DEFAULT);
        if (intent.resolveActivity(getPackageManager()) != null) {
            resultLauncher.launch(intent);
        }
    }
response: |
  {
    "isSuccess": true,
    "txnHistoryResponse": "{\"status\":\"OK\",\"transactionList\":[{\"acqRef\":123456789,\"terminalId\":\"T001\",\"transactionDateTime\":\"2025-01-06T10:30:00\",\"formattedAmount\":\"100,50 SEK\",\"card\":\"****1234\",\"paymentNetwork\":\"Visa\",\"txnStatus\":\"Approved\",\"transactionType\":\"Purchase\"}],\"transactionSummary\":{\"totalPurchaseAmount\":100.50,\"totalRefundAmount\":0.00}}"
  }
```



### Last Transaction {#last-transaction-frontend-content-docs-soft-pos-reporting-last-transaction-md}

**Source:** `frontend/content/docs/soft-pos/reporting/last-transaction.md`
**Description:** Retrieve the details of the most recently processed transaction from WestPay SoftPOS

```yaml
title: "Last Transaction"
lastUpdated: "2026-03-13"
description: "Retrieve the details of the most recently processed transaction from WestPay SoftPOS"
type: "api-endpoint"
method: "INTENT"
endpoint: "se.westpay.softpos.GET_LAST_TRANSACTION"
statusCodes:
  - code: "RESULT_OK"
    description: "The operation completed. Check isSuccess and read the transaction extras."
  - code: "RESULT_CANCELED"
    description: "The operation was cancelled or could not complete. Check the error / Error extra for the reason."
examples:
  kotlin: |
    private val resultLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val data = result.data
            val success = data?.getBooleanExtra("isSuccess", false) ?: false
            if (success) {
                val transactionId = data?.getStringExtra("transactionId")
                val amount = data?.getStringExtra("amount")
                val status = data?.getStringExtra("status")
                val cardType = data?.getStringExtra("cardType")
                val maskedCardPan = data?.getStringExtra("maskedCardPan")
                val receiptDetails = data?.getStringExtra("receiptDetails")
                // Handle last transaction details
            } else {
                val error = data?.getStringExtra("error")
                // Handle failure or no transaction available
            }
        }
    }

    fun getLastTransaction() {
        val intent = Intent("se.westpay.softpos.GET_LAST_TRANSACTION").apply {
            addCategory(Intent.CATEGORY_DEFAULT)
        }
        if (intent.resolveActivity(packageManager) != null) {
            resultLauncher.launch(intent)
        } else {
            showError("WestPay SoftPOS is not installed")
        }
    }
  java: |
    private final ActivityResultLauncher<Intent> resultLauncher = registerForActivityResult(
        new ActivityResultContracts.StartActivityForResult(),
        result -> {
            if (result.getResultCode() == Activity.RESULT_OK) {
                Intent data = result.getData();
                if (data != null) {
                    boolean success = data.getBooleanExtra("isSuccess", false);
                    if (success) {
                        String transactionId = data.getStringExtra("transactionId");
                        String amount = data.getStringExtra("amount");
                        String status = data.getStringExtra("status");
                        // Handle last transaction details
                    } else {
                        String error = data.getStringExtra("error");
                        // Handle failure
                    }
                }
            }
        }
    );

    public void getLastTransaction() {
        Intent intent = new Intent("se.westpay.softpos.GET_LAST_TRANSACTION");
        intent.addCategory(Intent.CATEGORY_DEFAULT);
        if (intent.resolveActivity(getPackageManager()) != null) {
            resultLauncher.launch(intent);
        }
    }
response: |
  {
    "isSuccess": true,
    "amount": "100,50",
    "currencyId": "752",
    "transactionId": "TX123456",
    "terminalId": "T001",
    "acqRefNumber": 123456789,
    "cardType": "Visa",
    "maskedCardPan": "****1234",
    "type": "Purchase",
    "status": "Approved",
    "time": "2025-01-06T10:30:00",
    "denialReason": "None",
    "error": "None",
    "receiptDetails": "{...}"
  }
```



### Error Handling {#error-handling-frontend-content-docs-soft-pos-error-handling-md}

**Source:** `frontend/content/docs/soft-pos/error-handling.md`
**Description:** Error codes, denial reasons, and transaction status values returned by WestPay SoftPOS

```yaml
title: "Error Handling"
lastUpdated: "2026-03-13"
description: "Error codes, denial reasons, and transaction status values returned by WestPay SoftPOS"
type: "page"
```

## Result Codes

SoftPOS returns a standard Android result code to your Activity Result callback:

| Result Code | Value | Meaning |
|---|---|---|
| `RESULT_OK` | `-1` | The operation completed. Check `isSuccess` in the response extras to determine whether the transaction succeeded or failed. |
| `RESULT_CANCELED` | `0` | The operation was cancelled or aborted before completion. Check the `error` / `Error` extra for the reason. |

## Error Codes

The `error` extra (string) indicates the specific error condition. Always check both `"error"` and `"Error"` (capital E) key variants for compatibility:

```kotlin
val error = data?.getStringExtra("error") ?: data?.getStringExtra("Error")
```

| Value | Description |
|---|---|
| `None` | No error. |
| `Aborted` | The operation was aborted. |
| `Busy` | The system is busy. Retry after a short delay. |
| `InProgress` | An operation is already in progress. |
| `Failed` | The operation failed. |
| `ResponseNotReceived` | No response was received from the payment network. |
| `NotAllowed` | The operation is not allowed in the current state. |
| `Refusal` | The transaction was refused. |
| `WrongPIN` | The cardholder entered an incorrect PIN. |
| `CardReadFailed` | The card could not be read. Ask the cardholder to try again. |
| `Cancel` | The operation was explicitly cancelled. |

## Denial Reasons

The `denialReason` extra (string) provides additional context when a transaction is denied:

| Value | Description |
|---|---|
| `None` | No denial reason. |
| `TechnicalError` | A technical error occurred. |
| `CardReadError` | The card could not be read correctly. |
| `ValidationError` | Request validation failed. |
| `InputDataError` | Invalid input data was provided. |
| `ConfigurationError` | Terminal configuration error. |
| `CardDataError` | Invalid card data. |
| `TransactionAuthorizationError` | Authorization was denied by the card issuer. |
| `GatewayResponseError` | An error was received from the payment gateway. |
| `MacGenerationFailed` | MAC generation failed. |
| `CancelledByCardholder` | The cardholder cancelled the transaction. |
| `MacValidationFailed` | MAC validation failed. |

## Transaction Status

The `status` extra (string) reflects the final state of the transaction:

| Value | Description |
|---|---|
| `None` | No status (default). |
| `ValidCardDetails` | Card details were successfully validated. |
| `Approved` | The transaction was approved. |
| `Declined` | The transaction was declined. |
| `VoiceReferral` | A voice referral is required to complete the transaction. |
| `MustGoOnline` | The terminal must go online to complete the transaction. |
| `MessageSequenceError` | A message sequence error occurred. |

## Error Handling Example

```kotlin
private fun handleTransactionError(
    denialReason: String?,
    error: String?,
    status: String?
) {
    when {
        error != null && error != "None" -> {
            when (error) {
                "Aborted" -> showError("Transaction was aborted")
                "Busy" -> showError("System is busy, please try again")
                "CardReadFailed" -> showError("Failed to read card, please try again")
                "WrongPIN" -> showError("Incorrect PIN entered")
                else -> showError("Transaction error: $error")
            }
        }
        denialReason != null && denialReason != "None" -> {
            when (denialReason) {
                "CancelledByCardholder" -> showError("Transaction cancelled by cardholder")
                "TechnicalError" -> showError("A technical error occurred")
                "GatewayResponseError" -> showError("Gateway communication error")
                else -> showError("Transaction denied: $denialReason")
            }
        }
        status == "Declined" -> showError("Transaction was declined")
        else -> showError("Transaction failed")
    }
}
```

## Common Issues

### ActivityNotFoundException

**Problem:** The app crashes when launching a SoftPOS Intent.

**Solution:** Always verify SoftPOS is installed before launching:

```kotlin
if (intent.resolveActivity(packageManager) != null) {
    resultLauncher.launch(intent)
} else {
    showError("WestPay SoftPOS is not installed")
}
```

### Error Extra Not Found

**Problem:** The error message is not retrieved from a cancelled result.

**Solution:** Check both key variants:

```kotlin
val error = data?.getStringExtra("error") ?: data?.getStringExtra("Error")
```

### Amount Format Rejected

**Problem:** The transaction amount is not accepted by SoftPOS.

**Solution:** Use a comma as the decimal separator, not a period:

```kotlin
val amount = "100,50"  // correct
val amount = "100.50"  // incorrect — will not be accepted
```

### Date Format Issues

**Problem:** Transaction history query returns no results or fails.

**Solution:** Use the `yyyy-MM-dd` format for date extras:

```kotlin
val dateFormat = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault())
val startDate = dateFormat.format(date)
```
