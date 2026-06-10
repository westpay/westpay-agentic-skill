# Westpay PAaS Reference

Use this when implementing Android applications running on Westpay terminals through PAaS libraries, especially PAaS 2 transaction flows or PAaS 1 maintenance.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- Prefer PAaS 2 for new work unless the user explicitly asks for PAaS 1 maintenance or legacy support.

## Table of contents

- [Overview](#overview-frontend-content-docs-paas-overview-md) - `frontend/content/docs/paas/overview.md` - Overview of Westpay Payment Application as a Service libraries
- [Getting Started](#getting-started-frontend-content-docs-paas-getting-started-md) - `frontend/content/docs/paas/getting-started.md` - Guided PAaS 2 Android integration with CarbonTerminal
- [PAaS 2 Library](#paas-2-library-frontend-content-docs-paas-paas2-library-md) - `frontend/content/docs/paas/paas2-library.md` - Reference overview for the PAaS 2 Android AAR library
- [Transactions](#transactions-frontend-content-docs-paas-transactions-md) - `frontend/content/docs/paas/transactions.md` - PAaS transaction request, response, and receipt handling
- [PAaS 1 Library](#paas-1-library-frontend-content-docs-paas-paas1-library-md) - `frontend/content/docs/paas/paas1-library.md` - Legacy PAaS Java library overview for existing integrations

## Source documents

### Overview {#overview-frontend-content-docs-paas-overview-md}

**Source:** `frontend/content/docs/paas/overview.md`
**Description:** Overview of Westpay Payment Application as a Service libraries

```yaml
title: "Overview"
lastUpdated: "2026-05-14"
description: "Overview of Westpay Payment Application as a Service libraries"
type: "page"
```

## Welcome to Westpay PAaS

PAaS, Payment Application as a Service, is Westpay's Android terminal integration model for applications that run on the payment terminal itself. Your app owns the merchant workflow while the Westpay Payment Application handles secure payment processing, card interaction, authorisation, receipts, printer access, and terminal services.

The PAaS library is the bridge between your Android app and the Westpay Payment Application.

## How It Works

1. The terminal boots and starts the Westpay Payment Application.
2. The Payment Application performs its secure checks and prepares the terminal.
3. The Payment Application launches your PAaS app.
4. Your app registers with the PAaS library and initialises the terminal.
5. Your app controls the merchant experience until payment is needed.
6. Your app sends transaction requests through the PAaS library.
7. The Payment Application takes over the payment flow and returns the result to your app.
8. Your app prints receipts or stores transaction results as needed.

## Library Generations

| Library | Artifact | Main class | Integration style |
| --- | --- | --- | --- |
| PAaS 2 | `paaslib_2.0.11.aar` | `se.westpay.paaslib.service.CarbonTerminal` | Kotlin/Android API with `Intent` transaction launch and typed response parsing. |
| PAaS 1 | `posapplib-1.10.0.jar` | `se.westpay.posapplib.CarbonTerminal` | Java API with `PaymentTerminal` callbacks and direct `doTransaction` calls. |

Use PAaS 2 for new Android integrations unless Westpay has instructed you to integrate with the legacy PAaS 1 library.

## Key Capabilities

- **Application launch** - Allows the Payment Application to discover and start your app.
- **Terminal initialisation** - Downloads terminal configuration and performs authorisation host login.
- **Transaction requests** - Starts purchase, refund, and supported terminal transaction flows.
- **Transaction results** - Converts returned Android `Intent` data into typed response objects.
- **Receipt printing** - Prints text or bitmap receipts using the terminal printer.
- **Terminal services** - Exposes status, printer, navigation bar, sleep/suspend, and other device-level operations.
- **Safe exit** - Notifies the Payment Application before your app exits.

## PAaS 2 Integration Journey

1. Add the `se.westpay.paaslib.SIGNATURE` intent action to the activity that the Payment Application should launch.
2. Create a shared `CarbonTerminal` instance in your Android `Application` class.
3. Call `register` to connect to the Payment Application service.
4. Call `initialise` with `TerminalSettings`.
5. Register an `ActivityResultLauncher`.
6. Create a `PurchaseRequest` or `RefundRequest`.
7. Convert the request to an `Intent` with `createIntentForTransaction`.
8. Launch the Payment Application and parse the result with `createTransactionResponseFromIntent`.
9. Print receipts with `startPrintJob`.
10. Call `notifyExit` before closing your app.

## Next Steps

- Use [Getting Started](getting-started) for the PAaS 2 implementation flow.
- Use [PAaS 2 Library](paas2-library) for the current AAR API surface.
- Use [Transactions](transactions) for payment request and response handling.
- Use [PAaS 1 Library](paas1-library) if you maintain a legacy integration.

### Getting Started {#getting-started-frontend-content-docs-paas-getting-started-md}

**Source:** `frontend/content/docs/paas/getting-started.md`
**Description:** Guided PAaS 2 Android integration with CarbonTerminal

```yaml
title: "Getting Started"
lastUpdated: "2026-05-14"
description: "Guided PAaS 2 Android integration with CarbonTerminal"
type: "page"
```

## Prerequisites

Before integrating PAaS 2, make sure you have:

1. A Westpay Android payment terminal with the Payment Application installed.
2. The `paaslib_2.0.11.aar` library.
3. Android Studio or an equivalent Android build environment.
4. Terminal ID, configuration host, and authorisation host values from Westpay.
5. Agreement with Westpay on the package/activity that the Payment Application should launch.

## Step 1 - Expose the Launch Activity

The terminal is locked down for payment security, so the merchant does not manually launch apps. The Westpay Payment Application launches your PAaS app. Add the PAaS signature action to the activity that should be started.

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:label="@string/app_name">
    <intent-filter>
        <action android:name="se.westpay.paaslib.SIGNATURE" />
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

## Step 2 - Create a Shared Terminal Instance

Create the PAaS library instance in your Android `Application` class so activities and fragments can access the same terminal object.

```kotlin
class PaasApplication : Application() {
    lateinit var terminal: CarbonTerminal
        private set

    override fun onCreate() {
        super.onCreate()
        terminal = CarbonTerminal()
    }
}
```

## Step 3 - Register with the Payment Service

Call `register` before using PAaS functions. Registration creates the resources required for communication with the Payment Application service.

```kotlin
val terminal = (requireActivity().application as PaasApplication).terminal

val registered = terminal.register(
    requireContext(),
    object : RegisterResponseHandler {
        override fun onRegisterCompleted(success: Boolean) {
            Log.i("PAaS", "Payment service connected: $success")
        }
    }
)

if (!registered) {
    showError("Unable to register payment terminal")
}
```

## Step 4 - Initialise the Terminal

`initialise` prepares the terminal to process transactions. It downloads configuration if needed and performs host login. The method returns immediately; the final outcome is delivered through `InitialisationResponseHandler`.

```kotlin
val settings = TerminalSettings(
    terminalId = "80000001",
    authHosts = arrayOf("185.27.171.42:55144"),
    configHosts = arrayOf("185.27.171.42:55133"),
    language = "sv-SE",
    forceLogin = false
)

val started = terminal.initialise(
    settings = settings,
    response = object : InitialisationResponseHandler {
        override fun onInitialisationCompleted(result: InitialisationResponse) {
            val terminalStatus = result.getTerminalStatus()
            Log.i("PAaS", "Initialisation completed: $terminalStatus")
        }
    },
    notification = object : NotificationHandler {
        override fun onNotification(event: NotificationEvent, info: String) {
            Log.i("PAaS", "Notification: $event $info")
        }
    }
)

if (!started) {
    showError("Initialisation request was not accepted")
}
```

The Payment Application does not take over the screen during initialisation. Do not bring your PAaS app to the foreground from notification callbacks, because that can disturb Payment Application work.

## Step 5 - Register a Transaction Result Launcher

PAaS 2 starts transactions through Android Intents. Register the launcher before starting a transaction.

```kotlin
private lateinit var transactionLauncher: ActivityResultLauncher<Intent>

transactionLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val app = requireActivity().application as PaasApplication
        val response = app.terminal.createTransactionResponseFromIntent(result.data)
        handleTransactionResponse(response)
    } else {
        showError("Transaction was cancelled")
    }
}
```

## Step 6 - Start a Purchase

Create a `PurchaseRequest`, convert it to an `Intent`, and launch the Payment Application.

```kotlin
val request = PurchaseRequest(
    currencyId = Constants.CURRENCY_ID_NUMBER_DEFAULT,
    totalAmount = 10000,
    saleId = "sale-1001",
    loyaltyApplications = emptyArray(),
    paymentMethod = "",
    cashBackAmount = 0,
    tipAmount = 0,
    maximumTipAmount = 0,
    maximumTipPercent = 100,
    allowSkipTip = SkipTipOptions.NO
)

request.setDisabledFeatures(arrayOf<PaymentFeatures>())

val intent = terminal.createIntentForTransaction(request)
if (intent != null) {
    transactionLauncher.launch(intent)
}
```

## Step 7 - Print Receipts

After a completed transaction, print the cardholder and merchant receipts required for the transaction type and payment method.

```kotlin
val printJob = terminal.startPrintJob(requireContext())

printJob.printTextLine(
    left = "Westpay",
    center = null,
    right = null,
    monospace = false,
    bold = true
)

printJob.printTextLine(
    left = "Approved",
    center = null,
    right = "100.00 SEK",
    monospace = true,
    bold = false
)

val status = printJob.finish()
Log.i("PAaS", "Printer status: $status")
```

## Step 8 - Notify Exit

Call `notifyExit` before closing your app. This lets the Payment Application return to its main activity.

```kotlin
val app = requireActivity().application as PaasApplication
app.terminal.notifyExit(requireContext())
requireActivity().finishAffinity()
```

## Integration Checklist

- Launch activity includes `se.westpay.paaslib.SIGNATURE`.
- `CarbonTerminal` is shared from the Android `Application` class.
- `register` succeeds before `initialise`.
- `initialise` response is handled before enabling payment actions.
- Transaction result launcher is registered before launching payment.
- Request amounts and currency values match Westpay expectations.
- Receipts are printed or stored according to merchant requirements.
- `notifyExit` is called before the PAaS app exits.

### PAaS 2 Library {#paas-2-library-frontend-content-docs-paas-paas2-library-md}

**Source:** `frontend/content/docs/paas/paas2-library.md`
**Description:** Reference overview for the PAaS 2 Android AAR library

```yaml
title: "PAaS 2 Library"
lastUpdated: "2026-05-14"
description: "Reference overview for the PAaS 2 Android AAR library"
type: "page"
```

## PAaS 2 Library

PAaS 2 is distributed as `paaslib_2.0.11.aar`. The primary class is `CarbonTerminal`, which implements the `PaymentTerminal` interface and exposes payment, printer, terminal status, and device-control functions.

```kotlin
import se.westpay.paaslib.service.CarbonTerminal

val terminal = CarbonTerminal()
```

## Main Packages

| Package | Purpose |
| --- | --- |
| `se.westpay.paaslib.service` | `CarbonTerminal`, `PaymentTerminal`, service parameters, and terminal operations. |
| `se.westpay.paaslib.initialisation` | `TerminalSettings`, initialisation response models, and status callbacks. |
| `se.westpay.paaslib.transaction` | Transaction requests, responses, payment data, errors, and transaction enums. |
| `se.westpay.paaslib.printer` | `PrintJob`, `PrinterStatus`, text and bitmap printing. |
| `se.westpay.paaslib.notification` | Notification data and notification callbacks. |
| `se.westpay.paaslib.androidplatform` | Navigation bar and system UI controls. |
| `se.westpay.paaslib.utility` | Utility values such as suspend time options. |

## Core Lifecycle Methods

| Method | Purpose |
| --- | --- |
| `register(context, response)` | Creates resources needed to communicate with the Payment Application service. |
| `initialise(settings, response, notification)` | Downloads terminal configuration, logs on to the host, and prepares the terminal for transactions. |
| `createIntentForTransaction(transaction)` | Converts a `TransactionRequest` into an Android `Intent` used to launch payment. |
| `createTransactionResponseFromIntent(intent)` | Converts the returned result `Intent` into a `TransactionResponse`. |
| `startPrintJob(context)` | Starts a printer job for text or bitmap receipt printing. |
| `notifyExit(context)` | Notifies the Payment Application before the PAaS app exits. |

## Register

```kotlin
fun register(
    context: Context?,
    response: RegisterResponseHandler? = null
): Boolean
```

Example:

```kotlin
val registered = terminal.register(
    requireContext(),
    object : RegisterResponseHandler {
        override fun onRegisterCompleted(success: Boolean) {
            Log.i("PAaS", "Connected to payment service: $success")
        }
    }
)
```

## Initialise

```kotlin
fun initialise(
    settings: TerminalSettings,
    response: InitialisationResponseHandler,
    notification: NotificationHandler?
): Boolean
```

`initialise` returns whether the request was accepted, not whether initialisation succeeded. The actual result is returned through the response callback.

```kotlin
val settings = TerminalSettings(
    terminalId = "80000001",
    authHosts = arrayOf("185.27.171.42:55144"),
    configHosts = arrayOf("185.27.171.42:55133"),
    language = "sv-SE",
    forceLogin = false
)

terminal.initialise(
    settings = settings,
    response = object : InitialisationResponseHandler {
        override fun onInitialisationCompleted(result: InitialisationResponse) {
            Log.i("PAaS", "Initialised: ${result.getTerminalStatus()}")
        }
    },
    notification = object : NotificationHandler {
        override fun onNotification(event: NotificationEvent, info: String) {
            Log.i("PAaS", "Event: $event $info")
        }
    }
)
```

## Transactions

```kotlin
fun createIntentForTransaction(transaction: TransactionRequest): Intent?
fun createTransactionResponseFromIntent(intent: Intent?): TransactionResponse
```

```kotlin
val purchase = PurchaseRequest(
    currencyId = Constants.CURRENCY_ID_NUMBER_DEFAULT,
    totalAmount = 10000,
    saleId = "sale-1001",
    loyaltyApplications = emptyArray(),
    paymentMethod = "",
    cashBackAmount = 0,
    tipAmount = 0,
    maximumTipAmount = 0,
    maximumTipPercent = 100,
    allowSkipTip = SkipTipOptions.NO
)

val intent = terminal.createIntentForTransaction(purchase)
transactionLauncher.launch(intent)
```

## Printer

```kotlin
fun startPrintJob(context: Context): PrintJob
```

```kotlin
val printJob = terminal.startPrintJob(requireContext())
printJob.printTextLine("Merchant receipt", null, null, monospace = false, bold = true)
val status = printJob.finish()
```

## Terminal and Device Operations

PAaS 2 also exposes operations for terminal state and Android terminal behaviour.

| Method | Purpose |
| --- | --- |
| `getTerminalStatus` | Retrieves terminal status after initialisation. |
| `getLastTransactionResult` | Retrieves the last transaction result. |
| `getPrinterStatus` | Reads printer status. |
| `enableNavigationBar` / `disableNavigationBar` | Controls Android navigation bar visibility/buttons. |
| `setSleepTime` / `getSleepTime` | Controls device sleep time. |
| `setSuspendTime` / `getSuspendTime` | Controls suspend behaviour. |
| `systemWakeUp` | Wakes the terminal system. |
| `validateMerchantPassword` | Validates merchant password when required. |
| `shutdown` | Requests terminal shutdown. |

## Exit

```kotlin
fun notifyExit(context: Context): Boolean
```

Call this before leaving the PAaS application.

```kotlin
terminal.notifyExit(requireContext())
requireActivity().finishAffinity()
```

### Transactions {#transactions-frontend-content-docs-paas-transactions-md}

**Source:** `frontend/content/docs/paas/transactions.md`
**Description:** PAaS transaction request, response, and receipt handling

```yaml
title: "Transactions"
lastUpdated: "2026-05-14"
description: "PAaS transaction request, response, and receipt handling"
type: "page"
```

## Transaction Flow

PAaS 2 transactions use Android Intents:

1. Your app creates a transaction request.
2. `CarbonTerminal.createIntentForTransaction` converts it to an `Intent`.
3. Your app launches the Payment Application with `ActivityResultLauncher`.
4. The Payment Application performs the secure payment flow.
5. Your app receives the result and calls `createTransactionResponseFromIntent`.
6. Your app handles approval, decline, receipts, and local order state.

## Register the Result Launcher

```kotlin
private lateinit var transactionLauncher: ActivityResultLauncher<Intent>

transactionLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val app = requireActivity().application as PaasApplication
        val response = app.terminal.createTransactionResponseFromIntent(result.data)
        handleTransactionResponse(response)
    } else {
        showError("Transaction cancelled")
    }
}
```

## Purchase Request

```kotlin
val request = PurchaseRequest(
    currencyId = Constants.CURRENCY_ID_NUMBER_DEFAULT,
    totalAmount = 10000,
    saleId = "sale-1001",
    loyaltyApplications = emptyArray(),
    paymentMethod = "",
    cashBackAmount = 0,
    tipAmount = 0,
    maximumTipAmount = 0,
    maximumTipPercent = 100,
    allowSkipTip = SkipTipOptions.NO
)

request.setDisabledFeatures(arrayOf<PaymentFeatures>())

val intent = terminal.createIntentForTransaction(request)
if (intent != null) {
    transactionLauncher.launch(intent)
}
```

## Refund Request

Use a refund request when returning funds to the cardholder or supported payment method. Include the original transaction reference when your flow requires it.

```kotlin
val request = RefundRequest(
    currencyId = Constants.CURRENCY_ID_NUMBER_DEFAULT,
    totalAmount = 4500,
    saleId = "refund-1001",
    loyaltyApplications = emptyArray(),
    paymentMethod = "",
    transactionReference = originalTransactionReference
)

val intent = terminal.createIntentForTransaction(request)
if (intent != null) {
    transactionLauncher.launch(intent)
}
```

## Transaction Response

The returned `TransactionResponse` contains outcome, transaction identity, receipts, payment details, and error/denial details.

```kotlin
private fun handleTransactionResponse(response: TransactionResponse) {
    when (response.getError()) {
        TransactionError.NONE -> {
            completeSale(
                transactionId = response.getTransactionId(),
                terminalId = response.getTerminalId(),
                amount = response.getTotalAmount()
            )
            printReceipts(response)
        }
        else -> {
            showError("Payment failed: ${response.getError()}")
        }
    }
}
```

## Receipt Handling

The exact receipt content depends on transaction type and payment method. At minimum, card-payment receipts should include:

- Reference number
- Verification and authorisation method
- Card name
- Whether the card was contactless or chip
- Denial reason when declined
- EMV data such as AID, TVR, and TSI

Alternative payment method receipts should include:

- Reference number
- Payment method

## Print Text Receipt

```kotlin
private fun printReceipts(response: TransactionResponse) {
    val printJob = terminal.startPrintJob(requireContext())

    printJob.printTextLine("Westpay", null, null, monospace = false, bold = true)
    printJob.printTextLine("Transaction", null, response.getTransactionId(), monospace = true, bold = false)
    printJob.printTextLine("Amount", null, response.getTotalAmount().toString(), monospace = true, bold = false)

    val status = printJob.finish()
    Log.i("PAaS", "Receipt print status: $status")
}
```

## Print Bitmap Receipt

```kotlin
fun printReceiptImage(context: Activity, image: Bitmap) {
    lifecycleScope.launch {
        val success = withContext(Dispatchers.Default) {
            val printJob = terminal.startPrintJob(context)
            val printed = printJob.printImage(image)
            val status = printJob.finish()
            printed && status == PrinterStatus.OK
        }

        if (!success) {
            showError("Unable to print receipt")
        }
    }
}
```

## Last Transaction Result

Use `getLastTransactionResult` when your app needs to recover the final transaction outcome after interruption or uncertainty.

```kotlin
terminal.getLastTransactionResult(
    object : TransactionResponseHandler {
        override fun onTransactionCompleted(result: TransactionResponse) {
            handleTransactionResponse(result)
        }
    }
)
```

### PAaS 1 Library {#paas-1-library-frontend-content-docs-paas-paas1-library-md}

**Source:** `frontend/content/docs/paas/paas1-library.md`
**Description:** Legacy PAaS Java library overview for existing integrations

```yaml
title: "PAaS 1 Library"
lastUpdated: "2026-05-14"
description: "Legacy PAaS Java library overview for existing integrations"
type: "page"
```

## PAaS 1 Library

PAaS 1 is the legacy Java PAaS library distributed as `posapplib-1.10.0.jar`. Existing integrations may still use it, but new integrations should use [PAaS 2 Library](paas2-library) unless Westpay advises otherwise.

## Main Types

| Type | Package | Purpose |
| --- | --- | --- |
| `CarbonTerminal` | `se.westpay.posapplib` | Main implementation of terminal operations. |
| `PaymentTerminal` | `se.westpay.posapplib` | Interface implemented by `CarbonTerminal`. |
| `TerminalSettings` | `se.westpay.posapplib` | Terminal ID, hosts, language, and force-login settings. |
| `TransactionRequest` | `se.westpay.posapplib` | Base transaction request. |
| `PurchaseRequest` / `RefundRequest` | `se.westpay.posapplib` | Transaction-specific request models. |
| `TransactionResponse` | `se.westpay.posapplib` | Transaction result, receipts, and payment details. |
| `TransactionResponseHandler` | `se.westpay.posapplib` | Callback for completed transactions. |
| `CardVerificationHandler` | `se.westpay.posapplib` | Callback for cardholder verification when required. |

## Lifecycle

1. Create a `CarbonTerminal`.
2. Build `TerminalSettings`.
3. Call `initialise`.
4. Wait for `InitialisationResponseHandler`.
5. Call `doTransaction` with a request and response handler.
6. Print or store the preformatted receipts from `TransactionResponse`.

## Initialise

```java
PaymentTerminal terminal = new CarbonTerminal();

TerminalSettings settings = new TerminalSettings();
settings.setTerminalId("80000001");
settings.setConfigurationHosts(new String[] { "185.27.171.42:55133" });
settings.setAuthorisationHosts(new String[] { "185.27.171.42:55144" });

boolean accepted = terminal.initialise(
    settings,
    response -> {
        TerminalStatus status = response.getTerminalStatus();
        log("Initialisation completed: " + status);
    },
    notification -> log("Notification: " + notification)
);
```

## Transaction

```java
PurchaseRequest request = new PurchaseRequest();
request.setCurrencyId(752);
request.setTotalAmount(10000);
request.setSaleId("sale-1001");

boolean accepted = terminal.doTransaction(
    request,
    response -> {
        if (response.getError() == TransactionError.NONE) {
            print(response.getMerchantReceipt());
            print(response.getCardholderReceipt());
        } else {
            showError(response.getError().toString());
        }
    },
    verification -> true
);
```

## Common Operations

| Method | Purpose |
| --- | --- |
| `doTransaction` | Starts a purchase/refund transaction. |
| `abortTransaction` | Requests that the current transaction is aborted. |
| `getLastTransactionResult` | Retrieves the last known transaction result. |
| `getTerminalStatus` | Reads terminal status. |
| `getPrinterStatus` | Reads printer state. |
| `enableNavigationBar` / `disableNavigationBar` | Controls Android navigation UI. |
| `checkForUpdates` | Checks whether updates are available. |
| `doMaintenance` | Starts supported maintenance flow. |

## Serial Communication Package

The legacy docs also include `se.westpay.libserial`. This package contains lower-level serial communication helpers such as `SerialCommunication`, `Com.BaudRates`, `Com.StopBits`, `Com.DataBits`, and `Com.Parity`. Most PAaS app integrations should stay at the `PaymentTerminal` abstraction unless a Westpay integration guide specifically requires serial-level access.

## Migration Note

PAaS 2 changes the transaction launch model from direct `doTransaction` callbacks to Android `Intent` launch/result handling. When migrating:

- Replace `doTransaction` with `createIntentForTransaction` plus `ActivityResultLauncher`.
- Replace legacy response handlers with `createTransactionResponseFromIntent`.
- Move to `se.westpay.paaslib.*` packages.
- Revisit receipt printing because PAaS 2 exposes `PrintJob` for text and bitmap printing.
