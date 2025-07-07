Lamar Shaw

SafeBurst Project Outline

I. Project Description

A. What is the app about? SafeBurst is a personal-safety Android application that lets users discreetly trigger protective actions—such as a fake phone call, notification-silencing “safe mode,” or automatic location sharing—by speaking a secret escape phrase or performing a subtle gesture (e.g., phone shake, hardware-button combo).

B. Purpose and audience - Purpose: Provide an instant, low-friction way to exit or defuse uncomfortable or dangerous real-life situations. - Primary users: College students, night-life patrons, dating-app users, commuters, and anyone who values a rapid, private safety tool.

II. Problem Addressed

A. Specific issue solved There is no effortless, socially invisible method to call for help, create a distraction, or share real-time location without unlocking the phone and opening an app.

B. Why it is important - Escalating safety concerns in social and dating scenarios - Need for accessibility-first, panic-free solutions (no complex UI in stressful moments) - Supports mental-health use cases (anxiety/over-stimulation breaks)

III. Platform

A. Target OS Android smartphones (API 21+).

B. Development stack Built with MIT App Inventor (block-based), enabling rapid prototyping for students and citizen developers.

IV. Front / Back-End Support

A. Front-End (UI components in App Inventor) - TextBox – set or edit escape phrase - Button – enable / disable Safe Mode - Labels / Notifier – status feedback - ListPicker – choose trusted contacts - Switch – toggle extra actions

B. Back-End Logic - SpeechRecognizer: Listens for user-defined keywords - AccelerometerSensor / Volume buttons: Detect triple-shake or hardware combo - PhoneCall, Texting: Place outgoing call; send GPS link - LocationSensor: Get current latitude / longitude - TinyDB: Store escape phrase & contact list

V. Functionality

A. Main features 1. Custom Trigger Phrase 2. Instant Fake Call 3. Live Location SMS 4. Safe Mode 5. Backup Gesture

B. Step-by-Step User Flow 1. Open SafeBurst → enter secret phrase & select trusted contacts 2. Tap Enable Safe Mode 3. User speaks phrase or performs gesture 4. App triggers fake call, sends SMS, activates extras 5. User reopens app to disable Safe Mode

VI. Design (Wireframes / Screen Layout)

A. Screens 1. Home / Setup: - TextBox, ListPicker, Switches, Enable Safe Mode Buttonh 2. Listening Overlay: - Status Label, Cancel Button 3. Triggered Alert: - Notifier popup

B. Layout - Clean single-screen layout for fastest setup - Translucent overlay to prevent accidental taps - Auto-dismiss feedback after trigger

