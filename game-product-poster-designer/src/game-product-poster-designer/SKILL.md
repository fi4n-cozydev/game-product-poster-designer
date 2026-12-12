---
name: game-product-poster-designer
description: Design and generate video game character promotional posters that showcase a specific product, weapon, or toy alongside its complete accessory and packaging breakdown. Use when the user asks to generate a game character holding a reference item, create a product poster with brand/model text and box-package components, or replicate the senior graphic game designer poster workflow.
---
# Game Product Poster Designer

Design cinematic 2.5D/3D video game character promotional posters that accurately feature a reference product (such as a toy gun, weapon, or gadget) held naturally by a custom character, complete with brand typography and a full component/packaging HUD panel at the bottom.

## When to Use

- The user uploads product reference images (which may be a combined single-sheet infographic containing both the main product and an accessory checklist/table, or separate product and package images) and asks for a promotional poster or video game character concept.
- The user specifies brand names, model numbers, character traits (e.g., Korean smart fit-exercise-suit or military nano-suit, game/anime character inspiration, sidekick pet), and layout positions (top-left, top-right, bottom-center).
- The user invokes `@game-product-poster-designer`, `/game-product-poster-designer`, or asks to generate a new product poster using their established template.

## Core Design Principles & Workflow

### 1. Exact Product & Grip Fidelity (Hard-Surface Accuracy)

- Inspect all uploaded product reference images carefully before generating.
- Preserve the exact geometry, proportions, barrel count, vents, scopes, bipods, grips, surface material (e.g., matte black nylon/plastic vs. glossy metal), and printed markings/decals on the product without altering details.
- Match the character's hand placement to the actual physical handles, foregrips, and triggers of the product, adjusting only the viewing angle to fit the character's action pose naturally.
- The character must hold only **one** primary weapon/product (the exact reference item) and never dual-wield or add extra invented weapons.

### 2. Complete Component & Packaging Breakdown (Bottom-Center HUD Panel)

- Never simplify a multi-item package reference image into just a plain cardboard box.
- Parse both visual accessory diagrams AND text-based configuration/specification tables (such as Chinese product spec sheets listing batteries, USB cables, gel balls, manuals, targets, sights, magazines, and boxes) to extract **every single element** included in the package.
- Frame all components and the product box inside a clean, semi-transparent sci-fi HUD / blueprint display panel at the **bottom-center** of the poster so the layout looks like an official in-game weapon bundle showcase.
- Synchronize any model/brand code printed on the box inside the panel to match the user's requested poster title/model number, while keeping all original localized labels (such as Chinese component names and quantities) sharp and legible underneath each corresponding part.

### 3. Character & Environment Integration

- **Style & Rendering:** Blend realistic 3D facial rendering with stylized 2.5D game art aesthetics, giving the character expressive, large eyes that look directly into the camera to engage the viewer, paired with attractive, confident lips and a playful yet sexy action pose.
- **Authentic Human Skin Fidelity (When Realistic / Human Skin Mode is Requested):**
  - **Skin Texture & Micro-Pores:** Render realistic fine pores across the face (cheeks, T-zone, forehead) and exposed midriff, subtle natural skin creases around the eyes, lips, joints, and waist, plus delicate vellus hair catching rim light.
  - **Subsurface Scattering (SSS):** Simulate natural blood-flow warmth and translucent skin undertones (warm peach/pink undertones on ears, nose tip, cheeks, and fingertips) rather than flat plastic or doll-like smoothness.
  - **Natural Specular & Moisture Sheen:** Add realistic satin-matte skin oil reflection and fine athletic perspiration sheen on high points (cheekbones, nose bridge, collarbone, and toned midriff) matching the combat/exercise context.
  - **Organic Imperfections:** Include subtle natural beauty marks, faint freckles, and authentic skin tension/folds where straps, gloves, or grips press against the body.
- **Character Aesthetic (Default & Customizable):** Adult female Korean character inspired by game/anime archetypes (such as Valorant agents or provided character references), dressed in a sleek **smart fit-exercise-suit** or **military nano-suit** featuring a midriff-baring/cropped athletic top, accentuated upper-body fit, and tactical gear attachments on the shoulders and thighs.
- **Color & Hair Styling:** Render the outfit in a harmonious, randomly mixed two-tone color palette (`mix-2colour`, or user-specified colors) with metallic/technical fabric sheen. Support detailed hair styling such as bangs with multi-tone gradient highlights (e.g., black-to-white-to-blue) when requested.
- **Companion Pet:** When requested or fitting the playful vibe, include a cute stylized companion creature perched on the character's shoulder (e.g., a playful white fox or mythological baby deity creature like baby Thor/Loki).
- **Framing & Aspect Ratio:** Medium close-up, **half-body** shot in **2:3** vertical poster aspect ratio (unless specified otherwise).
- **Background & Lighting:** Place the character in a dynamic game-inspired environment (e.g., Valorant-style maps, sci-fi orbital space station, or post-apocalyptic zombie survival ruins) with atmospheric lighting, embers, and rim light reflecting naturally across the character, companion, weapon, and bottom HUD panel.
- **Real Camera Lens Depth & Clean Remake Support:**
  - When requested, render the background with authentic **real-world camera lens depth of field (bokeh)** so the character and weapon stand out with natural optical separation.
  - When the user asks to recreate or edit a poster with all text and HUD elements removed, omit all corner typography and the bottom HUD bar cleanly while maintaining the 2:3 framing and exact subject/weapon details.

### 4. Typography & Branding Layout

- **Top-Left Corner:** Render the brand name and code (e.g., `HANDI`, `JY`, `LEHUI 5656`, `Warhawk NO.777`) in a bold, metallic, industrial sci-fi font.
- **Top-Right Corner:** Render the model/poster title (e.g., `HD2628A`, `FAMAS`, `UZI MP2A1`) in matching bold futuristic typography with a subtle metallic edge and glow effect.
- **Bottom-Center Panel:** Maintain clean grid/slot alignment for all accessory icons, box art, and localized labels so nothing clips off the bottom edge of the 2:3 frame.

## Gotchas

- **Single-Sheet Infographic References:** Many product images combine the main gun at the top and a printed box + Chinese parts table at the bottom in one image. Always extract both the visual items (like the printed retail box) and the text-listed accessories (like battery, USB charger, gel balls, manual) into the bottom HUD panel.
- **Extra Weapons:** Do not generate secondary holstered guns, extra swords, or duplicate weapons; keep the focus strictly on the single reference product in the character's hands.
- **Model Number Sync:** Ensure the model code displayed on the box inside the bottom HUD matches the exact model code requested for the top-right corner.
- **Layer Separation:** Blend ambient lighting and atmospheric particles over the edge of the bottom HUD panel so it feels integrated into the poster rather than pasted on top.
