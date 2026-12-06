# ERPNext Configuration (Grazia / Geek Restaurant)

ERPNext is the system of record for the restaurant: menu items, prices, the walk-in customer and Sales Orders.

## What is configured

- Company: Grazia (abbreviation G3), warehouse Stores - G3
- Item groups: Pizzas, Drinks, Sides, Desserts
- Price list: Standard Selling
- Customer: Walk-in Customer (Individual)
- API key and secret generated for the backend integration

## Contents

- `docs/ERPNEXT-SETUP.pdf`: full setup and rebuild guide

## How orders appear in ERPNext

Each kiosk order is created as a Sales Order for Walk-in Customer. The public order number (A1001...) is stored in Customer's Purchase Order. Payment is recorded as a Comment on the Sales Order, for example "Order A1005 paid (CASH) 265 by cashier:Gian". The Sales Order status stays To Deliver and Bill. Kitchen status is kept in the backend.

## Start and stop

ERPNext runs in Docker Desktop (frappe_docker). After a restart, start the db and redis containers first, then the backend and queues, then the frontend, websocket and scheduler. Check with `curl http://localhost:8080/api/method/ping`.

## Security notes

API keys are stored only in the backend `.env` file, never in Git. The key currently belongs to a personal user. A dedicated integration user with limited permissions is the recommended setup.
