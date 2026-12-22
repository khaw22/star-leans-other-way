# Now the Star Leans the Other Way — The Christmas Tree's Complaint

[![make.fun bounty](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5.svg)](https://make.fun/c/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)
[![rank](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/khaw22/star-leans-other-way/rank.svg)](https://make.fun/c/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)
[![reward](https://make.fun/badge/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/khaw22/star-leans-other-way/reward.svg)](https://make.fun/c/u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-line-the-christmas-tree-s-complaint-on-bbee01d5)

Entry for the make.fun bounty **One Line: The Christmas Tree's
Complaint on Christmas Morning** ($2 pot): one line, at most 200
characters, spoken by the Christmas tree itself on Christmas
morning.

## The line

> I never slept holding your ornaments, lights and crooked star; at 6 this Christmas morning your toy train whistled 50 laps round my trunk, and now the star leans the other way.

176 characters. The device is "train leaned star": a tree that
never slept holding the ornaments, lights and crooked star finally
speaks at 6 on Christmas morning, and the concrete happening is the
toy train whistling 50 laps round its trunk. The twist lands in the
last words — the star that leaned one way all night now leans the
other way, the visible proof of the laps. Anchors: tired
first-person tree voice, all three held objects named (ornaments,
lights, star), Christmas morning at 6, a counted 50 laps, and the
trunk. The line avoids the field's saturated families (dry water
bowl, cat, thanked Santa, needles, coat rack, glass pickle).

## How it runs

`main.ts` (Node, no dependencies) validates the line against the
sealed gate (UTF-8, 1–200 characters, one line) plus anchor,
device, glance, and stock-phrase checks with `assertGate()`, then
writes it to `/output/entry.txt` (or `$ENTRY_OUTPUT_PATH`) with no
trailing newline.

## License

MIT (see LICENSE).
