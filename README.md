# HomeRental

A Flutter prototype for two sides of a rental inquiry. Visitors search sample homes across Andhra Pradesh and request bookings. Owners can publish property details and review incoming requests.

**[Read the project report](Document/Home%20Rental.pdf)** · [Explore the app routes](lib/app_routes.dart)

## Try both roles

| Visitor | Owner |
| --- | --- |
| [Search listings](lib/visitor/visitor_home.dart) by title or location. Try Vijayawada or Guntur. | [Add a house](lib/owner/add_house.dart) with property details and photos. |
| [Review a home](lib/visitor/house_details.dart) and [submit a request](lib/visitor/book.dart). | [Review requests](lib/owner/bookings.dart) and mark one confirmed or rejected. |
| [Check bookings](lib/visitor/my_bookings.dart) for updates. | [View your listings](lib/owner/my_houses.dart). |

**Where the data comes from**  
The visitor home generates five sample properties per location. Owner uploads go to Firestore and Firebase Storage. A newly uploaded house will not automatically appear in the generated visitor list.

## Android setup

Use Flutter with Dart 3.9.2 or a compatible later 3.x version, an Android device or emulator, and a development Firebase project.

```sh
git clone https://github.com/RanjithJeelagaa/HomeRental.git
cd HomeRental
flutter pub get
```

1. Register an Android app in your Firebase project using `com.example.homerental` from the [Gradle configuration](android/app/build.gradle.kts).
2. Place your own `google-services.json` in `android/app/` and keep it local.
3. Enable email and password sign-in, Cloud Firestore and Firebase Storage. Configure access for test users and use fictional listing details.
4. Run `flutter run` and create separate owner and visitor accounts.

## How a request is stored

[The booking screen](lib/visitor/book.dart) writes a request to `bookings` and, when an owner ID is available, creates an owner-specific record under `ownerBookings`. [The owner screen](lib/owner/bookings.dart) updates the status in both places.

A useful next step is to populate the visitor list from `houses` and carry the real owner ID through checkout. That would let two test accounts follow the same property from upload to confirmation.
