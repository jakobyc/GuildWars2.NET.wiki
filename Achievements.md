```
AchievementRepository repository = new AchievementRepository("apiKey");

// Achievements:
ICollection<Achievement> achievements = repository.GetAchievements("id", "id", "id", ...);

// Categories:
ICollection<Category> categories = repository.GetCategories();
```