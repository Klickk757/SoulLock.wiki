# 🛠️ Troubleshooting

---

## ❌ The plugin doesn’t load
- Make sure your server is running **Paper 1.21.4** or a compatible fork.
- Check that you are using **Java 21**.
- Ensure the JAR is placed in the `plugins/` folder, not inside another folder.

---

## ❌ Commands don’t work
- Verify the player has the correct **permission node** (see [Commands & Permissions](Commands-&-Permissions)).
- Without the node, the command will show "No permission."

---

## ❌ Players can still pick up Soul Bound items
- Check if staff bypass is enabled with `/soullock bypass`.
- Verify your config messages (e.g., `pickup_deny`) are still present.
- If the config is heavily modified, try regenerating it by deleting `config.yml` and restarting the server.

---

## ❌ Messages spam the chat
- The `throttle_ms` setting in `config.yml` controls how often denial messages can appear.
- Increase the number (e.g., from `2500` to `5000`) to reduce message frequency.

---

## ❌ I edited `config.yml` but changes didn’t apply
- Run `/soullock reload` (requires `soullock.reload`).
- If errors persist, check your console for YAML formatting issues (extra spaces, missing quotes).

---

## ❌ Soul Bound lore is not showing
- Check the `lore_format` value in `config.yml`.
- Use `&` color codes correctly (e.g., `&d&lSoul Bound`).
- Make sure you rebind an item after changing lore, since old items keep their original text.

---

## ❌ How do I reset the config?
- Stop the server.
- Delete `plugins/Soullock/config.yml`.
- Restart the server to regenerate a fresh default config.
