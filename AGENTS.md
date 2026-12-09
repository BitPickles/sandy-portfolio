# Prototype Instructions

## Ambient infinite canvas homepage (latest user direction, 2026-12-09)

- This directory is a separate **Demo** copied from the original Crypto3D gallery Site; do not change or publish over the original Site.
- Preserve the approved public covers, the 2.7-second cinematic opening, the fast long-form case studies, and the mathematically seamless two-dimensional canvas.
- After the cinematic opening, show **one homepage**: an editorial project directory with three terse groups (业务、研究、探索), five projects, and a standalone 关于 3D entry.
- **Future Atlas 未来志 is temporarily withdrawn at the user's request.** Omit its entry, details, artwork, preloads, opening card, and ambient background card from the published website. Restore only when the user asks. Its earlier source and assets remain recoverable through Git history.
- **AGI / 通用人工智能 is not the user's work or business.** Remove its project, details, covers, preloads, opening card, and background card. Do not present AGI research as their work. The public introduction should describe the actual activities: 加密内容、市场研究与海外播客译配.
- Reveal the complete homepage during the last cover's exit. Keep the directory and its ambient background in the same reveal, with no standalone canvas or pause between the opening and the homepage.
- The user selected the original 2.7-second opening after reviewing the filmstrip and fast sweep previews. Use the original alternating cover paths for the live opening.
- Use lightweight covers in the opening, ambient canvas, and homepage preview. Prioritize the first cover and keep the original full-resolution artwork in project details.
- Let the artwork fill the homepage preview frame edge to edge. Match the frame to the covers' 16:10 aspect ratio and clip the image to the rounded corners.
- Use the supplied public destinations for the YouTube channel, Crypto3D 数据站, 什么值得挖, and X. Identify 什么值得挖 as a member sign-in entry when linking to its public landing page.
- Keep a visible, direct link to X @22333D in the homepage header beside the contact button.
- The podcast is **前沿译本**, now **已上线** on Xiaoyuzhou at `https://www.xiaoyuzhoufm.com/podcast/6af2bb379509c9c63ae0ddc6`. Use its current black-and-gold cover from the podcast page, preserve all lettering on the square cover, and use its lightweight version in the opening, background, and homepage preview. Keep the original artwork in details.
- Use the approved covers for 3D 加密频道 (YouTube mark and layered video thumbnails), 会员社区 (silver community card), Crypto3D 数据站 (layered interface screenshots), and 什么值得挖 (mining strategy sheets).
- Reuse the infinite field of public covers **only as a gently, continuously moving ambient background** under a tasteful transparent/frosted-glass directory. No duplicate canvas entry CTA, mode toggle, or independent gallery interaction.
- The background must not intercept foreground interactions, should pause behind a detailed story, and must stop moving for visitors who prefer reduced motion. Returning from a project must not replay the cinematic opening.
- Favor refined light editorial typography, existing original artwork, restrained translucency, strong text contrast, and satisfying motion; no decorative sphere or unrelated floating object.
- **Naming and copy update:** Never surface the user's real name anywhere in the Site (page copy, metadata, quotes, details, or footer). Public shorthand and signature: **3D**. Full alias: **Sandy**. Remove decorative text counters and repetitive labels such as 个人档案, 研究与新项目, and bilingual metadata in the overview. Let the project list itself explain the breadth.

## Durable creative direction (user-confirmed, 2026-11-08; overrides older orb ideas)

- Primary visual reference: the **expanded portfolio grid/gallery** visible in the user's attached screenshot of `https://angelo.so/`, not its initial home sphere.
- The user explicitly **does not want any spheres, floating balls, orbit/concentric navigation, or globe gimmicks**. All former orb navigation/assets must be absent from the rendered UI.
- Home must load directly into a generous white editorial project gallery: a big, three-column partially edge-clipped grid of pale-gray rounded rectangular mats, oversized white gutters, refined distinct design imagery centered inside mats, small fixed footer signature/social/contact, and a small top-right close control. Source image: `/workspace/scratch/16a5064905ba/upload/image(20261107-203922).png`.
- **Infinite canvas:** The public covers repeat with mathematically seamless wraparound in both axes. Preserve the scale, white mats, and gutters of the Angelo-style cards under the directory. Fill the eight-slot tile with the remaining six covers, repeating public covers in the extra slots.
- **Cinematic opening:** On first page entry, play the 2.7-second sequence of the six public covers with dynamic motion blur. The last card transitions directly into the directory homepage with its ambient canvas. Respect reduced-motion preferences and let visitor input skip the intro immediately.
- Art direction: premium Apple-like minimal restraint and craft, *not* a generic glassmorphism UI, excessive effects or prefab template. Original artwork has vibrancy; gallery and detail chrome stay almost-white.
- Projects and works: 3D 加密频道, 会员社区, Crypto3D 数据站, 什么值得挖, 前沿译本, and 关于 3D.
- User repeatedly called previous examples too generic/ugly. Fidelity to the attached gallery screenshot outweighs reintroducing novelty not present in the reference.

Run the local server yourself and open the preview in the browser available to this environment. Do not give the user server-start instructions when you can run it.

Before making substantial visual changes, use the Product Design plugin's `get-context` skill when the visual source is unclear or no longer matches the current goal. When the user gives durable prototype-specific design feedback, preferences, or decisions, record them in `AGENTS.md`.

When implementing from a selected generated mock, treat that image as the source of truth for layout, component anatomy, density, spacing, color, typography, visible content, and hierarchy.

Build app UI in `src/`. Keep `.openai/hosting.json`, `worker/index.js`, `scripts/prepare-sites-build.mjs`, and `tests/sites-worker.test.mjs` intact so the same local prototype can be handed to Sites. Before a Sites handoff, run `npm run build` and `npm run test:sites`; the build must leave `dist/client/index.html`, `dist/server/index.js`, and `dist/.openai/hosting.json`.
