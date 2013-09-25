**NOTE**: Before you can use [UMS](http://www.umsalert.com/group-alert) as a SMS provider for RescueMe, you [need a valid account](http://www.umscontact.org/demo/contact/uk.php). 

You need following parameters before you can proceed:

* UMS `User ID`
* UMS `Company ID`
* UMS `Password`

Then,

1. Logon to Rescue
2. Goto System -> Setup
3. Click `dropdown button` beside `Edit` on line `Rescue\SMS\Provider`
4. Select option `Rescue\SMS\UMS`
4. Enter credentials collected above
6. Click `Save`

**NOTE**: UMS does not support callback URLs. 

Instead RescueMe requests SMS delivery status from UMS on every time you refresh `admin/missing/list`.