# Scout

Give the iRobot Create 2 a mission, such as "find the red backpack", and it looks for it in short,
slow steps. Each step, a vision model looks at the picture from the camera on the robot's front and
picks the next move from a short list of seven. Scout runs that move itself, inside the robot's
limits, then looks again. When the item is in front of it, the robot stops, plays a short tune and
shows DONE on its display.

**Preview: tested only with a stand-in model and a simulated Create 2. It has not yet run on a real
robot.** See "What was tested".

## What it runs on

- The iRobot Create 2, with its USB serial cable.
- A camera, which it needs. See "Where the camera goes".
- An OpenRouter key. OpenRouter bills you for each step. See "What it costs".
- The Mac riding on the robot, strapped down (a 13 or 14 inch laptop fits). Not on a table with a
  long cable: see "Where the camera goes" for why.

## How it works

1. The robot is stopped. Scout takes the newest camera picture.
2. It sends the picture, the mission and the last three steps to the model through OpenRouter.
   While the model thinks, the robot stays still and the log says "Looking...".
3. The model answers with one of these, and nothing else:

   | Answer | What Scout does |
   |---|---|
   | `forward_short` | drives 0.25 m forward |
   | `forward_long` | drives 0.5 m forward |
   | `back` | drives 0.1 m backward, only right after a bump; at any other time it isn't done |
   | `turn_left_30`, `turn_right_30` | turns 30 degrees on the spot |
   | `turn_left_90`, `turn_right_90` | turns 90 degrees on the spot |
   | `found` | stops, plays a tune, shows DONE, and ends |
   | `give_up` | stops and ends |

4. Scout drives at 0.12 m/s or turns at 0.6 rad/s, measuring the move with the wheel encoders,
   stops, waits half a second, and goes back to step 1.

One mission per run: when a mission ends, for any reason, the run ends. Click Run again for the
next one. A mission typed while one is under way replaces it after the step under way.

The model never sends a speed, a distance or an angle: it picks a name from the list. Scout
says what the model sees in the log, speaks the model's short sentence through the Mac's voice,
and beeps on the robot at each step.

Default model: `anthropic/claude-opus-5.5` at reasoning effort `low`. If it fails or times out,
Scout asks `anthropic/claude-haiku-5.5` once.

## What it costs

Before each step Scout holds back the most that step could cost: a full prompt and picture in
(4,000 tokens) and a full answer out (3,000 tokens) from Opus, then the same from Haiku if Opus
fails. Opus is priced at OpenRouter's list as of 2026-10-30 ($4 and $20 per million tokens in and
out; the engine's own price table has no Opus, so check the live price), Haiku at the engine's
table ($0.10 and $0.50). That is **at most about $0.08 per step**. Each run has a model budget of
**$2.00** by default (`max_cost_usd`), so at that worst case a run covers at least 25 model calls:
about 25 steps, one whole mission (an answer Scout can't use costs a second call).

What a step really costs is likely much less, but it has **not been measured**: the step lines in
the log show OpenRouter's own figure once Scout runs for real. Give the key a credit limit.

## The rails

- **Slow and short.** Every drive is 0.12 m/s and every turn 0.6 rad/s (the robot can do 0.5 m/s
  and 4.25 rad/s). Scout refuses to send anything over 0.15 m/s or 0.8 rad/s. No move is longer
  than 0.5 m by the wheel odometry, and no drive runs long enough to go past 0.55 m at its speed,
  even if the odometry is wrong.
- **Backing up is blind**, because the camera faces forward and the cliff sensors are on the
  front half. So `back` is 0.1 m and runs only right after a bump; otherwise Scout doesn't do it
  and tells the model.
- **A leash.** No drive may end more than 1.2 m from where the run started, by the wheel
  odometry. A new mission during the run doesn't move that point. The model is told when a move
  was refused for that.
- **Each move has a time limit**: 1.5 times its expected time plus 0.5 s, and for a drive at most
  4.3 s (3.6 s for 0.25 m, 4.3 s for 0.5 m). A separate guard stops the wheels if a move runs past
  its limit: a turn a second later, a drive before it could reach 0.55 m.
- **Odometry it can't trust stops it.** Out of date (the robot's process stopped sending it) or not
  a number: the wheels stop and the mission ends.
