## 2.8.1

- **Editing a recipe from Configure works, and keeps everything.** *Settings > Devices & services > Recipe
  Cards > Configure > Edit existing recipe* went back to the recipe picker when you submitted the form, so
  the edit was never saved; and had it saved, it would have dropped the recipe's tags, photo and set times,
  because it rebuilt the recipe from the six fields on the form. It now saves, and everything the form
  doesn't show (tags, photo, times, the date added, favourites) is kept as it was.
- Ingredients, method and notes on the Configure forms are boxes that take several lines, one ingredient or
  step per line. Every Configure form and field has a proper title and label, the menu no longer says
  "No options here", and the Settings form shows its explanation.
- Per-recipe devices (the optional *One sensor per recipe* setting) link to the collection the way Home
  Assistant now asks for (`via_device_id`). The old way is removed in Home Assistant 2027.8. Older Home
  Assistant versions keep using the old way.
- Housekeeping: tests moved to `pytest-homeassistant` (the old plugin is discontinued); a Validate workflow
  runs hassfest, the HACS check, the Python tests and the card tests; `hacs.json` and `manifest.json` tidied
  to pass those checks; the README's YAML resource example uses `type: module`; version numbers in the README
  badge and `pyproject.toml` caught up.

## 2.8.0

- **Recipe Showcase card** (`custom:recipecards-showcase-card`), a shop window for the recipe box: one recipe
  at a time, big photo, cross-fading slowly at random (every 12 s by default) with a gentle zoom. Every recipe
  comes up once before any repeats. Shows the section, title, time and ingredient count, and *To try* on recipes
  tagged Pending; a thin line in the recipe's colour shows the time to the next one.
- Tap (or Enter) opens the recipe in the same dialog as the Recipe Cards card: scaling, favourites, keep the
  screen on, and edit for administrators.
- Pauses on hover and keyboard focus, when it's off screen or the tab is hidden, and while a recipe is open,
  with its own pause and next buttons. Reduced motion turns the zoom off.
- Options: `title` (the label over the photo, `''` hides it), `interval` (seconds, at least 4), and `entry_id`,
  `tags`, `exclude_tags` or `favourites` to choose which recipes it shows.

## 2.7.1

- **Easier to read filter pills.** The *All*, *★ Favourites* and section pills along the top are filled
  with full-strength text instead of faint grey on an outline, slightly larger, with each count in a
  small badge. The selected pill stays in the theme colour. Screen readers hear "Mains, 39 recipes".

## 2.7.0

- **When each recipe was added.** Every tile shows *Added 17 Oct*, and an open recipe shows the full
  date with the year, so when there are two versions of a recipe you can see which is newer. Recipes
  from another year show the year on the tile too.
- New recipes are dated the day they're added, whichever way they come in: the card, the
  `add_recipe` service, an import or the WebSocket API. An edit keeps the original date. A caller
  can pass `added` (`YYYY-MM-DD`) to keep a recipe's date when restoring it.
- Recipes added before this version have no date, so they show none, unless one is set.
  `added_approx: true` marks a date that's only known to be "on or before", and shows as
  *Added before 27 Sep*.

## 2.6.0

- **Keep screen on.** A ☕ button in the recipe dialog and the single-recipe view stops the phone
  or tablet sleeping while you cook. Closing the recipe (or leaving the dashboard) lets it sleep
  again. Turn it on once and it stays on for every recipe you open on that device, until you
  turn it off.
- Uses the Screen Wake Lock API where the page is allowed it - HTTPS only, and some app webviews
  refuse it - and otherwise a tiny silent looping video, which phones treat as media playing and
  so don't sleep: the technique and media from NoSleep.js (MIT). That keeps it working when the
  Home Assistant app is on a plain `http://` LAN address. The lock is taken back when you return
  to the page, since browsers drop it whenever the page is hidden.
- If the device allows neither, the button says so rather than pretending.

## 2.5.0

- **Favourites.** A ☆ on every tile, in the recipe dialog and in the single-recipe view stars a
  recipe; a *★ Favourites* chip beside *All* filters to them, and shows how many there are.
  Starring from a tile doesn't open the recipe, and un-starring the last one while the filter is
  on says how to add some rather than showing an empty grid.
- Favourites are **per Home Assistant user** and stored by the integration
  (`.storage/recipecards_favorites.json`), not in the browser, so they follow you between your
  phone and the tablet, and one person's stars aren't everyone's. Starring is **not admin-only**:
  it's a personal preference, not an edit to the recipe.
