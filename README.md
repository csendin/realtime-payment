# Real-Time PIX Payment Flow

This repository contains a Flask-based payment prototype that demonstrates how a PIX payment request can be created, represented as a QR code, confirmed through an API flow, and reflected in the browser in real time through WebSockets. The project is designed as a learning-oriented backend implementation that highlights practical software engineering concepts rather than a production-ready payment platform.

## Overview

The application simulates a simple payment experience in which a user can create a payment request, receive a QR code for PIX-based payment, and see the payment status update once confirmation is received. The backend combines routing, persistence, file generation, and real-time communication to provide a complete end-to-end workflow.

## What I Learned

This project was an opportunity to practice several core backend and software engineering skills:

- Software architecture: I structured the application around a small but clear separation of concerns between routes, models, and supporting modules.
- API design: I implemented REST-style endpoints for creating payments, serving QR code assets, and handling confirmation callbacks.
- Database modeling: I modeled a payment entity with fields such as value, status, QR code reference, and expiration date.
- ORM usage: I used Flask-SQLAlchemy to map Python objects to a relational database and to simplify persistence operations.
- File handling: I learned how to generate and store image files dynamically, which introduced practical considerations around path management and asset serving.
- Real-time communication: I used Socket.IO and WebSockets to push payment confirmation events to the client without requiring a full page refresh, which taught me how to build lightweight event-driven updates and coordinate backend state changes with the UI.
- Payment processing flow: I explored the lifecycle of a digital payment request, including initiation, confirmation, and status update.
- Testing: I wrote automated tests around QR code generation to validate that core behavior works as expected.
- Validation and error handling: I implemented basic request validation and response handling to reject malformed or missing payment data.
- Configuration awareness: I reinforced the importance of keeping secrets and environment-specific settings out of source code and using configuration-driven setups in future iterations.

## Main Features

- Create PIX payment requests with an associated monetary value
- Generate QR code images for each payment
- Serve generated QR code assets through dedicated endpoints
- Confirm payments through a backend confirmation route
- Broadcast payment confirmation events to connected clients in real time through WebSockets
- Render pending and confirmed payment pages with dynamic status information
- Validate incoming request data and return clear error responses
- Test core QR code generation logic with pytest

## Technical Highlights

- Flask application with route-based request handling
- SQLAlchemy model layer for payment persistence
- Lightweight layered structure with separate modules for business logic and database wiring
- RESTful endpoints for create, read, and confirm actions
- Event-driven real-time updates using Socket.IO and WebSockets
- Basic input validation and status checks for payment integrity
- SQLite-backed persistence for local development and prototyping

## Tech Stack

### Backend

- Python
- Flask
- Flask-SQLAlchemy
- Flask-SocketIO
- Jinja2

### Database

- SQLite

### Testing

- pytest

### Dev Tools

- Virtual environments
- pip
- Git

### Infrastructure

- Local development environment
- File-based asset generation for QR codes

## Project Structure

The repository is organized to keep the application easy to follow:

- app.py: application entry point and HTTP route definitions
- models/payment.py: payment model definition and serialization logic
- payments/pix.py: PIX-related payment and QR code generation logic
- repository/database.py: SQLAlchemy initialization and shared database instance
- templates/: HTML templates for payment pages and confirmation views
- static/: CSS assets and generated QR code images
- tests/: automated tests for the core payment behavior

## Challenges

Several implementation details made this project especially valuable as a learning experience:

- Translating a simplified payment flow into a realistic backend workflow without relying on a full payment gateway
- Keeping the payment state consistent across database updates and real-time notifications
- Managing generated QR code files and ensuring they could be served correctly from the application
- Synchronizing database state with WebSocket notifications so payment confirmation reached the client as soon as the backend accepted the change
- Designing a simple but understandable structure that could be extended later with more robust services and validation

## Future Improvements

The current implementation is intentionally small, but several improvements would make it more production-ready:

- Move configuration values such as secret keys and database settings to environment variables
- Add authentication and authorization for protected actions
- Introduce database migrations instead of relying on direct schema setup
- Add background jobs for scheduled cleanup or expiration handling
- Dockerize the application for easier deployment and reproducibility
- Integrate a real payment provider or webhook-based confirmation flow
- Expand test coverage for routes, validation, and real-time behavior

## Running Locally

1. Clone the repository.
2. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Run the application:

```bash
python app.py
```

5. Open the application in your browser and create a payment request through the available endpoint.

Example request:

```bash
curl -X POST http://127.0.0.1:5000/payments/pix \
  -H "Content-Type: application/json" \
  -d '{"value": 50.0}'
```

## WebSocket Flow

When a payment is confirmed, the server updates the database record, emits a Socket.IO event associated with the payment, and the client can react immediately without reloading the page. This pattern demonstrates how real-time communication can be used to bridge backend state changes and user-facing updates in a lightweight and practical way.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | /payments/pix | Create a new PIX payment request |
| GET | /payments/pix/qr-code/<file_name> | Serve a generated QR code image |
| POST | /payments/pix/confirmation | Confirm a payment using the bank payment identifier |
| GET | /payments/pix/<payment_id> | Render the payment page for a specific payment |

## Screenshots

![Payment screen](.github/screenshot_1.png)

![QR code payment flow](.github/screenshot_2.png)

![Confirmed payment view](.github/screenshot_3.png)

## Key Takeaways

This project demonstrates a practical backend workflow built with Flask, SQLAlchemy, and real-time communication. It showcases core engineering skills such as API design, persistence, validation, file handling, and the ability to turn a business process into a working application.
