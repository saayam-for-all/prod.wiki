# Minutes of Meeting  
**Date:** 2025-05-27  
**Meeting Title:** MVP Development & Use Case Alignment  
**Facilitator:** [Rao]  
**Attendees:** Product Managers, Business Analysts, UI/UX Team, Developers

---

## Main Focus Areas
- Website & Content Updates
- Technical Deployment & Hosting Strategy
- Use Case Finalization & Labeling
- UI/UX Workflow Mapping
- Stripe Integration & Contact Routing
- Collaborator Listings & Legal Consents

---

## Key Deliverables & Action Items

### 1. Website & Profile Page Updates
- Add **Ashwini** as new director.
- Include **Shiram’s photo**.
- Finalize public-facing **titles and roles** (important for SEO).
- Pages to update based on feedback:
  - `Our Mission`
  - `In the News`
  - `How We Operate`
  - `Our Collaborators`

---

### 2. Collaborator & Business Listing
- **Rishita** to obtain written consent for listing collaborator logos.
- Marketing & business teams to reach out to organizations relevant to MVP.
- Add ticker on homepage with verified collaborator names.

---

### 3. Contact Us Page
- Clarify email routing: decide between `HR@`, `Info@`, or `Directors@`.
- Implement logic to route inquiries based on intent.
- Test form behavior to ensure submission lands in appropriate inbox.

---

### 4. Stripe & Donation Page
- Stripe to be activated post website launch.
- Current website (scamforall.org) must be live for Stripe validation.
- Host frontend bundle on **AWS S3** and set up **Route 53 forwarding**.

---

### 5. MVP 0.5 Deployment Plan
- Code flow: `test` → `dev` → `main`
- Final bundle to be tested on `helpforeveryone` domain.
- Create forward record in Route 53 to redirect from main domain.
- Confirm AWS S3 setup and domain mapping from Nitty Gritti.

---

### 6. Use Case & Category Finalization
- Finalize **6 main categories** + *General Health*.
- Business Analysts + Product Managers to define:
  - Main category labels
  - Subcategory labels
- UX team to:
  - Fix **cascading dropdowns**
  - Apply in-person/remote toggle
  - Match UI with use case structure

---

### 7. Elderly Support Use Case (Lead: Pranav & Lalit)
- Define inputs: Location (From → To), housing type, accessibility needs.
- Use external inspirations (e.g., `apartments.com`, `expedia.com`).
- Work with **Sparsha** to link detailed doc in central sheet.

---

### 8. Documentation & Ownership
- Each use case must include:
  - User story
  - Required data inputs
  - UI flow suggestions
- Spersha to:
  - Maintain central document
  - Assign PM/BA owners to each use case
  - Link supporting docs directly

---

## Decisions Made
- MVP 0.5 will **prioritize functionality over May 31st deadline**.
- All incoming contact form submissions must have **clear routing logic**.
- Use case documentation must be **complete and assigned** before UI handoff.

---

## Next Steps
- [ ] Rishita to finalize business listing consents.
- [ ] Rashmi to resolve form UI and markup issues.
- [ ] PMs & BAs to finalize category/subcategory labels.
- [ ] Stripe integration post-launch.
- [ ] Complete AWS S3 + Route 53 setup for 0.5 MVP release.

---

