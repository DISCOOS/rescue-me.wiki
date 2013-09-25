**NOTE**: Before you can use [Clickatell](http://www.clickatell.com) as a SMS provider for RescueMe, you [need a valid account](https://www.clickatell.com/register/). 

You need following parameters before you can proceed:

* Clickatell `API ID` (use [Clickatell API Management Console](https://central.clickatell.com/api/manage))
* Clickatell account `username`
* Clickatell account `password`

Then,

1. Logon to Rescue
2. Goto System -> Setup
3. Click `dropdown button` beside `Edit` on line `Rescue\SMS\Provider`
4. Select option `Rescue\SMS\Clickatell`
5. Enter credentials collected above
6. Copy `callback url`
7. Click `Save`

###Clickatell Callback URL

This allows Clickatell to update RescueMe with SMS delivery status. 

1. Open [Clickatell API Management Console](https://central.clickatell.com/api/manage)
2. Click on selected API
3. Click on button right of `Enable your app to receive message delivery notifications`
4. Enter URL copied above
6. Click `Save Changes`

###Customize Sender ID

Clickatell [supports custom Sender ID](http://www.clickatell.com/help-support/developer-apis/sender-id-guide/), but it usually requires a manual approvement process unless you use same number that you used to activated you Clickatell account with. Use [this page](https://central.clickatell.com/account/sender-id/#) to manage custom Sender IDs.