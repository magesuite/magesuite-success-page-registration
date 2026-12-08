# MageSuite_SuccessPageRegistration

## Overview

- Module: `MageSuite_SuccessPageRegistration`
- Namespace: `MageSuite\SuccessPageRegistration`
- Package: `creativestyle/magesuite-success-page-registration`
- GitLab repo: `magesuite/magesuite-success-page-registration`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Checkout`: last order from the checkout session (declared)
  - `Magento_Customer`: register block, delegation storage (declared as `"Magento_Customer "` with a trailing space, see Known inaccuracies)
  - `Magento_Sales`: `OrderCustomerExtractor`, order address repository and `Magento\Sales\Observer\AssignOrderToCustomerObserver`, which links the order to the new account (not declared)
  - `MageSuite_ExtendedRecaptcha` / `Magento_ReCaptchaUi`: reCAPTCHA block and template in the layout (not declared, not required in `composer.json`)
  - theme-creativeshop: moves `checkout.registration` into `info.page.inner.registration` (`src/Magento_Checkout/layout/checkout_onepage_success.xml`)
- Admin config: MageSuite tab, section `success_page`, group `registration_form`; field `source_address` added to core Customers > Customer Configuration > Create New Account Options
- ACL: `MageSuite_SuccessPageRegistration::configuration` (also set as resource of the core `customer` section)
- Config reader: `Helper/Configuration.php` (only `source_address`)

## Summary

Shows the customer registration form on the checkout success page for guest buyers, prefilled with the order's email, first name, last name (from the billing or shipping address, configurable; always billing for in-store pickup) and date of birth. On submit, Magento's account delegation links the just-placed guest order to the new account and the customer lands on the account dashboard. The form is hidden for logged-in customers, when an account with the order email already exists, or when registration is not allowed.

## Features

### 1. Registration form on the success page

- Entry: `view/frontend/layout/checkout_onepage_success.xml`, block `checkout.registration` = `Block/Customer/Form/Register.php`, template `Magento_Customer::form/register.phtml`, `cacheable="false"`, with a reCAPTCHA child (`recaptcha_frontend/type_for/customer_create`)
- Config: `success_page/registration_form/enabled`, default `1`
- Logic:
  - `_toHtml()` returns empty when `Magento\Customer\Model\Registration::isAllowed()` is false (KRA-866), or for guests when a customer with the order email exists in the current website
  - `getSuccessUrl()` returns the account dashboard URL (TOYS-527)
  - `Magento\Customer\Model\Session\Proxy` is injected into the block in `etc/frontend/di.xml` (MGS-5791)
- Gotchas:
  - the constructor adds `create_account_button_view_model` and `button_lock_manager` through ObjectManager when the classes exist, because the core template needs them on 2.4.5+/2.4.7+; keep it when touching the constructor

### 2. Prefill and order assignment

- Entry: `Plugin/Customer/Block/Form/AddUserDataToRegisterForm.php`, `afterGetFormData` and `afterToHtml` on `Magento\Customer\Block\Form\Register`, global `etc/di.xml`, sortOrder 1
- Config: `customer/create_account/source_address`, default `shipping` (`billing` | `shipping`)
- Logic:
  - acts only when the request action name is `success`; sets email, first/last name and dob (MOV-314) on `form_data`
  - name source: billing for `instore_pickup` (MGS-5612: otherwise the store's name became the customer name) and for virtual orders, else per config
  - calls `Magento\Customer\Model\Delegation\Storage::storeNewOperation()` with `__sales_assign_order_id`; on `customer/account/createPost` Magento's `AssignOrderToCustomerObserver` assigns the order to the new account
  - `afterToHtml` hides every register form block for logged-in customers
- Gotchas:
  - the plugin is global and applies to all `Register` blocks, not only the success page one
  - the delegation data stays in the customer session after the success page is shown, whether or not the guest registers

### 3. Clearing the pending order assignment (MGS-5699)

- Why: a guest who ordered and later registered another account in the same browser session got the guest order assigned to the new account (with the buyer email overwritten)
- Entry: `Observer/UnsetSalesAssignOrderId.php`, `controller_action_predispatch_customer_account_create`, `etc/frontend/events.xml`
- Logic:
  - when the delegated data holds `__sales_assign_order_id`, clears `delegated_new_customer_data` and `customer_form_data` in the customer session
- Gotchas:
  - only the `customer/account/create` page clears it; a registration form posting to `createPost` from elsewhere (e.g. a popup) would still assign the last order

## Known inaccuracies

- `etc/module.xml` sequence entry `"Magento_Customer "` has a trailing space, so it does not match the module and the sequence on `Magento_Customer` is effectively missing; `Magento_Sales`, `Magento_ReCaptchaUi`, `MageSuite_ExtendedRecaptcha` are not declared at all
- `i18n/en_US.csv` holds an older version of the `source_address` comment ("it is recommended to use Billing address"); the field comment now says pickup always uses billing
- `Model/Config/Source/AddressType.php` labels are not wrapped in `__()`
- `README.md` only links to a Confluence page

## Tests

- None