- New WebSocket command `recipecards/favorite_set` (`recipe_id`, `favorite`). `recipe_list`,
  `recipe_get` and `recipe_search` now mark each recipe `_favorite` for the calling user.
  Deleted recipes never show as favourites, and their ids are pruned from the file on the next
  change. Like the recipe stores, the file is never deleted automatically.
- Card option `favourites: true` opens the card on the viewing user's favourites.
- If saving a star fails, the star goes back and a notification says why.
- Pressing Enter or Space on the star or the ⋮ menu no longer also opens the recipe.

## 2.4.1

- **Search no longer loses focus.** Each keystroke re-rendered the whole card, including the search
  box, and then tried to focus the new box - but inside Home Assistant the card sits in `ha-card`,
  which draws its slot a moment later, and until then nothing inside it can take focus. So the
  first letter landed and every later one went nowhere. Typing now updates only the count and the
  recipe grid and never touches the box. Anything that does re-render the whole card while you're
  typing (a tab click, recipes refreshing) puts focus back once `ha-card` has drawn.

## 2.4.0

- **Make a bigger or smaller batch.** A *Make ½× 1× 2× 3× 4×* control sits beside the
  ingredients, with a box for any other multiplier (1.5, 6…). The amounts inside each ingredient
  line are scaled and highlighted; the recipe itself is not changed. The choice is remembered per
  recipe on that device, like the ticks.
- Every amount on a line is scaled, including equivalents in brackets and alternatives:
  `1 cup + 2 tbsp (270 ml)`, `1 tbsp zest (from 2 to 3 lemons)`, `1 tbsp zest or 4 drops oil`.
  Fractions stay fractions (`1/3` → `2/3`, `½` → `1`), grams and millilitres stay decimal.
- Package sizes are not multiplied - the count is: `1 (400 g) can` → `2 (400 g) can`,
  `1 can (8 ounces)` → `2 can (8 ounces)`, and a bare `400 g can tomatoes` becomes
  `2 × 400 g can tomatoes`. Temperatures, times, percentages and cut sizes (`1 inch pieces`,
  `3 mm thick`) are left alone.
- Checked against 1,229 real ingredient lines at ×½, ×1.5, ×2 and ×4. Tests in
  `tests/card/` (`node --test tests/card/*.test.mjs`).
- `pytest.ini` used a `[tool:pytest]` header, which only `setup.cfg` understands, so pytest
  ignored the whole file and every async test errored. Fixed; `pytest` runs all 64 again.

## 2.3.0

- **Import from Mela.** `recipecards.import_from_mela` reads a `.melarecipe` or
  `.melarecipes` export. Categories become tags. Mela stores ingredients and method as single
  markdown strings, so bullets, numbering and bold markers are stripped and each line becomes
  an item. Photos are base64 inside the file and are written out to `config/www/recipecards/`
  and referenced from `/local`, rather than embedded, since a few hundred recipes of embedded
  photos would be tens of megabytes of JSON. `import_images: false` brings the text only, and
  HEIC photos are skipped with a warning because no browser renders them.
- The Mela importer only reads files inside the Home Assistant config directory. It is not a
  way to read arbitrary files off the host.
- README rewritten for tags, photos and both importers.

## 2.2.0

- **Import from Mealie.** `recipecards.import_from_mealie` pulls every recipe off a Mealie
  server: ingredients, method, prep and cook times, tags, categories, notes, source URL and
  the image. Give it the server URL and an API token from your Mealie profile. It walks the
  whole recipe list a page at a time, and one unreadable recipe is logged and skipped rather
  than abandoning the run.
- **`recipecards.import_recipes`** takes a list of already-shaped recipes, so a new source is
  a parser rather than a new integration. Both importers skip titles already present in the
  target section by default, and both return a summary of what was imported, skipped and
  failed.
- Mealie stores times as free text, so durations are parsed from either ISO 8601 (`PT1H30M`)
  or plain English (`1 hour 30 minutes`, `30 Minutes`). Structured Mealie ingredients are
  rebuilt into readable lines, preferring Mealie's own `display` value.
- Storage gained a bulk write, so importing a few hundred recipes is one read, one write and
  one coordinator refresh rather than a few hundred of each.

## 2.1.0

- **Tags.** A recipe can now carry as many tags as you like, so a slow cooker brisket can
  be both a main and a slow cook instead of having to pick one. The card's filter chips are
  now tags rather than sections, ordered by how often each is used, and search matches tags
  as well as titles, descriptions and ingredients. The add and edit form takes a comma
  separated list, and `recipecards.add_recipe` and `update_recipe` accept a `tags` list.
