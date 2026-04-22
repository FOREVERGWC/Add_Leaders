# Repository Guidelines

## Project Structure & Module Organization
This repository is a Hearts of Iron IV mod and follows Clausewitz folder conventions. `common/characters/*.txt` defines leaders and advisers; `common/decisions`, `common/on_actions`, and `common/dynamic_modifiers` hold scripted behavior. `history/general/*.txt` applies setup and patch effects. `interface/*.gfx` maps sprite IDs to textures. `localisation/add_leaders_l_<language>.yml` stores translated names and text. Portrait assets live under `gfx/leaders/**` and `gfx/interface/ideas/**`, while `portraits/add_leaders_portraits.txt` contains portrait set data. Root metadata is in `descriptor.mod`.

## Build, Test, and Development Commands
There is no build pipeline or automated test runner in this repo. Use lightweight checks while editing:

- `rg --files common history interface localisation gfx portraits` lists the content you may need to update together.
- `git diff --stat` confirms script, localisation, interface, and art changes stay in sync.
- `git log --oneline -5` shows the current commit message style.

Validation is manual: launch HOI4 with this mod enabled, load the affected country/content path, and review `Documents\Paradox Interactive\Hearts of Iron IV\logs\error.log` for missing sprites, bad localisation keys, or script errors.

## Coding Style & Naming Conventions
Match the existing Clausewitz style: tabs for indentation, braces on their own lines, and one logical block per character or sprite entry. Keep filenames and IDs consistent across folders, for example `CHI_plus.txt`, `portrait_CHI_Wang_YaoWu.dds`, `idea_generic_Wang_YaoWu.dds`, and `GFX_portrait_Wang_YaoWu`. Localisation files must stay UTF-8 with BOM and begin with the language header such as `l_english:`.

## Testing Guidelines
There is no coverage target. For every new leader or adviser, verify the full content chain: character definition, sprite declaration, portrait file, and localisation key. For decision, history, or `on_actions` changes, test the exact trigger path from a fresh game load.

## Commit & Pull Request Guidelines
Recent history uses short conventional subjects, mostly `feat:` and `fix:`. Keep commits focused on one content slice or compatibility fix. Pull requests should summarize affected tags/countries, note compatibility impact with vanilla or Road to 56, list changed folders, and include screenshots when portrait or interface assets change.

## Agent-Specific Instructions
The vanilla HOI4 install used for local reference is `C:\Program Files (x86)\Steam\steamapps\common\Hearts of Iron IV`. The local Road to 56 workshop mod used for compatibility checks is `C:\Program Files (x86)\Steam\steamapps\workshop\content\394360\820260968`. When checking behavior or file compatibility, treat those directories as upstream references and keep mod changes inside this repository unless a task explicitly requires otherwise. All future agent responses, review notes, and newly added code comments should be written in Chinese.
