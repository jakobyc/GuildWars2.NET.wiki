```
// Optional API key:
string apiKey = "optional";
GW2Client client = new GW2Client(apiKey);

// Examples of using the client:
var titles = client.Account.GetTitles();
var recipes = client.Account.GetRecipes();
var bankItems = client.Account.GetBankItems();

var inventory = client.Characters.GetInventory("characterName");
var equipment = client.Characters.GetEquipment("characterName");

var guild = client.Guilds.GetGuild("guildId");

var continents = client.PvE.GetAllContinents();
var dungeons = client.PvE.GetDungeons();
```


