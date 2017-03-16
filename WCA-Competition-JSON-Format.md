## Note: We have some experimental extensions to this JSON documented [here](https://docs.google.com/document/d/1jiGjmBoG_-5uZOF3RicMKZmZEI7rcPaQ6ax5z785vVs/edit) which we are affectionately calling "big json". Please reach out to the WCA Software Team if you have any questions about this.

The aggregate Competition object:
```
{
  "formatVersion":"WCA Competition 0.3",
  "competitionId":"ExampleCompetition2013",
  "persons":[personObj1, personObj2, personObj3, ...],
  "events":[eventObj1, eventObj2, eventObj3, ...],
  "scrambleProgram":"TNoodle-WCA-0.8.2",
  "resultsProgram":"WCA Workbook Assistant v2.0"
}
```

Where each Person object is structured as:
```
{
  "id":1,                  // Any unique ID
  "name":"Example Person",
 *"wcaId":"2013PERS01",    // recommended but not required
  "countryId":"US",        // Country codes must follow ISO 3166-1-alpha-2 codes
  "gender":"m|f|o",        // o is for other
  "dob":"YYYY-MM-DD"       // ISO 8601 Date
}
```

Where each Event object is structured as:
```
{
  "eventId":"XX",          // recommended to be a WCA event code; unofficial codes won't be uploaded
  "rounds":[roundObj1, roundObj2, roundObj3, ...]
}
```

Where each Round object is structured as:
```
{
  "roundId":"X",           // recommended to be a WCA round code; unofficial codes won't be uploaded
  "formatId":"X",          // recommended to be a WCA format code; unofficial codes won't be uploaded
  "results":[resultObj1, resultObj2, resultObj3, ...],
  "groups":[groupObj1, groupObj2, groupObj3, ...]
}
```

Where each Result object is structured as:
```
{
  "personId":1,            // must have a corresponding person object
 *"position":1,            // recommended but not required, since we can calculate it
  "results":[1,2,3,...],   // array of numeric values; structure depends on formatId
 *"best":1,                // recommended but not required, since we can calculate it
 *"average":2              // recommended but not required, since we can calculate it
}
```

Where each Group object is structured as:
```
{
  "group":"A",        // should be the group of the corresponding sheet object in the TNoodle JSON
  "scrambles":[scramble1, scramble2, scramble3, ...],        // should be the scrambles of the corresponding sheet object in the TNoodle JSON
  "extraScrambles":[scramble1, scramble2, scramble3, ...]        // should be the extraScrambles of the corresponding sheet object in the TNoodle JSON
}
```
 
Additionally, the concatenation of all fields except "id" in the persons object must be unique.  
Items with asterisks (*) are not required.