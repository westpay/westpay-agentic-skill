# Westpay Online API Reference

Use this when implementing terminal linking, unlinking, payment requests, refunds, reversals, cancellation, status retrieval, receipt printing, reporting, metadata, Online API features, or Online API error handling.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- Base paths from the docs: demo `https://demo-api.westpay.se/in-store/api/v1`; production `https://api.westpay.se/in-store/api/v1`.
- All API examples use `Authorization: Bearer <access-token>` and `Ocp-Apim-Subscription-Key: <merchant-subscription-key>`; JSON requests also use `Content-Type: application/json`.
- Sandbox-specific UI, simulator, and SignalR workflow guidance is separated into `sandbox.md`.

## Table of contents

- [Overview](#overview-frontend-content-docs-online-api-overview-md) - `frontend/content/docs/online-api/overview.md` - Overview of the Westpay Online API for in-store payment processing
- [Getting Started](#getting-started-frontend-content-docs-online-api-getting-started-md) - `frontend/content/docs/online-api/getting-started.md` - How to get started with the Westpay Online API
- [Environments](#environments-frontend-content-docs-online-api-environments-md) - `frontend/content/docs/online-api/environments.md` - Available environments for the Westpay Online API
- [Get Metadata](#get-metadata-frontend-content-docs-online-api-metadata-index-md) - `frontend/content/docs/online-api/metadata/index.md` - Retrieve configuration metadata for the Online API — including error codes, transaction statuses, payment methods, and print statuses
- [Terminal Onboarding](#terminal-onboarding-frontend-content-docs-online-api-terminal-onboarding-index-md) - `frontend/content/docs/online-api/terminal-onboarding/index.md` - How to link and unlink payment terminals using the Westpay Online API
- [Link Terminal](#link-terminal-frontend-content-docs-online-api-terminal-onboarding-link-terminal-md) - `frontend/content/docs/online-api/terminal-onboarding/link-terminal.md` - Link a payment terminal to your merchant account using a registration code
- [Unlink Terminal](#unlink-terminal-frontend-content-docs-online-api-terminal-onboarding-unlink-terminal-md) - `frontend/content/docs/online-api/terminal-onboarding/unlink-terminal.md` - Unlink a payment terminal from your merchant account
- [Transaction Requests](#transaction-requests-frontend-content-docs-online-api-transaction-requests-index-md) - `frontend/content/docs/online-api/transaction-requests/index.md` - Overview of transaction request endpoints in the Westpay Online API
- [Create Payment Request](#create-payment-request-frontend-content-docs-online-api-transaction-requests-create-payment-request-md) - `frontend/content/docs/online-api/transaction-requests/create-payment-request.md` - Submit a purchase request to a terminal
- [Retrieve Payment Request](#retrieve-payment-request-frontend-content-docs-online-api-transaction-requests-retrieve-payment-request-md) - `frontend/content/docs/online-api/transaction-requests/retrieve-payment-request.md` - Retrieve the status of a submitted transaction
- [Cancel Payment Request](#cancel-payment-request-frontend-content-docs-online-api-transaction-requests-cancel-payment-request-md) - `frontend/content/docs/online-api/transaction-requests/cancel-payment-request.md` - Cancel a pending or in-progress payment transaction
- [Refund Request](#refund-request-frontend-content-docs-online-api-transaction-requests-refund-request-md) - `frontend/content/docs/online-api/transaction-requests/refund-request.md` - Refund a completed transaction
- [Reverse Request](#reverse-request-frontend-content-docs-online-api-transaction-requests-reverse-request-md) - `frontend/content/docs/online-api/transaction-requests/reverse-request.md` - Reverse a transaction that has not yet settled
- [Print Receipt](#print-receipt-frontend-content-docs-online-api-transaction-requests-print-receipt-md) - `frontend/content/docs/online-api/transaction-requests/print-receipt.md` - Trigger receipt printing on the terminal
- [Reporting](#reporting-frontend-content-docs-online-api-reporting-index-md) - `frontend/content/docs/online-api/reporting/index.md` - Reporting endpoints for the Westpay Online API
- [Last Transaction](#last-transaction-frontend-content-docs-online-api-reporting-last-transaction-md) - `frontend/content/docs/online-api/reporting/last-transaction.md` - Retrieve the last transaction processed on a specific terminal
- [Transaction Report](#transaction-report-frontend-content-docs-online-api-reporting-transaction-report-md) - `frontend/content/docs/online-api/reporting/transaction-report.md` - Retrieve a list of transactions for a terminal within a date range
- [Error Handling](#error-handling-frontend-content-docs-online-api-error-handling-md) - `frontend/content/docs/online-api/error-handling.md` - How to handle errors returned by the Westpay Online API
- [Features](#features-frontend-content-docs-online-api-features-index-md) - `frontend/content/docs/online-api/features/index.md` - Additional features available in the Westpay Online API
- [FAQ](#faq-frontend-content-docs-online-api-faq-md) - `frontend/content/docs/online-api/faq.md` - Frequently asked questions about the Westpay Online API from an ECR integration perspective

## Endpoint and action index

| Method | Endpoint / action | Document | Source |
|---|---|---|---|
| `GET` | `/in-store/api/v1/metadata` | Get Metadata | `frontend/content/docs/online-api/metadata/index.md` |
| `POST` | `/in-store/api/v1/terminal/link` | Link Terminal | `frontend/content/docs/online-api/terminal-onboarding/link-terminal.md` |
| `POST` | `/in-store/api/v1/terminal/unlink` | Unlink Terminal | `frontend/content/docs/online-api/terminal-onboarding/unlink-terminal.md` |
| `POST` | `/in-store/api/v1/purchase` | Create Payment Request | `frontend/content/docs/online-api/transaction-requests/create-payment-request.md` |
| `GET` | `/in-store/api/v1/transaction/{onlineAPIRefId}/status` | Retrieve Payment Request | `frontend/content/docs/online-api/transaction-requests/retrieve-payment-request.md` |
| `POST` | `/in-store/api/v1/cancel` | Cancel Payment Request | `frontend/content/docs/online-api/transaction-requests/cancel-payment-request.md` |
| `POST` | `/in-store/api/v1/refund` | Refund Request | `frontend/content/docs/online-api/transaction-requests/refund-request.md` |
| `POST` | `/in-store/api/v1/reverse` | Reverse Request | `frontend/content/docs/online-api/transaction-requests/reverse-request.md` |
| `POST` | `/in-store/api/v1/printData` | Print Receipt | `frontend/content/docs/online-api/transaction-requests/print-receipt.md` |
| `POST` | `/in-store/api/v1/terminal/{terminalId}/lastTransaction` | Last Transaction | `frontend/content/docs/online-api/reporting/last-transaction.md` |
| `GET` | `/in-store/api/v1/terminal/{terminalId}/transactionReport` | Transaction Report | `frontend/content/docs/online-api/reporting/transaction-report.md` |

## Source documents

### Overview {#overview-frontend-content-docs-online-api-overview-md}

**Source:** `frontend/content/docs/online-api/overview.md`
**Description:** Overview of the Westpay Online API for in-store payment processing

```yaml
title: "Overview"
lastUpdated: "2023-06-30"
description: "Overview of the Westpay Online API for in-store payment processing"
type: "page"
```

## Welcome to the Westpay Online API

The Westpay Online API enables merchants to integrate in-store payment processing directly into their point-of-sale systems. Using a simple REST interface, your application can send payment requests to Westpay terminals, handle refunds and reversals, manage terminal onboarding, and retrieve transaction reports.

## Key Capabilities

- **Payment Requests** — Submit purchase, refund, reversal, and cancel requests directly to a payment terminal.
- **Terminal Onboarding** — Link and unlink terminals to your merchant account programmatically.
- **Reporting** — Retrieve the last transaction result and generate transaction reports for a given terminal.
- **Metadata** — Fetch configuration metadata including supported currencies, card types, and receipt formats.
- **Receipt Printing** — Trigger receipt printing on the terminal after a transaction.

## How It Works

1. Your backend system sends a request to the Online API with the required parameters (amount, currency, terminal ID, etc.).
2. The API forwards the request to the physical payment terminal.
3. The terminal processes the payment (card tap/insert/swipe, PIN entry, etc.).
4. The API returns a response with the transaction result and a reference ID.
5. You can use the reference ID to retrieve the transaction status at any time.

## Base URL

All API requests are made to the following base URL:

```
https://api.westpay.se/in-store/api/v1
```

For the demo environment, use:

```
https://demo-api.westpay.se/in-store/api/v1
```

## Authentication

All requests must include:

- **Authorization** header: `Bearer <access-token>`
- **Ocp-Apim-Subscription-Key** header: `<merchant-subscription-key>`

Refer to the [Getting Started](getting-started) guide for details on obtaining credentials.

### Getting Started {#getting-started-frontend-content-docs-online-api-getting-started-md}

**Source:** `frontend/content/docs/online-api/getting-started.md`
**Description:** How to get started with the Westpay Online API

```yaml
title: "Getting Started"
lastUpdated: "2023-06-30"
description: "How to get started with the Westpay Online API"
type: "page"
```

## Prerequisites

Before you can use the Westpay Online API, you will need:

1. A Westpay merchant account with API access enabled.
2. A **merchant subscription key** (`Ocp-Apim-Subscription-Key`) — provided by Westpay.
3. A **bearer access token** — obtained by authenticating against the Westpay identity service.
4. At least one Westpay payment terminal that has been linked to your account.

## Step 1 — Obtain Your Credentials

Contact your Westpay account manager or log in to the Westpay merchant portal to:

- Retrieve your **subscription key**.
- Generate or refresh your **access token**.

## Step 2 — Choose Your Environment

The Online API is available in two environments:

| Environment | Base URL |
|---|---|
| Demo | `https://demo-api.westpay.se/in-store/api/v1` |
| Production | `https://api.westpay.se/in-store/api/v1` |

Always develop and test in the demo environment before switching to production. See [Environments](environments) for full details.

## Step 3 — Link a Terminal

Before sending payment requests, you must link a terminal to your merchant account using the [Link Terminal](terminal-onboarding/link-terminal) endpoint. You will need the terminal's serial number.

## Step 4 — Send Your First Payment Request

Once a terminal is linked, you can send a purchase request using the [Create Payment Request](transaction-requests/create-payment-request) endpoint.

A minimal request looks like:

```json
{
  "terminalId": "<your-terminal-id>",
  "amount": 1000,
  "currency": "SEK",
  "onlineAPIRefId": "your-unique-ref-001"
}
```

## Step 5 — Handle the Response

The API responds with an `onlineAPIRefId` that you can use to [retrieve the transaction status](transaction-requests/retrieve-payment-request) or track the transaction in your system.

## Support

If you run into issues during integration, contact us at **support@westpay.se**.

### Environments {#environments-frontend-content-docs-online-api-environments-md}

**Source:** `frontend/content/docs/online-api/environments.md`
**Description:** Available environments for the Westpay Online API

```yaml
title: "Environments"
lastUpdated: "2023-06-30"
description: "Available environments for the Westpay Online API"
type: "page"
```

## Available Environments

The Westpay Online API is available in two environments: **Demo** and **Production**.

| Environment | Base URL | Purpose |
|---|---|---|
| Demo | `https://demo-api.westpay.se/in-store/api/v1` | Development and testing |
| Production | `https://api.westpay.se/in-store/api/v1` | Live transactions |

## Demo Environment

The demo environment is intended for integration development and testing. It mirrors the production API but does not process real payments. Use the demo environment to:

- Test your integration end-to-end.
- Verify request/response formats.
- Simulate different transaction scenarios.

Demo credentials are separate from production credentials. Contact Westpay support to provision demo access.

## Production Environment

The production environment processes real transactions. Before switching to production:

- Ensure your integration has been fully tested in the demo environment.
- Rotate your credentials — do not reuse demo keys in production.
- Review the [Error Handling](error-handling) guide to handle edge cases gracefully.

## Swagger / OpenAPI

Interactive API documentation (Swagger UI) is available at:

- **Demo**: [https://demo-api.westpay.se/in-store/swagger/index.html](https://demo-api.westpay.se/in-store/swagger/index.html)

You can use the Swagger UI to explore available endpoints and try out requests directly in your browser.

### Get Metadata {#get-metadata-frontend-content-docs-online-api-metadata-index-md}

**Source:** `frontend/content/docs/online-api/metadata/index.md`
**Description:** Retrieve configuration metadata for the Online API — including error codes, transaction statuses, payment methods, and print statuses

```yaml
title: "Get Metadata"
lastUpdated: "2026-05-22"
description: "Retrieve configuration metadata for the Online API — including error codes, transaction statuses, payment methods, and print statuses"
type: "api-endpoint"
method: "GET"
endpoint: "/in-store/api/v1/metadata"
statusCodes:
  - code: 200
    description: "Metadata retrieved successfully."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
notes:
  - "Use this endpoint to resolve integer enum values returned by other endpoints — for example, `transactionStatus`, `transactionType`, and `printStatus`."
examples:
  curl: |
    curl -X 'GET' \
      'https://demo-api.westpay.se/in-store/api/v1/metadata' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>'
  java: |
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/metadata";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            HttpClient httpClient = HttpClient.newBuilder().build();

            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .GET()
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/metadata";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.GetAsync(apiUrl);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def get_metadata():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/metadata'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>'
        }

        response = requests.get(api_url, headers=headers)

        if response.status_code == 200:
            print('Metadata:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    get_metadata()
  javascript: |
    const fetch = require('node-fetch');

    async function getMetadata() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/metadata';

      const response = await fetch(apiUrl, {
        method: 'GET',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>'
        }
      });

      const data = await response.json();
      console.log('Metadata:', data);
    }

    getMetadata();
response: |
  {
    "errorCodes": [
      { "id": 1, "code": "WP01", "description": "Terminal not linked to a terminal ID" },
      { "id": 2, "code": "WP02", "description": "Terminal not found in linked state" },
      { "id": 3, "code": "WP03", "description": "Merchant inactive" },
      { "id": 4, "code": "WP04", "description": "Transaction not found" },
      { "id": 9, "code": "WP09", "description": "Terminal is busy processing previous transaction" },
      { "id": 16, "code": "WP16", "description": "Specified terminal does not belong to the merchant" },
      { "id": 18, "code": "WP18", "description": "No transaction is processing currently in the specified terminal" },
      { "id": 22, "code": "WP22", "description": "PaymentMethod received from ECR is invalid" },
      { "id": 23, "code": "WP23", "description": "Terminal is offline" },
      { "id": 25, "code": "WP25", "description": "Acknowledgement timed-out from terminal" },
      { "id": 26, "code": "WP26", "description": "Only 30 days of data is allowed to retrieve" },
      { "id": 27, "code": "WP27", "description": "Only past 90 days data is available to retrieve" },
      { "id": 30, "code": "WP30", "description": "Terminal has acknowledged the previous transaction but has not sent a response" },
      { "id": 36, "code": "WP36", "description": "Transaction timed-out" },
      { "id": 37, "code": "WP37", "description": "Transaction cancelled by ECR" }
    ],
    "transactionStatuses": [
      { "id": 0, "code": "APPROVED", "description": "Transaction approved" },
      { "id": 1, "code": "ABORTED_BY_CARDHOLDER", "description": "Aborted by cardholder" },
      { "id": 2, "code": "ABORTED_BY_CASHIER", "description": "Aborted by cashier" },
      { "id": 3, "code": "TERMINAL_IS_BUSY", "description": "Terminal is busy" },
      { "id": 4, "code": "CARD_HAS_EXPIRED", "description": "Card has expired" },
      { "id": 5, "code": "INVALID_CARD", "description": "Invalid card" },
      { "id": 6, "code": "CARD_IS_BLOCKED", "description": "Card is blocked" },
      { "id": 7, "code": "OFFLINE_QUEUE_IS_FULL", "description": "Offline queue is full" },
      { "id": 8, "code": "TECHNICAL_ERROR", "description": "Technical error" },
      { "id": 9, "code": "TERMINAL_IS_OFFLINE", "description": "Terminal is offline" },
      { "id": 10, "code": "TERMINAL_MUST_UPDATE", "description": "Terminal must update" },
      { "id": 11, "code": "TRANSACTION_DECLINED", "description": "Transaction declined" },
      { "id": 12, "code": "WRONG_PIN", "description": "Wrong PIN entered" },
      { "id": 13, "code": "REVERSED", "description": "Transaction reversed" },
      { "id": 14, "code": "PENDING", "description": "Transaction is pending" }
    ],
    "paymentMethods": [
      { "id": 0, "code": "Swish", "description": "Swish payment" },
      { "id": 1, "code": "Klarna", "description": "Klarna payment" },
      { "id": 2, "code": "Vipps", "description": "Vipps payment" }
    ],
    "printStatuses": [
      { "id": 0, "code": "SUCCESS", "description": "Printed successfully" },
      { "id": 1, "code": "BUSY", "description": "Terminal busy with a transaction" },
      { "id": 2, "code": "OUT_OF_PAPER", "description": "Printer has no paper" },
      { "id": 3, "code": "LOW_BATTERY", "description": "Terminal battery too low to print" },
      { "id": 4, "code": "ERROR", "description": "General print error" },
      { "id": 5, "code": "CANCELLED", "description": "Print cancelled" },
      { "id": 6, "code": "TIMEOUT", "description": "Print request timed out" }
    ]
  }
```



### Terminal Onboarding {#terminal-onboarding-frontend-content-docs-online-api-terminal-onboarding-index-md}

**Source:** `frontend/content/docs/online-api/terminal-onboarding/index.md`
**Description:** How to link and unlink payment terminals using the Westpay Online API

```yaml
title: "Terminal Onboarding"
lastUpdated: "2023-06-30"
description: "How to link and unlink payment terminals using the Westpay Online API"
type: "page"
```

## Overview

Before your application can send payment requests to a terminal, the terminal must be **linked** to your merchant account. The Terminal Onboarding section covers the two operations required to manage terminal associations:

- **[Link Terminal](terminal-onboarding/link-terminal)** — Associate a physical terminal with your merchant account.
- **[Unlink Terminal](terminal-onboarding/unlink-terminal)** — Remove the association between a terminal and your merchant account.

## Prerequisites

- You must know the **serial number** of the terminal you want to link.
- The terminal must be powered on and connected to the network.
- Your account must have permission to manage terminals.

## Terminal Lifecycle

```
[Terminal Delivered] → [Link Terminal] → [Ready for Transactions] → [Unlink Terminal] → [Decommissioned]
```

1. When a terminal is delivered or replaced, call **Link Terminal** to register it.
2. The terminal is now ready to receive payment requests.
3. When a terminal is decommissioned or replaced, call **Unlink Terminal** to remove it.

## Notes

- A terminal can only be linked to one merchant account at a time.
- Unlinking a terminal does not erase its transaction history — historical data remains accessible via the reporting endpoints.
- If you replace a terminal with a new device, unlink the old one first before linking the new one.

### Link Terminal {#link-terminal-frontend-content-docs-online-api-terminal-onboarding-link-terminal-md}

**Source:** `frontend/content/docs/online-api/terminal-onboarding/link-terminal.md`
**Description:** Link a payment terminal to your merchant account using a registration code

```yaml
title: "Link Terminal"
lastUpdated: "2026-03-25"
description: "Link a payment terminal to your merchant account using a registration code"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/terminal/link"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The unique identifier of the terminal to link."
  - name: registrationCode
    type: string
    required: true
    description: "The time-limited registration code displayed on the terminal screen. Obtained from the terminal's registration flow."
statusCodes:
  - code: 200
    description: "Terminal linked successfully."
  - code: 400
    description: "Bad request. Check that terminalId and registrationCode are provided and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 422
    description: "Unprocessable entity. The registration code may be expired or the terminal is not in a linkable state."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/terminal/link' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>",
      "registrationCode": "ABC123"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/terminal/link";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, String>();
            requestData.put("terminalId", "<your-terminal-id>");
            requestData.put("registrationCode", "ABC123");

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/terminal/link";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new
            {
                terminalId = "<your-terminal-id>",
                registrationCode = "ABC123"
            };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def link_terminal():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/terminal/link'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {
            'terminalId': '<your-terminal-id>',
            'registrationCode': 'ABC123'
        }

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code == 200:
            print('Terminal linked:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    link_terminal()
  javascript: |
    const fetch = require('node-fetch');

    async function linkTerminal() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/terminal/link';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          terminalId: '<your-terminal-id>',
          registrationCode: 'ABC123'
        })
      });

      const data = await response.json();
      console.log('Terminal linked:', data);
    }

    linkTerminal();
response: |
  {
    "printerEnabled": true
  }
```



### Unlink Terminal {#unlink-terminal-frontend-content-docs-online-api-terminal-onboarding-unlink-terminal-md}

**Source:** `frontend/content/docs/online-api/terminal-onboarding/unlink-terminal.md`
**Description:** Unlink a payment terminal from your merchant account

```yaml
title: "Unlink Terminal"
lastUpdated: "2026-03-25"
description: "Unlink a payment terminal from your merchant account"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/terminal/unlink"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The unique identifier of the terminal to unlink."
statusCodes:
  - code: 200
    description: "Terminal unlinked successfully."
  - code: 400
    description: "Bad request. Check that terminalId is provided and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 422
    description: "Unprocessable entity. The terminal cannot be unlinked in its current state."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/terminal/unlink' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/terminal/unlink";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, String>();
            requestData.put("terminalId", "<your-terminal-id>");

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/terminal/unlink";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new { terminalId = "<your-terminal-id>" };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def unlink_terminal():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/terminal/unlink'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {'terminalId': '<your-terminal-id>'}

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code == 200:
            print('Terminal unlinked successfully')
        else:
            print('Request failed. Status code:', response.status_code)

    unlink_terminal()
  javascript: |
    const fetch = require('node-fetch');

    async function unlinkTerminal() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/terminal/unlink';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ terminalId: '<your-terminal-id>' })
      });

      const data = await response.json();
      console.log('Terminal unlinked:', data);
    }

    unlinkTerminal();
response: |
  {}
```



### Transaction Requests {#transaction-requests-frontend-content-docs-online-api-transaction-requests-index-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/index.md`
**Description:** Overview of transaction request endpoints in the Westpay Online API

```yaml
title: "Transaction Requests"
lastUpdated: "2026-03-25"
description: "Overview of transaction request endpoints in the Westpay Online API"
type: "page"
```

## Overview

These endpoints cover the full lifecycle of an in-store payment — from initiating a purchase on a terminal, polling for the outcome, and printing a receipt, to correcting or undoing a transaction after the fact.

| Operation | Description |
|---|---|
| [Purchase](transaction-requests/create-payment-request) | Initiate a card payment on a specific terminal. The terminal is notified in real time and prompts the customer to present their card. Returns an `onlineAPIRefId` to track the outcome. |
| [Retrieve Status](transaction-requests/retrieve-payment-request) | Poll the current status of any transaction by its `onlineAPIRefId`. Returns transaction status, receipt data, and merchant data when complete. |
| [Cancel](transaction-requests/cancel-payment-request) | Abort a transaction while it is still **pending or in progress** on the terminal. Has no effect if the transaction has already been approved or completed. |
| [Refund](transaction-requests/refund-request) | Return funds to the customer's card for a **settled** transaction. Optionally provide the `transactionId` of the original purchase. Supports full and partial refunds. |
| [Reverse](transaction-requests/reverse-request) | Undo an **approved but unsettled** transaction on the card network. Use immediately after an incorrect approval. If the transaction has already settled, use Refund instead. |
| [Print Receipt](transaction-requests/print-receipt) | Send an HTML receipt to the terminal's built-in printer. The terminal renders and prints the content. |

> **Cancel vs. Reverse vs. Refund — which one to use?**
>
> | Situation | Use |
> |---|---|
> | Transaction is still in progress on the terminal | [Cancel](transaction-requests/cancel-payment-request) |
> | Transaction was approved but has **not yet settled** (same day, wrong amount etc.) | [Reverse](transaction-requests/reverse-request) |
> | Transaction has **settled** and the customer needs their money back | [Refund](transaction-requests/refund-request) |


## Transaction Flow

![Transaction Call Flow](/diagrams/online-api/transaction-call-flow.svg)

<!-- chatbot-context
Transaction Call Flow (hidden, for AI assistant use):
Actors (left to right): West Payment Gateway, Terminal, Database, Online-API Backend, Merchant ECR.

Step 1 — Merchant ECR → Online-API Backend: ECR sends the purchase, refund, or reversal request.
  API: POST /in-store/api/v1/purchase  ·  /refund  ·  /reverse

Step 2 — Online-API Backend → Database: Transaction record stored in DB.

Step 3 — Online-API Backend → Terminal: Real-time SignalR push notifies the terminal app of the new request (server calls client method).

Step 4 — Online-API Backend → Merchant ECR (dashed): Create response returned to ECR confirming the request was accepted.

Step 5 — Terminal → West Payment Gateway: Terminal sends the card payment processing request to the payment gateway.

Step 6 — Terminal → Online-API Backend: Terminal acknowledgement API call confirms receipt of the request (prevents server timeout).

Step 7 — Online-API Backend → Database: Acknowledgement status recorded in DB.

Step 8 — Online-API Backend → Terminal (dashed): Success response for the acknowledgement.

--- Polling Loop 1 (ECR polls while gateway processes) ---

Step 9 — Merchant ECR → Online-API Backend: ECR polls for transaction status.
  API: GET /in-store/api/v1/transaction/{onlineAPIRefId}/status

Step 10 — Online-API Backend → Database: Current transaction record retrieved.

Step 11 — Online-API Backend → Merchant ECR (dashed): Polling response — status is still pending.

· · · polling continues until the gateway responds · · ·

--- Payment result arrives ---

Step 12 — West Payment Gateway → Terminal: Payment gateway returns the final result (approved or declined).

Step 13 — Terminal → Online-API Backend: Terminal sends update transaction status API call with the result.

Step 14 — Online-API Backend → Database: Transaction status updated in DB.

Step 15 — Online-API Backend → Terminal (dashed): Success response for the status update.

· · · polling continues · · ·

--- Polling Loop 2 (ECR receives final result) ---

Step 16 — Merchant ECR → Online-API Backend: ECR polls again for transaction status.

Step 17 — Online-API Backend → Database: Updated transaction record retrieved.

Step 18 — Online-API Backend → Merchant ECR (dashed): Final polling response — approved or declined.

West Payment Gateway and Terminal steps are handled by Westpay infrastructure.
The ECR developer implements: the request (step 1), polling (steps 9, 16), and acting on the final result (step 18).
-->

## Reference IDs

Each transaction response includes an `onlineAPIRefId` **generated by the server**. Use it to:

- Poll the transaction status via [Retrieve Status](transaction-requests/retrieve-payment-request)
- Link a refund to the original purchase via the `transactionId` field in the [Refund](transaction-requests/refund-request) request

### Create Payment Request {#create-payment-request-frontend-content-docs-online-api-transaction-requests-create-payment-request-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/create-payment-request.md`
**Description:** Submit a purchase request to a terminal

```yaml
title: "Create Payment Request"
lastUpdated: "2026-03-25"
description: "Submit a purchase request to a terminal"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/purchase"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal to send the payment request to."
  - name: amount
    type: number
    required: false
    description: "Payment amount as a decimal number (e.g. 100.00 for 100 SEK)."
  - name: currencyCode
    type: integer
    required: true
    description: "ISO 4217 numeric currency code (e.g. 752 for SEK, 978 for EUR)."
  - name: paymentMethod
    type: string
    required: false
    description: "Optional payment method override. If omitted, the terminal uses its default method."
statusCodes:
  - code: 201
    description: "Purchase request created and sent to terminal."
  - code: 400
    description: "Bad request. Check that all required fields are present and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict. A transaction with the provided reference already exists."
  - code: 422
    description: "Unprocessable entity. The terminal may be busy or in an invalid state."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/purchase' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>",
      "amount": 100.00,
      "currencyCode": 752
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/purchase";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, Object>();
            requestData.put("terminalId", "<your-terminal-id>");
            requestData.put("amount", 100.00);
            requestData.put("currencyCode", 752);

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/purchase";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new
            {
                terminalId = "<your-terminal-id>",
                amount = 100.00,
                currencyCode = 752
            };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def create_payment_request():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/purchase'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {
            'terminalId': '<your-terminal-id>',
            'amount': 100.00,
            'currencyCode': 752
        }

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code == 201:
            print('Payment request created:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    create_payment_request()
  javascript: |
    const fetch = require('node-fetch');

    async function createPaymentRequest() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/purchase';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          terminalId: '<your-terminal-id>',
          amount: 100.00,
          currencyCode: 752
        })
      });

      const data = await response.json();
      console.log('Payment request created:', data);
    }

    createPaymentRequest();
response: |
  {
    "onlineAPIRefId": "23179040000954"
  }
```



### Retrieve Payment Request {#retrieve-payment-request-frontend-content-docs-online-api-transaction-requests-retrieve-payment-request-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/retrieve-payment-request.md`
**Description:** Retrieve the status of a submitted transaction

```yaml
title: "Retrieve Payment Request"
lastUpdated: "2026-03-25"
description: "Retrieve the status of a submitted transaction"
type: "api-endpoint"
method: "GET"
endpoint: "/in-store/api/v1/transaction/{onlineAPIRefId}/status"
pathParameters:
  - name: onlineAPIRefId
    type: string
    required: true
    description: "The onlineAPIRefId returned when the purchase, refund, or reversal request was created."
statusCodes:
  - code: 200
    description: "Transaction status retrieved successfully."
  - code: 400
    description: "Bad request. Check that the onlineAPIRefId is provided and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict."
  - code: 422
    description: "Unprocessable entity. The transaction reference could not be resolved."
examples:
  curl: |
    curl -X 'GET' \
      'https://demo-api.westpay.se/in-store/api/v1/transaction/23179040000954/status' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>'
  java: |
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String onlineAPIRefId = "23179040000954";
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/transaction/" + onlineAPIRefId + "/status";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .GET()
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string onlineAPIRefId = "23179040000954";
            string apiUrl = $"https://demo-api.westpay.se/in-store/api/v1/transaction/{onlineAPIRefId}/status";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.GetAsync(apiUrl);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def retrieve_payment_request():
        online_api_ref_id = '23179040000954'
        api_url = f'https://demo-api.westpay.se/in-store/api/v1/transaction/{online_api_ref_id}/status'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>'
        }

        response = requests.get(api_url, headers=headers)

        if response.status_code == 200:
            print('Transaction status:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    retrieve_payment_request()
  javascript: |
    const fetch = require('node-fetch');

    async function retrievePaymentRequest() {
      const onlineAPIRefId = '23179040000954';
      const apiUrl = `https://demo-api.westpay.se/in-store/api/v1/transaction/${onlineAPIRefId}/status`;

      const response = await fetch(apiUrl, {
        method: 'GET',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>'
        }
      });

      const data = await response.json();
      console.log('Transaction status:', data);
    }

    retrievePaymentRequest();
response: |
  {
    "transactionStatus": 0,
    "transactionType": 1,
    "onlineAPIRefId": "23179040000954",
    "receiptData": {
      "error": null,
      "saleId": "SALE-001",
      "transactionId": "23179040000954",
      "terminalId": "60001001",
      "terminalIdObscured": "6000****",
      "currencyId": 752,
      "totalAmount": 100.00,
      "denialReason": null,
      "transactionTime": "2023-06-30T10:05:00Z",
      "cashBackAmount": null,
      "tipAmount": null,
      "cardPaymentData": {
        "approvalCode": "ABC123",
        "authorisationMethod": "CHIP",
        "authorisingEntity": null,
        "responseCode": "00",
        "financialInstitution": "Swedbank",
        "cardName": "Visa",
        "cardExpiryDate": "12/26",
        "isContactless": false,
        "cardholderObscuredPan": "************1234",
        "merchantObscuredPan": "************1234",
        "verificationMethod": "PIN",
        "acquirerName": "Swedbank",
        "acquirerReference": null,
        "acquirerRefObscured": null,
        "posEntryMode": "CHIP",
        "debitCreditSelection": null,
        "cardNumberAlias": null,
        "loyaltyId": null,
        "cardHolderString": null,
        "paymentAccountReference": null,
        "emvData": {
          "aid": "A0000000031010",
          "tvr": "0000000000",
          "tsi": "E800",
          "authResponseCode": "00",
          "panSequenceNumber": 1
        },
        "dccData": null
      },
      "alternativePaymentData": null
    },
    "merchantData": {
      "name": "Example Store",
      "address": "123 Main St",
      "city": "Stockholm",
      "zipCode": "111 22",
      "phoneNumber": "08-123456",
      "helplineNumber": "020-123456",
      "organisationNumber": "556123-4567"
    }
  }
```



### Cancel Payment Request {#cancel-payment-request-frontend-content-docs-online-api-transaction-requests-cancel-payment-request-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/cancel-payment-request.md`
**Description:** Cancel a pending or in-progress payment transaction

```yaml
title: "Cancel Payment Request"
lastUpdated: "2026-03-25"
description: "Cancel a pending or in-progress payment transaction"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/cancel"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal where the transaction is in progress."
statusCodes:
  - code: 201
    description: "Cancel request created and sent to terminal."
  - code: 400
    description: "Bad request. Check that terminalId is provided and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict. The terminal is not in a cancellable state."
  - code: 422
    description: "Unprocessable entity. The transaction may already be completed or cancelled."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/cancel' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/cancel";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, String>();
            requestData.put("terminalId", "<your-terminal-id>");

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/cancel";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new { terminalId = "<your-terminal-id>" };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def cancel_payment_request():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/cancel'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {
            'terminalId': '<your-terminal-id>'
        }

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code == 201:
            print('Cancel request sent:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    cancel_payment_request()
  javascript: |
    const fetch = require('node-fetch');

    async function cancelPaymentRequest() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/cancel';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          terminalId: '<your-terminal-id>'
        })
      });

      const data = await response.json();
      console.log('Cancel request sent:', data);
    }

    cancelPaymentRequest();
response: |
  {
    "onlineAPIRefId": "23179040000954"
  }
```



### Refund Request {#refund-request-frontend-content-docs-online-api-transaction-requests-refund-request-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/refund-request.md`
**Description:** Refund a completed transaction

```yaml
title: "Refund Request"
lastUpdated: "2026-03-25"
description: "Refund a completed transaction"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/refund"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal to process the refund on."
  - name: amount
    type: number
    required: false
    description: "Refund amount as a decimal number. Must be less than or equal to the original transaction amount."
  - name: currencyCode
    type: integer
    required: true
    description: "ISO 4217 numeric currency code. Must match the currency of the original transaction (e.g. 752 for SEK, 978 for EUR)."
  - name: transactionId
    type: string
    required: false
    description: "The transaction ID of the original purchase to refund."
  - name: paymentMethod
    type: string
    required: false
    description: "Optional payment method override."
statusCodes:
  - code: 201
    description: "Refund request created and sent to terminal."
  - code: 400
    description: "Bad request. Check all required fields are present and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict. A transaction with the provided reference already exists."
  - code: 422
    description: "Unprocessable entity. The terminal may be busy or the transaction is not eligible for refund."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/refund' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>",
      "amount": 50.00,
      "currencyCode": 752,
      "transactionId": "23179040000954"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/refund";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, Object>();
            requestData.put("terminalId", "<your-terminal-id>");
            requestData.put("amount", 50.00);
            requestData.put("currencyCode", 752);
            requestData.put("transactionId", "23179040000954");

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/refund";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new
            {
                terminalId = "<your-terminal-id>",
                amount = 50.00,
                currencyCode = 752,
                transactionId = "23179040000954"
            };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def refund_request():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/refund'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {
            'terminalId': '<your-terminal-id>',
            'amount': 50.00,
            'currencyCode': 752,
            'transactionId': '23179040000954'
        }

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code == 201:
            print('Refund request created:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    refund_request()
  javascript: |
    const fetch = require('node-fetch');

    async function refundRequest() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/refund';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          terminalId: '<your-terminal-id>',
          amount: 50.00,
          currencyCode: 752,
          transactionId: '23179040000954'
        })
      });

      const data = await response.json();
      console.log('Refund request created:', data);
    }

    refundRequest();
response: |
  {
    "onlineAPIRefId": "23179040000954"
  }
```



### Reverse Request {#reverse-request-frontend-content-docs-online-api-transaction-requests-reverse-request-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/reverse-request.md`
**Description:** Reverse a transaction that has not yet settled

```yaml
title: "Reverse Request"
lastUpdated: "2026-03-25"
description: "Reverse a transaction that has not yet settled"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/reverse"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal where the original transaction was processed."
statusCodes:
  - code: 201
    description: "Reversal request created and sent to terminal."
  - code: 400
    description: "Bad request. Check that terminalId is provided and valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict. A reversal for this terminal is already in progress."
  - code: 422
    description: "Unprocessable entity. The transaction may have already settled — use Refund instead."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/reverse' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/reverse";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, String>();
            requestData.put("terminalId", "<your-terminal-id>");

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/reverse";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new { terminalId = "<your-terminal-id>" };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def reverse_request():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/reverse'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {
            'terminalId': '<your-terminal-id>'
        }

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code == 201:
            print('Reversal created:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    reverse_request()
  javascript: |
    const fetch = require('node-fetch');

    async function reverseRequest() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/reverse';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          terminalId: '<your-terminal-id>'
        })
      });

      const data = await response.json();
      console.log('Reversal created:', data);
    }

    reverseRequest();
response: |
  {
    "onlineAPIRefId": "23179040000954"
  }
```



### Print Receipt {#print-receipt-frontend-content-docs-online-api-transaction-requests-print-receipt-md}

**Source:** `frontend/content/docs/online-api/transaction-requests/print-receipt.md`
**Description:** Trigger receipt printing on the terminal

```yaml
title: "Print Receipt"
lastUpdated: "2026-03-25"
description: "Trigger receipt printing on the terminal"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/printData"
bodyParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal to send the print request to."
  - name: htmlContent
    type: string
    required: true
    description: "The HTML content to render and print on the terminal's built-in printer."
statusCodes:
  - code: 201
    description: "Print request created and sent to terminal."
  - code: 200
    description: "Print request processed (already exists)."
  - code: 400
    description: "Bad request. Check that terminalId and htmlContent are provided."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 422
    description: "Unprocessable entity. The terminal may not support printing or is unavailable."
notes:
  - "The response `status` field is an integer enum: 0 = SUCCESS, 1 = BUSY, 2 = OUT_OF_PAPER, 3 = LOW_BATTERY, 4 = ERROR, 5 = CANCELLED, 6 = TIMEOUT."
  - "A status of 1 (BUSY) means a transaction was in progress — retry the print after the transaction completes."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/printData' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "terminalId": "<your-terminal-id>",
      "htmlContent": "<html><body><p>Receipt content here</p></body></html>"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/printData";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            var requestData = new java.util.HashMap<String, String>();
            requestData.put("terminalId", "<your-terminal-id>");
            requestData.put("htmlContent", "<html><body><p>Receipt content here</p></body></html>");

            ObjectMapper objectMapper = new ObjectMapper();
            String requestBody = objectMapper.writeValueAsString(requestData);

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string apiUrl = "https://demo-api.westpay.se/in-store/api/v1/printData";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new
            {
                terminalId = "<your-terminal-id>",
                htmlContent = "<html><body><p>Receipt content here</p></body></html>"
            };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def print_receipt():
        api_url = 'https://demo-api.westpay.se/in-store/api/v1/printData'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        }
        payload = {
            'terminalId': '<your-terminal-id>',
            'htmlContent': '<html><body><p>Receipt content here</p></body></html>'
        }

        response = requests.post(api_url, json=payload, headers=headers)

        if response.status_code in (200, 201):
            print('Print request sent:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    print_receipt()
  javascript: |
    const fetch = require('node-fetch');

    async function printReceipt() {
      const apiUrl = 'https://demo-api.westpay.se/in-store/api/v1/printData';

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          terminalId: '<your-terminal-id>',
          htmlContent: '<html><body><p>Receipt content here</p></body></html>'
        })
      });

      const data = await response.json();
      console.log('Print request sent:', data);
    }

    printReceipt();
response: |
  {
    "status": 0
  }
```



### Reporting {#reporting-frontend-content-docs-online-api-reporting-index-md}

**Source:** `frontend/content/docs/online-api/reporting/index.md`
**Description:** Reporting endpoints for the Westpay Online API

```yaml
title: "Reporting"
lastUpdated: "2023-06-30"
description: "Reporting endpoints for the Westpay Online API"
type: "page"
```

## Overview

The Reporting section provides endpoints to retrieve transaction data from your terminals. Two reporting endpoints are available:

| Endpoint | Method | Description |
|---|---|---|
| [Last Transaction](reporting/last-transaction) | POST | Retrieve the last transaction processed on a specific terminal |
| [Transaction Report](reporting/transaction-report) | GET | Retrieve a list of transactions for a terminal within a date range |

## Use Cases

- **End-of-day reconciliation** — Use the Transaction Report to retrieve all transactions for a terminal and reconcile them against your POS system.
- **Transaction verification** — Use Last Transaction to quickly verify the outcome of the most recent payment without needing a reference ID.
- **Audit and compliance** — Maintain complete transaction records for auditing purposes.

## Notes

- Reports include all transaction types: purchases, refunds, reversals, and cancellations.
- Transaction data is retained for a minimum of 13 months.
- All amounts are returned in the smallest currency unit (e.g. öre for SEK).

### Last Transaction {#last-transaction-frontend-content-docs-online-api-reporting-last-transaction-md}

**Source:** `frontend/content/docs/online-api/reporting/last-transaction.md`
**Description:** Retrieve the last transaction processed on a specific terminal

```yaml
title: "Last Transaction"
lastUpdated: "2026-03-25"
description: "Retrieve the last transaction processed on a specific terminal"
type: "api-endpoint"
method: "POST"
endpoint: "/in-store/api/v1/terminal/{terminalId}/lastTransaction"
pathParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal to retrieve the last transaction for."
statusCodes:
  - code: 201
    description: "Last transaction result returned successfully."
  - code: 400
    description: "Bad request. Check that the terminalId path parameter is valid."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict."
  - code: 422
    description: "Unprocessable entity. No transaction found or terminal is in an invalid state."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/in-store/api/v1/terminal/<terminalId>/lastTransaction' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>'
  java: |
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws Exception {
            String terminalId = "<your-terminal-id>";
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/terminal/" + terminalId + "/lastTransaction";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .POST(HttpRequest.BodyPublishers.noBody())
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            string terminalId = "<your-terminal-id>";
            string apiUrl = $"https://demo-api.westpay.se/in-store/api/v1/terminal/{terminalId}/lastTransaction";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.PostAsync(apiUrl, null);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def last_transaction():
        terminal_id = '<your-terminal-id>'
        api_url = f'https://demo-api.westpay.se/in-store/api/v1/terminal/{terminal_id}/lastTransaction'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>'
        }

        response = requests.post(api_url, headers=headers)

        if response.status_code == 201:
            print('Last transaction:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    last_transaction()
  javascript: |
    const fetch = require('node-fetch');

    async function lastTransaction() {
      const terminalId = '<your-terminal-id>';
      const apiUrl = `https://demo-api.westpay.se/in-store/api/v1/terminal/${terminalId}/lastTransaction`;

      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>'
        }
      });

      const data = await response.json();
      console.log('Last transaction:', data);
    }

    lastTransaction();
response: |
  {
    "onlineAPIRefId": "23179040000954"
  }
```



### Transaction Report {#transaction-report-frontend-content-docs-online-api-reporting-transaction-report-md}

**Source:** `frontend/content/docs/online-api/reporting/transaction-report.md`
**Description:** Retrieve a list of transactions for a terminal within a date range

```yaml
title: "Transaction Report"
lastUpdated: "2026-03-25"
description: "Retrieve a list of transactions for a terminal within a date range"
type: "api-endpoint"
method: "GET"
endpoint: "/in-store/api/v1/terminal/{terminalId}/transactionReport"
pathParameters:
  - name: terminalId
    type: string
    required: true
    description: "The ID of the terminal to retrieve the report for."
queryParameters:
  - name: startDate
    type: string
    required: true
    description: "Report start date and time in UTC ISO 8601 format (e.g. '2025-01-01T00:00:00.000Z')."
  - name: endDate
    type: string
    required: true
    description: "Report end date and time in UTC ISO 8601 format (e.g. '2025-01-02T23:59:59.999Z')."
statusCodes:
  - code: 200
    description: "Transaction report retrieved successfully."
  - code: 400
    description: "Bad request. Check that startDate and endDate are valid ISO 8601 UTC strings."
  - code: 401
    description: "Unauthorized. Ensure your bearer token and subscription key are valid."
  - code: 409
    description: "Conflict."
  - code: 422
    description: "Unprocessable entity. The terminal or date range could not be resolved."
notes:
  - "All timestamps in the response (`transDate`) are returned in UTC."
  - "The `transactionType` field is an integer enum — use the [Metadata](../metadata) endpoint to retrieve the full list of values."
examples:
  curl: |
    curl -X 'GET' \
      'https://demo-api.westpay.se/in-store/api/v1/terminal/<terminalId>/transactionReport?startDate=2025-01-01T00%3A00%3A00.000Z&endDate=2025-01-02T23%3A59%3A59.999Z' \
      -H 'accept: application/json' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>'
  java: |
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.net.URLEncoder;
    import java.nio.charset.StandardCharsets;

    public class Main {
        public static void main(String[] args) throws Exception {
            String terminalId = "<your-terminal-id>";
            String startDate = URLEncoder.encode("2025-01-01T00:00:00.000Z", StandardCharsets.UTF_8);
            String endDate = URLEncoder.encode("2025-01-02T23:59:59.999Z", StandardCharsets.UTF_8);
            String apiUrl = "https://demo-api.westpay.se/in-store/api/v1/terminal/" + terminalId
                    + "/transactionReport?startDate=" + startDate + "&endDate=" + endDate;
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            HttpClient httpClient = HttpClient.newBuilder().build();
            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create(apiUrl))
                    .header("accept", "application/json")
                    .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .GET()
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());
            System.out.println("Response: " + response.body());
        }
    }
  csharp: |
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;
    using System.Web;

    class Program
    {
        static async Task Main(string[] args)
        {
            string terminalId = "<your-terminal-id>";
            string startDate = HttpUtility.UrlEncode("2025-01-01T00:00:00.000Z");
            string endDate = HttpUtility.UrlEncode("2025-01-02T23:59:59.999Z");
            string apiUrl = $"https://demo-api.westpay.se/in-store/api/v1/terminal/{terminalId}/transactionReport?startDate={startDate}&endDate={endDate}";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "application/json");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                var response = await httpClient.GetAsync(apiUrl);
                var content = await response.Content.ReadAsStringAsync();
                Console.WriteLine("Response: " + content);
            }
        }
    }
  python: |
    import requests

    def transaction_report():
        terminal_id = '<your-terminal-id>'
        api_url = f'https://demo-api.westpay.se/in-store/api/v1/terminal/{terminal_id}/transactionReport'
        headers = {
            'accept': 'application/json',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>'
        }
        params = {
            'startDate': '2025-01-01T00:00:00.000Z',
            'endDate': '2025-01-02T23:59:59.999Z'
        }

        response = requests.get(api_url, params=params, headers=headers)

        if response.status_code == 200:
            print('Transaction report:', response.json())
        else:
            print('Request failed. Status code:', response.status_code)

    transaction_report()
  javascript: |
    const fetch = require('node-fetch');

    async function transactionReport() {
      const terminalId = '<your-terminal-id>';
      const params = new URLSearchParams({
        startDate: '2025-01-01T00:00:00.000Z',
        endDate: '2025-01-02T23:59:59.999Z'
      });
      const apiUrl = `https://demo-api.westpay.se/in-store/api/v1/terminal/${terminalId}/transactionReport?${params}`;

      const response = await fetch(apiUrl, {
        method: 'GET',
        headers: {
          'accept': 'application/json',
          'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
          'Authorization': 'Bearer <access-token>'
        }
      });

      const data = await response.json();
      console.log('Transaction report:', data);
    }

    transactionReport();
response: |
  {
    "transactionList": [
      {
        "transDate": "2025-01-01T10:05:00Z",
        "transactionType": 1,
        "amount": 100.00,
        "extra": null,
        "cashBack": null,
        "reference": "23179040000954",
        "authCode": "ABC123",
        "hostResponse": "00",
        "institution": "Visa",
        "batch": "001",
        "cardName": "Visa"
      },
      {
        "transDate": "2025-01-01T14:20:00Z",
        "transactionType": 2,
        "amount": 50.00,
        "extra": null,
        "cashBack": null,
        "reference": "23179040000955",
        "authCode": "DEF456",
        "hostResponse": "00",
        "institution": "Mastercard",
        "batch": "001",
        "cardName": "Mastercard"
      }
    ]
  }
```



### Error Handling {#error-handling-frontend-content-docs-online-api-error-handling-md}

**Source:** `frontend/content/docs/online-api/error-handling.md`
**Description:** How to handle errors returned by the Westpay Online API

```yaml
title: "Error Handling"
lastUpdated: "2023-06-30"
description: "How to handle errors returned by the Westpay Online API"
type: "page"
```

## HTTP Status Codes

The Online API uses standard HTTP status codes to indicate the outcome of a request.

| Code | Meaning |
|---|---|
| `200 OK` | Request succeeded. |
| `201 Created` | Resource was successfully created (e.g. a payment request was submitted). |
| `400 Bad Request` | The request was malformed or validation failed. Check your request body and parameters. |
| `401 Unauthorized` | Authentication failed. Ensure your bearer token and subscription key are valid and not expired. |
| `404 Not Found` | The requested resource could not be found (e.g. unknown terminal ID or reference). |
| `409 Conflict` | A conflict occurred, such as a duplicate reference ID. |
| `422 Unprocessable Entity` | The server understood the request but could not process it due to semantic errors in the payload. |
| `500 Internal Server Error` | An unexpected error occurred on the server. Retry after a short delay. |

## Error Response Format

When an error occurs, the API returns a JSON body with details:

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "The field 'amount' must be greater than zero.",
  "traceId": "00-abc123-def456-00"
}
```

## Common Error Scenarios

### 401 Unauthorized

This occurs when:
- The `Authorization: Bearer <token>` header is missing or contains an expired token.
- The `Ocp-Apim-Subscription-Key` header is missing or incorrect.

**Resolution**: Re-authenticate to obtain a fresh access token.

### 400 Bad Request

Typically caused by:
- Missing required fields in the request body.
- Incorrect data types (e.g. sending a string where a number is expected).
- Invalid parameter values (e.g. a negative amount).

**Resolution**: Review the endpoint documentation for the required parameters and their types.

### 404 Not Found

Occurs when:
- The `terminalId` or `reference` does not exist or is not associated with your merchant account.

**Resolution**: Verify the terminal ID or reference and ensure the terminal is linked to your account.

### 422 Unprocessable Entity

The request was syntactically valid but could not be processed, for example when a cancel request references a transaction that has already been settled.

**Resolution**: Check the business rules described in each endpoint's documentation.

## Retry Strategy

For `5xx` errors, implement an exponential backoff retry strategy:

1. Wait 1 second, retry.
2. Wait 2 seconds, retry.
3. Wait 4 seconds, retry.
4. If still failing, alert your on-call engineer.

Do not retry `4xx` errors automatically — these indicate a client-side issue that must be fixed before retrying.

### Features {#features-frontend-content-docs-online-api-features-index-md}

**Source:** `frontend/content/docs/online-api/features/index.md`
**Description:** Additional features available in the Westpay Online API

```yaml
title: "Features"
lastUpdated: "2023-06-30"
description: "Additional features available in the Westpay Online API"
type: "page"
```

## Card Number Alias (CNA)

The Card Number Alias (CNA) feature allows merchants to store a token that represents a customer's card, instead of storing the actual Primary Account Number (PAN). This enables scenarios such as:

- **Recurring payments** — Charge a customer's card on a schedule without requiring them to present the card each time.
- **Loyalty programmes** — Link a card token to a customer profile for rewards tracking.
- **Saved cards** — Allow customers to use a previously registered card for faster checkout.

### How It Works

1. During the first transaction, the terminal captures the card details and returns a `cardAlias` in the response.
2. Store the `cardAlias` securely in your system — **never store the raw PAN**.
3. For subsequent transactions, include the `cardAlias` in the request instead of requiring the customer to present their card again.

### Security

- The `cardAlias` is a non-sensitive token — it cannot be used to reconstruct the original PAN.
- Westpay handles all PCI DSS compliance for card data storage; you are only responsible for protecting the alias.
- Aliases are scoped to your merchant account and cannot be used across different merchants.

### Availability

CNA must be enabled for your merchant account before use. Contact your Westpay account manager to enable this feature.

---

## Additional Features

More features will be documented here as they become available. Contact **support@westpay.se** if you have questions about a specific capability.

### FAQ {#faq-frontend-content-docs-online-api-faq-md}

**Source:** `frontend/content/docs/online-api/faq.md`
**Description:** Frequently asked questions about the Westpay Online API from an ECR integration perspective

```yaml
title: "FAQ"
lastUpdated: "2026-03-22"
description: "Frequently asked questions about the Westpay Online API from an ECR integration perspective"
type: "page"
```

## Frequently Asked Questions

Common questions from ECR developers integrating with the Westpay Online API.

<details class="faq-item">
  <summary>
    <span class="faq-icon">1</span>
    Is the Online API a server-to-server solution?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

Yes. The Online API is a **server-to-server solution**. All requests originate from your ECR backend and travel over HTTPS directly to the Westpay API gateway — no browser, no end-user client, no SDK on the terminal side is involved in the request path.

This means your integration must run from a trusted back-end process that securely holds:
- A short-lived **Bearer token** (JWT) issued by the identity provider
- A **subscription key** (`Ocp-Apim-Subscription-Key`) issued per merchant account

Never expose either credential in a client-side application or POS UI.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">2</span>
    Do I need to poll for the payment result, or will the API push it to me?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

The Online API uses a **push-based model via SignalR (WebSocket)**. Your POS Terminal app connects to the SignalR Hub and receives a real-time notification the moment the cardholder completes or declines the transaction — no polling required.

As a safety net, the [Retrieve Payment Request](/docs/online-api/transaction-requests/retrieve-payment-request) endpoint is always available. We strongly recommend:

- Persisting the `onlineAPIRefId` returned when you create a payment request
- Falling back to a polling call if the WebSocket connection drops unexpectedly

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">3</span>
    What happens if our server loses the connection mid-transaction?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

The terminal continues processing independently — a dropped connection on your side does **not** cancel or interrupt the cardholder's transaction.

To recover the result:

1. Call [Retrieve Payment Request](/docs/online-api/transaction-requests/retrieve-payment-request) using the `onlineAPIRefId` you stored at creation time
2. Use the returned status (`Approved`, `Declined`, `Cancelled`, etc.) to drive your ECR logic

Always store the `onlineAPIRefId` immediately and durably after a successful create call — it is your single recovery handle.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">4</span>
    Can a single merchant subscription manage multiple terminals simultaneously?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

Yes. One subscription key can target any terminal that belongs to the associated merchant account. Each request identifies its destination via the **Terminal ID (TID)**, so you can run parallel sessions across different terminals from the same backend service.

The key constraint is **one active payment request per terminal at a time**. Sending a second request to a terminal that is already busy returns a conflict error. Your ECR should track per-terminal state and queue or reject new requests accordingly.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">5</span>
    Can we use a single long-lived token, or must we refresh credentials regularly?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

Authentication uses **two separate credentials** with different lifetimes:

| Credential | Header | Lifetime | Notes |
|---|---|---|---|
| Bearer token (JWT) | `Authorization` | Short-lived | Must be refreshed before expiry |
| Subscription key | `Ocp-Apim-Subscription-Key` | Stable | Rotate only when compromised |

Long-lived Bearer tokens are not supported for security reasons. We recommend building a token-refresh routine into your ECR backend that proactively obtains a new JWT before the current one expires — rather than waiting for a `401` response mid-transaction.

See [Getting Started](/docs/online-api/getting-started) for the full authentication flow.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">6</span>
    We went live with separate credentials per merchant. How do we migrate to a single shared set for all future customers?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

The TID in each request already identifies the owning merchant, so per-merchant credentials are not required by design. Migrating is straightforward:

1. **Contact Westpay** to provision a single shared subscription key covering all your merchant accounts
2. **For each live merchant** — swap to the new key, verify a test transaction, then revoke the old key
3. **All new merchants** onboard automatically under the shared credentials going forward

Keep old keys active until production traffic is confirmed on the new key before revoking them.

  </div>
</details>
