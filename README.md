# Tallied

**Split any bill, with anyone.** An iPhone app that works out who owes whom. **Coming soon to iPhone, in beta now.**

### [Try it in your browser →](https://tallied.sanjaybaskaran.com)

[![Three screens of the iPhone app: what friends owe you, a dinner split evenly between four people, and recent activity](images/screens.png)](https://tallied.sanjaybaskaran.com)

Type what it cost, tap who was there, choose how to split it. The demo has made-up friends and runs entirely in the page, so add whatever you like.

## What it does

- **Splits the way the bill was.** Evenly, by item, by amounts, by percent or by shares.
- **Reads receipts.** Take a photo, then tap who got what. Tax and tip are shared in proportion. The reading happens on the phone.
- **Skips the group setup.** Pick people from your contacts and the bill is ready. The same friends are one tap away next time.
- **Shows friends their bills right away.** Send a link, and it opens in any browser.
- **Works offline.** Changes save on the phone first and sync when there is a connection.

## How it's built

| Part | Made with |
|---|---|
| iPhone app | Swift 6 and SwiftUI, for iOS 26 |
| Server | One Rust binary: Axum and SQLite |
| Web pages and demo | Plain TypeScript, built into the server |

A few decisions that shaped it:

- **Every cent is accounted for.** Amounts are whole numbers in the currency's smallest unit, never floating point. Leftover cents go out by largest remainder, so the parts always add up to the bill.
- **One set of worked examples.** The server, the app and the demo each do the split themselves, and all three are tested against the same file of expected answers.
- **Sending twice is safe.** Every change carries a key, so a retry on a bad connection has no second effect. Every edit carries the version it started from, so two people editing the same bill see a conflict instead of losing work.
- **Your address book stays on your phone.** Only the people you choose to add are sent.

## Status

In beta on real iPhones, and coming soon to the App Store. Until then, [try the demo](https://tallied.sanjaybaskaran.com). The source is in a private repository; this page is the introduction.

Made by [Sanjay Baskaran](https://sanjaybaskaran.tech).
