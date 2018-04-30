```
AccountRepository repository = new AccountRepository("apiKey");

// Achievements:
ICollection<AccountAchievement> achievements = repository.GetAchievements();
AccountAchievement achievement = repository.GetAchievement(achievementId);

// Bank:
ICollection<BankItem> bankItems = repository.GetBankItems();

// Dungeons:
ICollection<string> dungeons = repository.GetCompletedDailyDungeons();

// Raids:
ICollection<string> raids = repository.GetCompletedRaids();

// Dyes:
ICollection<string> dyes = repository.GetDyes();

// Finishers:
ICollection<Finisher> finishers = repository.GetFinishers();

// Gliders:
ICollection<int> gliders = repository.GetGliders();

// Home
ICollection<Cat> cats = repository.GetHomeCats();
ICollection<string> nodes = repository.GetHomeNodes();

// Carriers:
ICollection<int> carriers = repository.GetMailCarriers();

// Masteries:
ICollection<Mastery> masteries = repository.GetMasteries();
MasteryPoints points = repository.GetMasteryPoints();

// Materials:
ICollection<Material> materials = repository.GetMaterials();

// Miniatures:
ICollection<string> miniatures = repository.GetMiniatures();

// Outfits:
ICollection<string> outfits = repository.GetOutfits();

// Heroes:
ICollection<int> heroes = repository.GetPvPHeroes();

// Recipes:
ICollection<string> recipes = repository.GetRecipes();

// Inventory:
ICollection<SharedInventoryItem> items = repository.GetSharedInventoryItems();

// Skins:
ICollection<string> skins = repository.GetSkins();

// Titles:
ICollection<string> titles = repository.GetTitles();

// Wallet:
ICollection<WalletCurrency> wallet = repository.GetWallet();
```