## Configuration
When adding a new defeat scenario, you'll need to supply an `AbsoluteDefeat.AuthorConfig.json` file. This file is what allows Absolute Defeat Framework to register your defeat scenario in the game. A [Sample Config](https://github.com/tripulah/BG3Sample/blob/main/Sample/Mods/Sample/ScriptExtender/AbsoluteDefeat.AuthorConfig.json) can be found in the Sample Project repo.

Your file will look something like this:
```json
{
    "FileVersion": 1,
    "ModGuid": "Your Mod UUID",
    "Scenarios": [
        {
            "NameHandle": "String: The translation handle used for localization.",
            "Id": "String: Name_UUID of this specific defeat scenario.",
            "TimeOut": "(Optional) Number: Time in seconds that the defeat scenario lasts for, afterwards it will be automatically ended. By default it is 360 seconds.
            "Weight": "Integer: How likely this scenario will play compared to others",
            "Situational": "Bool: Exlcudes the scenario from the random selection pool."
        }
    ]
}
```
Example:
```json
{
    "FileVersion": 1,
    "ModGuid": "84a166e9-6a68-43a4-82f5-565ec14c349d",
    "Scenarios": [
        {
            "NameHandle": "hb1d6933bga7deg41ddg918ag01b9a6ad8e44",
            "Id": "TieAndRansack_5d50854a-3d0a-42b2-926b-f9359416977c",
            "Weight": 25,
            "Situational": false
        }
    ]
}
```