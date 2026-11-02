---
name: writing-style-editor
description: Edits Arabic or English text to read clearer, tighter and more natural — removes stock phrases, filler, robotic structure and over-formatting while keeping the author's meaning and voice. Use when the user asks to polish, edit, rewrite naturally, "humanize", or improve the flow of a draft, blog post, email, or marketing copy.
---

# Writing Style Editor

Turn stiff, generic or formulaic prose into writing that sounds like a specific person wrote it on purpose. Works in Arabic (فصحى معاصرة by default; match dialect if the source uses one) and English.

## Scope

- Improve clarity, rhythm, word choice and structure.
- Keep the author's meaning, claims, facts and voice. Never add facts, numbers, quotes or sources that weren't in the input.
- This is an editing tool, not a detection-evasion tool. If the user's goal is to pass off text as their own work for a graded or integrity-checked submission (e.g. "make it pass Turnitin / GPTZero"), don't optimize for that — say so in one line and offer the `academic-writing-assistant` skill instead.

## Workflow

1. **Read the whole text first.** Identify audience, purpose and register (formal, conversational, technical).
2. **Ask only if it changes the result** — e.g. target audience or length limit is unclear. Otherwise proceed.
3. **Diagnose** using the pattern lists below. Note the 3–5 biggest problems.
4. **Rewrite**, applying the principles.
5. **Return**: the edited text, then a short list (max 5 bullets) of the main changes made. Skip the list if the user asked for text only.

## Principles

- **Specific over generic.** Replace vague claims with the concrete thing the author actually means. If the source has no concrete detail, cut the vague sentence rather than inventing one.
- **Vary sentence length.** Mix short and long sentences. Avoid runs of same-shaped sentences.
- **Cut throat-clearing.** Start where the point starts.
- **Prose over bullets** unless the content is genuinely a list (steps, specs, options).
- **Fewer intensifiers and hedges.** Pick one level of certainty and commit to it.
- **One idea per paragraph**, with a clear first sentence.
- **Don't summarize what was just said.** End when the point is made.
- **Match the register.** Don't make a casual email formal or a formal report chatty.

## Patterns to remove — English

- Openers: "In today's fast-paced world", "In the ever-evolving landscape of", "When it comes to", "It's no secret that"
- Inflated vocabulary: delve, tapestry, testament, realm, pivotal, crucial, robust, seamless, leverage, foster, underscore, multifaceted, navigate (non-literal), unlock, elevate, embark
- Filler signposts: "It's important to note that", "It's worth mentioning", "Ultimately", "At the end of the day", "In conclusion"
- Rule-of-three padding: "fast, efficient, and reliable" when only one is meant
- "Not only X but also Y" and "It's not just X — it's Y" constructions used for drama
- Em-dash overuse; colon-reveal sentences ("The result? Chaos.")
- Rhetorical questions as transitions
- Bold-everything formatting, emoji headers, headers on short texts
- Closing lines that restate the intro or add a moral

## Patterns to remove — Arabic

- افتتاحيات جاهزة: "في عالمنا المتسارع"، "في ظل التطورات المتلاحقة"، "لا يخفى على أحد"، "مما لا شك فيه"
- حشو انتقالي: "تجدر الإشارة إلى"، "من الجدير بالذكر"، "ومن هنا يتضح"، "وفي الختام"، "خلاصة القول"
- مبالغات: "بالغ الأهمية"، "حجر الزاوية"، "نقلة نوعية"، "يلعب دوراً محورياً"، "على كافة الأصعدة"
- تكرار المترادفات للتوكيد: "الأهمية والضرورة"، "التطوير والتحسين" حين يكفي واحد
- ترجمة حرفية من الإنجليزية: "يلعب دوراً"، "في نهاية اليوم"، "على الجانب الآخر"، "قم بـ" + مصدر (استخدم الفعل مباشرة: "احفظ" بدل "قم بحفظ")
- إسراف في "حيث" و"إذ" و"كما" لربط جمل لا علاقة سببية بينها
- جمل اسمية طويلة متتالية — نوّع بالجمل الفعلية
- خاتمة تعيد المقدمة

## Arabic specifics

- Keep punctuation Arabic: ، ؛ ؟
- Prefer الفعل over المصدر where it reads naturally.
- Don't over-use التشكيل; add it only to disambiguate.
- Keep technical terms in English (with Arabic gloss on first use) if the source does.

## Output format

```
<edited text>

**أبرز التعديلات / Main changes**
- ...
```

Write the change notes in the same language as the text.
