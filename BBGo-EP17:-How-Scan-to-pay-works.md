## In case of dynamic QR code generated for each payment.

Scan to pay process is divided into two parts
1. Merchant generates QR code and displays it.
2. Consumer scans and pays.

### Merchant generates QR code and displays it.

1. Cashier clicks checkout button.
2. The orders total amount and order ID is sent to the Payment Service Provider ( PSP ).
3. PSP Saves this in DB and generates a QR code URL.
4. this QR code URL is sent back to Cashier.
5. Checkout terminal then displays this QR code.

### Consumer scans and pays

1. Consumer scans QR code using Digital Wallet.
2. On "Pay" Wallet app notifies PSP.
3. PSP Marks QR code as payed and notifies wallet as success.
4. PSP also notifies Merchant consumer as payed.
