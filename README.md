<p align="center">
  <img src="./assets/kasiconnect-logo.svg" alt="KasiConnect — connected local opportunity network" width="100%" />
</p>

<div align="center">
  <img src="https://img.shields.io/badge/Flutter-APP-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-LANGUAGE-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Android-PRIMARY-3DDC84?style=for-the-badge&logo=android&logoColor=111111" alt="Android primary target" />
  <img src="https://img.shields.io/badge/Web-DEMO_FALLBACK-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Web demo fallback" />
  <img src="https://img.shields.io/badge/STATE-FLUTTER_BOOTSTRAP-6D5DFB?style=for-the-badge" alt="Current state: Flutter bootstrap" />
</div>

<p align="center">
  <strong>Wonders · CPUT Computer Engineering · Cape Town 🇿🇦</strong><br/>
  <em>A township-first local-services system being engineered for the Geekulcha Annual Hackathon 2026 — Street Economy challenge.</em>
</p>

<p align="center">
  <strong>BUILD FOR USE.</strong> · POC before narrative · receipts before claims · unknown is a valid state
</p>

<div align="center">
  <a href="./assets/kasiconnect-motion-strip.svg"><img src="https://img.shields.io/badge/INSPECT-MOTION_IDENT_STORYBOARD-111111?style=for-the-badge&logoColor=white" alt="Inspect the KasiConnect motion ident storyboard" /></a>
  <a href="https://sonke.gklink.co/event/gkhack26"><img src="https://img.shields.io/badge/SONKE-GKHACK26-7B1E3A?style=for-the-badge" alt="Geekulcha Annual Hackathon 2026" /></a>
  <a href="https://kopanolabs.com/"><img src="https://img.shields.io/badge/KOPANO_LABS-PARENT_ECOSYSTEM-1C4A35?style=for-the-badge" alt="Kopano Labs" /></a>
</div>

<p align="center">
  <img src="./assets/kasiconnect-motion-strip.svg" alt="Four-frame storyboard extracted from the approved KasiConnect motion ident" width="100%" />
</p>

<p align="center"><sub>Motion storyboard extracted from the approved 10-second KasiConnect source video. The source MP4 is retained outside Git until a governed binary-media admission path is added.</sub></p>

---

## 🧭 Choose your path

<div align="center">
  <a href="#-what-kasiconnect-is"><img src="https://img.shields.io/badge/UNDERSTAND-THE_SYSTEM-07130F?style=for-the-badge&logoColor=52E2B3" alt="Understand the system" /></a>
  <a href="#-implementation-truth"><img src="https://img.shields.io/badge/INSPECT-CURRENT_TRUTH-171126?style=for-the-badge&logoColor=A98BFF" alt="Inspect current implementation truth" /></a>
  <a href="#-target-architecture"><img src="https://img.shields.io/badge/TRACE-TARGET_ARCHITECTURE-0B3D91?style=for-the-badge" alt="Trace target architecture" /></a>
  <a href="#-run-the-current-repository"><img src="https://img.shields.io/badge/RUN-THE_REPO-111111?style=for-the-badge&logo=flutter&logoColor=54C5F8" alt="Run the repository" /></a>
</div>

---

## 🏘️ What KasiConnect is

KasiConnect is being engineered as a **township-first coordination layer for nearby work and local services**.

The first bounded proof-of-concept focuses on two service categories:

- 🚗 **Mobile car wash** — a customer requests a wash at their location; a nearby provider can discover, accept and complete the job.
- 🧹 **Home cleaning** — a household requests a cleaning service; a nearby provider can coordinate the booking and build a reputation from completed work.

The system thesis is deliberately smaller than “build another jobs platform”:

> **Move verified local demand toward capable people, reduce unnecessary travel and waiting, and make a completed service leave a reusable trust signal.**

This repository is the engineering surface for that thesis.

---

## 🌧️ The lived problem

The project began from a simple observation in Cape Town: people were standing near a garage looking for work while it was raining.

The engineering question that followed was not merely “how do we digitise jobs?” It was:

> **Why should a capable person have to physically wait in difficult conditions just for the possibility that demand might arrive?**

For informal and township service work, opportunity can be fragmented across physical locations, word of mouth, private messages and chance encounters. That creates friction around:

- discovering nearby demand;
- knowing whether a job is real;
- deciding whether transport cost and distance are worth it;
- coordinating time and location;
- establishing trust between strangers; and
- carrying reputation from one completed job into the next.

