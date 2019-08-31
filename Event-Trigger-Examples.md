Here are a few examples on configuring event triggers for external plugins

**MCMMO Player Level Up**
```yaml
criteria:
  mcmmo-levelup:
    type: EVENT
    event: com.gmail.nossr50.events.experience.McMMOPlayerLevelUpEvent
    event-player: getPlayer
```
