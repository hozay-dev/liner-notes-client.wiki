Liner Notes is my final project for web dev. I wanted somewhere to keep track of the albums I listen to, so you can search any album, write a note about it, save it to your shelf and follow people. Curators also make crates, which are lists of albums with a line about each pick.

- Live site: https://liner-notes-client.vercel.app
- Server repo: https://github.com/hozay-dev/liner-notes-server
- Class diagram and data model: [[Design]]

## Accounts to try

| role | username | password |
|---|---|---|
| listener | maya_r | listener123 |
| curator | dj_tito | curator123 |
| admin | jose | admin123 |

Each role sees different pages. Listeners get My Feed, curators get the Studio and admins get the Admin page.

## How I used AI for the visual polish

The first version worked but it looked flat. Square cards, a plain dark box at the top of the home page and no shadows anywhere. I used Claude Code and asked it to make the site a bit prettier and more modern without touching how anything works.

What changed in that pass
- cards got rounder corners and a soft shadow, and they lift a little when you hover
- buttons are pill shaped now
- the top bar sticks to the top of the page with a blur behind it
- the home page header got a bigger headline, a red and amber glow, and a wall of six album covers pulled from the latest notes (desktop only)
- the album page header sits on a blurred copy of that albums own cover
- the page background has a light warm gradient

It was all Tailwind classes and one CSS file, 17 files in one commit. No routes, wording or logic changed.

After the change the same browser test from before was run again on the live site at phone width (375px) and desktop width (1280px), as a signed out visitor and as each of the three roles. All 113 checks passed and nothing scrolled sideways.
