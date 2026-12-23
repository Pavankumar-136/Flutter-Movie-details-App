# Movie App

A Flutter movie browsing app that loads movie data from The Movie Database (TMDB). The app uses Riverpod to fetch popular, top-rated, and upcoming movies and is organized around separate screens and shared utilities.

## Main features

- Loads popular, top-rated, and upcoming movie collections from TMDB.
- Fetches the three collections concurrently and exposes the result through a Riverpod `FutureProvider`.
- Shows a loading indicator while movie data is requested and an error message if a request fails.
- Supports pull-to-refresh on the home screen to request the movie data again.
- Includes separate screen files for movie details, search, favorites, sign-in, registration, and verification flows.
- Uses Flutter Material widgets and supports Flutter's standard platform targets.

## Technology

- Flutter and Dart
- Riverpod (`flutter_riverpod`) for asynchronous app state
- TMDB REST API, requested with the Dart `http` package
- `cached_network_image`, Hive, Fluttertoast, and animated bottom navigation packages are included as dependencies

## Requirements

- Flutter SDK with Dart (the project requires Dart SDK `^3.11.1`)
- An Android or iOS emulator, a connected device, or another Flutter-supported target
- A TMDB API key for loading movie data

## Configure TMDB access

The movie provider reads its TMDB API key from `lib/utils/apikey.dart`. Add your own key there before running the app. Keep API keys private and avoid committing a real key to a public repository. A key bundled in a client app can be extracted, so use a restricted key and review TMDB's usage guidance before distributing the app.

The provider requests these TMDB endpoints:

- `/movie/popular`
- `/movie/top_rated`
- `/movie/upcoming`

It returns an error when any of the requests fails. Movie poster paths can be combined with TMDB's image base URL to load poster images.

## Get started

From the project root, fetch packages and run the app on a selected device or emulator:

```bash
flutter pub get
flutter run
```

The first launch needs network access to reach TMDB. Select a target with `flutter devices` if Flutter does not choose the intended device automatically.

## How the home screen loads movies

`HomeScreen` watches `movieProvider` using Riverpod. The provider sends the popular, top-rated, and upcoming requests together, checks that each response succeeded, and converts the JSON result lists into a `MovieState`. The screen then displays a progress indicator, an error message, or its loaded-data view. Pulling down on the view refreshes the provider.

## Project structure

```text
lib/
  main.dart                 App entry point
  State/
    movie_provider.dart     TMDB requests and MovieState
  screens/
    home_Screen.dart        Main movie screen and provider state handling
    movie_details_Screen.dart
    favorites_Screen.dart
    search_Screen.dart
    login_Screen.dart
    register_Screen.dart
    verification_Screen.dart
    splash_Screen.dart
  utils/
    apikey.dart             TMDB API key configuration
    flutter_toast_message.dart
android/                    Android runner
ios/                        iOS runner
web/                        Web runner
windows/                    Windows runner
macos/                      macOS runner
linux/                      Linux runner
test/                       Flutter tests
```

## Useful commands

```bash
flutter analyze
flutter test
flutter devices
```

`flutter analyze` checks the Dart code. `flutter test` runs the tests in `test/`.
