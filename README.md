# LiftVault

A workout tracker for iPhone, built for logging sets quickly and getting back to the bar.
It's free on the [App Store](https://apps.apple.com/us/app/liftvault/id6759976870).

<p>
  <img src="docs/screenshots/calendar.jpg" width="30%" alt="Calendar with workout days marked and recent workouts listed below">
  <img src="docs/screenshots/logging.jpg" width="30%" alt="Bench press sets being logged, with icons marking personal records">
  <img src="docs/screenshots/progress.jpg" width="30%" alt="Bench press personal records and a chart of reps over time">
</p>

## Features

- **Calendar:** see past workouts at a glance and open any day for the details.
- **Templates:** save routines like push, pull, and leg day, then apply one to start a workout.
- **Personal records:** weight and rep PRs are marked automatically.
- **Progress:** chart your reps over time at any weight you've lifted, and see sets, reps, and volume by body part.
- **Rest timer:** starts after each set and shows on the Lock Screen as a Live Activity.
- **Movement library:** 154 built-in movements, plus any you add.
- **Plate calculator:** add up the plates on the bar while you log a set.
- **AI logging:** describe a workout in plain English and Apple's on-device model turns it into sets. Requires Apple Intelligence.
- **CSV export:** take your workout history with you.

There's no account, and your workouts are stored on your phone.

## How it's built

- **SwiftUI** for the interface
- **SwiftData** for on-device storage
- **Swift Charts** for progress charts
- **ActivityKit and WidgetKit** for the rest timer Live Activity
- **Foundation Models** for turning a written workout into structured sets

Templates and logged workouts are separate models.
Applying a template copies its movements into that day's log, so editing a template later never changes past workouts.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the data models and main flows.

## Running it

You need a version of Xcode that supports iOS 26.1.

1. Clone the repo and open `AxelsLiftApp.xcodeproj`.
2. Select the `RepVault` scheme (the project's original name).
3. Run it on an iOS 26.1 or later simulator or device.
   To use a device, set your own signing team and bundle identifiers for the app and the widget extension.
