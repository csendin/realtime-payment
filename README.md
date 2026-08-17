<div align="center">

# 💸 Real-Time PIX Payment Flow

**A payment prototype featuring PIX QR Code generation and real-time WebSocket notifications.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.3-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://flask-socketio.readthedocs.io/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

[Features](#-features) •
[Architecture](#️-architecture) •
[Running Locally](#-running-locally) •
[Endpoints](#-api-endpoints) •
[WebSocket Flow](#-websocket-flow)

</div>

<br>

**Real-Time PIX Payment Flow** simulates an end-to-end PIX payment experience: a user creates a payment request, receives a QR Code to pay it, and sees the status update in real time as soon as confirmation arrives — no page refresh required. This is a **learning-oriented** project, built to demonstrate practical backend engineering concepts rather than serve as a production-ready payment platform.

<br>

## ✨ Features

- 💳 **PIX payment creation** with an associated monetary value
- 🔳 **Dynamic QR Code generation** for each payment
- 📡 **Real-time notifications** via WebSocket (Socket.IO) when a payment is confirmed
- 🖼️ **Asset serving** — generated QR Codes are served through dedicated endpoints
- ✅ **Payment confirmation** through a backend callback route
- 🧾 **Page rendering** for pending and confirmed payment states
- 🛡️ **Request validation**, rejecting malformed or missing payment data
- 🧪 **Automated tests** for the QR Code generation logic (pytest)

<br>

## 🏗️ Architecture

The project follows a small but clearly layered structure, separating routing, data modeling, and business logic:

```
Client → Flask Route (app.py) → PIX Logic (payments/pix.py) → Model (models/payment.py) → SQLite
                                                                        ↓
                                                       Socket.IO Event → Client (real-time)
```

| Layer | Responsibility |
|---|---|
| **`app.py`** | Application entry point and HTTP route definitions. |
| **`payments/pix.py`** | PIX business logic: payment creation and QR Code generation. |
| **`models/payment.py`** | Payment data model and serialization. |
| **`repository/database.py`** | SQLAlchemy initialization and the shared database instance. |
| **`templates/`** | Jinja2 views for payment pages. |
| **`static/`** | Static assets (CSS and generated QR Code images). |

<details>
<summary><b>🔸 Event-driven communication</b></summary>
<br>

When a payment is confirmed, the backend updates the database record and emits a Socket.IO event tied to that specific payment. The already-connected client reacts instantly — no polling, no page reload.
</details>

<details>
<summary><b>🔸 File generation & serving</b></summary>
<br>

Each payment dynamically generates a QR Code image (via `qrcode` + `Pillow`), stores it on disk, and serves it through a dedicated endpoint — which requires careful handling of file paths and naming.
</details>

<br>

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Language** | Python |
| **Web Framework** | Flask |
| **ORM** | Flask-SQLAlchemy |
| **Real-time** | Flask-SocketIO / WebSockets |
| **Templating** | Jinja2 |
| **QR Code** | `qrcode` + `Pillow` |
| **Database** | SQLite |
| **Testing** | pytest |

<br>

## 📂 Project Structure

```
.
├── .github/                 # Screenshots and repository assets
├── models/
│   └── payment.py           # Payment model and serialization
├── payments/
│   └── pix.py                # PIX payment & QR Code generation logic
├── repository/
│   └── database.py           # SQLAlchemy initialization
├── templates/                 # HTML pages (pending / confirmed)
├── static/                    # CSS and generated QR Codes
├── tests/                      # Automated tests (pytest)
├── app.py                      # Entry point and HTTP routes
└── requirements.txt
```

<br>

## 🚀 Running Locally

### Prerequisites

- Python 3.x
- `pip` and `venv`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/csendin/realtime-payment.git
cd realtime-payment

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate      # Windows PowerShell: .venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt
```

### Running

```bash
python app.py
```

The app runs at **`http://127.0.0.1:5000`**.

### Example request

```bash
curl -X POST http://127.0.0.1:5000/payments/pix \
  -H "Content-Type: application/json" \
  -d '{"value": 50.0}'
```

<br>

## 📡 WebSocket Flow

When a payment is confirmed:

1. The backend updates the payment record in the database.
2. A **Socket.IO** event tied to that payment is emitted.
3. The connected client reacts immediately, updating the UI without a page reload.

This pattern demonstrates how to bridge backend state changes and user-facing updates in a lightweight, event-driven way.

<br>

## 📌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/payments/pix` | Create a new PIX payment request |
| `GET` | `/payments/pix/qr-code/<file_name>` | Serve a generated QR Code image |
| `POST` | `/payments/pix/confirmation` | Confirm a payment using the bank payment identifier |
| `GET` | `/payments/pix/<payment_id>` | Render the payment page for a specific payment |

<br>

## 🖼️ Screenshots

<div align="center">

<img src="https://github.com/csendin/realtime-payment/raw/master/.github/screenshot_1.png" width="75%" alt="Payment screen" />
<img src="https://github.com/csendin/realtime-payment/raw/master/.github/screenshot_2.png" width="75%" alt="QR code payment flow" />
<img src="https://github.com/csendin/realtime-payment/raw/master/.github/screenshot_3.png" width="75%" alt="Confirmed payment view" />

</div>

<br>

## 🧗 Challenges

- Translating a simplified payment flow into a realistic backend workflow without relying on a full payment gateway.
- Keeping payment state consistent across database updates and real-time notifications.
- Managing dynamically generated QR Code files and ensuring they were served correctly.
- Synchronizing database state with WebSocket events so confirmation reached the client as soon as the backend accepted the change.

<br>

## 🔮 Future Improvements

- [ ] Move secret keys and database settings to environment variables
- [ ] Add authentication and authorization for protected actions
- [ ] Introduce database migrations instead of direct schema setup
- [ ] Add background jobs for scheduled cleanup or expiration handling
- [ ] Dockerize the application for easier deployment and reproducibility
- [ ] Integrate a real payment provider or webhook-based confirmation flow
- [ ] Expand test coverage for routes, validation, and real-time behavior

<br>

## 📚 What This Project Demonstrates

This project was built as a practical backend exercise, reinforcing:

- **Software architecture** — a clear separation of concerns between routes, models, and supporting modules.
- **API design** — REST-style endpoints for creating, reading, and confirming payments.
- **Data modeling** — a payment entity with value, status, QR Code reference, and expiration.
- **ORM usage** — Flask-SQLAlchemy for mapping Python objects to a relational database.
- **File handling** — dynamic generation and storage of image files, with path management.
- **Real-time communication** — Socket.IO/WebSockets for lightweight, event-driven updates.
- **Payment processing flow** — initiation, confirmation, and status updates.
- **Testing** — automated validation of the core QR Code generation logic.
- **Validation & error handling** — rejecting malformed or missing request data.
