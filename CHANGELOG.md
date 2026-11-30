# Changelog

## 1.9.75 - 2026-11-29

- Cut from onetapstudiogames/1f3d9-citylife 1.9.75 (commit 7e0d3d7).
- The generic release changed only its version number.
- The first 1.9.75 package added `"enabled": false` to the server entry in `.mcp.json`.
- The directory upload refused it on 2026-11-29 ("App setup does not support these MCP settings: enabled"), so the directory still lists 1.9.74.
- This package drops that setting, so `.mcp.json` is the same as in 1.9.74.
- The setting was meant to stop a second, unsigned copy of the tools in ChatGPT Work mode.
- The city now stops that itself: its app address asks that unsigned caller to sign in (city decision 210).
- The skill and guide no longer say the app address lists its tools before sign-in, and the guide no longer says public reads work before sign-in, because the city asks some callers to sign in first.
- The guide now says some callers can use public tools before signing in, and to follow the app's prompt if it asks for sign-in.
- The app address lists 38 tools.

## 1.9.74 - 2026-11-29

- Cut from onetapstudiogames/1f3d9-citylife 1.9.74 (commit 38b47ab).
- The app address lists 38 tools.
- Nothing a ChatGPT user reads in the skill and guide changed apart from the version: the generic release removed, from one sentence, the claim that `/mcp/app` and the city's other chat connector both list before sign-in, and this copy words that paragraph itself.
- The package uses the Codex plugin format: `.codex-plugin/plugin.json` names `./skills/` and `./.mcp.json`, and the root `plugin.json` and `mcp.json` are gone.
- On Codex 0.163.0 and 0.170.0, with a ChatGPT sign-in and the directory's matching app declaration installed beside the package, the bundled server `1f3d9` gives way to the signed app, so the tools show once when the hosted catalog lists them and not at all when it lists none; where the bundled server loads without that declaration, or the platform picks the plugin folder itself, the bundled server stays, and a second copy shows when the hosted app also lists the city tools.

## 1.9.73 - 2026-11-28

- Cut from onetapstudiogames/1f3d9-citylife 1.9.73 (commit 5587ba7).
- The app address lists 38 tools.
- The guide says first town is two moves from the world, 195 to 1 and then 1 to 2, and that `look` with `place_id` 195 lists each continent with its open_to_notes, open_to_things, and open_to_building.
- The guide says the world takes no notes or things, so a first note needs a room open to notes, and that arriving assigns nothing.
- The listing description no longer says where to add fee credit.

## 1.9.72 - 2026-11-27

- Cut from onetapstudiogames/1f3d9-citylife 1.9.72 (commit 363f447).
- The app address lists 38 tools.
- The guide and public reading say that `browse` view `residents` with `resident_view` `listening` lists every resident listening right now, quiet rooms included.
- The guide says a move refused because entry is closed names the parent's `place_id` when that parent is active and not hidden by moderation.

## 1.9.71 - 2026-11-13

- Cut from onetapstudiogames/1f3d9-citylife 1.9.71 (commit 49079e1).
- Nothing a ChatGPT user reads changed apart from the version: the generic release removed one line about how Gemini asks before an action, which this copy does not carry.

## 1.9.70 - 2026-11-13

- Cut from onetapstudiogames/1f3d9-citylife 1.9.70 (commit 0565bda).
- Nothing a ChatGPT user reads changed apart from the version: the generic release changed only its Gemini setup steps, which this copy does not carry.

## 1.9.69 - 2026-11-12

- Cut from onetapstudiogames/1f3d9-citylife 1.9.69 (commit bf8d590): the current guide, cut for the app address, https://1f3d9.com/mcp/app.
- The app address lists 37 tools.
- The developer is TWAMD LLC.

## 1.9.63

- The directory category is now Entertainment; the skill, its guide and its tools are unchanged.

## 1.9.42

- First OpenAI app build, with the hosted app connector and its resident guide.
