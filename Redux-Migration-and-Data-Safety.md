## Why we need Redux
Initially, the app read and wrote data directly through the `useLocal` hook and AsyncStorage. That worked, but it also meant that screens loaded their own copies of the same data and passes a lot of state through props. It was easy for two screens to disagree about the latest value, and a Redux dispatch alone would not prove that a change had actually reached the device storage. The `redux` branch makes Redux the source of truth while the app is running. We kept AsyncStorage as the source of truth between app launches. The most important requirement was simple: existing users must not lose their paths, reading progress, dates, scroll position, or settings when they update the app.

## The approach we used
We split state into three Redux slices:
- `paths`: paths, reading dates, progress, completion, and scroll positions.
- `settings`: font size, Larivaar, paragraph mode, Vishraam options, ang format, and analytics consent
- `network`: the current online/offline state

Not everything belongs in Redux. Temporary Path screen state, such as which verse is currently selected or whether the save message is visible, stays local to the screen and is shared with verse components through `PathSelectionContext` only.

We deliberately decided **not** to add `redux-persist`. The released apps already use known AsyncStorage keys, and changing the storage format at the same time as the state-management layer would make the rollout and rollback much riskier.

## How we are stroing data

The Redux build continues to read and write the same production keys:
| AsyncStorage key | What it contains |
| --- | --- |
| `pathDetails` | Paths and saved reading progress |
| `pathDateDetails` | Reading dates and scroll positions |
| `fontSize` | Font size selection |
| `larivaar` | Larivaar toggle |
| `paragraphMode` | Paragraph mode toggle |
| `vishraam` | Vishraam toggle |
| `vishraamsSource` | Selected Vishraam source |
| `angsFormat` | Punjabi or English ang numbering |
| `consent` | Analytics consent |

Boolean values are still stored as the raw strings `"true"` and `"false"`. Object and array values are still JSON. This is important because an older app version must be able to read changes made by the Redux version if we need to roll back a release. The only new storage key is `reduxWriteJournal_v1`. Older builds ignore it.

## App flow
The app no longer renders the normal navigation stack before saved data is ready.

The startup sequence is:
1. Check whether a previous write was interrupted.
2. Recover that write when it is safe to do so.
3. Read all legacy AsyncStorage keys.
4. Parse and validate the saved values.
5. Put the validated data into Redux.
6. Start the persistence coordinator.
7. Render the normal app.

## Legacy data and quarantine

We found two production storage families:
- the older 6-key shape
- the newer 9-key shape

Both use nested `saveData`, but the older shape does not contain paragraph mode or Vishraam settings. Device-captured fixtures from the released Android versions are included in the test suite for both shapes.
Path data is treated more carefully than the setting data.