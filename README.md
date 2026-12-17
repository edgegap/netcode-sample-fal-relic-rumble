# Relic Rumble: a 3D game made with fal.ai assets, multiplayer on Edgegap

![Make your fal.ai game multiplayer: Relic Rumble on Edgegap](docs/images/card.jpg)

A worked example you can follow step by step. A coding agent writes a 3D browser game (Three.js),
**fal.ai** generates everything you see and hear (rigged characters, props, floor, sounds), and
**Edgegap** makes it online: a matchmaker puts 2 to 4 players together and starts one authoritative
server for their match.

![Relic Rumble: four fal-generated characters, pillars, pedestals and relics](docs/images/gameplay.jpg)

In Relic Rumble four raiders grab relics in the middle of the floor and carry them to their own
corner. A shove knocks a rival back and makes them drop what they carry. First to 5 wins.

```
coding agent ──writes──> client/  rules.js (the rules)  render.js (Three.js)  main.js (page)
fal.ai ──generates──> client/assets/  4 rigged characters, relic, pillar, pedestal, floor, 5 sounds
                         │
                         │ rules.js is shared, unchanged; assets stay in the page
                         v
your page ──Find match──> Edgegap matchmaker ──starts──> one Node.js server per match
     <──────────── wss://<id>.pr.edgegap.net:<port> ────  runs rules.js at 60 Hz, fills seats
                                                           with bots, stops itself after the match
```

fal is used when you build the game, Edgegap when people play it. A match makes no call to fal,
and the server image contains no model, texture or sound.

This repo is a recipe, not a live demo: you create your own Edgegap app version and matchmaker,
play, and remove them when you're done. Each server stops itself when its match ends, so you pay
only while people play.

Verified on 2026-11-17: two headless players (`tests/e2e.mjs`) and two real browser tabs were
matched through the Edgegap matchmaker onto one server, played a full match, and the server stopped
itself 20 seconds after it. A match runs on one 0.25 vCPU server.

## What you need

- A fal account with a few dollars of credit. All the assets here cost about $6.30 at list prices
  ([PROMPTS.md](PROMPTS.md) has every prompt, model and price).
- An Edgegap account (app.edgegap.com) and an API token. The free tier is enough: one matchmaker
  that stops about 3 hours after each start.
- Docker for `scripts/edgegap-setup.mjs`, or a GitHub repo whose **Server image** workflow builds
  the image (secret `EDGEGAP_API_TOKEN`).
- A coding agent (Claude Code, Codex, Cursor...) with two connections:
  - fal: the `genmedia` CLI (`genmedia setup`), or the fal MCP server
    (`claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay`);
  - Edgegap: the MCP server at `https://mcp.edgegap.com/mcp`. Its `edgegap-fal` skill holds this
    workflow, the server templates, the matchmaker config and the tests.

## Step 1: Build the game as a graybox, rules in their own file

Ask the agent for the game with plain shapes first, and say where the rules live. This is the one
decision that makes the multiplayer step easy:

> Build a 3D browser game with Three.js (no build step, ES modules). Put every rule in
> `client/rules.js`: no `window`, `document`, WebGL, audio or timers in that file. It exports
> `createWorld()`, `addPlayer(world, id, name, isBot)`, `removePlayer(world, id)`,
> `setInput(world, id, input)` with plain numbers and booleans, `step(world, dt)` that returns a
> list of events, and `botInput(world, id)` that reads only positions. Characters collide as
> circles and obstacles as boxes, never as meshes. `client/render.js` draws a plain view object
> and `client/main.js` runs the solo game against bots. Every model, texture and sound is optional
> and listed in `client/assets.js`: draw a simple shape when an entry is empty.

Check it: `npm run client`, open `http://localhost:8080`, **Play vs bots**. And
`grep -nE "window|document|canvas|setTimeout|setInterval|requestAnimationFrame" client/rules.js`
prints nothing.

Pick a game that fits the network: pushing, carrying, a bit of slide and slow projectiles feel
fine without client prediction. Precise platforming and instant-hit aiming don't.

## Step 2: Generate the assets with fal

