HAWAL M&E Flutter starter
This is a starter UI for an Android/iOS app using Flutter. It includes:
Home dashboard
Services catalogue
Shop categories
Quotation request form preview
Contact details
Navy and gold visual theme
Run it
Install Flutter SDK and Android Studio (or Xcode on a Mac for iOS builds).
Create a Flutter project: flutter create hawal_me_app
Replace the generated lib/main.dart with the lib/main.dart in this package.
Run flutter pub get
Run flutter run
Important before launch
This is a front-end starter, not a published or production-ready app. The quote form currently previews data locally and does not send it. The shop uses placeholder categories; add actual products, photos, prices, stock and delivery rules. Bank transfer instructions and online payments must be connected securely. Do not collect or store card details in the app. Use a supported payment gateway and verify payment status on a trusted backend. Add authentication/admin access, order storage, privacy policy, terms, customer support workflow, testing, app icons and store listings before release.
