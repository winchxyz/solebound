# SOLEBOUND — The Last Cobbler of Ashmarrow

**Made by [winchxyz](https://github.com/winchxyz) with Claude Opus 5**

A shoe-repair simulator about roads that remember. One HTML file, no dependencies, no asset files — every polygon, texture, sound and note is generated at runtime from code.

⭐ **[Star this on GitHub](https://github.com/winchxyz/solebound)** if you like it.

![The workshop](press/03-workshop.png)

## Play

Download **`SOLEBOUND.html`** and double-click it. That's the whole game.

It needs a browser with WebGL2 (Chrome, Edge, Firefox, Safari 15+) and nothing else.

If you'd rather serve it over http — saves persist more reliably on a real origin, and you can open it from another device on your network:

```bash
node serve.js
```

then visit `http://localhost:8123`.

## The premise

Ashmarrow was built on *listening stone* — pavement that takes an impression of every step laid on it. For four hundred years the city's cartographers drew no maps; they knelt and read the road.

Then the people stopped walking. Unwalked, listening stone forgets, and as the roads forgot, the districts went with them — unhooked from memory and drifted off into the Hush.

Memory soaks upward. Stone into sole, sole into leather. A worn shoe is a reliquary of a route. Mend the shoe *faithfully* — every stitch where the old stitch was — and the road it walked remembers itself back into being.

You have inherited the last shop on Lamplight Row. Twelve days. Twelve pairs.

## How it plays

Day one walks you through it: a card in the corner advances as you actually do each thing. Whichever station you pick, **that instrument comes off the bench and into your hand** — the brush rides the leather and wobbles with your stroke, the awl dips on every stitch, the hammer swings on the beat, the heat iron glows.

| Station | What you do |
|---|---|
| **Inspect** | Your lamp throws a pool of light; faults glimmer inside it. The whole shoe also renders as a **wear map** — heat where the walking landed — and once the order is logged you must **read the tread**: did this one land on the heel, run on the forefoot, roll to the outside edge? The wear is the evidence, the customer's talk is the corroboration, and reading it right is worth more than a perfect polish. |
| **Clean** | Hold and sweep. Grime packs into the welt, and a stroke running *along* the shoe rides straight over it — cross the seam and it lifts. |
| **Mend** | *Awl & Thread* follows a parted seam end to end; stay on the glowing line. *Patch* covers holes. *Burnisher* rubs out scuffs and cracks. |
| **Sole** | Heat the adhesive, peel the old sole, drag the new one until it seats, then nail the welt on the beat. |
| **Finish** | *Conditioner* feeds dry leather — it deepens the colour, settles fine cracking, and raises the ceiling on your shine. *Dye* is stored per texel, so you can lay down more than one colour. Then *polish* in small circles — scrubbing in one place burns the grain. |

The Guild grades **faithfulness, not newness**. Dye a shoe that wasn't to be dyed, burn the grain, or erase a mark the owner told you to keep, and no amount of shine will save the grade. Several customers will tell you exactly which damage is the point.

Time is only spent while your hands are working. Thinking is free.

**Controls** — drag off the shoe to turn it; the surface follows your pointer, and it keeps spinning when you let go · `Q`/`E` spin · `F` flip · `R` reset · scroll to zoom · `1`–`6` stations · `Space` to strike a nail · `J` journal · `H` help · `Esc` pause.

**Assist is on by default** (Settings → Assist): wider timing windows, patches that snap to the hole they belong in, a sole that magnetises into place, and a plain-English prompt whenever a step goes a few seconds without progress. Turn it off for the strict Guild version. Both turn axes can be inverted independently.

## Reading the tread

The same boot, two different owners. Heat marks where the weight kept landing — the front for someone up on the forefoot, the back for a heel-lander.

| Runs on the forefoot | Lands on the heel |
|---|---|
| ![forefoot wear](press/08-wear-toes.png) | ![heel wear](press/07-wear-heels.png) |

## Before and after

Every delivery opens with the pair as it arrived beside the pair as it leaves.

| As it came in | As it leaves |
|---|---|
| ![before](press/01-before.png) | ![after](press/02-after.png) |

## What's under it

**Rendering** — WebGL2, hand-written GLSL:

- Physically-based Cook-Torrance GGX with height-correlated Smith visibility, Burley diffuse, and a second **clearcoat lobe** for wax, so polish is a real material change
- 16-tap rotated-Poisson PCF shadows with normal-offset bias · hemispherical SSAO · analytic environment lighting with a split-sum BRDF approximation
- Karis-weighted bloom pyramid (firefly-suppressing), incandescence-gated radial god rays, ACES → sRGB → grade → FXAA, chromatic aberration, vignette, grain, dither
- Supersampled internal resolution with a hard pixel ceiling for high-DPI panels

**Geometry** — everything lofted at load time:

- Shoes are built from **parametric last profiles**: width, height and topline curves loft into two quarters that meet at the toe and part at the throat, so the ankle opening and lace gap emerge from the geometry rather than being modelled holes. Eight styles are the same code with different curves.
- Welted soles swept from the outline as a closed cross-section ring, with heel ramp, toe spring, and a burnished edge distinct from the treaded ground face
- Laces are Bézier tubes through generated eyelet rings; leather grain is a two-octave Worley field baked to a normal/roughness/cavity map and sampled triplanar in object space

**Interaction** is resolved in **world space, not texture space**. The atlas is strongly anisotropic — the sole packs a whole cross-section into 0.18 of `v` while `u` spans the length — so anything measured in UV smears and drifts off the pointer. The shoe is parametric, so a texture coordinate is inverted back to an exact surface point and normal analytically; every radius is metres, each brush stamp is scaled by the local UV→world jacobian, and strokes are clipped to their own atlas band so painting the sole can never touch the upper. Orientation is a quaternion arcball about the camera's axes, so the drag reads correctly even with the shoe upside down.

**State** — the repair itself lives on the GPU:

- Three 1024² mask textures hold dirt, damage, polish, dye coverage, per-texel dye colour, stitching, patches, conditioner and burn
- Tools are brush quads rasterised into UV space with per-channel additive, reverse-subtract or source-alpha blending
- Progress is read back by generating the mip chain and sampling the 1×1 top level — a one-pixel GPU reduction per channel

**Audio** — Web Audio, fully synthesised: a generative four-mood score (filtered saw pads, FM bells, sub drone), convolution reverb from a procedurally generated impulse, and every tool is a filtered noise voice modulated by how you're actually moving.

Also: engraved procedural portraits drawn per customer, twelve hand-written jobs with grade-dependent outcomes, eleven recoverable memories, fifteen upgrades across five tools, three endings, and a save.

## Files

- `SOLEBOUND.html` — the game. This is the whole thing.
- `serve.js` — optional local server.
- `press/` — screenshots.
