# KinetiX AI (fitness app with an on-device AI coach that counts reps and corrects form by voice)
Мобилно приложение, което гледа през камерата, брои повторенията и поправя техниката на глас.

KinetiX AI is a fitness product started by a personal trainer from Sofia: an app that does what he does in the gym, watching an exercise, counting reps and saying what to fix, in real time and right on the phone. The video never leaves the device. We built the app, the server, the admin panel and the website.

**Live:** https://kinetixfit.com · **Case study:** https://saitami.bg/en/kinetix-ai-fitness-app-with-ai-form-correction

![kinetixfit.com hero with a real recording from the app](screenshots/website-hero.webp)

## What it does for the client

The client had three requirements: work in real time, with no delay that makes a cue useless; never send video anywhere; and tell a real mistake from a bad camera angle, because a coach who gets it wrong is worse than none.

A pose model runs on the phone 30 times per second and gives 33 points on the body; the app sees only those points. The ai-core package turns them into a verdict per rep, using rules for joint angles, tilt and symmetry tuned against the client's own gym recordings, which he sent every week from the first prototype on. Before analysis starts, the app checks the camera angle and that the whole body is in frame.

The coach gives one command at a time, the most important one, waits for it to be done, and praises clean reps. The voice is pre-recorded in Bulgarian and English. Around this core sit ready-made workouts, a player, progress tracking and a Pro subscription, plus an admin panel where the client manages exercises, AI criteria, programmes and his own videos.

The project is ongoing: the app is in TestFlight with the client, and App Store, Google Play and in-store subscriptions come next.

## Key features

- Real-time, on-device AI form correction; the camera image is never stored or uploaded
- Camera-based rep counting that counts only clean reps
- Five exercises (squat, lunge, push-up, deadlift and row, bicep curl) with rules for angles, tilt and symmetry
- Camera angle and frame check before analysis starts
- Pre-recorded voice cues in Bulgarian and English, one at a time, with praise for clean reps
- Ready-made workouts: HIIT, strength, stretching and technique, with sets, rest periods and trainer video
- Progress, history and clean reps by exercise
- Sign in with an email code, Google or Apple; Pro subscription through Stripe
- Admin panel: exercises, AI criteria, programmes, video upload with server transcoding, users, statistics and payments
- Bilingual website with an early-access form that writes straight to the server

## Architecture

```mermaid
flowchart LR
  user["Athlete"] --> app["Mobile app - React Native and Expo"]
  app --> cam["Phone camera"]
  cam --> pose["MediaPipe pose model on device"]
  pose --> core["ai-core rules - rep verdicts"]
  core --> voice["Pre-recorded voice cues"]
  app --> server["Server - Next.js"]
  server --> db[("PostgreSQL")]
  server --> stripe["Stripe subscriptions"]
  server --> ffmpeg["Video transcoding - ffmpeg"]
  owner["Client"] --> admin["Admin panel - React"]
  admin --> server
  visitors["Visitors"] --> site["Website - kinetixfit.com"]
  site -->|"early access form"| server
```

Only points on the body cross from the camera to the rules; no frame leaves the phone.

## Stack

- **Mobile:** React Native, Expo, TypeScript, MediaPipe
- **Server:** Next.js, PostgreSQL, Stripe
- **Admin and website:** React, Vite
- **Voice:** ElevenLabs

## Screenshots

<img src="screenshots/ai-cue-lunge.webp" alt="AI cue during a lunge" width="300">

AI mode outdoors: the coach says "Straighten your torso" during a lunge, with the clean-rep counter.

<img src="screenshots/ai-clean-rep-squat.webp" alt="Clean rep during a squat" width="300">

A clean squat rep: the skeleton stays green and the counter goes up.

![Website AI correction section](screenshots/website-ai-correction.webp)
The website section on AI correction: green is right, yellow is fix it, next to a real recording from the app.

![Admin exercises list](screenshots/admin-exercises.webp)
The client's admin panel: exercises with their status, trainer video and AI profile.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