- **Budgets.** A mission ends after 25 steps or 4 minutes. A run ends after 15 minutes. Model
  spend per run is capped at $2.00 by default. Before each step Scout holds back the most that step
  could cost, and counts every attempt that may have been charged, so a run never goes past its cap.
- **No dithering.** A fourth turn in a row with no forward move ends the mission.
- **Unknown answers stop it.** An answer that isn't one of the nine gets one retry, with the
  robot still. A second one ends the mission: "I couldn't decide, so I'm not moving." A refusal, a
  network or model failure, a missing camera picture, or a model that takes over a minute also
  ends it, and Scout says why.
- **Blocked means stop.** A move that ends by its time limit with less than half of its way done
  ends the mission: something is in the way, or the robot's own safety stop fired.
- **Battery.** Scout won't start below 20%.
- **Stop** in the window, or Ctrl+C in a terminal, stops the wheels at once. Typing `stop` stops
  the wheels and ends the whole run, like any other end of a mission (one mission per run).

## Safe mode and the bumpers

The engine always runs the Create 2 in **Safe mode**. In Safe mode the robot's own firmware stops
both wheels at a **cliff** (a drop such as a stair), on a **wheel drop** (the robot lifted), or
on the **charger**, and the robot drops to Passive mode. **A bump does not stop it**: the bumper
is only a switch, and the robot keeps pushing until it is told to stop.

The engine (0.5.3) passes the robot's sensors to the app, so Scout says "Bumpers: readable" at the
start, and then:

- on a bump it stops at once, backs off 10 cm, and tells the model next step. Three bumps end
  the mission. It won't drive forward while the bumper is pressed;
- at a cliff or a wheel drop it ends the mission without driving again;
- it won't drive at all unless the robot is in Safe mode (on the charger, for example).

On an engine that doesn't pass the sensors, the log says "Bumpers: this engine doesn't pass them"
instead, and Scout relies on Safe mode, the low speed and the short moves: a forward move into a
wall pushes for at most its time limit (up to 4.3 s at 0.12 m/s), then Scout stops it and ends the
mission because the move fell short.

## Where the camera goes

Tape a USB webcam **low on the front of the robot, facing straight ahead**, level, centred, with
its cable taped down so it can't reach the wheels. Low matters: the model judges distance from
the picture, and a camera close to the floor sees what the robot would hit. The Mac's own
camera, with the Mac strapped on top and the lid upright, also works, but it sees over low
things.

**Ride the Mac on the robot, with no cable to a table.** The Create 2 has no command timeout: if
the serial cable is pulled out, the robot can't hear the stop, and it keeps the last drive command
until it hits something or Safe mode stops it at a drop. Strapped on top, the Mac and the robot
move together and nothing can pull the cable.

## Use it from Robot App Store

1. **The key.** Create an OpenRouter key with a credit limit of $10 to $20. In Robot App Store,
   Settings, API keys: add it, and pick it for Scout's "model" slot. Robot App Store keeps the key
   in the computer's secret store and gives it only to the apps you pick it for. Scout keeps it in
   memory, never logs it, and it never goes into the app's package.
2. **The robot.** My robots: add the Create 2 (Plugged in with USB, `/dev/cu.usbserial-...`,
   Create 2). Under Cameras, pick the webcam for Scout's `front_cam`, and check the preview shows
   the floor ahead.
3. **Install Scout** from the store.
4. **Run.** Choose the Create 2 and click Run. When the log says "Waiting for a mission", type one,
   for example `find the red backpack`. A new mission typed during a run replaces the old one
   after the step under way. Keep a hand near Stop.

