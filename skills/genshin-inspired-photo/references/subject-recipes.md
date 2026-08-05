# Subject Recipes

## People and Creatures

Preserve identity before stylization:

- keep facial proportions, age, ethnicity, expression, gaze, hairstyle, pose, hands and body silhouette;
- translate hair into modeled grouped locks with root depth, overlap shadow, soft gradients and a few crisp directional highlights;
- render eyes with clear irises and catchlights without automatically enlarging them;
- simplify skin into sculpted 3D anime volume plus one controlled toon-shadow region, soft specular response and environmental bounce light;
- reinterpret existing clothing seams, prints, jewelry, bags and colors as the basis for constructed nation-compatible garments;
- add only one coherent decorative family: embroidery, metal filigree, elemental gem, sash, ribbon or regional textile;
- keep equipment complete and physically attached; translate modern equipment by function and avoid random weapons.

Read [character-rendering.md](character-rendering.md) whenever a person is visible. Use its 3D render specification and functional-equivalence matrix in the prompt.

For mixed photo scenes, apply the same renderer to person, animals and environment. Match key light, rim direction, contact shadow, atmospheric depth and material sharpness so the person never looks pasted in.

For pets and animals, preserve species, coat pattern, anatomy and expression. Use clean fur masses and a small elemental accent rather than turning every animal into a mascot.

## Landscapes

- preserve the horizon, terrain silhouette, water course, road, mountain, major tree and building positions;
- clarify foreground, midground and distant landmark;
- simplify vegetation into clustered painted masses with selective bright leaf tips;
- increase atmospheric depth using cool distance, mist layers and large cloud forms;
- add fantasy through plausible extensions: floating stone fragments, luminous plants, ancient carved ruins, elevated bridges, waterfalls or elemental weather;
- choose one primary addition at a scale that supports the existing terrain. In default Readable mode, give it a clear midground silhouette and connect it to a route and elemental function. In Strong mode, give it roughly 10–25% of frame width or comparable visual weight. Do not scatter unrelated fantasy objects;
- distribute recognition across a foreground route cue, one midground functional anchor and a distant promise. Do not confine all nation cues to a tiny lower corner;
- inspect the result at roughly 20% size. If the landmark, route or nation grammar disappears, enlarge or simplify the anchor rather than adding particles.

Keep landscapes bright enough to invite exploration. Dark scenes still need a readable route and landmark.

## Architecture and Interiors

- preserve footprint, height, roofline, openings, structural supports, facade rhythm and perspective;
- infer cultural cues from the original building and select the closest compatible nation card in [nation-atlas.md](nation-atlas.md);
- convert materials coherently: stone remains structural, wood remains load-bearing or decorative, metal and glass serve believable functions;
- use ornament on thresholds, capitals, railings, windows, signs and focal roof edges rather than every surface;
- add water, wind, light, plants, mechanisms or elemental energy as infrastructure, not pasted decoration;
- retain surrounding streets, landscape, people and scale cues.

Do not replace a modest house with a palace. Fantasy should amplify the building's existing type.

## Food and Objects

For food:

- preserve ingredient identity, count, doneness, portion, plate or bowl, and viewing angle;
- keep steam, glaze, sauce, crumbs, crisp edges and moisture physically plausible;
- simplify into clean painted shapes while retaining appetizing volume;
- derive garnish and plating motifs from ingredients or regional direction;
- add a restrained magical accent such as warm steam curls, cool sparkle, leaf glow, mineral sugar, or water-like sauce highlights;
- keep the dish edible and avoid plastic toy surfaces.

For products and objects:

- preserve function, dimensions, openings, controls and material boundaries;
- reinterpret trims, engraving, color blocks and light as fantasy craftsmanship;
- do not add labels, logos, runes or fake text unless explicitly requested.

## Mixed Scenes

When a person stands before architecture or landscape:

1. lock the person and pose;
2. preserve the main environmental geometry;
3. select one shared elemental direction;
4. let atmosphere and reflected light connect subject and world;
5. avoid independently styling each object into a different region.

When food is held by a person, preserve hands and grip before decorating the dish.
