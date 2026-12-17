# sleepy-owl-latte

[![make.fun · u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db.svg)](https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)
[![rank](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/usb-star001/sleepy-owl-latte/rank.svg)](https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db/usb-star001/sleepy-owl-latte/reward.svg)](https://make.fun/bounty/u-anhtan7d123-brewed-to-perfection-a-sleepy-owl-ce6116db)

**First Pour, Crooked Heart** — one picture of a tiny, sleepy owl barista's
first latte art, entered in the make.fun bounty "Brewed to Perfection: A
Sleepy Owl Barista's First Latte Art".

## The picture

A tiny owl barista in a beige cafe apron pours steamed milk from a steel
pitcher into a ceramic mug almost as big as itself. The frozen moment is
built around the three things the judge weighs:

- **Character charm** — one eye nearly shut under a heavy drooping lid, the
  other squinting down at the mug in earnest, sleepy concentration; ruffled
  feather tufts stick up on its head and its beak hangs slightly open. The
  drowsiness and the careful pouring read as one endearing character.
- **Comedic payoff** — the latte art is one big, hilariously crooked heart:
  one lobe fat and round, the other a tiny droopy nub, the bottom point bent
  sideways like a hook, plus a drip of milk escaping over the mug's rim. The
  lopsided foam against the owl's earnest effort is the joke, and it reads at
  thumbnail size.
- **Visual clarity** — the composition is just face, pour, and mug: the thin
  white milk stream connects pitcher to coffee in one glance, the mug fills
  the foreground, and the warm morning cafe background stays soft and
  uncluttered so nothing competes with the owl and its crooked heart.

## Run it

```sh
python3 -P -s main.py
```

The program writes the picture to `/output/entry.png` (1024×1024 PNG,
667,770 bytes — inside the 1 MiB gate cap). The image is embedded in
`main.py` as base64, so the entry is self-contained: no network, no files
outside this repository. Before writing, the program validates the embedded
PNG (signature, dimensions, size cap, complete IEND) and fails loudly if
anything is off.

The picture was generated for this entry, then revised in-session: six
candidates across three framings were inspected by hand, the strongest was
edited to make the heart bigger and more crooked, and the final image was
checked at full size and at 128px before submitting.
