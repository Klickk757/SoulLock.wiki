# ⚙️ Configuration

When first run, SoulLock creates a configuration file at:

plugins/Soullock/config.yml


This file controls lore text, messages, colors, and spam throttling.

---

## 📄 Default `config.yml`

```yaml
# Time (in milliseconds) to prevent repeating denial/info messages
throttle_ms: 2500

# Lore line format for Soul Bound items
# {owner} will be replaced with the player’s display name
lore_format: "&d&lSoul Bound&r&7 to &f&l{owner}"

# Messages (supports & color codes and placeholders)
messages:
  no_permission: "&cNo permission."
  player_only: "&cOnly players can use this."
  hold_first: "&cHold the item first."
  hold_to_bind: "&cHold the item you want to bind."
  player_not_found: "&cPlayer not found: &f{target}"

  pickup_deny: "&7This item is &d&lSoul Bound&r&7 to &f&l{owner}&7. &c&lYou can’t pick it up."
  chest_take_deny: "&7That item is &d&lSoul Bound&r&7 to &f&l{owner}&7. &c&lYou can’t take it."
  use_deny: "&7You’re not the owner of this &d&lSoul Bound&r&7 item."
  attack_deny: "&7You’re not the owner of this &d&lSoul Bound&r&7 item."
  drop_info: "&7Dropped your &d&lSoul Bound&r&7 item. Only you can pick it back up."

  info_not_bound: "&eThis item is not Soul Bound."
  info_owner: "&7Owner: &f&l{owner}&7 (&8{uuid}&7)"

  clear_success: "&aSoul bind cleared."
  bound_self: "&aBound item to &f&l{owner}&a."
  bound_other_notice: "&aThe item in your hand was Soul Bound to &f&l{owner}&a by {actor}."

  bypass_enabled: "&eSoul Bound bypass &a&lenabled&e."
  bypass_disabled: "&eSoul Bound bypass &c&ldisabled&e."

help:
  header: "&d&lSoul Bound Help"
  entries:
    help: "&7 • &f/soullock help &7— show this menu"
    self: "&7 • &f/soullock &7(or &f/soullock self&7) — bind the held item to yourself"
    other: "&7 • &f/soullock <player> &7— bind held item to another player"
    info: "&7 • &f/soullock info &7— show owner of held item"
    clear: "&7 • &f/soullock clear &7— remove binding"
    bypass: "&7 • &f/soullock bypass &7— toggle staff bypass"
    reload: "&7 • &f/soullock reload &7— reload config"

🔑 Placeholders

{owner} → The player’s display name (e.g., “Klickk757”)

{uuid} → The unique ID of the owner (used for binding)

{actor} → The name of the person who applied the bind

🔄 Reloading Config

After making changes, reload the plugin in-game:
/soullock reload

