# Character Rendering and Functional Redesign

Use this reference whenever a person is visible. The goal is a coherent, dimensional 3D anime game character who remains the same person and performs the same action, but belongs naturally in the selected nation.

## Contents

- [Priority Order](#priority-order)
- [3D Anime World Render](#3d-anime-world-render)
- [Functional Redesign Method](#functional-redesign-method)
- [Modern-to-Fantasy Equivalence Matrix](#modern-to-fantasy-equivalence-matrix)
- [Nation Material Dialects](#nation-material-dialects)
- [Prompt Block](#prompt-block)
- [Review Checklist](#review-checklist)

## Priority Order

Protect these in order:

1. identity, age, ethnicity, facial structure and hairstyle identity;
2. expression, gaze, pose, gesture, body proportions and action;
3. role and item function;
4. item attachment, grip, carried volume, broad silhouette and key color;
5. garment paneling, closures, materials, trims and ornamental detail;
6. logos, text and commercial styling, which may be removed.

Never preserve a logo or contemporary surface treatment by sacrificing world coherence. Never redesign an item so aggressively that its function becomes unreadable.

Apply these rules to every visible person. Simplify distant people, but convert their silhouette, clothing construction, materials and renderer; do not leave modern tourists beneath a fantasy landmark.

## 3D Anime World Render

### Face and Body

- Keep realistic source proportions with light anime simplification. Do not automatically enlarge the head or eyes.
- Build stable cheek, brow, nose, jaw, neck and hand planes. Use one primary toon-shadow band plus soft secondary bounce.
- Retain small identity cues such as eyelid angle, nose width, mouth shape, jaw width, hairline and facial asymmetry.
- Use clean skin roughness and restrained specular highlights; avoid porcelain plastic and airbrushed photo skin.

### Hair

- Model hair as large interlocking locks, not individual photographic strands or flat painted ribbons.
- Add root depth, overlap occlusion, a few flyaways and directional highlights consistent with the key light.
- Preserve source hairstyle, length, part, volume and color identity.

### Clothing

- Construct garments from layered meshes: base layer, outer layer, protective panel, closure, trim and optional accessory.
- Show thickness at collars, cuffs, hems, straps and armor-like panels.
- Place seams where fabric would join; let folds respond to pose, gravity and tension.
- Attach ornament to real construction lines. Never float embroidery, gems or metal pieces over cloth without support.
- Separate cloth, leather, metal, glass, wood and knit through roughness, highlight shape and edge treatment.

### Integration With the World

- Use the same key light, shadow softness, rim direction, color bounce and atmospheric depth on person and background.
- Add contact shadow beneath feet, hands, straps, bags, collars and overlapping layers.
- Let elemental or practical light reflect on nearby skin, hair, cloth and equipment.
- Keep detail frequency highest on face, hands and functional equipment, quieter on broad garment panels.

## Functional Redesign Method

For each visible garment or accessory, write:

```text
Source item: [item]
Protected function: [weather protection / storage / vision / recording / mobility / safety / communication]
Protected physical facts: [position, grip, straps, volume, silhouette, key color]
Nation translation: [new material, paneling, closure and restrained ornament]
Must remain recognizable as: [functional object category]
```

Use a **construction reset**, not a trim pass. Change at least two of: panel cut, closure system, collar or hood, material stack, hardware, body architecture, strap anchoring, or lens housing. Then add restrained ornament. If removing the ornament reveals the original modern product unchanged, the redesign failed. Favor a believable working outfit over ceremonial costume.

## Modern-to-Fantasy Equivalence Matrix

- **Waterproof shell or puffer:** weatherproof explorer coat with a new asymmetric or paneled front, integrated storm collar or short hood, waxed or alchemically treated cloth, leather-reinforced shoulders and articulated cuffs. Preserve weather protection, mobility, key color and broad volume; remove the modern zipper-grid and sportswear seam map.
- **Hoodie or sweatshirt:** soft travel tunic or layered knit under-jacket, same relaxed mobility and color block.
- **T-shirt or tank top:** breathable base tunic with reinforced neckline and nation-compatible edge binding.
- **Jeans or technical trousers:** fitted travel trousers with articulated knees, utility seams and durable woven panels; preserve movement and pocket function.
- **Sneakers or hiking shoes:** practical travel boots or flexible low boots with the same sole height, mobility and weather function.
- **Baseball cap or sun hat:** replace baseball panel seams, top button and long sports visor with a nation-compatible soft field hood, short-brim wool travel cap, beret-like scout cap or wrapped sun guard. Preserve shade function, crown volume and key color, but do not leave a recognizable baseball cap silhouette unless the user explicitly requests it.
- **Sunglasses:** tinted alchemical goggles, protective glass visor or compact field spectacles; preserve eye protection, lens position and hand interaction.
- **Camera:** rebuild the modern DSLR body into a fantasy optical recorder or survey camera: brass or dark-metal lens barrel, teal or clear optical glass, box or bellows-like body architecture, mechanical shutter housing, physical viewfinder and re-anchored leather strap. Preserve the recognizable lens, recording function, grip, scale and carried position. It must read as a camera but must not retain a modern DSLR body with decorative gold trim.
- **Phone:** compact communicator, map viewer or field notebook device with no readable UI; preserve hand grip and communication/navigation role.
- **Backpack:** adventurer field pack with the same body volume, shoulder straps, pockets and load distribution.
- **Cross-body bag:** travel satchel or document case with the same strap path, bag placement and capacity.
- **Umbrella:** mechanically or materially nation-compatible rain umbrella; preserve canopy, handle, weather protection and held pose.
- **Watch or fitness tracker:** compact timekeeping or navigation instrument worn at the same wrist.
- **Earbuds or headphones:** discreet communication or hearing-protection device; avoid large futuristic electronics unless the selected nation supports them.

If an item is already timeless and neutral, keep it. If the user explicitly says “保留原服装,” do not redesign it.

## Nation Material Dialects

- **Mondstadt:** canvas, soft leather, wool, pale metal, brass buckles, short cape or split coat, teal/navy/cream accents; practical knight, scout, bard or alchemist construction.
- **Liyue:** wrapped panels, side fastening, knotted cord, brocade focal trim, dark wood, jade-like glass and warm metal; retain practical movement and avoid ceremonial robe overload.
- **Inazuma:** crossover layers, short outer coat, sash or cord closure, lacquered protective panel, paper-light materials and dark metal; preserve function and avoid shrine-costume cosplay.
- **Sumeru rainforest:** breathable drape, fitted scholarly utility panels, botanical stitching, brass instruments, turquoise tile-like accents and ventilated footwear.
- **Sumeru desert:** sun-protective wraps, durable layered cloth, leather reinforcement, hammered metal and water-storage details; avoid generic “desert costume.”
- **Fontaine:** tailored technical coat, gloves, water-resistant cloth, fine leather, brass optical fittings, glass gauges and pearl/teal accents; machinery must serve a visible purpose.
- **Natlan:** athletic modular layers, protective pads, woven focal strips, bold color blocking, climbing or movement hardware; avoid generic tribal motifs and sacred-looking symbols.
- **Nod-Krai or northern direction:** winterized felt, knit, treated leather, dark metal, glass lamp or optical gear, insulated boots and restrained fur-like trim.

Use two or three material cues, not every cue in one outfit.

## Prompt Block

```text
Character renderer: coherent high-quality 3D anime open-world game character, not flat illustration. Preserve the real person's identity, age, ethnicity, facial structure, hairstyle identity, body proportions, pose, gesture and action. Use sculpted facial planes, modeled grouped hair locks, layered garment geometry with visible thickness, seams and closures, hand-painted albedo textures, material-specific roughness and highlights, controlled toon-shadow bands, ambient occlusion, contact shadows and environment-colored rim and bounce light.

Functional redesign: translate [source item] into [nation-compatible equivalent] while preserving [function], [attachment or grip], [volume], [broad silhouette] and [key color]. It must remain immediately recognizable as [object category]. Remove branding and modern commercial text. Do not copy an existing character costume and do not add unrelated armor, weapons or ceremonial accessories.
```

## Review Checklist

- Is this unmistakably the same person rather than a generic anime replacement?
- Are pose, hands, role and action unchanged?
- Does the person have modeled 3D volume rather than flat painted shading?
- Do face, hair, clothes and equipment share one coherent renderer?
- Do garment layers have thickness, seams, closures, folds and contact shadows?
- Does each redesigned item preserve its function, grip, attachment, volume and key color?
- Has each conspicuously modern item changed at least two construction systems, rather than receiving surface decoration only?
- Is the camera still a camera, the backpack still storage, and eye protection still wearable eye protection?
- Are all distant and background people simplified but fully converted into nation-compatible 3D anime civilians?
- Do clothing and accessories use only two or three coherent nation cues?
- Does the person receive the same light, atmosphere and ground contact as the environment?
- Is the result free of copied costumes, logos, readable UI, weapons added without cause and ceremonial cosplay overload?