KasiConnect is our attempt to model and test one complete local economic loop instead of hiding those problems behind a generic marketplace interface.

---

## 🔁 The economic loop we intend to prove

```text
NEED
  ↓
SERVICE REQUEST
  ↓
NEARBY MATCH
  ↓
TRUST CHECK
  ↓
PROVIDER ACCEPTS
  ↓
COORDINATION
  ↓
SERVICE COMPLETED
  ↓
RATING / REPUTATION
  ↓
STRONGER NEXT TRANSACTION
```

The POC is successful only when the loop can be demonstrated honestly from request to completion. Individual screens are not the proof; the **transaction state transition** is.

---

## 📡 Implementation truth

The README is evidence-first. Product intent and implemented code are not treated as the same thing.

| Surface | Current repository evidence | State |
| :--- | :--- | :---: |
| Flutter project | Generated Flutter application committed to `main`. | `IMPLEMENTED` |
| Android target | Android project exists under [`android/`](android/). | `IMPLEMENTED` |
| Web target | Web target exists under [`web/`](web/). | `IMPLEMENTED` |
| Dart application | [`lib/main.dart`](lib/main.dart) exists. | `IMPLEMENTED` |
| Product UI | `main.dart` is still the default Flutter counter application. | `NOT YET` |
| Tests | Generated counter smoke test exists in [`test/widget_test.dart`](test/widget_test.dart). | `BOOTSTRAP ONLY` |
| Firebase | No Firebase packages or configuration are committed yet. | `PLANNED` |
| Authentication | No product authentication flow is committed yet. | `PLANNED` |
| Firestore marketplace state | No marketplace collections/models are committed yet. | `PLANNED` |
| Gemini / Google ADK | No Gemini or ADK runtime is committed yet. | `PLANNED` |
| CI evidence gate | No GitHub Actions workflow is committed yet. | `PLANNED` |
| Production deployment | No production deployment receipt is declared here. | `UNKNOWN` |

<details>
<summary><strong>OPEN // Why this table exists</strong></summary>
<br/>

A proposal can describe where the system is going. A repository must show where the system **actually is**.

```text
INTENT
  ↓
IMPLEMENTATION
  ↓
TEST / MEASUREMENT
  ↓
EVIDENCE
  ↓
CLAIM
```

If evidence is missing, the state stays `PLANNED`, `NOT YET` or `UNKNOWN`. The README must not silently promote future architecture into present-tense implementation.

</details>

---

## 🧱 Target architecture

The hackathon engineering target is a Google-native mobile stack with an explicit AI trust boundary.

```mermaid
flowchart TD
    U[Customer / Service Provider] --> F[Flutter + Dart]
    F --> A[Android]
    F --> W[Web demo fallback]
    F --> AC[Firebase App Check]
    AC --> AUTH[Firebase Authentication]
    AC --> DB[Cloud Firestore]
    AC --> MSG[Firebase Cloud Messaging]
    DB --> B[Trusted backend workflows]
    AUTH --> B
    B --> M[Matching / booking state machine]
    B --> MAPS[Google Maps Platform]
    B --> AI[Gemini Enterprise / Google ADK]
    AI --> H[Interpret · assist · simplify · classify]
    M --> R[Completion + reputation receipt]
```

### Target technology map

| Layer | Selected technology | Engineering responsibility | State |
| :--- | :--- | :--- | :---: |
| Client | Flutter + Dart | Cross-platform application shell and interaction state. | `BOOTSTRAPPED` |
| Primary surface | Android | Primary mobile target for the POC. | `BOOTSTRAPPED` |
| Fallback surface | Flutter Web | Browser-based demo and recovery surface. | `BOOTSTRAPPED` |
| Identity | Firebase Authentication | User/provider authentication and session identity. | `PLANNED` |
| Data | Cloud Firestore | Service requests, booking state, profiles and reputation. | `PLANNED` |
| Backend | Cloud Functions / Cloud Run | Trusted business logic and guarded state transitions. | `PLANNED` |
| Notifications | Firebase Cloud Messaging | Opportunity and booking notifications. | `PLANNED` |
| Abuse boundary | Firebase App Check | Reduce unauthorized client access to backend resources. | `PLANNED` |
| Location | Google Maps Platform | Proximity, service locations and routing context. | `PLANNED` |
| AI assistance | Gemini Enterprise + Google ADK | Bounded request interpretation and user assistance. | `PLANNED` |

