# Installation
Easy Torn API be easily installed via Nuget, NPM or Dotnet CLI.

```
dotnet add package EasyTornAPI --version 0.0.5
```

# Code examples
Consuming [Torn API](https://api.torn.com/) using Easy Torn API is very easy, let’s take a very simple example, getting the api key owner details.

```csharp
var apiKey = "<TORNAPIKEYHERE>";
var tornUserAPI = new TornAPI.User(apiKey);
var userProfile = await townUserAPI.Profile();
```

Although the code is self explanatory, we will go over it, one line at a time:

* First, we declare and fill out the apiKey variable, make sure to replace “<TORNAPIKEYHERE>” with your ApiKey. When taking this to a production environment, pass the ApiKey of the user you wish to load data for.
* Next, we initialise the Torn API on the User section, passing the ApIkey to the newly created object, any method executed within this object, will automatically pass the provided ApiKey. The ApiKey for this object cannot be replaced.
* Lastly, we execute the call to the Torn API, and retrieving the User Profile details.


### Sample Response from TornAPI

Data has been obfuscated for privacy reasons,. Although some values are realistic, others may be completely wrong.

```json
{
        "rank": "Champion Trader",
        "level": 100,
        "honor": 10,
        "gender": "Male",
        "property": "Private Island",
        "signup": "2024-05-26 08:00:00",
        "awards": 123,
        "friends": 10,
        "enemies": 1,
        "forum_posts": 128,
        "karma": 1234,
        "age": 1,
        "role": "Civilian",
        "donator": 1,
        "player_id": 1234567,
        "name": "Example",
        "property_id": 1234567,
        "revivable": 0,
        "profile_image": "https://profileimages.torn.com/a00000aa-a000-0000-0000000.png",
        "life": {
                "current": 9000,
                "maximum": 9000,
                "increment": 456,
                "interval": 300,
                "ticktime": 250,
                "fulltime": 0,
        },
        "status": {
                "description": "Okay",
                "details": "",
                "state": "Okay",
                "color": "green",
                "until": 0,
        },
        "job": {
                "job": "Director",
                "position": "Director",
                "company_id": 123456,
                "company_name": "Example Company",
                "company_type": 1,
        },
        "faction": {
                "position": "Leader",
                "faction_id": 1234,
                "days_in_faction": 123,
                "faction_name": "Example Faction",
                "faction_tag": "EF",
        },
        "married": {
                "spouse_id": 1234568,
                "spouse_name": "Example Spouse",
                "duration": 123,
        },
        "basicicons": {
                "icon6": "Male",
                "icon4": "Subscriber",
                "icon8": "Married - To Example Spouse",
                "icon73": "Company - Director of Example Company (Hair Salon)",
                "icon74": "Faction - Leader of Example Faction",
                "icon35": "Bazaar - This person has items in their bazaar for sale",
        },
        "states": {
                "hospital_timestamp": 0,
                "jail_timestamp": 0,
        },
        "last_action": {
                "status": "Idle",
                "timestamp": 1234567890,
                "relative": "2 minutes ago",
        },
        "competition": {
                "name": "Rock, Paper, Scissors",
                "status": "rock",
        },
}
```
Mapped to Models.Torn.Profile






































































































