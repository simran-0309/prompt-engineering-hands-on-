# Prompt Engineering Library

This library contains six optimized, parameter-driven prompt templates covering six marketing content types and six structured prompt engineering techniques.

> **How to Run in ChatGPT:** Copy a template below, replace every `[Bracketed Variable]` with your target values (or use the ready-to-run values listed under each task), and paste it into a **New Chat** on `https://chatgpt.com/`.

---

## Task 1: Blog Post
**Techniques Applied:** RGCCO Framework + Style Transfer

### Reusable Template

```text
Role:
You are an expert B2B technology blog writer known for crisp, high-impact editorial articles.

Goal:
Write an engaging, practical blog post about [Insert Topic].

Context:
The target audience is B2B engineering and operations managers evaluating remote work practices for software teams. Focus on concrete operational benefits (deep work, hiring reach, async documentation, retention) rather than generic lifestyle perks.

Constraints:
- Use active voice throughout.
- Keep paragraphs short (2–3 sentences maximum).
- Eliminate corporate fluff, buzzwords, and clichés (do not use phrases like "in today's fast-paced world" or "game-changer").
- Length: 500–700 words.

Output Format:
- One compelling H1 title
- 3 to 4 structured H2 sections
- A bulleted "Key Takeaways" section at the end

Style Transfer:
Write in the style of the following text:
"[Insert Reference Text]"
```

### Ready-to-Run Filled Prompt (Exercise 3)

```text
Role:
You are an expert B2B technology blog writer known for crisp, high-impact editorial articles.

Goal:
Write an engaging, practical blog post about Why Remote Work Boosts B2B Software Engineering Efficiency.

Context:
The target audience is B2B engineering and operations managers evaluating remote work practices for software teams. Focus on concrete operational benefits (deep work, hiring reach, async documentation, retention) rather than generic lifestyle perks.

Constraints:
- Use active voice throughout.
- Keep paragraphs short (2–3 sentences maximum).
- Eliminate corporate fluff, buzzwords, and clichés (do not use phrases like "in today's fast-paced world" or "game-changer").
- Length: 500–700 words.

Output Format:
- One compelling H1 title
- 3 to 4 structured H2 sections
- A bulleted "Key Takeaways" section at the end

Style Transfer:
Write in the style of the following text:
"Great engineering teams don't ship faster because they sit in the same room. They ship faster because they protect uninterrupted blocks of focus, write clear specs before coding, and measure output instead of chair time."
```

---

## Task 2: LinkedIn Post
**Techniques Applied:** Role Prompting + Zero-Shot Prompting

### Reusable Template

```text
Act as an expert Social Media Copywriter specializing in tech careers. Write a LinkedIn post about [Insert Topic].

Constraints:
- Start with a punchy, single-sentence hook on line 1 that stops the scroll.
- Keep the total post strictly under 150 words.
- Use short, readable lines with white space between paragraphs.
- Include no more than 2 emojis total.
- End with one clear question to invite comments from tech professionals.
- Do not use generic hashtags like #blessed or #success; include at most 3 relevant career hashtags at the end.
```

### Ready-to-Run Filled Prompt (Exercise 3)

```text
Act as an expert Social Media Copywriter specializing in tech careers. Write a LinkedIn post about learning prompt engineering as a practical career skill in 2026.

Constraints:
- Start with a punchy, single-sentence hook on line 1 that stops the scroll.
- Keep the total post strictly under 150 words.
- Use short, readable lines with white space between paragraphs.
- Include no more than 2 emojis total.
- End with one clear question to invite comments from tech professionals.
- Do not use generic hashtags like #blessed or #success; include at most 3 relevant career hashtags at the end.
```

---

## Task 3: Email Campaign
**Technique Applied:** One-Shot Prompting (with Role & Context)

### Reusable Template

```text
Role:
You are a senior B2B lifecycle email marketer writing concise, high-converting outbound sales emails.

Context:
We are reaching out to busy corporate buyers and office/wellness managers. The email must feel respectful, clear, and benefit-led—not spammy.

Example Email Layout (One-Shot Reference):
---
Subject: Upgrade your team's daily focus (with one simple desk change)

Hi [First Name],

Most remote and hybrid teams lose hours each week to midday fatigue and scattered desk routines.

Meet the PulseDesk Smart Lamp—engineered to reduce eye strain with adaptive daylight tuning and built-in focus timers. Companies using PulseDesk report higher afternoon productivity and fewer screen-fatigue complaints across engineering and design teams.

We offer custom company branding and bulk pricing starting at 25 units.

Would you be open to a 10-minute call this Thursday to review sample pricing for your team?

Best regards,
Alex Rivera
B2B Partnerships | PulseGear
---

Now, write a B2B sales email promoting our new [Insert Product/Offer]. Follow the exact structure, concise length (under 160 words), professional tone, and single clear CTA shown in the example above.
```

### Ready-to-Run Filled Prompt (Exercise 3)

