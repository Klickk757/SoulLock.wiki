# ⚙️ Configuration

The plugin generates a `config.yml` file inside `plugins/Soullock/` on first run.  
This file lets you customize lore text, denial messages, colors, and cooldowns.

---

## Example config.yml
```yaml
throttle_ms: 2500

lore_format: "&d&lSoul Bound&r&7 to &f&l{owner}"

messages:
  no_permission: "&cNo permission."
  pickup_deny: "&7This item is Soul Bound to {owner}. &cYou cannot pick it up."
  chest_take_deny: "&7That item is Soul Bound to {owner}. &cYou cannot take it."
  use_deny: "&cYou are not the owner of this item."
  attack_deny: "&cYou cannot attack with a Soul Bound item you don't own."
  drop_info: "&7You dropped your Soul Bound item. Only you can pick it up again."

help:
  header: "&d&lSoul Bound Help"
  entries:
    help: "&7 • /soullock help — show this menu"
    self: "&7 • /soullock — bind item to yourself"
    other: "&7 • /soullock <player> — bind item to another player"
    info: "&7 • /soullock info — show item owner"
    clear: "&7 • /soullock clear — remove Soul Bound"
    bypass: "&7 • /soullock bypass — toggle staff bypass"
    reload: "&7 • /soullock reload — reload config"
