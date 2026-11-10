Design notes and concept sketches for the SomethingOS UI. These files are
mirrored to the [wiki](https://github.com/Aurora-StFM/SomethingOS/wiki) on
every push; edit them here, not in the wiki. Each document
covers one area: what it should look like, and how we plan to build it on
top of LineageOS 24.0 (Android 17).

| Area | Document |
| --- | --- |
| Lock screen layout | [Lock screen](Lock-screen) |
| Lock screen widgets | [Lock screen widgets](Lock-screen-widgets) |
| Settings | [Settings](Settings) |
| Quick Settings and notification shade | [Quick Settings and notification shade](Quick-Settings-and-notification-shade) |
| Home screen | [Home screen](Home-screen) |
| App drawer | [App drawer](App-drawer) |
| Recents and multitasking | [Recents and multitasking](Recents-and-multitasking) |
| Volume panel | [Volume panel](Volume-panel) |
| Glyph | [Glyph](Glyph) |
| Theme and style | [Theme and style](Theme-and-style) |
| NothingOS 5 reference notes | [NothingOS 5 reference notes](NothingOS-5-reference-notes) |

## Principles

- **Customisability first.** Users should be able to arrange things the way
  they want, especially lock screen widgets.
- **Tablets are first-class.** Every screen needs a phone layout and a
  tablet layout (portrait and landscape). Phones follow the familiar
  single-column style.
- **Our own assets only.** SomethingOS is inspired by a monochrome,
  dot-matrix aesthetic but ships no Nothing fonts, icons, wallpapers,
  sounds or screenshots. Use open-licence or original assets.
- **Prefer existing Android machinery.** Restyle and extend what AOSP and
  LineageOS already have before writing new systems, to keep rebases on
  new Lineage releases manageable.
