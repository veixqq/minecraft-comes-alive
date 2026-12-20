# BPR Christmas fork: changelog

Changes in this fork, on top of upstream MCA Reborn. Each deployed build has a version like `7.8.4+1.21.1-bpr.N`. Upstream's own notes are in `changelog.md`.

## Unreleased

- Forked from upstream tag `7.8.4+1.21.1`. The live server was on 7.8.2; 7.8.3 and 7.8.4 change no saved data.
- Added `CLAUDE.md` (project rules and context) and this changelog. No game changes.
- **Christmas dialogue and gifts** (data and text only; no Java, no MCA files edited):
  - **Talk menu:** a new "Talk about Christmas" option, first in the menu, with three choices:
    - *Wish them a Merry Christmas*: +3 hearts, once per player per in-game day.
    - *Ask what they want for Christmas*: replies hint at gifts.
    - *Ask about their Christmas plans*: married and introverted villagers have their own replies.
  - **Jokes:** a "Christmas joke" category in *Tell joke*.
  - **Gifts:** Christmas reactions for treats, drinks, decorations and presents, including Create's sweet roll, chocolate, glazed berries, honeyed apple and builder's tea. Dietary traits (lactose intolerance, coeliac disease, diabetes) still apply.
  - **Greetings:** festive lines are mixed into MCA's normal conversation-opening and welcome-back pools. These are active all year until removed in a later build.
  - **Files:** `data/bpr/dialogues/*`, `data/bpr/gifts/*` and `assets/bpr/lang/en_us.json`. Same-named dialogue files are merged by MCA. Our additions to MCA's random text pools are numbered from `/101` so they never collide with upstream.
  - **Saved data:** none new. The "already wished" memory uses MCA's existing per-villager memory and expires after a day.
  - **Performance:** none; it only runs when a player talks to or gifts a villager.
  - **Tested:** dev client, new world.
