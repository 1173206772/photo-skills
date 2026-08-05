# Prompt Recipes

Use these as structural guides. Replace bracketed details with the user's content and omit irrelevant clauses.

## Edit Template

```text
Use case: style-transfer photo edit.
Primary request: Transform the supplied photograph into a quiet Liminal Journey Film photograph while retaining the truth of the original moment.
Source image: The supplied image is the edit target and composition reference.
Preserve exactly: [identity, pose, gaze, clothing, subject count, important objects, architecture, terrain, perspective, and aspect ratio].
Scene and action: [describe what is already happening, plainly].
Composition: Use [portal view / distant witness / foreground veil / luminous path / quiet gesture]. Keep [subject scale and position]. Introduce no new frame or obstruction unless it is physically plausible in the existing scene.
Lighting and mood: [cool fog / storm gray / warm cabin / pastoral dusk / blue hour], restrained, observant, wistful, not theatrical.
Optics: [long-lens compression / shot through glass / shallow foreground defocus / slight motion softness], with one readable focus anchor and selective highlight halation.
Color and texture: Muted [palette], fine-to-medium film grain, reduced digital microcontrast, subtle highlight bloom, natural materials and skin.
Constraints: Preserve physical coherence. No new people or props. No watermark, username, logo, caption, fake signage, or illegible text.
Avoid: uniform blur, HDR, oversharpening, plastic skin, glossy commercial color, exaggerated orange-teal grading, surreal effects.
```

## Generation Template

```text
Use case: photorealistic cinematic still.
Primary request: Generate a quiet journey photograph that feels like a fleeting memory observed in transit.
Scene: [place, time, weather, and travel context].
Subject and gesture: [one person/object and one candid action].
Camera viewpoint: [inside a train/ferry/car/room, at a roadside, on a platform, or behind a nearby foreground object].
Composition: [dominant composition engine], [subject scale], deliberate negative space, believable perspective and depth layers.
Lighting: [specific natural or practical light path].
Optics: [lens feel and physical cause of softness], one readable anchor, selective flare or halation.
Palette and texture: [palette family], analog film grain, soft microcontrast, restrained saturation.
Mood: [quiet, tender, lonely, ominous, hopeful, dreamlike], understated and unstaged.
Constraints: Natural anatomy and physics; no text, branding, watermark, username, decorative border, or fake signature.
Avoid: generic travel postcard, fashion pose, HDR, uniform blur, excessive bloom, fantasy objects, or copied reference composition.
```

## Intensity Modes

### Faithful

Use for a source image the user already likes. Preserve crop and geometry. Apply restrained color, grain, selective softness, and a mild focus hierarchy. Do not add a portal or move the subject.

### Cinematic

Allow a modest crop or small subject-scale adjustment, stronger depth separation, a clearer light path, and one plausible foreground or atmospheric layer. Preserve scene truth and identity.

### Dream Memory

Use stronger foreground diffusion, haze, motion softness, halation, and negative space. Keep one visual anchor and enough spatial truth that the image remains photographic rather than abstract.

## Ready Recipes

### Fog Transit

```text
A lone traveler beside a train in dense morning fog, photographed from a low platform viewpoint. Repeating gantries and the train form converging lines into the mist. The traveler is small and candid, walking rather than posing. Cool gray-teal atmosphere, wet charcoal surfaces, a single rhythmic strip of warm amber platform lights, long-lens compression, fine grain, soft distance, restrained halation. Keep the traveler and train readable. No text or watermark.
```

### Window or Mirror Journey

```text
Photograph the landscape through a physically believable vehicle window or side mirror. Let the dark interior, door edge, hand, or seat softly occupy part of the foreground while the reflected or external road remains the narrative anchor. Warm late light or cool blue hour, slight glass haze, selective focus, natural motion softness, fine analog grain. The framing must feel accidental and inhabited, not like a decorative border.
```

### Storm Witnesses

```text
Two soft, out-of-focus observers in the near foreground watch a distant wave or storm event. Keep the event and horizon as the sharp-enough focus plane. Nearly monochrome cool gray palette with muted sand brown, compressed distance, sea spray, low contrast air, natural scale and tension. No disaster spectacle, no added debris, no typography.
```

### Pastoral Memory

```text
A solitary person crossing broad muted-green hills while carrying one emotionally vivid object such as flowers or a bag. Photograph from far away with long-lens compression and gentle motion softness. Desaturated olive slopes, cream clothing, a restrained rust-red accent, warm fading light, grain and reduced microcontrast. The figure is small but unmistakable; the scene feels candid, tender, and slightly unreachable.
```

### Distant Sea

```text
A tiny lone figure near the ocean horizon, surrounded by quiet sky and reflective water. Extreme but intentional negative space, a soft foreground layer of sunlit bokeh or wet glass, pale teal-gray palette, faint warm reflections, low contrast, fine grain. Maintain one clean horizon and a readable silhouette. Avoid postcard saturation and uniform blur.
```

## Personalization Mapping

Translate the user's wording into controlled changes:

- **“更清晰 / clearer”** — strengthen the anchor and horizon; keep softness only in foreground or atmosphere.
- **“更梦幻 / dreamier”** — increase diffusion, haze, and negative space; do not erase all edge structure.
- **“更暖 / warmer”** — warm highlights and practical lights; keep shadows neutral or olive rather than orange.
- **“更冷 / colder”** — shift air and shadows toward slate, gray, and cyan; retain one subdued warm accent when useful.
- **“更孤独 / lonelier”** — reduce subject scale, increase distance and negative space, simplify object count.
- **“更有人情味 / more tender”** — move slightly closer, emphasize a hand, newspaper, flower, luggage, or everyday gesture.
- **“不要人物 / no people”** — use a moon, vehicle, wave, building, road bend, or reflection as the lone anchor.
- **“人物近一点 / closer person”** — let the subject occupy 25–40%, retain environmental framing, and avoid turning it into a studio portrait.
- **“保留原构图 / preserve framing”** — use Faithful mode and do not fabricate a window, crop, or relocate the subject.
- **“像偷拍 / candid”** — use an off-center viewpoint, partial obstruction, natural gesture, and imperfect timing without implying invasive or unsafe conduct.
