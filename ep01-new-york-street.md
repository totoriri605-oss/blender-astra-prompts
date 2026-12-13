# EP.01 — New York Street (Mercer St, SoHo)

A walkable New York street in Blender: yellow cabs, a corner café, puddles, manhole steam, pigeons, and a 10-second walking shot at golden hour. Every step below was one plain-English prompt to GPT-6.3 Astra.

![Final render](ep01-after.jpg)

Steps 2–5 are the four realism tricks from the viral Astra 3D demo: **light, lens, wear, motion**.

![Four steps](ep01-4steps.jpg)

---

## Step 0 — Starter (build the street)

```text
In Blender, build a street-level scene of Mercer Street in SoHo, New York. Brick buildings with fire escapes, a corner café with a lit sign, a bookshop, street trees, a fire hydrant, a sidewalk chalkboard sign, and two yellow cabs plus one black sedan on the road. Put the camera at the end of the sidewalk looking down the street. Save the file and render a preview.
```

## Step 1 — Fix what's broken

```text
Something semi-transparent is blocking the camera, and a flat gray plane is covering the sky. Find those objects and hide or delete them so the sky is open. Tell me the object names you changed.
```

## Step 2 — Light (biggest impact)

```text
Switch to golden hour. Low, warm sunlight coming between the buildings, long shadows on the street, and a light volumetric haze so you can see god rays. Use a sunset HDRI so the windows and cabs reflect it. Turn the street lamps and café sign on softly.
```

## Step 3 — Lens

```text
Put the camera at human eye level (1.6 m) with a 20 mm wide lens. Add a subtle bodycam look: slight lens distortion, soft vignette, light film grain.
```

## Step 4 — Wear and detail

```text
Make the street feel lived-in: puddles with reflections on the asphalt, manhole covers with rising steam, stains, fallen leaves, graffiti and flyers on the walls, grime and rust streaks on the buildings, a few trash bags by the curb.
```

## Step 5 — Motion

```text
Add 5–6 pedestrians and a few pigeons. Animate a 10-second shot where the camera walks down the sidewalk with a slight handheld bob, and have one cab drive past. Render it as an MP4.
```

---

## Honest notes

- Early renders had a see-through panel blocking the view. Step 1 fixed it.
- Light made the biggest difference. Lens, wear and motion were the polish.
- Total time: one afternoon, with zero prior 3D experience.

[← Back to all episodes](README.md)
