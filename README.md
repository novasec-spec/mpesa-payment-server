# M-Pesa Payment Server

A small **Node.js + Express** server that takes payments through **Safaricom M-Pesa STK Push** (Lipa na M-Pesa Online) using the [Daraja API](https://developer.safaricom.co.ke/). It sends the payment prompt to the customer's phone, receives Safaricom's callback, records every transaction and shows simple stats. A basic web page in `public/` lets you test a payment from the browser.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![M-Pesa](https://img.shields.io/badge/M--Pesa-Daraja%20API-4CAF50)

## Features

- **STK Push**: send a payment prompt to any Safaricom number (`07…`, `+254…` and `254…` formats are normalised)
- **Callback handling**: records the payment as completed, failed or timed out when Safaricom replies
- **Transaction log**: saved to `transactions.json`, with a detailed log in `logs/transactions.log`
- **Stats endpoint**: totals, amount collected and success rate
- **Sandbox or production**: switch with one environment variable

## Getting started

### 1. Get Daraja credentials

Create an app on the [Safaricom Developer Portal](https://developer.safaricom.co.ke/) to get a **consumer key**, **consumer secret** and **passkey**. For testing, use the sandbox shortcode `174379`.

### 2. Install

```bash
git clone https://github.com/novasec-spec/mpesa-payment-server.git
cd mpesa-payment-server
npm install
```

### 3. Configure

```bash
cp .env.example .env
```

Then fill in `.env`:

| Variable | Description |
| --- | --- |
| `PORT` | Port to listen on (default `3000`) |
| `MPESA_CONSUMER_KEY` | Daraja app consumer key |
| `MPESA_CONSUMER_SECRET` | Daraja app consumer secret |
| `MPESA_SHORTCODE` | Paybill / till shortcode (`174379` in sandbox) |
| `MPESA_PASSKEY` | Lipa na M-Pesa Online passkey |
| `MPESA_ENVIRONMENT` | `sandbox` or `production` |
| `CALLBACK_URL` | Public HTTPS URL that points to `/api/callback` |

> Safaricom must be able to reach `CALLBACK_URL`. When running locally, expose your server with a tunnel such as ngrok or Cloudflare Tunnel.

### 4. Run

```bash
npm run dev   # with auto-reload (nodemon)
npm start     # production
```

Open `http://localhost:3000` to use the test payment page.

## API

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/stk-push` | Start a payment. Body: `{ "phone": "0712345678", "amount": 10 }` |
| POST | `/api/callback` | Safaricom callback (do not call this yourself) |
| GET | `/api/transaction/:id` | Get one transaction by checkout request ID, merchant request ID or M-Pesa receipt |
| GET | `/api/transactions` | List all transactions |
| GET | `/api/stats` | Totals and success rate |
| DELETE | `/api/transactions` | Clear the transaction log |

Example:

```bash
curl -X POST http://localhost:3000/api/stk-push \
  -H "Content-Type: application/json" \
  -d '{"phone":"0712345678","amount":1}'
```

## Security notes

- Never commit `.env`. It is listed in `.gitignore`.
- The `DELETE /api/transactions` and list endpoints are unauthenticated. Add authentication before running this in production.
- `transactions.json` holds customers' phone numbers, so keep it out of version control.

## Author

Built by [John Munga (novasec-spec)](https://github.com/novasec-spec).
