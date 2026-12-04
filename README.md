# Gent for Kiro Crew

This repository holds the Kiro Crew app manifest for [Gent](https://github.com/[YOUR GITHUB NAME]/gent), a butler for your coding agents.

Gent is a desktop application for Windows that watches every Kiro CLI session on the machine.
While you are away, it answers an agent's routine permission prompts and questions for you, brings you only the questions that are yours to decide, and corrects or stops an agent that drifts from what you asked.
It learns from your decisions, and decides a like case the same way the next time.

## What the app does in Kiro Crew

With the manifest in `app.json`, Gent appears in Kiro Crew's list of apps as a self-managed app.

Gent registers itself.
Each time Gent starts, it asks Kiro Crew's gateway on this machine for a local token and calls Crew's register endpoint with this manifest.
When Crew is not running, the call fails without a word and Gent carries on as usual.
Nothing needs to be installed from this repository: installing Gent is enough.

## Requirements

- Windows 11
- Kiro CLI, signed in
- Kiro Crew 0.16.0 or newer, for Gent to appear in it
- Gent, installed from its own repository's latest release

## License

GNU Affero General Public License, version 3. See [LICENSE](LICENSE).
