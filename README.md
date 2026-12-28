# Cawl Online Payments

## Hosted checkout

[![M2 Coding Standard](https://github.com/Worldline-Plugins/cawl-plugin-magento-hostedcheckout/actions/workflows/coding-standard.yml/badge.svg?branch=develop)](https://github.com/Worldline-Plugins/cawl-plugin-magento-hostedcheckout/actions/workflows/coding-standard.yml)
[![M2 Mess Detector](https://github.com/Worldline-Plugins/cawl-plugin-magento-hostedcheckout/actions/workflows/mess-detector.yml/badge.svg?branch=develop)](https://github.com/Worldline-Plugins/cawl-plugin-magento-hostedcheckout/actions/workflows/mess-detector.yml)

This is a module for the hosted checkout Cawl payment solution.

This solution is also included into:
- [main plugin for adobe commerce](https://github.com/Worldline-Plugins/cawl-plugin-magento)
- [redirect payments (single payment buttons)](https://github.com/Worldline-Plugins/cawl-plugin-magento-redirect-payments)

### Change log:

### 1.1.51
- Added: BLIK payment method
- Changed: Update the Chèque Vacances Connect payment method and its management
- Changed: Add split between Oney 3x4x and Oney3x & Oney4x
- Changed: Rebrand module labels and descriptions
- Fixed: Update FR translations

### 1.1.50
- Added: MB Way payment method
- Added: in3 payment method
- Added: Dankort payment method
- Added: Discover payment method

### 1.1.49
- Added: PostFinance Pay payment method

### 1.1.48
- Changed: Add payment method Wero

### 1.1.47
- Fixed: Validate checkout addresses before the payment redirect to prevent paid payments without an order
- Fixed: Checkout page breaking when the address could not be saved to the address book

### 1.1.46
- Fixed: Handling and processing Void action from order details page

### 1.1.45
- Changed: Remove constraint to be logged in for Mealvouchers

### 1.1.44
- Fixed: Adjust tax amounts rounding and prevent a validation amount failure

### 1.1.43
- Changed: "Group Cards" is now enabled by default on new installations
- Changed: Card saving now requires an enabled vault and a logged in shopper

### 1.1.42
- Fixed: Connection error when saving API and Webhook credentials on PHP 8.5 and Magento 2.4.9
- Fixed: Order details rendering for split payments
- Changed: Update Sofinco payment method title on the checkout

### 1.1.41
- Fixed: Fixing security issues

### 1.1.40
- Added: New signature types options for SEPA Direct Debit

### 1.1.39
- Added: Soft-delete handling for quote-linked tables

### 1.1.38
- Fixed: Support new PAYID format

### 1.1.37
- Fixed: Fix the issue with cart staying active despite the order being placed
- Fixed: Add check if the store is connected to CAWL before retrieving products from API

### 1.1.36
- Added: Configuration option to skip the CAWL payment confirmation page
- Fixed: Mealvouchers product type mapping and line item adjustments

### 1.1.35
- Added: Support of Illicado payment method
- Upgrade PHP SDK to 8.3 version

### 1.1.34
- Added: Linxo Connect payment method

### 1.1.33
- Fixed: Handle formatting phone number when it is optional

### 1.1.32
- Fixed: Creating an online invoice for orders
- Fixed: Amount discrepancy check for non-worldline methods
- Added: Debug log for API call when the Worldline stored card is deleted
- Fixed: Magento order display for transactions created with other WL account
- Fixed: Create Magento order for GooglePay transaction

### 1.1.31
- Fixed: Prevented cart loss after cancelled or declined payments on the Hosted payment page

### 1.1.30
- Added: Deleting a consumer’s stored token from their account now also deletes the token on the payment platform

### 1.1.29
- Updated: Change iDEAL logo and label
- Updated: Branding of Pledg changed to Sofinco

### 1.1.28
- Fix order creation when 3DS exemption configuration is disabled

### 1.1.27
- Improved order creation process when there is an amount discrepancy

### 1.1.26
- Added: new 3-D Secure exemption flow (preference for no challenge)

### 1.1.25
- Added: Phone number formatter used when sending API requests to use the international format.

### 1.1.24
- Remove Mealvouchers logo from checkout page when using "Hosted Checkout (redirect to Worldline)"

#### 1.1.23
- Fix: Do not allow usage of decimals in the object cardPaymentMethodSpecificInput.paymentProduct130SpecificInput.threeDSecure.numberOfItems

#### 1.1.22
- Fix issues with amount discrepancy feature

#### 1.1.21
- Added: Possibility to auto-include primary webhooks URL in the payload of payment request, and to configure up to 4 additional endpoints.
- Fix Worldline Block/Info.php not compatible with Magento core Payment/Block/Info.php.

#### 1.1.20
- Improved: Data mapping to flag correctly exemptions requests to 3-D Secure.

#### 1.1.19
- Add new payment method: Pledg

#### 1.1.18
- Remove MealVouchers configuration from hosted checkout
- Fix mobile payment method information not being shown in order details

#### 1.1.17
- Fix print invoice issue
- Update payment brand logos

#### 1.1.16
- Allow order creation on amount discrepancies

#### 1.1.15
- Add quote ID to request payload
- Fix wrong IP address being sent on checkout
- Decrease maximum payment method logos
- Add compatibility with 2.4.8-p2

#### 1.1.14
- Fix issue with sending email

#### 1.1.13
- Fix wrong handling of payment specific information on order page

#### 1.1.12
- Fix comma separated email validation in notification settings

#### 1.1.11
- Fix issue with showing split payment amounts on order details page for Mealvoucher transactions
- Fix issue with showing Mealvoucher in full redirect

#### 1.1.10
- Fix logo issue for CB on checkout page
- Fix PHP >= 8.2 issue with not sending parameter by reference

#### 1.1.9
- Add Mealvoucher payment product
- Add CVCO (Cheque Vacances Connect Online) payment product

#### 1.1.8
- Add compatibility with PHP 8.4
- Update SDK version

#### 1.1.7
- Updated the core CAWL module to version 1.1.6

#### 1.1.6
- Updated the core CAWL module to version 1.1.5

#### 1.1.5
- Update translations

#### 1.1.4
- Added 3DS exemption types to the plugin

#### 1.1.3
- Updated the core CAWL module to version 1.1.2

#### 1.1.2
- Updated the core CAWL module to version 1.1.1

#### 1.1.1
- Fix rendering of the pendingPayment page

#### 1.1.0
- Fixed validation for HTML template ID configuration. It is no longer required to have extension on HTML templates.
- Fixed issue where items quantities in decimals were not taken into account.
- Improved handling of orders where the total amount does not match the sum of line items amount due to the rounding.

#### 1.0.0
- Initial version.
