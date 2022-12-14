# Major JSON changes

 - **0.10.0 -> 0.12.0**: [Multi-worlds](https://github.com/deepnight/ldtk/wiki/%5B0.10.0%5D-Multi-worlds)
 - **0.10.0 -> 0.12.0**: ["LayerDef.intGridValues" array order is no longer relevant](https://github.com/deepnight/ldtk/wiki/%5B0.10.0%5D-LayerDef.intGridValues-array-order-is-no-longer-relevant)
 - **0.8.0 -> 0.10.0**: [New IntGrid CSV format in Json](https://github.com/deepnight/ldtk/wiki/%5B0.8.0%5D-New-IntGrid-CSV-format-in-Json)

# Deprecation cycle

The general pattern of a **deprecation cycle** is this:
1. a breaking change is introduced in update `x.y`
2. until version `x.y+2` (ie. 2 "major" versions later), the old JSON format will be preserved, along with the new format.
3. starting from version `x.y+2`, the old format is permanently dropped and the new format becomes the norm.

Example: `0.8.0 -> 0.10.0` means "change happened in 0.8.0" and "old format support will be dropped in 0.10.0".

# Pull Request guidelines
1. **One PR, one Issue.** Each PR (Pull Request) should only bring changes to a single aspect of the App. Avoid creating PR that contain multiple separate changes at once (like updating the app UI, while also fixing a bug on the Save action). 
2. **No generated files**. A PR should never contain commits of files that were automatically generated from other files (eg. `*.css` or `*.min.css`)
3. **Screenshots**: if your PR affects the user interface, please provide some screenshots to explain quickly what was modified.
3. 
