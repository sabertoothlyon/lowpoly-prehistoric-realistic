# Prehistoric Showcase — Realistic

A realistic rebuild of the [Low-Poly Prehistoric Showcase](https://sabertoothlyon.github.io/lowpoly-prehistoric/),
keeping the same eight-animal roster and showcase controls — Velociraptor, Triceratops,
Stegosaurus, Spinosaurus, Parasaurolophus, Brachiosaurus, Ankylosaurus and Allosaurus —
with the flat-shaded primitives replaced by an anatomical, procedural treatment.

**Live:** https://sabertoothlyon.github.io/lowpoly-prehistoric-realistic/

![Screenshot](screenshot.jpg)

## Controls

Drag to orbit, scroll or pinch to zoom, right-drag to pan. Hover to identify an animal,
click one to zoom in, or use the category buttons to filter the showcase. The ☰ panel
toggles patrol for all eight animals, fires the selected animal's action (pounce,
lunge-bite, bound, charge, tail/club swing, neck sweep + stomp), and sets gait speed.

## What's different from the low-poly original

- **Anatomical forms** — subdivided, smooth-shaded muscle masses (thighs, hamstrings,
  trapezius, jaw muscles, ribcage) and tapered tubes with muscle-belly radius profiles
  instead of icosahedrons and 6-sided cylinders. fBm noise breaks up every silhouette,
  and small asymmetries (horn lengths, head tilts, surface noise) keep animals from
  looking stamped out.
- **Procedural skin** — tileable Voronoi scale textures generated on canvas at load:
  color, normal and roughness maps from one cell field, in four scale sizes (fine raptor
  skin to ankylosaur armor). Countershading and striping are painted as vertex colors.
- **Feathers** — the Velociraptor wears alpha-card feathers (barred barbs drawn on
  canvas): arm primaries and coverts, a tail fan, crest and downy back cards.
- **Eyes and wet details** — layered eyes (eyeball, fibrous iris, pupil, glossy cornea,
  blinking lids, brow ridges), wet-look nostrils, tongues, beaks, horns and claws with
  clearcoat specular.
- **Light through skin** — a subsurface-scattering approximation injected into the
  standard material: fresnel rim plus sun backlight, strongest on the Spinosaurus sail,
  Stegosaurus plates and feathers.
- **Idle life** — breathing ribcages, look-around head motion, occasional jaw gapes,
  blinks, and spring-physics secondary motion in tails, the Brachiosaurus neck,
  throat dewlaps and fluttering feathers.
- **Locomotion for all eight** — every animal patrols a short ellipse around its home
  spot with a foot-locked gait: bipeds alternate, quadrupeds walk a lateral sequence
  (LH → LF → RH → RF) at high duty factor. Two-bone IK knee/ankle (hind) and
  elbow/ankle (front) pivots plant each foot world-fixed through stance and keep it
  flat to the surface normal; stride length and duty factor warp with speed so feet
  never skate. Pelvis/chest counter-rotation on the bipeds, whole-body sway against
  head and tail on the quadrupeds, additive lean into acceleration and turns,
  overlapping arm/elbow/dewlap/tail/neck springs, and a kinetic-chain wave from
  pelvis to head and tail tip. Actions run anticipation → hang → landing with
  motion-warped targets (pounce, lunge-bite/snap, bound, Triceratops charge) or
  in-place displays with locked feet (Stegosaurus/Ankylosaurus tail swings,
  Brachiosaurus neck sweep + forefoot stomp); every transition inertializes
  through spring pose channels and decaying offsets, so nothing pops.

The scene around them got the same treatment: gradient sky with sun glow, soft shadows,
fog, noise-displaced ground, trees, ferns, instanced grass and rocks.

## Tech

One self-contained `index.html` (~100 KB). Three.js 0.160 loads from CDN with two
fallbacks (unpkg → jsDelivr → cdnjs); every model, texture and animation is generated
in code — no external assets. `?focus=Spinosaurus` deep-links a close-up and selects that animal, `?patrol0` starts everyone idle,
`?shot=1` hides the HUD for screenshots.

Honest note: this is stylized-realistic, not photoreal — the animals are still built
from blended procedural forms rather than sculpted meshes, and the vegetation is
deliberately simple. It reads as "the same showcase, grown up."
