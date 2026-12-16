# Engineering Challenges

## 1. A plan that adapts from history

**Problem:** a fixed plan is either too hard or too easy after a few weeks.

**Approach:** session ratings drive it: repeated Tough ratings swap in a flexibility session, and many Easy ratings suggest moving up a level.

**Trade-off:** it depends on users rating their sessions.

**Outcome:** the plan responds to the user and returns to normal when the signal fades.

## 2. Respecting rest days

**Problem:** beginners need recovery, but users choose their own practice days.

**Approach:** the generator keeps a rest day between beginner practices where the chosen days allow it, and otherwise keeps the user's choice.

**Trade-off:** with five or six days there is no room for spacing.

**Outcome:** sensible spacing without overriding the user.

## 3. Content as a catalogue

**Problem:** exercises, variants and cues have to stay consistent across programmes.

**Approach:** a single catalogue with cues keyed by exercise id; longer plans repeat a themed week and step up to extended variants.

**Trade-off:** the catalogue needs careful review because many screens depend on it.

**Outcome:** new programmes reuse the same content.
