[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/newfoundland)

# Omarchy Newfoundland Theme

A dark [Omarchy](https://omarchy.org) desktop theme inspired by Newfoundland — a North Atlantic night, fog off the Narrows, drifting spring icebergs, coastal lighthouses, and the jellybean row houses of St. John's.

Ships with a complete `colors.toml` palette, **6 curated wallpapers**, and **6 matching 7.5-second animated background intros** (`backgrounds/intros/*.mp4`) built for Omarchy's wallpaper engine (`owe`).

![Newfoundland Theme Preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/jondread/omarchy-newfoundland-theme
```

Then switch to it:

```bash
omarchy theme set newfoundland
```

To cycle through all six wallpapers (and trigger each animated intro):

```bash
omarchy theme bg next
```

Or open the visual switcher with `omarchy background`. Make sure background intros are enabled (`omarchy theme bg intro enable`).

## Palette

Built around deep North Atlantic navy/slate backgrounds (`#0a0f13`–`#1c2731`), glacial cyan (`#7fc8d8`) accents, and the muted brights of St. John's jellybean row houses:

| Role | Hex |
| --- | --- |
| Background | `#131b23` |
| Dark / Darker Background | `#0e141a` / `#0a0f13` |
| Lighter Background | `#1c2731` |
| Selection | `#263544` |
| Foreground / Bright | `#cfd9df` / `#eef3f6` |
| Accent / Cyan | `#7fc8d8` (`#a6e1ec`) |
| Red | `#e8665e` (`#ff8178`) |
| Orange | `#f08c4f` |
| Yellow | `#f0c35a` (`#ffd97a`) |
| Green | `#8cc48a` (`#a9dea5`) |
| Blue | `#72a2dc` (`#96bdf0`) |
| Magenta | `#c690c8` (`#ddaee0`) |

## Wallpapers & Matching Intros

Every wallpaper includes a matching 7.5-second, 30 fps H.264 (`yuv420p`) intro video in `backgrounds/intros/` that plays smoothly via `owe` (with VAAPI hardware decode) and settles seamlessly onto the still frame.

| Wallpaper | Intro Animation | Preview |
| --- | --- | --- |
| **1 — Fogo Island** (`1-fogo-island.jpg`) | Drifting headland sea mist, staggered warm interior suite lights, twinkling twilight stars, and sweeping 3D aurora curtains | ![Fogo Island](backgrounds/1-fogo-island.jpg) |
| **2 — Iceberg Alley** (`2-iceberg-alley.jpg`) | Calm mirror-water reflection ripples, gently rocking red-sailed schooners, cold Arctic sea-mist backlit by sunset, and golden water glints | ![Iceberg Alley](backgrounds/2-iceberg-alley.jpg) |
| **3 — Iceberg Arch** (`3-iceberg-arch.jpg`) | Golden water-caustic reflections dancing up wet sculpted glacial ice, soft sunbeams & mist curling through the arch, spindrift glints, and calm waterline ripples | ![Iceberg Arch](backgrounds/3-iceberg-arch.jpg) |
| **4 — Lighthouse** (`4-lighthouse.jpg`) | 3D rotating dual-beam Fresnel beacon flash, surging Atlantic surf, rising backlit sea spray, and drifting coastal storm clouds | ![Lighthouse](backgrounds/4-lighthouse.jpg) |
| **5 — Hometown Cove** (`5-hometown-cove.jpg`) | Pre-dawn blue hour with morning stars rising into a warm tangerine-orange Newfoundland sunrise reflected across a rippling pack-ice cove and overturned dory | ![Hometown Cove](backgrounds/5-hometown-cove.jpg) |
| **6 — Jellybean Row** (`6-jellybean-row.jpg`) | Twilight blue-hour glide along St. John's colorful Victorian clapboard row houses with drifting Narrows fog off Signal Hill, twinkling stars & harbour lights, staggered glowing windows and maritime streetlamps, and rain-wet street reflections | ![Jellybean Row](backgrounds/6-jellybean-row.jpg) |

## Repository Structure

```text
omarchy-newfoundland-theme/
├── colors.toml
├── preview.png
├── README.md
├── LICENSE
└── backgrounds/
    ├── 1-fogo-island.jpg
    ├── 2-iceberg-alley.jpg
    ├── 3-iceberg-arch.jpg
    ├── 4-lighthouse.jpg
    ├── 5-hometown-cove.jpg
    ├── 6-jellybean-row.jpg
    └── intros/
        ├── 1-fogo-island.mp4
        ├── 2-iceberg-alley.mp4
        ├── 3-iceberg-arch.mp4
        ├── 4-lighthouse.mp4
        ├── 5-hometown-cove.mp4
        └── 6-jellybean-row.mp4
```

## License

MIT — see [LICENSE](LICENSE).
