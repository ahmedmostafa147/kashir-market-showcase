![Kashir Market](docs/banner.jpg)

# Kashir Market (كاشير ماركت)

A point-of-sale app for small grocery shops in Egypt. It turns an Android phone into a cashier, a stock book and a customer credit book, in Arabic, and it works without internet.

![Kashir Market](docs/cover.jpg)

**Status:** version 1.0 is being prepared for Google Play.

## Screens

| Today | Cart | Payment | Products |
|---|---|---|---|
| ![Today's summary](docs/home.jpg) | ![Cart](docs/cart.jpg) | ![Payment](docs/payment.jpg) | ![Products](docs/catalog.jpg) |
| **Stock** | **Credit book** | **Reports** | **Invoice** |
| ![Stock](docs/stock.jpg) | ![Customer credit book](docs/credit-book.jpg) | ![Reports](docs/reports.jpg) | ![Invoice](docs/invoice.jpg) |

The shop and customers in these screens are sample data.

## What it does

- **Selling:** scan with the phone camera or an external reader, sell by piece, weight or carton, read electronic-scale barcodes, apply discounts, and hold an invoice to serve someone else.
- **Payment:** cash, card or customer credit. Receipts go out as PDF or to a thermal printer.
- **Stock:** several barcodes and pack sizes per product, stock counts, damaged goods, a log of every movement, and low-stock alerts.
- **Credit book:** each customer's balance after every transaction, with a WhatsApp reminder.
- **Reports:** net profit after cost and expenses, cash drawer, best sellers.
- **Staff:** a PIN for the owner and each cashier. Cashiers do not see cost or profit.
- **Backup:** to the server or to the phone.

## Engineering

- Flutter and Riverpod, one folder per feature with domain, data and presentation layers.
- Offline first: shop data lives in SQLite on the device. Supabase handles accounts, subscriptions and backup.
- 191 automated tests, including one that enforces the architecture rules.
- Emails and phone numbers are removed from crash reports before they leave the device.

## Source code

The source code is private because this is a commercial product. I'm happy to walk through the code and architecture in an interview.

---

كاشير ماركت: كاشير ومخزن ودفتر شكك لمحلك من الموبايل، وبيشتغل من غير نت.

Built by [Ahmed Mostafa](https://github.com/ahmedmostafa147)
