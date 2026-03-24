# Sandfall Lab

A browser-based falling-sand simulation with paintable materials, electricity, weather, and temperature controls.

## How to Run

1. Open `index.html` in any modern browser.
2. Paint materials on the canvas with your mouse or touch.

## Core Controls

- Material buttons: select what to paint.
- Brush Size: change the paint radius.
- Speed: change simulation speed.
- Temperature: global heat/cold (freezes, melts, evaporates).
- Pause/Play: stop or resume the simulation.
- Clear: wipe the world.

## Categories

Use the category buttons to filter materials:
- Nature
- Electricity
- Fire
- Toxic
- Artificial
- All

Wall and Erase stay visible in every filter.

## Materials and Behaviors (Short Version)

### Nature
- Sand: falls and piles.
- Water: flows, makes mud with sand.
- Ice: melts near heat.
- Snow: melts faster than ice.
- Steam: rises and condenses into water.
- Mud: slow flow, dries into sand away from water.
- Salt: dissolves in water.
- Stone: heavy granular.
- Plant: grows near water, burns with fire.

### Fire
- Fire: burns flammables and creates smoke.
- Lava: thick flow; cools into stone in water, fuses sand into glass.
- Smoke: rises and fades.
- Glass: solid, created by lava + sand.
- Oil: flammable liquid.

### Toxic
- Acid: corrodes sand, wood, plant; slowly weakens stone and walls.

### Electricity
- Spark: electric arc that travels through conductors.
- Metal (iron): conductor that also moves like a heavy solid.
- Copper: static conductor.
- Magnet: pulls nearby metal.
- Battery: powers conductors and emits sparks.
- Light: glows when connected to a powered circuit.

### Artificial
- Metal, Copper, Magnet, Battery, Light, Glass, Wall.

## Circuits and Electricity

- Place a Battery, connect it to Copper or Metal, and add a Light to the same network.
- Conductors carry power; lights glow when connected.
- Powered conductors heat nearby flammables; after about 5 seconds of contact they ignite.

## Weather and Temperature

- Rain: spawns water drops.
- Snow: spawns snowflakes.
- Wind: pushes gases and light particles sideways.
- Temperature:
  - Below 0: encourages freezing and condensation.
  - Above 0: encourages melting and evaporation.

## Tips

- Try layering oil over water, then add fire.
- Run lava through sand to create glass veins.
- Build channels with walls to guide fluids.
- Make a copper circuit from a battery to a light.

## Troubleshooting

- If performance feels slow, lower the Speed value or paint fewer particles.
- If the page looks blurry, check your browser zoom level.

## Play Online

https://adhrit-sandfall-lab.onrender.com
