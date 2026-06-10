# Westpay Access API 2.0 Reference

Use this when implementing terminal ID allocation, terminal information lookup, terminal package lookup, or terminal create/update flows through Access API 2.0.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- Base paths from the docs: demo `https://demo-api.westpay.se/access/v2`; production `https://api.westpay.se/access/v2`.
- All requests require `Authorization: Bearer <access-token>` and `Ocp-Apim-Subscription-Key: <merchant-subscription-key>` unless a source document states otherwise.

## Table of contents

- [Getting Started](#getting-started-frontend-content-docs-access-v2-getting-started-md) - `frontend/content/docs/access-v2/getting-started.md` - Welcome to Westpay AB's Access API 2.0 integration guide
- [Environments](#environments-frontend-content-docs-access-v2-environments-md) - `frontend/content/docs/access-v2/environments.md` - Demo and production environment endpoints for Access API 2.0
- [TID Handling](#tid-handling-frontend-content-docs-access-v2-tid-handling-index-md) - `frontend/content/docs/access-v2/tid-handling/index.md` - Terminal ID allocation and management for ECR integration
- [Get Terminal Id Request](#get-terminal-id-request-frontend-content-docs-access-v2-tid-handling-get-terminal-id-request-md) - `frontend/content/docs/access-v2/tid-handling/get-terminal-id-request.md` - Service to provide free terminalId for storeId and ecrId
- [Terminal Management](#terminal-management-frontend-content-docs-access-v2-terminal-management-index-md) - `frontend/content/docs/access-v2/terminal-management/index.md` - Manage terminal information, packages, and configurations
- [Get Terminal Information](#get-terminal-information-frontend-content-docs-access-v2-terminal-management-get-terminal-information-md) - `frontend/content/docs/access-v2/terminal-management/get-terminal-information.md` - Get filtered information about your terminal population
- [Get Terminal Packages](#get-terminal-packages-frontend-content-docs-access-v2-terminal-management-get-terminal-packages-md) - `frontend/content/docs/access-v2/terminal-management/get-terminal-packages.md` - Returns available terminal update packages for a given customerId and model
- [Terminal Create & Update](#terminal-create-update-frontend-content-docs-access-v2-terminal-management-terminal-create-update-md) - `frontend/content/docs/access-v2/terminal-management/terminal-create-update.md` - Creates a terminal update with package content retrieved from the Get Packages API
- [Error Handling](#error-handling-frontend-content-docs-access-v2-error-handling-md) - `frontend/content/docs/access-v2/error-handling.md` - HTTP response codes and error formats for Access API 2.0
- [FAQ](#faq-frontend-content-docs-access-v2-faq-md) - `frontend/content/docs/access-v2/faq.md` - Frequently asked questions about the Westpay Access API V2 — focused on TID handling and terminal information

## Endpoint and action index

| Method | Endpoint / action | Document | Source |
|---|---|---|---|
| `POST` | `/getTerminalId` | Get Terminal Id Request | `frontend/content/docs/access-v2/tid-handling/get-terminal-id-request.md` |
| `POST` | `/getTerminalInfo` | Get Terminal Information | `frontend/content/docs/access-v2/terminal-management/get-terminal-information.md` |
| `GET` | `/terminal/getPackages/{customerId}/{model}` | Get Terminal Packages | `frontend/content/docs/access-v2/terminal-management/get-terminal-packages.md` |
| `POST` | `/terminal/createUpdate` | Terminal Create & Update | `frontend/content/docs/access-v2/terminal-management/terminal-create-update.md` |

## Source documents

### Getting Started {#getting-started-frontend-content-docs-access-v2-getting-started-md}

**Source:** `frontend/content/docs/access-v2/getting-started.md`
**Description:** Welcome to Westpay AB's Access API 2.0 integration guide

```yaml
title: "Getting Started"
lastUpdated: "2023-08-18"
description: "Welcome to Westpay AB's Access API 2.0 integration guide"
type: "page"
```

Welcome to Westpay AB's Access API 2.0 integration guide, designed to streamline your onboarding experience and enhance day-to-day operational efficiency. Our external API offers seamless access to essential services, including requesting Westpay terminal IDs via our REST service.

## Developer-Friendly Integration

We prioritize a developer-friendly approach to integration, making it effortless to incorporate Westpay's services into your systems. Our comprehensive API documentation provides clear instructions, endpoint details, and code examples for quick and smooth integration. We support various programming languages, enabling your developers to work in a familiar environment.

## Efficiency Boost for Daily Operations

By integrating Westpay's API, you'll supercharge your daily operations. Seamlessly request terminal IDs through our REST service, eliminating manual processes and reducing potential errors. Enjoy real-time responses that empower you to swiftly allocate terminal IDs to your outlets. This integration facilitates faster merchant onboarding, enhances customer experiences, and optimizes your overall operational workflow.

## Getting Started

1. **Access Documentation** — Begin by reviewing our API documentation, available at api.westpay.com/docs. Familiarize yourself with endpoints, request/response formats, and authentication methods.

2. **API Key Setup** — Obtain your API credentials by logging into your Westpay account. Generate an API key from the Developer Console to authenticate your requests securely.

3. **Explore Endpoints** — Our API offers a range of endpoints to cater to your needs. For terminal ID requests, utilize the `/terminals` endpoint with appropriate parameters.

4. **Sample Code** — Accelerate your integration with sample code snippets provided in multiple programming languages. Adapt these examples to your preferred development environment.

5. **Demo Environment** — Before deploying to your production environment, take advantage of our demo environment for rigorous testing and debugging.

## Support and Assistance

We're here to ensure your integration experience is smooth and successful. If you encounter any challenges or have questions, our dedicated support team is ready to assist you. Reach out to us at **support@westpay.se**.

Embrace innovation, enhance efficiency, and elevate your business with Westpay AB's developer-friendly **Access API 2.0 integration**. Start integrating today for a more streamlined and effective operational journey.

### Environments {#environments-frontend-content-docs-access-v2-environments-md}

**Source:** `frontend/content/docs/access-v2/environments.md`
**Description:** Demo and production environment endpoints for Access API 2.0

```yaml
title: "Environments"
lastUpdated: "2023-08-18"
description: "Demo and production environment endpoints for Access API 2.0"
type: "page"
```

Welcome to the Westpay Access API 2.0 Environments Page! Here, merchants can evaluate their integration and conduct user acceptance testing in our dedicated demo environment. This page provides essential information for a seamless onboarding experience onto the Westpay terminal, ensuring a high level of efficiency and reliability.

## Demo Environment

Merchants are encouraged to initiate their integration journey by utilizing our demo environment. The demo environment endpoint is as follows:

- **Endpoint:** `https://demo-api.westpay.se/access/v2`
- **Swagger Documentation:** [Demo Environment Swagger](https://demo-api.westpay.se/access/swagger/index.html)

In this environment, merchants can explore the functionality of the Access API 2.0, simulate transactions, and perform rigorous testing to validate their integration. It is an invaluable step towards achieving a robust and well-integrated solution.

## Getting Started

Before merchants engage with the Access API 2.0 integration, it is essential to obtain the required authentication credentials from Westpay. This includes an **Authentication Token** and an **API key**. Please reach out to our dedicated support team to request these credentials, enabling you to securely access and utilize the API.

## Production Environment

- **Endpoint:** `https://api.westpay.se/access/v2`
- **Note:** Swagger documentation for the production environment is not publicly available.

Transitioning to the production environment allows merchants to offer a seamless payment experience to their customers. It is recommended to perform thorough testing in the demo environment before migrating to production to ensure a smooth transition.

## Authentication

All API requests require two authentication credentials:

- The provided **`access-token`** should be used for all API requests in the **Authorization** header as the Bearer token.
- The provided **`merchant-subscription-key`** should be used for all API requests in the **Ocp-Apim-Subscription-Key** header.

### Example Headers

```bash
Authorization: Bearer <access-token>
Ocp-Apim-Subscription-Key: <merchant-subscription-key>
```

For any queries or assistance, please don't hesitate to contact our support team at **support@westpay.se**. We look forward to partnering with you on your journey towards a more efficient payment ecosystem.

### TID Handling {#tid-handling-frontend-content-docs-access-v2-tid-handling-index-md}

**Source:** `frontend/content/docs/access-v2/tid-handling/index.md`
**Description:** Terminal ID allocation and management for ECR integration

```yaml
title: "TID Handling"
lastUpdated: "2023-06-30"
description: "Terminal ID allocation and management for ECR integration"
type: "page"
```

The TID (Terminal ID) Handling service facilitates the allocation of unique terminal identifiers for your ECR (Electronic Cash Register) integration. This is a critical first step in connecting your payment terminals to the Westpay network.

## Overview

The TID handling process follows this flow:

1. **Merchant onboards stores** as sub-customers in the Westpay Access Portal
2. **Merchant requests terminals** through the portal for each store
3. **ECR application calls** `POST /getTerminalId` service
4. **Provides store ID and ECR ID** to obtain a unique Terminal ID

![TID Handling Call Flow](/diagrams/access-v2/tid-handling-flow.svg)

<!-- chatbot-context
TID Handling Call Flow (hidden, for AI assistant use):
Actors (left to right): Gateway, Terminal, ECR, API Backend. Gateway and Terminal are Westpay-managed infrastructure.

Step 1 — ECR → API Backend: The ECR calls POST /getTerminalId with a JSON body containing storeId (e.g. "STORE1") and ecrId (e.g. "KAS001"). This requests allocation of a free terminal ID for that store/ECR lane combination.

Step 2 — API Backend → ECR (response): The API returns 200 OK with a JSON body containing terminalId (e.g. "60001001") and password (e.g. "000000"). These credentials are used to configure the physical terminal.

Step 3 — ECR → Terminal (ECL REQUEST): The ECR sends a LoginToTerminal request to the physical terminal over the ECL protocol, passing TerminalId = "60001001", OperatorId = "cashier_1", WorkstationId = "KAS001", StoreId = "STORE1".

Step 4 — Terminal → Gateway (SPDH): The terminal initiates a DoLogon call to the Westpay Gateway over the SPDH protocol. It calls txnEngine.GetAuthHosts() and WriteString(LogicalTerminalId) to complete the logon and register itself with the payment network.

The Gateway and Terminal steps (3 and 4) are handled entirely by Westpay infrastructure — the ECR developer only needs to implement steps 1 and 2.
-->

The returned Terminal ID and password are used to configure the physical payment terminal for that specific ECR location.

## When to Use TID Handling

Use the TID handling endpoints when:

- Setting up a new store location with Westpay terminals
- Adding additional ECR lanes to an existing store
- Replacing a terminal that needs a new Terminal ID
- Automating your terminal onboarding workflow

## Authentication Requirements

All TID handling endpoints require both:

- `Authorization: Bearer <access-token>` header
- `Ocp-Apim-Subscription-Key: <merchant-subscription-key>` header

Contact Westpay support at **support@westpay.se** to obtain your credentials.

## Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/getTerminalId` | POST | Allocate a free terminal ID for a store + ECR combination |

### Get Terminal Id Request {#get-terminal-id-request-frontend-content-docs-access-v2-tid-handling-get-terminal-id-request-md}

**Source:** `frontend/content/docs/access-v2/tid-handling/get-terminal-id-request.md`
**Description:** Service to provide free terminalId for storeId and ecrId

```yaml
title: "Get Terminal Id Request"
lastUpdated: "2023-06-30"
description: "Service to provide free terminalId for storeId and ecrId"
type: "api-endpoint"
method: "POST"
endpoint: "/getTerminalId"
bodyParameters:
  - name: storeId
    type: string
    required: true
    description: "Store Id, The id is used when you on-board store in the westpay access portal."
  - name: ecrId
    type: string
    required: true
    description: "ECR Id, The id is used to uniquely identify specific ECR in your store."
statusCodes:
  - code: 200
    description: "Get terminalId request was successful."
  - code: 400
    description: "Bad request format or validation failed for incorrect data formats."
  - code: 401
    description: "Request requires authentication, and the provided credentials are either missing, invalid, or insufficient. Send a valid merchant access token (Bearer) issued by Westpay in the Authorization header."
  - code: 404
    description: "If request cannot find data for provided data."
  - code: 422
    description: "Indicates that the server understands the request but cannot process it due to semantic errors or invalid data in the request payload."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/access/v2/getTerminalId' \
      -H 'accept: text/plain' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "storeId": "<your storeId>",
      "ecrId": "<associated ecrId>"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.io.IOException;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.net.http.HttpResponse.BodyHandlers;

    public class Main {
        public static void main(String[] args) {
            getTerminalIdAsync();
        }

        static void getTerminalIdAsync() {
            String apiUrl = "https://demo-api.westpay.se/access/v2/getTerminalId";
            String merchantSubscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            RequestData requestData = new RequestData("<your storeId>", "<associated ecrId>");

            HttpClient httpClient = HttpClient.newBuilder().build();

            try {
                ObjectMapper objectMapper = new ObjectMapper();
                String requestBody = objectMapper.writeValueAsString(requestData);

                HttpRequest request = HttpRequest.newBuilder()
                        .uri(URI.create(apiUrl))
                        .header("accept", "text/plain")
                        .header("Ocp-Apim-Subscription-Key", merchantSubscriptionKey)
                        .header("Authorization", "Bearer " + accessToken)
                        .header("Content-Type", "application/json")
                        .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                        .build();

                HttpResponse<String> response = httpClient.send(request, BodyHandlers.ofString());

                if (response.statusCode() == 200) {
                    String responseBody = response.body();
                    System.out.println("API response: " + responseBody);
                } else {
                    System.out.println("API request failed. Status code: " + response.statusCode());
                }
            } catch (IOException | InterruptedException e) {
                System.out.println("An error occurred: " + e.getMessage());
            }
        }

        static class RequestData {
            private String storeId;
            private String ecrId;

            public RequestData(String storeId, String ecrId) {
                this.storeId = storeId;
                this.ecrId = ecrId;
            }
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
            await GetTerminalIdAsync();
        }

        static async Task GetTerminalIdAsync()
        {
            string apiUrl = "https://demo-api.westpay.se/access/v2/getTerminalId";
            string merchantSubscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new
            {
                storeId = "<your storeId>",
                ecrId = "<associated ecrId>"
            };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "text/plain");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", merchantSubscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                try
                {
                    var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);

                    if (response.IsSuccessStatusCode)
                    {
                        var responseContent = await response.Content.ReadAsStringAsync();
                        Console.WriteLine("API response: " + responseContent);
                    }
                    else
                    {
                        Console.WriteLine("API request failed. Status code: " + response.StatusCode);
                    }
                }
                catch (HttpRequestException ex)
                {
                    Console.WriteLine("An error occurred: " + ex.Message);
                }
            }
        }
    }
  python: |
    import requests

    def get_terminal_id():
        api_url = 'https://demo-api.westpay.se/access/v2/getTerminalId'
        merchant_subscription_key = '<merchant-subscription-key>'
        access_token = '<access-token>'

        request_data = {
            'storeId': '<your storeId>',
            'ecrId': '<associated ecrId>'
        }

        headers = {
            'accept': 'text/plain',
            'Ocp-Apim-Subscription-Key': merchant_subscription_key,
            'Authorization': f'Bearer {access_token}',
            'Content-Type': 'application/json'
        }

        try:
            response = requests.post(api_url, json=request_data, headers=headers)

            if response.status_code == 200:
                print('API response:', response.text)
            else:
                print('API request failed. Status code:', response.status_code)
        except requests.RequestException as e:
            print('An error occurred:', e)

    get_terminal_id()
  javascript: |
    const axios = require('axios');

    async function getTerminalIdAsync() {
      const apiUrl = 'https://demo-api.westpay.se/access/v2/getTerminalId';
      const merchantSubscriptionKey = '<merchant-subscription-key>';
      const accessToken = '<access-token>';

      const requestData = {
        storeId: '<your storeId>',
        ecrId: '<associated ecrId>',
      };

      const headers = {
        accept: 'text/plain',
        'Ocp-Apim-Subscription-Key': merchantSubscriptionKey,
        Authorization: 'Bearer ' + accessToken,
        'Content-Type': 'application/json',
      };

      try {
        const response = await axios.post(apiUrl, requestData, { headers });

        if (response.status === 200) {
          console.log('API response:', response.data);
        } else {
          console.log('API request failed. Status code:', response.status);
        }
      } catch (error) {
        console.log('An error occurred:', error.message);
      }
    }

    getTerminalIdAsync();
response: |
  {
      "terminalId": "<allocated terminalId>",
      "password": "<password>"
  }
```

## TID (Terminal ID) Handling

A TID (Terminal ID) handling service facilitates the allocation of unique terminal identifiers for merchant stores and specific ECR devices. Merchants initiate the process by onboarding their stores as sub-customers under a parent customer account in the Westpay Access portal. Subsequently, merchants can request a certain number of terminals for the sub-customer account through the portal. The merchant then utilizes the POST /getTerminalIds service within their ECR application to obtain a terminal ID. This terminal ID is assigned to the provided ECR ID after submitting the corresponding store ID and ECR ID, enabling effective TID management and allocation.

![TID Handling — Get Terminal ID Flow](/diagrams/access-v2/tid-handling-flow.svg)

<!-- chatbot-context
TID Handling — Get Terminal ID Flow (hidden, for AI assistant use):
This diagram illustrates the end-to-end flow for obtaining and assigning a Terminal ID (TID) using the POST /getTerminalIds service.

Actors involved:
- Merchant / Store Admin: Manages store onboarding and terminal requests via the Westpay Access portal.
- Westpay Access Portal: The web-based portal where merchants onboard stores as sub-customers and request terminal allocations.
- ECR Application: The merchant's Electronic Cash Register software that calls the API.
- Westpay Access API (POST /getTerminalId): The backend service that allocates a free TID.

Flow steps:
1. Merchant logs into the Westpay Access portal and onboards their store as a sub-customer under the parent customer account.
2. Merchant requests a number of terminals for the sub-customer (store) account through the portal, which pre-allocates TIDs in the system.
3. At runtime, the ECR application sends a POST /getTerminalId request with a JSON body containing storeId (the store's unique identifier from the portal) and ecrId (the unique identifier for the specific ECR device/lane).
4. The Westpay Access API looks up a free, pre-allocated TID associated with the given storeId and assigns it to the provided ecrId.
5. The API responds with 200 OK containing terminalId (the allocated Terminal ID, e.g. "60001001") and password (the terminal credential, e.g. "000000").
6. The ECR application stores the returned terminalId and password to configure and authenticate the physical payment terminal for that specific store and ECR lane.

Key points for developers:
- The storeId must match the identifier used when onboarding the store in the Westpay Access portal.
- Each ecrId can only be assigned one TID; repeat calls with the same ecrId return the already-assigned TID.
- Sufficient terminals must be requested in the portal before calling this API — a 404 or 422 response typically indicates no free TIDs remain for the store.
-->

### Terminal Management {#terminal-management-frontend-content-docs-access-v2-terminal-management-index-md}

**Source:** `frontend/content/docs/access-v2/terminal-management/index.md`
**Description:** Manage terminal information, packages, and configurations

```yaml
title: "Terminal Management"
lastUpdated: "2023-11-28"
description: "Manage terminal information, packages, and configurations"
type: "page"
```

The Terminal Management API provides endpoints to query terminal information, retrieve available software packages, and create or update terminal configurations. These APIs are designed for merchants who need programmatic control over their Westpay terminal fleet.

## Overview

Terminal management operations allow you to:

- **Query terminal information** — Filter and retrieve detailed information about your terminal population
- **Get available packages** — List software packages available for specific terminal models
- **Create and update configurations** — Apply software package updates to specific terminals by serial number

## Authentication

All terminal management endpoints require both authentication headers:

```bash
Authorization: Bearer <access-token>
Ocp-Apim-Subscription-Key: <merchant-subscription-key>
```

## Base URL

| Environment | Base URL |
|-------------|----------|
| Demo | `https://demo-api.westpay.se/access/v2` |
| Production | `https://api.westpay.se/access/v2` |

## Available Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/getTerminalInfo` | POST | Get filtered terminal information |
| `/terminal/getPackages/{customerId}/{model}` | GET | Get available packages for a model |
| `/terminal/createUpdate` | POST | Create or update terminal configurations |

### Get Terminal Information {#get-terminal-information-frontend-content-docs-access-v2-terminal-management-get-terminal-information-md}

**Source:** `frontend/content/docs/access-v2/terminal-management/get-terminal-information.md`
**Description:** Get filtered information about your terminal population

```yaml
title: "Get Terminal Information"
lastUpdated: "2023-11-28"
description: "Get filtered information about your terminal population"
type: "api-endpoint"
method: "POST"
endpoint: "/getTerminalInfo"
bodyParameters:
  - name: customerId
    type: number
    required: false
    description: "Customer ID. Can be found in the URL of the customer page: /OnBoarding/ModifyCustomer?id=%"
  - name: storeId
    type: string
    required: false
    description: "Custom identifier used when on-boarding the store."
  - name: model
    type: string
    required: false
    description: "Terminal model name (e.g., C100)."
  - name: isActive
    type: boolean
    required: false
    description: "Filter by terminal active status."
  - name: lastTransactionTime
    type: "string (ISO 8601)"
    required: false
    description: "Filter terminals by last transaction date/time."
  - name: firstTransactionTime
    type: "string (ISO 8601)"
    required: false
    description: "Filter terminals by first transaction date/time."
statusCodes:
  - code: 200
    description: "Terminal information retrieved successfully."
  - code: 400
    description: "Bad request format or validation failed."
  - code: 401
    description: "Unauthorized — missing or invalid authentication credentials."
  - code: 404
    description: "No resources found for the provided filters."
  - code: 422
    description: "Unprocessable entity — semantic errors in the request."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/access/v2/getTerminalInfo' \
      -H 'accept: text/plain' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "customerId": 0,
      "storeId": "string",
      "model": "string",
      "isActive": true,
      "lastTransactionTime": "2024-10-10T09:14:04.690Z",
      "firstTransactionTime": "2024-10-10T09:14:04.690Z"
    }'
  java: |
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.io.IOException;
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.net.http.HttpResponse.BodyHandlers;

    public class Main {
        public static void main(String[] args) {
            getTerminalInfoAsync();
        }

        static void getTerminalInfoAsync() {
            String apiUrl = "https://demo-api.westpay.se/access/v2/getTerminalInfo";
            String subscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            RequestData requestData = new RequestData(
                    0,
                    "string",
                    "2024-10-10T09:14:04.690Z",
                    "2024-10-10T09:14:04.690Z",
                    "string",
                    true
            );

            HttpClient httpClient = HttpClient.newBuilder().build();

            try {
                ObjectMapper objectMapper = new ObjectMapper();
                String requestBody = objectMapper.writeValueAsString(requestData);

                HttpRequest request = HttpRequest.newBuilder()
                        .uri(URI.create(apiUrl))
                        .header("accept", "text/plain")
                        .header("Ocp-Apim-Subscription-Key", subscriptionKey)
                        .header("Authorization", "Bearer " + accessToken)
                        .header("Content-Type", "application/json")
                        .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                        .build();

                HttpResponse<String> response = httpClient.send(request, BodyHandlers.ofString());

                if (response.statusCode() == 200) {
                    System.out.println("API response: " + response.body());
                } else {
                    System.out.println("API request failed. Status code: " + response.statusCode());
                }
            } catch (IOException | InterruptedException e) {
                System.out.println("An error occurred: " + e.getMessage());
            }
        }

        static class RequestData {
            private int customerId;
            private String storeId;
            private String lastTransactionTime;
            private String firstTransactionTime;
            private String model;
            private boolean isActive;

            public RequestData(int customerId, String storeId, String lastTransactionTime,
                               String firstTransactionTime, String model, boolean isActive) {
                this.customerId = customerId;
                this.storeId = storeId;
                this.lastTransactionTime = lastTransactionTime;
                this.firstTransactionTime = firstTransactionTime;
                this.model = model;
                this.isActive = isActive;
            }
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
            await GetTerminalInfoAsync();
        }

        static async Task GetTerminalInfoAsync()
        {
            string apiUrl = "https://demo-api.westpay.se/access/v2/getTerminalInfo";
            string subscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            var requestData = new
            {
                customerId = 0,
                storeId = "string",
                lastTransactionTime = "2024-10-10T09:14:04.690Z",
                firstTransactionTime = "2024-10-10T09:14:04.690Z",
                model = "string",
                isActive = true
            };

            using (var httpClient = new HttpClient())
            {
                httpClient.DefaultRequestHeaders.Add("accept", "text/plain");
                httpClient.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", subscriptionKey);
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {accessToken}");

                try
                {
                    var response = await httpClient.PostAsJsonAsync(apiUrl, requestData);

                    if (response.IsSuccessStatusCode)
                    {
                        var responseContent = await response.Content.ReadAsStringAsync();
                        Console.WriteLine("API response: " + responseContent);
                    }
                    else
                    {
                        Console.WriteLine("API request failed. Status code: " + response.StatusCode);
                    }
                }
                catch (HttpRequestException ex)
                {
                    Console.WriteLine("An error occurred: " + ex.Message);
                }
            }
        }
    }
  python: |
    import requests

    def get_terminal_info():
        api_url = 'https://demo-api.westpay.se/access/v2/getTerminalInfo'
        subscription_key = '<merchant-subscription-key>'
        access_token = '<access-token>'

        request_data = {
            'customerId': 0,
            'storeId': 'string',
            'lastTransactionTime': '2024-10-10T09:14:04.690Z',
            'firstTransactionTime': '2024-10-10T09:14:04.690Z',
            'model': 'string',
            'isActive': True
        }

        headers = {
            'accept': 'text/plain',
            'Ocp-Apim-Subscription-Key': subscription_key,
            'Authorization': f'Bearer {access_token}',
            'Content-Type': 'application/json'
        }

        try:
            response = requests.post(api_url, json=request_data, headers=headers)

            if response.status_code == 200:
                print('API response:', response.text)
            else:
                print('API request failed. Status code:', response.status_code)
        except requests.RequestException as e:
            print('An error occurred:', e)

    get_terminal_info()
  javascript: |
    const axios = require('axios');

    async function getTerminalInfo() {
      const apiUrl = 'https://demo-api.westpay.se/access/v2/getTerminalInfo';
      const subscriptionKey = '<merchant-subscription-key>';
      const accessToken = '<access-token>';

      const requestData = {
        customerId: 0,
        storeId: 'string',
        lastTransactionTime: '2024-10-10T09:14:04.690Z',
        firstTransactionTime: '2024-10-10T09:14:04.690Z',
        model: 'string',
        isActive: true
      };

      const headers = {
        accept: 'text/plain',
        'Ocp-Apim-Subscription-Key': subscriptionKey,
        Authorization: 'Bearer ' + accessToken,
        'Content-Type': 'application/json'
      };

      try {
        const response = await axios.post(apiUrl, requestData, { headers });

        if (response.status === 200) {
          console.log('API response:', response.data);
        } else {
          console.log('API request failed. Status code:', response.status);
        }
      } catch (error) {
        console.error('An error occurred:', error.message);
      }
    }

    getTerminalInfo();
response: |
  {
      "terminalInfo": [
          {
              "terminalId": "<filtered terminal id>",
              "parentName": "<filtered parent name>",
              "customerName": "<filtered customer name>",
              "merchantAcquirerReference": "<filtered acquirer reference>",
              "storeId": "<filtered store id>",
              "ecrId": "<filtered ecr id>",
              "serial": "<filtered serial>",
              "model": "<filtered model>",
              "paVersion": "<filtered pa version>",
              "applicationMode": "<filtered application mode>",
              "activatedTime": "<filtered activated time>",
              "lastTransactionTime": "<filtered last transaction time>",
              "currentParameters": "<filtered current parameters>",
              "isDecommissioned": false,
              "decommissionedTime": "<filtered decommissioned time>",
              "isActive": true
          }
      ]
  }
```



### Get Terminal Packages {#get-terminal-packages-frontend-content-docs-access-v2-terminal-management-get-terminal-packages-md}

**Source:** `frontend/content/docs/access-v2/terminal-management/get-terminal-packages.md`
**Description:** Returns available terminal update packages for a given customerId and model

```yaml
title: "Get Terminal Packages"
lastUpdated: "2023-11-28"
description: "Returns available terminal update packages for a given customerId and model"
type: "api-endpoint"
method: "GET"
endpoint: "/terminal/getPackages/{customerId}/{model}"
pathParameters:
  - name: customerId
    type: number
    required: true
    description: "Customer ID. Can be found in the URL of the customer page: /OnBoarding/ModifyCustomer?id=%"
  - name: model
    type: string
    required: true
    description: "Terminal model name. Supported values: C10, C100."
statusCodes:
  - code: 200
    description: "Package list retrieved successfully."
  - code: 400
    description: "Bad request format or invalid path parameters."
  - code: 401
    description: "Unauthorized — missing or invalid authentication credentials."
  - code: 404
    description: "No packages found for the specified customer and model."
  - code: 422
    description: "Unprocessable entity — the model or customerId is invalid."
examples:
  curl: |
    curl -X 'GET' \
      'https://demo-api.westpay.se/access/v2/terminal/getPackages/<customerId>/<model>' \
      -H 'accept: text/plain' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>'
  java: |
    import java.io.IOException;
    import java.net.URI;
    import java.net.URISyntaxException;
    import java.net.http.HttpClient;
    import java.net.http.HttpHeaders;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;

    public class Main {
        public static void main(String[] args) throws URISyntaxException, IOException, InterruptedException {
            String url = "https://demo-api.westpay.se/access/v2/terminal/getPackages/<customerId>/<model>";
            String subscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            HttpClient httpClient = HttpClient.newHttpClient();

            HttpRequest request = HttpRequest.newBuilder()
                    .uri(new URI(url))
                    .header("accept", "text/plain")
                    .header("Ocp-Apim-Subscription-Key", subscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .GET()
                    .build();

            HttpResponse<String> response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

            System.out.println("Status Code: " + response.statusCode());
            System.out.println("Response Body: " + response.body());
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
            string url = "https://demo-api.westpay.se/access/v2/terminal/getPackages/<customerId>/<model>";
            string subscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            using (HttpClient client = new HttpClient())
            {
                client.DefaultRequestHeaders.Add("accept", "text/plain");
                client.DefaultRequestHeaders.Add("Ocp-Apim-Subscription-Key", subscriptionKey);
                client.DefaultRequestHeaders.Add("Authorization", "Bearer " + accessToken);

                HttpResponseMessage response = await client.GetAsync(url);

                if (response.IsSuccessStatusCode)
                {
                    string responseBody = await response.Content.ReadAsStringAsync();
                    Console.WriteLine(responseBody);
                }
                else
                {
                    Console.WriteLine("Error: " + response.StatusCode);
                }
            }
        }
    }
  python: |
    import requests

    url = "https://demo-api.westpay.se/access/v2/terminal/getPackages/<customerId>/<model>"
    subscription_key = "<merchant-subscription-key>"
    access_token = "<access-token>"

    headers = {
        "accept": "text/plain",
        "Ocp-Apim-Subscription-Key": subscription_key,
        "Authorization": "Bearer " + access_token
    }

    response = requests.get(url, headers=headers)

    if response.status_code == 200:
        print(response.text)
    else:
        print("Error:", response.status_code)
  javascript: |
    const url = 'https://demo-api.westpay.se/access/v2/terminal/getPackages/<customerId>/<model>';
    const subscriptionKey = '<merchant-subscription-key>';
    const accessToken = '<access-token>';

    const headers = {
      'accept': 'text/plain',
      'Ocp-Apim-Subscription-Key': subscriptionKey,
      'Authorization': 'Bearer ' + accessToken
    };

    fetch(url, { headers })
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.text();
      })
      .then(responseText => {
        console.log(responseText);
      })
      .catch(error => {
        console.error('There was a problem with your fetch operation:', error);
      });
response: |
  {
      "packageInfo": [
          {
              "id": "<package_id>",
              "timeCreated": "<timeCreated>",
              "timeModified": "<timeModified>",
              "name": "<name>",
              "notes": "<notes>",
              "modelName": "<modelName>",
              "modelId": "<modelId>",
              "category": "<category>",
              "categoryId": "<categoryId>"
          }
      ]
  }
```

## Supported Terminal Models

| Model | Description |
|-------|-------------|
| `C10` | Desktop terminal without a printer |
| `C100` | Mobile terminal suitable for any application |

Replace `<customerId>` and `<model>` in the URL path with the actual values before making the request.

### Terminal Create & Update {#terminal-create-update-frontend-content-docs-access-v2-terminal-management-terminal-create-update-md}

**Source:** `frontend/content/docs/access-v2/terminal-management/terminal-create-update.md`
**Description:** Creates a terminal update with package content retrieved from the Get Packages API

```yaml
title: "Terminal Create & Update"
lastUpdated: "2023-11-28"
description: "Creates a terminal update with package content retrieved from the Get Packages API"
type: "api-endpoint"
method: "POST"
endpoint: "/terminal/createUpdate"
bodyParameters:
  - name: customerId
    type: number
    required: true
    description: "Customer ID. Can be found in the URL of the customer page: /OnBoarding/ModifyCustomer?id=%"
  - name: packageIds
    type: "array of numbers"
    required: true
    description: "Array of package IDs to apply. Retrieve package IDs from the Get Terminal Packages endpoint."
  - name: serialNumbers
    type: "array of strings"
    required: true
    description: "Array of terminal serial numbers that require the update."
statusCodes:
  - code: 200
    description: "Update configuration created successfully. Check isUploadSuccessful per serial number."
  - code: 400
    description: "Bad request format or validation failed."
  - code: 401
    description: "Unauthorized — missing or invalid authentication credentials."
  - code: 404
    description: "No resources found for the provided data."
  - code: 422
    description: "Unprocessable entity — the customerId, packageIds, or serialNumbers are invalid."
examples:
  curl: |
    curl -X 'POST' \
      'https://demo-api.westpay.se/access/v2/terminal/createUpdate' \
      -H 'accept: text/plain' \
      -H 'Ocp-Apim-Subscription-Key: <merchant-subscription-key>' \
      -H 'Authorization: Bearer <access-token>' \
      -H 'Content-Type: application/json' \
      -d '{
      "customerId": 10796,
      "packageIds": [437],
      "serialNumbers": ["1043005005"]
    }'
  java: |
    import java.net.URI;
    import java.net.http.HttpClient;
    import java.net.http.HttpRequest;
    import java.net.http.HttpResponse;
    import java.util.Arrays;
    import java.util.List;
    import java.util.concurrent.CompletableFuture;
    import com.google.gson.Gson;

    public class Main {
        public static void main(String[] args) throws Exception {
            TerminalRequest requestObj = new TerminalRequest(
                10796,
                Arrays.asList(437),
                Arrays.asList("1043005005")
            );

            Gson gson = new Gson();
            String requestBody = gson.toJson(requestObj);

            String subscriptionKey = "<merchant-subscription-key>";
            String accessToken = "<access-token>";

            HttpClient client = HttpClient.newHttpClient();

            HttpRequest request = HttpRequest.newBuilder()
                    .uri(URI.create("https://demo-api.westpay.se/access/v2/terminal/createUpdate"))
                    .header("accept", "text/plain")
                    .header("Ocp-Apim-Subscription-Key", subscriptionKey)
                    .header("Authorization", "Bearer " + accessToken)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();

            CompletableFuture<HttpResponse<String>> responseFuture =
                client.sendAsync(request, HttpResponse.BodyHandlers.ofString());

            responseFuture.thenAccept(response -> {
                System.out.println("Status code: " + response.statusCode());
                System.out.println("Response body: " + response.body());
            });

            responseFuture.join();
        }

        static class TerminalRequest {
            private int customerId;
            private List<Integer> packageIds;
            private List<String> serialNumbers;

            public TerminalRequest(int customerId, List<Integer> packageIds, List<String> serialNumbers) {
                this.customerId = customerId;
                this.packageIds = packageIds;
                this.serialNumbers = serialNumbers;
            }
        }
    }
  csharp: |
    using System;
    using System.Collections.Generic;
    using System.Net.Http;
    using System.Text;
    using System.Text.Json;
    using System.Threading.Tasks;

    class Program
    {
        static async Task Main(string[] args)
        {
            TerminalRequest requestObj = new TerminalRequest
            {
                CustomerId = 10796,
                PackageIds = new List<int> { 437 },
                SerialNumbers = new List<string> { "1043005005" }
            };

            string requestBody = JsonSerializer.Serialize(requestObj);

            string subscriptionKey = "<merchant-subscription-key>";
            string accessToken = "<access-token>";

            using var client = new HttpClient();

            HttpRequestMessage request = new HttpRequestMessage
            {
                RequestUri = new Uri("https://demo-api.westpay.se/access/v2/terminal/createUpdate"),
                Method = HttpMethod.Post,
                Content = new StringContent(requestBody, Encoding.UTF8, "application/json")
            };
            request.Headers.Add("accept", "text/plain");
            request.Headers.Add("Ocp-Apim-Subscription-Key", subscriptionKey);
            request.Headers.Add("Authorization", "Bearer " + accessToken);

            HttpResponseMessage response = await client.SendAsync(request);

            int statusCode = (int)response.StatusCode;
            string responseBody = await response.Content.ReadAsStringAsync();

            Console.WriteLine($"Status code: {statusCode}");
            Console.WriteLine($"Response body: {responseBody}");
        }

        class TerminalRequest
        {
            public int CustomerId { get; set; }
            public List<int> PackageIds { get; set; }
            public List<string> SerialNumbers { get; set; }
        }
    }
  python: |
    import requests
    import json

    def main():
        request_body = {
            "customerId": 10796,
            "packageIds": [437],
            "serialNumbers": ["1043005005"]
        }

        headers = {
            "accept": "text/plain",
            "Ocp-Apim-Subscription-Key": "<merchant-subscription-key>",
            "Authorization": "Bearer <access-token>",
            "Content-Type": "application/json"
        }

        response = requests.post(
            'https://demo-api.westpay.se/access/v2/terminal/createUpdate',
            headers=headers,
            json=request_body
        )

        print(f"Status code: {response.status_code}")
        print(f"Response body: {response.text}")

    if __name__ == "__main__":
        main()
  javascript: |
    const axios = require('axios');

    async function main() {
        const requestBody = {
            customerId: 10796,
            packageIds: [437],
            serialNumbers: ["1043005005"]
        };

        const headers = {
            'accept': 'text/plain',
            'Ocp-Apim-Subscription-Key': '<merchant-subscription-key>',
            'Authorization': 'Bearer <access-token>',
            'Content-Type': 'application/json'
        };

        try {
            const response = await axios.post(
                'https://demo-api.westpay.se/access/v2/terminal/createUpdate',
                requestBody,
                { headers }
            );

            console.log('Status:', response.status);
            console.log('Response:', response.data);
        } catch (error) {
            console.error('Error:', error.message);
        }
    }

    main();
response: |
  {
      "createConfigurationFileResults": [
          {
              "serialNumber": "<serial_number>",
              "isUploadSuccessful": true,
              "message": null
          }
      ]
  }
```

## Workflow

Use this endpoint as the final step in the terminal update workflow:

1. Call **Get Terminal Packages** (`GET /terminal/getPackages/{customerId}/{model}`) to retrieve available packages
2. Note the `id` values from the package list
3. Call this endpoint with the desired `packageIds` and the target terminal `serialNumbers`
4. Check `isUploadSuccessful` in the response for each serial number to confirm success

### Error Handling {#error-handling-frontend-content-docs-access-v2-error-handling-md}

**Source:** `frontend/content/docs/access-v2/error-handling.md`
**Description:** HTTP response codes and error formats for Access API 2.0

```yaml
title: "Error Handling"
lastUpdated: "2023-07-05"
description: "HTTP response codes and error formats for Access API 2.0"
type: "page"
```

Westpay offers a REST API for requesting terminal IDs in ECR integration. The API returns JSON responses. To handle responses effectively, clients should validate JSON structure, handle errors using status codes, and implement retries for network issues, enhancing reliability and user experience.

## 200 — Success

A successful response contains the requested data.

```json
{
    "terminalId": "20001925",
    "password": "333333"
}
```

## 401 — Unauthorized

Returned when authentication credentials are missing, invalid, or expired.

```json
{
    "statusCode": 401,
    "message": "You are not authorized.",
    "timestamp": "2023-08-22T14:38:30.097837Z"
}
```

**Resolution:** Ensure you are providing a valid Bearer token in the `Authorization` header, issued by Westpay.

## 400 — Validation Error

Returned when the request body fails validation.

```json
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": "00-4ba3dec7425ae03d42a14acbe7f3bc98-5dd001e411fbf5c0-00",
    "errors": {
        "StoreId": [
            "The StoreId field is required."
        ]
    }
}
```

**Resolution:** Check the `errors` object for specific field-level validation messages and correct the request accordingly.

## Other Error Status Codes (4xx / 5xx)

All other error responses use this common format:

```json
{
    "statusCode": 422,
    "message": "Access to store information with store id 2011 is not authorized or store id 2011 is not on-boarded with any of authorized customer.",
    "timestamp": "2023-08-22T14:20:54.1137176Z"
}
```

| Status Code | Meaning |
|-------------|---------|
| `400` | Bad Request — Invalid request format or failed validation |
| `401` | Unauthorized — Missing or invalid authentication credentials |
| `404` | Not Found — The requested resource could not be found |
| `422` | Unprocessable Entity — Semantic errors in the request payload |
| `500` | Internal Server Error — An unexpected error occurred on the server |

## Best Practices

- **Validate inputs** before sending requests to avoid 400 errors
- **Refresh tokens** when you receive a 401 error
- **Implement exponential backoff** for retrying on 5xx errors
- **Log the `traceId`** from error responses when contacting support — it helps our team trace the exact request

### FAQ {#faq-frontend-content-docs-access-v2-faq-md}

**Source:** `frontend/content/docs/access-v2/faq.md`
**Description:** Frequently asked questions about the Westpay Access API V2 — focused on TID handling and terminal information

```yaml
title: "FAQ"
lastUpdated: "2026-03-22"
description: "Frequently asked questions about the Westpay Access API V2 — focused on TID handling and terminal information"
type: "page"
```

## Frequently Asked Questions

Common questions from integrators working with the Access API V2 `getTerminalId` and `getTerminalInfo` endpoints.

<details class="faq-item">
  <summary>
    <span class="faq-icon">1</span>
    Our terminal was swapped with new hardware. How do we reassign the same TID to the replacement device?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

The TID is bound to the **`storeId` + `ecrId` pair**, not to the physical hardware serial number. When you call `getTerminalId` with the same `storeId` and `ecrId` as before, the API returns the same TID that was previously allocated to that slot — regardless of which physical device is now sitting there.

The steps for a hardware swap are:

1. Contact Westpay support to **decommission the old device** (unlink its serial number from the TID)
2. Call `getTerminalId` with the **same `storeId` + `ecrId`** as the replaced terminal
3. The response returns the original TID along with a new `password` for the replacement device
4. Onboard the new terminal using those credentials

You do **not** need to update any ECR-side TID references — the identifier stays the same.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">2</span>
    Does <code>getTerminalId</code> always allocate a new TID, or does it return an existing one?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

It returns the **existing TID** if one is already allocated for the given `storeId` + `ecrId` combination. A new TID is only allocated when no prior assignment exists for that pair.

This means the call is safe to repeat — for example, if your onboarding flow calls `getTerminalId` on retry after a timeout, you will not accidentally create duplicate TIDs. The response always includes the `password` needed to activate the terminal, which is regenerated on each call.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">3</span>
    How do I confirm which TID is assigned to a specific terminal using <code>getTerminalInfo</code>?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

Call `getTerminalInfo` with the `storeId` of the store you are looking up. The response array includes one entry per terminal, each containing:

- `terminalId` — the assigned TID
- `ecrId` — the ECR slot it belongs to
- `serial` — the physical hardware serial number
- `isActive` — whether the terminal is currently active

To narrow down to a single terminal, filter by both `storeId` and cross-reference the `ecrId` in the response. You can also filter by `model` if the store has mixed hardware types.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">4</span>
    What is the difference between <code>isActive</code> and <code>isDecommissioned</code> in the <code>getTerminalInfo</code> response?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

They represent two distinct states:

| Field | Meaning | Reversible? |
|---|---|---|
| `isActive: false` | Terminal is temporarily disabled — not accepting transactions, but still registered | Yes — can be re-activated |
| `isDecommissioned: true` | Terminal has been permanently removed from service | No — requires re-onboarding |

A typical hardware swap sets `isDecommissioned: true` on the old serial number. The TID itself remains valid and gets reassigned to the new device. Use `getTerminalInfo` with `isActive: false` or check `isDecommissioned` to audit terminals that may need attention.

  </div>
</details>

<details class="faq-item">
  <summary>
    <span class="faq-icon">5</span>
    Can I use <code>getTerminalInfo</code> to get all terminals across multiple stores in one call?
    <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"/></svg>
  </summary>
  <div class="faq-answer">

Yes. All filter fields in `getTerminalInfo` are optional. Calling the endpoint with an empty body (or only `customerId`) returns every terminal under your account, spanning all stores.

For large deployments, useful filter combinations are:

- `customerId` only — all terminals for a customer across all stores
- `storeId` only — all terminals in a single store
- `isActive: false` — terminals that are currently inactive, useful for health checks
- `lastTransactionTime` — terminals that have not transacted since a given date, useful for detecting stale or unused devices

The response is a flat array; your system is responsible for grouping or paginating if needed.

  </div>
</details>
