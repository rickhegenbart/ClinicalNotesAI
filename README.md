# ClinicalNotesAI synthetic demo

A static, fictional-data interface preview for GitHub and Render. It has no server, database, login, patient data, or external service connections. It is not an EHR, not HIPAA compliant, and must not be used for care.

## Deploy on Render

1. Upload the contents of this folder to a new GitHub repository.
2. In Render, choose **New → Static Site** and connect that repository.
3. Render detects `render.yaml`; use `static` as the publish directory if prompted.
4. Deploy. No environment variables or secrets are needed.

The `static/index.html` interface includes fictional clients, services, billing, consent form previews, notes, and simulated video and analysis interactions. Browser-only edits reset on refresh. Video is not connected and the page does not request camera or microphone access. Facial emotion results are not calculated in this static demo. `synthetic-data.json` is a separate example dataset for future backend work.

## Before any real client use

This demo has no authentication, durable records, authorization, audit logging, encrypted storage, secure deletion, backup/recovery, or clinical validation. Do not add real client information. Real telehealth, transcription, billing, or facial movement analysis needs a secured backend, appropriate contracts and BAAs, participant consent, access controls, and clinical/privacy/security review. See `production/DEPLOYMENT_READINESS.md` in the full source project for the video integration plan.
