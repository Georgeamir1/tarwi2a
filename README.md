# ترويئة (Tarwi2a)

An Arabic food ordering app for an Egyptian restaurant: grills, crepes, pizza and sandwiches. The customer browses the menu, adds items to the cart, checks out, and follows the order. The app also has an admin area for managing the menu, products and orders.

Published on Google Play: https://play.google.com/store/apps/details?id=com.tarwi2a.app

Web build: https://tarwi2a.vercel.app

## Features

- Menu with categories and product details
- Cart and checkout
- Order history and order status
- Push notifications with Firebase Cloud Messaging, plus local notifications
- Delivery address picking on a map (OpenStreetMap)
- Admin screens for products, orders and a dashboard with charts
- PDF invoices and printing
- Arabic UI with RTL layout
- Offline handling when the connection drops

## Stack

- Flutter and Dart (SDK >= 3.3)
- Supabase for auth, database and storage (`supabase_flutter`)
- Firebase Core and Firebase Messaging for notifications
- `flutter_bloc` for state management, with `freezed` and `json_serializable` for models
- `go_router` for navigation, `get_it` for dependency injection, `dartz` for error handling
- `flutter_osm_plugin` and `latlong2` for maps
- `pdf` and `printing` for invoices, `fl_chart` for dashboard charts
- `connectivity_plus` for network state, `flutter_secure_storage` and `local_auth` for the lock screen
- Sentry for error reporting

## Project structure

```
lib/
  app/             theme
  application/     cubits (auth, cart, orders, notifications, theme)
  core/            constants, dependency injection, logger, services, utils
  domain/          entities, enums, failures, repositories
  infrastructure/  datasources, dtos, repositories
  presentation/    screens and widgets
  router/          routes
```

## Running it

1. `flutter pub get`
2. `dart run build_runner build --delete-conflicting-outputs` to generate the freezed and json_serializable models
3. Add your Firebase config: `android/app/google-services.json` and the iOS `GoogleService-Info.plist`
4. Point the app at a Supabase project. The app reads the values from `--dart-define`:

```
flutter run \
  --dart-define=SUPABASE_URL=<your-project-url> \
  --dart-define=SUPABASE_ANON_KEY=<your-anon-key>
```
