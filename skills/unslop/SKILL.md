---
name: unslop
description: Turns vibecoded, AI-looking UI into a designed interface with its own character. Finds a direction from the product itself, then fixes spacing, color, icons, copy, type, layout, details, visuals and motion in that order, and can generate a real hero visual with an image tool when one is available. Use when the user asks to unslop, polish, clean up or redesign a screen so it stops looking AI-generated, or when a UI shows the usual tells like purple gradients, glows, gradient text, emoji labels, "New ✨" badges, glossy blobs, uppercase tracked labels, pulsing elements or uneven spacing. Works on React, Tailwind, HTML and CSS, for dashboards, apps and landing pages.
license: CC-BY-4.0
metadata:
  author: Damir Sokolovsky
  x: https://x.com/heydamir
  site: https://heydamir.design/unslop
---

# Unslop

unslop was created by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), who started the Unslopping series on X. It is licensed under CC BY 4.0, so keep this credit in any copy or adaptation.

Vibecoded UI fails in predictable ways: every surface glows, every label has an emoji, spacing is whatever the model typed that day, and the copy shouts. Unslopping fixes the craft and keeps the product. Features, content and the order of sections stay, and every size, color, word and image becomes deliberate. Clean is only half the job. A screen that could belong to any product is the next template, so every run ends with a screen only this product could have.

The difference between slop and craft is where the richness goes. Slop spreads color and effects over the chrome, the backgrounds, buttons, borders and labels. Craft keeps the chrome quiet, tinted neutrals and one accent, and puts the richness into one or two moments of content, like a rendered object, a rich chart or an image from the product's world. You can say in one sentence what the moment shows and why it belongs to this product. Previews use plausible data, and objects have weight, light and shadow.

Work like a designer doing a redline pass, one layer at a time, across the whole screen.

## Run it

1. **Look at the screen.** Find the files that render it. If you can run the app or open the file in a browser, take a screenshot, so you judge what people see and not only the code. With only a link or a screenshot and no code, read [references/snapshot.md](references/snapshot.md) first.
2. **Audit.** Go through [references/signs.md](references/signs.md) and list every sign you find, one line each with where it lives. If the screen is or should be in Arabic, Persian, Urdu or Hebrew, read [references/rtl.md](references/rtl.md) first, and for Korean, Japanese or Chinese, [references/cjk.md](references/cjk.md). Their rules win where they differ from the passes.
3. **Decide how much to change.** Read the audit honestly before planning anything.
   - **Heavy slop**, many signs across color, type, icons and copy. Run the full process.
   - **Light slop**, a mostly designed screen with a few signs left. Polish mode. Fix only what the audit found, take the direction from the existing brand instead of inventing one, and keep the palette, type, layout and visual. Bigger ideas, like a missing moment or a scene for the hero, go into the report as suggestions.
   - **No slop.** Say so plainly and suggest two or three small refinements at most, with exact values. Apply them only if the user agrees, and stop there. Never change a good screen just to make it different.
4. **Set the direction and stop.** Write the five lines below. Show the audit and the direction and wait for the user's answer before editing, since changing the direction later means redoing everything. Ask through a question tool if you have one, otherwise in plain text, and stop. Skip the wait only when the user already said to just do it.
5. **Read what this screen needs.** For a landing page or marketing hero, read [references/landing.md](references/landing.md). For an app or dashboard, read [references/apps.md](references/apps.md). Exact values for every pass are in [references/tokens.md](references/tokens.md).
6. **Fix in nine passes, in order.** Finish a pass across the whole screen before the next. When nearly every line changes, plan the passes in order and write the new screen in one go, as long as every pass is applied. Spacing comes first because everything reads differently once the rhythm is right. Copy comes before type and layout because the headline's length decides its size and place. Visuals and motion come last because they should fit a screen that already works without them.
7. **Check.** Run the checklist at the end of this file and the checks in each reference you read, render again and compare with the audit. Anything still on the list gets fixed.
8. **Report** the direction, a few lines per pass about what changed, and any image prompt you wrote.

Keep a run quick. Render the screen at most three times. When you generate an image, start it right after the direction is confirmed and keep doing the first passes while it runs.

## Direction

Before touching anything, write five short lines. Derive them from what the page says the product does and who it is for, never from what is trending.

- **Product.** What it does and for whom, in one plain sentence.
- **Character.** Two or three concrete words, like `calm, exact, a little warm` or `fast, technical, playful`. Clean, modern, sleek, minimal and premium are not allowed, because they describe every template.
- **World.** The place or material the product naturally belongs to. A note app lives near paper and ink, a monitoring tool near instruments and night shifts, a travel app near maps and window light. The world sets the tint of the neutrals, the accent and the visual.
- **Moments.** One or two places where the screen gets rich color, material and detail, chosen from what the product shows. A rendered card or device inside the preview, a chart whose colors each mean a series, an object from the world next to the content. Write what they are.
- **Signature.** One small detail only this product would have, used consistently. A live status dot for a monitoring tool, keycaps for a developer tool, hand drawn underlines for a teaching app, a route line for a delivery app. One detail, not five.

