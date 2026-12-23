# Workout logging

## Timed static holds

Exercises classified as static holds use a duration field and a timer instead of repetitions. Start the timer for a set and save the elapsed time; optional added load can also be recorded. Existing workout history keeps the modality and values recorded at the time.

## Workout milestones and personal records

After a workout is saved, the completion response can include newly earned personal records and workout milestones.

## Recent workout history

The Dashboard previews up to five recent completed workouts. “View more” opens workout-only history with 10 entries per page by default; users can select 25 or 50 and move between older and newer pages.

## Exercise strength history

The web Profile includes a chart for performed strength exercises. Each point shows the highest completed set weight from one workout, in chronological order. The all-time best is highlighted, and the history is limited to the signed-in account. Cardio, timed, yoga, and unperformed exercises are not included. This chart is separate from Body measurement trends.

## Exercise picker labels

Picker labels may abbreviate repeated exercise-name terms to fit the available space. Search, accessibility labels, and saved exercise names continue to use the full canonical name.

## Gym-aware exercise search

When a gym is selected in the exercise library or workout logging, exercise search limits results to equipment compatible with that gym. Clear the gym selection to broaden the results. If nothing matches, users can also create a custom exercise.

## Workout setup formats

Workout setup formats describe how a workout is performed and are separate from an exercise's modality. EMOM, AMRAP, Ladders, and For Time settings and results are retained with workout history and exports.

## Changing a workout setup

If the setup changes after work has been logged, previous work stays in its original segment. New work is logged in a separate segment using the new setup.

## Quick workout suggestions

The Workout Log page has a compact Quick workout button below Start Workout and above the active program's routines. Suggestions use logged workout history, estimated muscle recovery, workout style, duration, and selected equipment. Body pump can balance biceps, triceps, chest, shoulders, quads, and abs or focus on one; a focused draft includes at least one compatible focus exercise whenever equipment and time allow, then balances the remaining exercises by recovery and coverage. Strength lets users select one or more muscle groups, with all selected by default. Full body and Energy build broad sessions automatically. Cardio has no muscle selector and prefers compatible cardio machines when the selected setup includes machines. Coverage can be limited by duration, equipment, or exercise metadata, and the draft names any omitted selected muscles or unavailable focus. Suggestions remain editable and are not saved until opened and saved in the workout logger. Recovery windows are planning estimates, not a readiness test.

The recovery view uses an interactive SVG atlas with front and back muscle regions colored by recent logged exposure. Select a region to set a temporary manual fatigue estimate for off-app activity; it affects the recommendation but is not saved as workout history and clears when the planner closes. If the map cannot load, the recovery status list remains available.

Last updated: S-20261223

[Sprint changelog](https://github.com/aashgaurav/silverbullet/blob/S-20261223/docs/CHANGELOG.md#s-20261223---draft)
