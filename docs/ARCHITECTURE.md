# Architecture

A content catalogue and personalisation layer feed the workout screens.

![System overview](../assets/diagrams/system-overview.svg)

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

## Layers

| Layer | Parts |
|---|---|
| Screens | Onboarding, Programmes, Workout, Progress |
| Personalisation | Plan generator, Plan adapter |
| Content | Catalogue, Exercise cues, Audio |
| Services | Firebase, Billing, Reminders |

## Main flow

1. Onboarding collects goals, level and days.
2. The generator builds a weekly plan.
3. Sessions guide the user with cues and voice.
4. Ratings and history adjust the plan.

The labels here are conceptual. They do not reproduce production identifiers.