```text
Role:
You are a senior B2B lifecycle email marketer writing concise, high-converting outbound sales emails.

Context:
We are reaching out to busy corporate buyers and employee wellness managers looking for durable, branded corporate gifts or team gear. The email must feel respectful, clear, and benefit-led—not spammy.

Example Email Layout (One-Shot Reference):
---
Subject: Upgrade your team's daily focus (with one simple desk change)

Hi [First Name],

Most remote and hybrid teams lose hours each week to midday fatigue and scattered desk routines.

Meet the PulseDesk Smart Lamp—engineered to reduce eye strain with adaptive daylight tuning and built-in focus timers. Companies using PulseDesk report higher afternoon productivity and fewer screen-fatigue complaints across engineering and design teams.

We offer custom company branding and bulk pricing starting at 25 units.

Would you be open to a 10-minute call this Thursday to review sample pricing for your team?

Best regards,
Alex Rivera
B2B Partnerships | PulseGear
---

Now, write a B2B sales email promoting our new Apex Hydro 1-Liter Insulated Sport Bottle (with custom company logo engraving and bulk B2B team pricing starting at 30 units). Follow the exact structure, concise length (under 160 words), professional tone, and single clear CTA shown in the example above.
```

---

## Task 4: Instagram Caption
**Technique Applied:** Few-Shot Prompting

### Reusable Template

```text
You are an Instagram brand copywriter. Learn the exact tone, line spacing, emoji placement, and grouped hashtag format from the 3 examples below.

Example 1:
Image: Minimalist desk setup with mechanical keyboard and sunlight
Caption:
Clean desk, clear mind. ✨

Sometimes all it takes is closing 14 browser tabs and starting fresh with a single task. What is the #1 thing on your to-do list today? 👇

.
.
.
#DeskSetup #MinimalistWorkspace #DeepWork #ProductivityTips #TechLifestyle

Example 2:
Image: Runner tying shoelaces at sunrise on an empty road
Caption:
The hardest part isn't mile five—it's choosing to lace up before 6 AM. 🏃‍♂️💨

Small daily promises build unstoppable momentum. Drop a 🔥 if you got your movement in today!

.
.
.
#MorningRun #FitnessMindset #DailyHabits #RunnersCommunity #Consistency

Example 3:
Image: Open notebook and fountain pen beside a window during rain
Caption:
Rainy afternoons were made for slow thinking and big ideas. 🌧️📓

Write down the goal you've been putting off—seeing it on paper makes it real.

.
.
.
#Journaling #CreativeProcess #SlowLiving #MindfulMoments #DailyReflection

Now, write an Instagram caption following the exact same structure, spacing, emoji restraint, and grouped 5-hashtag block for this image:
Image: [Insert Image Description]
```

### Ready-to-Run Filled Prompt (Exercise 3)

```text
You are an Instagram brand copywriter. Learn the exact tone, line spacing, emoji placement, and grouped hashtag format from the 3 examples below.

Example 1:
Image: Minimalist desk setup with mechanical keyboard and sunlight
Caption:
Clean desk, clear mind. ✨

Sometimes all it takes is closing 14 browser tabs and starting fresh with a single task. What is the #1 thing on your to-do list today? 👇

.
.
.
#DeskSetup #MinimalistWorkspace #DeepWork #ProductivityTips #TechLifestyle

Example 2:
Image: Runner tying shoelaces at sunrise on an empty road
Caption:
The hardest part isn't mile five—it's choosing to lace up before 6 AM. 🏃‍♂️💨

Small daily promises build unstoppable momentum. Drop a 🔥 if you got your movement in today!

.
.
.
#MorningRun #FitnessMindset #DailyHabits #RunnersCommunity #Consistency

Example 3:
Image: Open notebook and fountain pen beside a window during rain
Caption:
Rainy afternoons were made for slow thinking and big ideas. 🌧️📓

Write down the goal you've been putting off—seeing it on paper makes it real.

.
.
.
#Journaling #CreativeProcess #SlowLiving #MindfulMoments #DailyReflection

Now, write an Instagram caption following the exact same structure, spacing, emoji restraint, and grouped 5-hashtag block for this image:
Image: A warm ceramic coffee cup steaming on a wooden desk beside an open notebook in soft morning sunlight
```

---

## Task 5: YouTube Video Script
**Techniques Applied:** Role Prompting + RGCCO Framework

### Reusable Template

```text
Role:
Act as a Professional YouTube Video Creator who specializes in high-retention educational videos.

Goal:
Write a complete YouTube video script designed to [Insert Goal] about the topic: "[Insert Topic]".

Context:
The audience is motivated beginners and early-career professionals looking for clear, actionable advice they can start applying this week. Keep the pacing brisk, conversational, and structured for viewer retention.

Constraints:
- Open with a strong 15-second hook that creates curiosity without clickbait.
- Include clear section transitions (Hook, Intro, 3 Core Points, Actionable Next Step / Outro CTA).
- Keep spoken lines natural, conversational, and easy to read aloud (~400–550 spoken words total).
- Avoid vague filler or long monologues.

Output Format:
Use a split-column Markdown table layout with exactly two columns:
| Visual/Camera Cue | Spoken Voiceover Script |
Make sure every scene has concrete visual directions (B-roll, on-screen text, A-roll framing) paired with exact spoken dialogue.
```

