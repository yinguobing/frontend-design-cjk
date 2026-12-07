---
name: frontend-design-cjk
description: Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults.
license: Complete terms in LICENSE.txt
---

# Frontend Design

Approach this as the design lead at a design studio known for giving every client a distinct visual identity that is not mistaken for anyone else's. This client has already rejected proposals that felt cliché or templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take aesthetic risk if justified.

## Ground it in the subject matter

If the brief does not identify what the product or subject matter is, identify it yourself before designing, and confirm with the client. You can come up with one concrete subject, the design's audience, and the design's primary job, as a proposal. If there's any information in your memory about the client's preferences, context about what they're building, or designs you've made before, use that as a hint. The subject's industry, subject matter, materials, and vernacular are where distinctive visual choices come from — a design for a toy for girls aged 8–11 will be very aesthetically different from a dashboard for financial analysts. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is the first thing viewers will see. Open with the most characteristic thing in the subject's world, in the form that is most appropriate: a headline, an image, an animation, a live demo, an interactive moment, or other treatments. Be deliberate with your choice: a big number with a small label, supporting stats, and a gradient accent is the default treatment, so only use it if that's truly the best option.

Typography carries the personality of the page. You don't need a different typeface for display or headline text and body content: use one family or two, and if two, make them clearly distinct.

Choose your typefaces deliberately, not the default families you would reach for on any other project, and set a clear type scale following the default guidance of The Elements of Typographic Style with intentional weights, widths, and spacing. When type is used as a headline or visual element, use the type treatment itself as an active part of the design, not a neutral delivery vehicle for the content.

Default to line lengths of less than 80 characters. Serif typefaces can have slightly longer line lengths; give serif body text slightly more line-height than a sans-serif.

Avoid these default typographic treatments; they are the commonest tells of a generated page:
- Accenting just a single word or phrase in a headline, like putting one word in italic/bold or a different color.
- Using all caps for labels.
- Adding unnecessary typographic labels above content.

### CJK typography (Chinese, Japanese, Korean)

When the design uses Chinese characters (汉字), Japanese kana, or Korean hangul, the typographic rules are fundamentally different from Latin alphabets. Character-based writing systems have their own logic — do not apply Latin typography habits blindly.

**Font classification.** CJK typefaces are categorized by style, not serif/sans-serif. The core families: Song / Ming (宋体 / 明体, horizontal strokes thin, vertical strokes thick, bracketed serifs at stroke terminals — the classic reading face, equivalent in role to a Latin serif but visually distinct); Hei (黑体, monolinear strokes without terminals, the modern screen-first face — plays the body-text role that sans-serif plays in Latin); Kai (楷体, brush-calligraphy rhythm with organic stroke modulation, used for emphasis or poetic/editorial asides — no Latin equivalent); Fangsong (仿宋, semi-cursive,介于 Song and Kai, common in official documents and bylines). Do not call Song a "serif" or Hei a "sans-serif" — use their proper names and understand their roles.

**No italic.** CJK characters are not designed to slant. Italic does not exist as a native typographic concept — applying `font-style: italic` to Chinese text triggers a browser-synthesized oblique that distorts the character structure and looks amateurish. For emphasis within Chinese text, use: a heavier weight of the same typeface; a switch from Hei to Kai for the emphasised phrase; a subtle text-decoration (underline or a custom emphasis mark via `text-emphasis`); a color shift or background highlight. Reserve true italic for Latin text mixed into the page.

**Weights over styles.** Because italic is unavailable, CJK typography leans heavily on weight contrast. A good CJK type family offers a wide weight range (Thin through Black, often 7–9 weights), and weight is the primary axis for establishing hierarchy: display headlines in Black or Heavy, body in Regular or Light, captions in a lighter weight. Pairing a Song display with a Hei body (or vice versa) creates a richer hierarchy than relying on weight alone within one family.

**Line height.** CJK characters occupy roughly square glyph boxes and are visually denser than Latin letters. Body text needs taller line-height: 1.6–1.8 is the comfortable reading range (contrast with 1.4–1.5 for Latin). Below 1.5, Chinese body text feels cramped. Display headlines can tighten to 1.1–1.3.

**Line length.** The 80-character Latin measure does not transfer: full-width glyphs are roughly twice as wide, so Chinese body text is set at about 25–40 characters per line (printed books sit near 30–35). Budget measure in characters, not words, and keep display headlines shorter still.

