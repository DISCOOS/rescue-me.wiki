**NOTE**: Before you can use [Sveve](http://www.sveve.no) as a SMS provider for RescueMe, you [need a valid account](http://sveve.no/basis.jsp) (only in norwegian). 

You need following parameters before you can proceed:

* Sveve account `username`
* Sveve account `password`

Then,

1. Logon to Rescue
2. Goto System -> Setup
3. Click `dropdown button` beside `Edit` on line `Rescue\SMS\Provider`
4. Select option `Rescue\SMS\Sveve`
5. Enter credentials collected above
6. Copy `callback url`
7. Click `Save`

###Sveve Callback URL

This allows Sveve to update RescueMe with SMS delivery status. 

1. Open [Sveve Account Management Console](https://www.sveve.no/SMS/AccountAdm)
2. 4. Enter URL copied above into `Leveringsrapport`
3. Click `Lagre`