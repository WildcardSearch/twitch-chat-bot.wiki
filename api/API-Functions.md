This is documentation of the functions provided in the package in `/lib/functions.js`.

# `rnd()`

Generates a random number using passed arguments.

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `e` | Number | End/Highest Number |
| `s` | Number | Start/Lowest Number |
| `p` | Number | Precision |

# `arnd()`

Returns a random element of a passed array.

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `a` | Array | the source array |

# `copyObject()`

Creates a deep copy of most data types stored in an object (no functions, etc.)

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `o` | Object | the source object |

# `readFile()`

Uses `readFileSync` to get the contents of a file.

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `path` | String | the source path |

# `writeFile()`

Uses `writeFileSync` to update the contents of a file.

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `path` | String | the source path |
| `content` | String | the new document content |

# `formatTimeStamp()`

Formats a timestamp (in milliseconds) into correct English descriptions, eg. `"15 hours, twelve minutes, and 32 seconds"`

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `ts` | Number | timestamp (in milliseconds) |
| `options` | Object | options to customize precision and rounding |

### Options

Options allow control over precision and allows skipping denominations.

| **Name** | **Default Value** |
| :--- | :--- |
| `showCenturies` | true |
| `showDecades` | true |
| `showYears` | true |
| `showMonths` | true |
| `showWeeks` | true |
| `showDays` | true |
| `showHours` | true |
| `showMinutes` | true |
| `showSeconds` | true |
| `showMilliseconds` | false |

# `constructShowVar()`

A helper function for `formatTimeStamp` that creates a key name in context.

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `c` | String | the denomination variable String |

# `getSeparator()`

A helper function that provides the correct separator for a String item list (with Oxford comma).

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `current` | Number | current index) |
| `total` | Number | total indexes |

# `checkSub()`

A helper function to prevent `tmi.js` from lying to us about whether our bot has a sub, or not.

## Arguments

| **Name** | **Type** | **Description** |
| :--- | :--- | :--- |
| `userstate` | Object | tmi.js chat event info |
