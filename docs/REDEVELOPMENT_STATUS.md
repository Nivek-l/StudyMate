# StudyMate redevelopment — foundation branch

Target branch: `redevelopment/studymate-foundation`
Base: `main`
This work is intentionally isolated; do not merge or push it to `main` until reviewed.

## Implemented in this milestone

- Replaced the two raw JSON `<pre>` output surfaces in the student Studio with a structured content renderer for generated notes, summaries, explanations, flashcards, CBT questions, concept nodes, study sessions, narration segments and storyboard scenes.
- Added responsive document styling and viewport-containment rules intended to prevent long generated content from expanding the mobile layout.
- Added a persistent academic-profile completion prompt. It reads the user's profile row and displays only when `onboarding_completed_at` is empty. Saving writes the institution, faculty, department, level, semester and completion timestamp to the existing profile row. It does not create a new account.
- Added migration `0006_academic_onboarding_and_offerings.sql` to link profiles to the administrative academic directory and establish course offerings and student course selections with RLS policies.
- Added an admin AI usage endpoint backed by the existing `ai_usage_events` table, and replaced the disconnected AI Intelligence placeholder with request, success/failure, token, model and feature usage views.
- Extended the admin user API and detail view to include academic profile information where available.
- Kept Expenses and Payments modules and their existing routes/navigation intact. Their visual and workflow redesign remains outstanding.

## Required deployment steps

1. Review and apply `supabase/migrations/0006_academic_onboarding_and_offerings.sql` after migrations 0001, 0003 and 0005.
2. Confirm the production academic catalogue contains active institutions, faculties and departments. The profile prompt reads from these catalogue tables.
3. Run the project's install, lint, typecheck and build commands in the deployment environment.
4. Test onboarding with (a) a new verified account, (b) an existing account with no completed academic profile, and (c) an account whose `onboarding_completed_at` is already populated.
5. Verify AI usage views against known rows in `ai_usage_events`. The dashboard deliberately does not estimate spend because model-specific pricing is not configured.

## Not yet implemented / release blockers

- Student course selection from `academic_course_offerings` and automatic creation/linking of course workspaces.
- Registration-time profile capture before first authenticated entry. Current implementation prompts immediately after the first authenticated session, including newly registered users after verification.
- Institution alias matching and institution-submission approval workflow.
- Complete recording transcription, durable background processing and generated-note persistence.
- End-to-end AI tutor, personalised quiz generation, CBT attempts, adaptive mastery calculation and intelligent planner.
- True audio generation/playback and rendered interactive diagrams/video.
- Full user-directory search/pagination improvements and complete admin profile actions.
- Expenses and Payments redesign; existing modules remain present and are not removed.
- Question Review workflow and lecturer portal.
- Automated unit, integration, end-to-end, accessibility and Android device tests.

A feature must not be described as complete until its end-to-end acceptance scenario has passed. This milestone has been committed through the GitHub integration; a local package build/test run has not yet been performed in this environment.