### AI trust boundary

AI may help to:

- interpret a messy service request;
- simplify or structure user input;
- classify a request into a service category;
- assist users through a workflow; and
- explain relevant system state.

AI must **not silently become authority** over:

- identity;
- authorization;
- payment state;
- completed-service truth;
- reputation; or
- irreversible booking transitions.

Those transitions belong to deterministic, auditable application logic.

---

## 📶 Low-connectivity design contract

“Offline” is not used here as a marketing synonym for “works everywhere without a network.”

The intended engineering model is:

```text
LAST VALID SYNCHRONISED STATE
        ↓
LOCAL READ / USER ACTION
        ↓
GUARDED QUEUE
        ↓
CONNECTIVITY RETURNS
        ↓
SERVER VALIDATION
        ↓
SYNCHRONISED AUTHORITATIVE STATE
```

The POC must distinguish what can be safely cached from what requires fresh server authority. New opportunities, identity-sensitive actions and final transaction state must not be fabricated when connectivity is absent.

---

## 🛡️ BUILD FOR USE contract

The Geekulcha Annual Hackathon 2026 theme is **BUILD FOR USE**. For this repository, that becomes an engineering gate rather than a slogan.

Every meaningful feature should be challenged with:

> **Would a real user trust and use this?**

### Required proof dimensions

| Dimension | Engineering question |
| :--- | :--- |
| User | Who is the exact customer or provider this feature serves? |
| Problem | What observed or validated friction does it remove? |
| State | What data changes when the user acts? |
| Trust | Why should either party believe the other side is real? |
| Security | What can an unauthorised or malicious client attempt? |
| Connectivity | What happens when the network is slow, interrupted or absent? |
| Recovery | Can a failed action be retried without duplicating economic state? |
| Measurement | What observable result would tell us the feature actually helped? |
| Sustainability | What must remain operational after demo day? |

---

## 🧪 Engineering validation ladder

```text
0. SOURCE EXISTS
      ↓
1. FLUTTER ANALYZE
      ↓
2. AUTOMATED TEST
      ↓
3. APP BOOTS
      ↓
4. CORE STATE TRANSITION WORKS
      ↓
5. FAILURE / RECONNECT PATH TESTED
      ↓
6. REAL USER CAN COMPLETE THE FLOW
      ↓
7. RECEIPT SUPPORTS THE CLAIM
```

A screenshot can prove that a screen rendered. It cannot, by itself, prove that the marketplace logic, security boundary or economic loop works.

---

## ⚙️ Run the current repository

### Prerequisites

- Flutter SDK on the stable channel
- Dart SDK supplied by Flutter
- Android Studio / Android SDK for Android development
- Chrome or another supported browser for Flutter Web

### Install dependencies

```bash
flutter pub get
```

### Static analysis

```bash
flutter analyze
```

### Tests

```bash
flutter test
```

### Run on Android

```bash
flutter devices
flutter run -d <android-device-id>
```

### Run the web fallback

```bash
flutter run -d chrome
```

> **Current expected behaviour:** the repository still renders Flutter's generated counter demo. Replacing that scaffold with the governed KasiConnect product shell is the next product implementation gate.

---

## 🗂️ Repository map

```text
KasiConnect-/
├── android/                # Android target generated by Flutter
├── lib/
│   └── main.dart           # Current generated counter application
├── test/
│   └── widget_test.dart    # Current generated counter smoke test
├── web/                    # Flutter Web target
├── assets/                 # Canonical public brand/media assets
│   ├── kasiconnect-logo.svg
│   └── kasiconnect-motion-strip.svg
├── analysis_options.yaml   # Dart / Flutter lint configuration
├── pubspec.yaml            # Package manifest and dependencies
└── README.md               # Public engineering truth surface
```

---

## 🛣️ Governed implementation sequence

### PR0 — Truth + engineering baseline

- replace generated README with an evidence-first project surface;
- admit canonical KasiConnect brand media;
- establish implementation-vs-target status;
- replace `com.example.kasi_connect` with a governed application ID;
- add CI for `flutter analyze` and `flutter test`.

### PR1 — Product shell

- remove Flutter counter UI;
- establish KasiConnect design tokens and app identity;
- create Customer / Provider role selection;
- expose Mobile Car Wash / Home Cleaning service categories;
- establish navigation and bounded UI state.

### PR2 — Firebase spine