The log shows one line per step, for example (the format only; these numbers are not measured):

```
step 2 | model anthropic/claude-opus-5.5 | 6.1 s | 1,412 in / 803 out tokens | ~$0.022 | sees: A chair on the left, a door ahead. | action: turn_left_30 | says: "Let me look left."
```

## Use it from a terminal

```bash
monorobot pull grand-wizard-create/scout
monorobot robot bind irobot_create2 --kwarg port=/dev/cu.usbserial-<id>
export OPENROUTER_API_KEY=...        # your key; never written to the app's folder
monorobot start scout
```

`monorobot start` gives the exported key to Scout's "model" slot. When the log says "Waiting for a
mission", save a mission in `request.txt` in the app's data folder (the log says where).
Saving it again during the mission replaces the mission. A `request.txt` already there when Scout
starts is not read.

`robot.yaml` opens camera 0 as `front_cam`, which is often the Mac's own. To pick the webcam, give
its number from `monorobot device scan` in a run settings file, for example `create2.yaml`, and
start with `monorobot start scout --binding create2.yaml`:

```yaml
robots:
  irobot_create2:
    kwargs: {port: /dev/cu.usbserial-<id>}
devices:
  front_cam:
    kwargs: {device_index: 1}
```

Don't edit the app's own `robot.yaml`: an update replaces it.

## Stop it

In Robot App Store, click Stop (or press Space or Esc): the wheels stop at once and nothing the
app sends after that moves the robot. In a terminal, press Ctrl+C: the wheels stop and the app
ends. Typing `stop` stops the wheels and ends the whole run, not just the mission: Scout does one
mission per run, so it is like any other end. The log says "You typed stop. Scout does one mission
per run, so the run is over." If
anything looks wrong, press Stop first. If the robot still moves (the cable came out, say), pick
it up: its wheels drop and Safe mode stops them.

## Settings (optional)

`settings.json` in the app's data folder, every key optional. In Robot App Store that is
`~/.monorobot/data/scout/settings.json`. From a terminal it is `data/settings.json` in the app's
folder (the "Waiting for a mission" line shows the folder), and an update replaces it. The two are
separate.

```json
{"model": "anthropic/claude-opus-5.5", "fallback_model": "anthropic/claude-haiku-5.5",
 "effort": "low", "max_cost_usd": 2.0, "speak": true}
```

`effort` is `low`, `medium` or `high`. `max_cost_usd` is at most 20. A bad value is ignored with a
warning. There is no `mission` setting: Scout never drives until you type a mission (from a
terminal, save one in `request.txt`). An old `settings.json` that still has `mission` is ignored
for that key, and the log says to type the mission instead. If the pauses
are too long, try `"model": "anthropic/claude-haiku-5.5"`. A model Scout's own price table doesn't
list is priced at $10 and $50 per million tokens, so Scout holds back more for each step.

`SCOUT_OPENROUTER_URL` is a test hook only, for Scout's own tests: Scout honours it only for a
loopback `http://` address (a stand-in server on this Mac) and ignores anything else. Robot App
Store never passes it to an app.

## Desk checklist (first time on the robot)

1. Clear a circle of floor 1.5 m in radius around where the robot starts, with no stairs or drops
   within 2 m. Why: Scout ends every drive within 1.2 m of the start by the wheel odometry, the
   robot is 0.34 m wide, and odometry drifts, more on turns. Take the robot off its charger.
2. Check the battery is charged (Scout refuses below 20%).
3. Strap the Mac on top: no cable to a table (see "Where the camera goes"). Tape the webcam low
   on the front, facing forward, level. Tape the cables away from the wheels.
4. Plug the serial cable into the robot's round port and the Mac. Press the robot's power
   button.
5. In the window: My robots, add the Create 2 on `/dev/cu.usbserial-...`. Cameras: pick the
   webcam. The preview shows the floor ahead.
