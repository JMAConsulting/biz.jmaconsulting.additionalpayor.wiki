# Additional Payor Extension

This extension allows a backend user to submit or update payment on behalf of a different contact.

## Usage

If a staff wants to make backend payment on behalf of contact other than original contributor then this extension offers this ability. On install this extension adds a custom group 'Paid by' (used for FinancialTrxn entity) with contact reference custom field, which is later exposed in payment edit form.

### Add payor
This example show how a staff can update a existing payment by adding payor contact on 'Edit Payment' form.
![screencast-after](https://user-images.githubusercontent.com/3735621/46800680-1790ca00-cd76-11e8-8a17-2b71b8084ea1.gif)

## Find Payment
Install [Find Payment](https://github.com/JMAConsulting/biz.jmaconsulting.findpayments) extension. Then go to CiviCRM >> Contribution >> Find Payments and you will see 'Additional Payor' filter is available in search form .  if staff wants to lookout for payment made by specific payor.
![screencast-findpayment](https://user-images.githubusercontent.com/3735621/46800992-03999800-cd77-11e8-9148-c4cb7a2d2c96.gif)

## Bookkeeping Transactions Report
Staff will be to able to choose 'Additional Payor' as column, filter or as a sort option.
![screencast-bookeepingreport](https://user-images.githubusercontent.com/3735621/46801243-ba961380-cd77-11e8-9a78-d7eecbfdacdc.gif)


