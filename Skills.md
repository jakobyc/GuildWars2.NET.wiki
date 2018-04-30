```
SkillRepository repository = new SkillRepository(apiKey);

ICollection<Skill> skill = repository.GetSkills(apiKey, "skillId", "skillId", "skillId", ...);
```