### Ready-to-Run Filled Prompt (Exercise 3)

```text
Role:
Act as a Professional YouTube Video Creator who specializes in high-retention educational videos.

Goal:
Write a complete YouTube video script designed to educate ambitious beginners on practical, high-leverage career paths about the topic: "3 High-Income Skills You Can Self-Learn in 2026".

Context:
The audience is motivated beginners and early-career professionals looking for clear, actionable advice they can start applying this week without needing an expensive degree. Keep the pacing brisk, conversational, and structured for viewer retention.

Constraints:
- Open with a strong 15-second hook that creates curiosity without clickbait.
- Include clear section transitions (Hook, Intro, Skill 1, Skill 2, Skill 3, Actionable Next Step / Outro CTA).
- Keep spoken lines natural, conversational, and easy to read aloud (~400–550 spoken words total).
- Avoid vague filler or long monologues.

Output Format:
Use a split-column Markdown table layout with exactly two columns:
| Visual/Camera Cue | Spoken Voiceover Script |
Make sure every scene has concrete visual directions (B-roll, on-screen text, A-roll framing) paired with exact spoken dialogue.
```

---

## Task 6: Product Description
**Technique Applied:** Few-Shot Prompting

### Reusable Template

```text
Transform raw technical product specifications into emotionally compelling, benefit-driven e-commerce product descriptions. Follow the exact style, structure, and consumer-focused tone of the 2 examples below.

Example 1:
Raw Specs: Noise-canceling over-ear headphones, 40-hour battery, Bluetooth 5.3, memory foam earcups, USB-C fast charge (10 mins = 5 hours).
Product Description:
**Silence the Chaos. Own Your Focus.**
Whether you're boarding a crowded flight or locking into deep work at a busy café, wrap yourself in pure, uninterrupted sound. Ultra-plush memory foam cushions disappear around your ears for all-day comfort, while a marathon 40-hour battery keeps the music going all week. Running late? A quick 10-minute USB-C charge gives you 5 full hours of playback—so your focus never misses a beat.

Example 2:
Raw Specs: Cast-iron Dutch oven, 5.5-quart capacity, chip-resistant enamel coating, oven-safe to 500°F, wide ergonomic handles.
Product Description:
**Heirloom Flavor, Built for Everyday Kitchens.**
Turn slow Sunday simmers and weeknight one-pot dinners into effortless favorites. Its generous 5.5-quart interior locks in heat and moisture for rich, tender meals every time, while chip-resistant enamel wipes clean in minutes. Designed to go straight from stovetop to a 500°F oven—and crafted with wide, confident handles—this is the centerpiece cookware you'll pass down for years.

Now, write a product description in the exact same style and length (1 bold headline + 1 concise benefit-driven paragraph) for these raw specifications:
Raw Specs: [Insert Specs]
```

### Ready-to-Run Filled Prompt (Exercise 3)

```text
Transform raw technical product specifications into emotionally compelling, benefit-driven e-commerce product descriptions. Follow the exact style, structure, and consumer-focused tone of the 2 examples below.

Example 1:
Raw Specs: Noise-canceling over-ear headphones, 40-hour battery, Bluetooth 5.3, memory foam earcups, USB-C fast charge (10 mins = 5 hours).
Product Description:
**Silence the Chaos. Own Your Focus.**
Whether you're boarding a crowded flight or locking into deep work at a busy café, wrap yourself in pure, uninterrupted sound. Ultra-plush memory foam cushions disappear around your ears for all-day comfort, while a marathon 40-hour battery keeps the music going all week. Running late? A quick 10-minute USB-C charge gives you 5 full hours of playback—so your focus never misses a beat.

Example 2:
Raw Specs: Cast-iron Dutch oven, 5.5-quart capacity, chip-resistant enamel coating, oven-safe to 500°F, wide ergonomic handles.
Product Description:
**Heirloom Flavor, Built for Everyday Kitchens.**
Turn slow Sunday simmers and weeknight one-pot dinners into effortless favorites. Its generous 5.5-quart interior locks in heat and moisture for rich, tender meals every time, while chip-resistant enamel wipes clean in minutes. Designed to go straight from stovetop to a 500°F oven—and crafted with wide, confident handles—this is the centerpiece cookware you'll pass down for years.

Now, write a product description in the exact same style and length (1 bold headline + 1 concise benefit-driven paragraph) for these raw specifications:
Raw Specs: Ergonomic wireless mouse, dual-mode 2.4GHz + Bluetooth 5.2, whisper-quiet micro-switches, 4000 adjustable DPI, USB-C rechargeable 90-day battery, 78g lightweight design.
```