![Character concepts generated with fal](docs/images/concepts.jpg)

Have the agent run fal for you. For each character: one concept image, then image-to-3D with
rigging, which returns the skinned model plus walk and run clips.

```bash
bash art/gen-concepts.sh      # 4 character images (fal-ai/nano-banana-2)
bash art/gen-props.sh         # relic, pillar, pedestal, floor
bash art/gen-sfx.sh           # 5 sounds (elevenlabs/sound-effects/v3)
# each concept -> meshy/v7.1/image-to-3d (PROMPTS.md), then:
python art/fetch.py raider-blue && bash art/build.sh raider-blue
```

Then list the files in `client/assets.js`. What made it work:

- **Ask for an A-pose, separated limbs and empty hands** in the concept image, or the auto-rig fails
  or bends the wrong parts.
- **Never size the game to a model.** The renderer scales each model to a height in world units and
  measures the skinned vertices to do it: a rigged GLB carries its own node scale (Meshy's armature
  is 0.01), so a plain bounding box is 100 times off.
- **Clips can come as separate files.** Meshy returns walk and run as small armature-only GLBs; the
  loader applies them to the rigged model because the bone names match.
- **Shrink before you ship.** `art/build.sh` turns each 3.5 MB model into about 1.3 MB (1024 px WebP
  texture). The whole `client/assets/` folder is 7 MB.
- **Keep the prompts** ([PROMPTS.md](PROMPTS.md)), so you can regenerate one asset in the same style.

## Step 3: Add the server and Find match

The server is four template files from the `edgegap-threejs` skill (`server/main.js`, `room.js`,
`edgegap.js`, `util.js`) plus [`server/game.js`](server/game.js), 70 lines that wrap `rules.js`:
it clamps every input, runs the bots, steps the world and sends rounded positions 20 times a
second. The page gets **Find match** ([`client/online.js`](client/online.js), the Edgegap JS SDK)
and draws server snapshots with the same renderer as solo play.

```bash
npm install
npm run test:local      # two headless players play a full match on a local server: PASS
npm run server          # then open the page and click "Local server :7777" in two tabs
```

## Step 4: Image, app version, matchmaker (Set up with the API)

One script does every account step with the Edgegap API (v3), no dashboard needed. Create an API
token (Edgegap dashboard > Account > API tokens), then:

```bash
export EDGEGAP_API_TOKEN="token <your API token>"
```

```bash
node scripts/edgegap-setup.mjs --origin https://<user>.github.io
```

PowerShell: `$env:EDGEGAP_API_TOKEN = "token <your API token>"`, then the same `node` command. The
script creates your container registry if needed, builds the server image, pushes it with
short-lived credentials (deleted right after the push), creates the app `relic-rumble` and a
version named with a UTC timestamp (port 7777 WS named `gameport` with TLS Upgrade on, 256 vCPU
units, 512 MB, restart policy `never`, max duration 30 minutes, env `EMPTY_TIMEOUT_S=15`,
`FIRST_JOIN_TIMEOUT_S=60`, `RESULTS_SECONDS=8`, `IDLE_TIMEOUT_S=75`), then creates and starts a free
matchmaker from [`matchmaker/rumble.json`](matchmaker/rumble.json) and prints its URL and token.
`--origin` adds the origin that serves your page to `allowed_cors_origins` (`http://localhost:8080`
is already there). It is idempotent: it reuses the registry, the app and a matchmaker with the same
`--name` (default `relic-rumble`). Other options: `--app`, `--version <tag>`, `--skip-image` (reuse
`--version`, no Docker), `--delete` (stop and remove the matchmaker). It needs Node.js 22 and Docker.

Copy the printed URL and token into `client/config.local.js` (git-ignored, same shape as
`client/config.js`) and serve `client/` as in Step 3. The token is the matchmaker's client token,
made to ship in game pages.

### The same steps with curl

`$EDGEGAP_API_TOKEN` holds `token <your API token>`; `<tag>` is a UTC timestamp such as `20261217-1530`.

