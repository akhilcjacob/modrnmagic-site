# SkyWise privacy policy

Last updated: November 28, 2026

Modrn Magic LLC ("Tiny Bad Ideas", "we", "us") makes SkyWise, a weather app for iPhone and Android with an AI chat assistant. This policy explains what information the app collects, how it is used, who else receives it, and the choices you have.

## Information we collect

**Your account.** SkyWise asks you to sign in before you use it. You can sign in with Google, with Apple on iPhone, or as a guest without giving any details. Sign-in runs through Firebase Authentication, which keeps an account ID for you and, if you use Google or Apple, the email address and name that the provider shares with us. With Sign in with Apple you can choose to hide your email address.

**Your account record.** For each account we store, in Google Cloud Firestore: your account ID, your email address (empty for a guest), your plan (Free or Pro), how many questions you have asked the assistant today, your daily limit, and the date of your last question. We use this record to apply the daily limit and to know whether you have Pro.

**Your location.** If you allow it, the app reads your device's location while you use it, to show the weather where you are. The app turns your coordinates into a place name with your phone's built-in geocoding service (Apple's on iPhone, Google's on Android). We do not store your location on our servers.

**Places you save.** Cities you search for and save, and your display settings, are stored only on your device.

**Questions to the assistant.** When you ask the assistant a question, the app sends the text you type, the name of the city you are looking at, and a short summary of its forecast to Google's Gemini model through Firebase AI Logic. We do not save your questions or the answers on our servers. Please do not include personal information in your questions.

**Purchases.** If you buy SkyWise Pro, the purchase is handled by the App Store or Google Play. RevenueCat, which manages subscriptions for us, receives your purchase history and your SkyWise account ID so it can tell the app whether you have Pro. We never see your payment card details.

**Ads.** The free plan shows banner ads from Google AdMob. To choose and measure ads, AdMob can collect information such as your device's advertising ID where it is available, your IP address, device model, operating system version, and how you interact with ads. The app does not ask for permission to track on iPhone, so on iPhone AdMob does not receive your advertising identifier (IDFA). In the European Economic Area, the UK and Switzerland, SkyWise asks for your consent through Google's consent form before it loads ads, and you can change your choice at any time in Settings > Privacy options. Versions released before this change do not show the form. Pro users do not see ads.

**Crash and performance data.** The app uses Firebase Crashlytics to tell us when it crashes and Firebase Performance Monitoring to measure how fast it loads and how its network requests perform. These reports include device and operating system details, app version, a Firebase installation ID, and timing or crash details. They do not include your name or email address.

**Usage analytics.** Some versions of SkyWise include Google Analytics for Firebase. In those versions, Google Analytics collects information about how you use the app, such as which screens you open, when you open the app, and how long you use it, together with your device model, operating system version, app version, approximate location derived from your IP address, a Firebase app instance ID, and, where it is available, your device's advertising ID. We use it to understand how people use the app and to improve it. It does not include your name or email address. To limit it, you can reset or delete your advertising ID in your device settings (on Android, Settings > Google > Ads; on iPhone, the app does not receive your advertising identifier), or stop using and uninstall the app, which ends the collection. You can also email us to ask us to delete analytics data linked to your device.

**In-app messages.** The app uses Firebase In-App Messaging, which can show short messages inside the app and records whether a message was shown or tapped, linked to a Firebase installation ID.

## Weather data sources

To show the forecast, the app sends the coordinates, city name, state, or ZIP code of the place you are viewing to these public weather services, which return the weather for that place:

- the U.S. National Weather Service (api.weather.gov), for forecasts and alerts;
- the U.S. EPA (data.epa.gov), for the UV index by ZIP code;
- AirNow (airnowapi.org), for air quality;
- sunrise-sunset.org, for sunrise and sunset times; and
- OpenWeather (openweathermap.org), for the city search, which receives the text you type into the search box.

These services also receive your IP address, as any website you visit does. We do not send them your name, email address, or account ID.

## How we use information

We use the information above to run the app: to sign you in, show the weather for the places you choose, answer your questions, apply the daily question limit, unlock Pro, show ads on the free plan, understand how the app is used, and find and fix problems. We do not sell your personal information, and we do not use it for any other purpose.

## Service providers

These companies receive information to provide parts of the app for us, under their own privacy policies:

- Google Firebase (Authentication, Cloud Firestore, AI Logic and the Gemini API, Google Analytics for Firebase in versions that include it, Crashlytics, Performance Monitoring, In-App Messaging): [Firebase privacy](https://firebase.google.com/support/privacy) and [Google privacy policy](https://policies.google.com/privacy)
- Google AdMob: [how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites)
- RevenueCat: [RevenueCat privacy policy](https://www.revenuecat.com/privacy)
- Apple and Google, for sign-in, purchases, and geocoding

Google processes the text you send to the assistant under its terms for the Gemini API, and it may keep that text and use it to provide and improve its services.

## How long we keep information

We keep your account record while your account exists. When you ask us to delete your account, we delete your account record from Firestore and your Firebase Authentication account. Crashlytics keeps crash reports for 90 days. RevenueCat, the app stores, and Google keep their own records under their own policies, and the app stores keep your purchase history.

## Your choices and rights

- You can use SkyWise as a guest, deny location access and search for cities instead, or remove ads by buying Pro.
- You can ask us for a copy of the information we hold about you, or ask us to correct or delete it. To delete your account and its data, follow the steps on the [delete your SkyWise account](https://modrnmagic.app/apps/skywise/privacy/delete-account/) page, or use Request Account Deletion in the app's settings.
- Depending on where you live, for example in the European Economic Area, the United Kingdom, or California, you may have further rights, such as to object to or limit some uses of your data. Email us to use them.

We respond to every privacy request within 30 days. We may ask you to confirm the request from the email address on your account. You can also contact your local data protection authority.

## Security

We use the security measures built into the Google and RevenueCat services described above, and data travels over encrypted connections. No method of sending or storing data is completely secure, so we cannot guarantee absolute security.

## Children

SkyWise is not directed to children under 13, or under 16 in the European Economic Area and the United Kingdom, and we do not knowingly collect personal information from them. If you believe a child has created an account, contact us and we will delete the account and its data.

## Changes to this policy

When we change this policy, we post the new version on this page and update the date at the top. If a change materially affects how we use your information, we will also tell you in the app or by email where we can before it takes effect.

## Contact us

Modrn Magic LLC, San Diego, California, USA  
Email: support@modrnmagic.app
