# FUTURE_PE_01 — AI Website Copy Generator for Local Businesses

**Track:** Prompt Engineering (PE)
**Task:** Task 1 — AI Website Copy Generator for Local Businesses
**Intern Program:** Future Interns

---

## 📌 Business Chosen

**Bloom & Brew Café** — a specialty coffee café and all-day breakfast spot in
Indiranagar, Bangalore. Chosen because local cafés typically rely on generic,
template website copy that doesn't reflect what actually makes them
different (in this case: locally roasted coffee + a genuinely laptop-friendly
space).

## 🧠 Prompt Logic

The framework in `prompts.md` separates the task into 4 reusable prompts:

1. **Homepage prompt** — forces a specific, non-generic value proposition by
   requiring a named target audience and a stated differentiator up front.
2. **Services prompt** — structures each service as *name → what's included →
   why choose us*, so output is always scannable and benefit-first rather
   than a plain feature list.
3. **CTA prompt** — splits calls-to-action into three distinct types
   (visit/contact, trust, urgency) so the copy doesn't rely on a single
   generic "Contact us today!" line.
4. **Tone adaptation prompt** — a swap-in prompt that lets the same
   structure be reused for a completely different business type (clinic,
   agency, coaching center) by changing only the tone descriptor.

All prompts use **variable placeholders** (`[BUSINESS_NAME]`,
`[TARGET_AUDIENCE]`, etc.) so the same system works for any local business —
this was the core design goal: reusability over one-off content.

## 🛠️ Tool Used

- **Claude** (claude.ai) — used to generate homepage, services, and CTA copy
  from the structured prompts above.

## 📂 Repository Contents

| File | Description |
|---|---|
| `prompts.md` | The structured, reusable prompt framework |
| `outputs.md` | Final generated website copy for Bloom & Brew Café |
| `README.md` | This file |

## ✅ Deliverable Checklist

- [x] Homepage copy (headline, sub-headline, intro)
- [x] Services page content (5 services, benefit-driven)
- [x] CTA sections (contact, trust, urgency)
- [x] Tone adaptation notes for reuse on other business types
- [x] Structured, reusable prompts documented
- [x] README explaining business, logic, and tools

---

*Submitted as part of the Prompt Engineering Internship — Future Interns.*