The examples only show the shape of an answer. Derive yours from the product in front of you, even when an example happens to fit.

A real brand, like a logo file, a color or a typeface that is not slop, stays, and the direction is built around it. A violet to blue gradient, sparkles and glow are slop even in the logo, unless the user says they are brand.

The passes fix choices nobody made. Where the project made a deliberate choice that is not on the signs list, like a heavy display weight, title case, italic or an exclamation mark that belong to its voice, keep it and only fix how it is used. Ask when you cannot tell a choice from a default. Emoji that are content, like reactions or what people typed, are not icons and stay.

## 1. Spacing

- Everything sits on a 4px grid. Margins, paddings, gaps and fixed heights are multiples of 4, so 28 or 104 are fine even off the token list. A 2px nudge inside a small control is fine, and an odd value that exactly centers something stays.
- Same thing, same size. All rows in a list share one height and one gap, all cards in a row share one padding.
- Space shows grouping. Space inside a group is smaller than space between groups.
- Things line up. Icons sit in one column, labels start on one line, numbers align right in one column. Nothing is nudged off the line with a stray translate or odd margin.
- Padding follows density, with values from the tokens. One-off values like `mt-[13px]` or `py-[11px]` become steps from the scale.

## 2. Color

- Build from one neutral ramp, tinted toward the world: graphite, warm or ink from the tokens, or your own tinted the same way. Background, surfaces, borders and text all come from it, with three text roles, primary, secondary and muted.
- In the chrome, one accent, used rarely, for the primary action, the selection or the one number that matters. A real brand color becomes the accent and leaves the surfaces. Without one, the accent comes from the world.
- The moments are the exception. Inside them color can be rich, several hues in a chart, a rendered object with real materials, an image with its own light, as long as it stays inside the world and each color means something.
- Every piece of text reaches 4.5 to 1 on every surface it sits on: text on the accent, the accent used as text, muted text on raised surfaces, semantic colors on a change figure. When it does not, darken the color or use dark text.
- On dark themes the primary button can be an off white from the ramp with dark text, with the accent in a smaller place like the selection or a key figure. This often looks more deliberate than a colored button.
- Semantic colors only carry meaning, like green for a good change and red for an error, toned to sit inside the palette.
- Remove hue gradients on surfaces, gradient text, colored glows and shadows, radial washes and blobs behind content, and neon borders. The only gradient left is a small tone shift inside one neutral, like an active row from #2b2b2b to #1f1f1f.
- Borders are quiet hairlines, the text color at 6 to 10% opacity. On dark themes depth comes from surface steps and hairlines, with a soft neutral shadow only on a window or object floating over an image. On light themes shadows are neutral, soft and small.

## 3. Icons

- Every emoji used as an icon or as label decoration becomes a line icon from one set, the project's own or else lucide, at one size and stroke from the tokens.
- Icons take the color of their text role, usually secondary or muted, never their own.
- The icon box has the same width in every row and a fixed gap to the label, so labels align.
- Drop icons that add nothing, like one in every card title or before every section label. Categories that need color get a small status dot.

## 4. Copy

- Headlines say what the product does for whom, in plain words that could not fit another product. Use the facts already on the page and do not invent new ones.
- No exclamation marks in interface text, and never `!!`. No greeting headlines like `Welcome back, Damir! 👋`. The title names the context, like the page name or `October 2026`.
- Short labels, `Search`, not `Search anything...`. Headlines, subheads, labels, buttons and captions end without a period, only paragraphs of several sentences keep theirs.
- A change says what it compares to, like `+12% vs last month` or `3 fewer vs last month`.
- No hype words like supercharge, seamless, unlock, magic, revolutionize or game-changing, and no `AI-powered` on everything.
- Claims that cannot be checked, like `Loved by 10,000+ teams` or `10x faster`, become quiet and specific if the user confirms they are real, and are removed otherwise. Ask, and list them in the report.
- Mock data looks real, with plausible numbers and names, never `[X]` or `123,456`.
- Badges like `PRO`, `New ✨` or `Beta 🚀` go unless the product really needs them, and then they are quiet text.

## 5. Type

- Choose type for the character from the families in the tokens. Keep a font that is part of a real brand. A default like Inter that nobody chose may be swapped when another family fits better. One interface family, plus at most one partner, a mono for figures and meta or a display face for large headlines.
- A few sizes from the scale and two weights, 400 and 500, with 600 at most for rare emphasis. No 700 to 900 headings, no gradient text. Hierarchy comes from size and color, not weight.
- Sentence case everywhere. `NAVIGATION` or `PAID THIS MONTH` with wide tracking become `Navigation` and `Paid this month`.
- Small text never gets negative letter spacing. It reads better bigger, a bit bolder or slightly looser. Tight tracking is only for large display text. No italic for emphasis.
- Numbers use `tabular-nums` and one format across the screen. If one figure is `$48,210`, the next is not `$124,860.40`.

