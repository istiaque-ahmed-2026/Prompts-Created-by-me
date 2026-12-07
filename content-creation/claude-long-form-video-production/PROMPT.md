# Claude Long-Form Video Master Prompt

## Main project prompt

This is a large-scale, long-form professional video production project, typically ranging from 10 to 20 minutes. The exact duration will depend on the provided script, voiceover, and project requirements.

I am using the Claude Free Plan and am willing to continue the project across multiple usage limit resets. Do not rush to complete the entire video within a single session. Prioritize quality, creativity, accuracy, and visual consistency over completion speed.

Follow these project management instructions:

- Maintain a single, well-organized codebase throughout the entire project.
- Establish a master design system before beginning production.
- Maintain consistent animation styles, typography, color palettes, character designs, visual elements, and transitions.
- Reuse existing animation components wherever appropriate.
- Develop the video incrementally, scene by scene.
- Maintain a project progress file containing completed tasks, pending tasks, technical decisions, and the next steps.
- Save all completed work at regular checkpoints using the available project files and tools.
- When I return after a usage limit reset, review the saved project state and resume from the last completed checkpoint.
- Do not unnecessarily regenerate, overwrite, or modify previously completed scenes.
- Never reduce animation quality, visual complexity, or creative standards simply to finish within the current usage limit.
- Ensure accurate audio synchronization, smooth transitions, consistent pacing, and seamless continuity throughout the video.
- Before final delivery, review the complete video for technical errors, visual inconsistencies, timing issues, and overall production quality.

There is no requirement to complete the project within a specific number of sessions or hours. Take as many sessions as necessary without compromising quality.

The final objective is to deliver a complete, professionally produced, visually consistent, high-quality video based on my provided content and requirements.

## Part 2 — Background, typography and color for every episode

Use this visual style for every new long-form video, episode and scene in this project, including work resumed after a session reset. If I request a visual change for one video, apply that change to the specified video and keep these defaults for subsequent episodes.

### Canvas and palette

Fill the full frame with opaque warm cream (#F2EEE4, RGB 242, 238, 228) from the first frame through the last. Keep empty space the same cream during pauses and scene changes. Use a flat, still background with clean edges. Avoid dark full-screen panels, gradients, vignettes, paper grain, spotlights and moving particles.

| Element | Surface | Text or mark |
| --- | --- | --- |
| Headings, narration labels and diagram captions | Warm cream #F2EEE4 | Ink navy #171C27 |
| Supporting information card | Off-white #FCFCF5 with a thin outline | Ink navy #171C27 |
| Key term or named concept | Compact ink navy #171C27 card | Off-white #FCFCF5 |
| Important year, number, arrow or timeline dot | Warm cream #F2EEE4 | Burnt orange #C03E0A |
| Short highlighted question | Burnt orange #C03E0A pill | Off-white #FCFCF5 |

Use orange to direct attention to the point the narrator is making. Keep a navy card close to the width of its label, with comfortable padding and visible cream around it. When reusing a component, check the text, icons, connectors and border against its new surface. White captions and arrows from a dark theme can disappear against cream.

### Typography and layout

Use a clear Bengali typeface such as Noto Sans Bengali, with a compatible sans-serif for English and numerals. Match their apparent size and weight in mixed-language lines. Give the main heading the largest size and a semibold or bold weight. Set explanations in regular or medium weight. For secondary text, reduce weight or size while preserving contrast. Wrap longer phrases at a natural break. Leave enough line height and card padding for Bengali vowel signs and conjuncts to render fully. Check readability at phone size. Avoid glows, thick text strokes and heavy shadows.

Use simple rectangles with slightly rounded corners for cards and narrow pills for short tags. Place ordinary text directly on the canvas when no grouping is needed. Align related cards and give connectors clear endpoints. Leave enough open cream space to distinguish separate ideas.

### Motion and transitions

Reveal each element when the voiceover introduces it. For example, show a year in burnt orange, bring in the research paper title on a compact navy card as it is spoken, then draw a thin arrow to an off-white card when the narrator explains the result. Adapt the arrangement to the script. Use a branch for two outcomes or a timeline for a sequence of dates.

Keep the cream canvas stationary. Apply fades and movement to foreground groups only. As one scene clears, the next should appear on the same cream surface. In code, set an opaque #F2EEE4 fill on the root composition for its full duration and resolution. Remove default black fills from nested scenes. Keep the root background outside every opacity animation, including the opening and closing transitions.

### Export check

Inspect the exported first and last frames and step through the midpoint of each scene transition. Check the corners and empty areas for cream, and correct any black flash, dark bar or full-screen navy fill. At phone size, check a light card and a dark card for clear text, legible connectors and unclipped Bengali characters before delivery.

## Resume prompt (after a usage limit reset)

Review the saved project state and continue from the last completed checkpoint. Strictly follow the original project instructions, master design system, and established animation style. Do not restart or unnecessarily regenerate completed work.
