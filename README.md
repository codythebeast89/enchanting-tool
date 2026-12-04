# Minecraft Enchantment Ordering Tool

A clone of [iamcal/enchant-order](https://github.com/iamcal/enchant-order), the Minecraft anvil-combine-order solver, with two additions:

- **A Minecraft version picker** — Beta 1.8 through the unreleased "Mounts of Mayhem" snapshot — that only shows items and enchantments that actually existed in that version, based on real release history. (Enchantment level caps haven't changed release to release; what's changed is which enchantments and items exist at all, and that's what the picker tracks.)
- **An enchanting-table-themed UI** with glint animations, a floating particle backdrop, and an animated anvil/hammer loading state.

The combine-order solver itself (prior-work-penalty doubling, the anvil cost formula, the memoized subset search) is ported faithfully from the original project's `work.js`, verified against several hand-checked cases before shipping.

Live page: served via GitHub Pages at the repo's Pages URL.

## How it works

1. Pick a Minecraft version (optional — defaults to the latest).
2. Pick an item to enchant.
3. Pick enchantments and target levels. Conflicting enchantments (e.g. Sharpness vs. Smite) grey each other out automatically.
4. Hit **Calculate**. A Web Worker (no main-thread blocking) brute-forces every combine order small enough to search and returns the cheapest one, either by total XP/levels or by lowest final prior-work penalty.

## Credits

- Original tool, enchantment data, and algorithm design: [Cal Henderson](https://github.com/iamcal/enchant-order) (MIT licensed).
- Item icons: pulled directly from the upstream repo's `images/` folder.
- This clone: rebuilt UI, added the version-history picker, and re-implemented the solver as a standalone single-file page.

## License

MIT — see [LICENSE](LICENSE).