6. Settings, API keys: your OpenRouter key is picked for Scout's "model" slot.
7. Put a big, colourful target (the red backpack) on the floor about 1.3 m straight ahead.
8. Run, hand near Stop. In the log, check in order: "Battery N%.", "Bumpers: readable",
   "Model anthropic/claude-opus-5.5 at effort low", "OpenRouter key works..." (if it says no credit
   limit is set, stop and set one first), "Waiting for a mission". Wait 10 seconds: nothing moves
   until you type a mission. Type `find the red backpack`,
   then check "Mission: ...", "step 1 | Looking...", then a step line, a beep and one short move.
9. Check one move with a tape measure: after `forward_short` the log says "drove 0.25 m" and the
   robot moved about 25 cm; after a 90 degree turn it faces about 90 degrees away. Note any
   difference.
10. Press Stop during a move: the wheels stop at once. Run again and press Stop during
    "Looking...": the run ends and nothing moves. Run again and type `stop` during a move: the
    wheels stop and the whole run ends ("You typed stop. Scout does one mission per run, so the
    run is over."). Click Run again for the next mission.
11. Let a mission run to the end. Write down the steps it took, whether it found the target, the
    seconds per step and the cost per step from the step lines.
12. Then put the target to the side, then behind the robot, so it has to turn to find it. Keep
    it within about 1.3 m of the start: Scout won't drive further.
13. Press the front bumper by hand during a forward move: the robot stops and backs off 10 cm.

## What was tested

All on a Mac, on 2026-12-14, with engine 0.5.3 and no camera, no microphone, no real robot and no
real model:

- The tests run Scout on a simulated Create 2 (a small 2D simulator shaped like the engine's Create
  2, with walls, boxes, bumpers and cliffs), and on the engine's real Create 2 driver talking to a
  fake robot on a pseudo-terminal, in Scout's own process and through `monorobot start`. Pictures
  are drawn. The model is a scripted stand-in, or a stand-in OpenRouter on this computer, so no
  real model was called.
- They cover every move and its caps, the leash, the time limits and the guard, the bump and cliff
  stops, the step, time, turn and money budgets, answers it can't use, a model that fails or never
  answers, Stop and Ctrl+C during a move and while the model thinks, typed missions and typed
  `stop`, no drive before a mission is typed (an old `mission` setting is ignored), `request.txt`
  in a terminal, the key from the "model" slot, and the built package.
- **It has not yet run on a real Create 2**, with a real camera, or with a real model call. How
  long a step takes, what it really costs, and how often it finds the target are not measured yet.

## Honest description

> "A frontier vision model, picked through OpenRouter with the user's own key, looks at the
> camera picture and the mission and picks the next move from seven short moves the app
> defines. The app runs every move, slowly, inside the robot's limits, and looks again after
> each one. The robot stops itself at edges."

Say the numbers you measured: seconds per step, cost per step, and how many missions found the
target. Don't say "autonomous navigation", "mapping", "zero-shot robot control", "end-to-end",
"the model controls the motors", or "safe around people": name the rails instead.

## Limits

- **Not yet run on a real Create 2.** Everything above was tested with stand-ins and simulation
  only.
- One picture per step, no map, and only the last three steps remembered. It can miss things
  behind it or get lost. A large, colourful target about 1 m away works best.
- It stops to think every step: seconds each (not measured yet). Say "it stops to think" up front.
- Odometry comes from the wheels alone and drifts, more on turns. The 1.2 m leash is by
  odometry, not a fence, so the target has to be close.
- It can't back up except right after a bump, so in a corner it turns.
- The camera sees only what is ahead, and a dark or blurry picture makes poor choices.
- Each picture goes to OpenRouter and the model provider. The model is told to say only "a
  person" about people; a model can still get that wrong. Don't run it where people haven't
  agreed to be filmed.
- Speaking needs macOS (`/usr/bin/say`); elsewhere it only logs.
- The cost line is OpenRouter's own figure when it sends one, else an estimate from the token
  counts.

## License

Apache License 2.0. See `LICENSE`.
