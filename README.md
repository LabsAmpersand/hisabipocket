<p align="center"><img src="docs/banner.jpg" width="100%" alt="Hisabi Pocket, a detective for what you're spending. A detective with a magnifying glass for a head stands under a street light in the rain, holding a bag of crisps, below a neon sign that says Hisabi in Arabic. Work in progress."></p>

You're probably still paying for something you forgot about. Hisabi Pocket is a budgeting app with a detective in it: it goes through what you've been spending, finds the thing that charges you every month, and asks if you want to keep an eye on it.

*Hisabi* (حسابي) is Arabic for "my account".

> [!NOTE]
> Hisabi Pocket is a work in progress, and some of it isn't finished yet (see [what's left](#whats-left)). Adding things by voice only works on Android so far.

## What it does

- Say "twenty for groceries" and it's logged.
- Take a photo of a receipt and it reads it for you.
- It spots subscriptions and other things that keep coming back.
- Set budgets and savings goals, and see where the money went.
- Every week it tells you what kind of spender you are. If most of it goes on the weekend, you're a "Weekend Warrior".
- Export everything to CSV or PDF when you need it.

## What's left

- [ ] Finish the home screen widgets: budget, top categories, trends, quick actions and savings goals
- [ ] Read receipts on the phone. Right now the photo goes to a service called [Veryfi](https://www.veryfi.com) to be read
- [ ] Small animations and vibrations

The details are in [TODO.md](TODO.md).

## Build it yourself

You need [Flutter](https://docs.flutter.dev/get-started/install) (stable, with Dart 3.4.1 or newer) and a [Firebase](https://console.firebase.google.com) project with Authentication, Google sign-in and Firestore turned on.

```sh
git clone https://github.com/LabsAmpersand/hisabipocket.git
cd hisabipocket
flutter pub get
dart pub global activate flutterfire_cli
flutterfire configure
```

Make a file called `.env` in the project folder with your own keys:

```sh
AI_API_KEY=
VERYFI_CLIENT_ID=
VERYFI_API_KEY=
FIREBASE_API_KEY=
GOOGLE_CLIENT_ID=
```

The AI key is for [ai.hackclub.com](https://ai.hackclub.com). To use another service, add its address as `AI_BASE_URL`. The Veryfi ones are for reading receipts.

Then plug in your phone and run it:

```sh
flutter run
```

Your keys end up inside the app you build, so don't share that build with anyone.

## How it's built

Flutter, with Riverpod and go_router. Accounts and data are in Firebase, and Hive keeps a copy on the phone. The code is in `lib/`: `features/` has a folder for each screen, and `core/` has everything they share.

## Who made it

Started by [Akshat](https://github.com/ItsAkshatSh), now part of [Ampersand Labs](https://github.com/LabsAmpersand).

Found a bug or have an idea? [Open an issue](https://github.com/LabsAmpersand/hisabipocket/issues), or tell us on [Instagram](https://www.instagram.com/mpersandlabs/) what you're still paying for and never use.
