# OrderFlow

OrderFlow is a web-based order management system for beverage distributors. It helps manage client outlets, beverage products, customer orders, order status, and Excel-based order updates through a responsive browser interface.

## Features

- User setup, login, logout, and password reset
- Session-based authentication and route protection
- Add, edit, search, filter, paginate, and delete client outlets
- Add, edit, search, paginate, and delete beverage products
- Create and edit orders for active clients
- Manage multiple products within one order
- Calculate quantity, case, discount, and grand totals
- Track orders as pending or delivered
- Search and filter orders by order number, client, or status
- Check for potential duplicate orders while creating or editing
- Export orders to Excel
- Import distributor Excel updates to mark orders as delivered
- SQLite database with automatic table creation

## Tech Stack

- Python
- FastAPI
- SQLAlchemy
- SQLite
- Pydantic
- Jinja2
- Bootstrap
- OpenPyXL
- Bcrypt

## Project Structure

```text
Orderflow/
├── app/
│   ├── database/
│   │   ├── database.py
│   │   └── models.py
│   ├── routers/
│   │   ├── auth.py
│   │   ├── beverages.py
│   │   ├── clients.py
│   │   └── orders.py
│   ├── static/
│   ├── templates/
│   ├── dependencies.py
│   ├── excelsheet.py
│   ├── validation.py
│   └── main.py
├── app.db
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Windows PowerShell or Command Prompt

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd Orderflow
```

2. Create and activate a virtual environment:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, use Command Prompt or run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
uvicorn app.main:app --reload
```

Open <http://127.0.0.1:8000> in a browser.

The SQLite database and tables are created automatically on the first application start. On the first visit, create the initial admin user through the setup page.

## Usage

1. Create the initial account using the setup page.
2. Log in with your username and password.
3. Add or manage client outlets under **Clients**.
4. Add or manage beverage products under **Beverages**.
5. Create an order, select a client, and add one or more products.
6. Review the calculated grand total and save the order.
7. Use duplicate checking before saving to review potentially repeated orders.
8. Export an order to Excel or import an updated distributor Excel file.

## Excel Export and Import

Order exports contain:

- Order number
- Client
- Beverage name
- MRP
- Quantity
- Cases
- Discount
- Total price
- Delivery status

The import process reads the order number and status from the Excel file and updates the matching order as delivered when all items are marked as delivered.

## Data Model

The application uses the following main entities:

- `User` — application account
- `Client` — outlet name, location, and active status
- `Beverage` — product name, quantity, and price
- `Order` — client, status, grand total, and creation date
- `OrderItem` — beverage, MRP, quantity, cases, discount, and item total
