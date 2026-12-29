<p align="center">
  <img src="assets/header-full-stack.svg" width="100%" alt="Dawood Akbar, Full Stack Developer. I build the app, the API behind it, and the database under both.">
</p>

<p align="center">
  <a href="https://dawoodakbar.github.io"><img src="https://img.shields.io/badge/Portfolio-dawoodakbar.github.io-5b9dff?style=for-the-badge&logo=safari&logoColor=white" alt="Portfolio"></a>
  <a href="https://dawoodakbar.github.io/Dawood_Akbar_Full_Stack_Developer_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-f5a524?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Resume PDF"></a>
  <a href="https://linkedin.com/in/dawood-akbar"><img src="https://img.shields.io/badge/LinkedIn-dawood--akbar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:dawoodakbar806@gmail.com"><img src="https://img.shields.io/badge/Email-dawoodakbar806%40gmail.com-1f2a4d?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-Full_stack_and_iOS_roles-34d399?style=for-the-badge" alt="Open to full stack and iOS roles">
</p>

<p align="center">
  <img src="assets/stats-full-stack.svg" width="100%" alt="5 apps live on the App Store, 7 client apps worked on, 2 back ends in Node.js and Vapor, over 1,150 tests in BookEasy and FitTracker">
</p>

I started in iOS, where I build and maintain production apps in Swift with **UIKit** and **SwiftUI**. Now I build the whole product: apps for iPhone, Apple Watch and Android, REST APIs in **Node.js** and **Vapor**, and the **PostgreSQL** databases behind them.

## Full stack projects

### [BookEasy](https://github.com/Dawoodakbar/bookeasy)

<p align="center">
  <img src="assets/bookeasy.svg" width="100%" alt="BookEasy: a Flutter app, a Node.js API, a PostgreSQL database and an email job">
</p>

<p align="center">
  <img src="assets/bookeasy-screens.png" width="100%" alt="BookEasy screens: find a dentist and choose a time on iPhone, owner calendar and stats on Android">
</p>

- **App:** Flutter and Dart, one code base for iOS, Android and the web, with Apple's real Liquid Glass on iOS 26 and newer
- **API:** Node.js, TypeScript and Express, with JWT login, Argon2 password hashing, checked input and rate limits
- **Database:** PostgreSQL with hand-written SQL and migrations. An exclusion constraint makes double bookings impossible, even when two people tap at the same moment
- **Emails:** a background job sends confirmations, changes and reminders

### [FitTracker](https://github.com/Dawoodakbar/FitTracker)

<p align="center">
  <img src="assets/fittracker-overview.svg" width="100%" alt="FitTracker: Clean Architecture layers with dependencies pointing inward to Domain">
</p>

<p align="center">
  <img src="assets/fittracker-app-and-watch.png" width="100%" alt="FitTracker as an iPhone app, a Home Screen widget, a training plan and an Apple Watch app">
</p>

- **iPhone:** SwiftUI and Swift 6, Core Data behind repository protocols, and a CoreBluetooth heart-rate parser
- **[Apple Watch](https://github.com/Dawoodakbar/FitTracker/tree/main/FitTrackerWatch) and [widgets](https://github.com/Dawoodakbar/FitTracker/tree/main/FitTrackerWidget):** a watchOS app fed by WatchConnectivity, plus WidgetKit widgets for the Home Screen, Lock Screen and watch face
- **API:** Vapor and Fluent with PostgreSQL in Docker, short-lived JWT access tokens and single-use refresh tokens. Connecting the app to it is the next step

## Production iOS work

Client apps at [MLBench](https://github.com/MLBenchPvtLtd). The source is private; the cards describe my own work on each.

<p align="center">
  <a href="https://apps.apple.com/us/app/fikar/id6758303152"><img src="assets/card-fikar.svg" width="49%" alt="Fikar: main iOS contributor"></a>
  <a href="https://apps.apple.com/us/app/true-drop/id6755297972"><img src="assets/card-truedrop.svg" width="49%" alt="True Drop: StoreKit 2 subscriptions"></a>
</p>
<p align="center">
  <img src="assets/card-sokar.svg" width="49%" alt="Sokar: CoreBluetooth module">
  <img src="assets/card-belleria.svg" width="49%" alt="Belleria: sole iOS developer">
</p>

<p align="center">
  <img src="assets/live.svg" width="100%" alt="Live on the App Store: Fikar, True Drop, Koy, Lumashape, MyMufti">
</p>

## Under the hood

Real commits from Fikar. Memory leaks, data races and duplicated code, found and fixed.

<p align="center">
  <img src="assets/commits.svg" width="100%" alt="Fikar commit log showing memory, threading and refactoring fixes">
</p>

## More apps

| App | Where | What I did |
| --- | --- | --- |
| **Koy** | MLBench · App Store | Fixed push delivery, Firebase phone auth, Apple and Google sign-in, and nearby discovery. Added state-driven pulse animations. |
| **Lumashape** | MLBench · App Store | Input validation, original and segmented image upload, image orientation and unit fixes. |
| **Sketch Anime** | 3TechSoft | Photo-to-sketch with Core Image in a UIKit codebase, cancellable background processing, iPad layouts, ATT and SKAdNetwork. |

## Open source

| Project | Built with | What it shows |
| --- | --- | --- |
| [**Movies Browser**](https://github.com/Dawoodakbar/BroswersApp) | UIKit · Core Data · URLSession | Compositional layouts, search, pagination, offline favorites, NSCache images |
| [**Dex**](https://github.com/Dawoodakbar/Dex) | SwiftUI · Core Data · WidgetKit | Offline-first Pokédex with a home screen widget |
| [**FireLime**](https://github.com/Dawoodakbar/FireLime) | SwiftUI · Firebase | Real-time group chat with Apple and Google sign-in |
| [**HP Trivia**](https://github.com/Dawoodakbar/Hp-Trivia) | SwiftUI · StoreKit · AVKit | Quiz game with in-app purchases |
| [**CueSense**](https://github.com/Dawoodakbar/CueSense.swiftpm) | SwiftUI · SwiftData · Speech | On-device social-cue assistant |
| [**BBQuotes**](https://github.com/Dawoodakbar/BBQuotes) | SwiftUI · async/await | Quotes and characters from a REST API |

## Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=swift,dart,flutter,nodejs,ts,express,postgres,docker,firebase,xcode,git,github&theme=dark" alt="Swift, Dart, Flutter, Node.js, TypeScript, Express, PostgreSQL, Docker, Firebase, Xcode, Git, GitHub">
</p>

**Apple platforms** Swift · UIKit · SwiftUI · watchOS · WidgetKit · WatchConnectivity · Combine · Core Data · SwiftData · Core Animation · Core Graphics · CoreBluetooth · Core Image · StoreKit 2  
**Cross-platform** Flutter · Dart · iOS, Android and web from one code base  
**Back end** Node.js · TypeScript · Express · Vapor · Fluent · REST APIs · JWT · background jobs  
**Databases** PostgreSQL · SQL · migrations · constraints and transactions · SQLite  
**Concurrency** async/await · actors · GCD · cancellable tasks · leak, retain-cycle and data-race fixes  
**Integrations** Firebase Cloud Messaging · Firebase Auth and Firestore · Apple Pay · Sign in with Apple · Google Sign-In · Socket.IO  
**Quality** MVVM · Clean Architecture · Coordinator · dependency injection · XCUITest · Swift Testing · Vitest · Flutter tests · SwiftLint
