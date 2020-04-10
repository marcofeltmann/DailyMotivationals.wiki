# Data Types🥇

## Required Data Type: `Motivational`

### IS

- some kind of data structure

### HAS

- *some* describing text message (*REQUIRED*)
- **none *or* one** of the following media data types: (*OPTIONAL*)
    - audio {.ogg}
    - video {.mpeg|.mov}
    - image {.png|.jpeg}

## Required Data Type: `Day`

We'll access the device-dependent representation of "date and time" like those listed in the table below.

| Language | Data Type |
|:--|--:|
| [Objective-C](https://en.wikipedia.org/wiki/Objective-C) | `NSDate` |
| [Kotlin](https://kotlinlang.org) | `java.time.LocalDateTime` |
| [Swift](https://swift.org) | `Foundation.Date` |
| [Go](https://golang.org) | `time.Time` |
| [Java](https://www.java.com/) | `java.time.LocalDateTime` |

### Discussion

When we talk about date and time, we're also implicitly talking about calendars and time zones.
Since some implementations automagically convert the date and time into the format that corresponds to the user's settings there may be transitions into the past or the future if the date is not normalized accordingly.
