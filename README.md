# BlueTap — Offline Banking & Payment Platform

BlueTap is an offline-first banking and payment prototype built to explore how users can make nearby payments when internet connectivity is temporarily unavailable. It combines a Java Spring Boot banking backend, a React web interface, encrypted payment data, and a Bluetooth Low Energy (BLE) device-communication prototype.

The central idea is to reserve a controlled amount while online, exchange a payment instruction locally between nearby devices, and synchronize/settle the payment with the banking backend after connectivity returns.

> **Project status:** The backend, browser frontend, and Windows Bluetooth companion were developed as separate components. This README documents the complete project vision and architecture; not every component is currently present in this GitHub repository.

> **Disclaimer:** BlueTap is an educational demonstration, not a production banking, wallet, or payment product. Do not use it to store or transfer real money.

---

## Table of contents

- [Overview](#overview)
- [Project objectives](#project-objectives)
- [Features](#features)
- [Technology stack](#technology-stack)
- [System architecture](#system-architecture)
- [How BlueTap works](#how-bluetap-works)
- [Bluetooth Low Energy and GATT](#bluetooth-low-energy-and-gatt)
- [Backend API](#backend-api)
- [Project structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Backend setup](#backend-setup)
- [Frontend setup](#frontend-setup)
- [Bluetooth companion setup](#bluetooth-companion-setup)
- [Environment configuration](#environment-configuration)
- [Security design and limitations](#security-design-and-limitations)
- [Testing](#testing)
- [Future improvements](#future-improvements)
- [Author](#author)

## Overview

Traditional online payments generally require a network connection to communicate with a payment server. BlueTap explores a different experience for temporary connectivity loss.

The application is designed around four stages:

1. **Prepare:** The user authenticates and reserves an amount from their bank account while online.
2. **Exchange:** Nearby devices exchange payment information through a local communication channel. The browser-window demonstration and the separate BLE prototype explore this stage.
3. **Synchronize:** When connectivity returns, the payment information is submitted to the backend.
4. **Settle:** The backend processes the settlement and records the corresponding banking transactions. Unused reserved funds can be returned.

## Project objectives

- Explore offline-first payment interactions.
- Build REST APIs for common banking operations.
- Separate the frontend, banking services, persistence, and device communication responsibilities.
- Demonstrate local device-to-device communication without requiring an internet request at the instant of exchange.
- Protect selected payment payloads using authenticated encryption.
- Reconcile offline payment activity with a central banking ledger after reconnection.
- Provide a practical full-stack project demonstrating Java, Spring Boot, React, SQL, security, and Bluetooth concepts.

## Features

### Banking backend

- Create, retrieve, update, and delete accounts.
- Customer and account management.
- Deposit and withdrawal operations.
- Account-to-account money transfers.
- Transaction records and mini-statement functionality.
- RESTful API responses and exception handling.
- MySQL persistence through Spring Data JPA.

### Authentication and encryption

- Spring Security integration.
- Username/password authentication endpoint.
- JWT bearer-token generation for authenticated sessions.
- AES-256-GCM utility for encrypting and decrypting transfer payloads.
- Secrets supplied through environment variables rather than committed credentials.

### Offline wallet workflow

- Reserve funds while the user is online.
- Record an offline-reservation transaction.
- Create a reference for the offline reservation.
- Exchange payment information locally in the demonstration flow.
- Submit an offline payment for backend settlement after reconnection.
- Return unused funds to the main account.
- View accounts through a demo account selector.

### Frontend experience

The separately developed React/Vite frontend provides the browser-based user experience, including banking screens and the offline-payment demonstration. It communicates with the Spring Boot backend for online operations and synchronization.

### Bluetooth companion

A separate C#/.NET Windows application was developed to explore BLE scanning, advertising, and GATT communication. It is intended as a device-communication companion to the web application, not as the banking ledger or settlement server.

---

## Technology stack

| Component | Technology |
|---|---|
| Backend language | Java |
| Backend framework | Spring Boot |
| REST APIs | Spring Web MVC |
| Authentication | Spring Security, JWT |
| Encryption | AES-256-GCM |
| Persistence | Spring Data JPA, Hibernate |
| Database | MySQL |
| Build tool | Maven |
| Frontend | React.js, JavaScript |
| Frontend tooling | Vite, npm |
| Browser communication demo | Browser window-to-window messaging |
| Bluetooth companion | C#, .NET 10, Windows BLE APIs |
| Device communication model | Bluetooth Low Energy, GATT |
| API testing | Postman |
| Development tools | IntelliJ IDEA, Visual Studio Code |

---

## System architecture

```mermaid
flowchart TD
    USER[User] --> WEB[React + Vite Frontend]

    WEB --> AUTH[Spring Security + JWT]
    AUTH --> API[Spring Boot REST API]
    API --> SERVICES[Banking and Offline Services]
    SERVICES --> DB[(MySQL Database)]

    WEB <--> LOCAL[Local Device Communication Demo]
    LOCAL <--> BLE[C# .NET BLE Companion]
    LOCAL --> VOUCHER[Offline Payment Information]

    VOUCHER --> SYNC[Reconnect and Synchronize]
    SYNC --> API
    API --> LEDGER[Banking Transaction Ledger]
    LEDGER --> DB
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| React frontend | User interface, account screens, payment interaction |
| Spring Boot backend | Banking APIs, authentication, reservation, settlement |
| MySQL | Account information and transaction persistence |
| JWT | Bearer-token authentication |
| AES-GCM | Confidentiality and integrity protection for encrypted payloads |
| Browser communication demo | Local exchange between browser windows |
| C#/.NET BLE companion | BLE scanning, advertising, and GATT experimentation |
| Settlement API | Reconciliation of offline payment information after reconnecting |

The browser-window communication demo and the BLE companion are separate demonstration paths. A browser-to-browser demo does not automatically mean that the browser is communicating through BLE.

---

## How BlueTap works

### 1. User authentication

The user signs in through the frontend. The backend authenticates the credentials and returns a JWT access token.

The frontend uses the token when calling endpoints that require authentication:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### 2. Reserve funds

Before going offline, the user reserves an amount from their account.

Example request:

```http
POST /offline/reserve
Content-Type: application/json
```

```json
{
  "accountNumber": "YOUR_ACCOUNT_NUMBER",
  "amount": 500
}
```

The backend:

1. Finds the account.
2. Checks that the amount is positive.
3. Checks the available balance.
4. Deducts the reserved amount from the normal account balance.
5. Saves an `OFFLINE_RESERVE` transaction.
6. Returns a reservation reference and reservation information.

The current backend implementation returns a token-expiry-hours value of 72. This response field is not, by itself, server-enforced expiry validation.

### 3. Local payment exchange

When two devices are nearby, the demonstration explores exchanging payment information without making a remote banking API request at the instant of exchange.

Two communication approaches were explored:

- **Browser-window demonstration:** exchanging information between browser windows for an initial demo.
- **Bluetooth Low Energy prototype:** using a separate Windows companion to explore nearby-device communication through BLE and GATT.

A local exchange is not the same as final bank settlement. The payment must still be validated and reconciled by the backend.

### 4. Synchronization and settlement

When the device gets internet connectivity again, the frontend submits the payment information to the backend.

Example request:

```http
POST /offline/settle
Content-Type: application/json
```

```json
{
  "fromAccountNumber": "SENDER_ACCOUNT",
  "toAccountNumber": "RECEIVER_ACCOUNT",
  "amount": 150,
  "tokenId": "PAYMENT_REFERENCE",
  "merchantName": "Demo Merchant",
  "alreadyReserved": true
}
```

The backend records the settlement and credits the receiver account when the receiver is found.

The current demonstration endpoint uses the `alreadyReserved` field to decide whether it should debit the sender again. This is a demo-level mechanism, not a secure proof of reservation. A production implementation must verify a server-issued, single-use payment credential and prevent duplicate settlement.

### 5. Return unused funds

If the user has unused reserved funds, the frontend can request their return:

```http
POST /offline/return
Content-Type: application/json
```

```json
{
  "accountNumber": "YOUR_ACCOUNT_NUMBER",
  "amount": 350
}
```

The current backend credits the supplied amount to the account and records an `OFFLINE_REFUND_MAIN` transaction. Production logic must verify the remaining reserved balance on the server and prevent returning the same funds more than once.

---

## Bluetooth Low Energy and GATT

Bluetooth Low Energy (BLE) is a wireless communication technology designed for nearby devices and low-power communication.

BlueTap's separate Windows companion prototype explores BLE operations such as:

- Checking Bluetooth adapter availability.
- Scanning for nearby BLE devices.
- Advertising a device/service.
- Hosting or discovering a GATT service.
- Exchanging data through GATT characteristics.

### What is GATT?

GATT stands for Generic Attribute Profile. It defines how BLE devices expose and exchange structured data.

- **GATT server:** exposes services and characteristics.
- **GATT client:** discovers services and interacts with their characteristics.
- **Service:** groups related characteristics.
- **Characteristic:** represents a data value that can be read, written, or subscribed to through notifications, depending on its properties.

### Conceptual BlueTap BLE flow

1. The receiving device advertises the BlueTap service.
2. The sending device scans for nearby devices.
3. The sending device discovers the BlueTap GATT service.
4. The GATT client connects to the GATT server.
5. The devices exchange the defined payment message through a characteristic.
6. The receiving device acknowledges the local exchange.
7. The payment remains pending backend reconciliation until connectivity is available.

### Development service UUID

The experimental GATT service UUID used during development:

```text
7a1b0001-5a2c-4f80-9d31-6e8b2c4a1000
```

This is a project-specific development UUID, not a registered payment standard.

**Important:** BLE provides a local communication channel. It does not itself authenticate a bank account, guarantee that funds are available, or settle a payment. Those responsibilities belong to a secure payment protocol and the backend.

---

## Backend API

Local backend base URL:

```text
http://localhost:8080
```

The following endpoints are present in the backend implementation reviewed for this README.

| HTTP method | Endpoint | Description |
|---|---|---|
| POST | `/auth/login` | Authenticate and generate a JWT |
| POST | `/createAccount` | Create a bank account |
| GET | `/info/{accountNumber}` | Retrieve account information |
| PUT | `/updateAccount/{accountNumber}` | Update account information |
| DELETE | `/deleteAccount/{accountNumber}` | Delete an account |
| POST | `/transfer` | Transfer money between accounts |
| POST | `/encrypted/transfer` | Process an AES-GCM encrypted transfer payload |
| POST | `/offline/reserve` | Reserve funds for offline use |
| POST | `/offline/settle` | Settle an offline payment |
| POST | `/offline/return` | Return unused offline funds |
| GET | `/offline/accounts` | List accounts for the demo selector |

Other banking functionality, including customer, deposit, withdrawal, transaction-history, and mini-statement operations, is also part of the backend project. Refer to the actual controller mappings in the source code for their exact endpoint paths and request formats.

### Login example

```http
POST /auth/login
Content-Type: application/json
```

```json
{
  "username": "YOUR_USERNAME",
  "password": "YOUR_PASSWORD"
}
```

A successful response includes an access token:

```json
{
  "error": false,
  "message": "Login successful",
  "tokenType": "Bearer",
  "accessToken": "YOUR_ACCESS_TOKEN",
  "expiresIn": 900
}
```

### Encrypted transfer

The backend exposes:

```http
POST /encrypted/transfer
Content-Type: application/json
```

The request body contains a Base64-encoded encrypted payload:

```json
{
  "data": "BASE64_ENCODED_AES_GCM_PAYLOAD"
}
```

The backend decrypts the payload and maps the JSON into a transfer request before calling the transfer service.

---

## Project structure

The complete project is organized conceptually into three components.

```text
BlueTap/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/javaRestApi/BankingApplicationRestApi/
│   │   │   │       ├── Configure/
│   │   │   │       ├── Controller/
│   │   │   │       │   ├── Account/
│   │   │   │       │   ├── Auth/
│   │   │   │       │   ├── Customer/
│   │   │   │       │   ├── Deposit/
│   │   │   │       │   ├── MiniStatement/
│   │   │   │       │   ├── Offline/
│   │   │   │       │   ├── Transfer/
│   │   │   │       │   └── Withdrawal/
│   │   │   │       ├── Model/
│   │   │   │       ├── Repository/
│   │   │   │       ├── security/
│   │   │   │       └── service/
│   │   │   └── resources/
│   │   │       └── application.yaml
│   │   └── test/
│   └── pom.xml
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   ├── package.json
│   └── vite.config.js
│
├── bluetooth-companion/
│   └── BlueTap.Bluetooth/
│       ├── ...
│       └── ...
│
└── README.md
```

The tree above is a suggested consolidated layout for the complete project. The existing GitHub repository currently contains the backend source at its repository root; the frontend and Bluetooth companion were developed separately and can be added later.

---

## Prerequisites

### Backend

- JDK compatible with the project's Maven configuration.
- MySQL Server.
- Git.
- Maven, or the included Maven Wrapper.

### Frontend

- Node.js and npm.
- React and Vite dependencies from the frontend `package.json`.

### Bluetooth companion

- Windows with Bluetooth Low Energy support.
- .NET 10 SDK.
- A compatible Bluetooth adapter.
- Bluetooth permissions and Windows capabilities configured for the application.

---

## Backend setup

### 1. Clone the repository

```bash
git clone https://github.com/nitish-2323/BlueTap.git
cd BlueTap
```

### 2. Create the MySQL database

```sql
CREATE DATABASE bankingapplication;
```

### 3. Configure environment variables

The backend reads database credentials and cryptographic secrets from environment variables.

**Windows PowerShell:**

```powershell
$env:DB_USERNAME="your_mysql_username"
$env:DB_PASSWORD="your_mysql_password"
$env:JWT_SECRET="your_long_random_jwt_secret"
$env:AES_SECRET="your_base64_encoded_32_byte_aes_key"
```

**macOS/Linux:**

```bash
export DB_USERNAME="your_mysql_username"
export DB_PASSWORD="your_mysql_password"
export JWT_SECRET="your_long_random_jwt_secret"
export AES_SECRET="your_base64_encoded_32_byte_aes_key"
```

Generate a 32-byte AES key and encode it using Base64. For example:

```bash
openssl rand -base64 32
```

Use the generated output as `AES_SECRET`. Do not commit actual secrets to GitHub.

### 4. Build and run the backend

**Windows:**

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

**macOS/Linux:**

```bash
chmod +x ./mvnw
./mvnw clean package
./mvnw spring-boot:run
```

The backend uses port `8080` by default unless another port is configured.

---

## Frontend setup

The React/Vite frontend is a separate companion project.

After placing its source in the `frontend` directory:

```bash
cd frontend
npm install
npm run dev
```

The development frontend used:

```text
http://localhost:5173
```

The backend used:

```text
http://localhost:8080
```

Configure the frontend API service to use the backend base URL. For protected endpoints, attach the JWT as a bearer token.

The exact scripts depend on the frontend's `package.json`.

---

## Bluetooth companion setup

The Bluetooth companion is a separate C#/.NET Windows project.

After placing the project in `bluetooth-companion/BlueTap.Bluetooth`:

```powershell
cd bluetooth-companion/BlueTap.Bluetooth
dotnet restore
dotnet build
```

Run the application using the commands supported by its implementation. The development prototype explored operations such as checking the adapter, scanning, advertising, and hosting a GATT server.

Bluetooth support depends on the Windows version, adapter capabilities, permissions, and the specific BLE APIs used by the application.

---

## Environment configuration

The backend's `application.yaml` uses these environment variables:

| Variable | Purpose |
|---|---|
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `JWT_SECRET` | JWT signing secret |
| `AES_SECRET` | Base64-encoded 256-bit AES key |

Never push `.env` files, database passwords, JWT signing keys, AES keys, or real user data to the repository.

---

## Security design and limitations

BlueTap is a learning prototype. The current implementation should not be treated as secure enough for real financial transactions.

Areas that require additional engineering before production use include:

- **Authorization:** Verify that the authenticated user is allowed to operate on each requested account. Authentication alone is not account-level authorization.
- **Atomic ledger updates:** Use concurrency-safe balance updates and database transactions for every financial operation.
- **Offline credential authenticity:** Use server-issued, signed, device-bound, single-use payment credentials.
- **Replay protection:** Reject reused payment references and duplicate settlement requests.
- **Idempotency:** Ensure retries cannot credit a receiver more than once.
- **Reservation accounting:** Track reserved, spent, and remaining amounts on the server.
- **Expiry enforcement:** Validate reservation expiry on the server, not only in the frontend.
- **Refund validation:** Only return the verified unused portion of a reservation.
- **Key management:** Protect, rotate, and securely provision cryptographic keys.
- **Transport security:** Use HTTPS/TLS for network communication.
- **Auditability:** Maintain reliable transaction logs and monitor suspicious activity.
- **Input validation:** Validate all request fields and reject invalid or unexpected values.

The current `/offline/settle` endpoint accepts a client-provided `alreadyReserved` flag and has a fallback receiver-selection behavior. These are demonstration shortcuts, not safe production payment rules. A production design must never trust a client flag as proof that money was reserved and must never silently redirect a payment to an unrelated account.

---

## Testing

Suggested validation scenarios:

1. Create an account and retrieve its information.
2. Authenticate and verify the JWT response.
3. Perform a normal account transfer.
4. Submit a valid encrypted transfer payload.
5. Reserve an amount smaller than the available balance.
6. Attempt to reserve more than the available balance.
7. Try reserving an invalid or non-positive amount.
8. Settle a test offline payment after reconnecting.
9. Return unused reserved funds.
10. Verify the resulting transaction records and balances.
11. Test repeated settlement requests and simultaneous requests.
12. Test local browser communication and BLE communication separately.

Use Postman for backend API testing. Run the automated backend tests with:

```bash
./mvnw test
```

On Windows:

```powershell
.\mvnw.cmd test
```

---

## Future improvements

- Consolidate backend, frontend, and Bluetooth companion into one repository.
- Add OpenAPI/Swagger documentation.
- Add comprehensive JUnit and Mockito tests.
- Implement server-signed offline vouchers and one-time redemption.
- Add idempotent settlement and replay protection.
- Add server-enforced reservation expiry and remaining-balance accounting.
- Improve database locking and ledger consistency for concurrent transfers.
- Define and document the BLE GATT characteristic payload format.
- Test BLE communication across multiple physical devices.
- Add Docker and Docker Compose for backend and MySQL.
- Add CI/CD pipelines and automated dependency/security checks.
- Improve monitoring, audit logging, and operational error handling.

---

## Author

**Nitish Thakur**

- GitHub: [nitish-2323](https://github.com/nitish-2323)
- Project repository: [BlueTap](https://github.com/nitish-2323/BlueTap)

---

If you find the project interesting, feel free to explore the repository and share feedback.
