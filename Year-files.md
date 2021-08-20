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
    "start": "10-10-2020",
    "end": "18-10-2020"
}
```

## Full example
This is the data for the school year 2020-2021. You can use this as a template and only edit the dates.
```json
[
    {
        "type": "AUTUM_BREAK",
        "start": "10-10-2020",
        "end": "18-10-2020"
    },
    {
        "type": "CHRISTMAS_BREAK",
        "start": "19-12-2020",
        "end": "03-01-2021"
    },
    {
        "type": "SPRING_BREAK",
        "start": "20-02-2021",
        "end": "28-02-2021"
    },
    {
        "type": "EASTER",
        "start": "03-04-2021",
        "end": "05-04-2021"
    },
    {
        "type": "MAY_BREAK",
        "start": "13-04-2021",
        "end": "09-05-2021"
    },
    {
        "type": "ASCENSION_DAY",
        "start": "13-05-2021",
        "end": "16-05-2021"
    },
    {
        "type": "PENTECOST",
        "start": "22-05-2021",
        "end": "24-05-2021"
    },
    {
        "type": "SUMMER_BREAK",
        "start": "10-07-2021",
        "end": "22-08-2021"
    }
]
```