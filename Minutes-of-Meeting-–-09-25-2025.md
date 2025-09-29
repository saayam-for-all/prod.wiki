# Meeting Title: Product Management – Clothing Assistance Use Case Review
Date & Time: September 25, 2025 | 2:00 PM EST
Location: Virtual Meeting (Teams)
Facilitator: Rao Bhethanabotla
Note Taker: Jeevan Pranav K R
Attendees:
	•	Rao Bhethanabotla
	•	Akshay Bhagwat
	•	Juveriya Fatima
	•	Surajit Patra
	•	Priyanka Tiwari
	•	Anirudh, Hitanch, Niharti Likit (mentioned)

⸻

Agenda
	1.	Review usability concerns in application forms (labels, tooltips, intuitiveness).
	2.	Finalize Clothing Assistance category and subcategories in Help Request.
	3.	Standardize notation system (categories, subcategories, additional fields).
	4.	Discuss user scenarios and matching process for donors/beneficiaries.
	5.	Clarify Project Management responsibilities (Kanban, task tracking, onboarding).

⸻

Key Discussion Points

1. Usability & UI/UX Clarity
	•	Labels must be intuitive; avoid over-reliance on mouse-over text.
	•	If tooltips are still unclear, page design needs improvement.
	•	Product Managers should collaborate closely with UI/UX engineers.

2. Clothing Assistance Category
	•	Main Category: 2.0 Clothing Assistance.
	•	Proposed Subcategories:
	•	2.1 Donate Clothes
	•	2.2 Borrow Clothes
	•	2.3 Permanent Clothing Request (receiving donations)
	•	2.4 Emergency Clothing Assistance
	•	2.5 Seasonal Drive Notification
	•	2.6 Tailoring Support
	•	Notation agreed: 2.1, 2.1.A1, etc. for structured consistency.

3. Additional Fields Standardization
	•	Donate Clothes Use Case:
	•	Size → checkboxes (XS, S, M, L, XL).
	•	Number of items → text field.
	•	Condition → drop-down.
	•	Fields must be documented with unique IDs for database mapping.
	•	Decision: Avoid separate “Dynamic Fields” column; instead, bold additional fields in same column.

4. User Scenarios & Matching
	•	Donors may give; beneficiaries may request permanently.
	•	Volunteers act as intermediaries (e.g., guide to Goodwill, Salvation Army).
	•	Matching should consider location-based services for convenience.
	•	Seasonal drives must specify type of clothing (summer/winter).

5. Project Management Responsibilities
	•	Surajit confirmed as Project Manager; needs to collaborate with peers.
	•	Use GitHub Kanban boards for tracking categories and releases.
	•	Tasks must be created for each use case/category.
	•	Regular reminders to team to update tasks before weekly meetings.
	•	Avoid sharing Google Doc links publicly for security.


Action Items
	•	Juveriya Fatima: Clean up clothing use case documentation; finalize subcategories with correct IDs.
	•	Akshay Bhagwat & Niharti Likit: Validate category alignment with database schema.
	•	Surajit Patra:
	•	Set up GitHub tasks for each category.
	•	Manage Kanban board for MVP and future releases.
	•	Ensure onboarding steps for new PMs documented in GitHub tasks.
	•	All Product Managers: Think from end-user perspective; document complete flows with clear additional fields.

Next Steps
	•	Finalize Clothing Assistance documentation with IDs and additional fields.
	•	Prepare complete use case descriptions (Donate, Borrow, Emergency, Seasonal).
	•	Sync with Request Microservice team to align database with official document.
	•	Next meeting: Review Emergency Assistance and Seasonal Drive use cases.
