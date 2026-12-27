# Kenzy — spiritual-life tracker (web app)

Kenzy keeps a Coptic Orthodox daily life in one place: prayers, fasting and liturgies recorded day
by day, scored as points and achievements, with the Bible and the Agpeya readable offline, and a
phone app that stays in step with the same account.

**Live:** https://9cx1.pythonanywhere.com/

## What it does

- **Daily tracking.** Prayers, fasting and liturgy attendance recorded day by day, with points,
  streaks and a dashboard that shows where the week is going.
- **Achievements.** Progress as levels and badges rather than a bare counter.
- **Reading, offline.** The Bible in Arabic, English (KJV) and the other bundled languages, plus
  the Agpeya. A service worker keeps the reading text and the app shell available with no
  connection, and shows a real offline page instead of the browser's.
- **Highlights and notes** on verses, kept per account.
- **Push notifications to the phone.** What gets pushed — and how often — is chosen per day from
  the web app's settings, and the phone app receives it through Firebase Cloud Messaging.
- **One account across web and phone.** Sign in with email and a one-time code; a Firebase
  two-step flow is used where the phone is already signed in.
- **Privacy switches.** What other members can see is toggled per field, and the choice is stored
  on the account.
- **Fifteen themes and five UI styles**, chosen in an Appearance screen and applied before the
  first paint, so there is no flash of the wrong colours.
- **Church groups.** Members belong to a church; the group has its own inbox and its own posts.

## Stack

- **Backend:** Flask, blueprints per area (auth, dashboard, church, library, push, badge, device,
  inbox, user, misc), SQLAlchemy models, Alembic migrations
- **Auth:** email one-time codes over SMTP, and Firebase ID-token verification for the phone app
- **Push:** Firebase Cloud Messaging, with device sessions tracked server-side
- **Front end:** server-rendered shell plus a JavaScript app, a service worker for offline, CSS
  theme packs
- **Hosting:** PythonAnywhere

## Why the source is not here

This repository is a showcase. The application source is not public — the site is live and open to
visit, and this page documents what it is and how it is built.

## Screenshots

Coming to this README.

---

Built by [Youssef Sameh Salah](https://youssefsalah.pythonanywhere.com/) in Cairo.
