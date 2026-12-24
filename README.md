<p align="center">
  <img src="docs/images/logo.png" alt="Restaurant logo" width="140">
</p>

<h1 align="center">Restaurant POS</h1>

<p align="center">
  A desktop point of sale for takeaway and table service, with thermal ticket printing.<br>
  Built with Electron, React and lowdb. The interface is in French and prices are in Algerian dinars (D.A).
</p>

![Takeaway screen with menu categories, items and the current order](docs/images/takeaway.png)

<sub>Screenshots show the app's real interface filled with made-up sample data.</sub>

## Contents

- [What it does](#what-it-does)
- [Getting started](#getting-started)
- [How to use it](#how-to-use-it)
- [Architecture](#architecture)
- [Known limitations](#known-limitations)

## What it does

| Screen | In the app | Purpose |
| --- | --- | --- |
| Takeaway | **À emporter** | Build an order, print tickets, take payment |
| Dine-in | **Sur place** | Open orders for 15 tables and close them later |
| Menu | **Menu** | Add, edit and delete items by category, flag pizzas |
| Staff | **Personnel** | Employees and their expenses, paid or unpaid |
| Sales | **Ventes** | Today's total and past totals |
| Settings | **Paramètres** | Restaurant details, password, printers, counters |

<p align="center">
  <img src="docs/images/home.png" alt="Home screen with six large buttons" width="70%">
</p>

## Getting started

You need [Node.js](https://nodejs.org/) with npm. The `usb` package is a native module, so your system may also need C++ build tools.

```bash
git clone https://github.com/solxire88/restaurant-pos.git
cd restaurant-pos
npm install
npm start
```

Use `npm install`, not `npm ci`: the lock file is currently out of sync with `package.json`.

| Command | What it does |
| --- | --- |
| `npm start` | Run the app in development (Electron Forge + Vite) |
| `npm run package` | Package the app into `out/` |
| `npm run make` | Build installers for your platform |
| `npm run make:ia32` | Build 32-bit Windows installers |

## How to use it

### 1. First run

1. Open **Paramètres** and set the restaurant name and phone number. Both are printed on tickets.
2. Change the owner password. The default is `admin`, and it protects **Personnel** and **Ventes**.
3. Choose a printer mode:

| Mode | Kitchen tickets | Customer and table tickets |
| --- | --- | --- |
| Single printer | USB | USB |
| Dual printers | Ethernet (IP and port, default 9100) | USB |

4. Open **Menu** and add your items. Tick **Pizza** to have an item printed on a separate pizza ticket in the kitchen.

![Settings screen with restaurant details and printer mode](docs/images/settings.png)

![Menu screen with categories, items and the actions panel](docs/images/menu.png)

### 2. Take an order

![Order flow for takeaway, dine-in and end of day](docs/images/order-flow.svg)

**Takeaway.** Tap items to add them, then press the cart button. Print the client or kitchen ticket if you need it, then press **Terminer le paiement**.

![Order summary with ticket buttons and the finish payment button](docs/images/takeaway-checkout.png)

**Dine-in.** Pick a table, add items and press the cart button. The order appears under **Tables occupées**.

![Table order screen with two items in the order](docs/images/table-order.png)

![Table grid with the list of occupied tables](docs/images/dinein.png)

Click an occupied table to print its table, kitchen or client ticket, and to close the bill.

![Table summary with three ticket buttons and the finish payment button](docs/images/table-bill.png)

### 3. End of day

In **Paramètres**, press **Réinitialiser le compteur et ventes**. This saves the current total in the sales history under today's date, sets the total to zero and restarts the order counter. The history keeps the last 100 entries.

![Sales screen with today's total and previous totals](docs/images/sales.png)

### Staff expenses

**Personnel** lists expenses per employee. Click a status to switch between paid (**Payé**) and unpaid (**Non payé**).

![Staff expenses table](docs/images/staff.png)

## Architecture

The React interface never touches the disk or the printers directly. It calls `window.api`, defined in the preload script, which forwards each call over Electron IPC to the main process.

![Architecture: React renderer, preload bridge, Electron main process, lowdb and ESC/POS printers](docs/images/architecture.svg)

```text
src/
├── electron/
│   ├── main.js            window and startup
│   ├── preload.js         the window.api bridge
│   ├── ipcHandlers.js     menu, staff, order, sales and print handlers
│   ├── database.js        lowdb setup and default settings
│   └── printHelpers.js    ESC/POS ticket layouts (USB and Ethernet)
└── renderer/
    ├── pages/             one file per screen
    ├── components/        sidebar, order panel, table panel, summary modal
    └── assets/            logo and Lato fonts
```

Data is stored in a single `db.json` file in Electron's `userData` folder, so it stays on the machine.

## Known limitations

- A dine-in bill is added to the daily total twice: once when the order is saved and again when the payment is finished.
- The password is a simple screen lock stored as plain text in `db.json`. It is not real access control.
- The number of tables (15) and the menu categories are fixed in the code.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)
