# ⚔️ Commands & Permissions

Every SoulLock command requires an explicit permission node.  
By default, **no commands are available until you assign nodes** with a permission plugin such as LuckPerms.
*Note: OPs and Console can always use all commands automatically.*

---

## Commands

- `/soullock help`  
  📖 Shows the help menu.  
  **Node:** `soullock.help`

- `/soullock` or `/soullock self`  
  🔒 Binds the held item to yourself.  
  **Node:** `soullock.bind.self`

- `/soullock <player>`  
  🎁 Binds the held item to another online player.  
  **Node:** `soullock.bind.other`

- `/soullock info`  
  🔍 Shows who owns the held item.  
  **Node:** `soullock.info`

- `/soullock clear`  
  🧹 Removes Soul Bound from the held item.  
  **Node:** `soullock.clear`

- `/soullock bypass`  
  🛡️ Toggles staff bypass mode (ignores protections).  
  **Node:** `soullock.bypass`

- `/soullock reload`  
  ♻️ Reloads the plugin configuration.  
  **Node:** `soullock.reload`

---

## Permission Summary

| Node                  | Grants Access To              |
|-----------------------|-------------------------------|
| `soullock.help`       | Show help menu                |
| `soullock.bind.self`  | Bind item to yourself         |
| `soullock.bind.other` | Bind item to another player   |
| `soullock.info`       | Show owner of item            |
| `soullock.clear`      | Remove Soul Bound             |
| `soullock.bypass`     | Toggle bypass mode            |
| `soullock.reload`     | Reload plugin config          |
