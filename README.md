# SACU · University Cafeteria Automation System

**English** · [Español](README.es.md) · [📄 View technical documentation](docs/DOCUMENTATION.md)

SACU is an ordering system for the UDLAP cafeteria. Students order and pay from an Android app, get a turn number and see the wait time; the kitchen receives orders in real time on a desktop panel.

Academic team project for the Systems Design and Management course, UDLAP (January – April 2026).

![Sign in, menu, cart and order summary](docs/screenshots/01.webp)

![Processed payment, notifications, order detail and payment methods](docs/screenshots/02.webp)

## Tech stack

**App:** Kotlin · Firebase Authentication · Cloud Firestore · local notifications
**Kitchen panel:** Python · CustomTkinter · firebase-admin

## How to run it

1. Create a Firebase project with **Authentication** (email/password) and **Cloud Firestore**.
2. **App:** register the app with the package `com.example.sacu`, put your `google-services.json` in `app/` and run it from Android Studio.
3. **Panel:** download the service account key as `panel-cocina/serviceAccountKey.json` and run:

   ```bash
   cd panel-cocina
   python -m pip install -r requirements.txt
   python main.py
   ```

The test data (student IDs, products and cards) is in the [technical documentation](docs/DOCUMENTATION.md).

## Team

Team project. Original repository: [KD08GG/SACU](https://github.com/KD08GG/SACU).

- **Santiago Barroso:** Android app frontend, Firebase integration and screen testing. · [Portfolio](https://santiagobarroso-code.github.io/projects/sacu)

---

© 2026 SACU team. All rights reserved. This code is shared only as a work sample.
