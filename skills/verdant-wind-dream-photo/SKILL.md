---
name: verdant-wind-dream-photo
description: Transform supplied tree, canopy, grove, grass, reed, or plant-heavy landscape photos—or written scene concepts—into dreamlike wind photography. Use when the user wants wind made visible through selective directional motion, controllable effect strength, stable structural anchors, source-aware natural color, and soft slide-film optics while preserving the source composition and identity.
---

# Verdant Wind Dream Photo

Create a finished bitmap image in which wind is the invisible protagonist. Preserve the photographed place and the structural identity of the subject; animate only materials that could physically move.

This skill borrows the production discipline of a strong poster skill—source analysis, a decisive visual concept, prompt compilation, generation, inspection, and targeted correction—but it must remain photography. Do not add typography, borders, paper, collage, or poster layout unless the user explicitly requests them.

## Core Contract

- Treat the supplied image as source of truth for composition, subject geometry, viewpoint, scale, and recognizable details.
- Keep trunks, major limbs, buildings, rocks, faces, and other structural anchors coherent and comparatively sharp.
- Render leaves, fine twigs, grass, reeds, loose cloth, or hair with one physically plausible wind vector and graduated motion.
- Treat motion strength and color strength as separate controls. Increasing wind must not automatically increase saturation or blue–green contrast.
- Default to source-aware natural color: atmospheric blue-grey distance, layered sage/fresh/olive greens, neutral dark bark, restrained chartreuse highlights, gentle bloom, and a softened slide-film finish. Use cobalt–chartreuse opposition only when requested or already supported by the source.
- Make the image feel captured in-camera: optical diffusion, slight halation, organic blur, and fine grain—not a digital smear filter.
- Generate the edited image by default. Return prompt text only when the user explicitly asks for a prompt.

## Workflow

### 1. Inspect the source

Use image inspection before writing the generation prompt. Build this private **Wind Card**:

- `anchor_subject`: the tree, grove, plant mass, or landscape element that must remain recognizable
- `protected_structure`: trunk silhouette, major branches, horizon, architecture, people, paths, or other fixed geometry
- `movable_material`: leaves, fine branches, grass, reeds, fabric, hair, mist, or clouds
- `wind_vector`: a single dominant direction plus optional mild turbulence
- `motion_hierarchy`: stable / lightly moving / strongly flowing zones
- `composition_mode`: rooted crown, canopy vortex, wind wall, or field lean
- `palette`: sky hue, foliage hue, bark/ground neutral, highlight temperature
- `wind_strength`: subtle / vivid / strong; infer from the request and prior feedback
- `color_strength`: natural / stylized; default to natural independently of `wind_strength`
- `source_locks`: elements that must not be invented, removed, duplicated, or restyled

If the source has no plausible moving vegetation, adapt the effect to the nearest flexible material rather than forcing a tree into the scene.

### 2. Choose one visual thesis

Complete this sentence before generation:

> The fixed **[anchor]** holds the frame while **[movable material]** streams **[wind direction]**, turning the scene into **[mood]**.

Use one dominant idea. Do not combine several incompatible wind directions, color treatments, or optical effects.

Select the composition mode that best fits the existing image:

- **Rooted crown** — full trunk or tree rises from ground; canopy sweeps while the base remains planted.
- **Canopy vortex** — extreme low-angle view; branches spiral overhead without bending the trunk into impossible geometry.
- **Wind wall** — close canopy or foliage fills most of the frame; directional flow creates a broad painterly field.
- **Field lean** — tree and grass share the same vector; the ground plane reinforces rather than competes with the motion.

Preserve the original crop by default. Recompose only when requested or when the source is a written concept.

Set strength before prompting:

- **Subtle** — short trails, mostly sharp structure, quiet movement.
- **Vivid** — wind reads immediately at thumbnail size; strong selective trails with believable photography. Use as the default.
- **Strong** — long coherent trails across all flexible layers and clear field-scale wind waves; keep fixed geometry sharp. Do not raise saturation unless the user separately asks for stronger color.

### 3. Compile the generation prompt

Write one decisive four-part prompt rather than a list of adjectives:

1. **Source lock:** identify the input image, exact viewpoint, anchor subject, silhouette, crop, and protected details.
2. **Wind staging:** specify the composition mode, dominant wind vector, and the stable-to-moving hierarchy.
3. **Color and light:** preserve or gently harmonize source color by default. Specify atmospheric blue-grey distance, varied natural greens, neutral dark bark, directional highlights, deep but readable shadows, and restrained bloom. Reserve cobalt/ultramarine plus chartreuse for explicit stylization.
4. **Optical finish and exclusions:** request dreamlike in-camera long-exposure character, organic selective blur, slide-film saturation, fine grain, and explicitly forbid whole-frame camera shake, liquefied trunks, duplicated branches, synthetic neon, illustration, text, logos, and watermarks.

Always say that the trunk and major limbs remain anatomically coherent and sharper than the foliage. For people or architecture in the frame, protect identity, pose, facial features, clothing logic, and structural lines.

Read [references/visual-system.md](references/visual-system.md) for the visual grammar, adaptation rules, and correction recipes.

### 4. Generate and inspect

Generate with the supplied image as the image-edit reference. Then inspect both full view and thumbnail view.

Check in this order:

1. Source composition and anchor identity are preserved.
2. Wind reads instantly from the foliage or flexible material.
3. Motion follows one dominant vector and has depth-dependent variation.
4. The trunk and major branches remain coherent rather than melted.
5. Blue, green, and dark neutral colors feel photographic rather than neon; strong motion does not cause extreme color contrast.
6. The thumbnail has one strong silhouette and clear motion rhythm.

### 5. Apply one targeted correction

If the result misses, revise only the failing dimension:

- **Everything is blurry:** lock camera and background; sharpen trunk, major limbs, horizon, faces, and architecture; blur only flexible material.
- **Wind is weak:** lengthen leaf and grass trails in the established vector; increase separation between stable and moving zones.
- **User wants stronger intensity:** raise only `wind_strength`; keep the current palette, exposure, composition, and fixed geometry locked.
- **Tree geometry melted:** restore the exact source silhouette and branch junctions; confine deformation to fine twigs and foliage.
- **Looks like a filter:** add local variation, occlusion, crisp bark detail, depth-aware blur, fine grain, and optical bloom; remove uniform blur.
- **Colors are synthetic:** reduce saturation, protect bark neutrals and highlight rolloff, and keep chartreuse only in illuminated foliage.
- **Too dark:** lift midtones and translucent leaf highlights while retaining deep bark contrast.
- **Too generic:** strengthen silhouette, directional wind rhythm, depth separation, and slide-film softness first. Increase cobalt–green opposition only if the user wants a more stylized palette.

Do not redesign the whole image after a near miss.

## Hard Failures

Reject or correct any result with:

- whole-frame motion blur or obvious camera shake
- rubbery, twisted, split, or duplicated trunks
- several contradictory wind directions
- evenly smeared foliage with no depth or branch structure
- neon-green clipping, crushed black masses, or plastic HDR texture
- painterly/anime rendering when photography was requested
- invented text, logos, UI, borders, paper, or poster decoration
- erased people, buildings, animals, paths, or meaningful source details
- copied social-platform watermark or account text from a reference image

## Output

Return the generated image and a short note naming the preserved anchor, wind direction, and optical treatment. Do not expose the private Wind Card or full prompt unless the user asks for them.
