# pi config

Personal [pi](https://github.com/earendil-works/pi-coding-agent) configuration, tracked in git so it can be reused across machines.

## Quick start (new machine)

```bash
# 1. Clone into the pi config directory
git clone git@github.com:<your-username>/pi-config.git ~/.pi/agent

# 2. Install npm extensions
cd ~/.pi/agent/npm && npm install

# 3. Install pi packages (git + npm)
pi install

# 4. Recreate auth.json with your API key
cat > ~/.pi/agent/auth.json << 'EOF'
{
  "deepseek": {
    "type": "api_key",
    "key": "sk-..."
  }
}
EOF
chmod 600 ~/.pi/agent/auth.json
```

> ⚠️ `auth.json` is **never committed**. Create it manually on each machine.

## What's in this config

| Setting | Value |
|---|---|
| Default provider | `deepseek` |
| Default model | `deepseek-v4-pro` |
| Default thinking | `high` |
| Subagent model | `deepseek-v4-flash` (all built-in agents) |
| Compaction reserve | 848K tokens |
| Retry | Enabled |

**Packages:** `obra/superpowers-skills`, `pi-subagents`, `pi-intercom`

## Changing config

Edit `settings.json` directly or run `pi config set <key> <value>`. Commit and push changes to sync across machines:

```bash
cd ~/.pi/agent
git add settings.json
git commit -m "Update: <what changed>"
git push
```

To pull updates on another machine:

```bash
cd ~/.pi/agent && git pull
```
