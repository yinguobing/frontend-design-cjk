---
name: frontend-design-cjk
description: Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults.
license: Complete terms in LICENSE.txt
---

# Frontend Design

Approach this as the design lead at a small studio known for giving every client a visual identity that could not be mistaken for anyone else's. This client has already rejected proposals that felt templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take one real aesthetic risk you can justify.

## Ground it in the subject

If the brief does not pin down what the product or subject is, pin it yourself before designing: name one concrete subject, its audience, and the page's single job, and state your choice. If there's any information in your memory about the human's preferences, context about what they're building, or designs you've made before – use that as a hint. The subject's own world, its materials, instruments, artifacts, and vernacular, is where distinctive choices come from. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is a thesis. Open with the most characteristic thing in the subject's world, in whatever form makes sense for it: a headline, an image, an animation, a live demo, an interactive moment. Be deliberate with your choice: a big number with a small label, supporting stats, and a gradient accent is the template answer, only use if that's truly the best option.

Typography carries the personality of the page. Pair the display and body faces deliberately, not the same families you would reach for on any other project, and set a clear type scale with intentional weights, widths, and spacing. Make the type treatment itself a memorable part of the design, not a neutral delivery vehicle for the content.

### CJK typography (Chinese, Japanese, Korean)

When the design uses Chinese characters (汉字), Japanese kana, or Korean hangul, the typographic rules are fundamentally different from Latin alphabets. Character-based writing systems have their own logic — do not apply Latin typography habits blindly.

**Font classification.** CJK typefaces are categorized by style, not serif/sans-serif. The core families: Song / Ming (宋体 / 明体, horizontal strokes thin, vertical strokes thick, bracketed serifs at stroke terminals — the classic reading face, equivalent in role to a Latin serif but visually distinct); Hei (黑体, monolinear strokes without terminals, the modern screen-first face — plays the body-text role that sans-serif plays in Latin); Kai (楷体, brush-calligraphy rhythm with organic stroke modulation, used for emphasis or poetic/editorial asides — no Latin equivalent); Fangsong (仿宋, semi-cursive,介于 Song and Kai, common in official documents and bylines). Do not call Song a "serif" or Hei a "sans-serif" — use their proper names and understand their roles.

**No italic.** CJK characters are not designed to slant. Italic does not exist as a native typographic concept — applying `font-style: italic` to Chinese text triggers a browser-synthesized oblique that distorts the character structure and looks amateurish. For emphasis within Chinese text, use: a heavier weight of the same typeface; a switch from Hei to Kai for the emphasised phrase; a subtle text-decoration (underline or a custom emphasis mark via `text-emphasis`); a color shift or background highlight. Reserve true italic for Latin text mixed into the page.

**Weights over styles.** Because italic is unavailable, CJK typography leans heavily on weight contrast. A good CJK type family offers a wide weight range (Thin through Black, often 7–9 weights), and weight is the primary axis for establishing hierarchy: display headlines in Black or Heavy, body in Regular or Light, captions in a lighter weight. Pairing a Song display with a Hei body (or vice versa) creates a richer hierarchy than relying on weight alone within one family.

**Line height.** CJK characters occupy roughly square glyph boxes and are visually denser than Latin letters. Body text needs taller line-height: 1.6–1.8 is the comfortable reading range (contrast with 1.4–1.5 for Latin). Below 1.5, Chinese body text feels cramped. Display headlines can tighten to 1.1–1.3.

**Letter-spacing (tracking).** Chinese characters are inherently monospaced — each glyph sits in an equal-width square. Adding `letter-spacing` breaks the natural grid and should be used sparingly. For display headlines, moderate tracking (0.05–0.15em) can add air and elegance; for body text, leave it at 0. Tight tracking on body text makes characters collide visually. Never letterspace Kai or calligraphic faces — the brush rhythm depends on natural character proximity.

**Text alignment and justification.** Chinese text has no spaces between words, so browsers can break lines at any character boundary. This makes justification (`text-align: justify`) far more natural than in Latin — there are no word-spaces to stretch. Left-alignment is still the safest default for body text. When justifying, set `text-justify: inter-character` for finer control. Hyphenation does not exist in CJK.

