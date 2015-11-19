# PayPal Express

Options described below can be changed in Administrator Panel → PayPal Express Payment Method edit. Options marked as "Advanced settings" are inside Advanced settings dropdown.

|     Braintree Option     |  Spree Braintree Option  |             Description              | Default value |
| ------------------------ |:------------------------:| ------------------------------------:| ------- |
| Production Merchant ID   | Merchant | Merchant identifier is needed for proper gateway functioning. [More information](https://developers.braintreepayments.com/start/go-live/ruby#go-live) |
| Public Key               | Public key | Public key is needed for proper gateway functioning. [More information](https://developers.braintreepayments.com/start/go-live/ruby#go-live) |
| Private Key               | Private key | Private key is needed for proper gateway functioning. [More information](https://developers.braintreepayments.com/start/go-live/ruby#go-live) |
| Advanced Fraud Tools     | Advanced Fraud Tools (Advanced settings) | Enabling Advanced Fraud Tools will add fraud protection for Vault payments. [More information](https://developers.braintreepayments.com/guides/advanced-fraud-tools/overview) | Disabled |
| Descriptor name          | Card or Bank statement name (Advanced settings) | Card or Bank statement name will be displayed on consumer’s bank or card statement. [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#descriptor.name) |
| Store in Vault  | Store Payment in Vault (Advanced settings) | Store Payment in Vault describes Vault behaviour. It can be set to always store payment, to store only successful payments, or not to store payment at all. [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#storing-in-vault) | Do not store |
| Store Shipping Address in Vault  | Pass Billing and Shipping Address (Advanced settings) | Pass Billing and Shipping Address determines whether addresses should be always associated with user. Parameter is only used when payment is stored in Vault [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#options.store_shipping_address_in_vault) | Disabled |
| Display Name  | PayPal Display Name (Advanced settings) | PayPal Display Name is the merchant name displayed inside of the PayPal lightbox. [More information](https://developers.braintreepayments.com/guides/paypal/client-side/javascript/v2#options) |
|               | PayPal Display on Cart (Advanced settings) | PayPal Display on Cart toggles visibility of PayPal Express button. | Enabled |
| Submit for Settlement  | Auto Capture (Advanced settings) | Auto Capture determines whether an authorized transaction is submitted for settlement [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#options.submit_for_settlement) | Use App Default (false) |