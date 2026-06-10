# Westpay Online API Sandbox Reference

Use this when implementing or explaining sandbox setup, ECR simulator workflows, virtual terminal simulator workflows, SignalR message handling, or end-to-end Online API sandbox walkthroughs.

> Generated from public Westpay product documentation; each included source document path is preserved for traceability.

- The sandbox is a test workflow around the Online API. Keep sandbox-only URLs, SignalR behavior, simulator controls, and demo credentials separate from production code.

## Table of contents

- [Sandbox Overview](#sandbox-overview-frontend-content-docs-online-api-sandbox-index-md) - `frontend/content/docs/online-api/sandbox/index.md` - Overview of the Westpay Online API Sandbox — a fully interactive test environment with a virtual payment terminal and ECR demo.
- [Sandbox Setup](#sandbox-setup-frontend-content-docs-online-api-sandbox-setup-md) - `frontend/content/docs/online-api/sandbox/setup.md` - Step-by-step guide to configuring the Westpay Sandbox environment before running your first simulated transaction.
- [ECR Simulator](#ecr-simulator-frontend-content-docs-online-api-sandbox-ecr-console-md) - `frontend/content/docs/online-api/sandbox/ecr-console.md` - Guide to the Sandbox ECR Simulator — a demo POS that sends real Westpay Online API calls from your browser.
- [Terminal Simulator](#terminal-simulator-frontend-content-docs-online-api-sandbox-terminal-simulator-md) - `frontend/content/docs/online-api/sandbox/terminal-simulator.md` - Guide to the Westpay Virtual Terminal Simulator — how it connects, what it simulates, and how to control transaction outcomes.
- [Integration Walkthrough](#integration-walkthrough-frontend-content-docs-online-api-sandbox-integration-walkthrough-md) - `frontend/content/docs/online-api/sandbox/integration-walkthrough.md` - End-to-end walkthrough of a complete ECR integration using the Westpay Sandbox — from setup to a fully simulated payment approval.

## Source documents

### Sandbox Overview {#sandbox-overview-frontend-content-docs-online-api-sandbox-index-md}

**Source:** `frontend/content/docs/online-api/sandbox/index.md`
**Description:** Overview of the Westpay Online API Sandbox — a fully interactive test environment with a virtual payment terminal and ECR demo.

```yaml
title: "Sandbox Overview"
lastUpdated: "2026-03-22"
description: "Overview of the Westpay Online API Sandbox — a fully interactive test environment with a virtual payment terminal and ECR demo."
type: "page"
```

## What Is the Sandbox?

The Westpay Sandbox is an interactive test environment that lets you explore and validate your ECR (Electronic Cash Register) integration with the Westpay Online API — without needing a physical payment terminal.

It consists of two connected tools running side-by-side in your browser:

| Tool | Purpose |
|---|---|
| **ECR Simulator** | A demo point-of-sale application that sends real API calls to the Westpay backend |
| **Terminal Simulator** | A virtual Westpay payment terminal that receives and responds to those API calls in real time |

Together they form a complete closed-loop test environment: the ECR Simulator sends a payment request, the virtual terminal receives it, and you control how the terminal responds — all without touching production systems or physical hardware.

---

## Requesting Sandbox Access

Sandbox credentials are **not the same** as production credentials. To receive a dedicated sandbox environment:

1. Contact the **Westpay Support Team** at **support@westpay.se**
2. Include your merchant or partner name and intended use case
3. Westpay will provision a sandbox environment and supply you with:
   - A **Subscription Key** (`Ocp-Apim-Subscription-Key` header)
   - A **Bearer Access Token** (merchant token for `Authorization` header)

> **Note:** Sandbox credentials grant access to the QA environment at `https://qa-api.westpay.se`. They are entirely separate from any production keys.

---

## Sandbox Environment Details

| Property | Value |
|---|---|
| Base URL | `https://qa-api.westpay.se/in-store/api/v1` |
| Simulator Hub | Real-time SignalR connection (managed automatically) |
| Supported Currencies | SEK (752) |
| Default Test Terminal ID | `80000800` |

---

## What You Can Test

The sandbox covers the full transaction lifecycle supported by the Online API:

- **Terminal linking and unlinking** — register a virtual terminal to your merchant account
- **Purchase requests** — initiate a payment and observe it arrive on the virtual terminal
- **Transaction status polling** — track the payment result through its lifecycle
- **Approval and decline simulation** — control the terminal's response to test both outcomes
- **Cancellation** — cancel an in-progress transaction
- **Connection states** — simulate a disconnected or offline terminal
- **Error handling** — reproduce validation errors, auth failures, and API error codes

---

## Getting Started

Once you have credentials, open the sandbox at [/sandbox](/sandbox). You will be prompted to enter your Subscription Key and Bearer Token before proceeding.

See [Setting Up the Sandbox](setup) for a step-by-step walkthrough, or jump directly to the [Integration Walkthrough](integration-walkthrough) to follow a complete payment flow.

### Sandbox Setup {#sandbox-setup-frontend-content-docs-online-api-sandbox-setup-md}

**Source:** `frontend/content/docs/online-api/sandbox/setup.md`
**Description:** Step-by-step guide to configuring the Westpay Sandbox environment before running your first simulated transaction.

```yaml
title: "Sandbox Setup"
lastUpdated: "2026-03-22"
description: "Step-by-step guide to configuring the Westpay Sandbox environment before running your first simulated transaction."
type: "page"
```

## Prerequisites

Before you begin, make sure you have:

- Sandbox credentials from Westpay Support (see [Sandbox Overview](sandbox))
  - Your **Subscription Key**
  - Your **Bearer Access Token**
- A modern browser (Chrome, Firefox, Edge, or Safari)

---

## Step 1 — Open the Sandbox

Navigate to [/sandbox](/sandbox) in the developer portal.

The portal checks for saved credentials in your browser. If none are found you are redirected to the sign-in page automatically.

---

## Step 2 — Enter Your Credentials

On the **Sign In** page, enter:

| Field | Description |
|---|---|
| Subscription Key | Your `Ocp-Apim-Subscription-Key` value provided by Westpay |
| Bearer Token | Your merchant access token (used in the `Authorization: Bearer …` header) |

Click **Access Sandbox**. Your credentials are stored in browser local storage for the session so you do not need to re-enter them on each visit.

> **Security note:** Credentials are stored only in your browser's local storage and are never sent to the portal server. All API calls are made directly from your browser to the Westpay QA API.

---

## Step 3 — Connect the Terminal Simulator

After signing in you land on the **ECR Simulator** tab. Switch to the **Terminal Simulator** tab in the top navigation bar.

The simulator automatically establishes a **SignalR** connection to the Westpay backend. You will see:

- A **Connection ID** chip in the toolbar — this identifies your real-time session
- The virtual terminal display showing a **registration code**

Wait for the connection indicator in the header to show **Connected** before proceeding.

> If the connection fails, check that your Subscription Key is correct. The SignalR hub authenticates using the same key.

---

## Step 4 — Configure the ECR Simulator

Switch back to the **ECR Simulator** tab and click **Configure** in the top-right corner of the console. The ECR Configuration dialog opens with two tabs:

### Authorization tab

Verify your Subscription Key and Bearer Token are shown. If you need to update them, edit the fields and click **Save & Continue**.

### Terminal tab

The **Simulation Mode** toggle is **ON** by default. When active:

| Field | Behavior |
|---|---|
| Connection ID | Auto-filled from the Terminal Simulator session |
| Terminal ID | Auto-synced from the virtual terminal (`80000800` by default) |
| Registration Code | Auto-synced from the code shown on the virtual terminal display |
| Terminal Linking toggle | Auto-set based on the current linked/unlinked state of the simulator |

Click **Link Terminal**. The virtual terminal display will animate through the linking flow and show a confirmation. The **Linked** indicator in the simulator toolbar turns green.

---

## Step 5 — Verify the Setup

After linking, confirm the following are all in order:

- Header shows **Connected** (SignalR live)
- Terminal Simulator toolbar shows **Linked** (green)
- ECR Simulator header shows the terminal ID badge (e.g. `80000800`)

You are now ready to run simulated transactions. See the [Integration Walkthrough](integration-walkthrough) for a complete payment flow.

---

## Re-entering Credentials

To sign out and clear saved credentials, click **Sign out** in the sandbox header. You will be redirected to the sign-in page where you can enter new credentials.

### ECR Simulator {#ecr-simulator-frontend-content-docs-online-api-sandbox-ecr-console-md}

**Source:** `frontend/content/docs/online-api/sandbox/ecr-console.md`
**Description:** Guide to the Sandbox ECR Simulator — a demo POS that sends real Westpay Online API calls from your browser.

```yaml
title: "ECR Simulator"
lastUpdated: "2026-03-22"
description: "Guide to the Sandbox ECR Simulator — a demo POS that sends real Westpay Online API calls from your browser."
type: "page"
```

## Overview

The ECR Simulator is a demo point-of-sale application built into the sandbox. It simulates a **Cinema concession stand** with a real product catalog, a shopping cart, and a live checkout flow backed by actual Westpay Online API calls.

It is designed to demonstrate exactly the kind of ECR integration a merchant would build: selecting items, totalling an order, and sending a payment request to a physical (or virtual) terminal.

---

## Configuration

Click **Configure** in the top-right to open the ECR Configuration dialog. This dialog has two tabs:

### Authorization

| Field | API Header |
|---|---|
| Subscription Key | `Ocp-Apim-Subscription-Key` |
| Bearer Token | `Authorization: Bearer <token>` |

Enter your sandbox credentials and click **Save & Continue** to proceed to the Terminal tab.

### Terminal

#### Simulation Mode

| State | Behaviour |
|---|---|
| **ON** (default) | Terminal ID, Connection ID, and Registration Code are all auto-synced from the Terminal Simulator. The Terminal Linking toggle is automatically set to match the simulator's current linked state. |
| **OFF** | All fields are entered manually. Registration Code must be a 6-digit code. |

When Simulation Mode is ON and the Terminal Simulator has not yet connected, the Registration Code field remains editable as a fallback so you can still proceed manually.

#### Terminal ID

When Simulation Mode is ON, this field is read-only and displays `Auto-synced from simulator` with the current value from the virtual terminal. The default terminal ID is `80000800`.

When Simulation Mode is OFF, enter the terminal ID of the physical or virtual terminal you want to target.

#### Connection ID

The SignalR Connection ID from the Terminal Simulator session. When Simulation Mode is ON this is auto-filled. It is sent as the `ConnectionId` request header with every API call so the backend knows which simulator session to route the transaction to.

#### Terminal Linking

The toggle controls whether the next action is **Link Terminal** or **Unlink Terminal**.

When Simulation Mode is ON, the toggle is automatically set to the opposite of the simulator's current state:
- Simulator **not linked** → toggle set to **Link Terminal**
- Simulator **linked** → toggle set to **Unlink Terminal**

The Registration Code field behaves differently based on the mode:
- **Simulation Mode ON + simulator connected**: code is read-only, synced automatically from the code shown on the virtual terminal display
- **Simulation Mode ON + simulator not yet connected**: code field is editable with a hint
- **Simulation Mode OFF**: code field is always editable and requires manual 6-digit entry

---

## Paying for an Order

1. Add products to the cart
2. Ensure the terminal is linked and configured
3. Click **Pay `<amount>` kr** at the bottom of the order panel

## API Calls Made by the ECR Simulator

| Action | Endpoint | Method |
|---|---|---|
| Pay | `/in-store/api/v1/purchase` | POST |
| Link Terminal | `/in-store/api/v1/terminal/link` | POST |
| Unlink Terminal | `/in-store/api/v1/terminal/unlink` | POST |
| Poll Transaction Status | `/in-store/api/v1/transaction/{refId}/status` | GET |

All calls include the `Ocp-Apim-Subscription-Key`, `Authorization`, and `ConnectionId` headers automatically.

### Purchase Request Body

```json
{
  "amount": "25.00",
  "currencyCode": 752,
  "terminalId": "80000800",
  "paymentMethod": ""
}
```

> Amount is sent as a decimal string in `##.##` format (e.g. `"25.00"`). Currency code `752` is ISO 4217 for SEK.

### Transaction Status Polling

After a successful purchase request the console polls `GET /transaction/{refId}/status` every 2 seconds until a terminal result is received:

| `transactionStatus` value | Meaning |
|---|---|
| `14` | Pending — terminal is processing |
| `0` | Approved |
| Any other value | Declined |

### Terminal Simulator {#terminal-simulator-frontend-content-docs-online-api-sandbox-terminal-simulator-md}

**Source:** `frontend/content/docs/online-api/sandbox/terminal-simulator.md`
**Description:** Guide to the Westpay Virtual Terminal Simulator — how it connects, what it simulates, and how to control transaction outcomes.

```yaml
title: "Terminal Simulator"
lastUpdated: "2026-03-22"
description: "Guide to the Westpay Virtual Terminal Simulator — how it connects, what it simulates, and how to control transaction outcomes."
type: "page"
```

## Overview

The Terminal Simulator is a virtual Westpay payment terminal that runs entirely in your browser. It connects to the Westpay backend over **SignalR** (WebSockets) and receives the same real-time transaction notifications that a physical terminal would receive on the shop floor.

This lets you test every aspect of your ECR integration — linking, payment flows, cancellations, error conditions — without needing access to physical hardware.

---

## Connecting

When you open the **Terminal Simulator** tab, a SignalR connection is established automatically using your Subscription Key. The connection process takes a few seconds.

Once connected, the toolbar shows:

- **Connection ID chip** — a unique identifier for this session (e.g. `a1b2c3d4-...`). This is the value your ECR must send in the `ConnectionId` request header so the backend routes transactions to your simulator instance.
- **Virtual terminal display** — the terminal screen renders the current state

If the connection fails, a retry button is shown. The most common cause is an incorrect Subscription Key.

---

## Toolbar Controls

The simulator toolbar exposes all the controls you need to set up and manage the virtual terminal state.

### Terminal Model

Choose between two supported Westpay terminal models:

| Model | Description |
|---|---|
| **C100** | Full-size countertop terminal |
| **C10** | Compact PIN pad terminal |

The selection changes the visual appearance of the virtual terminal display.

### Linked / Not Linked

Toggles whether the virtual terminal considers itself linked to a merchant account.

| State | Behaviour |
|---|---|
| **Not Linked** (default) | Terminal shows a 6-digit Registration Code on screen. Link requests with a matching code will succeed. Purchase requests will be rejected with error code `102`. |
| **Linked** | Terminal accepts purchase, refund, and reversal requests. Link requests are rejected (already linked). Unlink requests will succeed. |

> You can also toggle this directly in the toolbar without going through the API — useful for resetting state between tests.

### Connected / Disconnected

Simulates the physical connectivity of the terminal (e.g. network cable unplugged).

| State | Behaviour |
|---|---|
| **Connected** (default) | Terminal processes incoming requests normally |
| **Disconnected** | All incoming requests are rejected with error code `23` (terminal offline) |

### Busy Indicator

While a transaction is in progress, an amber **Processing** badge appears. The Linked and Connected toggles are disabled while a transaction is active to prevent state conflicts.

---

## Virtual Terminal Display

The terminal screen renders the real flow of each transaction type.

### Unlinked State

When the terminal is not linked, the screen shows:

```
REGISTRATION CODE
  ┌─────────┐
  │ 4 8 3 2 9 1 │
  └─────────┘
Enter this code in your ECR to link this terminal.
```

A new code is generated each time the terminal transitions from Linked to Unlinked, ensuring codes cannot be reused.

### Payment Flow Screens

Once linked and a purchase request arrives, the terminal steps through:

1. **Welcome / Tap to Pay** — customer presented with payment prompt
2. **Enter PIN** — PIN entry (simulated via on-screen keypad)
3. **Confirm PIN** — confirmation step
4. **Processing** — communicating with acquirer
5. **Approved / Declined** — final result displayed

You advance through the flow using the on-screen action buttons (which mirror the physical terminal buttons).

### Other Transaction Screens

| Transaction Type | Trigger |
|---|---|
| Refund | ECR sends a refund request |
| Reversal | ECR sends a reversal request |
| Cancellation | ECR sends a cancel request while a transaction is in progress |

---

## Transaction Sequence Panel

The left panel shows a chronological list of every transaction that has passed through this session, including:

- Transaction type (Purchase, Link, Unlink, Cancel, etc.)
- Timestamp
- Current status

Click any transaction row to load its full request and response data in the right panel.

---

## Request / Response Panel

The right panel shows the raw JSON for the selected transaction. Toggle between **Request** and **Response** tabs to inspect:

- The full request body your ECR sent to the API
- The response the API returned, including any error codes

This is the primary tool for debugging integration issues.

---

## Registration Code Behaviour

The registration code is central to terminal linking:

1. The virtual terminal generates a random 6-digit code on startup
2. The code is displayed on the terminal screen
3. Your ECR must send this exact code in the `registrationCode` field of the link request
4. On a successful link, the terminal transitions to the Linked state
5. On unlink, a **new** registration code is generated automatically

When using Simulation Mode in the ECR Simulator, the registration code is **read automatically from the terminal display** and sent with the link request — no manual entry required.

---

## Simulating Error Conditions

Use the toolbar controls to reproduce specific error scenarios:

| Scenario | How to reproduce |
|---|---|
| Terminal offline | Toggle **Disconnected** before sending a request |
| Terminal busy | Send a purchase request, do not complete it, then send another |
| Already linked | Toggle **Linked** in the toolbar, then send a Link request from ECR |
| Wrong registration code | Turn Simulation Mode OFF in ECR Config, enter an incorrect 6-digit code |
| Invalid credentials | Enter a wrong Bearer Token in ECR Config |

### Integration Walkthrough {#integration-walkthrough-frontend-content-docs-online-api-sandbox-integration-walkthrough-md}

**Source:** `frontend/content/docs/online-api/sandbox/integration-walkthrough.md`
**Description:** End-to-end walkthrough of a complete ECR integration using the Westpay Sandbox — from setup to a fully simulated payment approval.

```yaml
title: "Integration Walkthrough"
lastUpdated: "2026-03-22"
description: "End-to-end walkthrough of a complete ECR integration using the Westpay Sandbox — from setup to a fully simulated payment approval."
type: "page"
```

## Purpose

This walkthrough shows how to build a real ECR integration against the Westpay Online API using the sandbox virtual terminal. Every step maps directly to what your production ECR system will need to implement.

By the end you will have completed a full payment cycle: credentials → terminal link → purchase request → status polling → approval.

---

## Architecture Overview

![Architecture Overview](/diagrams/architecture.png)

The backend acts as a broker: your ECR sends REST calls, and the backend forwards the transaction to whichever terminal (physical or virtual) is identified by the `ConnectionId` header in your request.

---

## Step 1 — Authenticate

Every API request requires two headers:

```http
Ocp-Apim-Subscription-Key: <your-subscription-key>
Authorization: Bearer <your-merchant-token>
```

Obtain these from the Westpay Support Team. See [Sandbox Overview](sandbox) for details.

In the ECR Simulator, enter these in **Configure → Authorization** and click **Save & Continue**.

---

## Step 2 — Start the Terminal Simulator

1. Switch to the **Terminal Simulator** tab
2. Wait for the SignalR connection to establish (green **Connected** indicator in the header)
3. Note the **Connection ID** shown in the toolbar — your ECR will use this in every request

The virtual terminal starts in an **unlinked** state and displays a 6-digit registration code.

```
Current state:   Not Linked
Registration:    483291   (example — yours will differ)
Connection ID:   a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

---

## Step 3 — Link the Terminal

Before accepting payments, the terminal must be linked to your merchant account.

### Using the ECR Simulator (Simulation Mode ON)

1. Switch to **ECR Simulator** → click **Configure**
2. On the **Terminal** tab, Simulation Mode is ON by default
3. Verify:
   - Connection ID is auto-filled
   - Terminal ID shows `80000800`
   - Registration Code shows the code from the virtual terminal display
   - Terminal Linking toggle is set to **Link Terminal**
4. Click **Link Terminal**

### What Happens Behind the Scenes

The ECR Simulator sends:

```http
POST /in-store/api/v1/terminal/link
Ocp-Apim-Subscription-Key: <key>
Authorization: Bearer <token>
ConnectionId: a1b2c3d4-e5f6-7890-abcd-ef1234567890
Content-Type: application/json

{
  "terminalId": "80000800",
  "registrationCode": "483291"
}
```

The backend validates the registration code against the virtual terminal's current code. If they match:
- The terminal transitions to **Linked** state
- The virtual terminal display shows a confirmation screen
- A success notification appears in the ECR Simulator

### Implementing Link in Your ECR

```javascript
async function linkTerminal(terminalId, registrationCode, connectionId) {
  const response = await fetch(
    'https://qa-api.westpay.se/in-store/api/v1/terminal/link',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Ocp-Apim-Subscription-Key': SUBSCRIPTION_KEY,
        'Authorization': `Bearer ${MERCHANT_TOKEN}`,
        'ConnectionId': connectionId,
      },
      body: JSON.stringify({ terminalId, registrationCode }),
    }
  );
  return response;
}
```

---

## Step 4 — Send a Purchase Request

With the terminal linked, build an order and send a payment request.

### Using the ECR Simulator

1. Select products from the grid to build an order
2. The running total updates in the Order Panel
3. Click **Pay `<amount>` kr**

### What Happens Behind the Scenes

```http
POST /in-store/api/v1/purchase
Ocp-Apim-Subscription-Key: <key>
Authorization: Bearer <token>
ConnectionId: a1b2c3d4-e5f6-7890-abcd-ef1234567890
Content-Type: application/json

{
  "amount": "45.00",
  "currencyCode": 752,
  "terminalId": "80000800",
  "paymentMethod": ""
}
```

> **Amount format:** Send amount as a decimal string in `##.##` format (e.g. `"45.00"`). Currency code `752` is ISO 4217 for SEK.

A successful request returns HTTP `201` with:

```json
{
  "onlineAPIRefId": "ref-abc123"
}
```

Save this reference ID — you will use it to poll for the transaction result.

### Implementing Purchase in Your ECR

```javascript
async function sendPurchase(terminalId, amountInKronor, connectionId) {
  const response = await fetch(
    'https://qa-api.westpay.se/in-store/api/v1/purchase',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Ocp-Apim-Subscription-Key': SUBSCRIPTION_KEY,
        'Authorization': `Bearer ${MERCHANT_TOKEN}`,
        'ConnectionId': connectionId,
      },
      body: JSON.stringify({
        amount: amountInKronor.toFixed(2),
        currencyCode: 752,
        terminalId,
        paymentMethod: '',
      }),
    }
  );

  if (response.status === 201) {
    const { onlineAPIRefId } = await response.json();
    return onlineAPIRefId;
  }
  throw new Error(`Purchase failed: ${response.status}`);
}
```

---

## Step 5 — Interact with the Virtual Terminal

After the purchase request is sent, the virtual terminal receives a `NotifyPurchaseRequest` event from the backend and transitions to the payment flow:

1. **Switch to the Terminal Simulator tab**
2. The terminal display shows the payment screen
3. Use the on-screen buttons to step through PIN entry and confirmation
4. Click the **Approve** action button to approve, or **Decline** to decline

> In the ECR Simulator, the loading overlay stays visible ("Waiting for terminal…") until the terminal responds. Both tabs are live simultaneously — you can flip between them.

---

## Step 6 — Poll for Transaction Status

While the terminal is processing, your ECR polls the status endpoint:

```http
GET /in-store/api/v1/transaction/{onlineAPIRefId}/status
Ocp-Apim-Subscription-Key: <key>
Authorization: Bearer <token>
ConnectionId: a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

Response:

```json
{
  "transactionStatus": 14
}
```

| `transactionStatus` | Meaning |
|---|---|
| `14` | Pending — terminal is still processing |
| `0` | Approved — transaction complete |
| Any other value | Declined or failed |

### Implementing Polling in Your ECR

```javascript
async function pollTransactionStatus(refId, connectionId) {
  const response = await fetch(
    `https://qa-api.westpay.se/in-store/api/v1/transaction/${refId}/status`,
    {
      method: 'GET',
      headers: {
        'Ocp-Apim-Subscription-Key': SUBSCRIPTION_KEY,
        'Authorization': `Bearer ${MERCHANT_TOKEN}`,
        'ConnectionId': connectionId,
      },
    }
  );
  const { transactionStatus } = await response.json();
  return transactionStatus;
}

async function waitForResult(refId, connectionId) {
  while (true) {
    const status = await pollTransactionStatus(refId, connectionId);
    if (status === 14) {
      await new Promise(resolve => setTimeout(resolve, 2000)); // wait 2s
      continue;
    }
    return status === 0 ? 'approved' : 'declined';
  }
}
```

---

## Step 7 — Handle the Result

Once the terminal responds, the ECR Simulator shows:

- **Payment Approved** — the cart clears and the overlay dismisses after 2.5 seconds
- **Payment Declined** — the overlay shows a declined message and dismisses after 2.5 seconds

In your ECR implementation, handle both outcomes:

```javascript
const result = await waitForResult(refId, connectionId);

if (result === 'approved') {
  clearCart();
  printReceipt();   // optional — see Print Receipt API
  showSuccess('Payment approved');
} else {
  showError('Payment declined — please try another method');
}
```

---

## Unlinking the Terminal

To unlink the terminal (e.g. at end of day or when re-assigning it):

1. Open **Configure → Terminal** in the ECR Simulator
2. The Terminal Linking toggle auto-switches to **Unlink Terminal** (simulator is linked)
3. Click **Unlink Terminal**

```http
POST /in-store/api/v1/terminal/unlink
Content-Type: application/json
...headers...

{
  "terminalId": "80000800"
}
```

After unlinking, the virtual terminal generates a new registration code and returns to the unlinked screen.

---

## Complete Integration Checklist

Use this checklist to verify your ECR implementation is production-ready:

- Subscription Key and Bearer Token are stored securely (not hardcoded)
- All requests include `Ocp-Apim-Subscription-Key`, `Authorization`, and `ConnectionId` headers
- Amount is sent as a decimal string in `##.##` format
- Currency code is `752` for SEK
- Terminal is linked before sending payment requests
- Purchase response is checked for HTTP `201` before extracting `onlineAPIRefId`
- Status polling handles `transactionStatus: 14` (pending) with a retry delay
- Both approved (`0`) and declined (other values) outcomes are handled
- 400 validation errors are parsed from the `errors` object in the response body
- 401 / 403 responses trigger a credentials refresh or user notification
- Terminal unlink is called when the session ends

---

## Common Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| Link fails with "invalid registration code" | Wrong or expired code | Refresh the code from the virtual terminal display |
| Purchase fails with `400 Amount` error | Amount not in `##.##` format | Use `amount.toFixed(2)` |
| Purchase fails with `102` | Terminal not linked | Link the terminal first |
| Status always returns `14` | Virtual terminal waiting for interaction | Switch to Terminal Simulator tab and complete the payment flow |
| SignalR connection fails | Wrong Subscription Key | Check key in Configuration → Authorization |
| CORS error in browser console | Direct browser-to-API calls blocked | Use a server-side proxy or configure CORS on your API Management instance |
