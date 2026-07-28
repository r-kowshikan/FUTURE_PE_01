# Prompt Framework — AI Website Copy Generator for Local Businesses

This is a reusable, structured prompt system for generating conversion-focused
website copy for any local business. Swap the bracketed variables to reuse it
for a new client.

---

## 🔧 Master Variables (fill these in per client)

```
BUSINESS_NAME: Bloom & Brew Café
BUSINESS_TYPE: Specialty coffee café + all-day breakfast spot
LOCATION: Indiranagar, Bangalore
TARGET_AUDIENCE: Young professionals, students, remote workers, weekend brunch-goers
TONE: Warm, friendly, a little playful — never corporate
KEY_DIFFERENTIATOR: Single-origin, locally roasted coffee + a laptop-friendly, cozy work-and-hangout space
SERVICES: Specialty coffee, all-day breakfast, pastries, weekend brunch, dine-in & takeaway
CTA_GOAL: Get people to visit today or book a table for weekend brunch
```

---

## 1️⃣ Homepage Copy Prompt

```
You are a professional website copywriter for local businesses.

Write homepage copy for [BUSINESS_NAME], a [BUSINESS_TYPE] located in
[LOCATION]. The target audience is [TARGET_AUDIENCE]. The tone should be
[TONE]. The key differentiator is [KEY_DIFFERENTIATOR].

Generate:
1. A headline (max 10 words) that communicates a clear value proposition
2. A sub-headline (1 sentence) that names who it's for and the benefit
3. A short intro paragraph (2-3 sentences) that builds warmth and trust

Avoid generic phrases like "best in town" or "quality you can trust."
Be specific and sensory where possible.
```

---

## 2️⃣ Services Page Prompt

```
Write services page content for [BUSINESS_NAME] covering: [SERVICES].

For each service, generate:
- A short, benefit-driven name (not just a label)
- A 1-2 sentence description of what's included
- One sentence on why a customer should choose this over competitors

Tone: [TONE]. Keep each service section under 60 words. Make it scannable,
not salesy.
```

---

## 3️⃣ CTA Section Prompt

```
Write 3 call-to-action sections for [BUSINESS_NAME], a [BUSINESS_TYPE] in
[LOCATION]. The primary goal is: [CTA_GOAL].

Generate:
1. A contact/visit CTA (short, action-driven)
2. A trust-building line (social proof or reassurance, no fake stats)
3. A location/urgency-based CTA (mentions the area or a time-based hook)

Each should be 1-2 sentences, tone: [TONE].
```

---

## 4️⃣ Tone Adaptation Prompt (for reuse across business types)

```
Rewrite the following copy in a [NEW_TONE] tone suitable for a
[NEW_BUSINESS_TYPE]. Keep the same structure and meaning, but adjust
vocabulary, sentence length, and warmth level accordingly.

Reference tones:
- Friendly & playful → cafés, salons, casual local shops
- Professional & reassuring → clinics, diagnostic centers, legal/financial services
- Confident & motivating → coaching institutes, fitness studios
- Polished & credible → agencies, freelancers, consultants

Original copy: [PASTE COPY HERE]
```

---

## Why this framework works
- **Reusable:** only the variable block changes between clients
- **Consistent structure:** homepage → services → CTA, every time
- **Tone-adaptive:** one system, multiple business personalities
- **Conversion-focused:** every prompt asks for a *benefit*, not just a description