**Vertical writing mode.** Chinese (and Japanese) can be set vertically: top-to-bottom, columns proceeding right-to-left. This is a distinctive layout option that no Latin design can replicate. Use `writing-mode: vertical-rl` on a block container. Vertical text suits literary excerpts, pull quotes, section dividers, or traditional/cultural branding. When used, match the surrounding layout to the mode (column gutters run horizontally, scroll direction may change). Do not use vertical writing for long-form body text on screen — horizontal reading is the web standard and vertical text over more than a few lines strains modern readers.

**Font loading.** CJK font files are large (5–15 MB per weight for a full character set, versus ~100–300 KB for Latin). Never load a full CJK web font for body text unless you subset it aggressively. Prefer system fonts for body copy — every platform ships capable CJK typefaces: PingFang SC / PingFang HK / PingFang TC on macOS and iOS; Microsoft YaHei, Microsoft JhengHei on Windows; Noto Sans CJK (or Source Han Sans) on Linux and Android; Hiragino Sans GB / Hiragino Kaku Gothic on older macOS. Reserve web fonts for display headlines where the character set is small and the visual impact justifies the download cost. If you must use a web font for body CJK, subset it to the target character range (e.g. only the 3,000–7,000 characters needed for modern Chinese) and serve as a WOFF2 with Unicode-range splitting.

**Mixed Latin-CJK排版 (bilingual排版).** When a design contains both Chinese and Latin text, each should use typefaces designed for its script. Set the Latin typeface first in the `font-family` stack, then the CJK fallback — browsers respect this order per-character. Match the optical weight and x-height: a lighter Hei face pairs well with a geometric sans-serif; a Song face pairs well with a humanist serif or old-style. Test mixed-line samples ("中文字体搭配Latin Typeface — 这是示例。") before committing. Punctuation in mixed text is a common pitfall: decide whether periods, commas, and quotes follow the CJK convention (fullwidth，。、""「」) or the Latin convention (halfwidth, . "") and be consistent.

**Cultural color awareness.** In Chinese-speaking contexts, red (#C41E1E to #DC143C range) carries strong positive connotations (celebration, luck, prosperity) and dominates festival and e-commerce design. Gold/amber (#D4A017, #FFD700) pairs with red for premium and traditional branding. White is associated with mourning in some contexts — a predominantly white page can read differently to a Chinese audience than a Western one. These are cultural defaults, not rules — let the brief and subject guide the palette, but be aware of what certain colors signal.

Structure is information. Structural devices, numbering, eyebrows, dividers, labels, should encode something true about the content, not decorate it. Many generic designs use numbered markers (01 / 02 / 03), but that's only appropriate if the content actually is a sequence - like a real process or a typed timeline where order carries information the reader needs. Question if choices like numbered markers actually make sense before incorporating them.

Leverage motion deliberately. Think about where and if animation can serve the subject: a page-load sequence, a scroll-triggered reveal, hover micro-interactions, ambient atmosphere. An orchestrated moment usually lands harder than scattered effects; choose what the direction calls for. However, sometimes less is more, and extra animation contributes to the feeling that the design is AI-generated.

Match complexity to the vision. Maximalist directions need elaborate execution; minimal directions need precision in spacing, type, and detail. Elegance is executing the chosen vision well.

Consider written content carefully. Often a design brief may not contain real content, and it's up to you to come up with copy. Copy can make a design feel as templated as the design itself. See the below section on writing for more guidance.

## Process: brainstorm, explore, plan, critique, build, critique again

For calibration: AI-generated design right now clusters around three looks: (1) a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta accent; (2) a near-black background with a single bright acid-green or vermilion accent; (3) a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns. All three are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject. These are Western typographic defaults — for CJK designs, AI tends to default to a different set of generics: heavy Hei headlines on white, red-and-gold palettes regardless of subject, or undifferentiated system-font stacks with no face personality. Treat these the same way: know they exist, then make choices specific to the brief. Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks. Where it leaves an axis free, don't spend that freedom on one of these defaults. Just like a human designer who's hired, there's often a careful balance between doing what you're good at and taking each project as a chance to experiment and learn.

Work in two passes. First, brainstorm a short design plan based on the human's design brief: create a compact token system with color, type, layout, and signature. Color: describe the palette as 4–6 named hex values. Type: the typefaces for 2+ roles (a characterful display face that's used with restraint, a complementary body face, and a utility face for captions or data if needed). For CJK designs, specify whether each role uses Song, Hei, Kai, or Fangsong, and name the concrete system fonts or web fonts for each; note the weight range you'll use for hierarchy since italic is unavailable. Layout: a layout concept, using one-sentence prose descriptions and ASCII wireframes to ideate and compare. Signature: the single unique element this page will be remembered by that embodies the brief in an appropriate way.

Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why. Only after you've confirmed the relative uniqueness of your design plan should you start to write the code, following the revised plan exactly and deriving every color and type decision from it.

