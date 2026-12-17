# Changelog

The section lists changes to existing endpoints and new endpoints that allow you to interact with the Kladana API more effectively.
 
See Kladana API 1.2 changelog on [github](https://github.com/moysklad/api-remap-1.2-doc-in/blob/master/CHANGELOG.md).

Learn more about working with the Kladana API in [Workbook](../workbook/#workbook).

### XX-12-2026
#### Added
- Error [80006](../#kladana-json-api-errors-error-codes-for-handling-unit) when creating or updating a [Handling unit](../dictionaries/#entities-handling-unit) or its items if the quantity of bundles or tobacco products is passed as a fractional value

#### Changed
- The `quantity` field in [Handling unit items](../dictionaries/#entities-handling-unit-handling-unit-items): for items containing bundles or tobacco products, the quantity must be an integer. The check applies when creating, updating and bulk creating/updating Handling units, as well as when creating and updating Handling unit items

### 17-12-2026
#### Added
- Added endpoints with `/batch` in the path for [bulk creation and update](../#kladana-json-api-general-info-bulk-operations-with-objects-bulk-creation-and-update): `/entity/{type}/batch` and `/entity/{type}/{uuid}/{childpath}/batch` for child resources that support these operations. The existing endpoints without `/batch` remain available.

### 12-11-2026
#### Added
- An endpoint for working with [Assortment alternatives](../dictionaries/#entities-assortment-alternatives).
- Errors [81000-81002](../#kladana-json-api-errors-error-codes-for-alternatives)
- Error [2035](../#kladana-json-api-errors-format-errors)

### 05-11-2026
#### Changed
- The `expenseItem` field in [Write-offs](../documents/#transactions-write-off) is now processed when creating and updating documents, including bulk operations: a valid expense item reference is saved. Previously, the supplied field was ignored.

### 21-10-2026
#### Added
- Field `accrualDate` in [Outgoing Payment](../documents/#transactions-outgoing-payment) and [Outgoing Cash Payment](../documents/#transactions-outgoing-cash-payment)
- Error [22005](../index.html#kladana-json-api-errors-error-codes-for-payments) when creating or updating an [Outgoing Payment](../documents/#transactions-outgoing-payment) or an [Outgoing Cash Payment](../documents/#transactions-outgoing-cash-payment) with an accrual date if the expense item is not an operating expense or is excluded from profit calculation
- Error [22006](../index.html#kladana-json-api-errors-error-codes-for-payments) when creating or updating an [Outgoing Payment](../documents/#transactions-outgoing-payment) or an [Outgoing Cash Payment](../documents/#transactions-outgoing-cash-payment) based on a Sales Return if an expense item other than a return is specified

### 20-10-2026
#### Added
- Field `archived` for [Expense item](../dictionaries/#entities-expense-item)

### 13-10-2026
#### Added
- Information for working with header [X-Lognex-Remap-Beta-Feature](../#kladana-json-api-general-info-x-lognex-remap-beta-feature-header)

### 12-10-2026
#### Added
- [Handling unit](../dictionaries/#entities-handling-unit) entity
- Error [78000](../#kladana-json-api-errors-error-codes-for-barcodes)
- Errors [79000-79004](../#kladana-json-api-errors-error-codes-for-serial-numbers)
- Errors [80000-80005](../#kladana-json-api-errors-error-codes-for-handling-unit)

### 08-10-2026
#### Added
- Field `payments` in [Payroll](../documents/#transactions-payroll) processing for linking to [Outgoing Cash Payment](../documents/#transactions-outgoing-cash-payment) and [Outgoing Payment](../documents/#transactions-outgoing-payment)
- New type: Payroll in the link array `operations` of the [Outgoing Cash Payment](../documents/#transactions-outgoing-cash-payment)
- New type: Payroll in the link array `operations` of the [Outgoing Payment](../documents/#transactions-outgoing-payment)

### 11-08-2026
#### Added
- Filtering by fields `accountId`, `applicable`, `created`, `description`, `externalCode`, `group`, `id`, `moment`, `name`, `owner`, `shared`, `sum`, `updated` in [Payroll](../documents/#transactions-payroll)

### 31-07-2026
#### Added
- [expenseitem entity permissions](../dictionaries/#entities-employee-employee-permissions) (Expense items)
- expenseitem permissions in JSON returned in [Custom roles](../dictionaries/#entities-custom-role-get-custom-role)
- Field `operatingExpenses` for [Expense item](../dictionaries/#entities-expense-item)

#### Changed
- [Expense items](../dictionaries/#entities-expense-item) entity description: **owner**, **group**, **shared** fields

### 29-07-2026
#### Added
- Field `parametricMaterials` collection of parametric materials of [BoM](../dictionaries/#entities-bills-of-materials)
- Field `productionVariant` in [Production Order](../documents/#transactions-production-order)
- Endpoint for parametric materials of [BoM](../dictionaries/#entities-bills-of-materials-parametric-materials-in-bill-of-materials)
- Errors [25064-25071](../#kladana-json-api-errors-error-codes-for-bills-of-materials)
- Error [26116](../#kladana-json-api-errors-error-codes-for-production-orders) when attempting to change the Bill of Materials variant of a production order item
- Error [26117](../#kladana-json-api-errors-error-codes-for-production-orders) when a product variant is missing for a parametric Bill of Materials in a production order
- Error [26118](../#kladana-json-api-errors-error-codes-for-production-orders) when a product variant does not belong to the product of the parametric Bill of Materials
- Error [26119](../#kladana-json-api-errors-error-codes-for-production-orders) when a product variant is specified for a non-parametric Bill of Materials

### 20-07-2026
#### Added
- Error [31001-31003](../#kladana-json-api-errors-error-codes-for-currencies)

### 02-07-2026
#### Added
- Field `images` in [Content Cards](../dictionaries/#entities-content-card)

#### Changed
- Message for [51004](../#kladana-json-api-errors-error-codes-for-images)
- Message and description for [51006](../#kladana-json-api-errors-error-codes-for-images)

### 26-06-2026
#### Added
- The `article` field has been added to the [Product variant](../dictionaries/#entities-product-variant-product-variants) to support variant-specific article numbers.
- Added the `article` field for product variants in the [Assortment](../dictionaries/#entities-assortment) entity to support variant article numbers.

### 19-06-2026
#### Added
- New [Payroll](../documents/#transactions-payroll) section

### 10-06-2026
#### Added
- Error [67007](../#kladana-json-api-errors-error-codes-for-warehouses) when the limit on the number of warehouses on an account has been violated

### 08-06-2026
#### Added
- Methods for creating, updating, and deleting, as well as bulk creating, updating, and deleting [Content Cards](../dictionaries/#entities-content-card)
- Error [75000](../#kladana-json-api-errors-error-codes-for-content-cards) You cannot specify an archived sales channel in the [Content Card](../dictionaries/#entities-content-card)
- Error [75001](../#kladana-json-api-errors-error-codes-for-content-cards) A maximum of 100 [Content Cards](../dictionaries/#entities-content-card) can be created for a single product

#### Changed
- Updated the descriptions of the `assortment`, `cardContentName`, `description`, `name`, `salePlatform`, and `salesChannels` fields in [Content Cards](../dictionaries/#entities-content-card)

### 04-06-2026
#### Added
- Field consignor (Consignor) in [Shipment](../documents/#transactions-shipment)
- Field shippingDocumentNumber (Shipping document №) in [Shipment](../documents/#transactions-shipment)
- Field shippingDocumentDate (Date of shipping document) in [Shipment](../documents/#transactions-shipment)

### 22-05-2026
#### Removed
- Fields `owner`, `group`, and `shared` were removed from [Content Cards](../dictionaries/#entities-content-card)

### 20-05-2026
#### Added
- Production Operations validation error: [25101](../#kladana-json-api-errors-error-codes-for-production-operations)

### 18-05-2026
#### Added
- Bulk [create/update](../dictionaries/#entities-event-feed-bulk-creation-and-update-of-events) for Event Feed
- Bulk [delete](../dictionaries/#entities-event-feed-bulk-removal-of-events) for Event Feed

### 07-05-2026
#### Added
- Error [62004](../#kladana-json-api-errors-error-codes-for-extended-bonus-program) when the bonus account balance limit of a counterparty is exceeded

### 04-05-2026
#### Added
- Field `currency` with bank account currency in legal entity accounts, returned in [Legal entity](../dictionaries/#entities-entity-legal-entity) responses (section "Legal entity accounts").
- Error [72000](../#kladana-json-api-errors-error-codes-for-bank-accounts) when saving bank accounts: at least one account must be in the default currency
- Error [22004](../#kladana-json-api-errors-error-codes-for-payments) when saving [Incoming](../documents/#transactions-incoming-payment) or [Outgoing](../documents/#transactions-outgoing-payment) payment if the document currency does not match the organization account currency
- Error [1096](../#kladana-json-api-errors)

#### Changed
- Calculate field `balance` in [Cash balances](../reports/#reports-money-report-cash-balances)

### 10-04-2026
#### Added
- Error [3051](../#kladana-json-api-errors-common-validation-errors)

### 07-04-2026
#### Added
- New [Assortment](../dictionaries/#entities-assortment) endpoint — a lightweight version without stock calculation

#### Changed
- Tracking types description in the [product](../dictionaries/#entities-product) and [bundle](../dictionaries/#entities-bundle)
- The [Assortment](../dictionaries/#entities-assortment-deprecated) endpoint will be gradually deprecated in 2027

### 06-04-2026
#### Added
- link to Production Order in [Shipment](../documents/#transactions-shipment)

### 25-02-2026
#### Added
- The ability to read field `expenseItem` in [Write-off](../documents/#transactions-write-off)

### 09-02-2026
#### Added
- Field `expiryDate` in [Attributes of the batch](../dictionaries/#entities-batch-batch-entity-attributes)
- Error [71001](../#kladana-json-api-errors-error-codes-for-series)

#### Changed
- Field `label` in [Attributes of the batch](../dictionaries/#entities-batch-batch-entity-attributes)
- Description of the [Batch](../dictionaries/#entities-batch-batch)

### 03-02-2026
#### Added
- Endpoint for [getting account owner role](../dictionaries/#entities-employee-account-owner-role-request)
- Error codes regarding account owner operations: [43031-43036](../#kladana-json-api-errors-error-codes-for-employees)
- New employee permissions in [general info](../#kladana-json-api-general-info-employee-request-context) and [employee rights](../dictionaries/#entities-employee-work-with-employee-rights)

#### Changed
- Permissions list in response to [get employee context](../#kladana-json-api-general-info-employee-request-context) and [get employee's rights](../dictionaries/#entities-employee-get-information-about-the-employee-39-s-rights)
- Permissions list in response to [get user role](../dictionaries/#entities-user-roles-get-user-role) and [get all user roles](../dictionaries/#entities-user-roles-get-all-user-roles)
- Permissions list in request and response to  [create](../dictionaries/#entities-user-roles-create-user-role) and [edit](../dictionaries/#entities-user-roles-update-user-role) user role
- List of [existing roles](../dictionaries/#entities-employee-work-with-employee-rights)

### 15-01-2026
#### Added
- Error codes for serial number validation: [3048-3050](..#kladana-json-api-errors-common-validation-errors)

### 24-12-2025
#### Added
- Endpoint for [Sale Platforms](../dictionaries/#entities-sale-platform)
- Endpoint for [Content Cards](../dictionaries/#entities-content-card)

### 23-12-2025
#### Changed
- Error [22003](../#kladana-json-api-errors-error-codes-for-payments)
- Field **noClosingDocs** in [Outgoing Cash Payment](../documents/#transactions-outgoing-cash-payment) and [Outgoing Payment](../documents/#transactions-outgoing-payment) is now available for editing.

### 03-12-2025
#### Added
- Mentions in [task comments](../dictionaries/#entities-task-comments-tasks)
- [Notifications](../notification/#notifications-detailed-description-of-notification-types-new-mention-in-a-task-comment) for mentions in task comments
- Add new [error 3046](..#kladana-json-api-errors-common-validation-errors)

### 18-11-2025
#### Changed
- The value of the `name` field in the [warehouse](../dictionaries/#entities-warehouse) entity must be unique.

### 13-11-2025
#### Added
- Error [26115](../#kladana-json-api-errors-error-codes-for-production-orders)

### 30-10-2025
#### Added
- Error [19005](https://dev.kladana.com/doc/api/remap/1.2/#kladana-json-api-errors-error-codes-for-returns)

### 25-09-2025
#### Added
- Condition for automatically disabling JSON API for a user in [Limitations](../#kladana-json-api-limitations).

### 22-09-2025
#### Added
- Field `distributionRequired` in [Production Operations](../dictionaries/#entities-production-operations)
#### Changed
- Access to the [Brief Stock Report](../reports/#reports-stock-report-brief-stock-report) has been expanded: in addition to administrators, employees with the Stock permission can now view it.

### 25-08-2025
#### Added
- Field `applicable` in [Operation Report](../documents/#transactions-operation-report)

### 08-08-2025
#### Added
- Information for working with header [Accept-Language](../#kladana-json-api-general-info-accept-language-header)

### 07-08-2025
#### Added
- New notification type added [New event in the event feed](../notification/#notifications-detailed-description-of-notification-types-new-event-in-the-event-feed)
- New notification group added [Followed events](../notification/#notifications-notification-settings-change-notification-settings)

### 31-07-2025
#### Added
- link to Production Order in [Sales Order](../documents/#transactions-sales-order)
- link to Production Order in [Internal Order](../documents/#transactions-internal-order)
- link to Production Order in [Purchase Order](../documents/#transactions-purchase-order)
- link to Production Order in [Receiving](../documents/#transactions-receiving)
- link to Production Order in [Transfer](../documents/#transactions-transfer)
- Error [17024](../#kladana-json-api-errors-error-codes-for-documents)

### 24-07-2025
#### Fixed
- Typo in data types corrected from int to float for the volume and weight fields for [bundle](https://dev.kladana.com/doc/api/remap/1.2/dictionaries/#entities-bundle)

### 22-07-2025
#### Added
- The minimumStock field in the [Product variant](https://dev.kladana.com/doc/api/remap/1.2/dictionaries/#entities-product-variant-product-variants) entity for working with Minimum Stock.

### 17-07-2025
#### Added
- Add new [error 13005](../#kladana-json-api-errors-error-codes-for-the-stock-report)

### 10-07-2025
#### Added
- Add new [error 33013](../#kladana-json-api-errors-error-codes-for-printed-forms)

### 09-07-2025
#### Added
- Add new [error 3043](..#kladana-json-api-errors-common-validation-errors)

### 02-07-2025
#### Fixed
- Actualized [User Settings](../dictionaries/#entities-user-settings)

### 01-07-2025
#### Added
- Field `plannedEndDate` in [Production Operations](../documents/#transactions-production-order-production-operations)

### 09-06-2025
#### Added
- Description of `fields` parameter [Fields](../#kladana-json-api-general-info-what-is-fields)
- [Brief Report on Warehouse Bin Balances](../reports/#reports-stock-report-get-a-brief-report-on-warehouse-bin-balances)

### 03-06-2025
#### Added
- Fields `description`, `defect` in [Operation Report](../documents/#transactions-operation-report)
- Errors [26211-26213](../#kladana-json-api-errors-error-codes-for-operation-reports)

### 27-05-2025
#### Added
- New transaction types for [Event Feed](../dictionaries/#entities-event-feed)

### 20-05-2025
#### Added
- Add new [error 3042](..#kladana-json-api-errors-common-validation-errors)

### 15-05-2025
#### Changed
- Description of `accountCountry` attribute in [Company Settings](../dictionaries/#entities-company-settings)

### 13-05-2025
#### Added
- Description and examples of bulk deletion of minimum stock using the bulk deletion endpoint in the [product](../dictionaries/#entities-product)

### 05-05-2025
#### Changed
- Field `companyType` in [Counterparty](../dictionaries/#entities-counterparty-counterparties)
- Field `companyType` in [Legal entity](../dictionaries/#entities-entity-legal-entity)
- Requisites details in [Counterparty](../dictionaries/#entities-counterparty-counterparties)
- Requisites details in [Legal entity](../dictionaries/#entities-entity-legal-entity)

### 25-04-2025
#### Added
- The minimumStock field in the [product](../dictionaries/#entities-product) entity for working with Minimum Stock.

### 15-04-2025
#### Changed
- Field `companyType` in [Counterparty](../dictionaries/#entities-counterparty-counterparties)
- Field `companyType` in [Legal entity](../dictionaries/#entities-entity-legal-entity)
- Requisites details in [Counterparty](../dictionaries/#entities-counterparty-counterparties)
- Requisites details in [Legal entity](../dictionaries/#entities-entity-legal-entity)

### 10-04-2025
#### Changed
- Description for automatically disabling JSON API for a user in [Limitations](../#kladana-json-api-limitations)

### 10-03-2025
#### Added
- Bundles are supported in the following transactions containing the Commission Agency Contract:
  - Shipment
  - Sales Order
  - Sales Return
  - Consignee Statement Received

#### Changed
- Description of `32001` [error code](../#kladana-json-api-errors-error-codes-for-contracts)

#### Removed
- `18002` [error code](../#kladana-json-api-errors-error-codes-for-sales-and-shipments)

### 05-03-2025
#### Changed
- Set `legalIN` as the only available value for `companyType` in [Counterparty](../dictionaries/#entities-counterparty-counterparties-counterparty-type)
- Set `legalIN` as the only available value for `companyType` in [Legal entity](../dictionaries/#entities-entity-legal-entity-legal-entity-type)

### 10-02-2025
#### Changed
- Field `companyType` in [Counterparty](../dictionaries/#entities-counterparty-counterparties)
- Field `companyType` in [Legal entity](../dictionaries/#entities-entity-legal-entity)
- Requisites details in [Counterparty](../dictionaries/#entities-counterparty-counterparties)
- Requisites details in [Legal entity](../dictionaries/#entities-entity-legal-entity)


### 02-12-2024
#### Added
- Renamed "User Directory" to "[Custom list](../dictionaries/#entities-custom-list)" to align with the web interface.
- Added metadata output for additional fields in Custom list metadata.
- Added an `ID` field to the metadata of a Custom list.
- Added output of additional fields in Custom list elements.

### 19-11-2024
#### Added
- Field `salesMargin` added in [Profit Report](https://dev.kladana.com/doc/api/remap/1.2/reports/#reports-profit-report)

### 29-10-2024
#### Added
- Error [71000](../#kladana-json-api-errors-error-codes-for-series)

### 22-07-2024
#### Added
- The ability to specify multiple warehouses in the [Stock Movement Report](../reports/#reports-stock-movement-report)

### 16-07-2024
#### Added
- Added description of getting a link to [image](../dictionaries/#entities-image-get-a-link-to-the-image-of-product-product-variant-bundle)

### 12-07-2024
#### Added
- New [Report on product range documents](../reports/#reports-report-on-product-range-documents)

### 01-07-2024
#### Changed
- Added viewProductCostAndProfit permission to the list of [employee request context] permissions (../#mojsklad-json-api-obschie-swedeniq-kontext-zaprosa-sotrudnika)

### 26-06-2024
#### Added
- Condition for automatically disabling JSON API for a user in [Limitations](../#kladana-json-api-limitations).
- Condition for automatically disabling a webhook in [Limitations](../#kladana-json-api-limitations).

### 24-06-2024
#### Added
- Error [17023](../#kladana-json-api-errors-error-codes-for-documents)

### 06-03-2024
#### Added
- Endpoint [Serial numbers](../dictionaries/#entities-serial-number)

### 31-01-2024
#### Added
- Field `state` added in [Task](../dictionaries/#entities-task) - [Task type](../dictionaries/#entities-task-task-type) entity

### 11-01-2024
#### Created
- Add `materialProcessingPlan` for [BoM](../dictionaries/#entities-bills-of-materials), BoM for material

### 25-12-2023
#### Changed
- Changed type of `agent` attribute in [Balance adjustment](../documents/#transactions-balance-adjustment). Now it can take `employee` value.
- Transaction `Counterparty Balance adjustment` was renamed to `Balance adjustment`
- Changed type of `agent` attribute in [Outgoing Payment](../documents/#transactions-outgoing-payment). Now it can take `employee` value.

### 27-11-2023
#### Fixed
- Actualized [Contract](../dictionaries/#entities-contract) `Required when creating` fields

### 03-08-2023
#### Fixed
- Links in documentation sections