## 6. Layout

- Keep the sections and their order. Inside a section, alignment and proportions may change when that makes the screen clearer.
- Long headlines align left. Centered text works for one or two short lines.
- Landing heroes and navigation follow [references/landing.md](references/landing.md), app shells and dashboard grids follow [references/apps.md](references/apps.md).

## 7. Details

- Nested radius. An inner radius equals the outer radius minus the padding between them, never less than 4, with sizes from the tokens. Not everything is a pill. Buttons share the control radius, so a button next to an input has the same corners, never square in a rounded interface or a pill among 8px controls.
- Counts and meta become quiet text, often mono and muted, instead of glowing pills. Keyboard shortcuts become small keycaps.
- The active state is a small surface step with a hairline highlight, not a gradient with a glow. Hover and focus states exist and stay inside the palette, with a visible focus ring for keyboard users.
- Table rows have states that read apart. The header is muted text with no fill, a hovered row is one surface step, the selected row is a stronger step or the accent at low opacity, and the row with keyboard focus gets the focus ring. Never two states that look the same.
- The logo is the product name in the main family, plus a simple mark if there is one. No gradient wordmark and no sparkle tile.
- The signature detail from the direction appears where it belongs and nowhere else.
- Charts and stat cards follow [references/apps.md](references/apps.md).

## 8. Visuals

- Decorative filler goes. Glossy blobs, orbs, nebulas, floating cubes, glowing grids, holographic brains and robots say nothing about the product.
- Rendered objects and scenes come from an image generation tool when you have one. Without one, build what you can in code, write the prompts for the rest and leave empty slots of the right size.
- Before this pass, read [references/visuals.md](references/visuals.md) and look at [references/refs.md](references/refs.md). Take qualities from the references, like composition, light, restraint and how the moment is placed, never their subject or layout. Code treatments, like drawing an image in glyphs, are in [references/effects.md](references/effects.md).

## 9. Motion

- Remove motion that loops for no reason, like `animate-pulse` or `animate-ping` on things that are not live, shimmer on headings, breathing glows, floating elements and parallax. Remove `transition-all`, bouncy springs, `hover:scale` on cards and anything that moves more than a few pixels on hover.
- Keep motion that explains something. A hover is a quick color or surface change, a press is a tiny scale down, a menu fades and rises a few pixels from where it opens, a changed number tweens.
- Name what transitions, color, background, border, opacity and transform, like `transition-colors` or `transition-[transform,opacity]`, never a catch all. Never animate width, height, top, left, margins or large blurs, they stutter on weak devices.
- One easing curve and a few durations from the tokens. At most one entrance on load, a short fade and rise for the main content with a small stagger.

## Do not

- Do not rename the product, even when the name has AI in it. Keep a real logo as it is. When the logo itself is slop, like an emoji or a sparkle in a gradient tile, redraw it flat: the wordmark alone in the new type, or a simple glyph from the product's idea in one solid color. Never a glossy or gradient ball, a glow or a gradient tile.
- Do not change what the product is. Keep its features, content and the order of sections unless the user asks for more. Placeholder content that means nothing may be replaced with content that does.
- Do not replace removed decoration with new decoration, or swap one trend for another like glass, grain, noise, neon or bento grids.
- Do not invent features, claims or data.
- Do not fall back to the same look for every product. The direction decides the palette tint, type and visual, not habit.

## Checklist

- [ ] The direction is written and every pass follows it
- [ ] Spacing on the 4px scale, equal things equal, icons, labels and numbers in aligned columns
- [ ] One tinted ramp, three text roles, one accent, and every text at 4.5 to 1 on every surface it sits on
- [ ] No hue gradients, gradient text, glows, colored shadows, color blobs, or emoji used as icons or decoration
- [ ] One icon set at one size and stroke
- [ ] Type chosen for the character, weights 400 to 600, sentence case, no italic, no negative tracking on small text, numbers in one tabular format, unless the project deliberately does otherwise
- [ ] No exclamation marks, trailing periods on short strings, greeting headline or unverified claims
- [ ] Nested radii add up, buttons share the control radius, table row states read apart
- [ ] No looping or bouncy motion, one easing curve, no animated layout properties
- [ ] The checks in each reference you read for this screen pass
- [ ] Template check. If you swapped the product name for another product's, would the screen still fit? If yes, push the direction harder in the copy, the visual and the signature detail. If the result is graphite, Geist or Inter and a single blue or orange accent, check that the direction chose each of them and habit did not
