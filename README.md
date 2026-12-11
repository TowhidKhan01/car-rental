# FleetDesk – Car Rental Management

A car rental management web app that runs in the browser as a single page (`index.html`).

## Features

- **Fleet**: browse rental cars and their details
- **Compliance**: track registration and insurance expiry dates, with links to each Australian state's rego check
- **Running costs**: record expenses per vehicle
- **Bookings**: bookings for the same car can't overlap
- **Receipts**: view and print booking receipts
- **Reports**: weekly and monthly income and cost reports
- **Users**: sign-in with staff accounts and roles
- Light and dark modes

## Running it

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

> This is a demo with sample data. Data lives in the browser only, and the built-in sign-in is not a secure backend. Add a real server and database before using it with real customers.
