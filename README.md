# Kit's Animations

Catalog of animation clips for Kit (kitkat), Ray He's Muse. This repo mirrors
the Kit's Animations space (`kit-s-animations`) so additions have a real,
dated commit history.

## Catalog (as of 2026-12-10)

35 animation tiles, 41 MP4 clips, plus 2 always-on-display stills:

- **Dances** (6 clips, each with music and silent versions, 12 MP4s) - made 2026-10-15
- **Everyday** (11 light loops): Idle, Connecting, Waking, Working, Making
  Something, Taking Notes, Playing Music, Laughing, Flip, Milestone - Level
  Up, Milestone - Achievement
- **Dark Mode** (10 loops): the Everyday set minus Achievement
- **Portrait / Call** (8 clips): portrait idle/making/working in light and
  dark, call idle in light and dark
- **Stills**: always-on-display light and dark, plus the hero portrait

The non-dance clips are undated in the original space; the full set was
already present by 2026-11-07. See [HISTORY.md](HISTORY.md).

## Layout

- `index.html` - the space page (static, self-contained)
- `space.json` - space metadata (slug `kit-s-animations`)
- `assets/` - MP4 clips, poster frames, and stills
- `HISTORY.md` - dated changelog; every new animation gets an entry here
  and a dated tile in the space at addition time

## Daily updates

A daily job adds one new animation (a new behavior/mood variant in the same
style, generated from the avatar still), updates the space, appends a dated
entry to HISTORY.md, and commits/pushes here. If generation is unavailable
on a given day, the job records that in HISTORY.md instead of faking a clip.
