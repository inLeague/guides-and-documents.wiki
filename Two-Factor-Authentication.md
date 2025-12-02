Two-factor authentication requires the use of either an individual text message or an authenticator app to complete your inLeague login.

Text messages are the easiest mechanism for 2FA; it doesn't matter who the user's mobile carrier is. 

Authenticator apps are more secure as they rely on a one-time code generated from the authenticator app when it is registered with inLeague via a QR code. inLeague currently supports the Google Authenticator app.

### 'Trusting' a 2FA Login

Once established, users may elect to 'trust' a device for thirty days and will not have to repeat the 2FA confirmation process for thirty days unless their device changes. Note that browser software upgrades count as device changes.

### Requiring 2FA (League Option)

<img src="https://github.com/inLeagueLLC/guides-and-documents/wiki/uploads/b9b64f90b7f43eb20e0fb70449eafca7/image.png" alt="image">

Leagues have the option of requiring 2FA for all users with system access greater than that of a coach or a referee, including (but not limited to):

* Registrars
* Division Coordinators and Chief Referees
* Referee Schedulers
* Game Schedulers
* Event Administrators or Reporters
* Data readers
* Program/Competition managers
* Player or Volunteer Administrators
* System Administrators
* Birth Certificate Administrator

To enable **mandatory 2FA for administrators**, navigate to the control panel and look for the league option **Require 2FA for Admin**.

When this option is enabled, **no users with the above access will be able to login without using two factor authentication**. Please note that the legacy inLeague application does not support 2FA: when your league requires 2FA for administrative users, they must login via the 20th Anniversary Edition interface, after which they can navigate to inLeague Classic if necessary.

### Removing or Changing 2FA

Users may change their 2FA preferences (from auth app to SMS, vice versa, or to change their authenticator app device) from their user profile. System Administrator users can also edit the 2FA preferences for any user in the event that an authenticator is no longer accessible.

Please note that inLeague staff are not able to bypass the 2FA requirement for leagues that employ it, and only league system administrators can reset 2FA preferences for another user.

