# UPES × StepinStudent — 2027 Admissions Enquiry Project

A responsive admissions lead-generation landing page inspired by the UPES 2027 admissions campaign screenshots supplied by the user. Built with React JSX, Vite, Tailwind CSS, Framer Motion, Lucide React, Java 17, Spring Boot 3.4.1 and MySQL.

## Brand and design
- Palette sampled visually from the supplied UPES website screenshots: UPES navy (#192D68), campaign pink (#E63378), black, white and pale blue/grey.
- Typography uses Barlow Condensed for the oversized condensed hero headline and Inter for interface/body text, echoing the campaign page's typographic hierarchy.
- UPES wordmark/logo image is cropped from the screenshot supplied by the user showing the official UPES website header. Do not use it publicly without written authorization.
- Official UPES CDN photos are referenced for student/campus imagery:
  - https://upeswebsitecdn-prod-hphqfhc0b8h2ffhf.a02.azurefd.net/drupal-data/2025-03/Untitled%20design%20%2813%29.webp
  - https://upeswebsitecdn-prod-hphqfhc0b8h2ffhf.a02.azurefd.net/drupal-data/2025-03/cc-1%20copy.webp
  - https://upeswebsitecdn-prod-hphqfhc0b8h2ffhf.a02.azurefd.net/drupal-data/2025-03/cc-3%20copy.webp
  These are remote image references; photos are not bundled offline. Verify image availability and licensing before commercial use.

## Official UPES references checked 23 December 2026
- Official website: https://www.upes.ac.in/
- Admission alerts (2027): https://www.upes.ac.in/admissions/admission-alerts
- Eligibility criteria: https://www.upes.ac.in/admissions/eligibility-and-selection-criteria
- BA LL.B. (Hons.) programme: https://www.upes.ac.in/school-of-law/ba-llb-hons
- ULSAT Law admissions 2027: https://www.upes.ac.in/admissions/admission-alerts/ulsat
- Undergraduate programmes: https://www.upes.ac.in/admissions/undergraduate-courses
- Contact: https://www.upes.ac.in/contact
- Official application portal: https://admission.upes.ac.in/Login
- Toll-free: 1800 102 8737 (10:00 AM–7:00 PM)
- Email: enrollments@upes.ac.in
- Bidholi Campus: P.O. Bidholi Via Prem Nagar, Dehradun – 248007, Uttarakhand, India.
- Kandoli Campus: P.O. Kandoli Via Prem Nagar, Dehradun – 248007, Uttarakhand, India.
- UPES official 2027 admissions alerts show applications open for MBA, BBA, integrated BBA-MBA, B.Des./M.Des., B.Tech., 5-year law, B.Pharm. and LL.M. programmes. Confirm latest programme availability and criteria on the official website.
- BA LL.B. (Hons.) is a five-year integrated degree; official page currently states minimum 50% in Class X and XII, with ULSAT / CLAT / Board Merit pathways subject to current intake conditions.

## Important authorization and privacy notice
This is a StepinStudent-operated admission enquiry and lead-management page, NOT UPES's official website or application portal. Do not imply university ownership, endorsement or authorized partnership unless a written agreement exists. Obtain written permission before using UPES logo, institutional marks, official photos, or other protected assets in paid advertising or public production deployment. The checkbox allowing data sharing with UPES is separate and optional; do not share student data without explicit opt-in and an appropriate partner/data-processing agreement.

## Frontend setup
Requires Node.js LTS and npm.
```powershell
cd frontend
npm install
npm run dev
```
Open the Vite URL shown in the terminal (normally http://localhost:5173).

## Backend setup — Java 17
Requires JDK 17, Maven and MySQL.
1. Create/configure the MySQL database using `backend/src/main/resources/db/schema.sql`.
2. Set environment variables using `backend/.env.example`.
3. In a second PowerShell terminal:
```powershell
cd backend
mvn clean install
mvn spring-boot:run
```
The project uses Spring Boot 3.4.1 and `java.version` 17. Confirm `java -version` reports Java 17.

Configure `LEAD_NOTIFICATION_EMAIL` to your StepinStudent inbox and SMTP host/port/username/password. For Gmail, use an App Password.

## Form and lead features
- Student name, mobile, WhatsApp, email, state, city, school, programme, admission session.
- Required StepinStudent contact consent and separate optional UPES data-sharing consent.
- Unique lead ID, MySQL persistence and email notification.
- UTM source, medium and campaign attribution.
- Admin lead listing, assignment and status update endpoints.

## API endpoints
- `POST /api/leads`
- `GET /api/health`
- `GET /api/admin/leads` (X-Admin-Key)
- `PATCH /api/admin/leads/{id}/assign` (X-Admin-Key)
- `PATCH /api/admin/leads/{id}/status` (X-Admin-Key)

## Production checklist
Add production-grade admin authentication/authorization (JWT/OIDC), CAPTCHA, rate limiting, audit logging, encryption, privacy notice, data retention/deletion, HTTPS, secret management, backups and monitoring. The included admin API key is a starter safeguard, not a complete production identity system.


## UI fixes in the latest patch
- Main navigation, programme cards, law CTA, Apply Now and admission/eligibility shortcuts now navigate to sections of this landing page or the enquiry form. They no longer send a prospective student into the UPES pages that were returning HTTP 403 in the reported browser session.
- Removed the Pinterest-hosted law photo that was returning 403 and replaced it with an official UPES CDN image reference.
- Re-cropped the UPES logo to remove the stray horizontal line from the screenshot and made its white background transparent, so the footer wordmark can display on the navy footer.
- Only the clearly labelled “UPES Official Website” footer link opens the UPES homepage externally. The university may still apply access restrictions to some of its own URLs; this project cannot control UPES server responses.
