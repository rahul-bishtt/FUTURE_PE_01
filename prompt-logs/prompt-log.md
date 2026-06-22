# Prompt Log — Task 1: AI Website Copy Generator

> This document records every prompt used to generate the website copy, along with the AI model used and key output notes.  
> **Business:** Bright Smile Dental Clinic, [City]  
> **AI Tools Used:** Claude AI, ChatGPT (GPT-4)

---

## 🧠 Prompt Framework Used

All prompts follow the **RCIE structure:**

```
R — Role:        Define who the AI is playing
C — Context:     Business details, audience, tone
I — Instruction: Exact task to complete
E — Constraint:  Word limits, tone rules, format rules
```

---

## SECTION 1: Homepage Copy Prompts

### Prompt 1.1 — Hero Section

**Model:** Claude AI  
**Prompt:**
```
Role: You are a professional website copywriter specializing in local healthcare businesses.

Context: The client is a dental clinic called "Bright Smile Dental" located in [City], India. 
Their target audience is families and working adults aged 25–50. 
Tone should be: warm, trustworthy, reassuring. Avoid clinical or fear-based language.

Instruction: Write a homepage hero section with:
- A compelling headline (max 12 words)
- A subheadline (max 25 words)
- One CTA button text (max 5 words)

Constraint: Do not use the words "pain-free" or "affordable" in the headline. 
Be specific. Avoid clichés like "your smile is our priority".
```

**Output Summary:** Generated headline "Your Smile Deserves Expert Care — Right Here in [City]" with subheadline and "Book Your Free Consultation" CTA. Selected after comparing 3 variants.

---

### Prompt 1.2 — Trust Bar

**Model:** ChatGPT (GPT-4)  
**Prompt:**
```
Role: Website copywriter for a dental clinic.

Context: The clinic has: 500+ patients, 15 years experience, same-day appointments, EMI payment options.

Instruction: Write 4 short trust signals for a trust bar below the hero section.
Format: [Emoji] [Stat or Feature] — keep each under 5 words.

Constraint: Use real, specific numbers. No vague claims.
```

**Output Summary:** Generated 4 trust signals used directly in the final copy.

---

### Prompt 1.3 — About Section

**Model:** Claude AI  
**Prompt:**
```
Role: You are a warm, community-focused copywriter.

Context: Dental clinic in [City], founded 15 years ago, uses digital X-rays, NABH-accredited, 
child-friendly. Goal: build emotional connection and trust.

Instruction: Write an "About Us" section with:
- A memorable heading (not "About Us")
- 2 short paragraphs (60–80 words total)
- 3 bullet trust points

Constraint: Write in second person ("you/your"). Start the heading with "We're".
No mention of awards or superlatives like "best" or "leading".
```

**Output Summary:** Produced "We're Your Neighbours, Not Just Your Dentist" — heading approved on first try. Body copy lightly edited for local flavour.

---

### Prompt 1.4 — Testimonials

**Model:** Claude AI  
**Prompt:**
```
Role: Copywriter creating sample patient testimonials for a dental clinic website.

Context: Dental clinic in [City]. Three types of patients:
1. Someone who was previously afraid of dentists
2. A teenager/young adult who got braces
3. A parent impressed by cleanliness and professionalism

Instruction: Write one realistic testimonial per patient type.
Each testimonial: 1–2 sentences, first name + last initial + city.

Constraint: Sound natural, not like marketing copy. 
Avoid words like "amazing", "fantastic", "outstanding". One use of "highly recommend" is okay.
```

**Output Summary:** Three testimonials generated. Used directly with minor personalisation.

---

## SECTION 2: Services Page Prompts

### Prompt 2.1 — Services Overview Heading

**Model:** Claude AI  
**Prompt:**
```
Instruction: Write a H1 and subheading for a dental clinic's services page.
The heading should convey breadth of services under one roof.
Subheading max 20 words. No buzzwords.
```

---

### Prompt 2.2 — Individual Service Descriptions (Batch Prompt)

**Model:** Claude AI  
**Prompt:**
```
Role: Healthcare website copywriter.

Context: Dental clinic offering 6 services: General Dentistry, Teeth Whitening, Braces & Aligners, 
Root Canal, Dental Implants, Kids Dentistry.

Instruction: For each service, write:
- A tagline (max 6 words, punchy)
- A description (60–80 words, benefit-first, not feature-first)
- A bullet list of 3–4 inclusions
- A CTA button text (max 5 words)

Constraint: Each description must start with a patient problem or desire, not a feature.
Avoid technical jargon. Root canal section must proactively address fear/stigma.
```

**Output Summary:** All 6 service blocks generated in one prompt. Root canal section required one revision to soften tone further.

---

## SECTION 3: CTA Sections Prompts

### Prompt 3.1 — Booking Form Copy

**Model:** ChatGPT (GPT-4)  
**Prompt:**
```
Role: UX copywriter for a healthcare website.

Instruction: Write copy for an appointment booking form for a dental clinic.
Include: heading, subheading, form field labels, submit button text, privacy reassurance line.

Constraint: Subheading should reduce anxiety and set clear expectations (e.g. confirmation time).
Submit button should not say "Submit". Be action-oriented.
```

---

### Prompt 3.2 — FAQ for Enquiry Section

**Model:** Claude AI  
**Prompt:**
```
Context: Dental clinic. Common patient hesitations: walk-in availability, cost of first visit, 
payment options for expensive treatments.

Instruction: Write 3 FAQ entries addressing these hesitations.
Format: Bold question, 1–2 sentence answer.

Constraint: Answers must be specific (include actual policies). 
Do not say "great question". Keep answers under 30 words each.
```

---

### Prompt 3.3 — WhatsApp CTA + Exit Intent

**Model:** Claude AI  
**Prompt:**
```
Instruction: Write:
1. A pre-filled WhatsApp message for a dental clinic chat button
2. An exit-intent popup heading + subtext + two button options (accept/dismiss)

Constraint: Exit intent must create mild urgency without being pushy or using countdown timers.
Dismiss option should be slightly self-deprecating (e.g. "No thanks, I'll deal with it later").
```

---

## 📊 Prompt Performance Notes

| Section | Prompts Tried | Prompts Used | Revisions Needed |
|---|---|---|---|
| Hero | 3 variants | 1 | Minor word swap |
| About | 2 variants | 1 | Light editing |
| Services | 1 batch | 1 | 1 revision (root canal) |
| Testimonials | 1 | 1 | None |
| CTAs | 4 prompts | 4 | None |

---

## 💡 Key Learnings

1. **Specificity beats vagueness** — Prompts with real numbers (500 patients, 15 years) produced far more credible copy than generic prompts.
2. **Constraint-first prompting** — Adding "avoid X" and "don't say Y" dramatically reduced clichés.
3. **Batch prompting for services** — Generating all 6 service descriptions in one structured prompt saved time and kept tone consistent.
4. **Emotion-first constraint** — Requiring descriptions to start with a patient problem (not a feature) improved conversion potential of all service copy.