- configure FlutterFire;
- add Firebase Authentication;
- model Firestore collections and indexes;
- add App Check and initial security rules;
- establish emulator/dev workflow before production data.

### PR3 — First complete economic loop

- request a service;
- discover/match an eligible provider;
- accept a booking;
- coordinate service state;
- complete the service;
- write a guarded rating/reputation outcome.

### PR4 — Bounded Gemini / ADK assistance

Only after the deterministic transaction path exists:

- interpret service requests;
- assist users with structured input;
- test prompt/output boundaries;
- prevent AI output from becoming authoritative transaction state.

---

## 🏁 Hackathon context

**Event:** Geekulcha Annual Hackathon 2026  
**Dates:** 25–27 September 2026  
**Challenge:** Street Economy  
**Theme:** BUILD FOR USE  
**Team:** Wonders  
**Academic base:** Computer Engineering, Cape Peninsula University of Technology (CPUT)

The submission story is intentionally aligned to the engineering story:

```text
PROBLEM
  → IDENTIFIED USERS
  → SOLUTION
  → TRL / POC EVIDENCE
  → ARCHITECTURE
  → USER JOURNEY
  → TRUST + SECURITY
  → GO-TO-MARKET
  → MEASURABLE IMPACT
```

KasiConnect is not treated as validated merely because the deck exists. Hackathon material describes the experiment; this repository must accumulate the implementation receipts.

---

## 📐 Measures we intend to validate

These are **measurement targets**, not current results:

- time from request creation to provider acceptance;
- distance between customer and matched provider;
- booking completion rate;
- failed or abandoned booking rate;
- repeat customer/provider usage;
- percentage of actions recovered correctly after interrupted connectivity;
- trust/safety incidents and dispute frequency; and
- user-reported confidence in the booking flow.

No value should be published as a result until the measurement exists.

---

## 🧠 Wonders engineering doctrine

We are Computer Engineering students, but “computer” narrows the tool — it does not narrow the responsibility.

The operating loop is:

```text
CHALLENGE
   ↓
PERCEIVE
   ↓
MODEL
   ↓
DESIGN
   ↓
BUILD
   ↓
MEASURE
   ↓
VALIDATE
   ↓
COMMUNICATE
   ↓
ITERATE
```

Science asks us to observe and test.  
Technology gives us implementation surfaces.  
Engineering forces trade-offs under constraints.  
Mathematics gives us models and measurable relationships.

The objective is not to produce the most impressive demo. The objective is to produce a POC whose claims can survive inspection.

---

## 🧾 Evidence and claims policy

```text
POC BEFORE NARRATIVE
RECEIPTS BEFORE CLAIMS
SOURCE AUTHORITY BEFORE RETRIEVAL CONFIDENCE
GOVERNANCE BEFORE DRIFT
UNKNOWN IS A VALID STATE
FAILURE MUST LEAVE A RECEIPT
TARGET ARCHITECTURE MUST NOT SILENTLY BECOME IMPLEMENTED ARCHITECTURE
```

Public README rules:

- do not invent user counts, tests, performance numbers, security scores or adoption;
- do not claim Firebase, Gemini, ADK, Maps or deployment are implemented until repository evidence exists;
- do not call an architectural hypothesis a validated result;
- do not publish private student/contact information;
- distinguish generated scaffold code from KasiConnect product code; and
- update this README when implementation materially changes the state table.

No license file is currently present in this repository, so this README makes **no licensing claim**.

---

## 🔗 Enter the ecosystem

<div align="center">
  <a href="https://kopanolabs.com/"><img src="https://img.shields.io/badge/KOPANO_LABS-ENTER_THE_LAB-1C4A35?style=for-the-badge" alt="Kopano Labs" /></a>
  <a href="https://crisisconnect.kopanolabs.com/"><img src="https://img.shields.io/badge/CRISIS_CONNECT-NAMING_LINEAGE-0B3D91?style=for-the-badge" alt="Crisis Connect" /></a>
  <a href="https://github.com/RobynAwesome/Introduction-to-MCP"><img src="https://img.shields.io/badge/KOPANO_CONTEXT-GOVERNANCE-07130F?style=for-the-badge&logo=github&logoColor=52E2B3" alt="Kopano Context governance" /></a>
</div>

---

<p align="center">
  <strong>Wonders × KasiConnect</strong><br/>
  <em>Connect the need. Prove the transaction. Leave the receipt.</em>
</p>
