# Ahmad Abdulkarim

I'm a Flutter developer in Damascus. A lot of my work is on things that have to keep working when the phone is locked, the app is closed or there's no signal: ride requests that ring, video calls that connect, bus trips you can plan offline.

I've worked at IT Land Technologies since June 2025, and I build my own apps under the name Akoding.

[akoding.dev](https://akoding.dev) · [LinkedIn](https://www.linkedin.com/in/ahmad-abdulkarim/) · [ahmaddoolt@gmail.com](mailto:ahmaddoolt@gmail.com)

## At IT Land Technologies

### Wi: ride-hailing apps for drivers and passengers

A driver who doesn't hear a request loses the ride. On Android I built a full-screen alert in native Java that wakes a locked phone and shows the route, the price, and the Accept and Decline buttons. A request can arrive by push, live socket or background polling, so the app removes duplicates and rings once.

For passengers I built scheduled rides and international trips with a choice of vehicle. I also moved both apps' state management from GetX to BLoC. Together they have about 1,000 automated tests.

Wi Driver: [Google Play](https://play.google.com/store/apps/details?id=com.wi.driverAn) · [App Store](https://apps.apple.com/app/id6760003567)<br>
Wi Ride & More: [Google Play](https://play.google.com/store/apps/details?id=com.wi.passenger) · [App Store](https://apps.apple.com/app/id6759909887)

### Signo: video calls with a sign language interpreter

If you answer a call while the app is closed, the phone reports your answer before Flutter has started, and the answer can get lost. I made Signo pick that call up on launch, but only when it was really answered, so a phone that is still ringing never joins by itself. I work on Signo with a team, and I also added the in-call chat and redesigned many of the screens.

[Google Play](https://play.google.com/store/apps/details?id=com.itland.metasign) · [App Store](https://apps.apple.com/app/id1642515920)

### Mada: student and teacher apps for online tutoring

A team project with live classes on BigBlueButton. My part includes the checkout redesign, shared links that open the right class, and the wallet where teachers follow their earnings.

[Student app](https://play.google.com/store/apps/details?id=net.expertree) · [Teacher app](https://play.google.com/store/apps/details?id=net.expertree.teacher)

### Wosoul: website accessibility, in development

A widget that lets visitors change how a website looks and have it read aloud, in Arabic and English. I work on the TypeScript SDK, its ASP.NET Core API and the portal for site owners.

## My own apps

### Otobees: a route planner for Damascus microbuses

Volunteers ride the lines and record them. The app finds direct rides and trips with up to two transfers, and the search runs on the phone, so it works without a connection.

Behind it is Otobees Admin, a private tool I built to record a line by GPS, clean up the path and publish it as a signed update, so a new route doesn't need an app release.

[Google Play](https://play.google.com/store/apps/details?id=com.clovercore.otobees)

### Smaller apps

- **UniCurve** tracks courses and GPA for university students, and works out the grades they need to reach a target. [Google Play](https://play.google.com/store/apps/details?id=com.clovertech.unicurve)
- **Budgilo** tracks income and spending offline, with wallets, 142 currencies and 13 languages. [Google Play](https://play.google.com/store/apps/details?id=com.budgifydev.budgify) · [Code](https://github.com/Ahmaddoolt/budgify-app)
- **Wareed** connects blood donors in Syria with people who need them, by blood type and distance, and sends alerts. [Code](https://github.com/Ahmaddoolt/bloody)

## Right now

- Adding an offline map and place search to Otobees
- Learning C# and ASP.NET Core by building a data server for Otobees
- Building Akoding DevKit, a private toolkit of the parts every app needs: sign-in, notifications, maps, logging

## How I work

I write a short spec before I build a feature. I use AI coding agents for part of the work, and I review and test the result.

Most of my code is in private repositories, so the activity graph on this page shows only a small part of it.

## Tools

**Every day:** Flutter, Dart, BLoC, Riverpod, native Android (Java and Kotlin), Agora, CallKit, Pusher, Firebase, Google Maps, Supabase, SQLite, Hive<br>
**Also:** TypeScript, PostgreSQL<br>
**Learning:** C#, ASP.NET Core, EF Core, Docker

## Background

B.Sc. in Information Engineering, Aljazeera Private University, 2024<br>
Web Accessibility certificate, ITU Academy, November 2026<br>
Arabic (native) and English

I'm open to mobile roles and collaborations. Write to me at [ahmaddoolt@gmail.com](mailto:ahmaddoolt@gmail.com).