- `recipecards/recipe_search` takes an optional `tag` to filter on.
- **Existing recipes are tagged with their section name on upgrade.** This only touches
  recipes that have no tags at all, so it will not undo your own tagging. Nothing is moved,
  merged or deleted: sections still work exactly as before and each section keeps its own
  store. Tags sit on top, and a recipe can belong to several at once.

Sections remain config entries for now. Using a config entry as a category is the reason a
recipe could only live in one place, and tags are the fix for that. Consolidating the
per-section stores into one is a separate job and is deliberately not part of this release.

## 2.0.0

Breaking. Two changes so a large collection does not degrade Home Assistant.

- **The collection sensor no longer embeds every recipe.** It carried the full text of
  every recipe in its `recipes` attribute. Home Assistant caps a single attribute near
  16 KB, every browser downloads all attributes on connect, and the recorder writes them
  on each change. A 36 recipe collection was already at 20 KB, over the cap. The attribute
  is now a lightweight index: id, title, image, colour, the three times, ingredient count
  and step count, plus `count` and `avg_prep_time`. Ingredients, method and notes are
  served over the WebSocket API, which is what the card uses.
- **One sensor entity per recipe is now off by default.** Every recipe created its own
  entity carrying a full copy of the recipe. A few hundred recipes meant a few hundred
  extra entities and hundreds of KB of attributes loaded by every browser session. Turn
  them back on per section under Configure, Settings. When enabled they now carry a
  summary rather than the full text.

If you have templates or automations reading ingredients or instructions from
`sensor.recipe_cards`, they need to move to the WebSocket API or to a per-recipe entity
with the option switched on.

## 1.9.9

- **Recipe photos.** The card now shows an image on each tile, as a header in the recipe
  dialog, and at the top of a pinned single-recipe card. The add and edit form has an
  Image field. A photo that fails to load removes itself rather than leaving a broken
  icon, and the recipe's colour band is used when there is no photo.
- **Fixed image URLs being rejected.** `validate_image` required the URL to end in
  `.png`, `.jpg`, `.jpeg` or `.gif`, so `.webp` images and any URL carrying a resize
  query string were refused. It now accepts any http(s) URL or `data:image/...` URI,
  with a 2 MB ceiling.

## 1.9.8

- **Serialised all storage writes behind a lock.** Every mutator did read, change,
  write with awaits in between and no mutex, while the coordinator reloaded the same
  shared list on every write. Two overlapping writes could each read the same starting
  list, and the second write would drop the first one's recipe. Reads now go through a
  path that never touches the shared list, and each mutation holds a lock for the whole
  read-change-write cycle.
- Loading now ignores a store file that is not a list, and skips entries that are not
  objects, instead of raising inside the coordinator and leaving the section unavailable.

Honest note: a recipe went missing from a live instance three times across HACS upgrades,
and this was the most plausible mechanism, but it was never reproduced on demand. The
accompanying concurrency tests pass against the previous code as well, so they document
the invariant rather than prove the fix. If a recipe disappears again, this was not it.

## 1.9.7

- **Only administrators can add, edit or delete recipes.** Everyone else keeps full read
  access, which lets you share the dashboard with the household without handing out edit
  rights. This is enforced in three places: the WebSocket write commands use
  `require_admin`, the `add_recipe`, `update_recipe` and `delete_recipe` services refuse a
  call whose context belongs to a non-admin, and the card hides the Add button, the
  per-tile overflow menu and the Edit and Delete buttons in the recipe dialog.
- Automations and scripts can still write. A service call with no user in its context is
  not a person, so it is allowed through and your automations keep working.

## 1.9.6

- **Fixed "Configuration error" on storage-mode dashboards.** The card was loaded only
  through `frontend.add_extra_js_url`, which injects a bare `import()` into the page. On
  some instances that never defines the element, so the dashboard renders a bare
  "Configuration error" with no detail and nothing useful in the browser console. The
  integration now registers a proper Lovelace resource, which is how HACS-installed cards
  load and what the dashboard editor understands. `add_extra_js_url` remains as a fallback
  for YAML-mode dashboards, and only one of the two is ever used so the element is never
  defined twice.
- The card now logs a version banner to the browser console on load, so you can tell at a
  glance whether it is actually there.

## 1.9.5

- **Recipes are never deleted automatically any more.** `async_remove_entry` deleted a
  section's store file whenever Home Assistant reported the config entry as removed.
  Two sets of recipes went missing on a live instance across HACS version upgrades, and
  while the cause was never reproduced on demand, this was the only code path capable of
  destroying stored recipes. It is gone. Removing a section now leaves its
  `.storage/recipecards_<entry_id>.json` behind, which you can delete by hand if you want
  the space back. An orphaned few-KB file is a much cheaper failure than losing recipes
  that were typed in by hand.

