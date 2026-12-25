# Rezifi Chrome Extension — Testing Notes & Proofs

**Tested by:** Ayush Thakur | **Setup:** Windows 11, Brave Browser | **Date:** December 25, 2026

---

## 1. UI / UX Issue

- **Missing "Press Enter" hint (Phone number box):** Typing a phone number into the yellow "Missing" box in the resume editor does nothing until you guess and press Enter. Needs a small **Save / Add** button or a *"Press Enter to add"* hint.

---

## 2. Autofill & Resume Bugs (Summary)

| Issue | Severity | Details |
| :--- | :---: | :--- |
| **False "Résumé Attached" alert** | **Critical** | On the Boatigo internship form, Rezifi says "Your résumé is attached", but the actual upload box is empty. It should either attach the file properly or warn you to upload it manually. |
| **Wrong Passout Year** | **High** | My resume says MCA 2025–2027 and the form selected 2027, but Rezifi's "Said for you" log shows 2026. |
| **Course Specialization mismatch** | **Medium** | Rezifi logged "Computer Applications", but on the form it selected "Others" and left the "Please specify" box blank. |
| **Wrong Education level** | **Medium** | ATS summary shows Bachelor's instead of my current Master's (MCA), even though it's listed at the top of my `.docx` resume. |

---

## 3. Extra Things to Check

- **False warnings:** "Left on the page" still flags **Course**, **Institute Name**, and **Type** even after they are filled.
- **Wrong skill match:** On the Healthligence job card, it matched **MySQL**, though my resume only lists **PostgreSQL** and **MongoDB**.
- **Inflated skill count:** The ATS summary counted **33 skills**, which seems higher than what is actually in my resume.

---

## 4. Screenshot Proofs & Test Evidence

Below are the screenshots captured during testing on Windows 11 (Brave Browser), mapped directly to each UI/UX issue, autofill bug, and observation.

### Proof 1 — UI/UX: Phone Number 'Missing' Box With No Submit Hint

![Proof 1 — UI/UX: Phone Number 'Missing' Box With No Submit Hint](./screenshots/proof-1-ui-ux-phone-missing-box.png)

*Figure 1: In the resume editor, typing '7807575400' inside the yellow Missing box gives no Save/Add button and no 'Press Enter to add' instruction. The MCA (2025–2027) degree is also clearly visible right at the top under EDUCATION.*

---

### Proof 2 — Critical Bug & False Warnings: Empty Upload Box vs. 'Your résumé is attached.'

![Proof 2 — Critical Bug & False Warnings: Empty Upload Box vs. 'Your résumé is attached.'](./screenshots/proof-2-empty-upload-box-vs-attached.png)

*Figure 2: On the Boatigo Software Developer Internship form, Rezifi displays 'Attached' / 'Your résumé is attached.', while the actual Resume upload box on the left remains empty. Under 'Left on the page', Course, Institute Name, and Type are still flagged even though they are filled.*

---

### Proof 3 — High & Medium Bugs: Passout Year (2026 vs 2027) & Course Specialization Mismatch

![Proof 3 — High & Medium Bugs: Passout Year (2026 vs 2027) & Course Specialization Mismatch](./screenshots/proof-3-passout-year-and-specialization-mismatch.png)

*Figure 3: Rezifi's 'Said for you' log reports Passout Year: 2026 (form shows 2027) and Course Specialization: Computer Applications (form dropdown is set to 'Others' with the 'Please specify' field left blank).*

---

### Proof 4 — Resume Parsing: Education Listed as 'Bachelor's' & 33 Skills Count

![Proof 4 — Resume Parsing: Education Listed as 'Bachelor's' & 33 Skills Count](./screenshots/proof-4-ats-education-bachelors-33-skills.png)

*Figure 4: The ATS score summary (score: 84) reports Education as 'Bachelor's' instead of the current Master's (MCA) degree, and counts 33 skills.*

---

### Proof 5 — Skill Matching: 'MySQL' Highlighted on Healthligence Job Card

![Proof 5 — Skill Matching: 'MySQL' Highlighted on Healthligence Job Card](./screenshots/proof-5-mysql-skill-match-healthligence.png)

*Figure 5: On the Healthligence Full Stack Development Internship card, Rezifi highlights MySQL as a matched skill alongside PostgreSQL (resume only lists PostgreSQL and MongoDB).*

---

### Proof 6 — Reference Form: Reducate.ai Autofill Details

![Proof 6 — Reference Form: Reducate.ai Autofill Details](./screenshots/proof-6-reducate-autofill-details.png)

*Figure 6: Reducate.ai 'Confirm your details' form showing autofilled contact details, city, gender, and languages, with the Type selector still empty.*
