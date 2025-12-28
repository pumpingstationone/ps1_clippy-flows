# PS1 Clippy Flows

YAML-based flow definitions for [PS1 Clippy](https://github.com/pumpingstationone/ps1_clippy), the Pumping Station One Discord help bot.

## Structure

```
flows/
├── _menu.yaml      # Main help menu (entry point)
└── lockedout.yaml  # Lockout troubleshooting flow
```

## Editing Flows

1. Fork this repository
2. Edit the YAML files in `flows/`
3. Test your changes using `/clippy-admin reload yourname/ps1_clippy-flows branch-name`
4. Open a PR when satisfied

## Flow File Format

See the [ps1_clippy README](https://github.com/pumpingstationone/ps1_clippy#creating-and-editing-flows) for full documentation on flow file structure.

### Quick Reference

```yaml
metadata:
  name: myflow
  description: Description of the flow
  version: "1.0"
  trigger_command: /mycommand     # Optional
  trigger_dm_keywords:            # Optional
    - keyword

nodes:
  start:                          # Required entry point
    message: |
      Your message here
    buttons:
      - label: "Button text"
        next: node_name
```

## License

MIT License - See [ps1_clippy](https://github.com/pumpingstationone/ps1_clippy) for details.
