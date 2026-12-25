# INKD Engine showcase

**INKD** is a game engine and creative studio where people and AI agents can build a game together, play it, and check each other’s work in the same editor.

[Cinder Relay](#cinder-relay) · [INKD Atlas](#inkd-atlas) · [Last Train](#last-train) · [The Last Show](#the-last-show) · [Persistent Worlds](#persistent-worlds) · [Verified Generation](#verified-generation) · [Puzzle Intelligence](#puzzle-intelligence) · [Living Prefabs](#living-prefabs) · [What If Director](#what-if-director) · [Interactive Score](#interactive-score) · [Living Replay](#living-replay) · [Boombox and UMBRA](#games-made-with-the-engine) · [Studio v2](#studio-v2) · [Modeling](#3d-modeling-inside-the-engine) · [Playtesting](#navigation-mechanics-and-automatic-playtesting) · [Status](#status)

## Cinder Relay

One city, nine districts, eight Wardens and a Regent. Cut through the crews in the streets, climb from the lower roads to the rooftops and take the city back.

[![A slow flight over each of the nine districts, with a street fight in every one](images/cinder-relay/relay-city.gif)](videos/cinder-relay-city.mp4?raw=true)

[Watch the city](videos/cinder-relay-city.mp4?raw=true) · 31 seconds · silent · 720p · 30 fps

The whole city is in the game now. Every district has its own streets, roofs, tunnels, bridges and lifts, and its own color.

| Kiln Nine | Tide Lock | Relay Spire |
| --- | --- | --- |
| [![Four tall chimneys over the brick workshops of Kiln Nine](images/cinder-relay/kiln-nine.jpg)](images/cinder-relay/kiln-nine.jpg) | [![A canal runs between the roofs of Tide Lock](images/cinder-relay/tide-lock.jpg)](images/cinder-relay/tide-lock.jpg) | [![A long bridge joins two lit towers in Relay Spire](images/cinder-relay/relay-spire.jpg)](images/cinder-relay/relay-spire.jpg) |

| Ash Express | Frost Line | Ghost Mill |
| --- | --- | --- |
| [![Red carriage roofs in the rail yards of Ash Express](images/cinder-relay/ash-express.jpg)](images/cinder-relay/ash-express.jpg) | [![Snow on every roof and road of Frost Line](images/cinder-relay/frost-line.jpg)](images/cinder-relay/frost-line.jpg) | [![Long mill roofs with rows of skylights in Ghost Mill](images/cinder-relay/ghost-mill.jpg)](images/cinder-relay/ghost-mill.jpg) |

| Red Orbit | Gold Vault | Black Start |
| --- | --- | --- |
| [![A rocket on its round launch pad in Red Orbit](images/cinder-relay/red-orbit.jpg)](images/cinder-relay/red-orbit.jpg) | [![Golden roofs and green courtyards in Gold Vault](images/cinder-relay/gold-vault.jpg)](images/cinder-relay/gold-vault.jpg) | [![The fortress of Black Start behind its wall of red banners](images/cinder-relay/black-start.jpg)](images/cinder-relay/black-start.jpg) |

### On the street

[![The Runner on Counting Street in Gold Vault, with a workshop, a tram and the radar in view](images/cinder-relay/on-the-street.jpg)](images/cinder-relay/on-the-street.jpg)

The Runner carries a blade and a cannon. The bar at the top names the next job, the arrows on the ground show the way and the radar shows who is near.

| Two at once in Relay Spire | Inside the fortress |
| --- | --- |
| [![The blade leaves a blue arc between two enemies in Relay Spire](images/cinder-relay/fight-relay-spire.jpg)](images/cinder-relay/fight-relay-spire.jpg) | [![The Runner strikes in the middle of a crew in Black Start](images/cinder-relay/fight-black-start.jpg)](images/cinder-relay/fight-black-start.jpg) |

| Frost Line | Red Orbit |
| --- | --- |
| [![A fight on a wooden walkway between snowbanks](images/cinder-relay/fight-frost-line.jpg)](images/cinder-relay/fight-frost-line.jpg) | [![A fight beside the red and white posts of Red Orbit](images/cinder-relay/fight-red-orbit.jpg)](images/cinder-relay/fight-red-orbit.jpg) |

The same main road, nine times:

[![The main street of each of the nine districts from the game camera](images/cinder-relay/nine-streets.jpg)](images/cinder-relay/nine-streets.jpg)

A scripted test player with extra armor has finished all nine districts. Playing it by hand, sound and difficulty are still to be checked. The missions of Kiln Nine are rebuilt as events with their own machines. The other eight districts come next. The playable build stays local.

## INKD Atlas

Atlas is where the city of [Cinder Relay](#cinder-relay) was planned. You draw a world on a map, walk through it, plan its missions and scenes, and find out what doesn't work before you build it.

[![Relay City on the map: nine districts around the dark square of Black Start](images/atlas/city.jpg)](images/atlas/city.jpg)

This is Relay City on the map. You start with the whole city and go down to a single street, one level at a time: rooftops, upper city, street and underground. Some places are left out of these pictures so the game keeps its secrets.

### From the map to the game

The plan and the 3D view sit side by side. The streets, buildings, bridges, stairs and lifts in the game come from this map.

| On the map | In the game |
| --- | --- |
| [![Tide Lock on the plan and in 3D, with its canals and the main route](images/atlas/tide-lock-plan.jpg)](images/atlas/tide-lock-plan.jpg) | [![Tide Lock in the game, with a canal between the roofs](images/cinder-relay/tide-lock.jpg)](images/cinder-relay/tide-lock.jpg) |
| [![Red Orbit on the plan and in 3D, with its round launch pad](images/atlas/red-orbit-plan.jpg)](images/atlas/red-orbit-plan.jpg) | [![Red Orbit in the game, with the rocket on its pad](images/cinder-relay/red-orbit.jpg)](images/cinder-relay/red-orbit.jpg) |

### Plan a scene

[![A scene plays in Atlas: the plan with every camera on the left, the view through the camera on the right, the shots and lines below](images/atlas/scene.gif)](videos/atlas-scene.mp4?raw=true)

[Watch the scene](videos/atlas-scene.mp4?raw=true) · 16 seconds · silent · 720p · 24 fps

Every camera has its place on the plan. You look through it on the right, and the shots, lines, sounds and music run along the bottom.

[![The Runner stands at the shift board with a round handle on every joint](images/atlas/posing.jpg)](images/atlas/posing.jpg)

Pull a hand, a foot or the hips to pose somebody, or start from a ready pose. Knees and elbows stop where they should.

### Plan a mission

[![The mission Break the slag: a cooling blower, two valves, a tank and three enemies on the plan and in 3D](images/atlas/mission.jpg)](images/atlas/mission.jpg)

A mission is a machine with a problem. The map shows what each part does, and which enemy guards it, repairs it or breaks it.

| While the Warden rules | After people come back |
| --- | --- |
| [![Kiln Nine while its Warden rules](images/atlas/occupied.jpg)](images/atlas/occupied.jpg) | [![Kiln Nine after people have come back](images/atlas/restored.jpg)](images/atlas/restored.jpg) |

Every district is planned for both. Most enemies leave, and people, shops and rides return.

### Find what's broken

[![An office tower with three red warnings: the pass is missing, so the files and the helipad stay locked away](images/atlas/checks.jpg)](images/atlas/checks.jpg)

Atlas walks the map for you. Here the pass was deleted on purpose, so it says which room stays locked and where the route stops.

### Start with something else

| An open-world city | A racing circuit |
| --- | --- |
| [![A small open-world city with three districts, flat and in 3D](images/atlas/open-world.jpg)](images/atlas/open-world.jpg) | [![A racing circuit from above and in 3D](images/atlas/racing.jpg)](images/atlas/racing.jpg) |

There are ready-made starts for arenas, dungeons, platformers, buildings, battlefields and more.

Atlas plans and checks. How a level feels still has to be played in the game. Atlas is a private tool and there is no download.

## Last Train

Boombox has eight seconds to catch the last train to Skyline. Run across both gold rings to call the train. When the doors slide open, the departure board starts counting down.

[![Boombox lights the platform and catches the train to Skyline](images/last-train/play/last-train.gif)](videos/last-train.mp4?raw=true)

[Watch with sound](videos/last-train.mp4?raw=true) · 15.6 seconds · 720p · 30 fps · [Hear the missed train](videos/last-train-miss.m4a?raw=true)

The first ring brings in a drum beat. Board in time and a bell melody takes over. Stay on the platform and the rhythm falls away after three warning ticks. The lights follow the same 96 BPM pulse. The video pairs Studio gameplay with a mix built from that run’s music changes and sound cues.

[![Boombox runs toward the door as the melody enters](images/last-train/r11/boarding.png)](videos/last-train.mp4?raw=true)

In the playable build, use **A/D** or **←/→** to move. Return to the center ring and press **E** or **Enter** to board. **R** starts another run. We tested the sequence in Studio v2 and the standalone web and Windows players. The gallery includes the video, audio and stills. The playable builds stay local.

### R17 · Cinematic Midnight

[![Boombox turns toward the open train under the glowing departure board](images/last-train/r17/boarding.png)](images/last-train/r17/cinematic-midnight.mp4?raw=true)

[Watch the train leave](images/last-train/r17/cinematic-midnight.mp4?raw=true) · 12 seconds · silent · 720p

Watch the skyline behind Boombox as the camera moves in. The focus follows him through the doors, the light adjusts to the carriage and the outer edges of the picture soften with the departing train. The board stays clear above the motion.

| [Rain Midnight](images/last-train/r17/rain-control.png) | [Cinematic Midnight](images/last-train/r17/start.png) |
| --- | --- |
| ![Rain on the platform](images/last-train/r17/rain-control.png) | ![The same view with tracked focus and exposure](images/last-train/r17/start.png) |

[Arrival](images/last-train/r17/arrival.png) · [Open doors](images/last-train/r17/open.png) · [Inside](images/last-train/r17/inside.png) · [Doors closed](images/last-train/r17/closed.png) · [Departure](images/last-train/r17/departure.png) · [Pull-away](images/last-train/r17/pull-away.png)

Cinematic Midnight is optional. Studio held 16.7 ms median frame time on the T600. Web p95 rose from 33.6 to 50.1 ms on Intel UHD, and extended player tests exposed audio restarts during stalls. Performance qualification remains open.

### R16 · Rain Midnight

[![Rain glints in the light from the carriage doors](images/last-train/r16/open.png)](images/last-train/r16/rain-midnight.mp4?raw=true)

[Watch the 9-second gameplay clip · 720p · silent](images/last-train/r16/rain-midnight.mp4?raw=true)

The skyline fades into mist behind the tracks. As the train arrives, it hides the fog behind it and pushes into the steam along the platform. Watch the rain brighten in the doorway as Boombox boards.

| Before arrival | Approaching through mist | All aboard |
| --- | --- | --- |
| [![Waiting at the station](images/last-train/r16/start.png)](images/last-train/r16/start.png) | [![Approach](images/last-train/r16/arrival.png)](images/last-train/r16/arrival.png) | [![Boarding](images/last-train/r16/turn.png)](images/last-train/r16/turn.png) |

Compare [Wet Midnight](images/last-train/r16/wet-control.png) with [Rain Midnight](images/last-train/r16/open.png) from the same camera. Both use the same animated reflection and shorter carriage shadows. [Running](images/last-train/r16/running.png) · [At the door](images/last-train/r16/boarding.png) · [Inside](images/last-train/r16/inside.png)

### R15 · Wet Midnight

[![Boombox’s yellow eyes, train doors and departure board reflected in the wet tiles](images/last-train/r15/open.png)](images/last-train/r15/open.png)

Watch the floor under Boombox. His red case turns sideways as he runs, then faces the carriage when he boards. The same animated model drives the reflection. The platform picks up the arriving train and live sign, while the windows catch strips of light from the canopy.

| Crossing the platform | Train arriving | Boarding |
| --- | --- | --- |
| [![Running reflection](images/last-train/r15/running.png)](images/last-train/r15/running.png) | [![Arrival](images/last-train/r15/arrival.png)](images/last-train/r15/arrival.png) | [![Boarding](images/last-train/r15/boarding.png)](images/last-train/r15/boarding.png) |

[![The carriage shades both sides of the dry platform as light reaches through the open doors](images/last-train/r15/shadows.png)](images/last-train/r15/shadows.png)

The carriage body and sliding doors now cast shorter shadows under the canopy. Compare the [same boarding moment on wet tiles](images/last-train/r15/wet-turn.png).

Wet Midnight is optional. The original video above and the lighting study below use the dry platform. [See the wet station before arrival](images/last-train/r15/start.png) or [look back from inside the carriage](images/last-train/r15/inside.png).

### R14 · Advanced Lighting

[![Warm carriage light reaches the platform as Boombox boards](images/last-train/r14/boarding.png)](images/last-train/r14/boarding.png)

The canopy casts cool pools of light across the tiles. As the doors slide apart, warm light reaches across the threshold. Follow the shadow under Boombox as he steps inside.

| Waiting for the train | Doors open |
| --- | --- |
| [![Blue light across the waiting area](images/last-train/r14/start.png)](images/last-train/r14/start.png) | [![Amber light spilling onto the center tiles](images/last-train/r14/open.png)](images/last-train/r14/open.png) |

[![Boombox in the lit carriage](images/last-train/r14/inside.png)](images/last-train/r14/inside.png)

These Studio v2 gameplay frames show the lighting update. The movie above shows the earlier version.

### R13 · Material Intelligence

[![The open train seen across the tiled platform](images/last-train/r13/open.png)](images/last-train/r13/open.png)

Follow the light across the tiled platform to the train. The canopy glints off the coated doors and aluminum trim. Grain runs along the wooden bench, while rubber seals frame the recessed glass.

| Waiting on the platform | Crossing the threshold |
| --- | --- |
| [![Light on tile and concrete](images/last-train/r13/start.png)](images/last-train/r13/start.png) | [![Moving shadow under Boombox](images/last-train/r13/boarding.png)](images/last-train/r13/boarding.png) |

[![Inside the carriage with sealed windows, wood grain and a ribbed floor](images/last-train/r13/inside.png)](images/last-train/r13/inside.png)

These Studio v2 stills show the material update. The original movie and earlier benchmark frames preserve the previous look.

**R11 renderer benchmark**

We use Last Train to check whether renderer changes affect the game. We compare 11 moments from play and six lighting views, then alternate successful trips and missed trains through 120 resets in Studio. Watch the shadow under Boombox, the countdown over the doors and the light inside the moving carriage.

| Train arriving | Eight seconds to board |
| --- | --- |
| [![The train pulls up behind Boombox](images/last-train/r11/arrival.png)](images/last-train/r11/arrival.png) | [![The board shows the boarding key and countdown](images/last-train/play/open.png)](images/last-train/play/open.png) |
| **Departing for Skyline** | **Left on the platform** |
| [![The train leaves for Skyline](images/last-train/r11/departure.png)](images/last-train/r11/departure.png) | [![The train is gone and the board offers a retry](images/last-train/r11/missed.png)](images/last-train/r11/missed.png) |

### R12 reflections

The silver and gold spheres reflect the scene around them. Studio waits for the models to load, then captures all six directions at the same point in the water animation. The pond keeps moving during play. Refreshing the reflection picks up changes to the scene.

| Atmosphere Lab | Last Train with a local reflection probe |
| --- | --- |
| [![The spheres reflect the room beside Boombox and the pond](images/last-train/r12/probe-studio.png)](images/last-train/r12/probe-studio.png) | [![Boombox boards the train under the station lights](images/last-train/r12/probe-boarding.png)](images/last-train/r12/probe-boarding.png) |

The animated lab passed all 16 checks in three runs across Studio, web and Windows. The train on the right is a test copy. The playable game keeps its original lighting.

### Lighting studies

[![Boombox beneath the amber Last Train sign, with a full moon above the city](images/last-train/midnight.png)](images/last-train/midnight.png)

| Sunset | Silver |
| --- | --- |
| [![Low sunlight casts Boombox’s shadow across the platform tiles](images/last-train/sunset.png)](images/last-train/sunset.png) | [![The same view in black and white, with the handle and arms visible in the shadow](images/last-train/silver.png)](images/last-train/silver.png) |
| Follow the long shadow from Boombox’s shoes to the yellow line. | Take the color away and the lit windows still separate the towers. |

All three views use the same camera and station geometry. Open the [midnight close-up](images/last-train/midnight-detail.png) to see the light on the handle and speaker grilles, or [look inside Studio v2](images/last-train/studio.png) to see the set. These are stills from a lighting study captured in the engine.

## At a glance

| Dewdrop | Black Tide |
| --- | --- |
| [<img src="images/dewdrop/first-light.png" width="480" alt="A frog faces eight hops across the lily pads of First Light">](images/dewdrop/first-light.png)<br>Reach the gold flower in eight hops. | [<img src="images/black-tide/platform-09.png" width="480" alt="Drones hover over the rain-slick deck of Platform 09">](images/black-tide/platform-09.png)<br>Restore six relays on Platform 09. |

| Pinball Critical Impact | Scrapline |
| --- | --- |
| [<img src="images/pinball/neon-city.png" width="480" alt="The camera follows the ball toward three bright pink bumpers in Neon City">](images/pinball/neon-city.png)<br>Ride with the ball in Neon City. | [<img src="images/scrapline/the-yard.png" width="480" alt="Rook faces the first wave of robots among crates in the Yard">](images/scrapline/the-yard.png)<br>Survive three waves in the Yard. |

Dewdrop and Black Tide are running in their web players. Pinball and Scrapline are running in Studio v2. This repository shares **screenshots and short clips only**. All rights reserved.

## The Last Show

**A storm is coming. Where will the city hold its last concert?**

Start on a rooftop, restore power to the rescue lift and get relief supplies across the river. The road you leave open decides which stage hosts the show. Then choose what the bass powers.

[![The Skyline benefit show with the performer on the raised platform and the bass routed to Fly Solo](images/the-last-show/skyline.png)](images/the-last-show/skyline.png)

| Connect the rooftop | Rehearse the ending |
| --- | --- |
| [<img src="images/the-last-show/soundcheck.png" width="480" alt="The yellow courier starts beside a hint pad on a rooftop maze">](images/the-last-show/soundcheck.png)<br>The generator found a blocked route on step four. After repair, the courier cleared all 22 steps. | [<img src="images/the-last-show/rehearsal.png" width="480" alt="Two rehearsal displays beside the rescue elevator preview the solo and the walkway">](images/the-last-show/rehearsal.png)<br>The two displays replay the stage movements. Restore power and ride to the roof exit. |

| Drain the river early | Build a new road |
| --- | --- |
| [<img src="images/the-last-show/bridge.png" width="480" alt="A reading of 1.05 metres and an intact bridge after the surge">](images/the-last-show/bridge.png)<br>The north bridge survives. Send aid over it to reach Skyline. | [<img src="images/the-last-show/causeway.png" width="480" alt="The water rises to 3.05 metres, leaving the new southern road open">](images/the-last-show/causeway.png)<br>The bridge washes out. Cross the causeway to reach Waterfront. |

| Play the concert | Compare the performances |
| --- | --- |
| [<img src="images/the-last-show/waterfront.png" width="480" alt="The Waterfront stage with the bass routed to the illuminated walkway">](images/the-last-show/waterfront.png)<br>The band keeps playing as the bass changes destination on a bar line. Each venue has two endings. | [<img src="images/the-last-show/director.png" width="480" alt="Studio shows the performer rising on the left and the walkway opening on the right">](images/the-last-show/director.png)<br>Change one input on tick 1. The two machines start moving differently on tick 121, on the same musical cue. |

## Persistent Worlds

**Which crossing will survive the storm?**

In *The Wet Season*, a courier has two trips to make. A storm hits between them. The road you build and the water you drain on the first trip change the route for the relief delivery.

| Build a causeway | Watch the flood arrive |
| --- | --- |
| [<img src="images/persistent-worlds/ready.png" width="480" alt="A yellow courier starts beside a flooded ford and a southern construction pad">](images/persistent-worlds/ready.png)<br>The river starts at 1.35 m. Walk south to BUILD to connect the banks. | [<img src="images/persistent-worlds/washout.png" width="480" alt="The high river has broken the north bridge but the new causeway still spans the river">](images/persistent-worlds/washout.png)<br>At 3.05 m, the north bridge is gone. The southern road still works after a reload. |

Rewind the chapter, undo construction and try another choice.

| Clear the drain | Keep the bridge |
| --- | --- |
| [<img src="images/persistent-worlds/drained.png" width="480" alt="Draining the river exposes a straight road across the middle">](images/persistent-worlds/drained.png)<br>At 0.35 m the ford reopens. The crossing shrinks from 22 metres to 14. | [<img src="images/persistent-worlds/protected.png" width="480" alt="The surge closes the middle lane while the north bridge survives">](images/persistent-worlds/protected.png)<br>The same storm now peaks at 1.05 m. Take the surviving bridge to deliver aid. |

## Verified Generation

**The floor plan says the path is clear. The courier gets stuck on a crate.**

In *Sky Freight*, every delivery starts with a seed. Cross the roof, turn on A, B and C in order, then reach OUT. These two rooftops have the same goal and different routes.

| Rooms · seed 1 | Maze · seed 5 |
| --- | --- |
| [![The yellow courier starts below a narrow passage on the left side of the roof](images/verified-generation/ready.png)](images/verified-generation/ready.png) | [![The alternate maze keeps an orange crate in the upper left passage](images/verified-generation/maze.png)](images/verified-generation/maze.png) |
| The crate blocked step four. Studio cleared it and started the test again. | The courier finished on the first try, so the crate stayed. |

[![Studio reports a successful 22-step replay after clearing the freight](images/verified-generation/panel.png)](images/verified-generation/panel.png)

Studio only offers to replace the scene once the courier completes the route. The level comes with a test you can replay after you move a wall.

[![All three relays are on and a green beam rises from the exit](images/verified-generation/solved.png)](images/verified-generation/solved.png)

## Puzzle Intelligence

**You only get one transmission.** In *Signal House*, light all three banks before you send. The left switch flips A and B, the middle switch flips B alone, and the right switch flips B and C.

[![All three banks are lit and a green beacon rises over Signal House](images/puzzle-intelligence/solved.png)](images/puzzle-intelligence/solved.png)

| Ask for a clue | Send too soon |
| --- | --- |
| [![The hint explains how to use the left switch with B already lit](images/puzzle-intelligence/clue.png)](images/puzzle-intelligence/clue.png) | [![The transmitter has fired with only B lit. The sign directs the player to rewind.](images/puzzle-intelligence/blocked.png)](images/puzzle-intelligence/blocked.png) |
| Return to the hint pad for the next move. The answer changes as you play. | Rewind restores the last solvable state. You keep B. |

**Turn a solution into a test.** In Studio v2, preview B and ask for the remaining moves. The character walks the full route on a copy of the scene. Studio checks each pad and the final transmission before saving the test. Put a wall in the way and the same walk can fail.

[![Studio shows A, C and SEND as the remaining moves and reports 13 successful test steps](images/puzzle-intelligence/panel.png)](images/puzzle-intelligence/panel.png)

## Living Prefabs

**What happens when you cut power mid-ride?** In *Harbor Rescue*, the amber platform stops under its rider. The blue elevator beside it keeps working. Restore power and the amber car finishes the trip.

[![The amber car is at floor 2 with its rider while the blue car waits on floor 1](images/living-prefabs/harbor.png)](images/living-prefabs/harbor.png)

| One circuit goes down | A different station |
| --- | --- |
| [![The left lift reads OFF while the right lift still shows floor 1](images/living-prefabs/outage.png)](images/living-prefabs/outage.png) | [![The same elevator carries an orange rider to the upper walkway in Polar Relay](images/living-prefabs/polar.png)](images/living-prefabs/polar.png) |
| The red indicator marks a power cut. Each lift remembers its own breaker setting. | *Polar Relay* uses the same lift with a blue finish and a different arrival sound. |

Open **Tools → Living prefabs** in Studio v2. Pick a finish and sound, place the elevator, then check the ride and power recovery. Duplicate it to get another working lift with separate controls. The built-in checks test the mechanism. Play the level to check that a rider can board and clear the upper landing.

[![The Living prefabs panel in Studio shows a passing ride and recovery check alongside both editable elevators](images/living-prefabs/inspector.png)](images/living-prefabs/inspector.png)

## What If Director

**Would an earlier start have saved the run?** In Studio v2 you can change one decision, play the two runs together and jump to the first event that changed. The solid figure belongs to that run. The translucent figure and dotted line show where the other run went.

[![A performer rides the cyan lift in the original take. In the alternative, an amber bridge rises while the performer stays below.](images/what-if-director/comparison.png)](images/what-if-director/comparison.png)

| One different connection | One earlier start |
| --- | --- |
| [![The follow camera shows two different heights on the same beat](images/what-if-director/follow.png)](images/what-if-director/follow.png) | [![At tick 64 the earlier runner activates a floor switch while the original runner is still approaching](images/what-if-director/switch.png)](images/what-if-director/switch.png) |
| In *The Blackout*, both takes reach the same cue two seconds into the song. The connection decides which machine moves. | Start 35 ticks earlier and the lift opens before departure. Only that take solves the puzzle. |

These are simplified inspection views. Save the comparison as a test to rerun after a change, or export a silent video with the decisions and event times. The concert below shows the same scene in Play.

## Interactive Score

**The Blackout** puts you behind the patch bay for a 30-second concert. One bass cable can power either the freight lift or the house lights. Each choice changes the bass line on the next downbeat. Watch the second camera in the upper right for a view from the wings.

[![The blue freight lift carries the performer up to the roof in Studio Play](images/interactive-score/lift.png)](images/interactive-score/lift.png)

| House lights | Unplugged |
| --- | --- |
| [![Amber spotlights reveal a walkway on the right of the stage](images/interactive-score/lights.png)](images/interactive-score/lights.png) | [![The timer reaches zero with the bass cable disconnected and both machines off](images/interactive-score/dark.png)](images/interactive-score/dark.png) |
| Switch to a syncopated bass line and bring up the walkway. | Leave the cable out and the performer stays on the lower stage. |

The lift image comes from Studio v2. Both views below it come from the standalone web player. In a separate Living Replay check, changing one input sent power to a different machine exactly two seconds into the same song.

## Living Replay

**Why did the lift miss its departure?** The switch worked. The lift reached the top on tick 130, nine ticks too late. Living Replay lets you change one input and see when the two runs diverge.

| Studio Play · Approach | Studio Play · Lift raised |
| --- | --- |
| [![An orange runner approaches the yellow switch in Studio Play](images/living-replay/approach.png)](images/living-replay/approach.png) | [![The runner stands on the switch with the green lift raised](images/living-replay/raised.png)](images/living-replay/raised.png) |

In **Tools → Compare A and B**, we moved the start of the run 35 ticks earlier. The switch now fires on tick 64 instead of 99. The lift reaches the top on tick 95, ahead of the same departure cue on tick 121.

[![Studio compares the recorded run with the earlier start and shows when the switch and lift responded](images/living-replay/compare.png)](images/living-replay/compare.png)

Living Replay records up to ten seconds of keyboard input for one character in a small scene. Reopen the take, step through the recorded positions, and try a different timing in an isolated simulation. The scene and saved progress stay intact.

## Games made with the engine

### Boombox Survivor

A fast arena survivor: a walking boombox on a record-player stage fights waves of cassettes and speaker-bots, picks up level-up cards, and faces the TV King.


| | |
|---|---|
| ![Title](images/boombox-survivor/title.jpg)<br><sub>Title</sub> | ![Swarm](images/boombox-survivor/swarm.jpg)<br><sub>Swarm</sub> |
| ![Boss warning](images/boombox-survivor/boss-warning.jpg)<br><sub>Boss warning</sub> | ![Mid fight](images/boombox-survivor/mid-fight.jpg)<br><sub>Mid fight</sub> |
| ![Level up cards](images/boombox-survivor/level-up-cards.jpg)<br><sub>Level up cards</sub> | ![Encore screen](images/boombox-survivor/encore-screen.jpg)<br><sub>Encore screen</sub> |
| ![Beam attack](images/boombox-survivor/beam-attack.jpg)<br><sub>Beam attack</sub> | ![Tv king appears](images/boombox-survivor/tv-king-appears.jpg)<br><sub>Tv king appears</sub> |
| ![Record ring](images/boombox-survivor/record-ring.jpg)<br><sub>Record ring</sub> | ![Camera in game](images/boombox-survivor/camera-in-game.jpg)<br><sub>Camera in game</sub> |

### The TV King, a four-phase boss

A boss with a changing fight: on-air beams, "special guests", a dome that has to be broken, reflected shots, and a dead-air finale. Built and tuned with before/after evidence at every step.


| | |
|---|---|
| ![Bare king](images/tv-king/bare-king.jpg)<br><sub>Bare king</sub> | ![Boss arena fight](images/tv-king/boss-arena-fight.jpg)<br><sub>Boss arena fight</sub> |
| ![Dome live lights](images/tv-king/dome-live-lights.jpg)<br><sub>Dome live lights</sub> | ![Dome slam impact](images/tv-king/dome-slam-impact.jpg)<br><sub>Dome slam impact</sub> |
| ![Four phases](images/tv-king/four-phases.jpg)<br><sub>Four phases</sub> | ![King cast](images/tv-king/king-cast.jpg)<br><sub>King cast</sub> |
| ![Phase 1 on air beam](images/tv-king/phase-1-on-air-beam.jpg)<br><sub>Phase 1 on air beam</sub> | ![Phase 2 special guests](images/tv-king/phase-2-special-guests.jpg)<br><sub>Phase 2 special guests</sub> |
| ![Phase 3 dead air](images/tv-king/phase-3-dead-air.jpg)<br><sub>Phase 3 dead air</sub> | ![Reflect impact](images/tv-king/reflect-impact.jpg)<br><sub>Reflect impact</sub> |
| ![Sweep warning](images/tv-king/sweep-warning.jpg)<br><sub>Sweep warning</sub> | ![Wide open](images/tv-king/wide-open.jpg)<br><sub>Wide open</sub> |

### Boombox: The Last Broadcast

The same hero on a small planet with its own gravity: waves of chasers over the horizon, four enemy kinds, pickups, a street world, and a King who charges through buildings. Clear Side A to open a harder Side B.

| | |
|---|---|
| ![TV King](images/planet/tv-king.jpg) | ![Enemy warnings](images/planet/enemy-warnings.jpg) |
| ![Level-up cards](images/planet/level-up-cards.jpg) | ![Power Chord](images/planet/power-chord.jpg) |
| ![King charge wind-up](images/planet/king-charge-wind-up.jpg) | ![King charge hit](images/planet/king-charge-hit.jpg) |
| ![Side A clear](images/planet/side-a-clear-hud.jpg) | ![Side B cards](images/planet/side-b-cards.jpg) |

Frames from the second demo clip:

![Demo 2, frames](images/planet/demo2-frames-a.png)
![Demo 2, frames](images/planet/demo2-frames-b.png)

**Clips** (a scripted bot playing, recorded frame by frame by the engine's own recorder; sound is generated from the game's events):

- [Demo 1, 88 s](videos/boombox-last-broadcast-demo-1.mp4): first version
- [Demo 2, 102 s](videos/boombox-last-broadcast-demo-2.mp4): the hero runs and fights, four enemy kinds, pickups, street props

### UMBRA: BLACKOUT

UMBRA is a stealth game about light and shadow. Douse lanterns, project and recall a shadow double, pull guards into the dark, steal a seal and get out. It also exercises the engine's cross-system "substance" rules (heat, moisture, charge) and mission flow.


| | |
|---|---|
| ![Chain armed](images/umbra/chain-armed.jpg)<br><sub>Chain armed</sub> | ![Character turnaround](images/umbra/character-turnaround.jpg)<br><sub>Character turnaround</sub> |
| ![Courtyard finish](images/umbra/courtyard-finish.jpg)<br><sub>Courtyard finish</sub> | ![Finisher](images/umbra/finisher.jpg)<br><sub>Finisher</sub> |
| ![Lab lit](images/umbra/lab-lit.jpg)<br><sub>Lab lit</sub> | ![Mission in editor](images/umbra/mission-in-editor.jpg)<br><sub>Mission in editor</sub> |
| ![Projected shadow](images/umbra/projected-shadow.jpg)<br><sub>Projected shadow</sub> | ![Seal recovered](images/umbra/seal-recovered.jpg)<br><sub>Seal recovered</sub> |
| ![Stolen seal](images/umbra/stolen-seal.jpg)<br><sub>Stolen seal</sub> | ![Substance fusion](images/umbra/substance-fusion.jpg)<br><sub>Substance fusion</sub> |
| ![Warp](images/umbra/warp.jpg)<br><sub>Warp</sub> | ![West gate](images/umbra/west-gate.jpg)<br><sub>West gate</sub> |
| ![Ninja gameplay](images/umbra/ninja-gameplay.jpg)<br><sub>The new ninja in play</sub> | ![Ninja turnaround](images/umbra/ninja-turnaround.jpg)<br><sub>Ninja turnaround</sub> |
| ![Shadow ink trail](images/umbra/shadow-ink-trail.jpg)<br><sub>The projected shadow leaves an ink trail</sub> | ![Carried lantern pull](images/umbra/carried-lantern-pull.jpg)<br><sub>Pulling a guard into the dark</sub> |
| ![Paper Lantern Compound](images/umbra/paper-lantern-compound.jpg)<br><sub>A second level: the Paper Lantern Compound</sub> | ![Compound finisher](images/umbra/compound-finisher.jpg)<br><sub>Timed finisher</sub> |
| ![Compound layout](images/umbra/compound-layout.jpg)<br><sub>Layout of the compound</sub> | ![The hood, flat and smoothed](images/umbra/hood-smoothing.jpg)<br><sub>The ninja's hood: the base mesh, and the same mesh with smooth shading and one live subdivision level</sub> |

All eight of the game's mechanics, played through the studio:

![Movement, projection, concealment, warp, pull, lantern, pressure plates and the timed finisher](images/umbra/mechanics-contact-sheet.jpg)

Clips: [the ninja and the shadow, 7 s](videos/umbra-ninja-shadow-gameplay.mp4) · [pulling a guard into the dark, 7 s](videos/umbra-lantern-depot-pull.mp4).

## What the studio can do

### Studio v2

Studio keeps each project’s assets and player progress separate. It can recover unsaved edits after an interruption. In Play, pause and advance one step at a time to see when an action takes effect.

| Recover an edit | Test a route across scenes |
| --- | --- |
| [![Studio offers to bring back an unsaved scene after reopening](images/studio-v2/recover.png)](images/studio-v2/recover.png) | [![A seven-step playtest confirms arrival at the Harbor dock with the key](images/studio-v2/arrival.png)](images/studio-v2/arrival.png) |

In the Harbor playtest, the character starts behind a locked gate. Studio checks the full route, from collecting the key and raising the gate to arriving on the dock with the key.

Desktop Studio can package a folder project for the web or Windows. Here’s the build command in **Dewdrop** and a look at **UMBRA** running in its own web player.

| Building Dewdrop | Moonwell Gate |
| --- | --- |
| [<img src="images/studio-v2/build.png" width="480" alt="Build for the web selected over Dewdrop’s pond in Studio">](images/studio-v2/build.png) | [<img src="images/umbra/moonwell-gate.png" width="480" alt="UMBRA’s ninja waits in shadow at the edge of a lantern’s light">](images/umbra/moonwell-gate.png) |

### Fusion reactions

A hit turns off collisions on the blue platform for two seconds. The crate falls through. When the platform becomes solid again, the crate stays on the floor.

| Before the hit | After the timer expires |
| --- | --- |
| ![Orange crate resting on a blue platform](images/studio-v2/supported.png) | ![Orange crate on the floor beneath the restored platform](images/studio-v2/landed.png) |

### Terrain and routes

Studio saves the terrain settings, including rainfall and soil measurements. Reopen the scene to rebuild the water flow map and check a route through the same six roads.

| Water flow in blue | Road route in yellow after reopening |
| --- | --- |
| [![Blue flow patterns under a grid of roads](images/studio-v2/flow.png)](images/studio-v2/flow.png) | [![Yellow line follows two roads around a corner in the reopened scene](images/studio-v2/route.png)](images/studio-v2/route.png) |

### The studio

Artists can model, rig and animate characters, shape terrain, place audio cues and edit a game’s interface while it runs. A planning board, scene editor and A/B sandbox share one window. People and agents can compare a change with the original before keeping it.


| | |
|---|---|
| ![Animator state graph](images/studio/animator-state-graph.jpg)<br><sub>Animator state graph</sub> | ![Engine splash](images/studio/engine-splash.jpg)<br><sub>Engine splash</sub> |
| ![Game planning board](images/studio/game-planning-board.jpg)<br><sub>Game planning board</sub> | ![Launcher front page](images/studio/launcher-front-page.jpg)<br><sub>Launcher front page</sub> |
| ![Lighting looks](images/studio/lighting-looks.jpg)<br><sub>Lighting looks</sub> | ![Material inspector](images/studio/material-inspector.jpg)<br><sub>Material inspector</sub> |
| ![Model workspace four views](images/studio/model-workspace-four-views.jpg)<br><sub>Model workspace four views</sub> | ![Moon and night sea](images/studio/moon-and-night-sea.jpg)<br><sub>Moon and night sea</sub> |
| ![Moon world inspector](images/studio/moon-world-inspector.jpg)<br><sub>Moon world inspector</sub> | ![Sandbox ab compare](images/studio/sandbox-ab-compare.jpg)<br><sub>Sandbox ab compare</sub> |
| ![Scene editor arena](images/studio/scene-editor-arena.jpg)<br><sub>Scene editor arena</sub> | ![Timeline keyframes](images/studio/timeline-keyframes.jpg)<br><sub>Timeline keyframes</sub> |
| ![World and physics panel](images/studio/world-and-physics-panel.jpg)<br><sub>World and physics panel</sub> |  |

### 3D modeling inside the engine

Polygon modeling, subdivision, materials and procedural surfaces, checked from every side. Models go straight into games without leaving the studio.


| | |
|---|---|
| ![Procedural materials](images/modeler/procedural-materials.jpg)<br><sub>Procedural materials</sub> | ![Rigged figure](images/modeler/rigged-figure.jpg)<br><sub>Rigged figure</sub> |
| ![Ring primitives](images/modeler/ring-primitives.jpg)<br><sub>Ring primitives</sub> | ![Sculpt face edit](images/modeler/sculpt-face-edit.jpg)<br><sub>Sculpt face edit</sub> |
| ![Subdivision box](images/modeler/subdivision-box.jpg)<br><sub>Subdivision box</sub> |  |

### Characters, faces and animation

Expression sheets, turnarounds, LED-screen faces drawn pixel by pixel, and animation sets that play on the same rig.


| | |
|---|---|
| ![Animation poses](images/characters-and-faces/animation-poses.jpg)<br><sub>Animation poses</sub> | ![Expression sheet a](images/characters-and-faces/expression-sheet-a.jpg)<br><sub>Expression sheet a</sub> |
| ![Expression sheet b](images/characters-and-faces/expression-sheet-b.jpg)<br><sub>Expression sheet b</sub> | ![Led screen faces](images/characters-and-faces/led-screen-faces.jpg)<br><sub>Led screen faces</sub> |
| ![Pixel face painter](images/characters-and-faces/pixel-face-painter.jpg)<br><sub>Pixel face painter</sub> | ![Turnaround](images/characters-and-faces/turnaround.jpg)<br><sub>Turnaround</sub> |
| ![Tv king turnaround](images/characters-and-faces/tv-king-turnaround.jpg)<br><sub>Tv king turnaround</sub> |  |

### Gear that changes the character: shoulder pods

Modular attachments with their own animation, particles and a toon look.


| | |
|---|---|
| ![Animation set](images/shoulder-pods/animation-set.jpg)<br><sub>Animation set</sub> | ![Particle ghost](images/shoulder-pods/particle-ghost.jpg)<br><sub>Particle ghost</sub> |
| ![Pod gameplay](images/shoulder-pods/pod-gameplay.jpg)<br><sub>Pod gameplay</sub> | ![Pod turnaround](images/shoulder-pods/pod-turnaround.jpg)<br><sub>Pod turnaround</sub> |
| ![Pod variants](images/shoulder-pods/pod-variants.jpg)<br><sub>Pod variants</sub> | ![Pods in arena](images/shoulder-pods/pods-in-arena.jpg)<br><sub>Pods in arena</sub> |
| ![Toon views](images/shoulder-pods/toon-views.jpg)<br><sub>Toon views</sub> |  |

### Materials, looks and texture layers

Reflective tape, see-through walls, LED panels, rust, painted metal, and layered textures that live on the model.


| | |
|---|---|
| ![Led panels and segments](images/looks/led-panels-and-segments.jpg)<br><sub>Led panels and segments</sub> | ![Look lab](images/looks/look-lab.jpg)<br><sub>Look lab</sub> |
| ![Reflective and see through](images/looks/reflective-and-see-through.jpg)<br><sub>Reflective and see through</sub> | ![Surface looks](images/looks/surface-looks.jpg)<br><sub>Surface looks</sub> |

| | |
|---|---|
| ![Boombox textured](images/texture-layers/boombox-textured.jpg)<br><sub>Boombox textured</sub> | ![Face panel](images/texture-layers/face-panel.jpg)<br><sub>Face panel</sub> |
| ![Mixed materials](images/texture-layers/mixed-materials.jpg)<br><sub>Mixed materials</sub> | ![Painted metal](images/texture-layers/painted-metal.jpg)<br><sub>Painted metal</sub> |
| ![Rust](images/texture-layers/rust.jpg)<br><sub>Rust</sub> |  |

### Effects and elemental abilities

Ice, fire, lightning, frost, and beat-driven waves, built as reusable casts any game can use.


| | |
|---|---|
| ![Beat wave](images/elements/beat-wave.jpg)<br><sub>Beat wave</sub> | ![Element bar](images/elements/element-bar.jpg)<br><sub>Element bar</sub> |
| ![Fire](images/elements/fire.jpg)<br><sub>Fire</sub> | ![Frost nova](images/elements/frost-nova.jpg)<br><sub>Frost nova</sub> |
| ![Ice lance](images/elements/ice-lance.jpg)<br><sub>Ice lance</sub> | ![Lightning](images/elements/lightning.jpg)<br><sub>Lightning</sub> |

### Painting in 3D space

Draw crystals, lightning, growth, auroras, neon and drips directly onto the world.


| | |
|---|---|
| ![Aurora](images/geometry-paint/aurora.jpg)<br><sub>Aurora</sub> | ![Crystal trail](images/geometry-paint/crystal-trail.jpg)<br><sub>Crystal trail</sub> |
| ![Drip line](images/geometry-paint/drip-line.jpg)<br><sub>Drip line</sub> | ![Growth trail](images/geometry-paint/growth-trail.jpg)<br><sub>Growth trail</sub> |
| ![Lightning bolt](images/geometry-paint/lightning-bolt.jpg)<br><sub>Lightning bolt</sub> | ![Neon heart](images/geometry-paint/neon-heart.jpg)<br><sub>Neon heart</sub> |

### Strands, fur and grass

Fields of grass that part around a ball, fur that moves, and the same system on limbs.


| | |
|---|---|
| ![Fur and grass scene](images/strands-and-fur/fur-and-grass-scene.jpg)<br><sub>Fur and grass scene</sub> | ![Fur ball](images/strands-and-fur/fur-ball.jpg)<br><sub>Fur ball</sub> |
| ![Fur on limbs](images/strands-and-fur/fur-on-limbs.jpg)<br><sub>Fur on limbs</sub> | ![Grass field](images/strands-and-fur/grass-field.jpg)<br><sub>Grass field</sub> |
| ![Grass parting](images/strands-and-fur/grass-parting.jpg)<br><sub>Grass parting</sub> |  |

### Water, sky and ground

Oceans and sunsets, floating objects with foam and splashes, cartoon shores, snow and sand that keep footprints, and sand, water and snow that pour.


| | |
|---|---|
| ![Floating objects](images/water-and-sky/floating-objects.jpg)<br><sub>Floating objects</sub> | ![Island in ocean](images/water-and-sky/island-in-ocean.jpg)<br><sub>Island in ocean</sub> |
| ![Rubber ducks](images/water-and-sky/rubber-ducks.jpg)<br><sub>Rubber ducks</sub> | ![Splash and foam](images/water-and-sky/splash-and-foam.jpg)<br><sub>Splash and foam</sub> |
| ![Stylised sea a](images/water-and-sky/stylised-sea-a.jpg)<br><sub>Stylised sea a</sub> | ![Stylised sea b](images/water-and-sky/stylised-sea-b.jpg)<br><sub>Stylised sea b</sub> |
| ![Sunset sea](images/water-and-sky/sunset-sea.jpg)<br><sub>Sunset sea</sub> |  |

| | |
|---|---|
| ![Shore contours](images/cartoon-water/shore-contours.jpg)<br><sub>Shore contours</sub> | ![Shore top down](images/cartoon-water/shore-top-down.jpg)<br><sub>Shore top down</sub> |

| | |
|---|---|
| ![Snow footprints](images/soft-ground/snow-footprints.jpg)<br><sub>Snow footprints</sub> | ![Snow trail](images/soft-ground/snow-trail.jpg)<br><sub>Snow trail</sub> |

| | |
|---|---|
| ![Pour views](images/pour/pour-views.jpg)<br><sub>Pour views</sub> | ![Sand pile](images/pour/sand-pile.jpg)<br><sub>Sand pile</sub> |
| ![Sand water snow](images/pour/sand-water-snow.jpg)<br><sub>Sand water snow</sub> |  |

### Hands

A posable glove with a full set of grips, usable by any character.


| | |
|---|---|
| ![Glove turnaround](images/hands/glove-turnaround.jpg)<br><sub>Glove turnaround</sub> | ![Glove views](images/hands/glove-views.jpg)<br><sub>Glove views</sub> |
| ![Grab and fist](images/hands/grab-and-fist.jpg)<br><sub>Grab and fist</sub> | ![Hand poses](images/hands/hand-poses.jpg)<br><sub>Hand poses</sub> |

### Live nodes: things that behave on their own

Walking creatures, drawn pencils and hearts, fireballs, voxel creatures: placed in a scene like any object, alive when it plays.


| | |
|---|---|
| ![Creature editor](images/live-nodes/creature-editor.jpg)<br><sub>Creature editor</sub> | ![Live lab play](images/live-nodes/live-lab-play.jpg)<br><sub>Live lab play</sub> |
| ![Live lab showcase](images/live-nodes/live-lab-showcase.jpg)<br><sub>Live lab showcase</sub> | ![Spider creatures](images/live-nodes/spider-creatures.jpg)<br><sub>Spider creatures</sub> |

### Game interface

A UI editor for menus, cards and heads-up displays, with live play preview.


| | |
|---|---|
| ![Level cards](images/game-ui/level-cards.jpg)<br><sub>Level cards</sub> | ![Ui editor layers](images/game-ui/ui-editor-layers.jpg)<br><sub>Ui editor layers</sub> |
| ![Ui editor play](images/game-ui/ui-editor-play.jpg)<br><sub>Ui editor play</sub> |  |

### Live UI: edit the game's UI over the running game

The game stands still and its own menus and heads-up display are edited right where they are drawn, with the real values and animations behind them. Pick a box, drag it, resize it from its corner; it snaps to the edges and middles of what is around it. A small dot at the box's corner opens a ring of quick edits (colour, words, bigger, smaller, copy, hide, delete). Everything else sits in a window of its own that can be moved aside or folded away: chips that show what a player sees on each screen (play, paused, level up, dead, won, title), triggers for the UI's own show, hide and toggle actions, sliders to try game values such as health or score, and align buttons. The colour picker is the editor's own and handles gradients stop by stop.

| | |
|---|---|
| ![The dead screen with a handle over every box](images/live-ui/dead-screen-handles.jpg)<br><sub>The game's dead screen, stood still, with a handle over every box and the window at the right</sub> | ![The dot and its ring of quick edits](images/live-ui/quick-edit-ring.jpg)<br><sub>Pick a box and a dot opens a ring of quick edits</sub> |
| ![The colour picker on a gradient](images/live-ui/colour-picker-gradient.jpg)<br><sub>The colour picker, here editing one stop of a button's gradient</sub> | |

The game can be shown at an exact screen size, scaled to be seen whole beside the window: phones, tablets in portrait and landscape, laptops and monitors up to ultrawide, and TVs from 720p to 4K with a title-safe line. The game is laid out at the real size, so what is seen is what a player on that screen gets.

| | | |
|---|---|---|
| ![The pause screen at 390 by 844](images/live-ui/phone-390x844.jpg)<br><sub>A phone, 390 × 844</sub> | ![The dead screen at 768 by 1024](images/live-ui/tablet-768x1024.jpg)<br><sub>A tablet, 768 × 1024</sub> | ![A TV at 1920 by 1080 with the safe area](images/live-ui/tv-1080p-safe-area.jpg)<br><sub>A TV, 1920 × 1080, with the safe area dashed</sub> |

### The UI engine: HUDs, menus, systems and world panels

Game interfaces are built from boxes in the engine's own editor and kept with the scene, so a menu or heads-up display is data, not code. The same system produces a whole HUD with its own character, an inventory, a skill tree, a settings screen and a dialogue box without special code for any one game.

- **Look:** themes that change a whole interface at once, fonts, rich text, glow, shadows, shapes and masks, blend modes, filters, nine-slice frames, pixel art, and shader materials behind any box.
- **Layout and parts:** rows, columns, grids and rings; lists drawn from data; reusable pieces with parameters; scrolling, sliders, dropdowns, text fields, drag and drop, tabs and tooltips; pad and keyboard navigation.
- **Motion:** keyframes, springs, sequences between screens, moving type, particles, morphing shapes, values that react to the music, and damage that cracks a box.
- **In the world:** the same screens can stand in the 3D world on flat or curved panels, hang over a character, show a camera feed or a 3D preview, and be pointed at with a mouse, a controller or a gaze.
- **Game systems:** quests, charts and tables, notifications, branching dialogue, language switching, skill trees, crafting and trading, key rebinding, text size, contrast and colour-vision options, and UI sounds.
- **A showcase and a library:** eleven demonstration interfaces and 23 ready-made pieces that can be loaded or dropped into any scene, and a report that scores the whole capability checklist against what is built.

| | |
|---|---|
| ![A whole game HUD built from boxes, shapes and a theme: no art files, no game code](images/ui-engine/game-hud-built-from-boxes.jpg)<br><sub>A whole game HUD built from boxes, shapes and a theme: no art files, no game code</sub> | ![Five ready-made library pieces put into an empty scene make a HUD in seconds](images/ui-engine/hud-from-library-pieces.jpg)<br><sub>Five ready-made library pieces put into an empty scene make a HUD in seconds</sub> |
| ![One stat card drawn five times with different values: a reusable piece with parameters](images/ui-engine/stat-card-prefabs.jpg)<br><sub>One stat card drawn five times with different values: a reusable piece with parameters</sub> | ![An inventory grid drawn from data, with hover and selected looks and tooltips](images/ui-engine/inventory-bag.jpg)<br><sub>An inventory grid drawn from data, with hover and selected looks and tooltips</sub> |
| ![Items dragged between slots](images/ui-engine/inventory-drag-and-drop.jpg)<br><sub>Items dragged between slots</sub> | ![A ring menu: boxes placed round a circle](images/ui-engine/skills-ring.jpg)<br><sub>A ring menu: boxes placed round a circle</sub> |
| ![A skill tree with connector lines that follow the boxes](images/ui-engine/skill-tree-connectors.jpg)<br><sub>A skill tree with connector lines that follow the boxes</sub> | ![Motion: keyframes, springs, sequences, particles, moving type and morphing outlines](images/ui-engine/motion-lab.jpg)<br><sub>Motion: keyframes, springs, sequences, particles, moving type and morphing outlines</sub> |
| ![A box that cracks, shakes and glitches as damage rises](images/ui-engine/motion-lab-damage.jpg)<br><sub>A box that cracks, shakes and glitches as damage rises</sub> | ![A menu drawn onto a curved panel standing in the 3D world](images/ui-engine/curved-world-panel.jpg)<br><sub>A menu drawn onto a curved panel standing in the 3D world</sub> |
| ![An item card with a live 3D preview inside it](images/ui-engine/item-card-3d-preview.jpg)<br><sub>An item card with a live 3D preview inside it</sub> | ![Panels in the world: a monitor showing a camera feed, a card, a nameplate over a character](images/ui-engine/spatial-lab.jpg)<br><sub>Panels in the world: a monitor showing a camera feed, a card, a nameplate over a character</sub> |
| ![A quest list drawn from data, with a feed of notifications](images/ui-engine/quests-and-toast-feed.jpg)<br><sub>A quest list drawn from data, with a feed of notifications</sub> | ![Line, bar, donut and radar charts and a ranked table, fed by values](images/ui-engine/charts-and-leaderboard.jpg)<br><sub>Line, bar, donut and radar charts and a ranked table, fed by values</sub> |
| ![Branching dialogue with numbered choices](images/ui-engine/branching-dialogue.jpg)<br><sub>Branching dialogue with numbered choices</sub> | ![Save slots, and the whole screen switched to another language](images/ui-engine/save-slots-in-french.jpg)<br><sub>Save slots, and the whole screen switched to another language</sub> |
| ![Eighteen shader materials behind boxes](images/ui-engine/shader-gallery.jpg)<br><sub>Eighteen shader materials behind boxes</sub> | ![Shaders doing a job: a liquid health tank, a hologram card, touch ripples, audio bars](images/ui-engine/shaders-in-use.jpg)<br><sub>Shaders doing a job: a liquid health tank, a hologram card, touch ripples, audio bars</sub> |
| ![The same shader screen on a curved panel in the world](images/ui-engine/shaders-on-world-panel.jpg)<br><sub>The same shader screen on a curved panel in the world</sub> | ![Skill points: a locked node refuses and says why](images/ui-engine/skill-points.jpg)<br><sub>Skill points: a locked node refuses and says why</sub> |
| ![Crafting recipes with ingredient counts that follow the bag](images/ui-engine/crafting.jpg)<br><sub>Crafting recipes with ingredient counts that follow the bag</sub> | ![Key rebinding: press a box, then the key](images/ui-engine/key-rebinding.jpg)<br><sub>Key rebinding: press a box, then the key</sub> |
| ![Pictures, a nine-slice frame, pixel art, blend modes, shadows and corners](images/ui-engine/look-lab-surfaces.jpg)<br><sub>Pictures, a nine-slice frame, pixel art, blend modes, shadows and corners</sub> | ![Rich text, filters and edge markers](images/ui-engine/look-lab-text-and-edges.jpg)<br><sub>Rich text, filters and edge markers</sub> |

### Breaking things

Walls that crack and break, debris that stays in the world, and shattering armour.


| | |
|---|---|
| ![Armour shatter](images/destruction/armour-shatter.jpg)<br><sub>Armour shatter</sub> | ![Debris on off](images/destruction/debris-on-off.jpg)<br><sub>Debris on off</sub> |
| ![Debris pile](images/destruction/debris-pile.jpg)<br><sub>Debris pile</sub> | ![Shards in arena](images/destruction/shards-in-arena.jpg)<br><sub>Shards in arena</sub> |
| ![Wall break steps](images/destruction/wall-break-steps.jpg)<br><sub>Wall break steps</sub> |  |

### Navigation, mechanics and automatic playtesting

Walkable-space maps, patrolling, paths that update when a wall breaks, hinges and pistons with real limits, a rigger that lifts crates and strains its joints, and a playtester that checks whether a level can be completed.


| | |
|---|---|
| ![Automated playtest blocked](images/navigation-and-mechanics/automated-playtest-blocked.jpg)<br><sub>Automated playtest blocked</sub> | ![Automated playtest pass](images/navigation-and-mechanics/automated-playtest-pass.jpg)<br><sub>Automated playtest pass</sub> |
| ![Hinge piston door](images/navigation-and-mechanics/hinge-piston-door.jpg)<br><sub>Hinge piston door</sub> | ![Navmesh](images/navigation-and-mechanics/navmesh.jpg)<br><sub>Navmesh</sub> |
| ![Path before after break](images/navigation-and-mechanics/path-before-after-break.jpg)<br><sub>Path before after break</sub> | ![Patrol](images/navigation-and-mechanics/patrol.jpg)<br><sub>Patrol</sub> |
| ![Piston mid swing](images/navigation-and-mechanics/piston-mid-swing.jpg)<br><sub>Piston mid swing</sub> | ![Piston open](images/navigation-and-mechanics/piston-open.jpg)<br><sub>Piston open</sub> |
| ![Rigger blocked](images/navigation-and-mechanics/rigger-blocked.jpg)<br><sub>Rigger blocked</sub> | ![Rigger board](images/navigation-and-mechanics/rigger-board.jpg)<br><sub>Rigger board</sub> |
| ![Rigger run](images/navigation-and-mechanics/rigger-run.jpg)<br><sub>Rigger run</sub> |  |

### World and physics

Objects on ramps, impacts, and the world panel that controls sun, sky, sea and ground.


| | |
|---|---|
| ![Crate impact](images/world-and-physics/crate-impact.jpg)<br><sub>Crate impact</sub> | ![Crates on ramp](images/world-and-physics/crates-on-ramp.jpg)<br><sub>Crates on ramp</sub> |

### Audio cues in the timeline

Voice taunts, storm casts, impacts and laughs placed on the timeline with the action.


| | |
|---|---|
| ![Director](images/audio-cues/director.jpg)<br><sub>Director</sub> | ![Impact](images/audio-cues/impact.jpg)<br><sub>Impact</sub> |
| ![Laugh](images/audio-cues/laugh.jpg)<br><sub>Laugh</sub> | ![Storm cast](images/audio-cues/storm-cast.jpg)<br><sub>Storm cast</sub> |
| ![Taunt](images/audio-cues/taunt.jpg)<br><sub>Taunt</sub> |  |

### Roads and structures

Road, bridge, viaduct and tunnel building inside the editor.

| | |
|---|---|
| ![Bridge over water](images/roads/bridge-over-water.jpg) | ![Bridge piers and joints](images/roads/bridge-piers-joints.jpg) |
| ![Viaduct](images/roads/viaduct-piers.jpg) | ![Viaduct lamps](images/roads/viaduct-lamps.jpg) |
| ![Tunnel portal](images/roads/tunnel-portal.jpg) | ![Inside the tunnel](images/roads/tunnel-inside.jpg) |
| ![Tunnel lights](images/roads/tunnel-lights.jpg) | ![Pier bearings](images/roads/pier-bearings.jpg) |

Roads come in families: dozens of cross-sections (streets, avenues, one-way, bike, transit and more), each drawn from its own profile, and junctions where different families meet.

| | |
|---|---|
| ![Road families](images/roads/road-families-overview.jpg)<br><sub>A row of road families</sub> | ![Road families, close](images/roads/road-families-large.jpg)<br><sub>Closer</sub> |
| ![Mixed junction](images/roads/mixed-junction.jpg)<br><sub>Different families meeting at a junction</sub> | |

### Ground that is made, not drawn

Nine kinds of generated ground (hills, mountains, plains, dunes, a canyon, craters, an archipelago, fractal and faulted land) that can be terraced, smoothed and worn down by slides and running water, with an edge that fades or sinks under the sea. The same ground is what characters walk on and roads are cut into.

| | |
|---|---|
| ![Generated ground: faulted plains, dunes, canyon, an eroded island, terraced hills](images/terrain/made-ground-variants.jpg)<br><sub>Generated ground: faulted plains, dunes, canyon, an eroded island, terraced hills</sub> | ![Mountains carved by erosion](images/terrain/eroded-mountains.jpg)<br><sub>Mountains carved by erosion</sub> |

### Particles with trails and curves

Soft dots, ribbons that trail behind every particle, and streaking sparks, with size and opacity that follow a curve over each particle's life. Bursts, smoke and confetti are presets.

| | |
|---|---|
| ![Ribbon trails, soft dots, smoke and sparks](images/particles/five-emitters.jpg)<br><sub>Ribbon trails, soft dots, smoke and sparks</sub> | ![Spark streaks that follow their speed](images/particles/spark-streaks.jpg)<br><sub>Spark streaks that follow their speed</sub> |

### Generated levels and a modular kit

A level generator builds rooms, halls or mazes over several floors, joins them with stairs, locks doors and hides their keys, then asks the navigation system whether a walker can really get through. It builds from a kit of over 170 modular pieces (walls, floors, stairs, doors, lifts, traps, supports, roofs) made in the engine's own modeler, and the pieces work: doors slide, lifts carry, plates trigger.

| | |
|---|---|
| ![A generated level from above](images/generated-levels/level-from-above.jpg)<br><sub>A generated level from above</sub> | ![Stairwell and rooms, game camera](images/generated-levels/stairwell-closeup.jpg)<br><sub>Stairwell and rooms, game camera</sub> |
| ![Two locked doors in a row, with their keys](images/generated-levels/kit-two-locks.jpg)<br><sub>Two locked doors in a row, with their keys</sub> | ![Maze style, built from the kit](images/generated-levels/kit-grid-maze.jpg)<br><sub>Maze style, built from the kit</sub> |
| ![Rooms and working doors](images/generated-levels/kit-grid-rooms-and-doors.jpg)<br><sub>Rooms and working doors</sub> | ![A four-storey tower, outside](images/generated-levels/tower-four-floors-outside.jpg)<br><sub>A four-storey tower, outside</sub> |
| ![Top floor of the tower](images/generated-levels/tower-four-floors-top.jpg)<br><sub>Top floor of the tower</sub> |  |

| | |
|---|---|
| ![Walls](images/level-kit/sheet-walls.jpg)<br><sub>Walls</sub> | ![Floors](images/level-kit/sheet-floors.jpg)<br><sub>Floors</sub> |
| ![Stairs, ramps and ladders](images/level-kit/sheet-traversal.jpg)<br><sub>Stairs, ramps and ladders</sub> | ![Doors, gates and windows](images/level-kit/sheet-openings.jpg)<br><sub>Doors, gates and windows</sub> |
| ![Gameplay pieces](images/level-kit/sheet-gameplay.jpg)<br><sub>Gameplay pieces</sub> | ![Pieces the level generator uses](images/level-kit/sheet-generator.jpg)<br><sub>Pieces the level generator uses</sub> |

| | |
|---|---|
| ![Corridors](images/level-kit/sheet-corridors.jpg)<br><sub>Corridors</sub> | ![Supports](images/level-kit/sheet-supports.jpg)<br><sub>Supports</sub> |
| ![Roofs](images/level-kit/sheet-roofs.jpg)<br><sub>Roofs</sub> | ![Outdoor pieces](images/level-kit/sheet-outdoor.jpg)<br><sub>Outdoor pieces</sub> |
| ![Solid shapes](images/level-kit/sheet-solids.jpg)<br><sub>Solid shapes</sub> | ![Round shapes](images/level-kit/sheet-rounds.jpg)<br><sub>Round shapes</sub> |

| | |
|---|---|
| ![Sliding door, closed](images/level-kit/door-closed.jpg)<br><sub>Sliding door, closed</sub> | ![Opening](images/level-kit/door-opening.jpg)<br><sub>Opening</sub> |
| ![Open](images/level-kit/door-open.jpg)<br><sub>Open</sub> | ![A lift at the top of its run](images/level-kit/lift-at-top.jpg)<br><sub>A lift at the top of its run</sub> |

### A library of sounds, made in code

The engine ships with 274 sound effects (interface clicks, pickups, hits, explosions, shots, spells, footsteps, doors, weather, creatures, cards, vehicles and more), on top of its own 35. None of them is a recorded file: each one is worked out by the engine from a small recipe when it is first needed, so a sound is the same on every computer and costs almost nothing to store. Every sound comes in four slightly different takes, so a row of footsteps does not repeat, and the rain, wind, engine and force-field sounds loop without a click. The recipes and their renderer come from the open *plinkfx* collection (renderer MIT, sounds CC0), ported into the engine.

| |
|---|
| ![Waveforms of 24 of the library's sounds, in six families](images/sound/sound-library-waveforms.jpg)<br><sub>24 of the 274 sounds, drawn from what the engine actually makes</sub> |

### Controller and touch input

A reusable input layer that any project can switch on. It merges the keyboard with a standard game controller (left stick or d-pad to move, right stick to aim, face buttons for actions, soft deadzone and stick curve) and with touch taps, tells the game which device was used last so button prompts can follow, and lets the menus be driven by stick or d-pad too. A matching touch widget draws a thumb stick and action buttons, with the stick and several buttons usable at the same time. UMBRA uses it: the prompt bar at the bottom shows controller buttons when a pad is in use.

| | |
|---|---|
| ![Controller: projecting a shadow, with controller prompts](images/input/controller-projection.jpg)<br><sub>A controller in use: the prompts change to its buttons</sub> | ![Controller: a guard pulled into shadow](images/input/controller-pull.jpg)<br><sub>A guard pulled into the dark with the controller</sub> |

| | | |
|---|---|---|
| ![Touch controls, landscape phone](images/input/touch-landscape.jpg)<br><sub>Touch, landscape</sub> | ![Touch: pulling a guard](images/input/touch-pull.jpg)<br><sub>Touch, mid-action</sub> | ![Touch controls, portrait phone](images/input/touch-portrait.jpg)<br><sub>Touch, portrait</sub> |
| ![The exported game on a portrait screen](images/input/touch-portrait-depot.jpg)<br><sub>The exported game, portrait</sub> | | |

These were driven with simulated controller readings and touch events; a real controller and a real phone are still to try.

### Recording gameplay

The engine records its own gameplay, frame by frame, so a video looks the same however fast the computer is. That is how the clips above were made.

## Status

**24 December 2026 · INKD Atlas** — [The planning tool](#inkd-atlas) behind Cinder Relay is shown here for the first time: maps, scenes, posing, missions and checks.

**24 December 2026 · Cinder Relay** — [The whole city](#cinder-relay) is in the game: nine districts, each with its own buildings, ground and light. A scripted test player with extra armor went from the start of every district to the door of its boss, and 544 checks of streets, stairs, lifts, bridges and walls passed. Playing it by hand is the next step.

**17 December 2026 · Phase 15** — [The Last Show](#the-last-show) ties a generated puzzle, a rescue elevator, a changing river and a live score into one game. Two rehearsals let designers compare the musical routes in Studio. Clean-machine and hands-on release checks remain open.

**17 December 2026 · Phase 14** — [Persistent Worlds](#persistent-worlds) adds a two-chapter river crossing. A road, a working drain and a washed-out bridge all carry over. Players can rewind a decision or resume from a saved checkpoint.

**17 December 2026 · Phase 13** — Verified Generation tested 36 rooftops in *Sky Freight*. Thirteen passed on the first run. The other 23 passed after Studio cleared the blocking crate and sent the courier back to the start.

**17 December 2026 · Phase 12** — Puzzle Intelligence is live in Studio v2. *Signal House* completed the same keyboard challenge in Studio and the web and Windows players. Each run asked for a clue, sent too early, recovered with one light still on and finished the transmission.

Studio saved the solution as a 13-step test and replayed it after reopening. A separate test placed a wall across an otherwise valid route. The character failed to reach the first switch and the test caught it. All 2,591 engine cases passed, including the 2,575 from Phase 11.

**16 December 2026 · Phase 11** — Living Prefabs brings the Rescue Elevator to Studio v2. Harbor Rescue and Polar Relay ran in Studio, on the web and in Windows builds. In a restored copy of Studio, both lifts held their riders during a power cut and finished the trip when power returned. The second harbor lift stayed downstairs.

All 2,575 automated engine tests passed across 239 files, including the 2,560 cases from Phase 10. The 15 new cases cover placement, copying, saved power, travel and recovery.

**16 December 2026 · Phase 10** — INKD passed 2,560 automated engine tests across 238 files. What If Director reproduced both outcomes in two earlier projects. A new regression caught a one-byte change to the concert audio. Studio reopened the saved comparison from a restored backup.

The Blackout, seven earlier games and a starter project ran in both web and Windows builds on one Windows machine. The concert also ran in Studio v2. The music ran continuously in individual tests on all three players. During simultaneous graphics tests, long stalls sometimes interrupted playback.

Release checks still include listening to the music and transitions, trying a physical controller, playing without assistance, testing the native replay save dialog and installing on a clean machine.

## Terms

All rights reserved. Screenshots and clips are shown to illustrate the project and may not be copied, redistributed or used to train other systems without permission. No source code or implementation details are published here.
