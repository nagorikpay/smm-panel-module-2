<p align="center">
  <img src="https://raw.githubusercontent.com/nagorikpay/nagorikpay/main/assets/logo.png" alt="NagorikPay" width="340" />
</p>

# NagorikPay SMM Panel Module

Accept payments in your SMM panel through [NagorikPay](https://nagorikpay.com) (bKash, Nagad, Rocket, Upay and bank).

## Files

| File | Purpose |
| --- | --- |
| `addfunds.php` | Creates the NagorikPay payment when a user adds funds |
| `payment.php` | Callback handler — verifies the payment and credits the user balance |
| `ajax_data.php` | Admin payment-method settings form (API key, exchange rate) |
| `payment_methods.sql` | Registers the NagorikPay payment method in the database |

## Installation

1. Back up your panel files and database first.
2. Import `payment_methods.sql` into your panel database. This adds the `nagorikpay` payment method (id `133`).
3. Merge the NagorikPay blocks from `addfunds.php`, `payment.php` and `ajax_data.php` into the matching files of your SMM panel, keeping your existing code intact.
4. In the admin panel, open the NagorikPay payment method settings and enter:
   - **API Key** — your NagorikPay brand API key
   - **Exchange Rate** — panel currency to BDT rate
   - Minimum / maximum payment amounts
5. Set the payment method visibility to **Active**.

## How it works

- The user enters an amount on the Add Funds page and is redirected to NagorikPay to pay.
- NagorikPay returns the user to `payment/nagorikpay` and also sends a webhook to the same address.
- The callback verifies the transaction server-to-server with NagorikPay, checks the paid amount, and only then credits the user balance (including any configured bonus).

## Support

- Website: https://nagorikpay.com
- Email: support@nagorikpay.com
- Developer docs: https://nagorikpay.com/developers
