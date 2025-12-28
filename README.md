# PS1 Clippy Flows

This repository contains the help flows for [PS1 Clippy](https://github.com/pumpingstationone/ps1_clippy), the Pumping Station One Discord help bot.

**You don't need to be a developer to edit these files.** If you can edit a text document, you can update the bot's help content.

---

## What Are Flows?

Flows are "choose your own adventure" style help guides. When a member uses `/clippy` or `/lockedout` in Discord, the bot walks them through a series of questions and answers using buttons.

Each flow is defined in a simple text file (YAML format) that looks like this:

```
User sees: "What's your situation?"
    ├── Button: "I've paid my dues" → goes to next question
    ├── Button: "I forgot my keyfob" → shows emergency access info
    └── Button: "None of these fit" → creates a help post
```

The files in this repo control what the bot says and what buttons appear.

---

## Current Flows

| File | Purpose |
|------|---------|
| `flows/_menu.yaml` | Main help menu (shown when someone uses `/clippy`) |
| `flows/lockedout.yaml` | Lockout troubleshooting (shown for `/lockedout`) |

---

## How to Edit Flows

### If You Have Write Access (Collaborators)

1. Go to the file you want to edit (e.g., [flows/lockedout.yaml](flows/lockedout.yaml))
2. Click the **pencil icon** (✏️) in the top right of the file
3. Make your changes
4. Scroll down and click **"Commit changes"**
5. Add a brief description of what you changed
6. Click **"Commit changes"** again

Your changes are now saved. To make them live in the bot, ask someone with Discord admin access to run `/clippy-admin reload` in Discord.

### If You Don't Have Write Access

1. Go to the file you want to edit
2. Click the **pencil icon** (✏️)
3. GitHub will prompt you to "Fork this repository" — click the button
4. Make your changes in your fork
5. Click **"Commit changes"**
6. GitHub will ask if you want to create a Pull Request — click **"Create pull request"**
7. A maintainer will review and merge your changes

---

## Understanding the File Format (YAML Basics)

The flow files use YAML, a simple text format. Here are the key things to know:

### Indentation Matters!

YAML uses spaces (not tabs) to show structure. **This is the #1 source of errors.**

```yaml
# ✅ CORRECT - consistent 2-space indentation
nodes:
  start:
    message: |
      Hello!
    buttons:
      - label: "Click me"
        next: another_node

# ❌ WRONG - inconsistent indentation breaks everything
nodes:
start:          # missing indentation
    message: |
      Hello!
  buttons:      # wrong indentation level
```

**Tip:** Use 2 spaces for each level of indentation. Never use tabs.

### Multi-line Messages

Use `|` to write messages that span multiple lines:

```yaml
message: |
  This is the first line.

  This is another paragraph.

  You can use **bold** and *italic* too!
```

### Buttons

Each button needs a `label` (what the user sees) and `next` (where it goes):

```yaml
buttons:
  - label: "Yes"
    next: yes_node
  - label: "No"
    next: no_node
  - label: "I need help"
    next: escalate
    style: danger    # makes the button red
```

Button styles: `primary` (blue), `secondary` (gray), `success` (green), `danger` (red)

---

## Flow File Structure

Here's a minimal flow file explained:

```yaml
metadata:
  name: myflow              # Unique identifier for this flow
  description: A help flow  # What this flow is for
  version: "1.0"            # Version number (for tracking changes)

nodes:
  start:                    # Every flow must have a 'start' node
    message: |
      Welcome! How can I help?
    buttons:
      - label: "Option A"
        next: option_a
      - label: "Option B"
        next: option_b

  option_a:
    message: |
      Here's info about Option A.
    buttons:
      - label: "Thanks!"
        next: end

  option_b:
    message: |
      Here's info about Option B.
    buttons:
      - label: "Thanks!"
        next: end

  end:
    message: |
      Glad I could help!
    action: end             # This ends the conversation
```

### Special Actions

| Action | What it does |
|--------|--------------|
| `end` | Ends the conversation |
| `escalate` | Marks the session as needing human help (for logging) |
| `create_forum_post` | Creates a post in #help-me for human follow-up |

### Jumping Between Flows

To send someone to a different flow, use `flow:flowname`:

```yaml
buttons:
  - label: "I'm actually locked out"
    next: flow:lockedout    # Jumps to lockedout.yaml
```

### Adding Rich Embeds

Embeds are colored boxes with titles and links:

```yaml
nodes:
  my_node:
    message: |
      Check out this info:
    embed:
      title: "Helpful Resource"
      url: "https://wiki.pumpingstationone.org"
      description: |
        This is the embed content.

        It supports **markdown** too!
      color: 0x00ff00       # Green (hex color code)
```

---

## Testing Your Changes

Before your changes go live, you can test them:

1. Make your edits (on a branch or in your fork)
2. Ask someone with bot admin access to run:
   ```
   /clippy-admin reload yourname/ps1_clippy-flows your-branch
   ```
3. Test the flow by running `/clippy` or `/lockedout` in Discord
4. If something's wrong, fix it and reload again
5. Once it works, merge to main and run `/clippy-admin reload`

---

## Common Mistakes

| Problem | Solution |
|---------|----------|
| Bot won't load the flow | Check your indentation — use spaces, not tabs |
| Button doesn't appear | Make sure `label` and `next` are indented under the `-` |
| Message looks wrong | Check that you have `|` after `message:` for multi-line text |
| Link doesn't work | Make sure URLs are in quotes: `url: "https://..."` |

### YAML Validators

If you're getting errors, paste your file into a YAML validator to find the problem:
- [YAML Lint](http://www.yamllint.com/)
- [YAML Validator](https://jsonformatter.org/yaml-validator)

---

## Tips for Good Flows

1. **Keep messages short** — Many users are on mobile
2. **Limit buttons to 4-5** — Too many choices overwhelms people
3. **Always offer an escape hatch** — Include "None of these fit" or "I need human help"
4. **Use embeds for links** — They're more visible than inline links
5. **Be friendly but concise** — Match PS1's casual, helpful tone

---

## Glossary

| Term | Meaning |
|------|---------|
| **Flow** | A complete help guide (one YAML file) |
| **Node** | A single step in the flow (message + buttons) |
| **Escalate** | Send the user to get human help in #help-me |
| **YAML** | The text format used for flow files (rhymes with "camel") |

---

## Getting Help

- **Questions about editing flows?** Ask in #help-me on Discord
- **Found a bug in the bot itself?** Open an issue on [ps1_clippy](https://github.com/pumpingstationone/ps1_clippy)
- **Want write access?** Ask a PS1 board member or Discord admin

---

## License

MIT License — See [ps1_clippy](https://github.com/pumpingstationone/ps1_clippy) for details.
