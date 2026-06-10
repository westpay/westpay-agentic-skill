# Westpay EPAS Client Library Reference

Use this when implementing ECL / EPAS Client Library integrations in .NET, Java, or Swift, including callbacks, connection/login, transactions, receipts/events, function references, models, enums, wrapper parity, operating parameters, downloads, and sample ECR classes.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- This file covers every public markdown file under `frontend/content/docs/ECL`.
- For raw EPAS XML protocol behavior, read `references/epas.md`.
- For large searches, grep this file for exact wrapper names, callback names, model names, enum values, or sample class names before loading broad sections.

## Table of contents

- [EPAS Client Library](#epas-client-library-frontend-content-docs-ecl-overview-md) - `frontend/content/docs/ECL/overview.md` - Guided integration journey for the Westpay EPAS Client Library in .NET, Java, and Swift
- [Client Callbacks](#client-callbacks-frontend-content-docs-ecl-client-callbacks-md) - `frontend/content/docs/ECL/client-callbacks.md` - Required and optional callback methods for EPAS Client Library integrations
- [Connection and Login](#connection-and-login-frontend-content-docs-ecl-connection-and-login-md) - `frontend/content/docs/ECL/connection-and-login.md` - How to connect an ECR to a Westpay terminal and log in with EPAS Client Library
- [Transactions](#transactions-frontend-content-docs-ecl-transactions-md) - `frontend/content/docs/ECL/transactions.md` - Purchase, refund, reversal, pre-amount, administrative operations, and diagnostics for EPAS Client Library
- [Receipts and Events](#receipts-and-events-frontend-content-docs-ecl-receipts-and-events-md) - `frontend/content/docs/ECL/receipts-and-events.md` - Receipt data, DCC handling, card identification, and terminal events in EPAS Client Library
- [Libraries](#libraries-frontend-content-docs-ecl-libraries-md) - `frontend/content/docs/ECL/libraries.md` - Language-specific guides for the .NET, Java, and Swift EPAS Client Library wrappers.
- [.NET Library](#net-library-frontend-content-docs-ecl-dotnet-md) - `frontend/content/docs/ECL/dotnet.md` - Westpay EPAS Client Library for .NET Framework applications
- [Java Library](#java-library-frontend-content-docs-ecl-java-index-md) - `frontend/content/docs/ECL/java/index.md` - Westpay EPAS Client Library for Java ECR applications
- [Swift Library](#swift-library-frontend-content-docs-ecl-swift-md) - `frontend/content/docs/ECL/swift.md` - Westpay EPAS Client Library for Swift, macOS, and iPadOS applications
- [Reference](#reference-frontend-content-docs-ecl-reference-md) - `frontend/content/docs/ECL/reference.md` - Reference material for EPAS Client Library types, wrappers, and sample applications.
- [API Reference](#api-reference-frontend-content-docs-ecl-api-reference-md) - `frontend/content/docs/ECL/api-reference.md` - Curated API reference for core methods, models, enums, and support types across the EPAS Client Library wrappers.
- [Wrapper Parity Matrix](#wrapper-parity-matrix-frontend-content-docs-ecl-wrapper-parity-matrix-md) - `frontend/content/docs/ECL/wrapper-parity-matrix.md` - Cross-wrapper matrix of EPAS Client Library features and helper APIs for .NET, Java, and Swift.
- [.NET Function Reference](#net-function-reference-frontend-content-docs-ecl-dotnet-function-reference-md) - `frontend/content/docs/ECL/dotnet-function-reference.md` - Method-level reference for the .NET EPAS Client Library wrapper.
- [Java Function Reference](#java-function-reference-frontend-content-docs-ecl-java-function-reference-md) - `frontend/content/docs/ECL/java-function-reference.md` - Method-level reference for the Java EPAS Client Library wrapper.
- [Swift Function Reference](#swift-function-reference-frontend-content-docs-ecl-swift-function-reference-md) - `frontend/content/docs/ECL/swift-function-reference.md` - Method-level reference for the Swift EPAS Client Library wrapper.
- [Enumerations](#enumerations-frontend-content-docs-ecl-enumerations-md) - `frontend/content/docs/ECL/enumerations.md` - Important EPAS Client Library enums for results, receipt interpretation, reader control, and terminal behaviour.
- [Request and Response Models](#request-and-response-models-frontend-content-docs-ecl-request-response-models-md) - `frontend/content/docs/ECL/request-response-models.md` - Lookup reference for the main EPAS Client Library request, response, and data models.
- [Callbacks and Notifications](#callbacks-and-notifications-frontend-content-docs-ecl-callbacks-and-notifications-md) - `frontend/content/docs/ECL/callbacks-and-notifications.md` - Reference overview of callback contracts and terminal notifications in the EPAS Client Library wrappers.
- [Operating Parameters](#operating-parameters-frontend-content-docs-ecl-operating-parameters-md) - `frontend/content/docs/ECL/operating-parameters.md` - Operational settings that influence transaction behaviour, logging, and runtime integration details.
- [Sample Apps](#sample-apps-frontend-content-docs-ecl-sampleecr-javadoc-md) - `frontend/content/docs/ECL/sampleECR-javadoc.md` - Partner-facing overview of the EPAS sample applications and where to obtain their source code.
- [Library Downloads](#library-downloads-frontend-content-docs-ecl-sample-app-downloads-md) - `frontend/content/docs/ECL/sample-app-downloads.md` - Partner-facing download entry point for complete ECL wrapper deliveries.
- [LLMs.txt](#llms-txt-frontend-content-docs-ecl-llms-md) - `frontend/content/docs/ECL/llms.md` - AI-agent oriented index for the ECL documentation set.
- [Sample ECR Core](#sample-ecr-core-frontend-content-docs-ecl-java-sampleecr-index-md) - `frontend/content/docs/ECL/java/sampleecr/index.md` - Core Java Sample ECR components, including the IAppView callback interface, SampleECRController implementation, MainView entry point, and Version utility.
- [IAppView](#iappview-frontend-content-docs-ecl-java-sampleecr-iappview-md) - `frontend/content/docs/ECL/java/sampleecr/IAppView.md` - Callback interface that the ECR application must implement to receive terminal events and handle interactive prompts.
- [SampleECRController](#sampleecrcontroller-frontend-content-docs-ecl-java-sampleecr-sampleecrcontroller-md) - `frontend/content/docs/ECL/java/sampleecr/SampleECRController.md` - Main controller class that implements IAppView and drives all terminal operations for the sampleECR application.
- [MainView](#mainview-frontend-content-docs-ecl-java-sampleecr-mainview-md) - `frontend/content/docs/ECL/java/sampleecr/MainView.md` - JavaFX application entry point for the sampleECR application.
- [Version](#version-frontend-content-docs-ecl-java-sampleecr-version-md) - `frontend/content/docs/ECL/java/sampleecr/Version.md` - Utility class that provides the sampleECR library version string.
- [Sample ECR Utilities](#sample-ecr-utilities-frontend-content-docs-ecl-java-sampleecr-utils-index-md) - `frontend/content/docs/ECL/java/sampleecr-utils/index.md` - Utility classes for dialogs, caching, logging, theming, and enum helpers used by the Java Sample ECR application.
- [Constants](#constants-frontend-content-docs-ecl-java-sampleecr-utils-constants-md) - `frontend/content/docs/ECL/java/sampleecr-utils/Constants.md` - Default configuration values and UI tooltip strings for the sampleECR application.
- [CustomDialog](#customdialog-frontend-content-docs-ecl-java-sampleecr-utils-customdialog-md) - `frontend/content/docs/ECL/java/sampleecr-utils/CustomDialog.md` - Modal alert dialog utility that blocks until the user responds with OK or Cancel.
- [CustomTextDialog](#customtextdialog-frontend-content-docs-ecl-java-sampleecr-utils-customtextdialog-md) - `frontend/content/docs/ECL/java/sampleecr-utils/CustomTextDialog.md` - Modal text-input dialog utility that blocks until the user enters a value and confirms.
- [EnumUtils](#enumutils-frontend-content-docs-ecl-java-sampleecr-utils-enumutils-md) - `frontend/content/docs/ECL/java/sampleecr-utils/EnumUtils.md` - Safe enum lookup helpers — getEnum and isValidEnum without throwing exceptions.
- [GenericCache](#genericcache-frontend-content-docs-ecl-java-sampleecr-utils-genericcache-md) - `frontend/content/docs/ECL/java/sampleecr-utils/GenericCache.md` - JSON file-based key-value cache used to persist application settings across sessions.
- [Logger](#logger-frontend-content-docs-ecl-java-sampleecr-utils-logger-md) - `frontend/content/docs/ECL/java/sampleecr-utils/Logger.md` - JavaFX log entry renderer that produces colour-coded TextFlow nodes for display in the ECR log panel.
- [ThemeManager](#thememanager-frontend-content-docs-ecl-java-sampleecr-utils-thememanager-md) - `frontend/content/docs/ECL/java/sampleecr-utils/ThemeManager.md` - Singleton class that manages application themes (light and dark mode) and provides theme-aware colour values.
- [Util](#util-frontend-content-docs-ecl-java-sampleecr-utils-util-md) - `frontend/content/docs/ECL/java/sampleecr-utils/Util.md` - Observable list providers for transaction types, languages, output formats, and alternative payment methods used in the sampleECR UI.

## Source documents

### EPAS Client Library {#epas-client-library-frontend-content-docs-ecl-overview-md}

**Source:** `frontend/content/docs/ECL/overview.md`
**Description:** Guided integration journey for the Westpay EPAS Client Library in .NET, Java, and Swift

```yaml
title: "EPAS Client Library"
lastUpdated: "2026-05-19"
description: "Guided integration journey for the Westpay EPAS Client Library in .NET, Java, and Swift"
type: "page"
```

## Overview

The EPAS Client Library is the recommended integration layer for ECR applications that communicate directly with Westpay payment terminals. It hides the raw EPAS XML protocol, manages terminal connectivity, sequences messages, exposes callbacks for cashier interaction, and returns typed transaction responses.

Without the library, an ECR must build and parse EPAS XML messages, keep track of protocol state, handle terminal customisations, and maintain the socket connection. With the library, the same purchase can be expressed as a normal API call:

### .NET

```csharp
ApiResult result = epas.Purchase(59.00m, out TransactionResponse response);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
    epas.purchase(new ApiDefinitions().new PurchaseTransactionAmounts(59.00));
```

### Swift

```swift
let response = try await client.purchase(59.00)
```

## Choose a Library

| Library | Package | Primary client | Notes |
| --- | --- | --- | --- |
| .NET | `Westpay.Epas` | `EpasClient` | .NET Framework 4.7.2 class library distributed as `EpasClientLibrary.dll`. |
| Java | `se.westpay.epas` | `EpasClient` | Java client library distributed as `library-1.4.5.jar`. |
| Swift | `EpasClient` | `EpasClient` | Swift Package Manager package for macOS and iPadOS. |

## Integration Journey

Follow this flow for .NET, Java, and Swift integrations:

1. Add the library to your ECR project.
2. Implement the client application callback interface.
3. Create one client instance for each terminal connection.
4. Connect to the terminal.
5. Log in with terminal environment details.
6. Start a transaction.
7. Handle callbacks, receipts, and the final transaction response.
8. Handle disconnections and reconnect by connecting and logging in again.

## Step 1 - Add the Library

Add the release artifact to your application and reference it from your ECR project.
Use the language tabs below to switch between `.NET`, `Java`, and `Swift`.

### .NET

```csharp
using Westpay.Epas;
```

Reference `EpasClientLibrary.dll` from your .NET Framework 4.7.2 project.

### Java

```java
import se.westpay.epas.connections.classes.EpasClient;
import se.westpay.epas.services.ApiDefinitions;
import se.westpay.epas.services.IClientApp;
import se.westpay.epas.utils.export.IPEndPoint;
```

Add `library-1.4.5.jar` to your application classpath.

### Swift

```swift
import EpasClient
```

Add the local or published Swift package to Xcode through Swift Package Manager.

## Step 2 - Implement the Client Callbacks

The client library calls your ECR when it needs to display cashier text, print receipts, collect cashier decisions, or report terminal state. Keep callback methods quick; long-running UI work should be marshalled onto your UI thread.
The example below shows the same integration shape in each wrapper.

### .NET

```csharp
public sealed class PosClientApp : IClientApp
{
    public void Display(string text)
    {
        cashierDisplay.Text = text.Replace("\n", Environment.NewLine);
    }

    public void PrintReceipt(ReceiptData receipt)
    {
        receiptStore.Add(receipt);
        printer.Print(receipt.GenerateSimpleReceipt(32));
    }

    public void PrintReport(string report)
    {
        printer.Print(report);
    }

    public bool VerifySignature(string displayText, out bool signatureOk)
    {
        Display(displayText);
        signatureOk = cashierPrompts.Confirm("Signature OK?");
        return true;
    }

    public void Log(LogLevel level, string text)
    {
        appLog.Write(level, text);
    }
}
```

### Java

```java
public final class PosClientApp implements IClientApp {
    @Override
    public void Display(String text) {
        cashierDisplay.setText(text.replace("\n", System.lineSeparator()));
    }

    @Override
    public void PrintReceipt(ReceiptData receipt) {
        receiptStore.add(receipt);
        printer.print(receipt.generateSimpleReceipt(32));
    }

    @Override
    public Pair<Boolean, Boolean> VerifySignature(String displayText) {
        Display(displayText);
        boolean accepted = cashierPrompts.confirm("Signature OK?");
        return new Pair<>(true, accepted);
    }

    @Override
    public void Log(ApiDefinitions.LogLevel level, String text) {
        appLog.write(level, text);
    }
}
```

### Swift

```swift
import EpasClient

@MainActor
final class PosClientApp: EpasClientDelegate {
    func display(text: String) {
        cashierDisplay.text = text
    }

    func printReceipt(receipt: ReceiptData) {
        receiptStore.append(receipt)
        printer.print(receipt.generateSimpleReceipt(width: 32))
    }

    func printReport(report: String) {
        printer.print(report)
    }

    func verifySignature(displayText: String) async -> BooleanCallbackResult? {
        display(text: displayText)
        return BooleanCallbackResult(handled: true, value: true)
    }

    func log(level: LogLevel, text: String) {
        appLog.write(level: level, text: text)
    }
}
```

## Step 3 - Create the Client

Create one client instance per terminal connection. If your ECR talks to several terminals at the same time, keep a separate `EpasClient` per terminal.

### .NET

```csharp
IClientApp clientApp = new PosClientApp();
EpasClient epas = new EpasClient(clientApp);

epas.LinkStatus = linkUp => appLog.Write(LogLevel.Status, $"Link up: {linkUp}");
epas.BusyStatus = busy => appLog.Write(LogLevel.Status, $"Terminal busy: {busy}");
epas.CardStatus = inserted => appLog.Write(LogLevel.Status, $"Card inserted: {inserted}");
```

### Java

```java
IClientApp clientApp = new PosClientApp();
EpasClient epas = new EpasClient(clientApp);

epas.complete();
```

Java status notifications are enabled through the `IClientApp` notification flags and delivered to methods such as `LinkStatusNotification`, `BusyStatusNotification`, `CardActionNotification`, and `CardAcceptedNotification`.

### Swift

```swift
let clientApp = PosClientApp()
let client = EpasClient(delegate: clientApp)
```

Swift status notifications are delivered through `EpasClientDelegate` methods such as `linkStatusChanged`, `busyStatusChanged`, `cardStatusChanged`, and `epasMessageReceived`.

## Step 4 - Connect to the Terminal

Network connection details identify the terminal IP and port. A successful connect only means the library established the low-level terminal link; you still need to log in before running transactions.

### .NET

```csharp
var connection = new TerminalNetworkConnection
{
    TerminalConnectionDetails = new IPEndPoint(IPAddress.Parse("192.168.10.25"), 6001),
    UseKeepAlive = true
};

ApiResult result = epas.ConnectNetwork(connection, forceReconnect: false);
if (result != ApiResult.OK)
{
    throw new InvalidOperationException($"Unable to connect: {result}");
}
```

### Java

```java
ApiDefinitions definitions = new ApiDefinitions();
ApiDefinitions.TerminalNetworkConnection connection =
    definitions.new TerminalNetworkConnection();

connection.TerminalConnectionDetails = new IPEndPoint("192.168.10.25", 6001);
connection.UseKeepAlive = true;

ApiDefinitions.ApiResult result = epas.connectNetwork(connection);
if (result != ApiDefinitions.ApiResult.OK) {
    throw new IllegalStateException("Unable to connect: " + result);
}
```

### Swift

```swift
let connection = TerminalNetworkConnection(
    terminalConnectionDetails: IPEndPoint("192.168.10.25", 6001),
    useKeepAlive: true
)

try await client.connect(connection)
```

## Step 5 - Log In

Login sends the terminal ID, operator, language, configuration host, and authorisation host to the terminal. The ECR normally logs in once after connecting; there is no need to log in for every transaction.

### .NET

```csharp
var environment = new TerminalEnvironment
{
    TerminalId = "80000082",
    OperatorId = "cashier_1",
    ISO639_1_LanguageCode = TerminalEnvironment.LangSwedish,
    ConfigurationServer = new IPEndPoint(IPAddress.Parse("185.27.171.42"), 55133),
    AuthorisationServer = new IPEndPoint(IPAddress.Parse("185.27.171.42"), 55144)
};

ApiResult result = epas.Login(environment, out LoginResponse login);
if (result == ApiResult.OK && login.LoggedIn)
{
    appLog.Write(LogLevel.Status, "Terminal is ready for transactions");
}
```

### Java

```java
ApiDefinitions.TerminalEnvironment environment =
    definitions.new TerminalEnvironment();

environment.TerminalId = "80000082";
environment.OperatorId = "cashier_1";
environment.SetLanguageCode("sv-SE");
environment.ConfigurationServer = new IPEndPoint("185.27.171.42", 55133);
environment.AuthorisationServer = new IPEndPoint("185.27.171.42", 55144);

Pair<ApiDefinitions.ApiResult, LoginResponse> loginResult = epas.login(environment);
if (loginResult.getKey() == ApiDefinitions.ApiResult.OK
    && loginResult.getValue().isLoggedIn()) {
    appLog.write(ApiDefinitions.LogLevel.Status, "Terminal is ready for transactions");
}
```

### Swift

```swift
let environment = TerminalEnvironment(
    terminalId: "80000082",
    workstationId: "pos_1",
    configurationServer: IPEndPoint("185.27.171.42", 55133),
    authorisationServer: IPEndPoint("185.27.171.42", 55144),
    operatorId: "cashier_1",
    iso639_1_LanguageCode: TerminalEnvironment.langSwedish
)

let login = try await client.login(environment)
guard login.loggedIn else {
    throw EpasClientError.invalidState("Terminal login was rejected.")
}
```

## Step 6 - Start a Transaction

Transaction methods return when the terminal has completed the flow, which can take time because the cardholder may need to present a card, enter PIN, or respond to prompts. Run transaction calls away from the UI thread unless your platform integration already uses asynchronous APIs.

### .NET

```csharp
TransactionResponse response;
ApiResult result = epas.Purchase(100.00m, out response);

if (result == ApiResult.OK)
{
    if (response.Approved)
    {
        completeSale(response.TransactionReference);
    }
    else
    {
        showDecline(response.ErrorCondition, response.AdditionalInformation);
    }
}
```

### Java

```java
ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00);
Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.purchase(amounts);

if (result.getKey() == ApiDefinitions.ApiResult.OK) {
    TransactionResponse response = result.getValue();
    if (response.isApproved()) {
        completeSale(response.getTransactionReference());
    } else {
        showDecline(response.toString());
    }
}
```

### Swift

```swift
let response = try await client.purchase(100.00)

if response.approved {
    completeSale(response.transactionReference)
} else {
    showDecline(response.errorCondition, response.additionalInformation)
}
```

## Step 7 - Print Receipts and Store the Result

The terminal supplies receipt data through the receipt callback. Store the receipt data even if you print immediately; it is useful for audit, receipt retry, and transaction reporting.

### .NET

```csharp
public void PrintReceipt(ReceiptData receipt)
{
    receiptRepository.Save(receipt);
    string text = receipt.GenerateSimpleReceipt(32);
    receiptPrinter.Print(text);
}
```

### Java

```java
@Override
public void PrintReceipt(ReceiptData receipt) {
    receiptRepository.save(receipt);
    String text = receipt.generateSimpleReceipt(32);
    receiptPrinter.print(text);
}
```

### Swift

```swift
func printReceipt(receipt: ReceiptData) {
    receiptRepository.save(receipt)
    let text = receipt.generateSimpleReceipt(width: 32)
    receiptPrinter.print(text)
}
```

## Step 8 - Handle Disconnects and Aborts

The library does not automatically reconnect. If the link drops, the terminal aborts any active transaction and logs out. Reconnect by calling the connection method again, then log in again.

### .NET

```csharp
epas.LinkStatus = linkUp =>
{
    if (!linkUp)
    {
        appLog.Write(LogLevel.Error, "Terminal disconnected");
        reconnectWorkflow.Schedule();
    }
};

ApiResult abortResult = epas.RequestTransactionAbort();
```

### Java

```java
@Override
public void LinkStatusNotification(boolean linkUp) {
    if (!linkUp) {
        appLog.write(ApiDefinitions.LogLevel.Error, "Terminal disconnected");
        reconnectWorkflow.schedule();
    }
}

ApiDefinitions.ApiResult abortResult = epas.requestTransactionAbort();
```

### Swift

```swift
func linkStatusChanged(isConnected: Bool) {
    if !isConnected {
        appLog.write(level: .error, text: "Terminal disconnected")
        reconnectWorkflow.schedule()
    }
}

try await client.abort()
```

## Next Steps

- Use [.NET Library](dotnet) for .NET-specific APIs, callbacks, and transaction examples.
- Use [Java Library](java) for Java-specific packages, callback signatures, and transaction examples.
- Use [Swift Library](swift) for Swift Package Manager setup, async APIs, and Apple platform examples.
- Use [Transactions](transactions) for purchase, refund, reversal, pre-amount, administrative operations, and diagnostic APIs.
- Use [Receipts and Events](receipts-and-events) for receipt data, DCC, card identification, and terminal notifications.

### Client Callbacks {#client-callbacks-frontend-content-docs-ecl-client-callbacks-md}

**Source:** `frontend/content/docs/ECL/client-callbacks.md`
**Description:** Required and optional callback methods for EPAS Client Library integrations

```yaml
title: "Client Callbacks"
lastUpdated: "2026-05-19"
description: "Required and optional callback methods for EPAS Client Library integrations"
type: "page"
```

## Callback Model

The EPAS Client Library is callback-driven. Your ECR calls the library to connect, log in, and start transactions. The library calls your ECR when it needs a cashier prompt, receipt handling, logging, or a terminal status update.

Callbacks should return quickly. If a callback needs UI interaction, marshal to your UI framework and return the result as soon as it is available.

In Swift, callbacks are exposed through `EpasClientDelegate` and can use `async` return values for cashier decisions such as [`BooleanCallbackResult`](request-response-models#swift-callback-result-wrappers), [`TextCallbackResult`](request-response-models#swift-callback-result-wrappers), and [`DecimalCallbackResult`](request-response-models#swift-callback-result-wrappers).

## Required Operational Callbacks

Start by implementing these baseline callbacks:

| Callback | Purpose |
| --- | --- |
| `Display` | Show cashier-facing terminal messages. |
| `PrintReceipt` | Handle merchant and cardholder receipts delivered as [`ReceiptData`](request-response-models#receiptdata). |
| `PrintReport` | Handle textual terminal reports. |
| `Log` | Store or display library log entries, typically using [`OperatingParameters`](operating-parameters) and local diagnostics settings together. |
| `ParameterDownloadAvailable` | Allow or defer terminal parameter download. |

The summary above is for fast scanning. The sections below show the callback shape and concrete implementation examples.

### Baseline Callback Signatures

#### Display

- `.NET`: `void Display(string text)`
- `Java`: `void Display(String text)`
- `Swift`: `func display(text: String)`

#### PrintReceipt

- `.NET`: `void PrintReceipt(ReceiptData receipt)`
- `Java`: `void PrintReceipt(ReceiptData receipt)`
- `Swift`: `func printReceipt(receipt: ReceiptData)`

#### PrintReport

- `.NET`: `void PrintReport(string report)`
- `Java`: `void PrintReport(String report)`
- `Swift`: `func printReport(report: String)`

#### Log

- `.NET`: `void Log(LogLevel level, string text)`
- `Java`: `void Log(ApiDefinitions.LogLevel level, String text)`
- `Swift`: `func log(level: LogLevel, text: String)`

#### ParameterDownloadAvailable

- `.NET`: `void ParameterDownloadAvailable(string text, out bool permit)`
- `Java`: `boolean ParameterDownloadAvailable(String text)`
- `Swift`: `func parameterDownloadAvailable(displayText: String) async -> Bool`

## Cashier Decision Callbacks

These callbacks are triggered only when the terminal flow needs operator input.

#### Signature Verification

Ask the cashier whether the cardholder signature is accepted.

- `.NET`: `bool VerifySignature(string text, out bool ok)`
- `Java`: `Pair<Boolean, Boolean> VerifySignature(String text)`
- `Swift`: `func verifySignature(displayText: String) async -> BooleanCallbackResult?`

#### Force Fallback

Confirm magnetic-stripe fallback when chip handling requires cashier consent. Related outcome handling is typically driven by [`ErrorConditions` / `ErrorCondition`](enumerations#errorconditions-or-errorcondition).

- `.NET`: `bool ForceFallback(string text, out bool useFallback)`
- `Java`: `wrapper-version dependent`
- `Swift`: `func forceFallback(displayText: String) async -> BooleanCallbackResult?`

#### Voice Referral

Collect a voice referral approval code.

- `.NET`: `bool HandleVoiceReferral(string text, out string code)`
- `Java`: `Pair<Boolean, String> HandleVoiceReferral(String text)`
- `Swift`: `func handleVoiceReferral(displayText: String) async -> TextCallbackResult?`

#### Payment Code

Collect a payment code for cards that require one.

- `.NET`: `bool PaymentCodeRequired(string text, out string code)`
- `Java`: `Pair<Boolean, String> PaymentCodeRequired(String text)`
- `Swift`: `func paymentCodeRequired(displayText: String) async -> TextCallbackResult?`

#### VAT Amount

Collect VAT or sales tax amount when required.

- `.NET`: `bool VatAmountRequired(string text, out decimal amount)`
- `Java`: `Pair<Boolean, Double> VatAmountRequired(String text)`
- `Swift`: `func vatAmountRequired(displayText: String) async -> DecimalCallbackResult?`

#### Loyalty Card

Decide how to handle a loyalty card.

- `.NET`: `bool LoyaltyCardPresented(string card, out bool useForPayment)`
- `Java`: `Pair<Boolean, Boolean> LoyaltyCardPresented(String card)`
- `Swift`: `func loyaltyCardPresented(cardNumber: String) async -> BooleanCallbackResult?`

#### DCC Refund Check

Confirm whether DCC was used on the original purchase.

- `.NET`: `bool CheckDccOnOriginalTransaction(string text, out bool used)`
- `Java`: `Pair<Boolean, Boolean> CheckDccOnOriginalTransaction(String text)`
- `Swift`: `func checkDccOnOriginalTransaction(displayText: String) async -> BooleanCallbackResult?`

## Display Callback

The display callback contains text intended for the cashier. It may differ from the terminal's cardholder display text and may include line breaks.
Use the tabs below to compare the same callback implementation across wrappers.

### .NET

```csharp
public void Display(string text)
{
    cashierDisplay.Text = text.Replace("\n", Environment.NewLine);
}
```

### Java

```java
@Override
public void Display(String text) {
    cashierDisplay.setText(text.replace("\n", System.lineSeparator()));
}
```

### Swift

```swift
func display(text: String) {
    cashierDisplay.text = text
}
```

## Receipt Callback

The terminal can call `PrintReceipt` more than once during a transaction, normally once for the merchant receipt and once for the cardholder receipt. Store the [`ReceiptData`](request-response-models#receiptdata) even if printing immediately.
Use the tabs below to compare the same receipt handling pattern across wrappers.

### .NET

```csharp
public void PrintReceipt(ReceiptData receipt)
{
    receiptRepository.Save(receipt);
    receiptPrinter.Print(receipt.GenerateSimpleReceipt(32));
}
```

### Java

```java
@Override
public void PrintReceipt(ReceiptData receipt) {
    receiptRepository.save(receipt);
    receiptPrinter.print(receipt.generateSimpleReceipt(32));
}
```

### Swift

```swift
func printReceipt(receipt: ReceiptData) {
    receiptRepository.save(receipt)
    receiptPrinter.print(receipt.generateSimpleReceipt(width: 32))
}
```

## Cashier Decision Callbacks

For callbacks that return a decision, the return value tells the library whether the transaction should continue. The output value, `Pair`, or Swift callback result carries the cashier answer.

### Signature Verification - .NET

```csharp
public bool VerifySignature(string displayText, out bool signatureOk)
{
    Display(displayText);
    signatureOk = cashierPrompts.Confirm("Signature OK?");
    return true;
}
```

### Signature Verification - Java

```java
@Override
public Pair<Boolean, Boolean> VerifySignature(String displayText) {
    Display(displayText);
    boolean signatureOk = cashierPrompts.confirm("Signature OK?");
    return new Pair<>(true, signatureOk);
}
```

### Signature Verification - Swift

```swift
func verifySignature(displayText: String) async -> BooleanCallbackResult? {
    display(text: displayText)
    let accepted = await cashierPrompts.confirm("Signature OK?")
    return BooleanCallbackResult(handled: true, value: accepted)
}
```

## Optional Status Notifications

Status notifications help your ECR update UI state and recover from terminal events.

| Notification | Meaning |
| --- | --- |
| Link status | The connection between ECR and terminal changed. |
| Busy status | The terminal is performing a long-running operation. |
| Card action | A card was inserted or removed. |
| Card accepted | The terminal accepted a card and supplies masked card details through [`CardAcceptedEventArgs`](request-response-models#cardacceptedeventargs). |
| Raw message | A raw EPAS message was received. Use only when you need protocol-level diagnostics. |

Use the tabs below to compare the notification hookup in each wrapper.

### .NET

```csharp
epas.LinkStatus = linkUp =>
{
    if (!linkUp)
    {
        reconnectWorkflow.Schedule();
    }
};

epas.BusyStatus = busy => ui.SetTerminalBusy(busy);
epas.CardStatus = inserted => ui.SetCardInserted(inserted);
epas.CardAccepted = args => audit.RecordCard(args);
```

### Java

```java
@Override
public boolean IsBusyStatusNotificationEnabled() {
    return true;
}

@Override
public boolean IsCardActionNotificationEnabled() {
    return true;
}

@Override
public void BusyStatusNotification(boolean state) {
    ui.setTerminalBusy(state);
}

@Override
public void CardActionNotification(boolean cardInserted) {
    ui.setCardInserted(cardInserted);
}
```

### Swift

```swift
func linkStatusChanged(isConnected: Bool) {
    ui.setTerminalConnected(isConnected)
}

func busyStatusChanged(isBusy: Bool) {
    ui.setTerminalBusy(isBusy)
}

func cardStatusChanged(isInserted: Bool) {
    ui.setCardInserted(isInserted)
}

func epasMessageReceived(message: String) {
    diagnosticsStore.append(message)
}
```

## Logging

The library also stores terminal trace information or exposes it through callbacks. The `Log` callback is useful because it lets your ECR correlate terminal activity with cashier actions and transaction IDs.
Use the tabs below for wrapper-specific logging examples.

### .NET

```csharp
public void Log(LogLevel level, string text)
{
    ecrLogger.Write(level.ToString(), text);
}
```

### Java

```java
@Override
public void Log(ApiDefinitions.LogLevel level, String text) {
    ecrLogger.write(level.name(), text);
}
```

### Swift

```swift
func log(level: LogLevel, text: String) {
    ecrLogger.write(level: level, text: text)
}
```

### Connection and Login {#connection-and-login-frontend-content-docs-ecl-connection-and-login-md}

**Source:** `frontend/content/docs/ECL/connection-and-login.md`
**Description:** How to connect an ECR to a Westpay terminal and log in with EPAS Client Library

```yaml
title: "Connection and Login"
lastUpdated: "2026-05-19"
description: "How to connect an ECR to a Westpay terminal and log in with EPAS Client Library"
type: "page"
```

## Connection Lifecycle

The ECR must connect to the terminal and then log in before starting transactions.

1. Create the EPAS client.
2. Configure library options or parameters.
3. Connect to the terminal network endpoint.
4. Send login details with terminal ID, workstation ID, operator, language, configuration host, and authorisation host.
5. Start transactions.

If the terminal disconnects, it aborts any active transaction and logs out. Reconnect by repeating the connect and login steps.

## Network Connection

Use the tabs below to compare the same connection step across `.NET`, `Java`, and `Swift`.

### .NET

```csharp
var connection = new TerminalNetworkConnection
{
    TerminalConnectionDetails = new IPEndPoint(IPAddress.Parse("192.168.10.25"), 6001),
    UseKeepAlive = true
};

ApiResult result = epas.ConnectNetwork(connection, forceReconnect: false);
```

### Java

```java
ApiDefinitions definitions = new ApiDefinitions();
ApiDefinitions.TerminalNetworkConnection connection =
    definitions.new TerminalNetworkConnection();

connection.TerminalConnectionDetails = new IPEndPoint("192.168.10.25", 6001);
connection.UseKeepAlive = true;

ApiDefinitions.ApiResult result = epas.connectNetwork(connection, false);
```

### Swift

```swift
let connection = TerminalNetworkConnection(
    terminalConnectionDetails: IPEndPoint("192.168.10.25", 6001),
    useKeepAlive: true
)

try await client.connect(connection)
```

The Swift implementation throws on connection failure instead of returning an `ApiResult`. Use `do`/`catch` around `connect`.

## Login

The ECR normally logs in once after connecting. Log in again after a disconnect or when changing terminal options such as terminal ID, workstation ID, or host settings.

### .NET

```csharp
var environment = new TerminalEnvironment
{
    TerminalId = "80000082",
    StoreId = "store_1",
    WorkstationId = "pos_1",
    OperatorId = "cashier_1",
    ISO639_1_LanguageCode = TerminalEnvironment.LangSwedish,
    ConfigurationServer = new IPEndPoint(IPAddress.Parse("185.27.171.42"), 55133),
    AuthorisationServer = new IPEndPoint(IPAddress.Parse("185.27.171.42"), 55144)
};

ApiResult result = epas.Login(environment, out LoginResponse response);
if (result == ApiResult.OK && response.LoggedIn)
{
    ui.ShowReady();
}
```

### Java

```java
ApiDefinitions.TerminalEnvironment environment =
    definitions.new TerminalEnvironment();

environment.TerminalId = "80000082";
environment.StoreId = "store_1";
environment.WorkstationId = "pos_1";
environment.OperatorId = "cashier_1";
environment.SetLanguageCode("sv-SE");
environment.ConfigurationServer = new IPEndPoint("185.27.171.42", 55133);
environment.AuthorisationServer = new IPEndPoint("185.27.171.42", 55144);

Pair<ApiDefinitions.ApiResult, LoginResponse> result = epas.login(environment);
if (result.getKey() == ApiDefinitions.ApiResult.OK && result.getValue().isLoggedIn()) {
    ui.showReady();
}
```

### Swift

```swift
let environment = TerminalEnvironment(
    terminalId: "80000082",
    storeId: "store_1",
    workstationId: "pos_1",
    configurationServer: IPEndPoint("185.27.171.42", 55133),
    authorisationServer: IPEndPoint("185.27.171.42", 55144),
    operatorId: "cashier_1",
    iso639_1_LanguageCode: TerminalEnvironment.langSwedish
)

let response = try await client.login(environment)
if response.loggedIn {
    ui.showReady()
}
```

## Logout and Disconnect

Logout is rarely required during normal operation. Use it when the ECR intentionally changes login context. `Disconnect` closes the terminal link.

### .NET

```csharp
ApiResult logoutResult = epas.Logout(out LogoutResponse logout);
ApiResult disconnectResult = epas.Disconnect();
```

### Java

```java
Pair<ApiDefinitions.ApiResult, LogoutResponse> logoutResult = epas.logout();
ApiDefinitions.ApiResult disconnectResult = epas.disconnect();
```

### Swift

```swift
let logout = try await client.logout()
let disconnectResult = await client.disconnect()
```

## Status and Reconnection

Status APIs are useful for UI state and recovery workflows.

### .NET

```csharp
epas.LinkStatus = linkUp =>
{
    if (!linkUp)
    {
        ui.ShowTerminalDisconnected();
        reconnectWorkflow.Schedule();
    }
};
```

### Java

```java
@Override
public void LinkStatusNotification(boolean linkUp) {
    if (!linkUp) {
        ui.showTerminalDisconnected();
        reconnectWorkflow.schedule();
    }
}
```

### Swift

```swift
let status = await client.status()

func linkStatusChanged(isConnected: Bool) {
    if !isConnected {
        ui.showTerminalDisconnected()
        reconnectWorkflow.schedule()
    }
}
```

`ClientStatus` in Swift exposes `isConnected`, `isLoggedIn`, `isBusy`, `isCardInserted`, and `terminalId`.

### Transactions {#transactions-frontend-content-docs-ecl-transactions-md}

**Source:** `frontend/content/docs/ECL/transactions.md`
**Description:** Purchase, refund, reversal, pre-amount, administrative operations, and diagnostics for EPAS Client Library

```yaml
title: "Transactions"
lastUpdated: "2026-05-19"
description: "Purchase, refund, reversal, pre-amount, administrative operations, and diagnostics for EPAS Client Library"
type: "page"
```

## Transaction Model

The EPAS Client Library transaction APIs are terminal-roundtrip operations. A call such as `Purchase`, `purchase`, or `purchase(_:)` returns only when the terminal has completed the flow.

- In .NET and Java, do not run transaction calls on the UI thread.
- In Swift, use `async` APIs from a task and keep UI updates inside delegate callbacks or on the main actor.

[`ApiResult.OK`](enumerations#apiresult) means the request was sent and the response was parsed. It does not mean the payment was approved. Always inspect [`TransactionResponse`](request-response-models#transactionresponse).

## Purchase

Use the tabs below to compare the same transaction flow across `.NET`, `Java`, and `Swift`.

### .NET

```csharp
TransactionResponse response;
ApiResult result = epas.Purchase(100.00m, out response);

if (result == ApiResult.OK)
{
    HandleTransactionResponse(response);
}
```

### Java

```java
ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00);

Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.purchase(amounts);
if (result.getKey() == ApiDefinitions.ApiResult.OK) {
    handleTransactionResponse(result.getValue());
}
```

### Swift

```swift
let response = try await client.purchase(100.00)
handleTransactionResponse(response)
```

## Alternative Payment Method Purchase

The ECR can request a named alternative payment method for a purchase. If the terminal does not support the requested method, the transaction is aborted.

### .NET

```csharp
TransactionResponse response;
ApiResult result = epas.Purchase(100.00m, "Swish", out response);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
    epas.purchase(100.00, "Swish");
```

### Swift

```swift
let request = PurchaseRequest(
    amount: 100.00,
    paymentMethod: "Swish"
)

let response = try await client.purchase(request)
```

## Purchase with Cashback

### .NET

```csharp
var amounts = new PurchaseTransactionAmounts(
    purchaseAmount: 100.00m,
    cashbackAmount: 20.00m);

ApiResult result = epas.Purchase(amounts, out TransactionResponse response);
```

### Java

```java
ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00, 20.00);

Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.purchase(amounts);
```

### Swift

```swift
let amounts = PurchaseTransactionAmounts(100.00, cashbackAmount: 20.00)
let response = try await client.purchase(amounts)
```

## Purchase with Full Request Data

Use the full [`PurchaseRequest`](request-response-models#purchaserequest) object when the ECR needs to specify terminal ID override, cashback, alternative payment method, or MCC.

### .NET

```csharp
var request = new PurchaseRequest
{
    Amount = 100.00m,
    CashbackAmount = 20.00m,
    PaymentMethod = null,
    TerminalId = null,
    MerchantCategoryCode = 5411
};

ApiResult result = epas.Purchase(request, out TransactionResponse response);
```

### Java

```java
PurchaseRequest request = new PurchaseRequest();
request.Amount = 100.00;
request.CashbackAmount = 20.00;
request.PaymentMethod = null;
request.TerminalId = null;
request.MerchantCategoryCode = 5411;

Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.purchase(request);
```

### Swift

```swift
let request = PurchaseRequest(
    amount: 100.00,
    cashbackAmount: 20.00,
    paymentMethod: nil,
    terminalId: nil,
    merchantCategoryCode: 5411
)

let response = try await client.purchase(request)
```

## Pre-Amount Purchase

Use pre-amount purchase when the customer may present a card before the final amount is known. Start the transaction first, then send [`PurchaseTransactionAmounts`](request-response-models#purchasetransactionamounts) later.

### .NET

```csharp
Task.Run(() =>
{
    ApiResult result = epas.PurchaseBeforeAmount(out TransactionResponse response);
    HandleTransactionResponse(response);
});

var amounts = new PurchaseTransactionAmounts(100.00m, 0.00m);
ApiResult sendResult = epas.SendPurchaseAmounts(amounts);
```

### Java

```java
CompletableFuture.runAsync(() -> {
    Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
        epas.purchaseBeforeAmount();
    handleTransactionResponse(result.getValue());
});

ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00, 0.00);

ApiDefinitions.ApiResult sendResult = epas.sendPurchaseAmounts(amounts);
```

### Swift

```swift
Task {
    let response = try await client.purchaseBeforeAmount()
    handleTransactionResponse(response)
}

let amounts = PurchaseTransactionAmounts(100.00, cashbackAmount: 0.00)
let sendResult = try await client.sendPurchaseAmounts(amounts)
```

## Refund

Refunds for card payments use the refund amount. Alternative payment method refunds must use the same payment method as the original purchase and normally include the original reference through [`RefundRequest`](request-response-models#refundrequest) or the equivalent wrapper call.

### .NET

```csharp
ApiResult result = epas.Refund(45.00m, out TransactionResponse response);
```

```csharp
var original = new AltMethodTransaction(AltMethod.Swish)
{
    TransactionAmount = 45.00m,
    TransactionReference = originalReference
};

ApiResult result = epas.Refund(original, out TransactionResponse response);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.refund(45.00);
```

```java
RefundRequest request = new RefundRequest();
request.Amount = 45.00;
request.PaymentMethod = "Swish";
request.Reference = originalReference;

Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.refund(request);
```

### Swift

```swift
let response = try await client.refund(45.00)
```

```swift
let request = RefundRequest(
    amount: 45.00,
    paymentMethod: "Swish",
    reference: originalReference
)

let response = try await client.refund(request)
```

## Reversal

A reversal cancels the most recent approved transaction when the terminal or acquirer still allows it.

### .NET

```csharp
ApiResult result = epas.ReverseLastTransaction(
    transactionReference,
    out TransactionResponse response);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
    epas.reversal(transactionReference);
```

### Swift

```swift
let response = try await client.reverseLastTransaction(transactionReference)
```

## Cash Advance

### .NET

```csharp
ApiResult result = epas.CashAdvance(200.00m, out TransactionResponse response);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
    epas.cashAdvance(200.00);
```

### Swift

```swift
let response = try await client.cashAdvance(200.00)
```

## Last Transaction

Use last transaction when the ECR needs the latest terminal transaction outcome after recovery, reconciliation, or support workflows. The result is returned as [`LastTransactionResponse`](request-response-models#lasttransactionresponse).

### .NET

```csharp
ApiResult result = epas.GetLastTransaction("80000082", out LastTransactionResponse response);
if (result == ApiResult.OK && response.mTransaction != null)
{
    Console.WriteLine(response.mTransaction.mReference);
}
```

### Java

```java
Pair<ApiDefinitions.ApiResult, LastTransactionResponse> result =
    epas.getLastTransaction("80000082");

if (result.getKey() == ApiDefinitions.ApiResult.OK &&
    result.getValue().mTransaction != null) {
    System.out.println(result.getValue().mTransaction.mReference);
}
```

### Swift

```swift
let response = try await client.getLastTransaction("80000082")
if let transaction = response.transaction {
    print(transaction.reference)
}
```

## Enable or Disable Card Readers

Enable or disable payment or refund acceptance when the ECR needs to control terminal entry points outside an active transaction. Reader mode is controlled through [`EnableCardReaderOptions`](request-response-models#enablecardreaderoptions) and [`ServiceEnableType`](enumerations#serviceenabletype).

### .NET

```csharp
var options = new EnableCardReaderOptions
{
    NotifyOnCancel = true,
    TransactionType = ServiceEnableType.Payment
};

ApiResult enableResult = epas.EnableCardReaders(true, options, out EnableReadersResponse enableResponse);
ApiResult disableResult = epas.EnableCardReaders(false, options, out EnableReadersResponse disableResponse);
```

### Java

```java
ApiDefinitions.EnableCardReaderOptions options = definitions.new EnableCardReaderOptions();
options.NotifyOnCancel = true;
options.TransactionType = ApiDefinitions.ServiceEnableType.Payment;

Pair<ApiDefinitions.ApiResult, EnableReadersResponse> enableResult =
    epas.enableCardReaders(true, options);

Pair<ApiDefinitions.ApiResult, EnableReadersResponse> disableResult =
    epas.enableCardReaders(false, options);
```

### Swift

```swift
let enableResponse = try await client.enableCardReaders(
    true,
    EnableCardReaderOptions(
        notifyOnCancel: true,
        transactionType: .payment
    )
)

let disableResponse = try await client.enableCardReaders(false)
```

## Administrative Operations

Administrative operations are terminal management flows rather than payment transactions. The requested operation is represented by [`AdminOperation`](enumerations#adminoperation), and the result is returned as [`AdminResponse`](request-response-models#adminresponse).

### .NET

```csharp
ApiResult hostLogin = epas.RequestAdministrativeOperation(AdminOperation.HostLogin, out AdminResponse hostLoginResponse);
ApiResult printConfiguration = epas.RequestAdministrativeOperation(AdminOperation.PrintConfiguration, out AdminResponse printConfigResponse);
ApiResult updateParameters = epas.RequestAdministrativeOperation(AdminOperation.UpdateParameters, out AdminResponse updateResponse);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, AdminResponse> hostLogin =
    epas.requestAdministrativeOperation(ApiDefinitions.AdminOperation.HostLogin);

Pair<ApiDefinitions.ApiResult, AdminResponse> printConfiguration =
    epas.requestAdministrativeOperation(ApiDefinitions.AdminOperation.PrintConfiguration);

Pair<ApiDefinitions.ApiResult, AdminResponse> updateParameters =
    epas.requestAdministrativeOperation(ApiDefinitions.AdminOperation.UpdateParameters);
```

### Swift

```swift
let hostLogin = try await client.requestAdministrativeOperation(.hostLogin)
let printConfiguration = try await client.requestAdministrativeOperation(.printConfiguration)
let updateParameters = try await client.requestAdministrativeOperation(.updateParameters)
```

## Raw XML Diagnostics

Use raw XML only for diagnostics, parity verification, or protocol-level troubleshooting.

### .NET

```csharp
string xml = @"<?xml version=""1.0"" encoding=""utf-8""?>
<SaleToPOIRequest>
  ...
</SaleToPOIRequest>";

ApiResult result = epas.SendRawXml(xml);
```

### Java

```java
String xml = """
<?xml version="1.0" encoding="utf-8"?>
<SaleToPOIRequest>
  ...
</SaleToPOIRequest>
""";

ApiDefinitions.ApiResult result = epas.sendRawXml(xml);
```

```java
Pair<ApiDefinitions.ApiResult, String> result = epas.sendRawXmlWithResult(xml);
```

### Swift

```swift
let xml = """
<?xml version="1.0" encoding="utf-8"?>
<SaleToPOIRequest>
  ...
</SaleToPOIRequest>
"""

let result = try await client.sendRawXml(xml)
```

## Customer Inquiry

Use customer inquiry when the terminal needs the cardholder or cashier to answer a non-payment prompt during the flow. The result is returned as `CustomerInquiryResponse`.

### .NET

```csharp
var request = new CustomerInquiryRequest
{
    HeaderText = "Age check",
    InstructionMessage = "Are you over 18?"
};

ApiResult result = epas.SendCustomerInquiry(request, out CustomerInquiryResponse response);
```

### Java

```java
CustomerInquiryRequest request = new CustomerInquiryRequest();
request.HeaderText = "Age check";
request.InstructionMessage = "Are you over 18?";

Pair<ApiDefinitions.ApiResult, CustomerInquiryResponse> result =
    epas.sendCustomerInquiry(request);
```

### Swift

```swift
let request: CustomerInquiryRequest = buildCustomerInquiryRequest()
let response = try await client.sendCustomerInquiry(request)
```

## Abort Customer Inquiry

Abort customer inquiry when the inquiry prompt should be withdrawn before the terminal has completed it.

### .NET

```csharp
ApiResult result = epas.AbortCustomerInquiry();
```

### Java

```java
ApiDefinitions.ApiResult result = epas.abortCustomerInquiry();
```

### Swift

```swift
try await client.abortCustomerInquiry()
```

## Terminal-Side Print Request

Use a print request when the ECR needs the terminal printer to print arbitrary text or structured print data outside the normal receipt callback flow.

### .NET

```csharp
var request = new PrintRequest(data, PrintResponseMode.PrintEnd, printOutputFormat);
ApiResult result = epas.Print(request, out PrintResponse response);
```

### Java

```java
Pair<ApiDefinitions.ApiResult, PrintResponse> result =
    epas.requestPrint(data, outputFormat);
```

### Swift

```swift
let request: PrintRequest = buildPrintRequest()
let response = try await client.requestPrint(request)
```

## Abort

Abort requests are best-effort. The terminal may already be at a stage where abort is impossible, so the ECR must still process the final response, receipts, and callbacks.

### .NET

```csharp
ApiResult result = epas.RequestTransactionAbort();
```

### Java

```java
ApiDefinitions.ApiResult result = epas.requestTransactionAbort();
```

### Swift

```swift
try await client.abort()
```

## Transaction Response

| Field | Meaning |
| --- | --- |
| Approved | Whether the payment was approved. |
| Transaction reference | Reference used for reporting, receipt matching, and reversals. |
| Final amount | Approved final amount, including applicable tip, cashback, or charges. |
| Error condition | Terminal or library error condition when the transaction was not approved. See [`ErrorConditions` / `ErrorCondition`](enumerations#errorconditions-or-errorcondition). |
| Additional information | Extra terminal text about the outcome. |

### .NET

```csharp
void HandleTransactionResponse(TransactionResponse response)
{
    if (response.Approved)
    {
        completeSale(response.TransactionReference, response.FinalAmount);
    }
    else
    {
        showDecline(response.ErrorCondition, response.AdditionalInformation);
    }
}
```

### Java

```java
void handleTransactionResponse(TransactionResponse response) {
    if (response.isApproved()) {
        completeSale(response.getTransactionReference(), response.getFinalAmount());
    } else {
        showDecline(response.toString());
    }
}
```

### Swift

```swift
func handleTransactionResponse(_ response: TransactionResponse) {
    if response.approved {
        completeSale(response.transactionReference, response.finalAmount)
    } else {
        showDecline(response.errorCondition, response.additionalInformation)
    }
}
```

### Receipts and Events {#receipts-and-events-frontend-content-docs-ecl-receipts-and-events-md}

**Source:** `frontend/content/docs/ECL/receipts-and-events.md`
**Description:** Receipt data, DCC handling, card identification, and terminal events in EPAS Client Library

```yaml
title: "Receipts and Events"
lastUpdated: "2026-05-19"
description: "Receipt data, DCC handling, card identification, and terminal events in EPAS Client Library"
type: "page"
```

## Receipt Data

The terminal sends receipt data as structured fields instead of a fixed text block. This lets an ECR print on different receipt widths, use custom formatting, support electronic receipts, and store transaction data for reporting.

The library can also generate a simple fixed-width receipt string.
Use the language tabs below to compare the receipt callback implementation across `.NET`, `Java`, and `Swift`.

### .NET

```csharp
public void PrintReceipt(ReceiptData receipt)
{
    receiptRepository.Save(receipt);
    receiptPrinter.Print(receipt.GenerateSimpleReceipt(32));
}
```

### Java

```java
@Override
public void PrintReceipt(ReceiptData receipt) {
    receiptRepository.save(receipt);
    receiptPrinter.print(receipt.generateSimpleReceipt(32));
}
```

### Swift

```swift
func printReceipt(receipt: ReceiptData) {
    receiptRepository.save(receipt)
    receiptPrinter.print(receipt.generateSimpleReceipt(width: 32))
}
```

## Receipt Contents

Important receipt areas include:

| Area | Examples |
| --- | --- |
| Transaction | Type, timestamp, reference, currency, net amount, cashback, VAT, tip, total. |
| Merchant | Merchant name, address, city, zip, phone, organisation number. |
| Authorisation | Verification method, authorisation channel, responder, response code, approval code. |
| Card | Masked card number, card name, entry method, payment code. |
| EMV | AID, TVR, TSI, compact or long EMV receipt text. |
| DCC | Provider, rate, converted amount, markup, card scheme, disclaimer. |

## Receipt Timing

Most approved card transactions produce merchant and cardholder receipts. A cancelled transaction may produce only a cardholder receipt. If a terminal loses power during a partly completed transaction, `PrintReceipt` can be called after the next login, outside the context of the original active transaction.

In the Swift sample application, receipts are grouped by transaction and the merchant or cardholder copy can be selected from the history detail view.

## DCC Handling

DCC lets a cardholder pay in their own currency when the terminal, card, transaction type, and card range allow it. DCC affects the ECR in two areas:

- DCC receipts must include the required disclaimer text.
- DCC refunds must indicate whether DCC was used in the original purchase.

Use the tabs below for the callback shape in each wrapper.

### .NET

```csharp
public bool CheckDccOnOriginalTransaction(string displayText, out bool dccWasUsed)
{
    Display(displayText);
    dccWasUsed = cashierPrompts.Confirm("Was DCC used in the original transaction?");
    return true;
}
```

### Java

```java
@Override
public Pair<Boolean, Boolean> CheckDccOnOriginalTransaction(String displayText) {
    Display(displayText);
    boolean dccWasUsed = cashierPrompts.confirm("Was DCC used in the original transaction?");
    return new Pair<>(true, dccWasUsed);
}
```

### Swift

```swift
func checkDccOnOriginalTransaction(displayText: String) async -> BooleanCallbackResult? {
    display(text: displayText)
    let used = await cashierPrompts.confirm("Was DCC used in the original transaction?")
    return BooleanCallbackResult(handled: true, value: used)
}
```

## Identifying Cards

Do not rely on the receipt card name alone for issuer reporting. The card name can be product text supplied by the card. Use the masked card number IIN or the EMV AID when you need issuer or scheme classification.

Common AID or RID examples:

| RID | Scheme |
| --- | --- |
| `A000000003` | Visa |
| `A000000004` | Mastercard |
| `A000000025` | American Express |
| `A000000333` | UnionPay |

## Terminal Events

Use terminal events to keep the ECR UI in sync.

| Event | Recommended handling |
| --- | --- |
| Link down | Mark terminal unavailable and schedule reconnect. |
| Busy true | Disable new transaction buttons and show terminal busy status. |
| Busy false | Re-enable actions if the terminal is logged in. |
| Card inserted | Update cashier UI and wait for the transaction flow. |
| Card accepted | Store masked card data only if needed for display or reporting. |
| Display text | Mirror the terminal or cashier message area in the ECR. |
| Raw XML | Store only in diagnostics or support tooling. |

## Log Storage and XML Trace

The library receives trace data from the terminal and stores or exposes rotating trace information. In .NET, set `epas.Options.StorageDirectory` when you want logs in a known support folder.

```csharp
string storage = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments),
    "EpasClientLibraryLogs");

Directory.CreateDirectory(storage);
epas.Options.StorageDirectory = storage;
```

The Swift SDK exposes XML-level diagnostics through:

- `func log(level: LogLevel, text: String)`
- `func epasMessageReceived(message: String)`

The sample ECR uses these hooks to show terminal display text, XML trace, and activity logs separately.

### Libraries {#libraries-frontend-content-docs-ecl-libraries-md}

**Source:** `frontend/content/docs/ECL/libraries.md`
**Description:** Language-specific guides for the .NET, Java, and Swift EPAS Client Library wrappers.

```yaml
title: "Libraries"
lastUpdated: "2026-05-19"
description: "Language-specific guides for the .NET, Java, and Swift EPAS Client Library wrappers."
type: "page"
```

## Libraries

The EPAS Client Library is available through three wrapper families with the same core integration model:

- .NET for Windows and .NET Framework based ECR applications
- Java for Java and Android-adjacent integrations
- Swift for macOS and iPadOS integrations

Each library page describes language-specific setup, callback shape, and runtime conventions while preserving the same terminal concepts and transaction flows.

## Choose a Language Guide

| Library | Use it for |
| --- | --- |
| [.NET Library](dotnet) | .NET Framework setup, `Westpay.Epas`, synchronous transaction calls, and `IClientApp`. |
| [Java Library](java) | Java package layout, `Pair<ApiResult, T>` response patterns, and `IClientApp`. |
| [Swift Library](swift) | Swift Package Manager setup, `async` or `await`, `throws`, and `EpasClientDelegate`. |

## Shared vs Language-Specific Documentation

Use the shared EPAS pages for cross-wrapper concepts:

- [Overview](overview)
- [Connection and Login](connection-and-login)
- [Transactions](transactions)
- [Client Callbacks](client-callbacks)
- [Receipts and Events](receipts-and-events)

Use the language pages for wrapper-specific syntax, packaging, and platform behaviour.

### .NET Library {#net-library-frontend-content-docs-ecl-dotnet-md}

**Source:** `frontend/content/docs/ECL/dotnet.md`
**Description:** Westpay EPAS Client Library for .NET Framework applications

```yaml
title: ".NET Library"
lastUpdated: "2026-05-19"
description: "Westpay EPAS Client Library for .NET Framework applications"
type: "page"
```

## .NET Library

The .NET EPAS Client Library is a C# class library for ECR applications that need direct terminal communication over the EPAS protocol. The public API is exposed through the `Westpay.Epas` namespace and the `EpasClient` class.

## Requirements

| Item | Value |
| --- | --- |
| Runtime | .NET Framework 4.7.2 |
| Assembly | `EpasClientLibrary.dll` |
| Namespace | `Westpay.Epas` |
| Main client | `EpasClient` |
| Required callback interface | `IClientApp` |

## Minimal Setup

```csharp
using Westpay.Epas;

public sealed class EcrApplication : IClientApp
{
    private readonly EpasClient epas;

    public EcrApplication()
    {
        epas = new EpasClient(this);
        epas.LinkStatus = OnLinkStatus;
        epas.BusyStatus = OnBusyStatus;
        epas.CardStatus = OnCardStatus;
    }

    public void Display(string text) => Console.WriteLine(text);
    public void PrintReceipt(ReceiptData receipt) => Console.WriteLine(receipt.GenerateSimpleReceipt(32));
    public void PrintReport(string report) => Console.WriteLine(report);
    public void Log(LogLevel level, string text) => Console.WriteLine($"[{level}] {text}");

    public bool VerifySignature(string displayText, out bool signatureOk)
    {
        Display(displayText);
        signatureOk = true;
        return true;
    }

    public bool HandleVoiceReferral(string displayText, out string approvalCode)
    {
        Display(displayText);
        approvalCode = null;
        return false;
    }

    public bool PaymentCodeRequired(string displayText, out string paymentCode)
    {
        Display(displayText);
        paymentCode = null;
        return false;
    }

    public bool VatAmountRequired(string displayText, out decimal vatAmount)
    {
        Display(displayText);
        vatAmount = 0m;
        return false;
    }

    public bool LoyaltyCardPresented(string cardNumber, out bool useForPayment)
    {
        useForPayment = false;
        return true;
    }

    public bool CheckDccOnOriginalTransaction(string displayText, out bool dccWasUsed)
    {
        Display(displayText);
        dccWasUsed = false;
        return true;
    }

    public void ParameterDownloadAvailable(string displayText, out bool permitDownload)
    {
        Display(displayText);
        permitDownload = true;
    }

    private void OnLinkStatus(bool linkUp) => Console.WriteLine($"Link up: {linkUp}");
    private void OnBusyStatus(bool busy) => Console.WriteLine($"Busy: {busy}");
    private void OnCardStatus(bool inserted) => Console.WriteLine($"Card inserted: {inserted}");
}
```

## Configuration

`EpasClient.Options` exposes `OperatingParameters`. Configure these before connecting or before starting transactions when your application needs non-default behaviour.

| Option | Purpose |
| --- | --- |
| `EnableTip` | Enables or disables tipping for purchase transactions. Terminal configuration must also support tipping. |
| `TransactionCurrency` | Sets the currency used in EPAS messages. It should match the terminal configuration. |
| `WaitForCardRemoval` | Controls whether the terminal waits for card removal before completing the transaction flow. |
| `StorageDirectory` | Sets where client-library trace log files are stored. |

```csharp
string storage = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments),
    "EpasClientLibraryLogs");

Directory.CreateDirectory(storage);
epas.Options.StorageDirectory = storage;
epas.Options.EnableTip = true;
```

## Connect and Login

```csharp
var connection = new TerminalNetworkConnection
{
    TerminalConnectionDetails = new IPEndPoint(IPAddress.Parse("192.168.10.25"), 6001),
    UseKeepAlive = true
};

ApiResult connectResult = epas.ConnectNetwork(connection);
if (connectResult != ApiResult.OK)
{
    throw new InvalidOperationException($"Connect failed: {connectResult}");
}

var environment = new TerminalEnvironment
{
    TerminalId = "80000082",
    OperatorId = "cashier_1",
    ISO639_1_LanguageCode = TerminalEnvironment.LangSwedish,
    ConfigurationServer = new IPEndPoint(IPAddress.Parse("185.27.171.42"), 55133),
    AuthorisationServer = new IPEndPoint(IPAddress.Parse("185.27.171.42"), 55144)
};

ApiResult loginResult = epas.Login(environment, out LoginResponse login);
if (loginResult != ApiResult.OK || !login.LoggedIn)
{
    throw new InvalidOperationException($"Login failed: {loginResult}");
}
```

## Supported Operational Surface

The .NET library is the reference surface for the wrappers and includes the standard EPAS workflows:

- connect, disconnect, login, logout
- purchase, refund, reversal, cash advance
- pre-amount purchase and send amounts
- abort
- last transaction
- enable or disable card readers
- administrative operations such as host login, print configuration, and parameter update
- receipt, report, display, and cashier callbacks

See the shared pages for cross-language flow examples.

## Transactions

All transaction calls are synchronous and return after the terminal finishes the transaction. Do not call them from the UI thread.

### Purchase

```csharp
TransactionResponse response;
ApiResult result = epas.Purchase(100.00m, out response);

if (result == ApiResult.OK && response.Approved)
{
    CompleteSale(response.TransactionReference, response.FinalAmount);
}
```

### Purchase with Cashback

```csharp
var amounts = new PurchaseTransactionAmounts(
    purchaseAmount: 100.00m,
    cashbackAmount: 20.00m);

ApiResult result = epas.Purchase(amounts, out TransactionResponse response);
```

### Pre-Amount Purchase

```csharp
Task.Run(() =>
{
    ApiResult result = epas.PurchaseBeforeAmount(out TransactionResponse response);
    HandleTransactionResult(result, response);
});

var amounts = new PurchaseTransactionAmounts(100.00m, 0.00m);
ApiResult sendResult = epas.SendPurchaseAmounts(amounts);
```

### Refund

```csharp
ApiResult result = epas.Refund(45.00m, out TransactionResponse response);
```

### Reversal

```csharp
ApiResult result = epas.ReverseLastTransaction(
    transactionReference,
    out TransactionResponse response);
```

### Abort

`RequestTransactionAbort` asks the terminal to abort the active transaction. The abort may arrive too late, so always wait for and process the final transaction response.

```csharp
ApiResult result = epas.RequestTransactionAbort();
```

## Optional Event Handlers

| Handler | Called when |
| --- | --- |
| `LinkStatus` | The terminal link comes up or goes down. |
| `BusyStatus` | The terminal starts or stops a long-running operation such as parameter download. |
| `CardStatus` | A card is inserted or removed. |
| `CardAccepted` | A payment card has been accepted by the terminal. |
| `RawMessageHandler` | Raw EPAS messages are received and raw handling is enabled. |

## Return Values

Most methods return `ApiResult`. This value describes communication and protocol success, not transaction approval.

| `ApiResult` | Meaning |
| --- | --- |
| `OK` | The request was successfully sent and parsed. Check the response object for business outcome. |
| `ErrorInvalidParameter` | A parameter passed to the method was invalid. |
| `ErrorConnectionFailure` | The library failed to connect to the terminal. |
| `ErrorNotConnected` | The client is not connected. |
| `ErrorCommunicationsFailure` | A request could not be sent to the terminal. |
| `ErrorLibraryFailure` | An internal library error occurred. |
| `ErrorParseFailure` | The terminal response could not be parsed. |

## Related Pages

- [EPAS Client Library overview](overview)
- [.NET Function Reference](dotnet-function-reference)
- [Transactions](transactions)
- [Receipts and Events](receipts-and-events)
- [Java Library](java)
- [Swift Library](swift)

### Java Library {#java-library-frontend-content-docs-ecl-java-index-md}

**Source:** `frontend/content/docs/ECL/java/index.md`
**Description:** Westpay EPAS Client Library for Java ECR applications

```yaml
title: "Java Library"
lastUpdated: "2026-05-19"
description: "Westpay EPAS Client Library for Java ECR applications"
type: "page"
```

## Java Library

The Java EPAS Client Library provides the same ECR-to-terminal integration model as the .NET library, with Java package names and Java callback signatures. The main class is `se.westpay.epas.connections.classes.EpasClient`.

## Requirements

| Item | Value |
| --- | --- |
| Artifact | `library-1.4.5.jar` |
| Main package | `se.westpay.epas` |
| Main client | `EpasClient` |
| Required callback interface | `IClientApp` |
| Common return wrapper | `Pair<ApiDefinitions.ApiResult, T>` |

## Important Packages

| Package | Purpose |
| --- | --- |
| `se.westpay.epas.connections.classes` | `EpasClient`, `ReceiptData`, and connection-level classes. |
| `se.westpay.epas.services` | `IClientApp`, `ApiDefinitions`, terminal environment, operating parameters, enums. |
| `se.westpay.epas.requests` | Request models such as `PurchaseRequest` and `RefundRequest`. |
| `se.westpay.epas.responses` | `LoginResponse`, `TransactionResponse`, `EnableReadersResponse`, and other response models. |
| `se.westpay.epas.utils.export` | Utility types such as `Pair` and `IPEndPoint`. |

## Minimal Setup

```java
import se.westpay.epas.connections.classes.EpasClient;
import se.westpay.epas.connections.classes.ReceiptData;
import se.westpay.epas.responses.TransactionResponse;
import se.westpay.epas.services.ApiDefinitions;
import se.westpay.epas.services.IClientApp;
import se.westpay.epas.utils.export.Pair;

public final class EcrApplication implements IClientApp {
    private final EpasClient epas;

    public EcrApplication() {
        epas = new EpasClient(this);
        epas.complete();
    }

    @Override
    public void Display(String text) {
        System.out.println(text);
    }

    @Override
    public void PrintReceipt(ReceiptData receipt) {
        System.out.println(receipt.generateSimpleReceipt(32));
    }

    @Override
    public Pair<Boolean, Boolean> VerifySignature(String displayText) {
        Display(displayText);
        return new Pair<>(true, true);
    }

    @Override
    public void Log(ApiDefinitions.LogLevel level, String text) {
        System.out.printf("[%s] %s%n", level, text);
    }

    // Implement the remaining IClientApp callbacks for production use.
}
```

## Callback Interface

The Java `IClientApp` interface includes required operational callbacks and notification callbacks.

| Method | Purpose |
| --- | --- |
| `Display(String text)` | Shows cashier-facing terminal text. |
| `PrintReceipt(ReceiptData receipt)` | Handles cardholder and merchant receipts. |
| `PrintReport(String report)` | Handles textual reports from the terminal. |
| `VerifySignature(String displayText)` | Returns whether the cashier accepted the cardholder signature. |
| `HandleVoiceReferral(String displayText)` | Collects an approval code when voice referral is needed. |
| `PaymentCodeRequired(String displayText)` | Collects a payment code for cards that require one. |
| `VatAmountRequired(String displayText)` | Collects VAT or sales tax amount if required. |
| `LoyaltyCardPresented(String cardNumber)` | Handles a loyalty card presented to the terminal. |
| `CheckDccOnOriginalTransaction(String displayText)` | Indicates whether DCC was used for the original purchase during a DCC refund. |
| `ParameterDownloadAvailable(String displayText)` | Allows or delays a terminal parameter download. |
| `Log(ApiDefinitions.LogLevel level, String text)` | Receives library logs. |
| `LinkStatusNotification(boolean state)` | Receives terminal link status changes. |
| `BusyStatusNotification(boolean state)` | Receives terminal busy status changes. |
| `CardActionNotification(boolean cardInserted)` | Receives card inserted or removed notifications. |
| `CardAcceptedNotification(ApiDefinitions.CardAcceptedEventArgs args)` | Receives masked card details after terminal acceptance. |

Methods that return `Pair<Boolean, T>` use the first value to indicate whether the transaction should continue and the second value to carry the answer.

## Configure the Client

Some Java settings are supplied through `setParameter(...).complete()`. Call `complete()` after setting parameters and before connecting.

```java
epas.setParameter(ApiDefinitions.AppParamIds.DUE_TIME_FOR_TERMINAL_KEEPALIVE_TIMER, 1000L)
    .setParameter(ApiDefinitions.AppParamIds.TIMER_INTERVAL_FOR_TERMINAL_KEEPALIVE_TIMER, 10000L)
    .setParameter(ApiDefinitions.AppParamIds.MAX_ACCEPTABLE_MESSAGE_LENGTH, 80000)
    .complete();
```

## Connect and Login

```java
import se.westpay.epas.responses.LoginResponse;
import se.westpay.epas.utils.export.IPEndPoint;

ApiDefinitions definitions = new ApiDefinitions();

ApiDefinitions.TerminalNetworkConnection connection =
    definitions.new TerminalNetworkConnection();
connection.TerminalConnectionDetails = new IPEndPoint("192.168.10.25", 6001);
connection.UseKeepAlive = true;

ApiDefinitions.ApiResult connectResult = epas.connectNetwork(connection, false);
if (connectResult != ApiDefinitions.ApiResult.OK) {
    throw new IllegalStateException("Connect failed: " + connectResult);
}

ApiDefinitions.TerminalEnvironment environment =
    definitions.new TerminalEnvironment();
environment.TerminalId = "80000082";
environment.StoreId = "store_1";
environment.WorkstationId = "pos_1";
environment.OperatorId = "cashier_1";
environment.SetLanguageCode("sv-SE");
environment.ConfigurationServer = new IPEndPoint("185.27.171.42", 55133);
environment.AuthorisationServer = new IPEndPoint("185.27.171.42", 55144);

Pair<ApiDefinitions.ApiResult, LoginResponse> loginResult = epas.login(environment);
if (loginResult.getKey() != ApiDefinitions.ApiResult.OK
    || !loginResult.getValue().isLoggedIn()) {
    throw new IllegalStateException("Login failed: " + loginResult.getKey());
}
```

## Supported Operational Surface

The Java wrapper mirrors the standard EPAS workflows used in .NET:

- connect, disconnect, login, logout
- purchase, refund, reversal, cash advance
- pre-amount purchase and send amounts
- abort
- last transaction
- enable or disable card readers
- administrative operations
- receipt, report, display, and cashier callbacks

Use the shared pages for cross-language flow examples and behavioural notes.

## Transactions

Java transaction methods return a `Pair` containing the API result and the typed response. `ApiResult.OK` means the request or response exchange succeeded; use the response object to check approval.

### Purchase

```java
ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00);

Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.purchase(amounts);

if (result.getKey() == ApiDefinitions.ApiResult.OK) {
    TransactionResponse response = result.getValue();
    if (response.isApproved()) {
        completeSale(response.getTransactionReference(), response.getFinalAmount());
    } else {
        showDecline(response.toString());
    }
}
```

### Purchase with Cashback

```java
ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00, 20.00);

Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.purchase(amounts);
```

### Alternative Payment Method Purchase

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
    epas.purchase(100.00, "Swish");
```

If a requested alternative payment method is unavailable on the terminal, the transaction is aborted.

### Pre-Amount Purchase

```java
CompletableFuture.runAsync(() -> {
    Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
        epas.purchaseBeforeAmount();
    handleTransactionResult(result.getKey(), result.getValue());
});

ApiDefinitions.PurchaseTransactionAmounts amounts =
    definitions.new PurchaseTransactionAmounts(100.00, 0.00);

ApiDefinitions.ApiResult sendResult = epas.sendPurchaseAmounts(amounts);
```

### Refund

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result = epas.refund(45.00);
```

### Reversal

```java
Pair<ApiDefinitions.ApiResult, TransactionResponse> result =
    epas.reversal(transactionReference);
```

### Abort

```java
ApiDefinitions.ApiResult result = epas.requestTransactionAbort();
```

The abort request may arrive too late to stop the transaction. Always process the final transaction response and receipts.

## Receipt Handling

```java
@Override
public void PrintReceipt(ReceiptData receipt) {
    receiptRepository.save(receipt);
    String printable = receipt.generateSimpleReceipt(32);
    receiptPrinter.print(printable);
}
```

Use the individual `ReceiptData` fields when your ECR needs a custom receipt layout, electronic receipts, or reporting data.

## Related Pages

- [EPAS Client Library overview](../overview)
- [.NET Library](../dotnet)
- [Java Function Reference](../java-function-reference)
- [Swift Library](../swift)
- [Transactions](../transactions)
- [Receipts and Events](../receipts-and-events)

### Swift Library {#swift-library-frontend-content-docs-ecl-swift-md}

**Source:** `frontend/content/docs/ECL/swift.md`
**Description:** Westpay EPAS Client Library for Swift, macOS, and iPadOS applications

```yaml
title: "Swift Library"
lastUpdated: "2026-05-19"
description: "Westpay EPAS Client Library for Swift, macOS, and iPadOS applications"
type: "page"
```

## Swift Library

The Swift EPAS Client Library is a native Apple wrapper for ECR applications that communicate directly with Westpay payment terminals over TCP and EPAS XML. The public API is intentionally aligned with the .NET and Java libraries, while adapting to Swift naming conventions, `async` or `await`, and Swift error handling.

## Requirements

| Item | Value |
| --- | --- |
| Distribution | Swift Package Manager |
| Product | `EpasClient` |
| Main client | `EpasClient` |
| Supported platforms | macOS and iPadOS |
| Callback protocol | `EpasClientDelegate` |

## Package Setup

Add the package to Xcode and import `EpasClient` where needed.

```swift
import EpasClient
```

## Minimal Setup

```swift
import EpasClient

@MainActor
final class EcrApplication: EpasClientDelegate {
    lazy var epas = EpasClient(delegate: self)

    func display(text: String) {
        print(text)
    }

    func printReceipt(receipt: ReceiptData) {
        print(receipt.generateSimpleReceipt(width: 32))
    }

    func printReport(report: String) {
        print(report)
    }

    func verifySignature(displayText: String) async -> BooleanCallbackResult? {
        display(text: displayText)
        return BooleanCallbackResult(handled: true, value: true)
    }

    func log(level: LogLevel, text: String) {
        print("[\(level)] \(text)")
    }
}
```

Implement the remaining delegate methods that your ECR needs for voice referral, payment code, VAT, loyalty, DCC, parameter download, and terminal status handling.

## Create the Client

Use one `EpasClient` instance per terminal connection.

```swift
let clientApp = EcrApplication()
let client = EpasClient(delegate: clientApp)
```

## Connect and Login

```swift
let connection = TerminalNetworkConnection(
    terminalConnectionDetails: IPEndPoint("192.168.10.25", 6001),
    useKeepAlive: true
)

try await client.connect(connection)

let environment = TerminalEnvironment(
    terminalId: "80000082",
    storeId: "store_1",
    workstationId: "pos_1",
    configurationServer: IPEndPoint("185.27.171.42", 55133),
    authorisationServer: IPEndPoint("185.27.171.42", 55144),
    operatorId: "cashier_1",
    iso639_1_LanguageCode: TerminalEnvironment.langSwedish
)

let login = try await client.login(environment)
guard login.loggedIn else {
    throw EpasClientError.invalidState("Terminal login was rejected.")
}
```

`connect(_:)` and operational methods throw when communication or validation fails. `TransactionResponse`, `LoginResponse`, and other response models still carry the business outcome from the terminal.

## Supported API Surface

The current Swift library supports the main EPAS workflows:

- `connect(_:)`
- `disconnect()`
- `login(_:)`
- `logout()`
- `purchase(_ request: PurchaseRequest)`
- `purchase(_ transactionAmounts: PurchaseTransactionAmounts)`
- `purchase(_ purchaseAmount: Decimal)`
- `purchaseBeforeAmount()`
- `sendPurchaseAmounts(_:)`
- `refund(_ request: RefundRequest)`
- `refund(_ amount: Decimal)`
- `reverseLastTransaction(_:transactionTerminalId:)`
- `cashAdvance(_:)`
- `getLastTransaction(_:)`
- `enableCardReaders(_:_:)`
- `requestAdministrativeOperation(_:)`
- `sendRawXml(_:)`
- `abort()`
- `status()`

## Purchase Examples

### Simple Purchase

```swift
let response = try await client.purchase(100.00)
```

### Purchase with Cashback

```swift
let response = try await client.purchase(
    PurchaseTransactionAmounts(100.00, cashbackAmount: 20.00)
)
```

### Purchase with Full Request

```swift
let request = PurchaseRequest(
    amount: 100.00,
    cashbackAmount: 0.00,
    paymentMethod: "Swish",
    terminalId: nil,
    merchantCategoryCode: 5411
)

let response = try await client.purchase(request)
```

### Pre-Amount Purchase

```swift
Task {
    let response = try await client.purchaseBeforeAmount()
    handleTransactionResponse(response)
}

let sendResult = try await client.sendPurchaseAmounts(
    PurchaseTransactionAmounts(100.00, cashbackAmount: 0.00)
)
```

## Other Transaction Flows

```swift
let refund = try await client.refund(45.00)
let reversal = try await client.reverseLastTransaction("1234567890")
let cashAdvance = try await client.cashAdvance(200.00)
let last = try await client.getLastTransaction("80000082")
```

## Administrative and Diagnostic APIs

```swift
let readers = try await client.enableCardReaders(
    true,
    EnableCardReaderOptions(
        notifyOnCancel: true,
        transactionType: .payment
    )
)

let admin = try await client.requestAdministrativeOperation(.printConfiguration)

let xmlResult = try await client.sendRawXml("""
<?xml version="1.0" encoding="utf-8"?>
<SaleToPOIRequest>
  ...
</SaleToPOIRequest>
""")
```

## Delegate Callbacks

The Swift SDK routes terminal activity through `EpasClientDelegate`.

### Display, receipt, report, and log

```swift
func display(text: String)
func printReceipt(receipt: ReceiptData)
func printReport(report: String)
func log(level: LogLevel, text: String)
```

### Cashier decision callbacks

```swift
func verifySignature(displayText: String) async -> BooleanCallbackResult?
func forceFallback(displayText: String) async -> BooleanCallbackResult?
func handleVoiceReferral(displayText: String) async -> TextCallbackResult?
func paymentCodeRequired(displayText: String) async -> TextCallbackResult?
func vatAmountRequired(displayText: String) async -> DecimalCallbackResult?
func loyaltyCardPresented(cardNumber: String) async -> BooleanCallbackResult?
func checkDccOnOriginalTransaction(displayText: String) async -> BooleanCallbackResult?
func parameterDownloadAvailable(displayText: String) async -> Bool
```

### Status and diagnostics

```swift
func linkStatusChanged(isConnected: Bool)
func busyStatusChanged(isBusy: Bool)
func cardStatusChanged(isInserted: Bool)
func epasMessageReceived(message: String)
```

## Receipt Handling

`ReceiptData` is structured and can be stored, reformatted, printed, or rendered electronically. The sample ECR groups receipts by transaction and lets the operator switch between merchant and cardholder copies.

```swift
func printReceipt(receipt: ReceiptData) {
    receiptStore.append(receipt)
    printer.print(receipt.generateSimpleReceipt(width: 32))
}
```

## Status Handling

The Swift client maintains a `ClientStatus` model that can be polled when needed.

```swift
let status = await client.status()

if status.isConnected && status.isLoggedIn {
    ui.showReady()
}
```

`ClientStatus` exposes:

- `isConnected`
- `isLoggedIn`
- `isBusy`
- `isCardInserted`
- `terminalId`

## Error Model

Swift uses `throws` for transport, validation, and internal-state failures. `ApiResult` is still used as a semantic compatibility layer for methods such as `disconnect()`, `sendPurchaseAmounts(_:)`, and `sendRawXml(_:)`.

Common API result values include:

- `ok`
- `errorInvalidParameter`
- `errorConnectionFailure`
- `errorNotConnected`
- `errorCommunicationsFailure`
- `errorLibraryFailure`
- `errorParseFailure`

## Sample ECR

The repository contains a macOS sample ECR application that exercises the Swift SDK and exposes:

- connection and login forms
- transaction actions
- XML trace
- terminal display mirroring
- receipt history
- callback dialogs

Use the sample as the fastest parity and regression test tool while integrating new SDK functionality.

## Related Pages

- [EPAS Client Library overview](overview)
- [Connection and Login](connection-and-login)
- [Swift Function Reference](swift-function-reference)
- [Transactions](transactions)
- [Client Callbacks](client-callbacks)
- [Receipts and Events](receipts-and-events)
- [.NET Library](dotnet)
- [Java Library](java)

### Reference {#reference-frontend-content-docs-ecl-reference-md}

**Source:** `frontend/content/docs/ECL/reference.md`
**Description:** Reference material for EPAS Client Library types, wrappers, and sample applications.

```yaml
title: "Reference"
lastUpdated: "2026-05-19"
description: "Reference material for EPAS Client Library types, wrappers, and sample applications."
type: "page"
```

## Reference

The integration guides explain how to use the wrappers. This section exists for the other half of the problem: looking up concrete types, enums, callback contracts, and sample-application structure.

## Reference Sections

| Page | Use it for |
| --- | --- |
| [API Reference](api-reference) | Cross-wrapper method surface, request and response models, enums, and important supporting types. |
| [Wrapper Parity Matrix](wrapper-parity-matrix) | Compare which public functions exist in .NET, Java, and Swift today. |
| [.NET Function Reference](dotnet-function-reference) | Method-level reference for the .NET wrapper. |
| [Java Function Reference](java-function-reference) | Method-level reference for the Java wrapper. |
| [Swift Function Reference](swift-function-reference) | Method-level reference for the Swift wrapper. |
| [Enumerations](enumerations) | Error conditions, receipt interpretation enums, transaction types, and reader-control enums. |
| [Request and Response Models](request-response-models) | Core request, response, receipt, and callback support models. |
| [Callbacks and Notifications](callbacks-and-notifications) | Callback families, terminal notifications, and delegate surface. |
| [Operating Parameters](operating-parameters) | Runtime settings for currency, tipping, logging, and card-removal behaviour. |
| [Sample Apps](sampleECR-javadoc) | Partner-facing summary of sample applications and where to obtain their source. |
| [Library Downloads](sample-app-downloads) | Entry point for complete `.NET`, `Java`, and `Swift` wrapper deliveries when curated docs are not enough. |

## Scope

The current portal reference is curated rather than auto-generated:

- it highlights the most important wrapper APIs and common types first
- it keeps language guides separate from low-level type listings
- it can grow over time toward fuller parity with generated API documentation

For fuller wrapper deliveries beyond the curated portal pages, use [Library Downloads](sample-app-downloads).

### API Reference {#api-reference-frontend-content-docs-ecl-api-reference-md}

**Source:** `frontend/content/docs/ECL/api-reference.md`
**Description:** Curated API reference for core methods, models, enums, and support types across the EPAS Client Library wrappers.

```yaml
title: "API Reference"
lastUpdated: "2026-05-20"
description: "Curated API reference for core methods, models, enums, and support types across the EPAS Client Library wrappers."
type: "page"
```

## API Reference

The EPAS wrappers expose a large shared surface area. The integration guides cover end-to-end workflows, while this page focuses on the concrete API objects developers typically look for when implementing, debugging, or mapping wrapper parity.

This page is curated rather than generated. It covers the common and high-value API surface across wrappers and calls out where .NET, Java, and Swift use different naming or structure.

Use the companion reference pages when you need lower-level lookup detail:

- [Wrapper Parity Matrix](wrapper-parity-matrix)
- [Enumerations](enumerations)
- [Request and Response Models](request-response-models)
- [Callbacks and Notifications](callbacks-and-notifications)
- [Operating Parameters](operating-parameters)

## Core Client APIs

### Connection and Session

| Concept | .NET | Java | Swift |
| --- | --- | --- | --- |
| Create client | `new EpasClient(app)` | `new EpasClient(app)` | `EpasClient(delegate:)` |
| Connect | `ConnectNetwork(...)` | `connectNetwork(...)` | `connect(_:)` |
| Disconnect | `Disconnect()` | `disconnect()` | `disconnect()` |
| Login | `Login(...)` | `login(...)` | `login(_:)` |
| Logout | `Logout(...)` | `logout()` | `logout()` |
| Status | status handlers | status handlers | `status()` |

### Transactions

| Concept | .NET | Java | Swift |
| --- | --- | --- | --- |
| Purchase | `Purchase(...)` | `purchase(...)` | `purchase(...)` |
| Purchase before amount | `PurchaseBeforeAmount(...)` | `purchaseBeforeAmount()` | `purchaseBeforeAmount()` |
| Send amounts | `SendPurchaseAmounts(...)` | `sendPurchaseAmounts(...)` | `sendPurchaseAmounts(_:)` |
| Refund | `Refund(...)` | `refund(...)` | `refund(...)` |
| Reversal | `ReverseLastTransaction(...)` | `reversal(...)` | `reverseLastTransaction(...)` |
| Cash advance | `CashAdvance(...)` | `cashAdvance(...)` | `cashAdvance(_:)` |
| Last transaction | `GetLastTransaction(...)` | `getLastTransaction(...)` | `getLastTransaction(_:)` |
| Abort | `RequestTransactionAbort()` | `requestTransactionAbort()` | `abort()` |

### Terminal Control and Diagnostics

| Concept | .NET | Java | Swift |
| --- | --- | --- | --- |
| Enable readers | `EnableCardReaders(...)` | `enableCardReaders(...)` | `enableCardReaders(_:_:)` |
| Administrative operation | admin operation request | admin operation request | `requestAdministrativeOperation(_:)` |
| Raw XML | `SendRawXml(...)` | `sendRawXml(...)`, `sendRawXmlWithResult(...)` | `sendRawXml(_:)` |
| Customer inquiry | `SendCustomerInquiry(...)`, `AbortCustomerInquiry()` | `sendCustomerInquiry(...)`, `abortCustomerInquiry()` | `sendCustomerInquiry(...)`, `abortCustomerInquiry()` |
| Print request | `Print(...)` | `requestPrint(...)` | `requestPrint(...)` |
| Log-file helpers | `CleanAllLogFiles()`, `StartNewLogFile()`, `StopLogFileTemporarily()` | `cleanAllLogFiles()`, `startNewLogFile()`, `stopLogFileTemporarily()` | `cleanAllLogFiles()`, `startNewLogFile()`, `stopLogFileTemporarily()` |
| Log-part controls | none | `enableLogPart(...)`, `disableLogPart(...)`, `enableAllLogParts()`, `disableAllLogParts()` | `enableLogPart(_:)`, `disableLogPart(_:)`, `enableAllLogParts()`, `disableAllLogParts()` |

## Core Request and Response Models

### Shared Core Models

| Model | Purpose |
| --- | --- |
| [`TerminalNetworkConnection`](request-response-models#terminalnetworkconnection) | Terminal IP endpoint, port, and keepalive preference. |
| [`TerminalEnvironment`](request-response-models#terminalenvironment) | Login context including terminal ID, workstation, operator, language, and backend hosts. |
| [`PurchaseTransactionAmounts`](request-response-models#purchasetransactionamounts) | Purchase amount, cashback, and related numeric transaction data. |
| [`PurchaseRequest`](request-response-models#purchaserequest) | Full purchase request including amount, payment method, MCC, and optional terminal override. |
| [`RefundRequest`](request-response-models#refundrequest) | Refund amount plus alternative payment method and original reference where needed. |
| [`TransactionResponse`](request-response-models#transactionresponse) | Final transaction business outcome. |
| [`LoginResponse`](request-response-models#loginresponse) | Login result and terminal feature information. |
| [`LogoutResponse`](request-response-models#logoutresponse) | Logout result. |
| [`EnableReadersResponse`](request-response-models#enablereadersresponse) | Result of opening or closing terminal card readers. |
| [`AdminResponse`](request-response-models#adminresponse) | Result of administrative operations such as host login or parameter update. |
| [`LastTransactionResponse`](request-response-models#lasttransactionresponse) | Terminal-provided details for the most recent transaction. |
| [`ReceiptData`](request-response-models#receiptdata) | Structured receipt model used in receipt callbacks. |

### Swift-Specific Compatibility Types

The Swift wrapper preserves the conceptual model but adapts it to Apple conventions.

| Swift type | Purpose |
| --- | --- |
| `ClientStatus` | Snapshot of connection, login, busy state, card state, and terminal ID. |
| [`BooleanCallbackResult`](request-response-models#swift-callback-result-wrappers) | `handled + value` result for yes/no callbacks. |
| [`TextCallbackResult`](request-response-models#swift-callback-result-wrappers) | `handled + value` result for text-entry callbacks. |
| [`DecimalCallbackResult`](request-response-models#swift-callback-result-wrappers) | `handled + value` result for amount-entry callbacks. |
| `EpasClientError` | Swift error wrapper for API results, terminal rejection, and invalid client state. |

## Important Enums and Constants

### Cross-Wrapper Operational Enums

| Type | Purpose | Notes |
| --- | --- | --- |
| [`ApiResult`](enumerations#apiresult) | Communication and library-level result code. | Not the same as payment approval. |
| [`ErrorConditions` / `ErrorCondition`](enumerations#errorconditions-or-errorcondition) | Terminal-side business or protocol error classification. | `.NET` and `Java` use `ErrorConditions`; `Swift` uses `ErrorCondition`. |
| [`TransactionType`](enumerations#transactiontype) | Purchase, refund, reversal, cash advance, and related transaction categories. | Used in transaction history and receipt contexts. |
| [`ServiceEnableType`](enumerations#serviceenabletype) | Reader opening mode such as payment or refund. | Used with reader control APIs. |
| [`AdminOperation`](enumerations#adminoperation) | Terminal administrative action to request. | Examples: host login, print configuration, parameter update. |
| [`ReceiptVersion`](enumerations#receiptversion) | Merchant vs cardholder receipt copy. | Used by receipt callbacks and receipt history. |
| [`TransactionOutcome`](enumerations#transactionoutcome) | Approved, declined, cancelled, and related receipt outcome classification. | Primarily receipt-facing. |

### Receipt and Card Interpretation Enums

These are especially relevant when printing receipts, auditing card usage, or mapping last-transaction data.

| Type | Present in | Purpose |
| --- | --- | --- |
| [`EntryMethod`](enumerations#entrymethod) | .NET, Java | How the card was presented, for example chip, swipe, manual, or contactless. |
| [`VerificationMethod`](enumerations#verificationmethod) | .NET, Java | Cardholder verification method such as signature, online PIN, offline PIN, consumer device, or no CVM. |
| [`AuthorisationChannel`](enumerations#authorisationchannel) | .NET, Java | Whether authorisation was online, offline, by phone, or not performed. |
| [`AuthorisingEntity`](enumerations#authorisingentity) | .NET, Java | Which party approved or declined the transaction. |
| [`CurrencyCodes`](enumerations#currencycodes) | Java, .NET concepts | Operating or transaction currency selection. |

These types are especially important for advanced reporting, receipt presentation, and support tooling. If you need the fuller language-specific wrapper deliveries, use [Library Downloads](sample-app-downloads).

## Configuration and Operating Parameters

The wrappers also expose transaction-environment and operating-parameter settings that influence runtime behaviour.

| Type | Typical fields or purpose |
| --- | --- |
| [`OperatingParameters`](operating-parameters) | Currency, tipping, wait-for-card-removal, log storage, keepalive tuning, and related client behaviour. |
| [`CardAcceptedEventArgs`](request-response-models#cardacceptedeventargs) | Masked card details delivered when the terminal accepts a card. |

These are particularly important when building operator-facing sample applications or diagnostics tools.

## Callback Contracts

The callback model is a major part of the public API surface.

### Core operational callbacks

- display cashier text
- print receipt
- print report
- verify signature
- handle voice referral
- request payment code
- request VAT amount
- react to loyalty card presentation
- check DCC status on original transaction
- allow or defer parameter download
- receive log entries

### Status and notification callbacks

- link status changed
- terminal busy state changed
- card inserted or removed
- card accepted
- raw EPAS message received

See [Client Callbacks](client-callbacks) for behavioural guidance and callback examples.

## How to Read Wrapper Parity

The wrappers aim to keep the same business concepts, but some names differ:

- .NET often uses PascalCase methods and `out` parameters
- Java often returns `Pair<ApiResult, T>`
- Swift uses camelCase, `async` or `await`, and `throws`

When the same concept appears with slightly different names, treat the integration flow as the authoritative parity target and the language surface as the language adaptation.

## Full Wrapper Deliveries

The current portal pages are intentionally curated and integration-focused. If you need the fuller wrapper deliveries for `.NET`, `Java`, or `Swift`, use [Library Downloads](sample-app-downloads).

### Wrapper Parity Matrix {#wrapper-parity-matrix-frontend-content-docs-ecl-wrapper-parity-matrix-md}

**Source:** `frontend/content/docs/ECL/wrapper-parity-matrix.md`
**Description:** Cross-wrapper matrix of EPAS Client Library features and helper APIs for .NET, Java, and Swift.

```yaml
title: "Wrapper Parity Matrix"
lastUpdated: "2026-05-20"
description: "Cross-wrapper matrix of EPAS Client Library features and helper APIs for .NET, Java, and Swift."
type: "page"
```

## Wrapper Parity Matrix

This page answers a practical question: which wrapper exposes which EPAS function today?

`Yes` means the wrapper exposes the feature as part of its public API. `Partial` means the concept exists but is exposed differently or not yet with the same helper surface.

## Session and Connection

| Feature | .NET | Java | Swift |
| --- | --- | --- | --- |
| Network connect | Yes | Yes | Yes |
| Disconnect | Yes | Yes | Yes |
| Login | Yes | Yes | Yes |
| Logout | Yes | Yes | Yes |
| Status snapshot | Via handlers | Via handlers | Yes |
| Explicit close helper | Yes | Yes | Yes |
| Force reconnect on connect | Yes | Yes | Yes |

## Payments and Transaction Control

| Feature | .NET | Java | Swift |
| --- | --- | --- | --- |
| Purchase by amount | Yes | Yes | Yes |
| Purchase by amounts model | Yes | Yes | Yes |
| Purchase by full request model | Yes | Yes | Yes |
| Alternative payment method purchase | Yes | Yes | Yes |
| Purchase before amount | Yes | Yes | Yes |
| Send purchase amounts | Yes | Yes | Yes |
| Refund by amount | Yes | Yes | Yes |
| Refund by full request model | Yes | Yes | Yes |
| Alternative method refund helper | Yes | Partial | Yes |
| Cash advance | Yes | Yes | Yes |
| Reversal | Yes | Yes | Yes |
| Last transaction | Yes | Yes | Yes |
| Abort transaction | Yes | Yes | Yes |

## Reader, Admin, and Diagnostics

| Feature | .NET | Java | Swift |
| --- | --- | --- | --- |
| Enable or disable readers | Yes | Yes | Yes |
| Administrative operation request | Yes | Yes | Yes |
| Admin operation `ModeSwitch` | No | Yes | Yes |
| Admin operation `StartSwish` | No | Yes | Yes |
| Raw XML send | Yes | Yes | Yes |
| Raw XML send with raw terminal result | No | Yes | Yes |
| Structured terminal print request | Yes | Yes | Yes |
| Customer inquiry request | Yes | Yes | Yes |
| Customer inquiry abort | Yes | Yes | Yes |

## Callback Surface

| Feature | .NET | Java | Swift |
| --- | --- | --- | --- |
| Display callback | Yes | Yes | Yes |
| Receipt callback | Yes | Yes | Yes |
| Report callback | Yes | Yes | Yes |
| Signature callback | Yes | Yes | Yes |
| Force fallback callback | Yes | Yes | Yes |
| Voice referral callback | Yes | Yes | Yes |
| Payment code callback | Yes | Yes | Yes |
| VAT callback | Yes | Yes | Yes |
| Loyalty callback | Yes | Yes | Yes |
| DCC original transaction callback | Yes | Yes | Yes |
| Parameter download callback | Yes | Yes | Yes |
| Log callback | Yes | Yes | Yes |
| Link status callback | Yes | Yes | Yes |
| Busy status callback | Yes | Yes | Yes |
| Card action callback | Yes | Yes | Yes |
| Card accepted callback | Yes | Yes | Yes |
| Raw message callback | Yes | Yes | Yes |
| Callback enablement toggles | No | Yes | Yes |

## Logging and Support Helpers

| Feature | .NET | Java | Swift |
| --- | --- | --- | --- |
| Storage directory configuration | Yes | Yes | Yes |
| Start new log file | Yes | Yes | Yes |
| Stop log file temporarily | Yes | Yes | Yes |
| Clean all log files | Yes | Yes | Yes |
| Log-part enable or disable controls | No | Yes | Yes |
| Built-in XML debug logging toggle | Yes | Yes | Yes |
| `ApiResult.ErrorResponseTimeout` | No | Yes | Yes |

## Interpretation Notes

- The Swift wrapper now covers the main transactional EPAS surface well.
- The largest remaining parity gap is now in deep model completeness and a few helper overloads rather than core purchase, refund, callback, or logging flows.
- The largest remaining Apple parity gaps are now mainly lower-level support conveniences rather than the main terminal, raw XML, or logging flows.

### .NET Function Reference {#net-function-reference-frontend-content-docs-ecl-dotnet-function-reference-md}

**Source:** `frontend/content/docs/ECL/dotnet-function-reference.md`
**Description:** Method-level reference for the .NET EPAS Client Library wrapper.

```yaml
title: ".NET Function Reference"
lastUpdated: "2026-05-19"
description: "Method-level reference for the .NET EPAS Client Library wrapper."
type: "page"
```

## .NET Function Reference

The .NET wrapper exposes its operational surface through `Westpay.Epas.EpasClient`, related request or response models, callback delegates, and `OperatingParameters`.

## Construction and Core Surface

| Member | Purpose |
| --- | --- |
| `EpasClient(IClientApp app)` | Creates one client instance for one terminal integration context. |
| `Options` | Exposes `OperatingParameters` for runtime behaviour such as currency, tip, card-removal handling, and XML logging. |

## Session and Connection Functions

| Function | Purpose |
| --- | --- |
| `ConnectNetwork(TerminalNetworkConnection connectionDetails, bool forceReconnect = false)` | Connects the ECR to the terminal over TCP or IP. |
| `Disconnect()` | Closes the terminal connection. |
| `Login(TerminalEnvironment environment, out LoginResponse response)` | Logs in to the terminal using terminal and backend environment data. |
| `Logout(out LogoutResponse response)` | Logs out the current terminal session. |

## Purchase and Payment Functions

| Function | Purpose |
| --- | --- |
| `Purchase(PurchaseRequest request, out TransactionResponse response, string requestDescription = null)` | Runs a full purchase using the explicit request model. |
| `Purchase(PurchaseTransactionAmounts transactionAmounts, out TransactionResponse response)` | Runs a purchase using amount plus cashback style input. |
| `Purchase(decimal purchaseAmount, out TransactionResponse response)` | Runs a simple amount-only purchase. |
| `Purchase(decimal purchaseAmount, string paymentMethod, out TransactionResponse response)` | Runs an alternative payment method purchase when supported. |
| `PurchaseBeforeAmount(out TransactionResponse response)` | Starts a purchase flow before the final amount is known. |
| `SendPurchaseAmounts(PurchaseTransactionAmounts transactionAmount)` | Completes a pre-amount purchase by supplying the final amounts. |
| `Refund(RefundRequest request, out TransactionResponse response)` | Runs a refund using the explicit refund model. |
| `Refund(decimal refundAmount, out TransactionResponse response)` | Runs a simple refund by amount. |
| `Refund(AltMethodTransaction transactionDetails, out TransactionResponse response)` | Runs a refund for an alternative payment method transaction. |
| `CashAdvance(decimal cashAmount, out TransactionResponse response)` | Runs a cash advance transaction. |
| `ReverseLastTransaction(string transactionReference, out TransactionResponse response, ...)` | Reverses the most recent matching transaction when allowed. |
| `GetLastTransaction(string terminalId, out LastTransactionResponse response)` | Retrieves the most recent transaction details from the terminal. |
| `RequestTransactionAbort()` | Sends a best-effort abort request for the active transaction. |
| `SendCustomerInquiry(CustomerInquiryRequest request, out CustomerInquiryResponse response)` | Shows a customer inquiry dialogue on the terminal and returns the customer selection. |
| `AbortCustomerInquiry()` | Aborts the currently active customer inquiry dialogue. |

## Terminal Control and Administration

| Function | Purpose |
| --- | --- |
| `EnableCardReaders(bool enable, EnableCardReaderOptions cardReaderOptions, out EnableReadersResponse response)` | Opens or closes terminal card readers outside an active transaction. |
| `RequestAdministrativeOperation(AdminOperation operation, out AdminResponse response)` | Requests an administrative terminal flow such as host login, parameter update, or print configuration. |
| `Print(PrintRequest request, out PrintResponse response)` | Requests terminal-side printing using a structured print request. |
| `Print(PrintRequest request, Action<ApiResult, PrintResponse> callback)` | Requests terminal-side printing asynchronously through a callback. |
| `SendRawXml(string xml)` | Sends raw EPAS XML directly to the terminal for diagnostics or advanced scenarios. |

## Client Callback Interface

The .NET wrapper uses `IClientApp` for operational callbacks.

### Required and operational callbacks

| Signature | Purpose |
| --- | --- |
| `void Display(string text)` | Shows cashier-facing text from the terminal. |
| `void PrintReceipt(ReceiptData receipt)` | Receives merchant and cardholder receipts. |
| `void PrintReport(string report)` | Receives report text. |
| `bool VerifySignature(string displayText, out bool signatureOk)` | Requests signature approval or rejection. |
| `bool ForceFallback(string displayText, out bool forceFallbackOk)` | Requests fallback approval or rejection. |
| `bool HandleVoiceReferral(string displayText, out string approvalCode)` | Requests a voice-referral approval code. |
| `bool PaymentCodeRequired(string displayText, out string paymentCode)` | Requests a payment code. |
| `bool VatAmountRequired(string displayText, out decimal vatAmount)` | Requests a VAT amount. |
| `bool LoyaltyCardPresented(string cardNumber, out bool useForPayment)` | Requests a loyalty-card handling decision. |
| `bool CheckDccOnOriginalTransaction(string displayText, out bool dccWasUsed)` | Requests DCC confirmation during eligible refund flows. |
| `void ParameterDownloadAvailable(string displayText, out bool permitDownload)` | Requests approval to start parameter download. |
| `void Log(LogLevel level, string text)` | Receives wrapper and terminal log entries. |

## Logging and Support Functions

| Function | Purpose |
| --- | --- |
| `CleanAllLogFiles()` | Deletes the wrapper-managed trace log files. |
| `StartNewLogFile()` | Starts a fresh trace log file and rotates older logs. |
| `StopLogFileTemporarily()` | Temporarily stops file logging until the next log write resumes it. |
| `Close()` | Closes internal background components and releases resources. |

## Event and Notification Delegates

| Delegate or handler | Purpose |
| --- | --- |
| `LinkStatus` | Reports connection state changes. |
| `BusyStatus` | Reports terminal busy-state changes. |
| `CardStatus` | Reports card inserted or removed state. |
| `CardAccepted` | Reports accepted-card details such as masked PAN. |
| `RawMessageHandler` | Receives raw EPAS messages for diagnostics. |

## Usage Notes

- The .NET wrapper is synchronous on transaction calls and uses `out` parameters for typed responses.
- `ApiResult.OK` indicates transport and parsing success, not transaction approval.
- The callback and status surface is broad enough that many production integrations can keep almost all terminal-facing logic outside the transaction call sites.
- The .NET wrapper still exposes some support helpers that are not yet mirrored in Swift, mainly around a few lower-level diagnostics utilities.

## Related Types

- [Request and Response Models](request-response-models)
- [Enumerations](enumerations)
- [Operating Parameters](operating-parameters)
- [.NET Library](dotnet)

### Java Function Reference {#java-function-reference-frontend-content-docs-ecl-java-function-reference-md}

**Source:** `frontend/content/docs/ECL/java-function-reference.md`
**Description:** Method-level reference for the Java EPAS Client Library wrapper.

```yaml
title: "Java Function Reference"
lastUpdated: "2026-05-19"
description: "Method-level reference for the Java EPAS Client Library wrapper."
type: "page"
```

## Java Function Reference

The Java wrapper exposes its operational surface through `se.westpay.epas.connections.classes.EpasClient`, `IClientApp`, `ApiDefinitions`, and related request or response models.

## Construction and Core Surface

| Member | Purpose |
| --- | --- |
| `new EpasClient(IClientApp app)` | Creates one client instance for one terminal integration context. |
| `setParameter(ApiDefinitions.AppParamIds appParamId, Object parameterValue)` | Sets application-level wrapper parameters before use. |
| `complete()` | Finalises parameter chaining and activates the configured settings. |

## Session and Connection Functions

| Function | Purpose |
| --- | --- |
| `connectNetwork(ApiDefinitions.TerminalNetworkConnection connectionDetails, Object... objects)` | Connects the ECR to the terminal over TCP or IP. |
| `disconnect()` | Closes the terminal connection. |
| `login(ApiDefinitions.TerminalEnvironment environment)` | Logs in to the terminal using environment and backend host details. |
| `logout()` | Logs out the current terminal session. |

## Purchase and Payment Functions

| Function | Purpose |
| --- | --- |
| `purchase(ApiDefinitions.PurchaseTransactionAmounts transactionAmounts)` | Runs a standard purchase using amount plus optional cashback. |
| `purchase(double purchaseAmount, String paymentMethod)` | Runs an alternative payment method purchase when supported. |
| `purchase(PurchaseRequest purchaseRequest)` | Runs a purchase using the full request model. |
| `purchaseBeforeAmount()` | Starts a purchase before the final amount is known. |
| `sendPurchaseAmounts(ApiDefinitions.PurchaseTransactionAmounts purchaseAmount)` | Completes a pre-amount purchase by supplying the final amounts. |
| `refund(double refundAmount)` | Runs a simple refund by amount. |
| `refund(RefundRequest refundRequest)` | Runs a refund using the full refund model. |
| `cashAdvance(double purchaseAmount)` | Runs a cash advance transaction. |
| `reversal(String transactionReference)` | Reverses the latest matching transaction when permitted. |
| `getLastTransaction(String terminalId)` | Retrieves the most recent transaction details from the terminal. |
| `requestTransactionAbort()` | Sends a best-effort abort request for the active transaction. |
| `sendCustomerInquiry(CustomerInquiryRequest request)` | Shows a customer inquiry dialogue on the terminal and returns the customer selection. |
| `abortCustomerInquiry()` | Aborts the currently active customer inquiry dialogue. |

## Terminal Control and Administration

| Function | Purpose |
| --- | --- |
| `enableCardReaders(boolean enable, ApiDefinitions.EnableCardReaderOptions cardReaderOptions)` | Opens or closes terminal card readers outside an active transaction. |
| `requestPrint(String data, String output)` | Requests terminal-side printing using text or XHTML output format. |
| `requestAdministrativeOperation(ApiDefinitions.AdminOperation operation)` | Requests an administrative terminal flow such as host login, parameter update, or print configuration. |
| `sendRawXml(String xml)` | Sends raw EPAS XML directly to the terminal and returns only the API result. |
| `sendRawXmlWithResult(String xml)` | Sends raw EPAS XML directly to the terminal and also returns the raw terminal result text. |
| `close()` | Closes the wrapper and underlying terminal integration resources. |

The current Java wrapper also supports the same business flows as the .NET wrapper through its underlying EPAS operations, even where the wrapper groups some implementation details differently from Swift.

## Client Callback Interface

The Java wrapper uses `IClientApp` for operational callbacks and notification enablement.

### Required and operational callbacks

| Signature | Purpose |
| --- | --- |
| `void Display(String text)` | Shows cashier-facing text from the terminal. |
| `void PrintReceipt(ReceiptData receipt)` | Receives merchant and cardholder receipts. |
| `void PrintReport(String report)` | Receives report text. |
| `Pair<Boolean, Boolean> VerifySignature(String displayText)` | Requests signature approval or rejection. |
| `Pair<Boolean, Boolean> ForceFallback(String displayText)` | Requests fallback approval or rejection. |
| `Pair<Boolean, String> HandleVoiceReferral(String displayText)` | Requests a voice-referral approval code. |
| `Pair<Boolean, String> PaymentCodeRequired(String displayText)` | Requests a payment code. |
| `Pair<Boolean, Double> VatAmountRequired(String displayText)` | Requests a VAT amount. |
| `Pair<Boolean, Boolean> LoyaltyCardPresented(String cardNumber)` | Requests a loyalty-card handling decision. |
| `Pair<Boolean, Boolean> CheckDccOnOriginalTransaction(String displayText)` | Requests DCC confirmation during eligible refund flows. |
| `boolean ParameterDownloadAvailable(String displayText)` | Requests approval to start parameter download. |
| `void Log(ApiDefinitions.LogLevel level, String text)` | Receives wrapper and terminal log entries. |

## Settings and Support Functions

| Function | Purpose |
| --- | --- |
| `setParameter(ApiDefinitions.AppParamIds appParamId, Object parameterValue)` | Sets wrapper application parameters such as timers and size limits. |
| `complete()` | Finalises parameter chaining and applies settings before operational use. |
| `stopLogFileTemporarily()` | Temporarily stops file logging until logging resumes automatically. |
| `cleanAllLogFiles()` | Deletes stored trace log files. |
| `startNewLogFile()` | Starts a new trace log file and rotates older files. |

## Notification Controls and Callbacks

### Notification enablement methods

| Function | Purpose |
| --- | --- |
| `IsRawMessageHandlerEnabled()` | Enables or disables raw EPAS message diagnostics. |
| `IsCardAcceptedNotificationEnabled()` | Enables or disables accepted-card callbacks. |
| `IsCardActionNotificationEnabled()` | Enables or disables card inserted or removed callbacks. |
| `IsBusyStatusNotificationEnabled()` | Enables or disables busy-state callbacks. |

### Notification callback methods

| Function | Purpose |
| --- | --- |
| `CardActionNotification(boolean cardInserted)` | Reports card inserted or removed state. |
| `CardAcceptedNotification(ApiDefinitions.CardAcceptedEventArgs args)` | Reports accepted-card details such as masked PAN. |
| `BusyStatusNotification(boolean state)` | Reports terminal busy-state changes. |
| `LinkStatusNotification(boolean state)` | Reports connection state changes. |
| `EpasMessageReceiver(String message)` | Receives raw EPAS XML for diagnostics. |

## Usage Notes

- The Java wrapper typically returns `Pair<ApiResult, T>` rather than using `out` parameters.
- Parameter setup and `complete()` are part of the public integration surface and should be documented alongside connection and transaction flows.
- Notification enablement flags are part of the effective public API because they control whether the callback methods are used at runtime.
- The Java wrapper exposes more diagnostic and support-oriented helper functions than the current Swift wrapper, especially around raw XML response capture and some parameter controls.

## Related Types

- [Request and Response Models](request-response-models)
- [Enumerations](enumerations)
- [Operating Parameters](operating-parameters)
- [Java Library](java)

### Swift Function Reference {#swift-function-reference-frontend-content-docs-ecl-swift-function-reference-md}

**Source:** `frontend/content/docs/ECL/swift-function-reference.md`
**Description:** Method-level reference for the Swift EPAS Client Library wrapper.

```yaml
title: "Swift Function Reference"
lastUpdated: "2026-05-20"
description: "Method-level reference for the Swift EPAS Client Library wrapper."
type: "page"
```

## Swift Function Reference

The Swift wrapper exposes its operational surface through the `EpasClient` actor, the `EpasClientDelegate` protocol, and the public request or response models in the Swift package.

## Construction and Core Surface

| Member | Purpose |
| --- | --- |
| `init(delegate: EpasClientDelegate? = nil, operatingParameters: OperatingParameters = OperatingParameters(), logHandler: EpasLogHandler? = ConsoleLogHandler())` | Creates one client instance for one terminal integration context. |
| `setDelegate(_:)` | Replaces or clears the delegate used for callbacks and notifications. |
| `setOperatingParameters(_:)` | Updates runtime operating parameters such as currency, tip behavior, card-removal handling, and XML logging. |
| `currentOperatingParameters()` | Returns the currently active operating parameters snapshot. |
| `setNotificationOptions(_:)` | Updates optional notification enablement flags for raw-message, card-accepted, card-action, and busy-state callbacks. |
| `currentNotificationOptions()` | Returns the currently active notification enablement flags. |
| `cleanAllLogFiles()` | Deletes the wrapper-managed trace log files from the configured storage directory. |
| `startNewLogFile()` | Starts a fresh trace log file and rotates older logs. |
| `stopLogFileTemporarily()` | Temporarily stops file logging until the next log write resumes it automatically. |
| `enableLogPart(_:)` | Enables one trace log category for file logging. |
| `disableLogPart(_:)` | Disables one trace log category for file logging. |
| `enableAllLogParts()` | Enables all trace log categories for file logging. |
| `disableAllLogParts()` | Disables all trace log categories for file logging. |
| `ConsoleLogHandler` | Default log handler that prints wrapper log messages. |
| `EpasLogHandler` | Protocol for custom log sinks. |

## Session and Connection Functions

| Function | Purpose |
| --- | --- |
| `connect(_ connection: TerminalNetworkConnection) async throws` | Connects the client to the terminal over TCP or IP. |
| `connect(_ connection: TerminalNetworkConnection, forceReconnect: Bool) async throws` | Connects to the terminal and optionally forces an existing connection to be torn down first. |
| `disconnect() async -> ApiResult` | Closes the terminal connection and resets runtime state. |
| `close() async` | Convenience shutdown helper that closes the active terminal connection and clears runtime state. |
| `login(_ environment: TerminalEnvironment) async throws -> LoginResponse` | Logs in using terminal and backend environment data. |
| `logout() async throws -> LogoutResponse` | Logs out the current terminal session. |
| `status() -> ClientStatus` | Returns the current client-side connection and terminal status snapshot. |

## Purchase and Payment Functions

| Function | Purpose |
| --- | --- |
| `purchase(_ request: PurchaseRequest) async throws -> TransactionResponse` | Runs a purchase using the full request model. |
| `purchase(_ transactionAmounts: PurchaseTransactionAmounts) async throws -> TransactionResponse` | Runs a purchase using amount plus cashback style input. |
| `purchase(_ transactionAmounts: PurchaseTransactionAmounts, paymentMethod: String, terminalId: String? = nil) async throws -> TransactionResponse` | Runs an alternative-payment purchase using amount-model input. |
| `purchase(_ purchaseAmount: Decimal) async throws -> TransactionResponse` | Runs a simple amount-only purchase. |
| `purchase(_ purchaseAmount: Decimal, paymentMethod: String, terminalId: String? = nil, merchantCategoryCode: Int? = nil) async throws -> TransactionResponse` | Runs a simple alternative-payment purchase, for example a Swish-style flow. |
| `purchaseBeforeAmount() async throws -> TransactionResponse` | Starts a purchase before the final amount is known. |
| `sendPurchaseAmounts(_ transactionAmounts: PurchaseTransactionAmounts) async throws -> ApiResult` | Completes a pre-amount purchase by supplying the final amounts. |
| `refund(_ request: RefundRequest) async throws -> TransactionResponse` | Runs a refund using the full refund model. |
| `refund(_ amount: Decimal) async throws -> TransactionResponse` | Runs a simple refund by amount. |
| `refund(_ amount: Decimal, paymentMethod: String, reference: String, terminalId: String? = nil, merchantCategoryCode: Int? = nil) async throws -> TransactionResponse` | Runs an alternative-payment refund using the method name and original transaction reference. |
| `reverseLastTransaction(_:transactionTerminalId:) async throws -> TransactionResponse` | Reverses the latest matching transaction when allowed. |
| `cashAdvance(_ amount: Decimal) async throws -> TransactionResponse` | Runs a cash advance transaction. |
| `getLastTransaction(_ terminalId: String) async throws -> LastTransactionResponse` | Retrieves the most recent transaction details from the terminal. |
| `abort() async throws` | Sends a best-effort abort request for the active transaction. |

## Terminal Control and Diagnostics

| Function | Purpose |
| --- | --- |
| `enableCardReaders(_ enable: Bool, _ options: EnableCardReaderOptions = ...) async throws -> EnableReadersResponse` | Opens or closes terminal card readers outside an active transaction. |
| `requestAdministrativeOperation(_ operation: AdminOperation) async throws -> AdminResponse` | Requests host login, configuration print, or parameter update. |
| `sendRawXml(_ xml: String) async throws -> ApiResult` | Sends raw EPAS XML using the normal framed transport for diagnostics or parity testing. |
| `sendRawXmlWithResult(_ xml: String) async throws -> String?` | Sends raw EPAS XML and returns the terminal's raw XML response when the message expects a service reply. |
| `sendCustomerInquiry(_ request: CustomerInquiryRequest) async throws -> CustomerInquiryResponse` | Shows a customer inquiry dialogue on the terminal and returns the customer selection. |
| `abortCustomerInquiry() async throws -> ApiResult` | Aborts the currently active customer inquiry dialogue. |
| `requestPrint(_ request: PrintRequest) async throws -> PrintResponse` | Requests terminal-side printing using a structured print request. |

## Remaining Helper Gaps

The Swift wrapper now exposes the core logging helpers as well as the main payment and terminal-management surface. The remaining wrapper-level gaps are narrower and mostly support-oriented:

| Function family | Status in Swift |
| --- | --- |
| Explicit close or shutdown helper | Present through `close()`. |

## Delegate Callbacks

### Display, printing, logging, and status

| Function | Purpose |
| --- | --- |
| `display(text:)` | Shows cashier-facing terminal text. |
| `printReceipt(receipt:)` | Receives structured merchant or cardholder receipt data. |
| `printReport(report:)` | Receives report text. |
| `cardAccepted(args:)` | Receives accepted-card details such as masked PAN and alias data. |
| `log(level:text:)` | Receives wrapper and terminal log messages. |
| `linkStatusChanged(isConnected:)` | Reports connection state changes. |
| `busyStatusChanged(isBusy:)` | Reports terminal busy-state changes. |
| `cardStatusChanged(isInserted:)` | Reports card inserted or removed state. |
| `epasMessageReceived(message:)` | Receives raw EPAS XML or message text for diagnostics. |

### Cashier decision callbacks

| Function | Purpose |
| --- | --- |
| `verifySignature(displayText:)` | Requests a yes or no signature decision. |
| `forceFallback(displayText:)` | Requests a yes or no fallback decision. |
| `handleVoiceReferral(displayText:)` | Requests a voice referral approval code. |
| `paymentCodeRequired(displayText:)` | Requests a payment code. |
| `vatAmountRequired(displayText:)` | Requests VAT or sales tax amount input. |
| `loyaltyCardPresented(cardNumber:)` | Requests a decision for a presented loyalty card. |
| `checkDccOnOriginalTransaction(displayText:)` | Requests confirmation of prior DCC usage. |
| `parameterDownloadAvailable(displayText:)` | Requests approval to perform parameter download. |

## Usage Notes

- The Swift wrapper uses `async` or `await` and `throws` instead of `ApiResult + out parameter` or `Pair<ApiResult, T>`.
- `ClientStatus` is a pollable snapshot, while the delegate methods are the event-driven surface.
- `NotificationOptions` can be used to narrow optional callback traffic in integrations that do not want all notification categories enabled.
- The wrapper keeps XML framing, socket handling, receipts, and callback routing inside the SDK so integrators can stay at the business-flow level in normal use.
- The remaining parity gap is now mainly in a few lower-level convenience APIs and deeper support-surface details rather than in payment, customer-dialogue, raw XML handling, or log-file management flows.

## Related Types

- [Request and Response Models](request-response-models)
- [Enumerations](enumerations)
- [Operating Parameters](operating-parameters)
- [Swift Library](swift)

## Notable Enum Coverage

- `ApiResult` includes `ErrorResponseTimeout`
- `AdminOperation` includes `HostLogin`, `UpdateParameters`, `PrintConfiguration`, `ModeSwitch`, and `StartSwish`

### Enumerations {#enumerations-frontend-content-docs-ecl-enumerations-md}

**Source:** `frontend/content/docs/ECL/enumerations.md`
**Description:** Important EPAS Client Library enums for results, receipt interpretation, reader control, and terminal behaviour.

```yaml
title: "Enumerations"
lastUpdated: "2026-05-19"
description: "Important EPAS Client Library enums for results, receipt interpretation, reader control, and terminal behaviour."
type: "page"
```

## Enumerations

This page lists the enums that developers most often need to look up while integrating the EPAS wrappers. It focuses on operational meaning rather than language-specific syntax.

## API Result

`ApiResult` describes whether the wrapper was able to send, receive, and parse the request correctly.

| Value | Meaning |
| --- | --- |
| `OK` / `ok` | The request was sent and the response was parsed. This does not by itself mean the payment was approved. |
| `ErrorInvalidParameter` | A supplied argument or model value was invalid. |
| `ErrorConnectionFailure` | The wrapper could not connect to the terminal. |
| `ErrorNotConnected` | The operation requires an active terminal connection. |
| `ErrorCommunicationsFailure` | The request or response exchange failed on the transport layer. |
| `ErrorLibraryFailure` | An internal wrapper failure occurred. |
| `ErrorParseFailure` | The terminal response could not be parsed. |

## Error Conditions

`.NET` and `Java` expose `ErrorConditions`. The Swift wrapper exposes the corresponding `ErrorCondition`.

| Value | Meaning |
| --- | --- |
| `None` / `none` | The request was processed successfully. |
| `Aborted` / `aborted` | The request was aborted by a prior abort command. |
| `Busy` / `busy` | The system is busy and cannot accept the request now. |
| `Cancel` / `cancel` | The cardholder cancelled on the terminal. |
| `DeviceOut` / `deviceOut` | A terminal device is out of order. |
| `InProgress` / `inProgress` | A conflicting operation is still in progress. |
| `LoggedOut` / `loggedOut` | The terminal is not logged in. |
| `MessageFormat` / `messageFormat` | The terminal rejected the message format or a required field. |
| `NotAllowed` / `notAllowed` | The requested operation is not allowed in the current context. |
| `NotFound` / `notFound` | A referenced transaction or resource was not found. |
| `PaymentRestriction` / `paymentRestriction` | The proposed card or payment method cannot be used for the requested payment. |
| `Refusal` / `refusal` | The payment was refused by host or card rules. |
| `UnavailableDevice` / `unavailableDevice` | Required hardware is unavailable. |
| `UnavailableService` / `unavailableService` | The requested service is not supported or not configured. |
| `InvalidCard` / `invalidCard` | The presented card cannot be processed by the terminal configuration. |
| `UnreachableHost` / `unreachableHost` | The host could not be reached or did not answer in time. |
| `WrongPIN` / `wrongPIN` | PIN verification failed. |
| `PrinterPaperOut` / `printerPaperOut` | Printer paper is out. |
| `PrinterFailure` / `printerFailure` | The terminal printer has a technical problem. |

## Receipt and Card Interpretation Enums

These enums are especially important when printing receipts, storing audit data, or interpreting `LastTransactionResponse`.

### EntryMethod

| Value | Code | Meaning |
| --- | --- | --- |
| `ChipInserted` / `CHIP_INSERTED` | `C` | The card was inserted into the chip reader. |
| `Swiped` / `SWIPED` | `D` | The card was swiped. |
| `Manual` / `MANUAL` | `T` | Card data was entered manually. |
| `Contactless` / `CONTACTLESS` | `K` | The card was tapped contactlessly. |
| `Unknown` / `UNKNOWN` | `?` | An unknown or future entry method. |

### VerificationMethod

| Value | Code | Meaning |
| --- | --- | --- |
| `Signature` / `SIGNATURE` | `@` | Cardholder was verified by signature. |
| `PINOnline` / `PIN_ONLINE` | `A` | Cardholder was verified by online PIN. |
| `PINOffline` / `PIN_OFFLINE` | `a` | Cardholder was verified by offline PIN. |
| `NoVerification` / `NO_VERIFICATION` | `-` | No cardholder verification was performed. |
| `NoCVM` / `NO_CVM` | `/` | The terminal applied a no-CVM rule. |
| `CVMFailed` / `CVM_FAILED` | `space` | Cardholder verification failed. |
| `Combined` / `COMBINED` | `b` | Combined signature and PIN rule. |
| `ConsumerDevice` / `CONSUMER_DEVICE` | `%` | Verification happened on a consumer device such as a phone. |

### AuthorisationChannel

| Value | Code | Meaning |
| --- | --- | --- |
| `Online` / `ONLINE` | `1` | The transaction was authorised online. |
| `Offline` / `OFFLINE` | `2` | The transaction was authorised offline. |
| `Phone` / `PHONE` | `4` | The transaction was authorised by phone. |
| `None` / `NONE` | `5` | The transaction was not authorised. |
| `DeclinedBeforeAuth` / `DECLINED_BEFORE_AUTH` | `-` | The transaction was declined before authorisation was attempted. |

### AuthorisingEntity

| Value | Code | Meaning |
| --- | --- | --- |
| `DPC0` / `DPC0` | `0` | Authorised by DPC. |
| `LocalDevice` / `LOCAL_DEVICE` | `1` | Authorised locally in the terminal. |
| `DPC3` / `DPC3` | `3` | Authorised by DPC. |
| `DPC4` / `DPC4` | `4` | Authorised by DPC. |
| `CardIssuer` / `CARD_ISSUER` | `5` | Authorised by the issuer. |
| `InterchangeInterface` / `INTERCHANGE_INTERFACE` | `6` | Authorised by an interchange interface. |
| `InterchangeVisaEpss` / `INTERCHANGE_VISA_EPSS` | `7` | Authorised by interchange or scheme network. |
| `Merchant` / `MERCHANT` | `9` | Authorised by the merchant or acquiring host. |
| `ManualEntry` / `MANUAL_ENTRY` | `M` | Approval code was entered manually. |
| `DeclinedBeforeAuth` / `DECLINED_BEFORE_AUTH` | `-` | Declined before authorisation was attempted. |

## Transaction and Receipt Enums

### TransactionType

| Value | Meaning |
| --- | --- |
| `Unknown` / `unknown` | Unknown or future transaction type. |
| `Purchase` / `purchase` | Standard purchase transaction. |
| `Refund` / `refund` | Refund or return transaction. |
| `CashAdvance` / `cashAdvance` | Cash advance transaction. |
| `PurchaseReversal` / `purchaseReversal` | Reversal of a purchase. |
| `RefundReversal` / `refundReversal` | Reversal of a refund. |

### ReceiptVersion

| Value | Meaning |
| --- | --- |
| `Merchant` / `merchant` | Merchant copy of the receipt. |
| `Cardholder` / `cardholder` | Cardholder copy of the receipt. |

### TransactionOutcome

| Value | Meaning |
| --- | --- |
| `Approved` / `approved` | The transaction was approved. |
| `Declined` / `declined` | The transaction was declined. |
| `Cancelled` / `cancelled` | The transaction was cancelled. |

## Reader and Administration Enums

### ServiceEnableType

| Value | Meaning |
| --- | --- |
| `None` / `none` | No explicit type selected. Wrappers may fall back to payment behaviour. |
| `Payment` / `payment` | Enable or disable payment intake. |
| `Refund` / `refund` | Enable or disable refund intake. |

### AdminOperation

The current Swift wrapper exposes these administrative operations directly:

| Value | Meaning |
| --- | --- |
| `hostLogin` | Perform host logon or authorisation-server logon. |
| `printConfiguration` | Ask the terminal to print its configuration. |
| `updateParameters` | Trigger a parameter or configuration update. |

## CurrencyCodes

The .NET and Java wrappers define a large ISO 4217 currency enumeration. In everyday EPAS integrations, the most common values are:

| Value | ISO Numeric Code |
| --- | --- |
| `SEK` | `752` |
| `EUR` | `978` |
| `USD` | `840` |
| `NOK` | `578` |
| `DKK` | `208` |
| `GBP` | `826` |

Use the official generated API reference when you need the full enumeration list.

### Request and Response Models {#request-and-response-models-frontend-content-docs-ecl-request-response-models-md}

**Source:** `frontend/content/docs/ECL/request-response-models.md`
**Description:** Lookup reference for the main EPAS Client Library request, response, and data models.

```yaml
title: "Request and Response Models"
lastUpdated: "2026-05-19"
description: "Lookup reference for the main EPAS Client Library request, response, and data models."
type: "page"
```

## Request and Response Models

This page summarises the most important models across the wrappers and what they are used for.

## Connection and Session Models

### TerminalNetworkConnection

Defines how the wrapper connects to the terminal.

| Field | Purpose |
| --- | --- |
| Terminal endpoint | Terminal IP address and port. |
| `UseKeepAlive` / `useKeepAlive` | Controls socket keepalive behaviour. |

### TerminalEnvironment

Defines the login context for the terminal session.

| Field | Purpose |
| --- | --- |
| Terminal ID | The primary terminal identifier. |
| Store ID | Store or merchant-side logical store identifier. |
| Workstation ID | Identifies the ECR workstation and is required in many EPAS flows. |
| Secondary terminal IDs | Additional terminal IDs where the solution uses them. |
| Configuration server | Backend endpoint for configuration. |
| Authorisation server | Backend endpoint for host or authorisation traffic. |
| Operator ID | Cashier or operator identity. |
| Language | ECR or terminal language code. |

## Transaction Request Models

### PurchaseTransactionAmounts

Used for the normal purchase call and for pre-amount completion.

| Field | Purpose |
| --- | --- |
| Purchase amount | Base purchase amount. |
| Cashback amount | Cashback requested as part of the transaction. |
| Merchant category code | MCC when the solution populates it explicitly. |

### PurchaseRequest

Full purchase request model used when a simple amount is not enough.

| Field | Purpose |
| --- | --- |
| Amount | Base amount. |
| Cashback amount | Optional cashback. |
| Payment method | Alternative payment method such as Swish when supported. |
| Terminal ID | Optional terminal override for multi-terminal scenarios. |
| Merchant category code | MCC override where needed. |

### RefundRequest

Used when refund logic needs more than a plain amount.

| Field | Purpose |
| --- | --- |
| Amount | Refund amount. |
| Payment method | Alternative payment method for non-card refund flows. |
| Reference | Original transaction reference, especially important for alternative methods. |
| Terminal ID | Optional source terminal override. |
| Merchant category code | MCC override where needed. |

### EnableCardReaderOptions

Used with enable or disable reader operations.

| Field | Purpose |
| --- | --- |
| `NotifyOnCancel` / `notifyOnCancel` | Whether a cancellation should surface reader-state notification back to the ECR. |
| `TransactionType` / `transactionType` | Whether the reader is opened for payment, refund, or default behaviour. |

## Response Models

### LoginResponse

Returned by login and indicates whether the terminal session is ready.

| Field | Purpose |
| --- | --- |
| Logged in flag | Whether login succeeded. |
| Error condition | Terminal-side failure category when login failed. |
| Additional information | Free-text explanation from the terminal or wrapper. |
| Feature versions | Feature-version map where the wrapper exposes it. |

### LogoutResponse

Returned when the session is explicitly logged out.

| Field | Purpose |
| --- | --- |
| Logged out flag | Whether logout succeeded. |
| Error condition | Terminal-side failure category. |
| Additional information | Diagnostic text when available. |

### TransactionResponse

The standard result model for purchase, refund, reversal, and cash advance.

| Field | Purpose |
| --- | --- |
| Approved | Whether the transaction was approved. |
| Transaction reference | Reference used for reporting, matching, and reversals. |
| Final amount | Final approved amount including tip, cashback, or add-ons. |
| Error condition | Failure category when not approved. |
| Additional information | Human-readable terminal information. |

### LastTransactionResponse

Returned by last-transaction lookups and recovery workflows.

| Area | Typical contents |
| --- | --- |
| Result | Approved flag, final amount, error condition, additional info. |
| Transaction | Type, timestamp, reference, currency, alternative method, base amount, cashback, VAT, tip, and charges. |
| Merchant | Merchant name, address, city, zip, phone, organisation number. |
| Card | Merchant PAN, customer PAN, card name, and related card summary data. |
| Receipts | Merchant and customer receipt text where exposed. |

The Swift wrapper currently exposes a partial but useful last-transaction model and can be expanded further toward .NET and Java parity.

### EnableReadersResponse

Returned when card readers are opened or closed.

| Field | Purpose |
| --- | --- |
| Successful | Whether the command succeeded. |
| Open card readers | Whether the request represented opening rather than closing. |
| Error condition | Terminal-side failure category. |
| Additional information | Diagnostic text if present. |

### AdminResponse

Returned by administrative flows such as host login, print configuration, or parameter update.

| Field | Purpose |
| --- | --- |
| Successful | Whether the administrative command succeeded. |
| Error condition | Failure category when it did not. |
| Additional information | Diagnostic or terminal text. |

## Receipt Models

### ReceiptData

Receipt callbacks deliver structured data rather than a plain text block.

| Field | Purpose |
| --- | --- |
| Version | Merchant or cardholder copy. |
| Outcome | Approved, declined, or cancelled transaction outcome. |
| Reference number | Receipt-side reference number. |
| Terminal ID | Terminal that produced the receipt. |
| Operator ID | Operator or cashier context. |
| Timestamp | Receipt timestamp. |
| Raw XML | Original print request XML where exposed. |
| Structured fields | Label, value, and explanation tuples for formatting or UI display. |

### ReceiptField

Used in the Swift wrapper's receipt presentation model.

| Field | Purpose |
| --- | --- |
| Label | Field label or heading. |
| Value | Receipt value. |
| Explanation | Human-oriented explanation of what the field means. |

## Callback Support Models

### CardAcceptedEventArgs

Used when the terminal notifies the ECR that a payment card has been accepted.

| Field | Purpose |
| --- | --- |
| Masked card number | PAN masked to a safe display format. |
| Card number alias | Alias or token-like card identifier where supported. |
| Card number alias 2 | Optional second alias when supplied by the terminal. |

### Swift callback result wrappers

| Type | Purpose |
| --- | --- |
| `BooleanCallbackResult` | Boolean answer plus `handled` flag. |
| `TextCallbackResult` | String answer plus `handled` flag. |
| `DecimalCallbackResult` | Decimal answer plus `handled` flag. |

### Callbacks and Notifications {#callbacks-and-notifications-frontend-content-docs-ecl-callbacks-and-notifications-md}

**Source:** `frontend/content/docs/ECL/callbacks-and-notifications.md`
**Description:** Reference overview of callback contracts and terminal notifications in the EPAS Client Library wrappers.

```yaml
title: "Callbacks and Notifications"
lastUpdated: "2026-05-19"
description: "Reference overview of callback contracts and terminal notifications in the EPAS Client Library wrappers."
type: "page"
```

## Callbacks and Notifications

The EPAS wrappers are not just request or response APIs. A large part of the public surface is callback-driven. This page complements the integration guide by listing the callback families and what they mean.

## Core Operational Callbacks

These callbacks are part of the normal transaction lifecycle.

| Callback | Purpose |
| --- | --- |
| Display | Show cashier-facing text from the terminal. |
| Print receipt | Receive structured merchant and cardholder receipts. |
| Print report | Receive report output as plain text. |
| Verify signature | Ask whether the cashier accepts the signature. |
| Handle voice referral | Collect an approval code during voice referral. |
| Payment code required | Collect a payment code from cashier or operator. |
| VAT amount required | Collect VAT or sales tax amount when the terminal requires it. |
| Loyalty card presented | Decide how to handle a presented loyalty card. |
| Check DCC on original transaction | Confirm whether a prior transaction used DCC. |
| Parameter download available | Permit or defer a terminal parameter update. |
| Log | Receive wrapper and terminal log messages. |

## Status and Notification Callbacks

These callbacks keep the ECR UI and diagnostics aligned with the terminal state.

| Notification | Purpose |
| --- | --- |
| Link status | Connection up or down between ECR and terminal. |
| Busy status | Long-running terminal work such as download or service state. |
| Card action | Card inserted or removed. |
| Card accepted | Card accepted by terminal, often with masked PAN details. |
| Raw message | Raw EPAS message received for support or diagnostics use. |

## Swift Delegate Shape

The Swift wrapper uses `EpasClientDelegate` on the main actor.

### UI and printing

```swift
func display(text: String)
func printReceipt(receipt: ReceiptData)
func printReport(report: String)
func log(level: LogLevel, text: String)
```

### Cashier decision callbacks

```swift
func verifySignature(displayText: String) async -> BooleanCallbackResult?
func forceFallback(displayText: String) async -> BooleanCallbackResult?
func handleVoiceReferral(displayText: String) async -> TextCallbackResult?
func paymentCodeRequired(displayText: String) async -> TextCallbackResult?
func vatAmountRequired(displayText: String) async -> DecimalCallbackResult?
func loyaltyCardPresented(cardNumber: String) async -> BooleanCallbackResult?
func checkDccOnOriginalTransaction(displayText: String) async -> BooleanCallbackResult?
func parameterDownloadAvailable(displayText: String) async -> Bool
```

### Terminal status and diagnostics

```swift
func linkStatusChanged(isConnected: Bool)
func busyStatusChanged(isBusy: Bool)
func cardStatusChanged(isInserted: Bool)
func epasMessageReceived(message: String)
```

## Design Notes

- Callback handlers should return quickly.
- UI prompts should be marshalled to the correct UI thread or actor.
- Even after an abort request, final receipts and responses may still arrive.
- Receipt callbacks may happen more than once per transaction.
- Raw-message callbacks should normally be enabled only in diagnostics or support scenarios.

For behavioural examples, see [Client Callbacks](client-callbacks).

### Operating Parameters {#operating-parameters-frontend-content-docs-ecl-operating-parameters-md}

**Source:** `frontend/content/docs/ECL/operating-parameters.md`
**Description:** Operational settings that influence transaction behaviour, logging, and runtime integration details.

```yaml
title: "Operating Parameters"
lastUpdated: "2026-05-20"
description: "Operational settings that influence transaction behaviour, logging, and runtime integration details."
type: "page"
```

## Operating Parameters

The wrappers expose operating parameters that influence transaction behaviour and diagnostics independently of the terminal's business result.

## Common Behavioural Parameters

### EnableTip

Controls whether tipping is enabled in purchase requests.

- Tipping must also be enabled in terminal configuration.
- This setting is often more useful for disabling tip than enabling it.

### TransactionCurrency

Defines the ISO 4217 currency to be sent in transaction messages.

- It must normally match the terminal configuration.
- In multi-currency configurations it must be one of the currencies the terminal supports.

### WaitForCardRemoval

Controls whether the terminal should wait for an inserted chip card to be removed before reporting the final transaction response.

- `true` can reduce the chance that the customer leaves the card behind.
- `false` can make the transaction feel faster because the ECR receives the result earlier.
- Regardless of this flag, the terminal will not allow a new transaction until the card is taken.

### LogXmlMessages

When enabled, incoming and outgoing EPAS XML is logged with the ECR at debug level.

- Use this for diagnostics, support, and parity verification.
- Avoid leaving high-verbosity XML logging enabled unnecessarily in production.

## Log Storage

### StorageDirectory or storage directory helpers

The wrappers can persist trace data from the terminal to rotating log files.

Typical behaviour:

- `Tracelog.txt` is the most recent file.
- older files are rotated, for example `Tracelog_1.txt` through `Tracelog_9.txt`
- these logs are useful during support, failed transactions, and problematic card investigations

Use the language tabs below to compare the wrapper-specific storage and log-control surface.

### .NET

The .NET wrapper exposes `EpasClient.Options.StorageDirectory`.

### Java

The Java wrapper exposes helper methods on `OperatingParameters`, such as:

- `SetStorageDirectory(...)`
- `GetStorageDirectory()`
- `startNewLogFile()`
- `stopLogFileTemporarily()`
- `cleanAllLogFiles()`

It also exposes log-part controls:

- `enableLogPart(...)`
- `disableLogPart(...)`
- `enableAllLogParts()`
- `disableAllLogParts()`

### Swift

The Swift wrapper exposes:

- `OperatingParameters.storageDirectory`
- `OperatingParameters.enabledLogParts`
- `EpasClient.cleanAllLogFiles()`
- `EpasClient.startNewLogFile()`
- `EpasClient.stopLogFileTemporarily()`
- `EpasClient.enableLogPart(_:)`
- `EpasClient.disableLogPart(_:)`
- `EpasClient.enableAllLogParts()`
- `EpasClient.disableAllLogParts()`

This gives Swift parity for the rotating trace-log workflow in addition to delegate logging and XML diagnostics.

## Reader and Transaction Interaction

Operating parameters often interact with the visible runtime behaviour of:

- purchase transactions
- pre-amount flows
- receipt timing
- callback timing
- support logging

Because of this, parameter changes should be treated as integration-level behaviour changes, not just local configuration tweaks.

## Recommended Documentation Pattern

When documenting or testing a wrapper, record:

- whether tip is enabled
- which transaction currency is set
- whether wait-for-card-removal is enabled
- whether XML logging is enabled
- where logs are written

Those values explain a large share of behavioural differences between two otherwise identical integrations.

### Sample Apps {#sample-apps-frontend-content-docs-ecl-sampleecr-javadoc-md}

**Source:** `frontend/content/docs/ECL/sampleECR-javadoc.md`
**Description:** Partner-facing overview of the EPAS sample applications and where to obtain their source code.

```yaml
title: "Sample Apps"
lastUpdated: "2026-05-19"
description: "Partner-facing overview of the EPAS sample applications and where to obtain their source code."
type: "page"
```

## Sample Apps

The sample applications exist to help integrators validate terminal connectivity, login, transaction flows, callbacks, receipts, and diagnostics without first building a complete ECR integration.

For most partner-facing documentation, it is usually enough to provide:

- a short explanation of what each sample demonstrates
- where the sample source code can be obtained
- which wrapper or platform the sample belongs to

Detailed class-by-class sample documentation is usually more useful as internal support material than as top-level public navigation.

In this portal, the deep Java sample pages can remain in the content tree as support or agent material without being shown in the normal EPAS navigation.

## Available Samples

| Sample | Purpose | Source location in repository |
| --- | --- | --- |
| .NET Sample ECR | Windows-oriented sample for validating the .NET wrapper and terminal flows. | `SampleECR/` |
| Java Sample ECR | Java or JavaFX-oriented sample for validating the Java wrapper and terminal flows. | `java/sampleECR/` |
| Apple Sample ECR | macOS sample app for validating the Swift wrapper, callbacks, XML trace, receipts, and terminal display mirroring. | `apple/Sources/AppleSampleECR/` |

## Recommended Partner Delivery

For partner-facing delivery, the cleanest pattern is:

1. publish the sample source packages or repositories through the normal release channel
2. keep this page as the single public entry point
3. avoid exposing deep implementation pages unless there is a specific support need

If partners need the fuller wrapper deliveries, send them to [Library Downloads](sample-app-downloads).

## Why the Samples Exist

The sample apps are useful because they:

- verify wrapper parity during development
- expose terminal callbacks and receipts without a full POS implementation
- provide a support and troubleshooting baseline
- demonstrate UI patterns for prompts such as signature, VAT, voice referral, and DCC checks

## Internal Note

If deeper sample documentation is still useful for support tooling or an assistant agent, those pages can remain in the repository but be hidden from the main navigation.

### Library Downloads {#library-downloads-frontend-content-docs-ecl-sample-app-downloads-md}

**Source:** `frontend/content/docs/ECL/sample-app-downloads.md`
**Description:** Partner-facing download entry point for complete ECL wrapper deliveries.

```yaml
title: "Library Downloads"
lastUpdated: "2026-06-04"
description: "Partner-facing download entry point for complete ECL wrapper deliveries."
type: "page"
```

## Library Downloads

Use this page when the guided portal pages are not enough and you need the fuller ECL wrapper deliveries for implementation, support, or advanced reference work.

## Available Deliveries

| Library | Delivery format | Typical contents | Download |
| --- | --- | --- | --- |
| .NET ECL Library | `.dll` package | `EpasClientLibrary.dll`, wrapper surface, supporting types, and complete .NET delivery material. | [Request .NET package](mailto:support@westpay.com?subject=ECL%20.NET%20library%20package) |
| Java ECL Library | `.jar` package | `library-1.4.5.jar`, Java wrapper surface, support models, and complete Java delivery material. | [Request Java package](mailto:support@westpay.com?subject=ECL%20Java%20library%20package) |
| Swift ECL Library | Swift package delivery | Swift wrapper source or package delivery, request or response models, and Apple-platform support material. | [Request Swift package](mailto:support@westpay.com?subject=ECL%20Swift%20library%20package) |

## When To Use These Deliveries

Use the full wrapper deliveries when you need:

- language-specific implementation material beyond the curated portal pages
- complete function and support-type coverage for a wrapper
- a partner delivery package for local evaluation or support work

## Recommended Publishing Pattern

This page is the public entry point for complete wrapper deliveries. If you later publish direct partner download URLs, replace the request links above with the release URLs for `.NET`, `Java`, and `Swift`.

### LLMs.txt {#llms-txt-frontend-content-docs-ecl-llms-md}

**Source:** `frontend/content/docs/ECL/llms.md`
**Description:** AI-agent oriented index for the ECL documentation set.

```yaml
title: "LLMs.txt"
lastUpdated: "2026-06-05"
description: "AI-agent oriented index for the ECL documentation set."
type: "page"
```

## LLMs.txt

This page exposes the ECL-specific `llms.txt` companion file for AI agents and automation tooling.

Use the raw text file here:

- [ECL llms.txt](/ecl-llms.txt)

The file is scoped to the ECL documentation set and points agents to the most important integration, language, reference, and sample pages first.

### Sample ECR Core {#sample-ecr-core-frontend-content-docs-ecl-java-sampleecr-index-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr/index.md`
**Description:** Core Java Sample ECR components, including the IAppView callback interface, SampleECRController implementation, MainView entry point, and Version utility.

```yaml
title: "Sample ECR Core"
lastUpdated: "2026-05-15"
description: "Core Java Sample ECR components, including the IAppView callback interface, SampleECRController implementation, MainView entry point, and Version utility."
type: "page"
```

## Sample ECR Core Package

**Package:** `se.westpay.sampleecr`
**Module:** `se.westpay.sampleecr`

Core package containing the main ECR integration components: the `IAppView` callback interface that your application must implement, the `SampleECRController` reference implementation, the `MainView` JavaFX entry point, and the `Version` utility class.

---

## Interfaces

| Interface | Description |
| --- | --- |
| [IAppView](IAppView) | Callback interface the ECR application must implement to receive terminal events and handle interactive prompts |

---

## Classes

| Class | Description |
| --- | --- |
| [MainView](MainView) | JavaFX application entry point that bootstraps the sample ECR UI |
| [SampleECRController](SampleECRController) | Main controller that implements `IAppView` and drives all terminal operations |
| [Version](Version) | Provides the library version string |

### IAppView {#iappview-frontend-content-docs-ecl-java-sampleecr-iappview-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr/IAppView.md`
**Description:** Callback interface that the ECR application must implement to receive terminal events and handle interactive prompts.

```yaml
title: "IAppView"
lastUpdated: "2026-03-28"
description: "Callback interface that the ECR application must implement to receive terminal events and handle interactive prompts."
type: "page"
```

## Interface IAppView

**Package:** `se.westpay.sampleecr`
**Module:** `se.westpay.sampleecr`

```java
public interface IAppView
```

The central callback interface between the EPAS library and your ECR application. The library invokes methods on your `IAppView` implementation to deliver events (status updates, receipts, card notifications) and to request input from the operator (signature verification, VAT amount, voice referral, etc.).

**All Known Implementing Classes:** [`SampleECRController`](SampleECRController)

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `void` | `log(ApiDefinitions.LogLevel logLevel, String text)` | Receive a log entry from the library |
| `void` | `display(String text)` | Display a status message in the ECR UI |
| `void` | `printReceipt(ReceiptData receipt)` | Handle a receipt delivered by the terminal |
| `void` | `busyStatusNotification(boolean state)` | Notified when the terminal enters or leaves a busy state |
| `void` | `cardActionNotification(boolean cardInserted)` | Notified when a card is inserted or removed |
| `void` | `cardAcceptedNotification(CardAcceptedEventArgs args)` | Notified when the terminal accepts a payment card |
| `void` | `linkStatusNotification(boolean state)` | Notified when the terminal link comes up or goes down |
| `boolean` | `isRawMessageHandlerEnabled()` | Return `true` to receive raw EPAS XML messages |
| `void` | `epasMessageReceiver(String message)` | Receive a raw EPAS XML message (only when enabled) |
| `Pair<Boolean, Boolean>` | `verifySignature(String displayText)` | Ask the operator to verify a cardholder signature |
| `Pair<Boolean, Boolean>` | `forceFallback(String displayText)` | Ask the operator to confirm Magstripe fallback |
| `Pair<Boolean, Double>` | `vatAmountRequired(String displayText)` | Ask the cashier to enter the VAT amount |
| `Pair<Boolean, Boolean>` | `loyaltyCardPresented(String cardNumber)` | Handle a loyalty card presented at the terminal |
| `boolean` | `parameterDownloadAvailable(String displayText)` | Ask whether a parameter update should run now or be deferred |
| `Pair<Boolean, String>` | `handleVoiceReferral(String displayText)` | Perform a voice referral authorisation |
| `Pair<Boolean, String>` | `paymentCodeRequired(String displayText)` | Obtain a payment code from the cardholder |
| `Pair<Boolean, Boolean>` | `checkDccOnOriginalTransaction(String displayText)` | Ask whether DCC was used on the original purchase |

---

## Method Detail

### log

```java
void log(se.westpay.epas.services.ApiDefinitions.LogLevel logLevel, String text)
```

Provides a logging function that the EPAS library can use to report diagnostic information.

| Parameter | Description |
| --- | --- |
| `logLevel` | Severity level of the log entry |
| `text` | The log message text |

---

### display

```java
void display(String text)
```

Displays a status or instruction message in the ECR UI. Called by the library to inform the operator of the current transaction state.

| Parameter | Description |
| --- | --- |
| `text` | The message to display |

---

### printReceipt

```java
void printReceipt(se.westpay.epas.connections.classes.ReceiptData receipt)
```

Delivers a receipt from the terminal to the ECR application for printing or storage.

| Parameter | Description |
| --- | --- |
| `receipt` | Receipt data from the terminal |

---

### busyStatusNotification

```java
void busyStatusNotification(boolean state)
```

Called when the terminal transitions to or from a busy state (e.g. processing a transaction). Use this to enable or disable UI controls accordingly.

| Parameter | Description |
| --- | --- |
| `state` | `true` when the terminal is busy, `false` when it becomes idle |

---

### cardActionNotification

```java
void cardActionNotification(boolean cardInserted)
```

Called when a card is physically inserted into or removed from the terminal.

| Parameter | Description |
| --- | --- |
| `cardInserted` | `true` if a card was inserted, `false` if removed |

---

### cardAcceptedNotification

```java
void cardAcceptedNotification(se.westpay.epas.services.ApiDefinitions.CardAcceptedEventArgs args)
```

Called when the terminal has accepted a payment card and card details are available.

| Parameter | Description |
| --- | --- |
| `args` | Event arguments containing card acceptance details |

---

### linkStatusNotification

```java
void linkStatusNotification(boolean state)
```

Called when the communication link between the ECR and the terminal changes state.

| Parameter | Description |
| --- | --- |
| `state` | `true` when the link is up and functioning, `false` when it has failed |

---

### isRawMessageHandlerEnabled

```java
boolean isRawMessageHandlerEnabled()
```

Returns whether the ECR application wants to receive raw EPAS protocol XML messages via [`epasMessageReceiver`](#epasmessagereceiver). Implement this to return `true` only if you need to inspect or log raw messages.

**Returns:** `true` to enable raw message delivery, `false` otherwise

---

### epasMessageReceiver

```java
void epasMessageReceiver(String message)
```

Delivers a raw EPAS XML message to the ECR application. Only called when [`isRawMessageHandlerEnabled()`](#israwmessagehandlerenabled) returns `true`.

| Parameter | Description |
| --- | --- |
| `message` | Raw EPAS XML message string |

---

### verifySignature

```java
se.westpay.epas.utils.export.Pair<Boolean, Boolean> verifySignature(String displayText)
```

Asks the operator to verify the cardholder's handwritten signature (used with manual card entry or fallback transactions).

| Parameter | Description |
| --- | --- |
| `displayText` | Prompt text to display to the operator |

**Returns:** `Pair<Boolean, Boolean>` — first value indicates the method executed successfully, second indicates whether the signature was accepted

---

### forceFallback

```java
se.westpay.epas.utils.export.Pair<Boolean, Boolean> forceFallback(String displayText)
```

Triggers the Magstripe fallback flow by prompting the operator for confirmation. Called when chip or contactless methods fail and Magstripe fallback is required.

| Parameter | Description |
| --- | --- |
| `displayText` | Message to display to the operator |

**Returns:** `Pair<Boolean, Boolean>` — first value is always `true` (method executed), second is the operator's confirmation (`true` = OK, `false` = Cancel)

---

### vatAmountRequired

```java
se.westpay.epas.utils.export.Pair<Boolean, Double> vatAmountRequired(String displayText)
```

Asks the cashier to enter the VAT amount for the current transaction.

| Parameter | Description |
| --- | --- |
| `displayText` | Prompt text to display |

**Returns:** `Pair<Boolean, Double>` — first value indicates whether to continue (`false` aborts), second is the VAT amount entered

---

### loyaltyCardPresented

```java
se.westpay.epas.utils.export.Pair<Boolean, Boolean> loyaltyCardPresented(String cardNumber)
```

Called when a loyalty card has been presented at the terminal.

| Parameter | Description |
| --- | --- |
| `cardNumber` | Loyalty card number |

**Returns:** `Pair<Boolean, Boolean>` — first value indicates the method was handled, second indicates acceptance (`false` aborts the transaction)

---

### parameterDownloadAvailable

```java
boolean parameterDownloadAvailable(String displayText)
```

Called when a parameter update is available. Asks the ECR application whether the update should run immediately or be deferred.

| Parameter | Description |
| --- | --- |
| `displayText` | Message describing the available update |

**Returns:** `true` to proceed with the update now, `false` to defer

---

### handleVoiceReferral

```java
se.westpay.epas.utils.export.Pair<Boolean, String> handleVoiceReferral(String displayText)
```

Handles a voice referral authorisation step. The cashier must call the card acquirer by telephone and enter the authorisation code.

| Parameter | Description |
| --- | --- |
| `displayText` | Instructions to display to the cashier |

**Returns:** `Pair<Boolean, String>` — first value indicates whether to continue (`false` aborts), second is the authorisation code entered

---

### paymentCodeRequired

```java
se.westpay.epas.utils.export.Pair<Boolean, String> paymentCodeRequired(String displayText)
```

Requests a payment code from the cardholder (e.g. for alternative payment methods such as Swish).

| Parameter | Description |
| --- | --- |
| `displayText` | Prompt text to display |

**Returns:** `Pair<Boolean, String>` — first value indicates whether to continue (`false` aborts), second is the payment code entered

---

### checkDccOnOriginalTransaction

```java
se.westpay.epas.utils.export.Pair<Boolean, Boolean> checkDccOnOriginalTransaction(String displayText)
```

Called during refund or reversal flows to determine whether Dynamic Currency Conversion (DCC) was applied on the original purchase transaction.

| Parameter | Description |
| --- | --- |
| `displayText` | Prompt text to display |

**Returns:** `Pair<Boolean, Boolean>` — first value indicates the method was handled, second indicates whether DCC was used on the original transaction

### SampleECRController {#sampleecrcontroller-frontend-content-docs-ecl-java-sampleecr-sampleecrcontroller-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr/SampleECRController.md`
**Description:** Main controller class that implements IAppView and drives all terminal operations for the sampleECR application.

```yaml
title: "SampleECRController"
lastUpdated: "2026-03-28"
description: "Main controller class that implements IAppView and drives all terminal operations for the sampleECR application."
type: "page"
```

## Class SampleECRController

**Package:** `se.westpay.sampleecr`
**Module:** `se.westpay.sampleecr`

```java
public class SampleECRController extends java.lang.Object implements IAppView
```

The main ECR controller. Implements the [`IAppView`](IAppView) callback interface and provides all methods required to communicate with a Westpay payment terminal — from connecting and logging in, through initiating transactions, to handling callbacks and administrative operations.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.SampleECRController
```

**All Implemented Interfaces:** [`IAppView`](IAppView)

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `SampleECRController()` | Creates the controller. Called before `initialize()`. |

---

## Method Summary

### Terminal Lifecycle

| Return Type | Method | Description |
| --- | --- | --- |
| `protected void` | `connectToTerminal()` | Connect to the terminal using the configured parameters |
| `protected void` | `loginToTerminal()` | Log in to the terminal (runs on a separate thread) |
| `protected void` | `logoutFromTerminal()` | Log out of the terminal (runs on a separate thread) |
| `protected void` | `terminalDisconnect()` | Disconnect from the terminal |
| `void` | `shutdown()` | Shut down the controller |

### Transaction Operations

| Return Type | Method | Description |
| --- | --- | --- |
| `protected void` | `purchaseSimple()` | Simple purchase — no cashback or swipe-ahead |
| `protected void` | `purchaseFull()` | Full purchase transaction |
| `protected void` | `purchasePreAmount()` | Pre-amount (swipe-ahead / pre-tap) purchase |
| `protected void` | `sendAmount()` | Send amounts in a pre-amount purchase |
| `protected void` | `handleRefund()` | Start a refund transaction |
| `protected void` | `handleReversal()` | Reverse the last transaction |
| `protected void` | `handleCashAdvance()` | Start a cash advance transaction |
| `protected void` | `handleLastTransaction()` | Request last transaction details |
| `protected void` | `handleAbortAction()` | Request a transaction abort |

### Card Reader Management

| Return Type | Method | Description |
| --- | --- | --- |
| `protected void` | `handleEnableCardReader()` | Enable the card readers |
| `protected void` | `handleDisableCardReader()` | Disable the card readers |
| `public void` | `handleEnableReaders(boolean enable)` | Enable or disable the card readers |

### Administrative Operations

| Return Type | Method | Description |
| --- | --- | --- |
| `protected void` | `handleAdminAuthLogin()` | SPDH login |
| `protected void` | `handleAdminPrintCFG()` | Request a configuration report |
| `protected void` | `handleAdminUpdate()` | Download available configuration updates |
| `protected void` | `handleAdminMode()` | Switch the terminal to standalone mode |
| `protected void` | `handleStartSwish()` | Start Swish administrative operation (runs on separate thread) |

### Log Management

| Return Type | Method | Description |
| --- | --- | --- |
| `protected void` | `cleanAllLogFile()` | Delete all log files asynchronously |
| `protected void` | `switchLog()` | Create a new log file asynchronously |
| `protected void` | `stopLogFileTemporarily()` | Temporarily pause log file writing |

### UI State Handlers

| Return Type | Method | Description |
| --- | --- | --- |
| `public void` | `handleBusyState(boolean busy)` | Update the ECR with the terminal's busy status |
| `public void` | `handleLinkState(boolean linkUp)` | Update the ECR with the terminal link status |
| `public void` | `cardStatus(boolean cardInserted)` | Called when a card is inserted or removed |
| `public void` | `handleCardAccepted(CardAcceptedEventArgs arg)` | Called when a payment card is accepted |
| `protected void` | `handleDarkModeToggle()` | Handle the dark mode toggle button action |

### Customer Inquiry

| Return Type | Method | Description |
| --- | --- | --- |
| `protected void` | `customerInquiryConfiguration()` | Open the Customer Inquiry configuration dialog |
| `protected void` | `submitCustomerInquiryRequest()` | Submit a customer inquiry request |
| `protected void` | `abortCustomerInquiry()` | Abort an in-progress customer inquiry |

### IAppView Callbacks (Implemented)

| Return Type | Method | Description |
| --- | --- | --- |
| `void` | `log(LogLevel logLevel, String text)` | Receive a log entry from the library |
| `void` | `display(String text)` | Display a status message in the ECR UI |
| `void` | `printReceipt(ReceiptData rcpt)` | Handle a receipt from the terminal |
| `void` | `busyStatusNotification(boolean state)` | Terminal busy state changed |
| `void` | `cardActionNotification(boolean cardInserted)` | Card inserted or removed |
| `void` | `cardAcceptedNotification(CardAcceptedEventArgs args)` | Card accepted by the terminal |
| `void` | `linkStatusNotification(boolean state)` | Terminal link status changed |
| `boolean` | `isRawMessageHandlerEnabled()` | Whether raw EPAS messages are requested |
| `void` | `epasMessageReceiver(String message)` | Receive a raw EPAS XML message |
| `Pair<Boolean, Boolean>` | `verifySignature(String message)` | Ask the operator to verify a signature |
| `Pair<Boolean, Boolean>` | `forceFallback(String message)` | Ask the operator to confirm Magstripe fallback |
| `Pair<Boolean, Double>` | `vatAmountRequired(String message)` | Ask the cashier for the VAT amount |
| `Pair<Boolean, Boolean>` | `loyaltyCardPresented(String cardNumber)` | Handle a loyalty card presented at the terminal |
| `boolean` | `parameterDownloadAvailable(String message)` | Ask whether a parameter update should run now or be deferred |
| `Pair<Boolean, String>` | `handleVoiceReferral(String displayText)` | Perform a voice referral authorisation |
| `Pair<Boolean, String>` | `paymentCodeRequired(String displayText)` | Obtain a payment code from the cardholder |
| `Pair<Boolean, Boolean>` | `checkDccOnOriginalTransaction(String displayMessage)` | Ask whether DCC was used on the original transaction |

---

## Constructor Detail

### SampleECRController

```java
public SampleECRController()
```

Creates the controller. The constructor runs before the `initialize()` method.

---

## Method Detail

### Terminal Lifecycle

#### connectToTerminal

```java
protected void connectToTerminal()
```

Connects to the terminal using the parameters configured in the form fields.

---

#### loginToTerminal

```java
protected void loginToTerminal()
```

Logs in to the terminal using the parameters set in the form fields. Runs on a separate thread because, like all calls into the library, it will block until completed.

---

#### logoutFromTerminal

```java
protected void logoutFromTerminal()
```

Logs out of the terminal. Runs on a separate thread because, like all calls into the library, it will block until completed.

---

#### terminalDisconnect

```java
protected void terminalDisconnect()
```

Disconnects from the terminal.

---

#### shutdown

```java
public void shutdown()
```

Shuts down the controller and releases resources.

---

### Transaction Operations

#### purchaseSimple

```java
protected void purchaseSimple()
```

Runs a simple purchase transaction for the configured amount. There is no cashback or swipe-ahead in this transaction.

---

#### purchaseFull

```java
protected void purchaseFull()
```

Starts a full purchase transaction.

---

#### purchasePreAmount

```java
protected void purchasePreAmount()
```

Starts a pre-amount (swipe-ahead / pre-tap) purchase transaction.

---

#### sendAmount

```java
protected void sendAmount()
```

Sends the amounts in an active pre-amount purchase.

---

#### handleRefund

```java
protected void handleRefund()
```

Starts a refund transaction.

---

#### handleReversal

```java
protected void handleReversal()
```

Reverses the last transaction.

---

#### handleCashAdvance

```java
protected void handleCashAdvance()
```

Starts a cash advance transaction.

---

#### handleLastTransaction

```java
protected void handleLastTransaction()
```

Requests last transaction details from the terminal.

---

#### handleAbortAction

```java
protected void handleAbortAction()
```

Requests that the current transaction be aborted.

---

### Card Reader Management

#### handleEnableCardReader

```java
protected void handleEnableCardReader()
```

Enables the card readers.

---

#### handleDisableCardReader

```java
protected void handleDisableCardReader()
```

Disables the card readers.

---

#### handleEnableReaders

```java
public void handleEnableReaders(boolean enable)
```

Enables or disables the card readers.

| Parameter | Description |
| --- | --- |
| `enable` | `true` to enable, `false` to disable |

---

### Administrative Operations

#### handleAdminAuthLogin

```java
protected void handleAdminAuthLogin()
```

Performs an SPDH login.

---

#### handleAdminPrintCFG

```java
protected void handleAdminPrintCFG()
```

Requests a configuration report from the terminal.

---

#### handleAdminUpdate

```java
protected void handleAdminUpdate()
```

Downloads any available configuration updates from the terminal.

---

#### handleAdminMode

```java
protected void handleAdminMode()
```

Switches the terminal into standalone mode.

---

#### handleStartSwish

```java
protected void handleStartSwish()
```

Handles the Start Swish administrative operation. Executes the operation on a separate thread.

---

### Log Management

#### cleanAllLogFile

```java
protected void cleanAllLogFile()
```

Deletes all log files asynchronously. Runs on a separate thread to prevent UI blocking.

---

#### switchLog

```java
protected void switchLog()
```

Initiates the creation of a new log file asynchronously. Runs on a separate thread to avoid blocking the main thread.

---

#### stopLogFileTemporarily

```java
protected void stopLogFileTemporarily()
```

Temporarily stops writing to the log file. Logging resumes automatically when the next log entry is written. The operation is executed asynchronously.

---

### UI State Handlers

#### handleBusyState

```java
public void handleBusyState(boolean busy)
```

Updates the ECR with the terminal's busy status.

| Parameter | Description |
| --- | --- |
| `busy` | `true` when the terminal is busy; `false` when it is idle |

---

#### handleLinkState

```java
public void handleLinkState(boolean linkUp)
```

Updates the ECR with link status notifications.

| Parameter | Description |
| --- | --- |
| `linkUp` | `true` when the link between the ECR and the terminal is functioning; `false` when it has failed |

---

#### cardStatus

```java
public void cardStatus(boolean cardInserted)
```

Called when a card is inserted into or removed from the terminal.

| Parameter | Description |
| --- | --- |
| `cardInserted` | `true` if a card was inserted, `false` if removed |

---

#### handleCardAccepted

```java
public void handleCardAccepted(se.westpay.epas.services.ApiDefinitions.CardAcceptedEventArgs arg)
```

Called when a payment card is accepted by the terminal.

| Parameter | Description |
| --- | --- |
| `arg` | Event arguments containing card acceptance details |

---

#### handleDarkModeToggle

```java
protected void handleDarkModeToggle()
```

Handles the dark mode toggle button action.

---

### Customer Inquiry

#### customerInquiryConfiguration

```java
protected void customerInquiryConfiguration()
```

Opens the Customer Inquiry configuration dialog. Allows configuration of header text, instruction message, button texts, button type, and display timeout. Configuration is saved to `cacheStore.json`.

---

#### submitCustomerInquiryRequest

```java
protected void submitCustomerInquiryRequest()
```

Submits a customer inquiry request to the terminal.

---

#### abortCustomerInquiry

```java
protected void abortCustomerInquiry()
```

Aborts an in-progress customer inquiry.

---

### IAppView Callbacks

#### log

```java
public void log(se.westpay.epas.services.ApiDefinitions.LogLevel logLevel, java.lang.String text)
```

Receives a log entry from the library.

**Specified by:** `log` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `logLevel` | Severity level of the log entry |
| `text` | The log message text |

---

#### display

```java
public void display(java.lang.String text)
```

Displays a status message in the ECR UI.

**Specified by:** `display` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `text` | The message to display |

---

#### printReceipt

```java
public void printReceipt(se.westpay.epas.connections.classes.ReceiptData rcpt)
```

Handles a receipt delivered by the terminal.

**Specified by:** `printReceipt` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `rcpt` | Receipt data from the terminal |

---

#### busyStatusNotification

```java
public void busyStatusNotification(boolean state)
```

**Specified by:** `busyStatusNotification` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `state` | `true` when the terminal is busy, `false` when idle |

---

#### cardActionNotification

```java
public void cardActionNotification(boolean cardInserted)
```

**Specified by:** `cardActionNotification` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `cardInserted` | `true` if a card was inserted, `false` if removed |

---

#### cardAcceptedNotification

```java
public void cardAcceptedNotification(se.westpay.epas.services.ApiDefinitions.CardAcceptedEventArgs args)
```

**Specified by:** `cardAcceptedNotification` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `args` | Event arguments containing card acceptance details |

---

#### linkStatusNotification

```java
public void linkStatusNotification(boolean state)
```

**Specified by:** `linkStatusNotification` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `state` | `true` when the link is up, `false` when it has failed |

---

#### isRawMessageHandlerEnabled

```java
public boolean isRawMessageHandlerEnabled()
```

**Specified by:** `isRawMessageHandlerEnabled` in interface [`IAppView`](IAppView)

**Returns:** `true` to receive raw EPAS XML messages, `false` otherwise

---

#### epasMessageReceiver

```java
public void epasMessageReceiver(java.lang.String message)
```

**Specified by:** `epasMessageReceiver` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `message` | Raw EPAS XML message string |

---

#### verifySignature

```java
public se.westpay.epas.utils.export.Pair<Boolean, Boolean> verifySignature(java.lang.String message)
```

Verify a cardholder signature for manual card entry.

**Specified by:** `verifySignature` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `message` | Prompt text to display to the operator |

**Returns:** `Pair<Boolean, Boolean>` — first value indicates the method executed, second indicates whether the signature was accepted

---

#### forceFallback

```java
public se.westpay.epas.utils.export.Pair<Boolean, Boolean> forceFallback(java.lang.String message)
```

Triggers the Magstripe fallback flow by prompting the operator for confirmation via a dialog on the UI thread. Used when chip or contactless methods fail.

**Specified by:** `forceFallback` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `message` | The message to display in the fallback dialog |

**Returns:** `Pair<Boolean, Boolean>` — first value is always `true` (method executed), second is the operator's confirmation (`true` = OK, `false` = Cancel)

---

#### vatAmountRequired

```java
public se.westpay.epas.utils.export.Pair<Boolean, Double> vatAmountRequired(java.lang.String message)
```

Asks the cashier to enter the VAT amount for the current transaction.

**Specified by:** `vatAmountRequired` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `message` | Prompt text to display |

**Returns:** `Pair<Boolean, Double>` — first value indicates whether to continue (`false` aborts), second is the VAT amount entered

---

#### loyaltyCardPresented

```java
public se.westpay.epas.utils.export.Pair<Boolean, Boolean> loyaltyCardPresented(java.lang.String cardNumber)
```

Handles a loyalty card presented at the terminal.

**Specified by:** `loyaltyCardPresented` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `cardNumber` | Loyalty card number |

**Returns:** `Pair<Boolean, Boolean>` — first value indicates the method was handled, second indicates acceptance (`false` aborts the transaction)

---

#### parameterDownloadAvailable

```java
public boolean parameterDownloadAvailable(java.lang.String message)
```

Asks whether a parameter update should run now or be deferred.

**Specified by:** `parameterDownloadAvailable` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `message` | Text describing the available update |

**Returns:** `true` to proceed with the update now, `false` to defer

---

#### handleVoiceReferral

```java
public se.westpay.epas.utils.export.Pair<Boolean, String> handleVoiceReferral(java.lang.String displayText)
```

Performs a voice referral authorisation on the transaction.

**Specified by:** `handleVoiceReferral` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `displayText` | Instructions to display to the cashier |

**Returns:** `Pair<Boolean, String>` — first value indicates whether to continue (`false` aborts), second is the authorisation code entered

---

#### paymentCodeRequired

```java
public se.westpay.epas.utils.export.Pair<Boolean, String> paymentCodeRequired(java.lang.String displayText)
```

Requests a payment code from the cardholder (e.g. for Swish or other alternative payment methods).

**Specified by:** `paymentCodeRequired` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `displayText` | Prompt text to display |

**Returns:** `Pair<Boolean, String>` — first value indicates whether to continue (`false` aborts), second is the payment code entered

---

#### checkDccOnOriginalTransaction

```java
public se.westpay.epas.utils.export.Pair<Boolean, Boolean> checkDccOnOriginalTransaction(java.lang.String displayMessage)
```

Asks whether Dynamic Currency Conversion (DCC) was used on the original purchase transaction. Called during refund or reversal flows.

**Specified by:** `checkDccOnOriginalTransaction` in interface [`IAppView`](IAppView)

| Parameter | Description |
| --- | --- |
| `displayMessage` | Prompt text to display |

**Returns:** `Pair<Boolean, Boolean>` — first value indicates the method was handled, second indicates whether DCC was used on the original transaction

### MainView {#mainview-frontend-content-docs-ecl-java-sampleecr-mainview-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr/MainView.md`
**Description:** JavaFX application entry point for the sampleECR application.

```yaml
title: "MainView"
lastUpdated: "2026-03-28"
description: "JavaFX application entry point for the sampleECR application."
type: "page"
```

## Class MainView

**Package:** `se.westpay.sampleecr`
**Module:** `se.westpay.sampleecr`

```java
public class MainView extends javafx.application.Application
```

The JavaFX application entry point. Bootstraps and launches the sample ECR UI.

**Inheritance:**
```
java.lang.Object
  └── javafx.application.Application
        └── se.westpay.sampleecr.MainView
```

---

## Nested Classes

Nested classes/interfaces inherited from `javafx.application.Application`:

- `javafx.application.Application.Parameters`

---

## Fields

Fields inherited from `javafx.application.Application`:

- `STYLESHEET_CASPIAN`
- `STYLESHEET_MODENA`

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `MainView()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `static void` | `main(String[] args)` | Application entry point |
| `void` | `start(Stage stage)` | Called by the JavaFX runtime to start the application |

**Methods inherited from `javafx.application.Application`:**
`getHostServices`, `getParameters`, `getUserAgentStylesheet`, `init`, `launch`, `launch`, `notifyPreloader`, `setUserAgentStylesheet`, `stop`

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### MainView

```java
public MainView()
```

---

## Method Detail

### start

```java
public void start(javafx.stage.Stage stage) throws java.io.IOException
```

Called by the JavaFX runtime to initialise and display the application's primary stage.

**Specified by:** `start` in class `javafx.application.Application`

**Throws:** `java.io.IOException`

---

### main

```java
public static void main(java.lang.String[] args)
```

Standard Java application entry point. Launches the JavaFX application.

| Parameter | Description |
| --- | --- |
| `args` | Command-line arguments passed to the application |

### Version {#version-frontend-content-docs-ecl-java-sampleecr-version-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr/Version.md`
**Description:** Utility class that provides the sampleECR library version string.

```yaml
title: "Version"
lastUpdated: "2026-03-28"
description: "Utility class that provides the sampleECR library version string."
type: "page"
```

## Class Version

**Package:** `se.westpay.sampleecr`
**Module:** `se.westpay.sampleecr`

```java
public class Version extends java.lang.Object
```

Provides the version string for the `sampleECR` library.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.Version
```

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `Version()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `static String` | `getVersion()` | Returns the library version string |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### Version

```java
public Version()
```

---

## Method Detail

### getVersion

```java
public static java.lang.String getVersion()
```

Returns the version string for the `sampleECR` library (e.g. `"1.5.1.101"`).

**Returns:** The library version string

### Sample ECR Utilities {#sample-ecr-utilities-frontend-content-docs-ecl-java-sampleecr-utils-index-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/index.md`
**Description:** Utility classes for dialogs, caching, logging, theming, and enum helpers used by the Java Sample ECR application.

```yaml
title: "Sample ECR Utilities"
lastUpdated: "2026-05-15"
description: "Utility classes for dialogs, caching, logging, theming, and enum helpers used by the Java Sample ECR application."
type: "page"
```

## Sample ECR Utilities Package

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

Utility package for the `sampleECR` application. Provides supporting infrastructure for modal dialogs, JSON-based caching, JavaFX log rendering, theme management, and enum/observable list helpers.

---

## Classes

| Class | Description |
| --- | --- |
| [Constants](Constants) | Default configuration values and UI tooltip strings |
| [CustomDialog](CustomDialog) | Modal alert dialog that blocks until the user responds |
| [CustomTextDialog](CustomTextDialog) | Modal text-input dialog that blocks until the user enters a value |
| [EnumUtils](EnumUtils) | Safe enum lookup helpers, including `getEnum` and `isValidEnum` without throwing exceptions |
| [GenericCache](GenericCache) | JSON file-based key-value cache (`cacheStore.json`) |
| [Logger](Logger) | JavaFX `TextFlow`/`Text` log entry renderer with per-level colouring |
| [ThemeManager](ThemeManager) | Singleton that manages light/dark application themes and provides theme-aware colour values |
| [Util](Util) | Observable list providers for transaction types, languages, output formats, and alternative payment methods |

---

## Enums

| Enum | Description |
| --- | --- |
| [ThemeManager.Theme](ThemeManager) | `LIGHT` / `DARK` theme constants used by `ThemeManager` |
| [Util.AltAMethods](Util) | Alternative payment method constants: `None`, `Swish`, `Klarna`, `Vipps` |

### Constants {#constants-frontend-content-docs-ecl-java-sampleecr-utils-constants-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/Constants.md`
**Description:** Default configuration values and UI tooltip strings for the sampleECR application.

```yaml
title: "Constants"
lastUpdated: "2026-03-28"
description: "Default configuration values and UI tooltip strings for the sampleECR application."
type: "page"
```

## Class Constants

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class Constants extends java.lang.Object
```

Holds default configuration values and tooltip strings used throughout the `sampleECR` application UI.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.Constants
```

---

## Field Summary

### Default Values

| Modifier and Type | Field | Description |
| --- | --- | --- |
| `static final String` | `DEFAULT_TERMINAL_PORT` | Default terminal port |
| `static final String` | `DEFAULT_CONFIG_SERVER_IP` | Default configuration server IP address |
| `static final String` | `DEFAULT_CONFIG_SERVER_PORT` | Default configuration server port |
| `static final String` | `DEFAULT_AUTH_SERVER_IP` | Default authorisation server IP address |
| `static final String` | `DEFAULT_AUTH_SERVER_PORT` | Default authorisation server port |
| `static final String` | `DEFAULT_AMOUNT` | Default transaction amount |
| `static final String` | `DEFAULT_CASHBACK_AMOUNT` | Default cashback amount |
| `static final String` | `DEFAULT_CURRENCY` | Default currency code |
| `static final String` | `DEFAULT_CURRENCY_PATTERN` | Default currency formatting pattern |

### Tooltip Strings

| Modifier and Type | Field | Description |
| --- | --- | --- |
| `static final String` | `TERMINAL_PORT_TOOLTIP` | Tooltip text for the terminal port field |
| `static final String` | `TERMINAL_IP_TOOLTIP` | Tooltip text for the terminal IP field |
| `static final String` | `TERMINAL_ID_TOOLTIP` | Tooltip text for the terminal ID field |
| `static final String` | `CONFIG_SERVER_IP_TOOLTIP` | Tooltip text for the configuration server IP field |
| `static final String` | `CONFIG_SERVER_PORT_TOOLTIP` | Tooltip text for the configuration server port field |
| `static final String` | `AUTH_SERVER_IP_TOOLTIP` | Tooltip text for the authorisation server IP field |
| `static final String` | `AUTH_SERVER_PORT_TOOLTIP` | Tooltip text for the authorisation server port field |

### Transaction Field Labels

| Modifier and Type | Field | Description |
| --- | --- | --- |
| `static final String` | `TRANSACTION_AMOUNT` | Label/key for the transaction amount field |
| `static final String` | `TRANSACTION_CASHBACK` | Label/key for the cashback amount field |
| `static final String` | `TRANSACTION_REFERENCE` | Label/key for the transaction reference field |

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `Constants()` | Default constructor |

---

## Constructor Detail

### Constants

```java
public Constants()
```

### CustomDialog {#customdialog-frontend-content-docs-ecl-java-sampleecr-utils-customdialog-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/CustomDialog.md`
**Description:** Modal alert dialog utility that blocks until the user responds with OK or Cancel.

```yaml
title: "CustomDialog"
lastUpdated: "2026-03-28"
description: "Modal alert dialog utility that blocks until the user responds with OK or Cancel."
type: "page"
```

## Class CustomDialog

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class CustomDialog extends java.lang.Object
```

A modal alert dialog that blocks the calling thread until the user responds. Used by `SampleECRController` to present confirmation prompts such as signature verification and Magstripe fallback.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.CustomDialog
```

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `CustomDialog()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `boolean` | `show(String title, String text, Alert.AlertType alertType)` | Display the dialog and block until the user responds |
| `void` | `hide()` | Programmatically close the dialog |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### CustomDialog

```java
public CustomDialog()
```

---

## Method Detail

### show

```java
public boolean show(java.lang.String title, java.lang.String text,
                    javafx.scene.control.Alert.AlertType alertType)
```

Displays a modal alert dialog and blocks until the user clicks OK or Cancel.

| Parameter | Description |
| --- | --- |
| `title` | Dialog window title |
| `text` | Message body displayed in the dialog |
| `alertType` | JavaFX alert type (e.g. `CONFIRMATION`, `INFORMATION`, `WARNING`) |

**Returns:** `true` if the user confirmed (OK), `false` if the user cancelled or dismissed

---

### hide

```java
public void hide()
```

Programmatically closes the dialog without waiting for user input.

### CustomTextDialog {#customtextdialog-frontend-content-docs-ecl-java-sampleecr-utils-customtextdialog-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/CustomTextDialog.md`
**Description:** Modal text-input dialog utility that blocks until the user enters a value and confirms.

```yaml
title: "CustomTextDialog"
lastUpdated: "2026-03-28"
description: "Modal text-input dialog utility that blocks until the user enters a value and confirms."
type: "page"
```

## Class CustomTextDialog

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class CustomTextDialog extends java.lang.Object
```

A modal text-input dialog that blocks the calling thread until the user enters a value and responds. Used by `SampleECRController` for prompts that require the operator to type input — such as a voice referral authorisation code or a payment code.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.CustomTextDialog
```

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `CustomTextDialog()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `String` | `show(String title, String text, Alert.AlertType alertType)` | Display the text-input dialog and block until the user responds |
| `void` | `hide()` | Programmatically close the dialog |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### CustomTextDialog

```java
public CustomTextDialog()
```

---

## Method Detail

### show

```java
public java.lang.String show(java.lang.String title, java.lang.String text,
                              javafx.scene.control.Alert.AlertType alertType)
```

Displays a modal dialog with a text-input field and blocks until the user submits or cancels.

| Parameter | Description |
| --- | --- |
| `title` | Dialog window title |
| `text` | Prompt message displayed above the input field |
| `alertType` | JavaFX alert type (e.g. `CONFIRMATION`, `INFORMATION`) |

**Returns:** The string entered by the user, or `null` if the dialog was cancelled or dismissed

---

### hide

```java
public void hide()
```

Programmatically closes the dialog without waiting for user input.

### EnumUtils {#enumutils-frontend-content-docs-ecl-java-sampleecr-utils-enumutils-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/EnumUtils.md`
**Description:** Safe enum lookup helpers — getEnum and isValidEnum without throwing exceptions.

```yaml
title: "EnumUtils"
lastUpdated: "2026-03-28"
description: "Safe enum lookup helpers — getEnum and isValidEnum without throwing exceptions."
type: "page"
```

## Class EnumUtils

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class EnumUtils extends java.lang.Object
```

Provides safe enum lookup utilities. Unlike `Enum.valueOf()`, these methods do not throw exceptions for invalid or `null` names — they return `null`, a default value, or a boolean instead.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.EnumUtils
```

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `EnumUtils()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `static <E extends Enum<E>> boolean` | `isValidEnum(Class<E> enumClass, String enumName)` | Check whether a name is a valid constant in the given enum type |
| `static <E extends Enum<E>> E` | `getEnum(Class<E> enumClass, String enumName)` | Look up an enum constant, returning `null` if not found |
| `static <E extends Enum<E>> E` | `getEnum(Class<E> enumClass, String enumName, E defaultEnum)` | Look up an enum constant, returning `defaultEnum` if not found |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### EnumUtils

```java
public EnumUtils()
```

---

## Method Detail

### isValidEnum

```java
public static <E extends java.lang.Enum<E>> boolean isValidEnum(
    java.lang.Class<E> enumClass, java.lang.String enumName)
```

Checks whether the specified name is a valid constant for the given enum type. This method differs from `Enum.valueOf()` in that it checks validity without throwing an exception.

**Type Parameters:**

| Parameter | Description |
| --- | --- |
| `E` | The type of the enumeration |

**Parameters:**

| Parameter | Description |
| --- | --- |
| `enumClass` | The class of the enum to query; must not be `null` |
| `enumName` | The enum constant name to look up; `null` returns `false` |

**Returns:** `true` if the name matches a declared constant, `false` otherwise

---

### getEnum (without default)

```java
public static <E extends java.lang.Enum<E>> E getEnum(
    java.lang.Class<E> enumClass, java.lang.String enumName)
```

Looks up the enum constant for the given name, returning `null` if not found. This method differs from `Enum.valueOf()` in that it does not throw an exception for an invalid name.

**Type Parameters:**

| Parameter | Description |
| --- | --- |
| `E` | The type of the enumeration |

**Parameters:**

| Parameter | Description |
| --- | --- |
| `enumClass` | The class of the enum to query; must not be `null` |
| `enumName` | The enum constant name to look up; `null` returns `null` |

**Returns:** The matching enum constant, or `null` if not found

---

### getEnum (with default)

```java
public static <E extends java.lang.Enum<E>> E getEnum(
    java.lang.Class<E> enumClass, java.lang.String enumName, E defaultEnum)
```

Looks up the enum constant for the given name, returning `defaultEnum` if not found. This method differs from `Enum.valueOf()` in that it does not throw an exception for an invalid name.

**Type Parameters:**

| Parameter | Description |
| --- | --- |
| `E` | The type of the enumeration |

**Parameters:**

| Parameter | Description |
| --- | --- |
| `enumClass` | The class of the enum to query; must not be `null` |
| `enumName` | The enum constant name to look up; `null` returns `defaultEnum` |
| `defaultEnum` | The value to return when the name is not found |

**Returns:** The matching enum constant, or `defaultEnum` if not found

### GenericCache {#genericcache-frontend-content-docs-ecl-java-sampleecr-utils-genericcache-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/GenericCache.md`
**Description:** JSON file-based key-value cache used to persist application settings across sessions.

```yaml
title: "GenericCache"
lastUpdated: "2026-03-28"
description: "JSON file-based key-value cache used to persist application settings across sessions."
type: "page"
```

## Class GenericCache

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class GenericCache extends java.lang.Object
```

A lightweight JSON file-based key-value store. Used by the `sampleECR` application to persist configuration settings (such as Customer Inquiry parameters) across sessions in `cacheStore.json`.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.GenericCache
```

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `GenericCache()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `JSONObject` | `loadJsonFile()` | Load and return the contents of the cache JSON file |
| `void` | `writeToJson(Map<String, Object> cacheMap)` | Write the given map to the cache JSON file |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### GenericCache

```java
public GenericCache()
```

---

## Method Detail

### loadJsonFile

```java
public org.json.JSONObject loadJsonFile()
```

Reads the cache JSON file from disk and returns its contents as a `JSONObject`.

**Returns:** A `JSONObject` containing the cached key-value pairs, or an empty `JSONObject` if the file does not exist or cannot be parsed

---

### writeToJson

```java
public void writeToJson(java.util.Map<java.lang.String, java.lang.Object> cacheMap)
```

Serialises the given map to JSON and writes it to the cache file on disk, overwriting any existing content.

| Parameter | Description |
| --- | --- |
| `cacheMap` | Map of key-value pairs to persist |

### Logger {#logger-frontend-content-docs-ecl-java-sampleecr-utils-logger-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/Logger.md`
**Description:** JavaFX log entry renderer that produces colour-coded TextFlow nodes for display in the ECR log panel.

```yaml
title: "Logger"
lastUpdated: "2026-03-28"
description: "JavaFX log entry renderer that produces colour-coded TextFlow nodes for display in the ECR log panel."
type: "page"
```

## Class Logger

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class Logger extends java.lang.Object
```

Renders log entries as JavaFX `TextFlow` nodes with per-level colour coding, suitable for display in the ECR application's log panel. Colour values are sourced from [`ThemeManager`](ThemeManager) so they adapt to the active light/dark theme.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.Logger
```

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `Logger()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `TextFlow` | `Log(LogLevel logLevel, String logText)` | Create a colour-coded `TextFlow` for the given log entry |
| `Text` | `getTimestamp()` | Return a `Text` node containing the current timestamp |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### Logger

```java
public Logger()
```

---

## Method Detail

### Log

```java
public javafx.scene.text.TextFlow Log(
    se.westpay.epas.services.ApiDefinitions.LogLevel logLevel,
    java.lang.String logText)
```

Creates a `TextFlow` node for the given log entry. The text colour is chosen based on `logLevel`, using the colour values provided by [`ThemeManager`](ThemeManager) for the active theme.

| Parameter | Description |
| --- | --- |
| `logLevel` | Severity level that determines the entry's colour (`ERROR`, `DEBUG`, `STATUS`, `SUCCESS`) |
| `logText` | The log message text to render |

**Returns:** A `TextFlow` node ready to be appended to the log panel

---

### getTimestamp

```java
public javafx.scene.text.Text getTimestamp()
```

Returns a `Text` node containing the current date-time formatted as a log timestamp.

**Returns:** A `Text` node with the current timestamp

### ThemeManager {#thememanager-frontend-content-docs-ecl-java-sampleecr-utils-thememanager-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/ThemeManager.md`
**Description:** Singleton class that manages application themes (light and dark mode) and provides theme-aware colour values.

```yaml
title: "ThemeManager"
lastUpdated: "2026-03-28"
description: "Singleton class that manages application themes (light and dark mode) and provides theme-aware colour values."
type: "page"
```

## Class ThemeManager

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class ThemeManager extends java.lang.Object
```

Singleton class for managing application themes (light and dark mode). Provides centralised access to theme-aware colours and handles CSS stylesheet application to JavaFX scenes.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.ThemeManager
```

---

## Nested Class Summary

| Modifier and Type | Class | Description |
| --- | --- | --- |
| `static enum` | [`ThemeManager.Theme`](#enum-thememanagertheme) | `LIGHT` / `DARK` theme constants |

---

## Method Summary

### Theme Management

| Return Type | Method | Description |
| --- | --- | --- |
| `static ThemeManager` | `getInstance()` | Return the singleton instance |
| `ThemeManager.Theme` | `getCurrentTheme()` | Return the active theme |
| `void` | `setTheme(ThemeManager.Theme theme, Scene scene)` | Apply a theme and its CSS stylesheet to a scene |

### Colour Accessors

| Return Type | Method | Description |
| --- | --- | --- |
| `String` | `getSuccessBackgroundColor()` | Background colour for success states |
| `String` | `getSuccessTextColor()` | Text colour for success states |
| `String` | `getErrorBackgroundColor()` | Background colour for error states |
| `String` | `getErrorTextColor()` | Text colour for error states |
| `String` | `getNeutralBackgroundColor()` | Background colour for neutral states |
| `String` | `getNeutralBorderColor()` | Border colour for neutral states |
| `String` | `getNeutralTextColor()` | Text colour for neutral states |
| `String` | `getLoggerErrorColor()` | Log panel colour for `ERROR` level entries |
| `String` | `getLoggerDebugColor()` | Log panel colour for `DEBUG` level entries |
| `String` | `getLoggerStatusColor()` | Log panel colour for `STATUS` level entries |
| `String` | `getLoggerSuccessColor()` | Log panel colour for `SUCCESS` level entries |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Method Detail

### getInstance

```java
public static ThemeManager getInstance()
```

Returns the singleton `ThemeManager` instance.

**Returns:** The application-wide `ThemeManager` instance

---

### getCurrentTheme

```java
public ThemeManager.Theme getCurrentTheme()
```

Returns the currently active theme.

**Returns:** `ThemeManager.Theme.LIGHT` or `ThemeManager.Theme.DARK`

---

### setTheme

```java
public void setTheme(ThemeManager.Theme theme, javafx.scene.Scene scene)
```

Sets the active theme and applies the corresponding CSS stylesheet to the given JavaFX scene.

| Parameter | Description |
| --- | --- |
| `theme` | The theme to apply — `LIGHT` or `DARK` |
| `scene` | The JavaFX scene to update |

---

### Colour Accessors

All colour accessor methods return CSS-compatible hex colour strings (e.g. `"#4CAF50"`). The returned value depends on the currently active theme.

```java
public java.lang.String getSuccessBackgroundColor()
public java.lang.String getSuccessTextColor()
public java.lang.String getErrorBackgroundColor()
public java.lang.String getErrorTextColor()
public java.lang.String getNeutralBackgroundColor()
public java.lang.String getNeutralBorderColor()
public java.lang.String getNeutralTextColor()
public java.lang.String getLoggerErrorColor()
public java.lang.String getLoggerDebugColor()
public java.lang.String getLoggerStatusColor()
public java.lang.String getLoggerSuccessColor()
```

---

## Enum ThemeManager.Theme

**Package:** `se.westpay.sampleecr.utils`
**Enclosing class:** `ThemeManager`

```java
public static enum ThemeManager.Theme extends java.lang.Enum<ThemeManager.Theme>
```

**All Implemented Interfaces:** `java.io.Serializable`, `java.lang.Comparable<ThemeManager.Theme>`

---

### Enum Constant Summary

| Constant | Description |
| --- | --- |
| `LIGHT` | Light theme |
| `DARK` | Dark theme |

---

### Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `static ThemeManager.Theme[]` | `values()` | Returns all declared constants in declaration order |
| `static ThemeManager.Theme` | `valueOf(String name)` | Returns the constant with the specified name |

**Methods inherited from `java.lang.Enum`:**
`clone`, `compareTo`, `equals`, `finalize`, `getDeclaringClass`, `hashCode`, `name`, `ordinal`, `toString`, `valueOf`

---

### Enum Constant Detail

#### LIGHT

```java
public static final ThemeManager.Theme LIGHT
```

Applies the light CSS stylesheet to the scene.

---

#### DARK

```java
public static final ThemeManager.Theme DARK
```

Applies the dark CSS stylesheet to the scene.

---

### valueOf

```java
public static ThemeManager.Theme valueOf(java.lang.String name)
```

Returns the enum constant with the specified name. The name must match exactly an identifier used to declare a constant in this type.

| Parameter | Description |
| --- | --- |
| `name` | The name of the constant to return |

**Returns:** The enum constant with the specified name

**Throws:**
- `java.lang.IllegalArgumentException` — if this enum type has no constant with the specified name
- `java.lang.NullPointerException` — if the argument is `null`

---

### values

```java
public static ThemeManager.Theme[] values()
```

Returns an array of all constants in declaration order. Can be used to iterate:

```java
for (ThemeManager.Theme t : ThemeManager.Theme.values()) {
    System.out.println(t);
}
```

**Returns:** An array containing all declared constants in order

### Util {#util-frontend-content-docs-ecl-java-sampleecr-utils-util-md}

**Source:** `frontend/content/docs/ECL/java/sampleecr-utils/Util.md`
**Description:** Observable list providers for transaction types, languages, output formats, and alternative payment methods used in the sampleECR UI.

```yaml
title: "Util"
lastUpdated: "2026-03-28"
description: "Observable list providers for transaction types, languages, output formats, and alternative payment methods used in the sampleECR UI."
type: "page"
```

## Class Util

**Package:** `se.westpay.sampleecr.utils`
**Module:** `se.westpay.sampleecr`

```java
public class Util extends java.lang.Object
```

Provides `ObservableList` instances used to populate JavaFX combo boxes and selection controls in the `sampleECR` UI — covering transaction types, supported languages, output formats, and alternative payment methods.

**Inheritance:**
```
java.lang.Object
  └── se.westpay.sampleecr.utils.Util
```

---

## Nested Class Summary

| Modifier and Type | Class | Description |
| --- | --- | --- |
| `static enum` | [`Util.AltAMethods`](#enum-utilaltamethods) | Alternative payment method constants |

---

## Constructor Summary

| Constructor | Description |
| --- | --- |
| `Util()` | Default constructor |

---

## Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `ObservableList<String>` | `getLanguageList()` | Returns the list of supported languages |
| `ObservableList<String>` | `getAltAMethodList()` | Returns the list of alternative payment methods |
| `ObservableList<String>` | `getTransactionTypeList()` | Returns the list of supported transaction types |
| `ObservableList<String>` | `getOutputFormatList()` | Returns the list of supported terminal print output formats |

**Methods inherited from `java.lang.Object`:**
`clone`, `equals`, `finalize`, `getClass`, `hashCode`, `notify`, `notifyAll`, `toString`, `wait`, `wait`, `wait`

---

## Constructor Detail

### Util

```java
public Util()
```

---

## Method Detail

### getLanguageList

```java
public javafx.collections.ObservableList<java.lang.String> getLanguageList()
```

Returns an `ObservableList` of language codes or names supported by the terminal.

**Returns:** Observable list of language entries

---

### getAltAMethodList

```java
public javafx.collections.ObservableList<java.lang.String> getAltAMethodList()
```

Returns an `ObservableList` of alternative payment method names (e.g. Swish, Klarna, Vipps).

**Returns:** List of alternative payment method names

---

### getTransactionTypeList

```java
public javafx.collections.ObservableList<java.lang.String> getTransactionTypeList()
```

Returns an `ObservableList` of supported transaction type names.

**Returns:** List of transaction type names

---

### getOutputFormatList

```java
public javafx.collections.ObservableList<java.lang.String> getOutputFormatList()
```

Returns an `ObservableList` of output formats supported when printing on the terminal.

**Returns:** Observable list of supported output format names

---

## Enum Util.AltAMethods

**Package:** `se.westpay.sampleecr.utils`
**Enclosing class:** `Util`

```java
public static enum Util.AltAMethods extends java.lang.Enum<Util.AltAMethods>
```

**All Implemented Interfaces:** `java.io.Serializable`, `java.lang.Comparable<Util.AltAMethods>`

Alternative payment method constants used when initiating a transaction that requires an alternative payment flow.

---

### Enum Constant Summary

| Constant | Description |
| --- | --- |
| `None` | No alternative payment method (standard card payment) |
| `Swish` | Swish mobile payment |
| `Klarna` | Klarna buy-now-pay-later |
| `Vipps` | Vipps mobile payment |

---

### Method Summary

| Return Type | Method | Description |
| --- | --- | --- |
| `static Util.AltAMethods[]` | `values()` | Returns all declared constants in declaration order |
| `static Util.AltAMethods` | `valueOf(String name)` | Returns the constant with the specified name |

**Methods inherited from `java.lang.Enum`:**
`clone`, `compareTo`, `equals`, `finalize`, `getDeclaringClass`, `hashCode`, `name`, `ordinal`, `toString`, `valueOf`

---

### Enum Constant Detail

#### None

```java
public static final Util.AltAMethods None
```

No alternative payment method — standard card transaction.

---

#### Swish

```java
public static final Util.AltAMethods Swish
```

Swish mobile payment method.

---

#### Klarna

```java
public static final Util.AltAMethods Klarna
```

Klarna buy-now-pay-later payment method.

---

#### Vipps

```java
public static final Util.AltAMethods Vipps
```

Vipps mobile payment method.

---

### valueOf

```java
public static Util.AltAMethods valueOf(java.lang.String name)
```

Returns the enum constant with the specified name. The name must match exactly an identifier used to declare a constant in this type.

| Parameter | Description |
| --- | --- |
| `name` | The name of the constant to return |

**Returns:** The enum constant with the specified name

**Throws:**
- `java.lang.IllegalArgumentException` — if this enum type has no constant with the specified name
- `java.lang.NullPointerException` — if the argument is `null`

---

### values

```java
public static Util.AltAMethods[] values()
```

Returns an array of all constants in declaration order. Can be used to iterate:

```java
for (Util.AltAMethods m : Util.AltAMethods.values()) {
    System.out.println(m);
}
```

**Returns:** An array containing all declared constants in order
