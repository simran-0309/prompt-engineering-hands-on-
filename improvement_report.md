# Prompt Improvement Report

> **Note:** After running all six Before prompts (`before_prompts.txt`) and all six Optimized prompts (`prompt_library.md` -> `generated_content.md`) in ChatGPT, replace each `[Score]` placeholder in the table and summary sections below with your actual 1–5 ratings based on the outputs you observed.

---

## Before vs After Quality Comparison Table

| Content Task | Prompt Version | Relevance (1-5) | Tone (1-5) | Formatting (1-5) | Length (1-5) | Total Score /20 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Blog Post | Before (Naive) | 3 | 2 | 3 | 2 | 10/20 |
| Blog Post | After (RGCCO + Style Transfer) | [1-5] | [1-5] | [1-5] | [1-5] | [?/20] |
| LinkedIn Post | Before (Naive) | 3 | 2 | 3 | 4 | 12/20 |
| LinkedIn Post | After (Role + Zero-Shot) | [1-5] | [1-5] | [1-5] | [1-5] | [?/20] |
| Email Campaign | Before (Naive) | 2 | 3 | 2 | 4 | 11/20 |
| Email Campaign | After (One-Shot) | [1-5] | [1-5] | [1-5] | [1-5] | [?/20] |
| Instagram Caption | Before (Naive) | 3 | 2 | 3 | 4 | 12/20 |
| Instagram Caption | After (Few-Shot) | [1-5] | [1-5] | [1-5] | [1-5] | [?/20] |
| YouTube Script | Before (Naive) | 3 | 2 | 2 | 2 | 9/20 |
| YouTube Script | After (Role + RGCCO) | [1-5] | [1-5] | [1-5] | [1-5] | [?/20] |
| Product Description | Before (Naive) | 3 | 2 | 3 | 3 | 11/20 |
| Product Description | After (Few-Shot) | [1-5] | [1-5] | [1-5] | [1-5] | [?/20] |

---

## Qualitative Task Breakdown

### 1. Blog Post
- **Objective:** Produce a concise, fluff-free B2B editorial article explaining how remote work improves software engineering efficiency.
- **The Issue with the Before Prompt:** The single-sentence naive prompt gave no target audience, structural format, or voice guidance, typically resulting in generic lifestyle bullet points and corporate clichés.
- **The After Strategy:** Applied the **RGCCO Framework** (Role, Goal, Context, Constraints, Output Format) combined with **Style Transfer** using a punchy editorial reference excerpt to enforce active voice, short paragraphs, and H1/H2/takeaway structure.
- **Quality Comparison Summary:** [Insert your Before score vs After score and note how the structure, B2B relevance, and removal of fluff improved in your ChatGPT output.]

---

### 2. LinkedIn Post
- **Objective:** Write a scroll-stopping, under-150-word LinkedIn post tailored to tech professionals about learning prompt engineering.
- **The Issue with the Before Prompt:** Without persona, length limits, or emoji rules, the naive prompt tends to generate overly long, generic corporate posts with excessive hashtags or emojis.
- **The After Strategy:** Applied **Role Prompting** (`expert Social Media Copywriter specializing in tech careers`) combined with **Zero-Shot constraints** (single-sentence hook, `<150` words, max 2 emojis, closing engagement question).
- **Quality Comparison Summary:** [Insert your Before score vs After score and describe how the hook, conciseness, and LinkedIn readability improved.]

---

### 3. Email Campaign
- **Objective:** Create a polite, high-converting B2B outbound sales email promoting the Apex Hydro 1-Liter Insulated Sport Bottle for corporate teams.
- **The Issue with the Before Prompt:** Asking simply for a "sales email promoting our new water bottle" lacks B2B framing, length discipline, and a clear layout, often producing consumer-oriented hype instead of a concise executive pitch.
- **The After Strategy:** Applied **One-Shot Prompting** with Role and Context framing, giving ChatGPT one complete B2B email template to mirror in structure, brevity (`<160` words), and single CTA.
- **Quality Comparison Summary:** [Insert your Before score vs After score and explain how closely the output matched the One-Shot B2B layout and CTA.]

---

### 4. Instagram Caption
- **Objective:** Generate an engaging, visually spaced Instagram caption for a morning coffee-cup desk photo.
- **The Issue with the Before Prompt:** A naive prompt provides no guidance on line breaks, emoji restraint, or hashtag grouping, producing cliché coffee puns with scattered formatting.
- **The After Strategy:** Applied **Few-Shot Prompting** using 3 distinct caption examples demonstrating hook phrasing, breathing room, subtle emojis, and a `. . .` grouped 5-hashtag block.
- **Quality Comparison Summary:** [Insert your Before score vs After score and note how well ChatGPT replicated the spacing and hashtag grouping.]

---

### 5. YouTube Video Script
- **Objective:** Build an actionable, retention-focused YouTube script for *"3 High-Income Skills You Can Self-Learn in 2026"* in a production-ready split-column format.
- **The Issue with the Before Prompt:** Asking generically for a business video script yields an unstructured block of text without camera/B-roll cues, hook pacing, or clear section transitions.
- **The After Strategy:** Applied **Role Prompting** (`Professional YouTube Video Creator`) + **RGCCO Framework**, explicitly specifying a 2-column Markdown table (`Visual/Camera Cue` | `Spoken Voiceover Script`) and spoken word budget.
- **Quality Comparison Summary:** [Insert your Before score vs After score and describe how the split-column table and 15-second hook improved production readiness.]

---

### 6. Product Description
- **Objective:** Turn raw technical specifications of a wireless mouse into persuasive, benefit-focused e-commerce copy.
- **The Issue with the Before Prompt:** Without specs or benefit-translation examples, a naive prompt invents generic features and reads like a dry spec sheet rather than customer-centered copy.
- **The After Strategy:** Applied **Few-Shot Prompting** with 2 transformation examples showing how raw hardware/kitchen specs map to a bold emotional headline plus one concise benefit paragraph.
- **Quality Comparison Summary:** [Insert your Before score vs After score and note how effectively ChatGPT translated technical specs like DPI, silent switches, and 90-day battery into user benefits.]
