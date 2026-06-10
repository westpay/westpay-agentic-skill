# Westpay EPAS Protocol Reference

Use this when implementing raw EPAS XML Sale-to-POI communication between an ECR/POS and a Westpay terminal.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- This file covers the protocol-level EPAS reference from `frontend/content/docs/EPAS/overview.md`.
- For EPAS Client Library wrapper documentation in .NET, Java, and Swift, read `references/ecl.md`.

## Table of contents

- [EPAS](#epas-frontend-content-docs-epas-overview-md) - `frontend/content/docs/EPAS/overview.md` - Protocol-level implementation reference for Westpay's EPAS Sale-to-POI integration

## Source documents

### EPAS {#epas-frontend-content-docs-epas-overview-md}

**Source:** `frontend/content/docs/EPAS/overview.md`
**Description:** Protocol-level implementation reference for Westpay's EPAS Sale-to-POI integration

```yaml
title: "EPAS"
lastUpdated: "2026-06-05"
description: "Protocol-level implementation reference for Westpay's EPAS Sale-to-POI integration"
type: "page"
```

<div id="overview"></div>

<div id="revision-history"></div>

## Revision History

| Date | Author | Notes |
| --- | --- | --- |
| 06/06/26 | Westpay | Migrated the EPAS documentation to the new portal format and consolidated protocol guidance, examples, and flows. |
| 18/11/20 | Colin MacDonald | Added revision history for change tracking |
| 18/11/20 | Johan Ekberg | Added <code>ExtAuth</code> element to receipt data to indicate that an external payment process was used |
| 18/2/21 | Per Erik Stendahl | Added the <code>MarkUpDescription</code> field in the DCC information |
| 1/6/21 | Per Erik Stendahl | Added the <code>ExtraPOIID</code> element to the <code>LoginRequest</code> message |
| 16/2/22 | Markus Jagerskogh | Added the attributes <code>Method</code> and <code>ReferenceNumber</code> to <code>PaymentData</code> and <code>AlternativePaymentMethod</code> to receipt data |

<div id="introduction"></div>

## Introduction

This page describes the EPAS protocol implementation in the Westpay payment application.

The EPAS protocol is one method of controlling a payment terminal from an Electronic Cash Register (ECR). The protocol is intentionally broad, and much of the full EPAS specification is not needed for this integration model. At the same time, there are gaps in the base protocol that require Westpay-specific adaptations.

The purpose of this page is to show which EPAS messages are used, which parts of those messages are relevant, and which messages or fields have been customised to fit the payment application.

This page refers conceptually to two specifications:

1. EPAS Org, Sale to POI Protocol Specifications Version 1.0, dated 10 October 2010
2. BABS and CEKAB Cardholder and Operator Interface Version 4.02, dated 25 August 2009

The EPAS specification is the primary source for protocol behaviour. The BABS and CEKAB material is relevant for standardised screen layouts and display messaging.

<div id="protocol-scope"></div>

<div id="protocol-overview"></div>

## Protocol Overview

The interface between the payment application and the ECR provides a range of functionality including:

- ECR login
- Starting a transaction
- Handling message display on the ECR
- Printing receipts on the ECR
- Performing administrative functions

In an EPAS environment the ECR is the retailer's interface to the complete sales system, while the payment terminal is the customer's interface. During a customer transaction, the retailer must therefore be able to control and instruct the terminal through the ECR display and keyboard.

<div id="transport-and-encoding"></div>

## Message Transport And Encoding

All EPAS messages are XML encoded. XML schema files are used by the payment application to validate inbound messages in real time. The schema files are based on the EPAS message schemas but are extended to include the additional messages and fields used by this implementation. Messages that fail schema validation are not processed.

### TCP/IP Network Connection

When operating over a TCP/IP network connection, all messages are preceded by a four-byte length field as described in the EPAS specification.

You can find the terminal IP by pressing <code>1 4 7 3 6 9</code> from the <code>terminals closed</code> screen, then opening the <code>Status</code> menu and browsing until the terminal IP is shown.

### Default Communication Port

The default communication port for EPAS implementations is <code>3000</code>.

### Keepalive

Once connected, the ECR must send something to the terminal at regular intervals. Otherwise, the terminal will assume that the ECR has gone offline or lost connection and will terminate any ongoing service.

If the ECR has no application data to send, it can send an empty packet consisting of four zero bytes. Since the first four bytes of an EPAS message indicate the message size, this is effectively an empty message.

The ECR should aim to send something every two seconds.

The normal approach is to keep a two-second timer. Whenever something is sent to the terminal, the timer is reset. Whenever the timer fires, an empty message can be sent and the timer is reset again.

<div id="message-header"></div>

## Message Header

The EPAS specification defines a header for each message type. The header can contain the following fields:

| Component | Description |
| --- | --- |
| <code>ProtocolVersion</code> | Version of the EPAS Sale-to-POI protocol. Mandatory for a login request and absent for other messages. |
| <code>MessageClass</code> | Message class. |
| <code>MessageCategory</code> | Category of message. |
| <code>MessageType</code> | Request, response, or notification type. |
| <code>ServiceID</code> | Service ID used to identify a request and response dialogue. |
| <code>DeviceID</code> | Device-class identifier used to match a request and response pair. |
| <code>WorkstationID</code> | Identifies the terminal from the EPAS protocol perspective. Once established, messages with a different workstation ID are ignored. |
| <code>POIID</code> | Identifies the terminal in the wider payment processing system. This terminal ID is used in PPL configuration and SPDH authorisation requests. |

For compactness, the message header is not repeated inside the message tables below.

<div id="reading-the-structures"></div>

<div id="message-contents"></div>

## Message Contents

This section describes the EPAS messages that are supported. Each message is described using the conventions below.

### Field Repetitions

The column marked <code>Mult.</code> describes the minimum and maximum occurrences of a particular element or field.

| Mult. | Meaning |
| --- | --- |
| <code>[1..1]</code> | Mandatory exactly once |
| <code>[0..1]</code> | Optional, at most once |
| <code>[0..n]</code> | Optional, repeatable |

### Field Rule

The column marked <code>Rule</code> indicates any special conditions that apply to the field.

### Field Usage

The column marked <code>Usage</code> is interpreted differently depending on message direction.

On messages originating from the ECR:

- `Yes` means the payment application uses the element or attribute if it is present
- `No` means the element or attribute may occur but is ignored

On messages originating from the terminal:

- `Yes` means the payment application populates the element or attribute
- `No` means the element or attribute is either omitted or present without valid data

If an element is marked `Yes`, its children and attributes are assumed to be `Yes` unless stated otherwise. The same applies for `No`.

### Mandatory Elements

Messages from the ECR to the terminal are validated against the EPAS XML schema. That means elements that are mandatory in the schema must still be present even if they are not functionally used by Westpay.

If a data element is not used, its contents are ignored as long as the schema requirements are met.

### Variations From The EPAS Specification

This implementation adds selected fields that are not part of the base EPAS specification and also intentionally ignores some standard fields.

<div id="login-message"></div>

## Login Message

The Login request enables transaction processing and provides the key runtime configuration for the terminal, including POIID, transaction host, and configuration host.

### Login Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>LoginRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>DateTime</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>SalesSoftware</code></span> | <code>[1..1]</code> |  | No |
| <span class="epas-indent epas-indent-2"><code>ManufacturerID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>ApplicationName</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>SoftwareVersion</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>CertificationCode</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>SaleTerminalData</code></span> | <code>[0..1]</code> | Present if login involves a Sale Terminal | No |
| <span class="epas-indent epas-indent-2"><code>TerminalEnvironment</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>SaleCapabilities</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>SaleProfile</code></span> | <code>[0..1]</code> | If at least one child is present |  |
| <span class="epas-indent epas-indent-3"><code>GenericProfile</code></span> | <code>[0..1]</code> | Default <code>Standard</code> |  |
| <span class="epas-indent epas-indent-3"><code>ServiceProfiles</code></span> | <code>[0..1]</code> | If a service profile could be requested |  |
| <span class="epas-indent epas-indent-2"><code>TotalsGroupID</code></span> | <code>[0..1]</code> | Default for all transactions if present |  |
| <span class="epas-indent epas-indent-1"><code>TrainingModeFlag</code></span> | <code>[0..1]</code> | Default <code>False</code> | No |
| <span class="epas-indent epas-indent-1"><code>OperatorLanguage</code></span> | <code>[1..1]</code> | Default value for device displays | Yes |
| <span class="epas-indent epas-indent-1"><code>OperatorID</code></span> | <code>[0..1]</code> | Sent when operator identity is needed | Yes |
| <span class="epas-indent epas-indent-1"><code>ShiftNumber</code></span> | <code>[0..1]</code> | Same conditions as <code>OperatorID</code> | No |
| <span class="epas-indent epas-indent-1"><code>POISerialNumber</code></span> | <code>[0..1]</code> | If login involves a POI terminal and not the first login | No |
| <span class="epas-indent epas-indent-1"><code>ConfigData</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>TxnHostAddress</code></span> | <code>[1..1]</code> | Hostname or dotted IP, optional port |  |
| <span class="epas-indent epas-indent-2"><code>ConfigHostAddress</code></span> | <code>[1..1]</code> | Hostname or dotted IP, optional port |  |
| <span class="epas-indent epas-indent-2"><code>ConfigFile</code></span> | <code>[1..1]</code> | Not currently used |  |
| <span class="epas-indent epas-indent-1"><code>StorePay</code></span> | <code>[0..1]</code> | Svea StorePay or WebPay credentials | Yes |
| <span class="epas-indent epas-indent-2"><code>ID</code></span> | <code>[1..1]</code> | Svea web API login ID |  |
| <span class="epas-indent epas-indent-2"><code>Password</code></span> | <code>[1..1]</code> | Svea web API password |  |
| <code>ExtraPOIID</code> | <code>[0..1]</code> | Alternative TSP IDs, separated by spaces | Yes |

### Login Request Notes

| Field | Notes |
| --- | --- |
| <code>OperatorLanguage</code> | Used as the default language for device displays. |
| <code>ConfigData.TxnHostAddress</code> | Can be a hostname or dotted IP address, optionally with port. |
| <code>ConfigData.ConfigHostAddress</code> | Can be a hostname or dotted IP address, optionally with port. |
| <code>StorePay</code> | Used for Svea StorePay or WebPay credentials. |
| <code>ExtraPOIID</code> | Used for alternative TSP IDs in multi-TID scenarios. |

### Login Request Example

This example shows a login request carrying cashier identity, language, serial number, and configuration hosts.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Login" MessageType="Request" ServiceID="" WorkstationID="" POIID=""/>
  <LoginRequest OperatorLanguage="sp" OperatorID="Cashier16" ShiftNumber="2" POISerialNumber="78910AA46010005">
    <DateTime></DateTime>
    <SaleSoftware ManufacturerID="PointOfSaleCo" ApplicationName="SaleSys" SoftwareVersion="01.98.01" CertificationCode="ECTS2PS001"/>
    <SaleTerminalData />
    <ConfigData>
      <TxnHostAddress></TxnHostAddress>
      <ConfigHostAddress></ConfigHostAddress>
      <ConfigFile></ConfigFile>
    </ConfigData>
  </LoginRequest>
</SaleToPOIRequest>
```

### Login Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>LoginResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case |  |
| <span class="epas-indent epas-indent-1"><code>POISystemData</code></span> | <code>[0..1]</code> | If <code>Response.Result</code> is <code>Success</code> | Yes |
| <span class="epas-indent epas-indent-2"><code>DateTime</code></span> | <code>[1..1]</code> | Current date and time on terminal | Yes |
| <span class="epas-indent epas-indent-2"><code>POISoftware</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>ManufacturerID</code></span> | <code>[1..1]</code> | Empty |  |
| <span class="epas-indent epas-indent-3"><code>ApplicationName</code></span> | <code>[1..1]</code> | Empty |  |
| <span class="epas-indent epas-indent-3"><code>SoftwareVersion</code></span> | <code>[1..1]</code> | Payment application version |  |
| <span class="epas-indent epas-indent-3"><code>CertificationCode</code></span> | <code>[1..1]</code> | Empty |  |
| <span class="epas-indent epas-indent-2"><code>POITerminalData</code></span> | <code>[0..1]</code> | Present if login involves a POI Terminal | Yes |
| <span class="epas-indent epas-indent-3"><code>TerminalEnvironment</code></span> | <code>[1..1]</code> | <code>Attended</code> |  |
| <span class="epas-indent epas-indent-3"><code>POICapabilities</code></span> | <code>[1..1]</code> | <code>CustomerDisplay CustomerError CustomerInput MagStripe ICC</code> |  |
| <span class="epas-indent epas-indent-3"><code>POIProfile</code></span> | <code>[0..1]</code> | If at least one child is present | No |
| <span class="epas-indent epas-indent-4"><code>GenericProfile</code></span> | <code>[0..1]</code> | Default <code>Standard</code> |  |
| <span class="epas-indent epas-indent-4"><code>ServiceProfiles</code></span> | <code>[0..1]</code> | If a service profile could be requested |  |
| <span class="epas-indent epas-indent-3"><code>POISerialNumber</code></span> | <code>[1..1]</code> | Terminal serial number |  |
| <span class="epas-indent epas-indent-2"><code>POIStatus</code></span> | <code>[0..1]</code> | If <code>Response.Result</code> is <code>Success</code> | No |
| <span class="epas-indent epas-indent-3"><code>GlobalStatus</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>SecurityOKFlag</code></span> | <code>[0..1]</code> | If security module present |  |
| <span class="epas-indent epas-indent-3"><code>PEDOKFlag</code></span> | <code>[0..1]</code> | If PED present |  |
| <span class="epas-indent epas-indent-3"><code>CardReaderOKFlag</code></span> | <code>[0..1]</code> | If card reader present |  |
| <span class="epas-indent epas-indent-3"><code>PrinterOKFlag</code></span> | <code>[0..1]</code> | If printer present |  |
| <span class="epas-indent epas-indent-3"><code>CommunicationOKFlag</code></span> | <code>[0..1]</code> | If communication infrastructure present |  |
| <span class="epas-indent epas-indent-3"><code>FraudPreventionFlag</code></span> | <code>[0..1]</code> | Default <code>False</code> |  |

### Login Response Example

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Login" MessageType="Response" ServiceID="2251" WorkstationID="" POIID="52400004" />
  <LoginResponse>
    <Response Result="Success" />
    <POISystemData>
      <DateTime>2015-11-18T16:21:07.0+00:00</DateTime>
      <POISoftware ManufacturerID="" ApplicationName="" SoftwareVersion="0.0.0" CertificationCode="" />
      <POITerminalData TerminalEnvironment="Attended" POISerialNumber="D0029">
        <POICapabilities>CustomerDisplay CustomerError CustomerInput MagStripe ICC</POICapabilities>
      </POITerminalData>
    </POISystemData>
  </LoginResponse>
</SaleToPOIResponse>
```

<div id="logout-message"></div>

## Logout Message

Logout is used when login context changes or when the ECR wants the terminal to return to idle mode.

### Logout Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>LogoutRequest</code> | <code>[1..1]</code> | No children or attributes |  |

### Logout Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>LogoutResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case |  |

### Logout Request Example

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Logout" MessageType="Request" ServiceID="1" WorkstationID="" POIID=""/>
  <LogoutRequest/>
</SaleToPOIRequest>
```

### Logout Response Example

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Logout" MessageType="Response" ServiceID="2252" WorkstationID="" POIID="52400004" />
  <LogoutResponse>
    <Response Result="Success" />
  </LogoutResponse>
</SaleToPOIResponse>
```

<div id="admin-message"></div>

## Admin Message

Admin requests trigger terminal-level administrative operations that are not tied to an active transaction.

### Admin Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>AdminRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>ServiceIdentification</code></span> | <code>[0..1]</code> | Required service name | Yes |
| <span class="epas-indent epas-indent-1"><code>OperatorID</code></span> | <code>[0..1]</code> | Used for <code>HostLogin</code> when merchants share a terminal | Yes |

### ServiceIdentification Values

| Value | Function |
| --- | --- |
| <code>ResetMerchantPassword</code> | Resets the merchant password. |
| <code>PrintLastEMVTransaction</code> | Prints EMV data from the last transaction. |
| <code>PrintTerminalConfig</code> | Prints terminal configuration details. |
| <code>ExtractLogFiles</code> | Sends the current trace log to the ECR over FTP on port 21. |
| <code>LogLevel_0</code> to <code>LogLevel_4</code> | Changes terminal logging verbosity. |
| <code>UpdateParameters</code> | Requests parameter download and install from the PPL server. |
| <code>HostLogin</code> | Performs a SPDH host login transaction. |
| <code>ExtractTransactions</code> | Requests a summary of recent transactions. |

### Admin Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>AdminResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> | Yes |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case | Yes |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case | Yes |
| <span class="epas-indent epas-indent-1"><code>AdditionalData</code></span> | <code>[0..1]</code> | Additional data depending on request | Yes |

### Admin Request Examples

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Admin" MessageType="Request" ServiceID="1" WorkstationID="" POIID=""/>
  <AdminRequest>
    <ServiceIdentification>PrintLastEMV</ServiceIdentification>
    <OperatorID/>
  </AdminRequest>
</SaleToPOIRequest>
```

```xml
<SaleToPOIRequest>
  <MessageHeader MessageClass="Service" MessageCategory="Admin" MessageType="Request" ServiceID="2254" WorkstationID="" POIID="52400004" />
  <AdminRequest>
    <ServiceIdentification>HostLogin</ServiceIdentification>
  </AdminRequest>
</SaleToPOIRequest>
```

```xml
<SaleToPOIRequest>
  <MessageHeader MessageClass="Service" MessageCategory="Admin" MessageType="Request" ServiceID="2254" WorkstationID="" POIID="52400004" />
  <AdminRequest>
    <ServiceIdentification>UpdateParameters</ServiceIdentification>
  </AdminRequest>
</SaleToPOIRequest>
```

### Admin Response Example

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Admin" MessageType="Response" ServiceID="2254" WorkstationID="" POIID="52400004" />
  <AdminResponse>
    <Response Result="Success" />
  </AdminResponse>
</SaleToPOIResponse>
```

### Admin Function - ExtractTransactions

The EPAS `AdminRequest` message is also used for selected out-of-protocol requests from the ECR to the payment application. One of them is `ExtractTransactions`, which returns a summary of recent financial transactions.

In this context, a transaction means a financial transaction that was either sent online or added to the Store & Forward queue for later online submission. Administrative transactions are not recorded.

The payment application does not store all transactions indefinitely. At the time of writing, roughly 30 days of transactions are retained in the local database.

### ExtractTransactions Request

The normal EPAS `AdminRequest` does not allow extra parameters, but for `ExtractTransactions` it is useful to specify a date range. This is done by adding the attributes `StartDate` and `EndDate` to the `ServiceIdentification` element.

The dates are formatted as `yyyyMMddHHmmss`.

### ExtractTransactions Request Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Admin" MessageType="Request" ServiceID="2795" WorkstationID="" POIID="52400004" />
  <AdminRequest>
    <ServiceIdentification StartDate="20160403170641" EndDate="20160413180641">ExtractTransactions</ServiceIdentification>
  </AdminRequest>
</SaleToPOIRequest>
```

### ExtractTransactions Response

The response uses the non-standard `AdditionalData` element inside `AdminResponse`. In this flow, `AdditionalData` contains a `Transactions` element, which in turn contains zero or more `Transaction` elements represented through attributes.

If no transactions exist for the requested period, or if `EndDate` is earlier than `StartDate`, the `Transactions` element is returned empty.

If `StartDate` or `EndDate` is missing or cannot be parsed, the terminal returns a standard EPAS error response.

| Attribute | Meaning |
| --- | --- |
| <code>transdate</code> | Transaction date and time in `yyyyMMddHHmmss` format |
| <code>type</code> | Transaction type such as `Purchase`, `Refund`, `Cash advance`, or `Other`. Reversal transactions are identified with values such as `Purchase reversal`. |
| <code>amount</code> | Total transaction value in sub-units of the operating currency. For example, `320.00 SEK` is returned as `32000`. |
| <code>extra</code> | Extra or tip amount in sub-units of the operating currency. This amount is included in `amount`. |
| <code>cashback</code> | Cashback amount in sub-units of the operating currency. This amount is included in `amount`. |
| <code>reference</code> | Retrieval reference number for the transaction. Reversals reuse the same reference number as the original transaction. |
| <code>authcode</code> | Transaction authorisation code. Codes beginning with `L` are locally authorised. |
| <code>hostresponse</code> | Authorisation-host response value. This is `0` for locally authorised transactions. |
| <code>institution</code> | Card-provider institution from terminal configuration |
| <code>batch</code> | Transaction batch number. Batch-closure transactions are not recorded, but a changed batch value indicates that a batch boundary has passed. |
| <code>cardname</code> | Card name from terminal configuration or card data |

### ExtractTransactions Response Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Admin" MessageType="Response" ServiceID="2791" WorkstationID="" POIID="52400004" />
  <AdminResponse>
    <Response Result="Success" />
    <AdditionalData>
      <Transactions>
        <Transaction transdate="20160407115756" type="Purchase" amount="12500" extra="0" cashback="0" reference="000000402012" authcode="832322 B" hostresponse="1" institution="SWE" batch="146" cardname="MAESTRO" />
        <Transaction transdate="20160408174406" type="Purchase" amount="12500" extra="0" cashback="0" reference="000000402013" authcode="244642 B" hostresponse="1" institution="SWE" batch="146" cardname="MAESTRO" />
        <Transaction transdate="20160413171904" type="Purchase" amount="12500" extra="0" cashback="0" reference="000000402014" authcode="931131 B" hostresponse="1" institution="SWE" batch="146" cardname="MAESTRO" />
        <Transaction transdate="20160413171921" type="Refund" amount="12500" extra="0" cashback="0" reference="000000402015" authcode="L00188" hostresponse="0" institution="SWE" batch="146" cardname="MAESTRO" />
        <Transaction transdate="20160413171951" type="Purchase" amount="40000" extra="0" cashback="0" reference="000000402016" authcode="308825 B" hostresponse="1" institution="SWE" batch="146" cardname="VISA" />
        <Transaction transdate="20160413172001" type="Purchase reversal" amount="40000" extra="0" cashback="0" reference="000000402016" authcode="308825 B" hostresponse="" institution="SWE" batch="146" cardname="VISA" />
        <Transaction transdate="20160413172318" type="Purchase" amount="40000" extra="0" cashback="0" reference="000000402017" authcode="745320 B" hostresponse="1" institution="SWE" batch="146" cardname="VISA" />
        <Transaction transdate="20160413174149" type="Purchase" amount="99900" extra="11100" cashback="11100" reference="000000402018" authcode="117149 B" hostresponse="1" institution="SWE" batch="146" cardname="VISA" />
        <Transaction transdate="20160413174212" type="Purchase" amount="66600" extra="11100" cashback="22200" reference="000000402019" authcode="626301 B" hostresponse="1" institution="SWE" batch="146" cardname="VISA" />
        <Transaction transdate="20160413174846" type="Cash advance" amount="30000" extra="0" cashback="0" reference="000000402020" authcode="687173 B" hostresponse="1" institution="SWE" batch="146" cardname="VISA" />
      </Transactions>
    </AdditionalData>
  </AdminResponse>
</SaleToPOIResponse>
```

<div id="enable-service-message"></div>

## Enable Service Message

Enable Service lets the ECR open or close the card readers outside an active payment, for example in swipe-ahead or early-card scenarios.

### Enable Service Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>EnableService</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>TransactionAction</code></span> | <code>[1..1]</code> | <code>StartTransaction</code> or <code>AbortTransaction</code> | Yes |
| <span class="epas-indent epas-indent-1"><code>ServicesEnabled</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-1"><code>DisplayOutput</code></span> | <code>[0..1]</code> | Display abort or state message to customer | No |
| <span class="epas-indent epas-indent-2"><code>Device</code></span> | <code>[1..1]</code> | <code>CustomerDisplay</code> |  |
| <span class="epas-indent epas-indent-2"><code>InfoQualify</code></span> | <code>[1..1]</code> | <code>Error</code> |  |
| <span class="epas-indent epas-indent-2"><code>OutputContent</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>OutputFormat</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>PredefinedContent</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>ReferenceID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>Language</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>OutputText</code></span> | <code>[0..n]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>Text</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>CharacterSet</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>Font</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>StartRow</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>StartColumn</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>Color</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>CharacterWidth</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>CharacterHeight</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>CharacterStyle</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-4"><code>Alignment</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>OutputXHTML</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-2"><code>OutputSignature</code></span> | <code>[0..1]</code> | If text must be protected |  |

### TransactionAction Values

| Value | Meaning |
| --- | --- |
| <code>StartTransaction</code> | Opens the card readers and begins card acquisition ahead of the transaction. |
| <code>AbortTransaction</code> | Closes the readers and stops card processing. |

### Enable Service Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>EnableService</code> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case |  |

### Enable Service Request Example

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="EnableService" MessageType="Request" ServiceID="1" WorkstationID="" POIID=""/>
  <EnableServiceRequest TransactionAction="StartTransaction" />
</SaleToPOIRequest>
```

### Enable Service Response Example

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="EnableService" MessageType="Response" ServiceID="2255" WorkstationID="" POIID="52400004" />
  <EnableServiceResponse>
    <Response Result="Success" />
  </EnableServiceResponse>
</SaleToPOIResponse>
```

<div id="payment-message"></div>

## Payment Message

Payment is the core transactional message. A request can include the amount immediately or defer it for early-PIN or swipe-ahead flows.

### Payment Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>PaymentRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>SaleData</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>OperatorID</code></span> | <code>[0..1]</code> | If different from Login | No |
| <span class="epas-indent epas-indent-2"><code>OperatorLanguage</code></span> | <code>[0..1]</code> | If different from Login | No |
| <span class="epas-indent epas-indent-2"><code>ShiftNumber</code></span> | <code>[0..1]</code> | If different from Login | No |
| <span class="epas-indent epas-indent-2"><code>SaleTransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>SaleReferenceID</code></span> | <code>[0..1]</code> | If payment reservation | No |
| <span class="epas-indent epas-indent-2"><code>SaleTerminalData</code></span> | <code>[0..1]</code> | If not empty | No |
| <span class="epas-indent epas-indent-3"><code>TerminalEnvironment</code></span> | <code>[0..1]</code> | If modified since Login |  |
| <span class="epas-indent epas-indent-3"><code>SaleCapabilities</code></span> | <code>[0..1]</code> | If modified since Login |  |
| <span class="epas-indent epas-indent-3"><code>TotalsGroupID</code></span> | <code>[0..1]</code> | If modified or newly used |  |
| <span class="epas-indent epas-indent-2"><code>SaleToPOIData</code></span> | <code>[0..1]</code> | Stored with transaction | No |
| <span class="epas-indent epas-indent-2"><code>SaleToAcquirerData</code></span> | <code>[0..1]</code> | Sent to acquirer if present | No |
| <span class="epas-indent epas-indent-2"><code>SaleToIssuerData</code></span> | <code>[0..1]</code> | Sent to acquirer if present | No |
| <span class="epas-indent epas-indent-3"><code>StatementReference</code></span> | <code>[0..1]</code> | Printed on bank statement | No |
| <span class="epas-indent epas-indent-1"><code>PaymentTransaction</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>AmountsReq</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>Currency</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>RequestedAmount</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>CashBackAmount</code></span> | <code>[0..1]</code> | If cashback requested | Yes |
| <span class="epas-indent epas-indent-3"><code>TipAmount</code></span> | <code>[0..1]</code> | <code>0</code> disables tipping for transaction | No |
| <span class="epas-indent epas-indent-3"><code>PaidAmount</code></span> | <code>[0..1]</code> | If <code>SplitPaymentFlag</code> is true | No |
| <span class="epas-indent epas-indent-3"><code>MinimumAmountToDeliver</code></span> | <code>[0..1]</code> | Reservation or minimum amount case | No |
| <span class="epas-indent epas-indent-3"><code>MaximumCashBackAmount</code></span> | <code>[0..1]</code> | Max cashback allowed | No |
| <span class="epas-indent epas-indent-3"><code>MinimumSplitAmount</code></span> | <code>[0..1]</code> | Minimum split amount | No |
| <span class="epas-indent epas-indent-2"><code>OriginalTransaction</code></span> | <code>[0..1]</code> | For refund or reservation updates | No |
| <span class="epas-indent epas-indent-3"><code>POITransactionID</code></span> | <code>[0..1]</code> | If <code>SaleReferenceID</code> is insufficient |  |
| <span class="epas-indent epas-indent-4"><code>TransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>TimeStamp</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>POIID</code></span> | <code>[0..1]</code> | If original transaction is from another POI | No |
| <span class="epas-indent epas-indent-3"><code>ReuseCardDataFlag</code></span> | <code>[0..1]</code> | Default <code>True</code> | No |
| <span class="epas-indent epas-indent-3"><code>ApprovalCode</code></span> | <code>[0..1]</code> | If referral | No |
| <span class="epas-indent epas-indent-2"><code>TransactionConditions</code></span> | <code>[0..1]</code> | If one child is present | Yes |
| <span class="epas-indent epas-indent-3"><code>AllowedPaymentBrand</code></span> | <code>[0..n]</code> | Restrict brand if present | No |
| <span class="epas-indent epas-indent-3"><code>AllowedLoyaltyBrand</code></span> | <code>[0..n]</code> | Restrict brand if present | No |
| <span class="epas-indent epas-indent-3"><code>LoyaltyHandling</code></span> | <code>[0..1]</code> | Default <code>Allowed</code> | No |
| <span class="epas-indent epas-indent-3"><code>CustomerLanguage</code></span> | <code>[0..1]</code> | If customer selected language in ECR | No |
| <span class="epas-indent epas-indent-3"><code>ForceOnlineFlag</code></span> | <code>[0..1]</code> | Default <code>False</code> | No |
| <span class="epas-indent epas-indent-3"><code>ForceEntryMethod</code></span> | <code>[0..n]</code> | Restrict entry mode | No |
| <span class="epas-indent epas-indent-3"><code>MerchantCategoryCode</code></span> | <code>[0..1]</code> | Specific MCC required | No |
| <span class="epas-indent epas-indent-3"><code>AllowChipXpress</code></span> | <code>[0..1]</code> | Default <code>true</code>; <code>false</code> disables feature | Yes |
| <span class="epas-indent epas-indent-3"><code>WaitCardRemoval</code></span> | <code>[0..1]</code> | Default <code>true</code>; <code>false</code> completes before card removal | Yes |
| <span class="epas-indent epas-indent-3"><code>DisableTip</code></span> | <code>[0..1]</code> | Default <code>false</code>; <code>true</code> disables tip entry | Yes |
| <span class="epas-indent epas-indent-3"><code>DisableBankAxept</code></span> | <code>[0..1]</code> | Default <code>false</code>; <code>true</code> disables special handling | Yes |
| <span class="epas-indent epas-indent-2"><code>SaleItem</code></span> | <code>[0..n]</code> | If purchased products are needed | Yes |
| <span class="epas-indent epas-indent-3"><code>ItemID</code></span> | <code>[1..1]</code> | Required by schema when <code>SaleItem</code> is present | Yes |
| <span class="epas-indent epas-indent-3"><code>ProductCode</code></span> | <code>[1..1]</code> | Product group or code | Yes |
| <span class="epas-indent epas-indent-3"><code>EanUpc</code></span> | <code>[0..1]</code> | If host protocol supports it | No |
| <span class="epas-indent epas-indent-3"><code>UnitOfMeasure</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>Quantity</code></span> | <code>[0..1]</code> | If host protocol supports it | No |
| <span class="epas-indent epas-indent-3"><code>UnitPrice</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>ItemAmount</code></span> | <code>[1..1]</code> | Required by schema when <code>SaleItem</code> is present | Yes |
| <span class="epas-indent epas-indent-3"><code>TaxCode</code></span> | <code>[0..1]</code> | If host protocol supports it | No |
| <span class="epas-indent epas-indent-3"><code>SaleChannel</code></span> | <code>[0..1]</code> | If host protocol supports it | No |
| <span class="epas-indent epas-indent-3"><code>AdditionalProductInfo</code></span> | <code>[0..1]</code> | If host protocol supports it | No |
| <span class="epas-indent epas-indent-1"><code>PaymentData</code></span> | <code>[0..1]</code> | If one child is present | Yes |
| <span class="epas-indent epas-indent-2"><code>PaymentType</code></span> | <code>[0..1]</code> | Default <code>Normal</code> | Yes |
| <span class="epas-indent epas-indent-2"><code>Method</code></span> | <code>[0..1]</code> | Alternative payment method: <code>Swish</code>, <code>Vipps</code>, <code>Klarna</code> | Yes |
| <span class="epas-indent epas-indent-2"><code>ReferenceNumber</code></span> | <code>[0..1]</code> | Required for reversal of alternative payment method | Yes |
| <span class="epas-indent epas-indent-2"><code>SplitPaymentFlag</code></span> | <code>[0..1]</code> | Default <code>False</code> | No |
| <span class="epas-indent epas-indent-2"><code>RequestedReservationTimePeriod</code></span> | <code>[0..1]</code> | Reservation period requested | No |
| <span class="epas-indent epas-indent-2"><code>CardAcquisitionReference</code></span> | <code>[0..1]</code> | If card data comes from prior acquisition | No |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  | No |
| <span class="epas-indent epas-indent-2"><code>PaymentInstrumentData</code></span> | <code>[0..1]</code> | If Sale System read payment instrument | Yes |
| <span class="epas-indent epas-indent-3"><code>PaymentInstrumentType</code></span> | <code>[1..1]</code> | Only <code>Card</code> accepted | Yes |
| <span class="epas-indent epas-indent-3"><code>CardData</code></span> | <code>[0..1]</code> | If <code>PaymentInstrumentType</code> is <code>Card</code> | Yes |
| <span class="epas-indent epas-indent-4"><code>EntryMethod</code></span> | <code>[1..1]</code> | <code>Magstripe</code> or <code>Manual</code> | Yes |
| <span class="epas-indent epas-indent-4"><code>SensitiveCardData</code></span> | <code>[0..1]</code> | Unprotected or enveloped structure | Yes |
| <span class="epas-indent epas-indent-4"><code>PAN</code></span> | <code>[0..1]</code> | If entry is file, keyed, or manual | Yes |
| <span class="epas-indent epas-indent-4"><code>CardSeqNumb</code></span> | <code>[0..1]</code> | If available on card | No |
| <span class="epas-indent epas-indent-4"><code>ExpirationDate</code></span> | <code>[0..1]</code> | If available on card | Yes |
| <span class="epas-indent epas-indent-4"><code>TrackData</code></span> | <code>[0..3]</code> | If entry is MagStripe or RFID | Yes |
| <span class="epas-indent epas-indent-5"><code>TrackNumb</code></span> | <code>[0..1]</code> | Default <code>2</code> | No |
| <span class="epas-indent epas-indent-5"><code>TrackFormat</code></span> | <code>[0..1]</code> | Default <code>ISO</code> | No |
| <span class="epas-indent epas-indent-5"><code>TrackValue</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>LoyaltyData</code></span> | <code>[0..n]</code> | Loyalty cards used with payment | No |
| <span class="epas-indent epas-indent-2"><code>CardAcquisitionReference</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>LoyaltyAccountID</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>EntryMethod</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>IdentificationType</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>LoyaltyID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>LoyaltyAmount</code></span> | <code>[0..1]</code> | Additional loyalty award |  |
| <span class="epas-indent epas-indent-3"><code>LoyaltyUnit</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>Currency</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>AmountValue</code></span> | <code>[1..1]</code> |  |  |

### Payment Request Notes

| Field | Notes |
| --- | --- |
| <code>PaymentData.PaymentType</code> | Default is <code>Normal</code>. Westpay also supports <code>Refund</code> and <code>CashAdvance</code>. |
| <code>PaymentData.Method</code> | Used to force a specific alternative payment method such as <code>Swish</code>, <code>Vipps</code>, or <code>Klarna</code>. |
| <code>PaymentData.ReferenceNumber</code> | Required for reversal of an alternative payment method transaction. |
| <code>TransactionConditions.AllowChipXpress</code> | Set <code>false</code> to disable ChipXpress. |
| <code>TransactionConditions.WaitCardRemoval</code> | Set <code>false</code> to return the payment response before card removal. |
| <code>TransactionConditions.DisableTip</code> | Set <code>true</code> to disable tip entry. |
| <code>TransactionConditions.DisableBankAxept</code> | Set <code>true</code> to disable BankAxept special handling. |

### Payment Request Examples

These examples show three useful request variants that complement the field tables:

- Standard payment or refund shape with <code>AmountsReq</code>, <code>TransactionConditions</code>, and <code>SaleItem</code>.
- Manually keyed card data using <code>PaymentInstrumentData</code>.
- Track-data based card submission using <code>SensitiveCardData.TrackData</code>.

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Payment" MessageType="Request" ServiceID="" WorkstationID="" POIID=""/>
  <PaymentRequest>
    <SaleData OperatorID="">
      <SaleTransactionID TransactionID="" TimeStamp=""/>
    </SaleData>
    <PaymentTransaction>
      <AmountsReq Currency="SEK" RequestedAmount="0.00" CashBackAmount="0.00"/>
      <TransactionConditions AllowChipXpress="true" WaitCardRemoval="true" DisableTip="false" DisableBankAxept="false"/>
      <SaleItem ItemID="1" ProductCode="000" ItemAmount="0"/>
    </PaymentTransaction>
    <PaymentData PaymentType="Refund"/>
  </PaymentRequest>
</SaleToPOIRequest>
```

```xml
<PaymentData>
  <PaymentInstrumentData PaymentInstrumentType="Card">
    <CardData EntryMethod="Manual">
      <SensitiveCardData PAN="" CardSeqNumb="" ExpirationDate=""/>
    </CardData>
  </PaymentInstrumentData>
</PaymentData>
```

```xml
<PaymentData>
  <PaymentInstrumentData PaymentInstrumentType="Card">
    <CardData EntryMethod="Magstripe">
      <SensitiveCardData>
        <TrackData TrackValue=""/>
      </SensitiveCardData>
    </CardData>
  </PaymentInstrumentData>
</PaymentData>
```

### Payment Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>PaymentResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> | Yes |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case | Yes |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case | Yes |
| <span class="epas-indent epas-indent-1"><code>POIData</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>POITransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>BatchID</code></span> | <code>[0..1]</code> | If result is <code>Success</code> or <code>Partial</code> | No |
| <span class="epas-indent epas-indent-1"><code>PaymentResult</code></span> | <code>[0..1]</code> | If one child is present | Yes |
| <span class="epas-indent epas-indent-2"><code>PaymentType</code></span> | <code>[0..1]</code> | Copy, default <code>Normal</code> | Yes |
| <span class="epas-indent epas-indent-2"><code>PaymentInstrumentData</code></span> | <code>[0..1]</code> | If a payment instrument is analysed | No |
| <span class="epas-indent epas-indent-2"><code>AmountsResp</code></span> | <code>[0..1]</code> | If result is <code>Success</code> or <code>Partial</code> |  |
| <span class="epas-indent epas-indent-3"><code>AuthorizedAmount</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>TotalRebatesAmount</code></span> | <code>[0..1]</code> | If rebate exists | No |
| <span class="epas-indent epas-indent-3"><code>TotalFeesAmount</code></span> | <code>[0..1]</code> | If fees were charged | No |
| <span class="epas-indent epas-indent-3"><code>CashBackAmount</code></span> | <code>[0..1]</code> | If cashback service was performed | No |
| <span class="epas-indent epas-indent-3"><code>TipAmount</code></span> | <code>[0..1]</code> | If payment with tip was requested | No |
| <span class="epas-indent epas-indent-2"><code>CurrencyConversion</code></span> | <code>[0..n]</code> | If Sale needs conversion info | No |
| <span class="epas-indent epas-indent-3"><code>ConvertedAmount</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>AmountValue</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>Currency</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>ForeignAmount</code></span> | <code>[0..1]</code> | If pre-conversion amount is required |  |
| <span class="epas-indent epas-indent-3"><code>Declaration</code></span> | <code>[0..1]</code> | If customer declaration is needed |  |
| <span class="epas-indent epas-indent-1"><code>MerchantOverrideFlag</code></span> | <code>[0..1]</code> | Default <code>False</code> | No |
| <span class="epas-indent epas-indent-1"><code>AllowedReservationTimePeriod</code></span> | <code>[0..1]</code> | Reservation-related success case | No |
| <span class="epas-indent epas-indent-1"><code>AllowedProduct</code></span> | <code>[0..n]</code> | If <code>PaymentRestriction</code> occurred | No |
| <span class="epas-indent epas-indent-1"><code>PaymentAcquirerData</code></span> | <code>[0..1]</code> | If card PAN is readable | No |
| <span class="epas-indent epas-indent-1"><code>LoyaltyResult</code></span> | <code>[0..n]</code> | Loyalty cards used with payment transaction | No |

### Payment Response Example

This response shows the minimal successful payment response shape used in the tests.

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Payment" MessageType="Response" ServiceID="1" WorkstationID="1" POIID="80000001" />
  <PaymentResponse>
    <Response Result="Success" />
    <POIData>
      <POITransactionID TransactionID="1234567891234" TimeStamp="2023-02-01T15:37:45.0+00:00" />
    </POIData>
    <PaymentResult PaymentType="Normal">
      <AmountsResp AuthorizedAmount="550.25" />
    </PaymentResult>
  </PaymentResponse>
</SaleToPOIResponse>
```

<div id="loyalty-message"></div>

## Loyalty Message

Loyalty messages are used when the terminal identifies a loyalty card and needs the ECR to participate in the flow.

### Loyalty Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>LoyaltyRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>SaleData</code></span> | <code>[1..1]</code> | Same shape as <code>PaymentRequest.SaleData</code> |  |
| <span class="epas-indent epas-indent-2"><code>OperatorID</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-2"><code>OperatorLanguage</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-2"><code>ShiftNumber</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-2"><code>SaleTransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> | Included but not set |  |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> | Included but not set |  |
| <span class="epas-indent epas-indent-1"><code>LoyaltyTransaction</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>LoyaltyTransactionType</code></span> | <code>[1..1]</code> | Uses same transaction types as payment | Yes |
| <span class="epas-indent epas-indent-2"><code>Currency</code></span> | <code>[0..1]</code> | If <code>TotalAmount</code> is present and differs from default | Yes |
| <span class="epas-indent epas-indent-2"><code>TotalAmount</code></span> | <code>[0..1]</code> | If loyalty transaction is linked to payment | Yes |
| <span class="epas-indent epas-indent-2"><code>OriginalTransaction</code></span> | <code>[0..1]</code> | Refund-related loyalty transaction types | No |
| <span class="epas-indent epas-indent-2"><code>TransactionConditions</code></span> | <code>[0..1]</code> | If one child is present | No |
| <span class="epas-indent epas-indent-2"><code>SaleItem</code></span> | <code>[0..n]</code> | If relevant to loyalty transaction | No |
| <span class="epas-indent epas-indent-1"><code>LoyaltyData</code></span> | <code>[0..n]</code> | If content is not empty | Yes |
| <span class="epas-indent epas-indent-2"><code>CardAcquisitionReference</code></span> | <code>[0..1]</code> | If loyalty account came from previous acquisition | No |
| <span class="epas-indent epas-indent-2"><code>LoyaltyAccountID</code></span> | <code>[0..1]</code> | If Sale System identifies loyalty account | Yes |
| <span class="epas-indent epas-indent-3"><code>EntryMethod</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>IdentificationType</code></span> | <code>[1..1]</code> | Always <code>PAN</code> |  |
| <span class="epas-indent epas-indent-3"><code>LoyaltyID</code></span> | <code>[1..1]</code> | Loyalty card number or ID |  |
| <span class="epas-indent epas-indent-2"><code>LoyaltyAmount</code></span> | <code>[0..1]</code> | If not computed from <code>TotalAmount</code> | No |

### Loyalty Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>LoyaltyResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case |  |
| <span class="epas-indent epas-indent-1"><code>POIData</code></span> | <code>[1..1]</code> |  | No |
| <span class="epas-indent epas-indent-2"><code>POITransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>BatchID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>LoyaltyResult</code></span> | <code>[0..n]</code> | See Payment response structure | No |

### Loyalty Response Examples

Two common response shapes exist in the test data: one carrying both <code>DeviceID</code> and <code>ServiceID</code>, and one using the NSID-oriented header variant.

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Loyalty" MessageType="Response" DeviceID="1" ServiceID="1" WorkstationID="" POIID=""/>
  <LoyaltyResponse>
    <Response Result="Success"/>
    <POIData BatchID="">
      <POITransactionID TransactionID="" TimeStamp="2023-02-01T15:37:00.0+00:00"/>
    </POIData>
  </LoyaltyResponse>
</SaleToPOIResponse>
```

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Loyalty" MessageType="Response" DeviceID="2" WorkstationID="" POIID=""/>
  <LoyaltyResponse>
    <Response Result="Success"/>
    <POIData BatchID="">
      <POITransactionID TransactionID="" TimeStamp="2023-02-01T15:37:00.0+00:00"/>
    </POIData>
  </LoyaltyResponse>
</SaleToPOIResponse>
```

<div id="additional-supported-messages"></div>

## Additional Supported Messages

The source specification also defines the following message groups:

- <code>Reversal</code> for reversing a prior payment
- <code>GetLastTransaction</code> for retrieving the latest transaction summary
- <code>Display</code> for terminal-to-ECR or ECR-to-terminal display instructions
- <code>InputResponse</code> for cashier or customer input results
- <code>PrintRequest</code> in both directions
- <code>AbortRequest</code> for cancelling an ongoing service
- <code>EventNotification</code> for status, card, reject, and event-log notifications
- <code>GetTotals</code> for non-closing totals retrieval

### Abort Request Example

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Abort" MessageType="Request" ServiceID="" WorkstationID="" POIID=""/>
  <AbortRequest>
    <MessageReference MessageCategory="Payment" ServiceID=""/>
    <AbortReason>
    </AbortReason>
  </AbortRequest>
</SaleToPOIRequest>
```

Abort request with explicit reason:

```xml
<SaleToPOIRequest>
  <MessageHeader MessageClass="Service" MessageCategory="Abort" MessageType="Request" ServiceID="106" WorkstationID="" POIID="52400004" />
  <AbortRequest>
    <MessageReference MessageCategory="Payment" ServiceID="105" />
    <AbortReason>Abort button clicked</AbortReason>
  </AbortRequest>
</SaleToPOIRequest>
```

### Reversal Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>ReversalRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>OriginalPOITransaction</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>POITransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>ReuseCardDataFlag</code></span> | <code>[0..1]</code> | Default <code>True</code> | No |
| <span class="epas-indent epas-indent-1"><code>ReversalReason</code></span> | <code>[0..1]</code> |  | Yes |

### Reversal Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>ReversalResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case |  |
| <span class="epas-indent epas-indent-1"><code>POIData</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>POITransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>TransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>TimeStamp</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>ReversalResult</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>TotalAuthorizedAmount</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>CustomerOrderID</code></span> | <code>[0..1]</code> |  | Yes |

### Reversal Request Example

This example shows the request shape used when a prior POI transaction is referenced for reversal.

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="Reversal" MessageType="Request" ServiceID="" WorkstationID="" POIID=""/>
  <ReversalRequest ReversalReason="">
    <OriginalTransaction WorkstationID="" POIID="">
      <POITransactionID TransactionID="" TimeStamp=""/>
    </OriginalTransaction>
    <OperatorID></OperatorID>
  </ReversalRequest>
</SaleToPOIRequest>
```

### Reversal Response Example

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Reversal" MessageType="Response" ServiceID="77" WorkstationID="" POIID="52400004" />
  <ReversalResponse>
    <Response Result="Success" />
    <POIData>
      <POITransactionID TransactionID="" TimeStamp="0001-01-01T00:00:00.0+00:00" />
    </POIData>
  </ReversalResponse>
</SaleToPOIResponse>
```

<div id="getlasttransaction-message"></div>

## GetLastTransaction Message

`GetLastTransaction` is used to retrieve a summary of the latest transaction known to the terminal.

### GetLastTransaction Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>GetLastTransactionRequest</code> | <code>[1..1]</code> | No children or attributes | Yes |

### GetLastTransaction Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>GetLastTransactionResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>Result</code></span> | <code>[1..1]</code> | <code>Success</code> or <code>Failure</code> |  |
| <span class="epas-indent epas-indent-1"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Error classification in failure case |  |
| <span class="epas-indent epas-indent-1"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Problem description in failure case |  |
| <span class="epas-indent epas-indent-1"><code>POIData</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>POITransactionID</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>TransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>TimeStamp</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>BatchID</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-1"><code>PaymentResult</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>AmountsResp</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>AuthorizedAmount</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>CashBackAmount</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>TipAmount</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PaymentType</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>OnlineFlag</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>AuthenticationMethod</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>CapturedSignatureFlag</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>ValidityDate</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PaymentInstrumentData</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>PaymentInstrumentType</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>CardData</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>PaymentBrand</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>MaskedPAN</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>EntryMethod</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>CardCountryCode</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>PaymentToken</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>PaymentAccountRef</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>CurrencyConversion</code></span> | <code>[0..n]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>ConvertedAmount</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>AmountValue</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>Currency</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>ForeignAmount</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>MarkupDescription</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>Declaration</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PaymentAcquirerData</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>AcquirerID</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>AcquirerPOIID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>AcquirerTransactionID</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>TransactionID</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>TimeStamp</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>ApprovalCode</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>ResponseCode</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>MerchantReference</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>RetrievalReferenceNumber</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>MerchantOverrideFlag</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>LoyaltyBrand</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>LoyaltyResult</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PrePaidData</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>Instalment</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PaymentReceipt</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>AlternativePaymentMethod</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>ExtAuth</code></span> | <code>[0..1]</code> |  | Yes |

### GetLastTransaction Request Example

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="GetLastTransaction" MessageType="Request" ServiceID="1" WorkstationID="" POIID="80000001"/>
  <GetLastTransactionRequest/>
</SaleToPOIRequest>
```

### GetLastTransaction Response Example

The automated tests contain verified response payloads for several outcomes:

- Successful card payment response
- Successful Swish payment response
- Failure response

Representative card-payment response:

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="GetLastTransaction" MessageType="Response" ServiceID="1" WorkstationID="" POIID="80000001" />
  <GetLastTransactionResponse OperatorId="cashier-16">
    <Response Result="Success" />
    <MerchantData Name="Westpay AB" Address="Kanalvägen 12" City="Upplands Väsby" ZipCode="12345" PhoneNumber="08123456789" OrganisationNumber="123456-7890" HelplineNumber="020222222" BankAgentName="BAN" AcquirerReference="" />
    <Transaction Type="Debit" Status="AUTHORISED" TransactionID="8000000112345" BatchNumber="1" TimeStamp="2023-02-01T15:37:45.0+00:00" PaymentType="Normal" AuthorizedAmount="550.55" CashBackAmount="200.00" VATAmount="125.00" GratuityAmount="10.11" CashAdvanceChargeAmount="40.00" CurrencyCode="SEK" PaymentCode="888888" PaymentMethod="Card" />
    <Card MerchantPAN="123456******7890" CustomerPAN="************7890" Name="Not a Mastercard" CreditDebit="CREDIT">
      <Auth Responder="0" Channel="1" ResponseCode="001" ApprovalCode="895634" PosEntryMode="C" FinancialInstitution="ELV" IdMethod="A" VerifiedByDevice="False" />
      <EMV AID="A0000000041010" TVR="8010000000" TSI="E800" ResponseCode="00" PANSeqNo="73" />
    </Card>
  </GetLastTransactionResponse>
</SaleToPOIResponse>
```

Swish-focused response variant:

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="GetLastTransaction" MessageType="Response" ServiceID="1" WorkstationID="" POIID="80000001" />
  <GetLastTransactionResponse OperatorId="cashier-16">
    <Response Result="Success" />
    <Transaction Type="Unknown" Status="AUTHORISED" TransactionID="8000000112345" BatchNumber="" TimeStamp="2023-02-01T15:37:45.0+00:00" PaymentType="Normal" AuthorizedAmount="550.55" CashBackAmount="0.00" VATAmount="0.00" GratuityAmount="0.00" CashAdvanceChargeAmount="0.00" CurrencyCode="SEK" PaymentMethod="Card" />
    <MerchantReceipt>...Swish...</MerchantReceipt>
    <CustomerReceipt>...Swish...</CustomerReceipt>
  </GetLastTransactionResponse>
</SaleToPOIResponse>
```

Failure variant:

```xml
<SaleToPOIResponse>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="GetLastTransaction" MessageType="Response" ServiceID="1" WorkstationID="" POIID="80000001" />
  <GetLastTransactionResponse>
    <Response Result="Failure" ErrorCondition="None">
      <AdditionalResponse />
    </Response>
    <Transaction Type="Debit" Status="CANCELLED" TransactionID="8000000112345" BatchNumber="1" TimeStamp="2023-02-01T15:37:45.0+00:00" PaymentType="Normal" AuthorizedAmount="550.55" CashBackAmount="200.00" VATAmount="125.00" GratuityAmount="10.11" CashAdvanceChargeAmount="40.00" CurrencyCode="SEK" PaymentCode="888888" PaymentMethod="Card" />
    <Card MerchantPAN="" CustomerPAN="************7890" Name="Not a Mastercard" CreditDebit="CREDIT">
      <Auth Responder="0" Channel="1" ResponseCode="001" ApprovalCode="895634" PosEntryMode="C" FinancialInstitution="ELV" IdMethod="A" VerifiedByDevice="False" />
      <EMV AID="A0000000041010" TVR="8010000000" TSI="E800" ResponseCode="00" PANSeqNo="73" />
    </Card>
  </GetLastTransactionResponse>
</SaleToPOIResponse>
```

<div id="display-message"></div>

## Display Message

Display messages are used both for cashier-facing terminal progress and for the limited ECR-to-terminal QR or barcode scenario.

### Display Request Message from Payment Application

When the terminal sends display requests, they are used both to inform the cashier about transaction progress and, in some cases, to request input back from the ECR. Display response messages are ignored; if a response is needed it is carried through the optional <code>Input</code> structure associated with the display flow.

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>DisplayRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>DisplayOutput</code></span> | <code>[0..n]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>Device</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>InfoQualify</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>MenuEntry</code></span> | <code>[0..n]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>OutputFormat</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>OutputText</code></span> | <code>[0..n]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>Text</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>CharacterSet</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>Font</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>StartRow</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>StartColumn</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>Color</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>CharacterWidth</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>CharacterHeight</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>CharacterStyle</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>Alignment</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-3"><code>MenuEntryTag</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>OutputBarcode</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-4"><code>BarcodeType</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-4"><code>BarcodeValue</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>OutputXHTML</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>OutputSignature</code></span> | <code>[0..1]</code> |  | No |

### Prompt ID

`PromptId` identifies the cashier prompt currently being shown and determines what kind of `InputResponse` may be sent back.

### Custom Prompt IDs

The implementation extends the prompt range with Westpay-specific values. One notable example is `653`, which behaves like `652` but without allowing a signature override.

### ECR Input

The optional `Input` component inside a `DisplayRequest` tells the ECR that a response may or must be sent back to the terminal using `InputResponse`.

### Responses to Input Components in Display Requests

| Prompt ID | Purpose | Response |
| --- | --- | --- |
| <code>105</code> | Gratuity amount prompt | Optional `skip` |
| <code>641</code> | Credit or debit selection | `credit` or `debit` |
| <code>642</code> | Payment code required | Text string |
| <code>645</code> | VAT amount correction | Decimal string |
| <code>646</code> | CV2 required | Digit string |
| <code>649</code> | Imprint card confirmation | `continue` |
| <code>652</code> | PIN entry with optional signature override | Optional `sign` |
| <code>653</code> | PIN entry without signature override | No response option |
| <code>662</code> | Signature verification | `yes` or `no` |
| <code>664</code> | Voice referral authorisation code | Text string |
| <code>676</code> | Parameter download reminder | `yes` or `no` |
| <code>6221</code> | Force magnetic-stripe fallback | Optional `force` |
| <code>6410</code> | VAT amount confirmation | Decimal string |
| <code>6619</code> | Re-entry of voice referral code | Text string |

### Display Request Message from ECR

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>DisplayRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>DisplayOutput</code></span> | <code>[0..n]</code> |  | No |
| <span class="epas-indent epas-indent-1"><code>Device</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>InfoQualify</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>OutputContent</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>OutputFormat</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>OutputText</code></span> | <code>[0..n]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>Text</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>CharacterSet</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>Font</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>StartRow</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>StartColumn</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>Color</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>CharacterWidth</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>CharacterHeight</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>CharacterStyle</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>Alignment</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-3"><code>EndOfLineFlag</code></span> | <code>[0..1]</code> | Same as terminal display message |  |
| <span class="epas-indent epas-indent-2"><code>OutputXHTML</code></span> | <code>[0..1]</code> |  |  |
| <span class="epas-indent epas-indent-2"><code>OutputSignature</code></span> | <code>[0..1]</code> | If text must be protected |  |

### Display Request Examples

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Device" MessageCategory="Display" MessageType="Request" ServiceID="" WorkstationID="" POIID=""/>
  <DisplayRequest>
    <DisplayOutput Device="CustomerDisplay" InfoQualify="Display" ResponseRequiredFlag="true">
      <OutputContent OutputFormat="BarCode">
      </OutputContent>
    </DisplayOutput>
  </DisplayRequest>
</SaleToPOIRequest>
```

Cashier display with plain text:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Device" MessageCategory="Display" MessageType="Request" ServiceID="4784" DeviceID="5" WorkstationID="" POIID="52400004" />
  <DisplayRequest>
    <DisplayOutput ResponseRequiredFlag="false" Device="CashierDisplay" InfoQualify="POIReplication">
      <OutputContent OutputFormat="Text">
        <OutputText>Invalid logon</OutputText>
        <OutputText>Call helpdesk Support</OutputText>
      </OutputContent>
    </DisplayOutput>
    <PromptId>682</PromptId>
  </DisplayRequest>
</SaleToPOIRequest>
```

Cashier display with option list:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Device" MessageCategory="Display" MessageType="Request" ServiceID="4788" DeviceID="12" WorkstationID="" POIID="52400004" />
  <DisplayRequest>
    <DisplayOutput ResponseRequiredFlag="false" Device="CashierDisplay" InfoQualify="POIReplication">
      <OutputContent OutputFormat="Text">
        <OutputText>New customer</OutputText>
        <OutputText>Waiting for card</OutputText>
      </OutputContent>
    </DisplayOutput>
    <PromptId>612</PromptId>
    <Input Type="OptionList">
      <Option>Swedish</Option>
      <Option>English</Option>
      <Option>Norwegian</Option>
    </Input>
  </DisplayRequest>
</SaleToPOIRequest>
```

Cashier display with required confirmation:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Device" MessageCategory="Display" MessageType="Request" ServiceID="4791" DeviceID="19" WorkstationID="" POIID="52400004" />
  <DisplayRequest>
    <DisplayOutput ResponseRequiredFlag="false" Device="CashierDisplay" InfoQualify="POIReplication">
      <OutputContent OutputFormat="Text">
        <OutputText>1 000,00 SEK</OutputText>
        <OutputText>VISA</OutputText>
        <OutputText>Verify signature</OutputText>
      </OutputContent>
    </DisplayOutput>
    <PromptId>662</PromptId>
    <Input Type="OptionList" Required="Yes">
      <Option>yes</Option>
      <Option>no</Option>
    </Input>
  </DisplayRequest>
</SaleToPOIRequest>
```

<div id="input-response"></div>

## Input Response

`InputResponse` is used for cashier prompt answers and for amount-supply flows such as early PIN entry and swipe-ahead.

<div id="input-response-message"></div>

### Input Response Message

The terminal application does not support the EPAS `InputRequest` message. Instead, if the terminal needs a response from the ECR then that prompt is carried in the optional `Input` element of the `DisplayRequest` that asked for the information.

Cashier responses are sent back to the payment terminal using `InputResponse`.

`InputResponse` is also used to provide transaction amounts in flows where the original `PaymentRequest` was sent without amount information, for example swipe-ahead scenarios.

An `InputResponse` may therefore be sent without any preceding `InputRequest`, because `InputRequest` itself is not part of this implementation.

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>InputResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>OutputResult</code></span> | <code>[0..1]</code> | If the triggering request included `DisplayOutput` | No |
| <span class="epas-indent epas-indent-2"><code>Device</code></span> | <code>[1..1]</code> | Copy from request |  |
| <span class="epas-indent epas-indent-2"><code>InfoQualify</code></span> | <code>[1..1]</code> | Copy from request |  |
| <span class="epas-indent epas-indent-2"><code>Response</code></span> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-3"><code>Result</code></span> | <code>[1..1]</code> | `Success` or `Failure` |  |
| <span class="epas-indent epas-indent-3"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Failure classification |  |
| <span class="epas-indent epas-indent-3"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Failure description |  |
| <span class="epas-indent epas-indent-1"><code>InputResult</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>Device</code></span> | <code>[1..1]</code> | `CashierInput` or `CustomerInput`; only `CashierInput` is supported | Yes |
| <span class="epas-indent epas-indent-2"><code>InfoQualify</code></span> | <code>[1..1]</code> | `Input` or `CustomerAssistance` | Yes |
| <span class="epas-indent epas-indent-2"><code>Response</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>Result</code></span> | <code>[1..1]</code> | `Success` or `Failure` |  |
| <span class="epas-indent epas-indent-3"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Failure classification |  |
| <span class="epas-indent epas-indent-3"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Failure description |  |
| <span class="epas-indent epas-indent-2"><code>Input</code></span> | <code>[0..1]</code> | If `Response.Result = Success` and `AmountsReq` is not omitted by design | Yes |
| <span class="epas-indent epas-indent-3"><code>InputCommand</code></span> | <code>[1..1]</code> | `TransactionAmount`, `NonPciCardData`, or a prompt ID echoed from a previous `DisplayRequest` | Yes |
| <span class="epas-indent epas-indent-3"><code>TextInput</code></span> | <code>[0..1]</code> | Mandatory when `InputCommand` is a prompt ID | Yes |
| <span class="epas-indent epas-indent-3"><code>AmountsReq</code></span> | <code>[0..1]</code> | Required when `InputCommand = TransactionAmount` | Yes |
| <span class="epas-indent epas-indent-4"><code>RequestedAmount</code></span> | <code>[0..1]</code> | Must be non-zero |  |
| <span class="epas-indent epas-indent-4"><code>CashBackAmount</code></span> | <code>[0..1]</code> | Only required when non-zero |  |
| <span class="epas-indent epas-indent-4"><code>TipAmount</code></span> | <code>[0..1]</code> | If present with value `0`, tipping is disabled |  |
| <span class="epas-indent epas-indent-4"><code>VatAmount</code></span> | <code>[0..1]</code> | VAT amount |  |
| <span class="epas-indent epas-indent-3"><code>NonPciCardData</code></span> | <code>[0..1]</code> | Required when `InputCommand = NonPciCardData` |  |
| <span class="epas-indent epas-indent-4"><code>Number</code></span> | <code>[1..1]</code> | Card number |  |
| <span class="epas-indent epas-indent-4"><code>Expiry</code></span> | <code>[1..1]</code> | Card expiry date in `MMYY` format |  |

### Input Response Example

This example shows a cashier-input response carrying non-PCI card data.

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <MessageHeader MessageClass="Device" MessageCategory="Input" MessageType="Response" ServiceID="1" DeviceID="4" WorkstationID="" POIID=""/>
  <InputResponse>
    <InputResult Device="CashierInput" InfoQualify="Input">
      <Response Result="Success"/>
      <Input InputCommand="NonPciCardData">
        <NonPciCardData Number="" Expiry="" />
      </Input>
    </InputResult>
  </InputResponse>
</SaleToPOIResponse>
```

### InputCommand Field

There are three supported forms of `InputResponse`, controlled by the `InputCommand` attribute.

#### `TransactionAmount`

This form is used to supply amount details for a swipe-ahead transaction that has already started. In this case the terminal was launched with zero amounts and waits for the ECR to send the amount data later through `InputResponse`.

In this form, `AmountsReq` must be included.

#### `NonPciCardData`

The ECR can provide card data for a non-PCI card through `InputResponse` instead of having the cardholder present the card on the terminal.

In this form, the card number is sent in `Number` and expiry in `Expiry`.

#### Prompt ID

If `InputCommand` contains the numeric prompt ID from a previous `DisplayRequest`, then the value in `TextInput` is interpreted as the ECR's answer to that cashier prompt.

### Input Response Examples

Example response to choose signature verification:

```xml
<SaleToPOIResponse>
  <MessageHeader MessageClass="Device" MessageCategory="Input" MessageType="Response" ServiceID="4792" DeviceID="1" WorkstationID="" POIID="52400004" />
  <InputResponse>
    <InputResult Device="CashierInput" InfoQualify="Input">
      <Response Result="Success" />
      <Input InputCommand="652">
        <TextInput>sign</TextInput>
      </Input>
    </InputResult>
  </InputResponse>
</SaleToPOIResponse>
```

Example response to signature verification:

```xml
<SaleToPOIResponse>
  <MessageHeader MessageClass="Device" MessageCategory="Input" MessageType="Response" ServiceID="4793" DeviceID="2" WorkstationID="" POIID="52400004" />
  <InputResponse>
    <InputResult Device="CashierInput" InfoQualify="Input">
      <Response Result="Success" />
      <Input InputCommand="662">
        <TextInput>yes</TextInput>
      </Input>
    </InputResult>
  </InputResponse>
</SaleToPOIResponse>
```

Amount-entry variant:

```xml
<SaleToPOIResponse>
  <MessageHeader MessageClass="Device" MessageCategory="Input" MessageType="Response" ServiceID="4797" DeviceID="4" WorkstationID="" POIID="52400004" />
  <InputResponse>
    <InputResult Device="CashierInput" InfoQualify="Input">
      <Response Result="Success" />
      <Input InputCommand="TransactionAmount">
        <AmountsReq Currency="SEK" RequestedAmount="850" CashBackAmount="100" VatAmount="0.00" />
      </Input>
    </InputResult>
  </InputResponse>
</SaleToPOIResponse>
```

Non-PCI card presentation:

```xml
<SaleToPOIResponse>
  <MessageHeader MessageClass="Device" MessageCategory="Input" MessageType="Response" ServiceID="4799" DeviceID="4" WorkstationID="" POIID="52400004" />
  <InputResponse>
    <InputResult Device="CashierInput" InfoQualify="Input">
      <Response Result="Success" />
      <Input InputCommand="NonPciCardData">
        <NonPciCardData Number="9752276400000003" Expiry="0821" />
      </Input>
    </InputResult>
  </InputResponse>
</SaleToPOIResponse>
```

Failure variant:

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Device" MessageCategory="Input" MessageType="Response" ServiceID="1" DeviceID="1" WorkstationID="" POIID=""/>
  <InputResponse>
    <InputResult Device="CashierInput" InfoQualify="Input">
      <Response Result="Failure" ErrorCondition="UnavailableService" />
      <Input InputCommand="">
        <TextInput></TextInput>
      </Input>
    </InputResult>
  </InputResponse>
</SaleToPOIResponse>
```

<div id="print-request-terminal-to-ecr-section"></div>

## Print Request - Terminal To ECR

<div id="print-request-terminal-to-ecr"></div>

### Print Request Message from Payment Application to ECR

The terminal sends `PrintRequest` to ask the ECR to print receipts, error messages, and reports.

The base EPAS model represents printed output as a sequence of text elements with rendering attributes. In practice this pushes receipt layout responsibility into the payment application, even though the application does not know what printer model, paper size, or rendering constraints exist on the ECR side.

This implementation therefore extends the practical use of `PrintRequest` by providing receipt data as separate business fields, allowing the ECR to format the final receipt according to its own layout rules.

When receipt data is included, the message may also contain a pre-formatted textual receipt. That text should be treated as debug or test output only, and integrators should prefer the structured receipt elements when building production receipts.

The terminal does not expect, and will not wait for, a `PrintResponse`.

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>PrintRequest</code> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PrintOutput</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>DocumentQualifier</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>ResponseMode</code></span> | <code>[1..1]</code> | <code>NotRequired</code>, <code>Immediate</code>, or <code>PrintEnd</code> | Yes |
| <span class="epas-indent epas-indent-1"><code>IntegratedPrintFlag</code></span> | <code>[0..1]</code> | Default <code>False</code> | No |
| <span class="epas-indent epas-indent-1"><code>RequiredSignatureFlag</code></span> | <code>[0..1]</code> | Included only if signature is required | No |
| <span class="epas-indent epas-indent-1"><code>OutputContent</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>OutputFormat</code></span> | <code>[1..1]</code> | Use <code>Bitmap</code> for image printing | Yes |
| <span class="epas-indent epas-indent-2"><code>PredefinedContent</code></span> | <code>[0..1]</code> | Same as Display | No |
| <span class="epas-indent epas-indent-3"><code>ReferenceID</code></span> | <code>[1..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>Language</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-2"><code>OutputText</code></span> | <code>[0..n]</code> | Debug or test receipt text | No |
| <span class="epas-indent epas-indent-3"><code>Text</code></span> | <code>[1..1]</code> | Pre-formatted debug or test receipt |  |
| <span class="epas-indent epas-indent-3"><code>CharacterSet</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>Font</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>StartColumn</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>Color</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>CharacterWidth</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>CharacterHeight</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>CharacterStyle</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>Alignment</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>EndOfLineFlag</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-2"><code>OutputXHTML</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-2"><code>OutputBarcode</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>BarcodeType</code></span> | <code>[0..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-3"><code>BarcodeValue</code></span> | <code>[1..1]</code> | Same as Display |  |
| <span class="epas-indent epas-indent-2"><code>OutputSignature</code></span> | <code>[0..1]</code> |  | No |

### Print Request Example

This request shows a structured receipt payload with both `OutputText` and `ReceiptData`.

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Device" MessageCategory="Print" MessageType="Request" ServiceID="1" DeviceID="1" WorkstationID="" POIID="" />
  <PrintRequest>
    <PrintOutput DocumentQualifier="CustomerReceipt" ResponseMode="NotRequired">
      <OutputContent OutputFormat="Text">
        <OutputText>Westpay AB Receipt ...</OutputText>
      </OutputContent>
    </PrintOutput>
    <ReceiptData>
      <ReceiptHeader>Westpay AB Receipt</ReceiptHeader>
      <MerchantData Name="Westpay AB" Address="Kanalvägen 12" City="Upplands Väsby" ZipCode="12345" PhoneNumber="08123456789" OrganisationNumber="123456-7890" HelplineNumber="020222222" />
      <BankAgentName>BAN</BankAgentName>
      <TransactionData Type="Debit" DateTime="2023-02-01T15:37:00.0+00:00" CurrencyCode="SEK" CurrencyNum="SEK" Amount="550.99" CashBack="200.00" Gratuity="10.11" Vat="125.00" CashAdvanceCharge="0.00" Total="761.10" ReferenceNumber="800000011234" />
      <CardData MaskedPan="************7890" Name="Not a Mastercard" CreditDebit="CREDIT" PaymentCode="888888" />
    </ReceiptData>
  </PrintRequest>
</SaleToPOIRequest>
```

Additional receipt scenarios may include signature authorisation receipts, alternative-payment receipts, and DCC receipts. The payload shape remains the same, while `ReceiptData` and optional receipt text vary by transaction type.

### Print Request Examples

#### Normal Purchase Approval Example

This variant represents a standard approved card purchase receipt with merchant details, authorisation data, card data, and EMV data.

#### Signature Authorisation Example

This variant represents a cashier-facing receipt with explicit signature lines and masked PAN data for manual signature verification.

#### Alternative Payment Purchase Approval Example

This variant represents a successful alternative payment transaction, for example `Swish`, where receipt data carries `AlternativePaymentMethod`.

#### DCC Example

This variant includes dynamic currency conversion fields such as exchange rate, markup description, and foreign amount presentation. The source material explicitly marks the sample values as hard-coded test data.

<div id="print-request-ecr-to-terminal-section"></div>

## Print Request - ECR To Terminal

<div id="print-request-ecr-to-terminal"></div>

### Print Request Message from ECR to Terminal

The ECR can also send `PrintRequest` to the terminal, but this is a narrow and configuration-dependent feature.

Only monochrome Windows bitmap (`.BMP`) images are supported, and the image must not be wider than `384` pixels.

The bitmap data is prepared by compressing the bitmap file using gzip and then base64-encoding the compressed bytes before placing the result in `Bitmap.ImageData`.

Example C# preparation flow:

```csharp
byte[] compressed = null;
string base64String = null;

using (Stream fs = File.OpenRead(filename))
using (MemoryStream ms = new MemoryStream())
using (GZipStream gz = new GZipStream(ms, CompressionMode.Compress))
{
    int bytesRead;
    byte[] buffer = new byte[1000];

    while ((bytesRead = fs.Read(buffer, 0, buffer.Length)) > 0)
    {
        gz.Write(buffer, 0, bytesRead);
    }

    compressed = ms.ToArray();
    base64String = Convert.ToBase64String(compressed, 0, compressed.Length);
}
```

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>PrintRequest</code> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>PrintOutput</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-2"><code>DocumentQualifier</code></span> | <code>[1..1]</code> | Not used | Yes |
| <span class="epas-indent epas-indent-2"><code>ResponseMode</code></span> | <code>[1..1]</code> | `NotRequired`, `Immediate`, or `PrintEnd` | Yes |
| <span class="epas-indent epas-indent-2"><code>IntegratedPrintFlag</code></span> | <code>[0..1]</code> | Default `False`; not allowed unless qualifier is `CashierReceipt` or `CustomerReceipt` | No |
| <span class="epas-indent epas-indent-2"><code>RequiredSignatureFlag</code></span> | <code>[0..1]</code> | Included only if signature is required | No |
| <span class="epas-indent epas-indent-2"><code>OutputContent</code></span> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-3"><code>OutputFormat</code></span> | <code>[1..1]</code> | Use `Bitmap` | Yes |
| <span class="epas-indent epas-indent-3"><code>Bitmap</code></span> | <code>[0..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-4"><code>ImageData</code></span> | <code>[1..1]</code> | Base64-encoded gzip-compressed monochrome Windows bitmap data |  |

### Print Request Example from ECR to Terminal

```xml
<SaleToPOIRequest>
  <MessageHeader MessageClass="Device" MessageCategory="Print" MessageType="Request" DeviceID="4" WorkstationID="" POIID="10.0.1.156:8002" />
  <PrintRequest>
    <PrintOutput DocumentQualifier="CustomerReceipt" ResponseMode="PrintEnd">
      <OutputContent OutputFormat="Bitmap">
        <Bitmap ImageData="H4sIAAAAAAAEAO29B2AcSZYlJi9tynt/SvV......." />
      </OutputContent>
    </PrintOutput>
  </PrintRequest>
</SaleToPOIRequest>
```

<div id="print-response-message"></div>

### Print Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>PrintResponse</code> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>DocumentQualifier</code></span> | <code>[1..1]</code> | Typically `CustomerReceipt` |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> | Result of the print request |  |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | `Success` or `Failure` |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Failure classification |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Failure description |  |

### Print Response Example

This response shows the simple acknowledgement shape returned for a successful print completion.

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Device" MessageCategory="Print" MessageType="Response" ServiceID="1" DeviceID="1" WorkstationID="" POIID=""/>
  <PrintResponse DocumentQualifier="Document">
    <Response Result="Success"/>
  </PrintResponse>
</SaleToPOIResponse>
```

<div id="abort-message"></div>

## Abort Message

`AbortRequest` is used when the ECR wants to cancel an ongoing service, typically an active payment flow.

### Abort Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>AbortRequest</code> | <code>[1..1]</code> |  | Yes |
| <span class="epas-indent epas-indent-1"><code>MessageReference</code></span> | <code>[1..1]</code> | Identifies the message category and service to abort | Yes |
| <span class="epas-indent epas-indent-2"><code>MessageCategory</code></span> | <code>[1..1]</code> | Typically `Payment` | Yes |
| <span class="epas-indent epas-indent-2"><code>ServiceID</code></span> | <code>[1..1]</code> | Service ID of the active flow | Yes |
| <span class="epas-indent epas-indent-1"><code>AbortReason</code></span> | <code>[0..1]</code> | Optional textual reason | Yes |

<div id="event-notification"></div>

### Event Notification

The <code>EventNotification</code> message largely follows the EPAS specification, but extends the list of events that can be notified.

The following values are used in the <code>EventToNotify</code> element:

- <code>BeginMaintenance</code>
- <code>EndMaintenance</code>
- <code>Shutdown</code>
- <code>CardInserted</code>
- <code>CardRemoved</code>
- <code>CardAccepted</code>
- <code>Completed</code>
- <code>EventLog</code>
- <code>Reject</code>

#### CardAccepted

This event notification is sent when a card is recognised as a valid payment card, meaning it has a matching BIN row and is considered acceptable by the application. In a swipe-ahead scenario there may be multiple <code>CardAccepted</code> notifications if the cardholder inserts multiple cards.

#### EventLog

This event notification carries the section of event log that has built up since the last time the notification was sent. In practice this means it sends incremental event-log additions to the ECR.

This notification is sent immediately after a <code>LoginResponse</code>, <code>ReversalResponse</code>, and <code>PaymentResponse</code>.

### Event Notification Message

`EventNotification` is sent asynchronously from the terminal to the ECR for maintenance state, card events, rejection or completion events, and incremental event-log delivery.

### Event Notification Example

The event-notification tests are useful when documenting terminal-to-ECR card events.

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Event" MessageCategory="Event" MessageType="Notification" DeviceID="device-id" WorkstationID="ABC" POIID="80000001" />
  <EventNotification TimeStamp="2023-01-25T12:34:56.0+00:00" EventToNotify="CardAccepted">
    <EventDetails>123456******6789</EventDetails>
    <CNA>0102030405060708090A0B0C0D0E0F10</CNA>
  </EventNotification>
</SaleToPOIRequest>
```

Variant with both <code>CNA</code> and <code>CNA2</code>:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Event" MessageCategory="Event" MessageType="Notification" DeviceID="device-id" WorkstationID="ABC" POIID="80000001" />
  <EventNotification TimeStamp="2023-01-25T12:34:56.0+00:00" EventToNotify="CardAccepted">
    <EventDetails>123456******6789</EventDetails>
    <CNA>0102030405060708090A0B0C0D0E0F10</CNA>
    <CNA2>AABBCC</CNA2>
  </EventNotification>
</SaleToPOIRequest>
```

Maintenance notification:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Event" MessageCategory="Event" MessageType="Notification" DeviceID="3" WorkstationID="" POIID="52400004" />
  <EventNotification TimeStamp="2017-07-25T10:15:22.0+00:00" EventToNotify="BeginMaintenance">
    <EventDetails>POI Maintenance: Updating and loading parameters</EventDetails>
  </EventNotification>
</SaleToPOIRequest>
```

### Event Notification With Log Extract

Event-log notification:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Event" MessageCategory="Event" MessageType="Notification" DeviceID="21" WorkstationID="" POIID="52400004" />
  <EventNotification TimeStamp="2017-07-25T12:40:49.0+00:00" EventToNotify="EventLog">
    <EventDetails>[2017-07-25T12:39:15 52400004 D0029 Status] Request denied: Close batch is overdue</EventDetails>
  </EventNotification>
</SaleToPOIRequest>
```

<div id="gettotals-message"></div>

## GetTotals Message

`GetTotals` provides reporting information similar to older reconciliation flows, but without closing the batch.

### Get Totals Request Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>GetTotalsRequest</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>TotalDetails</code></span> | <code>[0..1]</code> |  | No |
| <span class="epas-indent epas-indent-1"><code>TotalFilter</code></span> | <code>[0..1]</code> |  | No |

### GetTotals Request Message Example

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="GetTotals" MessageType="Request" ServiceID="1" WorkstationID="" POIID=""/>
  <GetTotalsRequest>
    <TotalDetails />
    <TotalFilter ShiftNumber=""/>
  </GetTotalsRequest>
</SaleToPOIRequest>
```

### GetTotals Response Message

| Component | Mult. | Rule | Usage |
| --- | --- | --- | --- |
| <code>GetTotalsResponse</code> | <code>[1..1]</code> |  |  |
| <span class="epas-indent epas-indent-1"><code>BatchID</code></span> | <code>[0..1]</code> | Identifies the totals period |  |
| <span class="epas-indent epas-indent-1"><code>GratuityAmount</code></span> | <code>[0..1]</code> | Total gratuity amount |  |
| <span class="epas-indent epas-indent-2"><code>Gratuity</code></span> | <code>[1..1]</code> | Total gratuity value |  |
| <span class="epas-indent epas-indent-1"><code>Response</code></span> | <code>[1..1]</code> | Result of the `GetTotals` request |  |
| <span class="epas-indent epas-indent-2"><code>Result</code></span> | <code>[1..1]</code> | `Success` or `Failure` |  |
| <span class="epas-indent epas-indent-2"><code>ErrorCondition</code></span> | <code>[0..1]</code> | Failure classification |  |
| <span class="epas-indent epas-indent-2"><code>AdditionalResponse</code></span> | <code>[0..1]</code> | Failure description |  |
| <span class="epas-indent epas-indent-1"><code>TransactionTotals</code></span> | <code>[0..n]</code> | Totals grouped by brand, operator, shift, or currency depending on response |  |
| <span class="epas-indent epas-indent-2"><code>CardBrand</code></span> | <code>[0..1]</code> | Card brand for the total group |  |
| <span class="epas-indent epas-indent-2"><code>PaymentCurrency</code></span> | <code>[0..1]</code> | Currency code |  |
| <span class="epas-indent epas-indent-2"><code>TotalsGroupID</code></span> | <code>[0..1]</code> | Totals-group identifier |  |
| <span class="epas-indent epas-indent-2"><code>PaymentTotals</code></span> | <code>[0..10]</code> | Per-transaction-type totals |  |
| <span class="epas-indent epas-indent-3"><code>TransactionType</code></span> | <code>[1..1]</code> | Debit, credit, or other reporting type |  |
| <span class="epas-indent epas-indent-3"><code>TransactionCount</code></span> | <code>[1..1]</code> | Number of transactions |  |
| <span class="epas-indent epas-indent-3"><code>TransactionAmount</code></span> | <code>[1..1]</code> | Total value for the type |  |

### GetTotals Response Message Example

This example shows a successful totals response with gratuity data and grouped payment totals.

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="GetTotals" MessageType="Response" ServiceID="619" WorkstationID="SaleServer" POIID="POIServer"/>
  <GetTotalsResponse BatchID="8927">
    <Response Result="Success"/>
    <GratuityAmount Gratuity="20.00"/>
    <TransactionTotals CardBrand="CardPlus" AcquirerID="876355543" ReconciliationID="98535" WorkstationID="SaleTermA" OperatorID="213" ShiftNumber="1" PaymentCurrency="EUR">
      <PaymentTotals TransactionType="Debit" TransactionCount="61" TransactionAmount="4253.19"/>
      <PaymentTotals TransactionType="Credit" TransactionCount="1" TransactionAmount="27.01"/>
    </TransactionTotals>
  </GetTotalsResponse>
</SaleToPOIResponse>
```

<div id="reporting"></div>

### Reporting Request Examples

Get totals request:

```xml
<SaleToPOIRequest xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="GetTotals" MessageType="Request" ServiceID="1" WorkstationID="" POIID=""/>
  <GetTotalsRequest>
    <TotalDetails />
    <TotalFilter ShiftNumber=""/>
  </GetTotalsRequest>
</SaleToPOIRequest>
```

Get totals response:

```xml
<SaleToPOIResponse xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="EpasSaleToPOIMessages.xsd">
  <MessageHeader MessageClass="Service" MessageCategory="GetTotals" MessageType="Response" ServiceID="619" WorkstationID="SaleServer" POIID="POIServer"/>
  <GetTotalsResponse BatchID="8927">
    <Response Result="Success"/>
    <GratuityAmount Gratuity="20.00"/>
    <TransactionTotals CardBrand="CardPlus" AcquirerID="876355543" ReconciliationID="98535" WorkstationID="SaleTermA" OperatorID="213" ShiftNumber="1" PaymentCurrency="EUR">
      <PaymentTotals TransactionType="Debit" TransactionCount="61" TransactionAmount="4253.19"/>
      <PaymentTotals TransactionType="Credit" TransactionCount="1" TransactionAmount="27.01"/>
    </TransactionTotals>
  </GetTotalsResponse>
</SaleToPOIResponse>
```

<div id="transaction-flows"></div>

## Transaction Flows

This section complements the message reference above by showing how multiple messages are combined into complete operational sequences.

### Start-up and Login

1. The ECR establishes the transport connection.
2. The ECR starts keepalive traffic if no application data is flowing.
3. The ECR sends `LoginRequest`.
4. The terminal returns `LoginResponse`.
5. The terminal may then send `EventNotification`, for example with `EventLog`.

```mermaid
sequenceDiagram
    participant ECR
    participant POI

    Note right of POI: POI Startup, open TCP-IP server<br/>and waits for ECR to connect

    ECR-->>POI: TCP-IP Open Request
    POI-->>ECR: TCP-IP Accept Response

    Note left of ECR: Keep Alive Messages sent<br/>when the link is idle,<br/>every 2 seconds

    ECR->>POI: Keep Alive Message

    ECR->>POI: Login Request
    POI->>ECR: Login Response
```

### Payment Transaction (Example)

1. The ECR sends `PaymentRequest` with amount data.
2. The terminal sends one or more `DisplayRequest` messages to mirror customer or terminal progress to the cashier.
3. The terminal may send `PrintRequest` for merchant or customer receipt output.
4. The terminal returns `PaymentResponse`.
5. The terminal may then send `EventNotification` with incremental event-log content.

```mermaid
sequenceDiagram
    participant Host as TXN Host
    participant ECR as ECR Device
    participant Terminal as Payment Terminal

    ECR->>Terminal: Payment request with amount

    rect rgba(220,200,255,0.15)
        Note right of Terminal: Optional
        Note over Terminal: Customer presents Loyalty Card
        Terminal->>ECR: Loyalty request
        ECR->>Terminal: Loyalty response
    end

    Note over Terminal: Customer presents Payment Card

    rect rgba(220,200,255,0.15)
        Note right of Terminal: Optional - If required by database
        Note over Terminal: Confirm Credit/Debit Use
    end

    Note over Terminal: Customer prompted for<br/>and enters PIN

    Terminal->>Host: Transaction Host Communication
    Host->>Terminal: Authorization Response

    Terminal->>ECR: Print request
    Note left of ECR: Receipt Printed

    Terminal->>ECR: Payment response
```

### Payment Without Amount, Early PIN Entry (Example)

1. The ECR starts the transaction with `PaymentRequest` but without final amount information.
2. The terminal can begin card handling and PIN-related interaction early.
3. When the amount is known, the ECR supplies it through `InputResponse` with `InputCommand="TransactionAmount"`.
4. The terminal continues authorisation and returns `PaymentResponse`.

```mermaid
sequenceDiagram
    participant Host as TXN Host
    participant ECR as ECR Device
    participant Terminal as Payment Terminal

    ECR->>Terminal: Payment Request without amount

    opt Customer presents Loyalty Card
        Terminal->>ECR: Loyalty request
        ECR->>Terminal: Loyalty response
    end

    Note over Terminal: Customer Presents Payment Card

    opt If required by configuration
        Terminal->>ECR: Display Request (Confirm Credit/Debit)
        Note over Terminal: Confirm Credit/Debit Use
    end

    Terminal->>ECR: Display Request (Enter PIN)

    Note over Terminal: Customer Prompted for and Enters PIN

    ECR->>Terminal: Input Response (with amount)

    Note over Terminal: Customer Confirms Amount

    Terminal->>Host: Transaction Host Communication
    Host->>Terminal: Authorization Response

    Terminal->>ECR: Print request
    Note left of ECR: Receipt Printed

    Terminal->>ECR: Payment response
```

### Payment With Swipe Ahead (Example)

1. The ECR enables early card acquisition or starts a payment flow before final amounts are known.
2. The customer presents the card before the sale is fully finalised.
3. The terminal may emit `CardAccepted` notifications during this phase.
4. The ECR later supplies the final amount through `InputResponse`.
5. The terminal completes the transaction and returns `PaymentResponse`.

```mermaid
sequenceDiagram
    participant Host as TXN Host
    participant ECR as ECR Device
    participant Terminal as Payment Terminal

    ECR->>Terminal: Enable Service request

    Note over Terminal: Card readers are opened

    Terminal->>ECR: Enable Service response

    Note over Terminal: Customer Presents Payment Card<br/>If a chip card, application selection is performed

    Terminal->>ECR: Event Notification (Card Accepted)

    ECR->>Terminal: Payment request (no amount)

    Terminal->>ECR: Display Request (Enter PIN)

    Note over Terminal: Customer Prompted for<br/>and Enters PIN

    ECR->>Terminal: Input Response (with amount)

    Note over Terminal: Customer Confirms Amount

    Terminal->>Host: Transaction Host Communication
    Host->>Terminal: Authorization Response

    Terminal->>ECR: Print request

    Note left of ECR: Receipt Printed

    Terminal->>ECR: Payment response
```

### GetLastTransaction

1. The ECR sends `GetLastTransactionRequest`.
2. The terminal returns `GetLastTransactionResponse`.
3. The ECR uses the response for receipt reconstruction, operator support, or post-transaction diagnostics.

<div id="multi-tid"></div>

## Multi TID

Multi terminal ID (`Multi TID`) is a way to share one terminal between multiple merchants. The feature is only available for integrated terminals and should not be confused with a multi-user terminal solution.

To use this functionality, the integrator must support the additional `ExtraPOIID` element in the login request and Westpay must enable the feature on the primary terminal ID.

## How It Works

When enabled, the terminal accepts up to ten additional terminal IDs in the `ExtraPOIID` element, separated by spaces.

During host logon, the terminal downloads parameters for all supplied terminal IDs directly. This allows seamless switching between IDs during transactions, but makes host logon take longer.

After login, the ECR chooses which of the supplied terminal IDs should be used for each transaction by setting `POIID` in the request header.

## Limitations

There are a few important limitations to be aware of.

### Parameters

Some parameters are unique per terminal ID, while others are shared between the primary and secondary IDs.

| Parameter / Setting | Description | Shared or Unique | Owner |
| --- | --- | --- | --- |
| <code>MASPAR</code> | Merchant information | Unique |  |
| <code>DCPAR</code> | Transaction settings, limits, and related configuration | Unique |  |
| <code>BINPAR</code> | Card acceptance settings | Unique |  |
| <code>CAPUB</code> | Transaction keys | Shared | Primary |
| <code>DCAPP</code> | Terminal updates | Shared | Primary |
| <code>CTLSPAR</code> | Contactless settings | Shared | Primary |
| <code>Languages</code> | Languages spoken by the terminal | Shared | Primary |
| <code>Logotype</code> | Logotype shown by the terminal | Shared | Primary |
| <code>EOD time</code> | Time of day when batch closure occurs | Shared | Primary |
| <code>APM</code> | Alternative payment methods | Unique |  |

This means:

- primary and secondary IDs must belong to merchants in the same country because they share transaction keys
- the solution cannot be used for cross-border sales enablement
- triggers and terminal updates are only enabled on the primary terminal ID
- available languages are controlled by the primary terminal ID
- any configured logotype is visible for all terminal IDs
- alternative payment methods such as `Swish`, `Klarna`, and `Vipps` are configured per terminal ID and presented dynamically

### Transaction Requests

Multi TID is only supported for standard `PaymentRequest` flows. It is not supported in `EnableService` or pre-tap flows.

## Requirements for Integrators

### Update Login Request

The integrator must support the additional `ExtraPOIID` element in the login request.

Example header and extra IDs:

```xml
<MessageHeader POIID="52400004" />
<ExtraPOIID>52400005 52400006 52400007 52400008</ExtraPOIID>
```

Example login request:

```xml
<SaleToPOIRequest>
  <MessageHeader ProtocolVersion="1.0" MessageClass="Service" MessageCategory="Login" MessageType="Request" ServiceID="2251" WorkstationID="" POIID="52400004" />
  <LoginRequest OperatorLanguage="en" OperatorID="Cashier16" ShiftNumber="2" POISerialNumber="">
    <DateTime>2023-02-13T09:21:07.1480037+00:00</DateTime>
    <ExtraPOIID>52400005 52400006 52400007 52400008</ExtraPOIID>
    <SaleSoftware ManufacturerID="" ApplicationName="" SoftwareVersion="" CertificationCode="" />
    <ConfigData>
      <TxnHostAddress>185.27.171.42:55144</TxnHostAddress>
      <ConfigHostAddress>185.27.171.42:55133</ConfigHostAddress>
      <ConfigFile />
    </ConfigData>
  </LoginRequest>
</SaleToPOIRequest>
```

### Update Payment Request

During each transaction request, the integrator must set `POIID` in the message header to the terminal ID that should be used for that specific transaction.

Example:

```xml
<MessageHeader POIID="52400004" />
```

Full payment example:

```xml
<SaleToPOIRequest>
  <MessageHeader MessageClass="Service" MessageCategory="Payment" MessageType="Request" ServiceID="4779" WorkstationID="" POIID="52400004" />
  <PaymentRequest>
    <SaleData>
      <SaleTransactionID TransactionID="2587" TimeStamp="2017-07-05T17:04:50.0539062+01:00" />
    </SaleData>
    <PaymentTransaction>
      <AmountsReq Currency="SEK" RequestedAmount="1000" CashBackAmount="0" TipAmount="0.00" />
      <TransactionConditions LoyaltyHandling="Forbidden" />
    </PaymentTransaction>
    <PaymentData PaymentType="Normal">
    </PaymentData>
  </PaymentRequest>
</SaleToPOIRequest>
```

### Reporting

The integrator is responsible for tracking and separating transactions into multiple transaction reports when multiple terminal IDs are used.

<div id="implementation-notes"></div>

## Implementation Notes

- Messages from the ECR are schema-validated before processing.
- Fields marked as mandatory by the EPAS schema must still be present even when Westpay does not use them functionally.
- The source specification extends standard EPAS in selected places, including fields such as <code>ExtraPOIID</code>, <code>Method</code>, <code>ReferenceNumber</code>, <code>AlternativePaymentMethod</code>, <code>ExtAuth</code>, and <code>MarkupDescription</code>.
- Event notifications are used for maintenance state, card events, completion, reject, and incremental event-log delivery.
- <code>Reconciliation</code> is marked obsolete from version <code>1.22.3</code>; <code>GetTotals</code> is the non-closing reporting alternative.
