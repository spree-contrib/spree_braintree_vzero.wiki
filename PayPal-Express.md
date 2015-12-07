Options described below can be changed in Administrator Panel → PayPal Express Payment Method edit in General settings section.

|  Spree Braintree Option  |     Braintree Option     |             Description              | Default value |
| ------------------------ |:------------------------:| -------------------------------------| :------- |
| Merchant ID   | Merchant ID | Merchant identifier is needed for proper gateway functioning. <a href="https://developers.braintreepayments.com/start/go-live/ruby#go-live" target="_blank">More information</a> |
| Public Key               | Public key | Public key is needed for proper gateway functioning. <a href="https://developers.braintreepayments.com/start/go-live/ruby#go-live" target="_blank">More information</a> |
| Private Key               | Private key | Private key is needed for proper gateway functioning. <a href="https://developers.braintreepayments.com/start/go-live/ruby#go-live" target="_blank">More information</a> |
| Auto Capture | Submit for Settlement | Auto Capture determines whether an authorized transaction is submitted for settlement <a href="https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#options.submit_for_settlement" target="_blank">More information</a> | Use App Default (false) |
| Active |  | Active setting determines whether payment method will be available for customers. If set to "No", this payment method will not be used. | Yes |

Options described below can be changed in Administrator Panel → PayPal Express Payment Method edit in Advanced settings dropdown section.

|  Spree Braintree Option  |     Braintree Option     |             Description              | Default value |
| ------------------------ |:------------------------:| -------------------------------------| :------- |
| Card or Bank statement name | Descriptor name | Card or Bank statement name will be displayed on consumer’s bank or card statement. <a href="https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#descriptor.name" target="_blank">More information</a> |
| Advanced Fraud Tools     | Advanced Fraud Tools | Enabling Advanced Fraud Tools will add fraud protection for Vault payments. <a href="https://developers.braintreepayments.com/guides/advanced-fraud-tools/overview" target="_blank">More information</a> | Disabled |
| Kount Merchant | Kount ID | Kount Merchant ID is used to determine Kount account, which provides advanced fraud detection technology. <a href="https://developers.braintreepayments.com/guides/advanced-fraud-tools/client-side/javascript/v2#direct-fraud-tool-integration" target="_blank">More information</a> | Disabled |
| Pass Billing and Shipping Address | Store Shipping Address in Vault | Pass Billing and Shipping Address determines whether addresses should be always associated with user. Parameter is only used when payment is stored in Vault <a href="https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#options.store_shipping_address_in_vault" target="_blank">More information</a> | Disabled |
|  Error Messages Container  |  | Error Messages Container is an HTML element that is used to display error messages in form of flash messages. This setting is used only during classic checkout flow. | content |
| Checkout Form | Form | Checkout Form is an HTML form to which braintree.js behaviour is attached. This setting is used only during classic checkout flow. <a href="https://developers.braintreepayments.com/guides/drop-in/javascript/v2#form" target="_blank">More information</a> | checkout_form_payment |
| PayPal Display Name  | Display Name | PayPal Display Name is the merchant name displayed inside of the PayPal lightbox. <a href="https://developers.braintreepayments.com/guides/paypal/client-side/javascript/v2#options" target="_blank">More information</a> |
| Store Payments in Vault  | Store in Vault | Store Payment in Vault describes Vault behaviour. It can be set to always store payment, to store only successful payments, or not to store payment at all. <a href="https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#storing-in-vault" target="_blank">More information</a> | Do not store |
| PayPal Display on Cart |  | PayPal Display on Cart toggles visibility of PayPal Express button on the Cart page. | Enabled |