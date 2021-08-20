The holidays are stored in a *year file*. The files contain all the holidays from 1 school year.

The year files are stored in `assets/data` and are named after the first year and the second year, without any dashes (e.g. `20202021.json`).

# Contents
The file itself is a JSON file with an array (example below). This array contains object with the following properties:
* `type`: String, the internal name for this holiday (see below for a full list)
* `start`: String, the start date of this holiday in the format `YYYY-MM-DD`
* `end`: String, the end date of this holiday in the format `YYYY-MM-DD`

## Holiday types
Holiday types are defined by a string with the internal name of the holiday. This is in full capital letters and the spaces are replaced with an underscore.
The holiday types:
* `AUTUM_BREAK`
* `CHRISTMAS_BREAK`
* `SPRING_BREAK`
* `EASTER`
* `MAY_BREAK`
* `ASCENSION_DAY`
* `PENTECOST`
* `SUMMER_BREAK`

These holidays will cover most of the years.

# Examples
Here we've provided examples for the year file contents.

## Holiday object
This is an example of a holiday object (as described by the 'Contents' section)
```json
{
    "type": "AUTUM_BREAK",
    "start": "2020-10-10",
    "end": "2020-10-18"
}
```

## Full example
This is the data for the school year 2020-2021. You can use this as a template and only edit the dates.
```json
[
    {
        "type": "AUTUM_BREAK",
        "start": "2020-10-10",
        "end": "2020-10-18"
    },
    {
        "type": "CHRISTMAS_BREAK",
        "start": "2020-12-19",
        "end": "2021-01-03"
    },
    {
        "type": "SPRING_BREAK",
        "start": "2021-02-20",
        "end": "2021-02-28"
    },
    {
        "type": "EASTER",
        "start": "2021-04-03",
        "end": "2021-04-05"
    },
    {
        "type": "MAY_BREAK",
        "start": "2021-04-13",
        "end": "2021-05-9"
    },
    {
        "type": "ASCENSION_DAY",
        "start": "2021-05-13",
        "end": "2021-05-16"
    },
    {
        "type": "PENTECOST",
        "start": "2021-05-22",
        "end": "2021-05-24"
    },
    {
        "type": "SUMMER_BREAK",
        "start": "2021-07-10",
        "end": "2021-08-22"
    }
]
```