# Profile and body progress

This guide describes Profile settings, exercise strength history, and body-measurement history. Personal records and body data are available only to the signed-in account.

## Independent unit preferences

Profile settings provide three separate preferences:

- **Weight:** kilograms or pounds.
- **Distance:** kilometers or miles.
- **Body measurements:** centimeters or inches. Height uses this preference.

Changing one category does not change the other two or rewrite saved history. The app stores weight, distance, and body measurements in canonical kg, km, and cm values, then converts them for display and input. The Navy body-fat estimate receives centimeter inputs regardless of the selected display units.

The web Profile shows the preferences as aligned dropdowns. Web and mobile support the same independent choices.

## Password management

Signed-in users can set or change their password in the web Profile through the configured Clerk account flow. Password values are not sent to the SilverBullet profile API.

When changing an existing password, the current-password field may be left blank. Clerk then handles the account's configured verification requirements. The form shows Clerk's password-specific guidance when available, without guessing the configured rules or echoing a submitted password from an error. Password management is not available in the separate mobile Profile.

## Exercise strength progress

The web Profile's Exercise progress card lists strength exercises the signed-in user has performed with completed, weighted sets. Select an exercise to see its best completed set weight from each workout in date order. A gold trophy marks the all-time best.

The chart uses actual workout history, includes older records beyond the default workout-list page, and does not include cardio, yoga, timed, unperformed, or other non-strength exercises. It is separate from the Body page's measurement graph.

## Body measurement history

The Body Logbook shows the five newest measurements. If more than five entries exist, “View More” opens the history dialog at the first page. It shows 10 entries by default and offers 25- and 50-entry page sizes, with controls for older and newer pages. Users can edit or delete entries from the preview and history. This dialog is on the web app; the mobile Body tab keeps its existing history behavior.

The body-measurement form and graph use the supported body areas. Retired left/right arm measurement fields are no longer exposed. Body-composition calculations use the selected weight and body-measurement preferences independently; the Navy tape formula normalizes lengths to centimeters.

## Body progress comparison

The entire-body comparison shows anterior and posterior anatomy views. Areas with supported tape measurements are highlighted by relative change between the selected baseline and latest log; other areas provide anatomical context. The map uses the profile's male or female silhouette. These measurements are circumference proxies and do not directly measure muscle mass.

## Date of birth and displayed age

Profile age is calculated from the date of birth. If no date of birth is available, web and mobile show a neutral prompt to add one rather than an age stored in an older profile field.

## Private progress photos

Users can add progress photos from the Body page with a date/time and optional place and comments. Photos are private to the account owner; administrators cannot list, view, or retrieve progress photos or their metadata.

Last updated: S-20261223

[Sprint changelog](https://github.com/aashgaurav/silverbullet/blob/S-20261223/docs/CHANGELOG.md#s-20261223---draft)
