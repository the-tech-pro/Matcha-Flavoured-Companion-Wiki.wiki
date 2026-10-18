# Creative catalogue and JEI

## Why Matcha needs custom listings

Datapacks often build custom equipment and items from normal Minecraft items plus extra item components. Two stacks can use the same underlying item ID or artwork while having different names, components or functions. A plain vanilla stack is not necessarily the functional Matcha variant.

The Companion supplies catalogue stacks taken from supported Matcha recipe, trade and loot outputs. It does not create new gameplay recipes or grant survival access to items merely because they appear in a browser.

## Creative Catalogue — default ON

Adds finished Matcha stacks to Minecraft's existing Creative tabs and Creative search. Equipment is organised into material sets, with ordinary variants and distinct weapons/tools placed together. OFF stops the Companion from adding its catalogue to Creative; it does not remove items already in inventories or disable Matcha gameplay.

Finished secret/unlockable items remain available in Creative. The secret-items setting below controls JEI only. When adding items, the Companion preserves their relevant source components instead of substituting an empty vanilla item with a similar icon.

## Show Unfinished Catalogue Items — default OFF

ON permits entries marked unfinished or development-only in both Creative and JEI. OFF hides those entries. These items may have missing models, incomplete dependencies or upstream development status. Finished items remain available independently of this option. It does not repair unfinished gameplay content.

## Show Recipe Browser — preserves existing JEI preference initially

Shows or hides JEI's item-list overlay and bookmarks after saving. Until you change this option, the Companion preserves JEI's existing visibility preference. JEI remains installed and loaded; hiding the overlay does not uninstall it or remove its add-ons.

If a compatible standalone JEI is installed, Fabric shares one JEI instance. This setting therefore controls the shared browser rather than a second Companion-only copy.

## Matcha Items in JEI — default ON

Adds Matcha catalogue variants to JEI. OFF removes the Companion's extra catalogue listings while leaving ordinary JEI browsing available. This is independent of Show Recipe Browser: you can show JEI without Matcha additions, or hide the overlay without deleting its configuration.

Profile selection and supported catalogue visibility update with the world. Changes affecting subtype registration or search aliases may require rejoining. Singleplayer recipe discovery is verified; multiplayer depends on server recipe information.

## Show Secret Items in JEI — default OFF

ON shows complete entries marked secret or spoiler content in JEI. OFF hides those entries from JEI. This does not alter unlocking requirements and does not hide complete secret items from Creative.

## Hide Plain Vanilla Duplicates — default ON

Earlier versions called this **Hide Vanilla Item Look-alikes**. It controls listings, not texture similarity detection.

For a given supported catalogue, the Companion identifies ordinary Minecraft base items that have a finished custom Matcha variant but no known plain output in the imported Matcha recipes/trades/loot. When enabled, the browser can hide the empty plain stack and keep the actual Matcha variants.

For example, a plain Netherite stack can appear alongside Adamant gear with similar artwork. The plain stack and the Matcha stack can carry different item data. Hiding the plain listing makes it less likely to pick an empty base when you wanted Matcha equipment.

- **ON:** hides qualifying plain base listings from Creative and JEI while retaining Matcha variants and recipe data.
- **OFF:** permits both the plain and custom listings, useful when comparing components or deliberately obtaining the vanilla base.

This never deletes inventory items, changes statistics, changes textures, removes recipes, or hides every vanilla item. Plain outputs known to be produced by Matcha remain listed. The effect in each browser depends on the corresponding catalogue integration being enabled.

In 1.4.1, disabling this option also restores plain equipment listings during Creative material-set ordering; earlier ordering logic could still omit some of them.

## JEI configuration and included libraries

JEI itself and MezzConfig are bundled unchanged with their licences. **MezzConfig GUI** must be installed separately to provide JEI's own configuration screens. Companion controls are a small set of convenience integrations; additional JEI settings belong to JEI's configuration UI. An incompatible older standalone JEI/MezzConfig can prevent Fabric from launching before any settings screen is available.
