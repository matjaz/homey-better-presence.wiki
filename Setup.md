Due Homey security restrictions, this app requires [presence app][presence-app] running on other device (such as Raspberry Pi), to collect presence data.  

Before installing Homey app, install [presence app][presence-app], [configure it][presence-config] and confirm running.

Since Homey app is directly communicating with presence app, we need to configure CORS headers. In presence app config file update `allowedOrigins` to match you Homey IP address.

After that, install this app and go to [settings page][homey-settings] and enter presence app URL (eg. http://192.168.1.3:3000).

[presence-app]: https://github.com/matjaz/presence-tracker
[presence-config]: https://github.com/matjaz/presence-tracker/wiki/Config-options
[homey-settings]: http://homey.local/manager/settings/#homey:app:info.matjaz.presence
