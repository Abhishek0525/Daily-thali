# Daily-thali

A calorie and protein tracker built around Indian home food. It logs meals in rotis, katoris and grams, suggests the next meal from what is left that day, tracks habits, and adjusts targets from the weight trend.

The whole app is `index.html`, with no build step.

## Running it

It is made to run as a Claude artifact, which provides the `db` storage it saves to. Opened anywhere else, including directly in a browser or on GitHub Pages, it works but shows a warning and keeps nothing after you close it.

No personal data is in this repository. Logs and targets live in the artifact's private storage.

## Where things are in `index.html`

- `F`: foods and their macros per unit
- `M`: meals, with the portions that suggestions may scale
- `advise`: next-meal suggestions
- `calc`: targets from BMR, activity and deficit
- `coach`: the two-week weight-trend rule

Food values are standard estimates, and the app is not medical advice.
