# FlightAssistant privacy policy

Last updated: 16 December 2026. This policy covers the FlightAssistant Android app and the FlightAssistant server it talks to.

## Who is responsible

Gaël Le Gigan is the developer of FlightAssistant and the controller of the data described here. Contact for any privacy question or request: g42l.dev@gmail.com.

## In short

FlightAssistant has no advertising and no analytics software. We do not sell your data. An account is optional: without one, nothing on our server is tied to you. If you sign in, the server holds your account details and the data you sync, as described under "Your account and sync".

## Location

With your permission, the app uses your precise location to show your position, to guide a navigation and to record the flight. While a navigation is running, it keeps using your location with the screen off or the app in the background, and shows a notification. You can refuse or withdraw the permission in the Android settings; features that need your position then stop working.

## What leaves your phone

- Internet traffic: while it is on, your position, rounded to two decimal places (about 1 km), and the search radius are sent to our server. For ADS-B traffic, our server passes them to adsb.lol.
- Route winds: points of your route, which can include your position, with their times and altitudes, are sent to our server.
- Weather, map, radar, forecast and country downloads: requests to our server say what is wanted, for example an airfield code or a country.
- Installation ID and app version: a random identifier created by the app, and the app's version number, sent to our server to count how many installations use it and which versions they run. The identifier is not your name, phone number or advertising ID.
- Account and sync, only if you sign in: see "Your account and sync".
- Airfield charts, if this version offers them: downloaded directly from the French aeronautical information service (SIA), which receives your IP address, the chart requested and the app name.
- Aircraft photos, if this version offers them: when you tap an aircraft in the traffic, its ICAO address is sent directly to Planespotters.net and the photo is downloaded from there. Planespotters.net receives your IP address, that address and the app name and version. You can turn the photos off in the traffic settings.
- Like any internet service, our server and the network in front of it, the SIA and Planespotters.net see the IP address of the connection.

These requests are encrypted in transit (HTTPS). A traffic receiver on your local network is read on the phone, and what it sends is not forwarded by the app.

## Your account and sync

An account is optional and the app works the same without one. You can sign in with a Google or a Microsoft account to keep your data the same on all your devices.

- Sign-in: Google or Microsoft checks your password under its own privacy policy and gives our server the name of the provider, a stable identifier of your account at that provider, and your email address. We never see your password. A Google account and a Microsoft account are two separate accounts.
- Sync: while you are signed in and "Sync this device" is on, the app sends to our server, which stores for your account: your aircraft with their weight and balance and performance data, your routes and waypoints, your favourites, your flight logs with their track points (the positions recorded during a flight), the settings that follow the account (units, language, display and alert preferences), and the model name of your phone, used to name copies. Country maps, instrument calibration and today's loads are not sent.
- Our server stores this as it is. It uses it only to give it to your other devices and, when you ask, to give you a copy.
- Account and sync requests carry neither the installation ID nor the app version.
- You can switch sync off on a device, sign out, or delete the account at any time.

## Who receives your data

We do not sell your data and show no advertising. Apart from the services named above, the recipients of account data are:

- A hosting provider in the European Union, which runs our server and so holds the account and the synced data for us.
- A storage provider in the European Union. Every night the account database is encrypted on our server and a copy is sent to it; the provider cannot read it. The server also keeps 14 daily and 8 weekly copies.
- Google and Microsoft, which process the sign-in under their own privacy policies.

## What stays on your phone

Routes, aircraft, weight and balance, performance tables, favourites, flight log and recorded tracks, sensor recordings, instrument calibration and settings are stored on your phone. If you sign in and sync, copies of some of them are also on our server, as described above; sensor recordings and instrument calibration never leave the phone. A file you export or share goes where you choose to send it.

If Android backup or phone-to-phone transfer is on, your database (including the flight log) and settings are copied by Google or Android under your account settings.

## How long data is kept

- On your phone: until you delete it, clear the app's data or uninstall the app. Backups follow your Google account settings.
- Your account and synced data on our server: until you delete the account. Deleting it erases the account, its sign-in sessions and everything synced to it from our server at once. Backup copies made earlier are deleted or overwritten within 60 days at most. Only the random identifier of a deleted account and the date of deletion (no email, no data) are kept for 90 days in a list on the server, so that the deletion is applied again if a backup has to be restored.
- Sign-in on a phone: it ends after 90 days without use, or at once when you sign out. On the website's account page, a sign-in lasts 15 minutes and is kept only in the server's memory.
- Installation ID and app version on our server: deleted after 90 days without use. Daily counts of requests and installations, and response times, are deleted after 90 days.
- Server logs: our server keeps no log of requests, so the position and route points sent to it are not written there, and the web server in front of it keeps no access log either. The number of requests per address is counted in memory to block abuse and vanishes when the server restarts. Our server keeps technical messages, such as start-up and errors, in a log of limited size where the oldest are overwritten.

## Why we use it, and your rights

We use position and route points to provide the feature you asked for, your account details and synced data to provide the sync you asked for by signing in, and the installation ID, app version and logs for our legitimate interest in running and securing the service. Under European data protection law you may ask to access, correct, delete or restrict your data, object to its use, and complain to your data protection authority (in France, the CNIL).

- Delete: delete your account in the app (the Account page in the settings) or on our website's account page, https://<domain>/web/. It takes effect at once on the server.
- Download: on the same website page you can download everything synced to your account as a JSON file.
- Correct: change the data in the app; the change syncs to your devices.
- Anything else: write to g42l.dev@gmail.com.

Without an account, we cannot tell which server records are yours, because nothing there is tied to you. With an account, they are the ones tied to it.

## Changes

We will update this page and the date above when the app's use of data changes.
