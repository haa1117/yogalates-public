<div align="center">

<img src="assets/branding/app-icon.webp" alt="Yogalates: Yoga &amp; Pilates icon" width="110" />

# Yogalates: Yoga & Pilates

**Guided yoga and Pilates at home, with a plan that adapts to how practice is going.**

**Android**<br/>
Flutter · Dart · Firebase · Play Billing

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/yogalates-beginners.webp" width="230" alt="Store graphic introducing yoga for beginners" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/yogalates-plans.webp" width="230" alt="Store graphic of weekly plans" />
<br/><sub>Google Play listing artwork.</sub>

</div>

---

## Get the App

<p>
  <a href="https://play.google.com/store/apps/details?id=com.yoglates.yogalates_female_workout"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Yogalates](https://futurewatch.co/contact?type=product&ref=yogalates) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | Yoga and Pilates programmes with guided sessions |
| **Platform** | Android |
| **Guidance** | On-screen cues and spoken prompts |
| **Tests** | 77 Dart test files |

## Product Showcase

Screenshots are the graphics from the app's Google Play listing.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/yogalates-beginners.webp" width="200" alt="Store graphic introducing yoga for beginners"/><br/><sub><b>For beginners</b><br/>Goals and categories</sub></td>
    <td align="center"><img src="assets/screenshots/yogalates-plans.webp" width="200" alt="Store graphic of weekly plans"/><br/><sub><b>Plans</b><br/>Week by week</sub></td>
    <td align="center"><img src="assets/screenshots/yogalates-moves.webp" width="200" alt="Store graphic of exercise categories"/><br/><sub><b>Moves</b><br/>Core, flexibility, legs</sub></td>
    <td align="center"><img src="assets/screenshots/yogalates-goals.webp" width="200" alt="Store graphic of target areas"/><br/><sub><b>Body goals</b><br/>Back, core, glutes, legs</sub></td>
  </tr>
</table>

## Key Features

- **Programmes and weekly plan.** Including a multi-week starter plan.
- **Coaching cues.** Setup, form, breath and an easier option per exercise.
- **Voice guidance.** Text-to-speech during sessions.
- **Progress.** History, consistency and PDF export.
- **Reminders.** Practice notifications.

## Engineering Highlights

### A plan that adapts from history
- **Problem:** a fixed plan is either too hard or too easy after a few weeks.
- **Approach:** session ratings drive it: repeated Tough ratings swap in a flexibility session, and many Easy ratings suggest moving up a level.
- **Outcome:** the plan responds to the user and returns to normal when the signal fades.

### Respecting rest days
- **Problem:** beginners need recovery, but users choose their own practice days.
- **Approach:** the generator keeps a rest day between beginner practices where the chosen days allow it, and otherwise keeps the user's choice.
- **Outcome:** sensible spacing without overriding the user.

### Content as a catalogue
- **Problem:** exercises, variants and cues have to stay consistent across programmes.
- **Approach:** a single catalogue with cues keyed by exercise id; longer plans repeat a themed week and step up to extended variants.
- **Outcome:** new programmes reuse the same content.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Yogalates: Yoga &amp; Pilates system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Onboarding"]
        N0_1["Programmes"]
        N0_2["Workout"]
        N0_3["Progress"]
    end
    subgraph L1["Personalisation"]
        N1_0["Plan generator"]
        N1_1["Plan adapter"]
    end
    subgraph L2["Content"]
        N2_0["Catalogue"]
        N2_1["Exercise cues"]
        N2_2["Audio"]
    end
    subgraph L3["Services"]
        N3_0["Firebase"]
        N3_1["Billing"]
        N3_2["Reminders"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | provider |
| Media | lottie, flutter_tts |
| Services | Firebase, sign-in, in-app purchase, ad mediation |
| Export | pdf |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
