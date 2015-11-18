# Drop-in UI

Options described below can be changed in Administrator Panel → Drop-in UI Payment Method edit. Options marked as "Advanced settings" are inside Advanced settings dropdown.

|     Braintree Option     |  Spree Braintree Option  |             Description              |
| ------------------------ |:------------------------:| ------------------------------------ |
| Production Merchant ID   | Merchant | Merchant identifier is needed for proper gateway functioning. [More information](https://developers.braintreepayments.com/start/go-live/ruby#go-live) |
| Public Key               | Public key | Public key is needed for proper gateway functioning. [More information](https://developers.braintreepayments.com/start/go-live/ruby#go-live) |
| Private Key               | Private key | Private key is needed for proper gateway functioning. [More information](https://developers.braintreepayments.com/start/go-live/ruby#go-live) |
| Container                | DropinUI Container (Advanced settings) | DropinUI Container is an HTML element that contains the Drop-in UI inline form. [More information](https://developers.braintreepayments.com/guides/drop-in/javascript/v2#container) |
| Form                     | Checkout Form (Advanced settings) | Checkout Form is an HTML form to which braintree.js behaviour is attached. [More information](https://developers.braintreepayments.com/guides/drop-in/javascript/v2#form) |
|                          | Error Messages Container (Advanced settings) | Error Messages Container is an HTML element that is used to display error messages in form of flash messages. |
| Advanced Fraud Tools     | Advanced Fraud Tools (Advanced settings) | Enabling Advanced Fraud Tools will add fraud protection for Vault payments. [More information](https://developers.braintreepayments.com/guides/advanced-fraud-tools/overview) |
| 3D Secure                | 3D Secure (Advanced settings) | Enabling 3D Secure will add additional layer of verification for credit card payments. [More information](https://developers.braintreepayments.com/guides/3d-secure/overview) |
| Descriptor name          | Card or Bank statement name (Advanced settings) | Card or Bank statement name will be displayed on consumer’s bank or card statement. [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#descriptor.name) |
| Store in Vault  | Store Payment in Vault (Advanced settings) | Store Payment in Vault describes Vault behaviour. It can be set to always store payment, to store only successful payments, or not to store payment at all. [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#storing-in-vault) |
| Store Shipping Address in Vault  | Pass Billing and Shipping Address (Advanced settings) | Pass Billing and Shipping Address determines whether addresses should be always associated with user. Parameter is only used when payment is stored in Vault [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#options.store_shipping_address_in_vault) |
| Submit for Settlement  | Auto Capture (Advanced settings) | Auto Capture determines whether an authorized transaction is submitted for settlement [More information](https://developers.braintreepayments.com/reference/request/transaction/sale/ruby#options.submit_for_settlement) |

On the contrary, options described below can be set by overriding proper partial. This allows to keep javascript code in repository, instead of writing it in administrator panel.

|     Braintree Event     |  Spree Braintree Partial  |             Description              |
| ------------------------ |:------------------------:| ------------------------------------ |
| onReady                  | app/views/spree/checkout/payment/braintree_vzero/ _dropin_on_ready_callback.js.erb | Event is fired when Braintree has finished setting up the entire integration and is capable of generating a nonce. Partial is a body of onReady callback with access to returned object. [More information](https://developers.braintreepayments.com/guides/client-sdk/javascript/v2#global-setup) |
| onError                  | app/views/spree/checkout/payment/braintree_vzero/ _dropin_on_error_callback.js.erb | Event is fired when an error occurs. Partial is a body of onReady callback with access to returned objects. [More information](https://developers.braintreepayments.com/guides/drop-in/javascript/v2#onerror) |