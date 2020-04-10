# Motivational Of The Day 🥇
## Use Case

### Preconditions

1. Requires data representing a `Motivational`
2. Requires data representing a `Day`

> See [Data Types](../common/Datatypes.md) for detailled data type information

### Successful Scenarios

#### First Access On Day One

*When* User starts up the App
*then* App provides a `Motivational` on the main screen

#### Second Access On Day One

*When* User starts up the App
*then* App provides **same** `Motivational` on the main screen

#### First Access On Day Two

*When* User starts up the App
*then* App provides **different** `Motivational` on the main screen than on "Day One"

#### Second Access On Day Two

*When* User starts up the app
*then* App provides **same** `Motivational` on the main screen as it did on "First Access On Day Two"

#### First Access On Day Seven

*Given* App does contain less `Motivational` data (6) then the number of days the app was started (7)
*When* user starts up the App
*then* App provides **any** `Motivational` on the main screen
*and* it is **fine** if that `Motivatonal` is **same** as on the day before

#### Third Access On Day Two

*Given* the user changes the device date to "Day Two"
*When* user starts up the App
*then* App provies **any** `Motivational` on the main screen
*and* it is **fine** if that `Motivational` **differs** from the one presented at "Second Access On Day Two"

#### Waiting for the `Motivational` to change

*Given* the user watches the clock to midnight
*When* the user starts up the App a few seconds after midnight
*then* App provides **different** `Motivational` than the few seconds before.

> ⚠️ This implies we rely on the local time zone, which *will* lead to some fancy timezone issues if not handled correctly ⚠️

### Unsuccessful Scenario

*Given* App does not contain any `Motivational` data…
*When* user starts up the App
*then* main screen reports missing `Motivational` data

*Given* App does not provide a `Day`
*then* the device has some serious issues the App **is unable to fix**
*so* we consider this an **impossible** case.