1. **Registry** (idempotent, no body; returns `registry_host` and `project`):

   ```bash
   curl -X POST https://api.edgegap.com/v3/container-registry -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

2. **Short-lived credentials** (returns `id`, `username`, `secret`), then log in, build, push, and delete them:

   ```bash
   curl -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"label":"relic-rumble"}'
   ```

   ```bash
   echo "<secret>" | docker login registry.edgegap.com --username "<username>" --password-stdin
   ```

   ```bash
   docker build --platform linux/amd64 -f server/Dockerfile -t registry.edgegap.com/<project>/relic-rumble:<tag> . && docker push registry.edgegap.com/<project>/relic-rumble:<tag>
   ```

   ```bash
   curl -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

3. **App and version**:

   ```bash
   curl -X POST https://api.edgegap.com/v1/app -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"name":"relic-rumble","is_active":true,"image":"iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg=="}'
   ```

   ```bash
   curl -X POST https://api.edgegap.com/v1/app/relic-rumble/version -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"name":"<tag>","is_active":true,"docker_repository":"registry.edgegap.com","registry_profile":"Edgegap","docker_image":"<project>/relic-rumble","docker_tag":"<tag>","req_cpu":256,"req_memory":512,"req_video":0,"max_duration":30,"restart_policy":"never","ports":[{"name":"gameport","port":7777,"protocol":"WS","to_check":true,"tls_upgrade":true}],"envs":[{"key":"EMPTY_TIMEOUT_S","value":"15","is_hidden":false},{"key":"FIRST_JOIN_TIMEOUT_S","value":"60","is_hidden":false},{"key":"RESULTS_SECONDS","value":"8","is_hidden":false},{"key":"IDLE_TIMEOUT_S","value":"75","is_hidden":false}]}'
   ```

4. **Matchmaker**: set `profiles.rumble.application.version` in `matchmaker/rumble.json` to `<tag>` (and add your page's origin to `allowed_cors_origins`), then create the instance with that file as `config`, start it, and read its URL and token:

   ```bash
   curl -X POST https://api.edgegap.com/v3/managed-services/matchmaking/instances -H "Authorization: $EDGEGAP_API_TOKEN" -H "Content-Type: application/json" -d '{"name":"relic-rumble","config":<contents of matchmaker/rumble.json>,"tier":"free","location":null,"service_version":"3.3.3"}'
   ```

   ```bash
   curl -X POST https://api.edgegap.com/v3/managed-services/matchmaking/instances/<id>/start -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

   ```bash
   curl https://api.edgegap.com/v3/managed-services/matchmaking/instances/<id>/access -H "Authorization: $EDGEGAP_API_TOKEN"
   ```

Prefer the dashboard? Container Registry, Applications and Matchmakers there offer the same steps.

The matchmaker Auth Token is a client token, made to ship in game pages. Never put your Edgegap
API token in the page, the repo or the image.

## Step 5: Prove it, then clean up

```bash
MM_URL=<printed URL> MM_TOKEN=<printed token> node tests/e2e.mjs rumble 2
```

Both players must land on one deployment, see a result, and the deployment must stop itself. Then
open the page in two tabs and click **Find match** in both within 20 seconds.

When you are done: stop or delete the matchmaker (the free tier stops it after about 3 hours
anyway) and check that no deployment of yours is still running.

## Files

| Path | What it is |
|---|---|
| `client/rules.js` | The rules, shared by the page and the server |
| `client/render.js`, `client/assets.js` | Three.js view; the list of fal assets, all optional |
| `client/main.js`, `client/online.js`, `client/net.js` | Page, Find match, WebSocket |
| `client/assets/` | The fal assets the page loads |
| `server/` | Node.js match server and its Dockerfile |
| `tests/` | Local match test and matchmaker end-to-end test |
| `art/` | fal scripts, concept images |
| `matchmaker/rumble.json` | Matchmaker config template |
| `scripts/edgegap-setup.mjs` | Registry, image, app version and matchmaker from the Edgegap API |

## Licence

Code: MIT. The models, images and sounds in `client/assets/` and `art/` were generated with fal.ai
for this sample; check fal's and each model's terms before reusing them in a product.
