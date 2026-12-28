# photo-spots

Free places to photograph, read by the Photo Ideas iPhone widget. The widget loads `spots.json` and shows the places within 25 miles.

A change shows up on the widget's next refresh, about hourly. If the file has a typo that breaks the JSON, the widget keeps the last list it loaded.

## Add a city

Add a block to `cities`:

```json
{"city": "Bloomington", "spots": [
  {"name": "Sample Gates/The Gates", "find": "Sample Gates, Bloomington, IN", "lat": 39.1669, "lon": -86.5264,
   "ideas": ["A gsb|Limestone gates, low sun|From across Indiana Avenue"]}
]}
```

- `name`: the real name. If it is over about 18 letters, add a shorter one that locals would still recognize after `/`
- `find`: search text for Apple Maps, with the state
- `lat`, `lon`: decimal degrees
- `day`: `1` if it closes at dusk
- `from`, `to`: opening hours, 24-hour clock
- `wk`: on weekdays, only show it after this hour
- `shut`: closed days, such as `"Sat Sun"`
- `pins`: exact spots for single ideas, by title: `{"Kid on a swing": [39.87077, -86.13143]}`. Add `, 1` after the numbers if the spot is approximate. Without a pin, Maps opens the place itself

## Write an idea

`types light|title|tip|months`

- **Types**, main one first: `P` portraits, `L` landscapes, `S` street, `C` city, `A` architecture, `U` close-ups, `W` woods
- **Light:** `g` golden, `b` blue hour, `s` sun, `h` midday sun, `o` overcast, `f` fog, `r` rain, `n` snow
- **Title:** 28 letters at most
- **Tip:** 40 letters at most
- **Months:** optional, such as `5-9` or `10-4`

## What belongs here

- 30 to 40 places per city, popular ones and hidden gems mixed
- A specific subject to photograph, never a pose
- Free: no entry fee, paid parking, tour or permit
- Name, map position and hours checked for each place

## Credits

Some pins come from OpenStreetMap, © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright).
