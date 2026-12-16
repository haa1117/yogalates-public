# Technical Case Study

## Context

Yogalates is for people practising at home without an instructor.

## Goal

Keep sessions safe and appropriately challenging.

## Approach

Keep content in one catalogue and derive the plan from the user's choices and session history.

## Key decisions

- **A plan that adapts from history.** session ratings drive it: repeated Tough ratings swap in a flexibility session, and many Easy ratings suggest moving up a level.
- **Respecting rest days.** the generator keeps a rest day between beginner practices where the chosen days allow it, and otherwise keeps the user's choice.
- **Content as a catalogue.** a single catalogue with cues keyed by exercise id; longer plans repeat a themed week and step up to extended variants.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | provider |
| Media | lottie, flutter_tts |
| Services | Firebase, sign-in, in-app purchase, ad mediation |
| Export | pdf |
