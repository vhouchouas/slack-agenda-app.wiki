# Setup your hosting

You need a PHP web hosting which has php-curl and runs PHP 7.3 or a more recent version. We will assume that it's domain name is www.server.com. It is mandatory that your web hosting supports HTTPS.

On your file system:
```
    curl -L https://github.com/Zero-Waste-Paris/slack-agenda-app/zipball/main > slack-agenda-app.zip
    unzip slack-agenda-app.zip
    rm slack-agenda-app.zip
    cd Zero-Waste-Paris-slack-agenda-app-*
    composer install --no-dev
```
Your web hosting has to serve the folder `Zero-Waste-Paris-slack-agenda-app-*`. It has be writable as logs will be also be stored in that folder.

If you visit https://www.server.com/events.php you should get a blank page, and a log file should have appeared on the filesystem. Its content will be like:
```
cat app-2022-03-22.log
[2022-03-22T22:29:41.096301+00:00] ConfigReader.ERROR: config.json not found [] []
```

# Create your slack app.

First, we recommend you to create a slack user to install your App. Indeed, the App will send reminders to your slack community through the user that have installed the App. It is better to have a dedicated user for that.

Login from this new user, and go to https://api.slack.com/apps, and click `Create New App`, and select `From an app manifest`. Copy the content of the file `slack_app_manifest.yaml.sample` available [here](https://raw.githubusercontent.com/Zero-Waste-Paris/slack-agenda-app/main/slack_app_manifest.yaml.sample), and paste it on the form displayed on the slack interface. Replace all the `www.server.com` with your domain, and pursue the app creation procedure.

# setup `config.json`

On your web hosting, copy the config file template like:
```
cp config.json.sample config.json
```
## Slack app part

We will now populate the fields `slack_signing_secret`, `slack_bot_token` and `slack_user_token` of this file:
- [the signing secret of your slack application](https://api.slack.com/authentication/verifying-requests-from-slack). You will find it on the `Basic Information` tab on your Slack app dashboard;
- [bot and user tokens](https://api.slack.com/authentication/token-types);  You will find these on the `Installed App` tab on your Slack app dashboard.
You can run:
```
./clitools config-read
```
To check that the file is well formated, and run:

```
./clitools api-checktokens
[2022-03-22T23:24:53.584357+00:00] CLITOOLS.INFO: Checking Slack user token... [] []
[2022-03-22T23:24:53.758987+00:00] CLITOOLS.INFO: Checking Slack user token - ok. [] []
[2022-03-22T23:24:53.759163+00:00] CLITOOLS.INFO: Checking Slack bot token... [] []
[2022-03-22T23:24:53.927947+00:00] CLITOOLS.INFO: Checking Slack bot token - ok. [] []
```
To check that tokens are well configured.

Go to the tab `Event Subscriptions` of the Slack app dashboard, check that slack can reach https://www.server.com/events.php by clicking on `retry`.

## CalDAV part

We will now populate the fields `caldav_username`, `caldav_password` and `caldav_url` of the file `config.json`.

Check that credentials are corrects by executing:
```
./clitools api-checktokens
[2022-03-22T23:38:26.832412+00:00] CLITOOLS.INFO: Checking CalDAV client credentials... [] []
[2022-03-22T23:38:27.344373+00:00] CLITOOLS.INFO: Checking CalDAV client credentials - ok. [] []

```
If you use 
- owncloud/nextcloud, `caldav_url` will be like something like
`https://www.caldavserver.com/remote.php/dav/calendars/username/calendarname`;
- Google calendar, you will need to create an [App password](https://support.google.com/accounts/answer/185833?hl=en). `caldav_url` will be like `https://www.google.com/calendar/dav/username@domain.com/events`.
