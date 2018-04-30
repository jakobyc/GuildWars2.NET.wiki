```
CharacterRepository repository = new CharacterRepository(apiKey);

// Backstory:
Backstory backstory = repository.GetBackstory("characterName");

// Core Information:
Core coreInfo = repository.GetCoreInformation("characterName");

// Crafting Disciplines:
CraftingInfo craftingInfo = repository.GetCraftingInformation("characterName");

// Equipment:
Equipment equipment = repository.GetEquipment("characterName");

// Hero Points:
ICollection<string> heroPoints = repository.GetHeroPoints("characterName");

// Inventory:
Inventory inventory = repository.GetInventory("characterName");

// Skills:
ICollection<Skill> pveSkills = repository.GetSkills("characterName", SkillType.PvE);
ICollection<Skill> pvpSkills = repository.GetSkills("characterName", SkillType.PvP);
ICollection<Skill> wvwSkills = repository.GetSkills("characterName", SkillType.WvW);
```