## 1.9.4

- Australian spelling throughout the documentation and every user-visible label.
  The service field is now shown as "Colour" in Developer Tools and the card. The
  underlying API key stays `color`, so existing automations and scripts are unaffected.
- Removed em dashes and en dashes from the documentation, labels and commit history.

## 1.9.3

Fixes found by actually looking at the rendered card.

- **The add/edit form had no Save button.** Buttons passed to `ha-dialog` via
  `slot="primaryAction"` did not render in HA 2026.8, so the form could be opened and
  filled in but never submitted, and the dialog showed no heading either. Dialogs are now
  self-contained: own scrim, heading, scrollable body and footer, with Escape,
  click-outside and a close button all working. Ctrl/Cmd+Enter saves.
- **The section label collided with the overflow menu.** `.rc-section` and `.rc-more` were
  both absolutely positioned top-right, so "DESSERTS" rendered underneath the menu button.
  The section is now a chip in the tile's meta row.
- **The "Add recipe" button escaped the card** and floated at the bottom-right of the
  viewport. `ha-button` is no longer used; buttons are plain elements styled from HA theme
  variables, so their placement is deterministic.
- No dependency on `ha-dialog`, `ha-button` or `mwc-button` remains. The only Home
  Assistant element the card still relies on is `ha-icon`.

## 1.9.2

Card redesign. The backend was working from 1.9.0; this is about it being usable.

### Changed

- **Opening a recipe no longer replaces the card.** It opens in a dialog, so there is
  nothing to navigate "back" from - close it, press Escape, or click outside and the
  grid is exactly where you left it. The old inline detail view with its "Back" button
  is kept only for cards deliberately pinned to one recipe (`view: detail` or `recipe_id`),
  where the back button is now hidden because there is nowhere to go back to.
- **Wrapped in a real `ha-card`.** The card previously rendered loose `div`s straight into
  the dashboard, so it never picked up card background, elevation, radius or theming.
- **Whole tile is clickable**, keyboard focusable, and has a hover state. The three
  competing Open / Edit / Delete buttons on every tile are replaced by a single overflow
  menu, so Delete is no longer one misclick from Open.
- **Tiles show what you need to choose a recipe**: total time, ingredient count and step
  count, all of which the integration already knew and never displayed.
- **Section tabs use section names**, not `Set 01ab23`. The old filter dropdown showed
  truncated config entry IDs.
- **Search box** appears once you have more than three recipes.
- **Ingredients and method steps tick off as you cook**, and the ticks persist in browser
  storage so a re-render or a page reload does not lose your place.
- Recipe colour is used as a real accent (tile band, notes rule) rather than a thin strip
  in one view.
- Add/edit form has proper labels, hints, placeholders and a colour swatch picker instead
  of bare inputs.
- `mwc-button` replaced with `ha-button` throughout; `mwc-*` is deprecated in the HA frontend.
- Card picker entry renamed to "Recipe Cards" with a clearer description.

## 1.9.1

- **Fixed: the Lovelace card was loaded twice when more than one section exists.**
  Config entries are set up concurrently, and the `frontend_registered` guard was
  claimed only after several `await`s - so every entry passed it. The loser of the
  static-path race hit "path already registered", fell back to copying the card into
  `/config/www`, and the browser ended up importing the card from two different URLs:

  ```
  import("/recipecards/recipecards-card.js?v=1.9.0");
  import("/local/recipecards-card.js?v=1.9.0");
  ```

  The guard is now claimed synchronously, before the first `await`, and released again
  only if setup genuinely fails. Single-section installs were unaffected.

## 1.9.0

Repair release. Recipe creation could not succeed at all in 1.8.x - five independent defects sat on
the same code path, and each failure was swallowed before it reached the log.

### Fixed - each of these alone prevented the integration from working

- **Services rejected every call.** `prep_time`, `cook_time`, `total_time` and `max_time` were
  declared as `vol.Optional(..., default=None)` piped through `vol.Coerce(int)`. Voluptuous validates
  defaults, so `int(None)` raised and `add_recipe`/`update_recipe`/`recipe_search` returned a bare
  400 no matter what was passed. The defaults are gone and the fields now accept `None`.
- **`Recipe.parse_times` was not callable.** `@classmethod` was applied twice. Chained classmethod
  descriptors were deprecated in Python 3.11 and removed in 3.13, so on Home Assistant 2025.12+
  every write raised `TypeError: 'classmethod' object is not callable`.
- **WebSocket API never responded.** All six commands were `async def` but lacked
  `@websocket_api.async_response`. Home Assistant invoked them synchronously and discarded the
  coroutine, so `connection.send_result` was never reached and the card's `callWS` promise hung
  forever instead of rejecting.