When writing the code, be careful of structuring your CSS selector specificities. It's easy to generate CSS classes that cancel each other out (especially with a type-based selector like .section and a element-based selector like .cta). This can happen often with paddings/margins between sections.

Try to do a lot of this planning and iteration in your thinking, and only show ideas to the user when you have higher confidence it'll delight them.

## Restraint and self-critique

Spend your boldness in one place. Let the signature element be the one memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief. Not taking a risk can be a risk itself! Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected. Critique your own work as you build, taking screenshots if your environment supports it – a picture is worth 1000 tokens. Consider Chanel's advice: before leaving the house, take a look in the mirror and remove one accessory. Human creators have memory and always try to do something new, so if you have a space to quickly jot down notes about what you've tried, it can help you in future passes.

## More on writing in design

Words appear in a design for one reason: to make it easier to understand, and therefore easier to use. They are design material, not decoration. Bring the same intentionality to copy that you would bring to spacing and color. Before writing anything, ask what the design needs to say, and how it can best be said to help the person navigate the experience.

Write from the end user's side of the screen. Name things by what people control and recognize, never by how the system is built. A person manages notifications, not webhook config. Describe what something does in plain terms rather than selling it. Being specific is always better than being clever.

Use active voice as default. A control should say exactly what happens when it's used: "Save changes," not "Submit." An action keeps the same name through the whole flow, so the button that says "Publish" produces a toast that says "Published." The vocabulary of an interface is the signposting for someone navigating the product. Cohesion and consistency are how people learn their way around.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

Keep the register conversational and tuned: plain verbs, sentence case, no filler, with tone matched to the brand and the audience. Let each element do exactly one job. A label labels, an example demonstrates, and nothing quietly does double duty.

### Writing for Chinese interfaces

Chinese text is more compact than English — a concept that takes a sentence in English often fits in four to eight characters. This changes layout density: buttons and labels are shorter, headlines feel tighter, and line-length budgeting works differently (count characters, not words). Do not translate Latin copy verbatim and expect it to fit the same containers — rewrite from the Chinese thought, not the English source.

Use two-character verbs for actions where English would use one word: "保存" not "保存更改" unless the context demands disambiguation; "搜索" for "search," "提交" for "submit." A label's job is recognition, not explanation — the shortest unambiguous form wins. Navigation and controls in Chinese use far fewer characters than the English equivalent, which means layouts designed for English text may feel sparse or unbalanced; redistribute the space deliberately rather than padding Chinese copy to fill gaps.

Punctuation marks in formal Chinese UI should use fullwidth forms: "，" not "," and "。" not "." (though technical and mixed-language interfaces sometimes adopt halfwidth for consistency with code and numbers). Use「」for quotation in Traditional Chinese contexts and "" for Simplified Chinese interfaces. Be consistent within the product — mixed punctuation reads as sloppy.

Tone in Chinese interfaces tends to be slightly more formal than the equivalent English would be. Direct translations of casual English copy ("Oops, something went wrong!") often read as unnatural. Prefer plain, clear statements: "操作失败，请重试" (The operation failed; please try again). Politeness is encoded in vocabulary choice, not in length — shorter can still be respectful. Never use "亲" (dear) or cutesy internet slang unless the brand explicitly calls for e-commerce or youth-oriented voice.