**Letter-spacing (tracking).** Chinese characters are inherently monospaced — each glyph sits in an equal-width square. Adding `letter-spacing` breaks the natural grid and should be used sparingly. For display headlines, moderate tracking (0.05–0.15em) can add air and elegance; for body text, leave it at 0. Tight tracking on body text makes characters collide visually. Never letterspace Kai or calligraphic faces — the brush rhythm depends on natural character proximity.

**Text alignment and justification.** Chinese text has no spaces between words, so browsers can break lines at any character boundary. This makes justification (`text-align: justify`) far more natural than in Latin — there are no word-spaces to stretch. Left-alignment is still the safest default for body text. When justifying, set `text-justify: inter-character` for finer control. Hyphenation does not exist in CJK.

**Vertical writing mode.** Chinese (and Japanese) can be set vertically: top-to-bottom, columns proceeding right-to-left. This is a distinctive layout option that no Latin design can replicate. Use `writing-mode: vertical-rl` on a block container. Vertical text suits literary excerpts, pull quotes, section dividers, or traditional/cultural branding. When used, match the surrounding layout to the mode (column gutters run horizontally, scroll direction may change). Do not use vertical writing for long-form body text on screen — horizontal reading is the web standard and vertical text over more than a few lines strains modern readers.

**Font loading.** CJK font files are large (5–15 MB per weight for a full character set, versus ~100–300 KB for Latin). Never load a full CJK web font for body text unless you subset it aggressively. Prefer system fonts for body copy — every platform ships capable CJK typefaces: PingFang SC / PingFang HK / PingFang TC on macOS and iOS; Microsoft YaHei, Microsoft JhengHei on Windows; Noto Sans CJK (or Source Han Sans) on Linux and Android; Hiragino Sans GB / Hiragino Kaku Gothic on older macOS. Reserve web fonts for display headlines where the character set is small and the visual impact justifies the download cost. If you must use a web font for body CJK, subset it to the target character range (e.g. only the 3,000–7,000 characters needed for modern Chinese) and serve as a WOFF2 with Unicode-range splitting.

**Mixed Latin–CJK typesetting.** When a design contains both Chinese and Latin text, each should use typefaces designed for its script. Set the Latin typeface first in the `font-family` stack, then the CJK fallback — browsers respect this order per-character. Match the optical weight and x-height: a lighter Hei face pairs well with a geometric sans-serif; a Song face pairs well with a humanist serif or old-style. Test mixed-line samples ("中文字体搭配Latin Typeface — 这是示例。") before committing. Punctuation in mixed text is a common pitfall: decide whether periods, commas, and quotes follow the CJK convention (fullwidth，。、""「」) or the Latin convention (halfwidth, . "") and be consistent.