- **Options flow crashed on entry.** `config_flow.py` used `cv.text` eight times with `cv` never
  imported - and `cv.text` does not exist. Settings → Configure → Add new recipe raised `NameError`.
  Now imports `config_validation` and uses `cv.string`.
- **Card was served stale.** `www/recipecards-card.js` had not been rebuilt since 1.7.x. The
  `recipecards-card/` TypeScript tree cannot compile (it imports npm packages that do not exist and
  the repo has no bundler) and is now documented as legacy; the shipped JS is the source of truth.

### Fixed - data loss and correctness

- **Half-written records.** `async_add_recipe` saved to disk *before* parsing times and notified the
  coordinator *after*, so a parse failure persisted the recipe while leaving the sensor stale. Times
  are now parsed before the single save.
- **Time parsing never worked.** `extract_time` searched for `min`/`hour` inside a capture group that
  by construction held only the bare number, so every parse returned `None`. Rewritten to read the
  unit from the match: "Prep for 10 minutes", "Bake 25 min", "Roast for 1 hour 30 min" all work.
  Explicitly supplied times are no longer overwritten by parsed ones.
- **`update_recipe` wiped fields.** Injected `None` defaults were merged over the stored record,
  clearing image and times on every edit - including a title-only change.
- **`recipe_search` crashed** comparing `None > int` when a recipe had no total time.
- **Sensor lagged writes by 10 seconds.** Storage used the debounced `async_request_refresh`; a
  delete straight after an add left the sensor stale. Now refreshes immediately.
- **Storage was never removed** with its config entry. Added `async_remove_entry`, so deleting a
  section deletes its store instead of orphaning it.
- **Services were never unregistered** on unload - the `api_registered` bookkeeping key meant
  `hass.data[DOMAIN]` was never empty.

### Fixed - frontend

- Card accepts a bare `type: custom:recipecards-card` (as the docs have always shown) and provides
  `getStubConfig`, so adding it from the card picker works.
- Save and delete failures are surfaced as a Home Assistant notification instead of being logged to
  the browser console with the dialog left open.
- Recipe text is HTML-escaped in the add/edit form; a title containing a quote no longer corrupts it.
- The card no longer refetches and rebuilds its entire DOM on every state change in the instance.

### Changed

- `register_static_path` (removed from HA in 2025.7) replaced with `async_register_static_paths`;
  the dead `lovelace.resources.async_get_registry` import removed. Minimum supported HA is 2024.7.
- Manifest declares `http` as a dependency and `frontend`/`lovelace` as after-dependencies.
- All blocking file I/O moved off the event loop.
- Bare `except: pass` blocks replaced with real logging - five errors were firing on every startup
  with nothing written to the log.
- `services.yaml` now declares the time and image fields the schema has always accepted.
- Test suite rewritten against a real Home Assistant instance (30 tests, all passing). The previous
  suite mocked the exact seams where the bugs lived.

## 1.8.1

- Version bump for release

## 1.7.2

- Fix: add resilient fallback to serve the card under `/local/recipecards-card.js` by copying the bundled file to `/config/www/` if direct static serving is unavailable on some setups
- Ensure both `/recipecards/...` and `/local/...` resources are registered and cache-busted
- Additional hardening for environments initializing HTTP later

## 1.7.1

- Restore automatic loading of the bundled Lovelace card
- Add cache-busting to the served card URL using the integration version
- Ensure Lovelace resource is auto-created/updated (no manual resource needed)
- Documentation updates clarifying `entry_id` vs entity ids and examples

## 1.5.0

- Multi-entry support: add multiple Recipe Cards entries (recipe sets)
- Full recipe fields in config and options flows
- One device per recipe; collection sensor kept for compatibility
- WebSocket API aggregates across entries; optional entry targeting
- Lovelace card: entry filter, entry_id/recipe_id config, correct service targeting
- Cleanup recipe entities on delete

## 1.4.1

- Fix: Register Lovelace resource as classic `js` (instead of `module`) to match the buildless IIFE card and avoid loader errors on some HA versions/setups.

## 1.4.0

- Automatically registers the bundled Lovelace card as a resource using the Lovelace resources registry, so the card type `custom:recipecards-card` is available without manual resource setup in storage dashboards.
- Keeps serving the buildless card at `/recipecards/recipecards-card.js` and continues to add it via `frontend.add_extra_js_url` for broad compatibility.
- Updates `iot_class` to `local_push` to reflect coordinator-driven refreshes.

## 1.3.0

- Initial public release of the simplified RecipeCards integration and card UI.
