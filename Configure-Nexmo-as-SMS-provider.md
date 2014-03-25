**NOTE**: Before you can use [Nexmo](http://www.nexmo.com) as a SMS provider for RescueMe, you [need a valid account](https://dashboard.nexmo.com/register).

You need following parameters before you can proceed:

* Nexmo account `key`
* Nexmo account `secret`

Then,

1. Logon to Rescue
2. Goto System -> Setup
3. Click `dropdown button` beside `Edit` on line `Rescue\SMS\Provider`
4. Select option `Rescue\SMS\Nexmo`
5. Enter credentials collected above
6. Copy `callback url`
7. Click `Save`

###Nexmo Callback URL

This allows Nexmo to update RescueMe with SMS delivery status. 

1. Open [Nexmo Dashboard](https://dashboard.nexmo.com/private/dashboard)
2. Click `Api settings` in top right corner
3. Click `Edit`
4. Enter URL copied above into ` Callback URL for Delivery Receipt`
5. Click `Update`