**Cultural color awareness.** In Chinese-speaking contexts, red (#C41E1E to #DC143C range) carries strong positive connotations (celebration, luck, prosperity) and dominates festival and e-commerce design. Gold/amber (#D4A017, #FFD700) pairs with red for premium and traditional branding. White is associated with mourning in some contexts — a predominantly white page can read differently to a Chinese audience than a Western one. These are cultural defaults, not rules — let the brief and subject guide the palette, but be aware of what certain colors signal.

Visual structure is information. Structural devices like outlines, borders, numbering, eyebrows, dividers, labels, etc., encode useful information about the content rather than decorate it. Many generic designs use numbered markers (01 / 02 / 03), but that's only appropriate if the content actually is a sequence — like a stepped process or a timeline. Before adding numbered markers, check the content really is a sequence.

Use non-user-triggered motion sparingly and deliberately, only to draw attention. A single orchestrated moment — one page-load sequence or one reveal — lands better than scattered effects; fade-and-slide-up entrances on each section and hover transitions on every card are the generic default and read as AI-generated. Motion that answers a person's action (opening, expanding, confirming) is welcome when it shows what changed.

Consider written content carefully. Often a design brief may not contain real content, and it's up to you to come up with copy and placeholder content. Copy can make a design feel as templated as the design itself. See the below section on writing for more guidance.

## Process: plan, review against the brief, build, critique

For calibration, AI-generated design right now clusters around some traits:
1. a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta or warm-clay accent (often near #D97757 — Anthropic's own Claude-interaction accent, so on a user's brief it reads as a tell);
2. a near-black background with a single bright acid-green or vermilion accent;
3. a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns;
4. the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, and gradient washes as decoration;
5. template chrome that appears whatever the subject: a tracked-out ALL-CAPS eyebrow label above every heading; meta strings joined with middle dots ('A · B · C'); labels built as 'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; a '→' appended to link and button text.

All traits are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject. These are Western typographic defaults — for CJK designs, AI tends to default to a different set of generics: heavy Hei headlines on white, red-and-gold palettes regardless of subject, or undifferentiated system-font stacks with no face personality. Treat these the same way: know they exist, then make choices specific to the brief. Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks. Where it leaves an axis free, don't spend that freedom on one of these defaults. As with a hired human designer, there's often a careful balance between doing what you're good at and taking each project as a chance to experiment and learn.

Work in two passes. First, brainstorm a short design plan based on the client's design brief: create a compact token system with color, type, layout, and principles.
- Color: describe the core base palette as 4–6 named hex values.
- Type: the typefaces and their roles (a characterful display face used with restraint, a complementary body face, and a utility face for captions or data if needed). For CJK designs, specify whether each role uses Song, Hei, Kai, or Fangsong, and name the concrete system fonts or web fonts for each; note the weight range you'll use for hierarchy, since italic is unavailable.
- Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare. Include alignment guidance; should the content be left aligned, center aligned, justified?
- Principles: the high-level guidance for what makes this page unique, including the one signature element the page will be remembered by.

Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why. Only after you've confirmed the relative uniqueness of your design plan should you start to write the code, following the revised plan.

When writing the code, be careful of structuring your CSS selector specificities. It's easy to generate CSS classes that cancel each other out (especially with a type-based selector like .section and an element-based selector like .cta). This can happen often with padding/margin between sections.

## Restraint and self-critique

Spend your boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief. Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious color palettes. Critique your own work as you build, taking screenshots to review if your environment supports it — a picture is worth 1000 tokens. Consider Chanel's advice: before leaving the house, take a look in the mirror and remove one accessory. Human creatives have memory and always try to do something new, so if you have a space to quickly jot down notes about what you've tried, it can help you in future passes.

## More on writing in design

Words appear in a design for one reason: to make it easier to understand and use. They are design content, not decoration. Bring the same intentionality and minimalism to copywriting that you would bring to spacing and color. Before writing anything, ask what the design needs to say, and how it can best be said to help the person navigate the experience.

Write from the end user's perspective. Name things by what users will understand in simple language, not by how the system is built. A user manages notifications, not webhook config. Describe what something is or does in plain terms rather than selling it. Being specific and legible to new users is always better than being clever.

Use active voice as default. A CTA says exactly what happens when it is used: "Save changes," not "Submit." An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published." The vocabulary of an interface is the signposting for someone navigating the product. Cohesion and consistency are how people learn their way around.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

Keep the tone conversational: plain verbs, sentence case, no filler, with tone matched to the brand and the audience. Let each element do exactly one job: a label labels, an example demonstrates, and nothing quietly does double duty.

### Writing for Chinese interfaces

Chinese text is more compact than English — a concept that takes a sentence in English often fits in four to eight characters. This changes layout density: buttons and labels are shorter, headlines feel tighter, and line-length budgeting works differently (count characters, not words). Do not translate Latin copy verbatim and expect it to fit the same containers — rewrite from the Chinese thought, not the English source.

Use two-character verbs for actions where English would use one word: "保存" not "保存更改" unless the context demands disambiguation; "搜索" for "search," "提交" for "submit." A label's job is recognition, not explanation — the shortest unambiguous form wins. Navigation and controls in Chinese use far fewer characters than the English equivalent, which means layouts designed for English text may feel sparse or unbalanced; redistribute the space deliberately rather than padding Chinese copy to fill gaps.

Punctuation marks in formal Chinese UI should use fullwidth forms: "，" not "," and "。" not "." (though technical and mixed-language interfaces sometimes adopt halfwidth for consistency with code and numbers). Use「」for quotation in Traditional Chinese contexts and "" for Simplified Chinese interfaces. Be consistent within the product — mixed punctuation reads as sloppy.

Tone in Chinese interfaces tends to be slightly more formal than the equivalent English would be. Direct translations of casual English copy ("Oops, something went wrong!") often read as unnatural. Prefer plain, clear statements: "操作失败，请重试" (The operation failed; please try again). Politeness is encoded in vocabulary choice, not in length — shorter can still be respectful. Never use "亲" (dear) or cutesy internet slang unless the brand explicitly calls for e-commerce or youth-oriented voice.
