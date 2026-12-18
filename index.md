---
title: Changelog
---

# Changelog

This changelog tracks notable features, updates, fixes, tests, and maintenance work applied to the app since its creation. Entries are listed in reverse chronological order and are based on the non-merge Git history through commit `7ef3c8d`.

## 2026-12-18

- **Feature** — Reviewer Import selects the CSV template for the instance’s login provider. Neon uses the account ID (`neon_id`) and MemberClicks uses `mc_id`. Both require email. Validation flags conflicting Neon accounts before import.
- **Update** — When a submission type reaches its review deadline, its assignments disappear from non-admin reviewers’ dashboards and direct links to reviews and PDF packets close. Admin reviewers retain read-only access.

## 2026-12-17

- **Feature** — Submitters and admins can mark someone as the submitter only on an abstract’s Authors page. The submitter keeps access and receives confirmation emails without appearing in author lists, review packets, reports or programs as an author.
- **Deployment** — Apply `docs/database/submitter-only.sql` before deploying. Existing submissions retain their current author credits.

## 2026-12-16

- **Feature** — Linking an abstract in Scheduler supplies the session title, date and time in submission email previews and sends. Active links take priority over imported details, which remain available after unlinking.
- **Fix** — Scheduler opens at the meeting, remembers the selected date in the tab, shows the full week range and uses meeting time. Accepted abstracts with unset decline flags are searchable by submission number, title or speaker, including names with middle initials.

- **Fix** — Removing an author from a submission now preserves their profile, submitter access and links to other submissions.
- **Fix** — Reviewer PDFs preserve scientific symbols and include PNG, JPEG, PDF and Word (DOCX) uploads, even when a file has the wrong extension. If a file cannot be included, the packet identifies it and directs reviewers to the original on the review page.

## 2026-12-10

- **Feature** — Admins can set optional Call for Reviewers opening and closing times in General Configuration using the instance time zone. The schedule applies to direct links and is checked again when a reviewer submits.
- **Deployment** — Apply `docs/database/reviewer-call-window.sql` before deploying to add the two optional schedule fields.
- **Feature** — Admins can reserve a submission topic for a reviewer team within an instance. Matching enforces the restriction in both directions, uses standard matching for the remaining pool, and flags existing panel members outside the selected rules.
- **Feature** — Admins can preview presentation confirmation, call-for-reviewers, review, and submission forms. Sample answers trigger the same conditional questions as the live forms and are discarded when the preview closes.
- **Feature** — Admins can map custom email tags to submission questions, review questions, and decision annotations. Author email bodies resolve each tag for the recipient’s submission and separate answers from multiple reviewers. Copying a submission type or instance preserves its mappings.
- **Deployment** — Apply `docs/database/custom-email-merge-fields.sql` before deploying to add storage for the tag mappings.

## 2026-12-09

- **Fix** — Submission Quick View can resend submission confirmations and payment receipts that have no linked template. It uses the instance defaults and rebuilds receipts from the recorded transaction reference, amount, and payment date.
- **Feature** — Submission-author email templates can filter recipients by Accepted Confirmation. Select any combination of Yes, No, and Not answered, or leave all unchecked to include every confirmation status.
- **Update** — Submission Quick View and its Excel export show Submission ID, submitting author email, and submission status. Admins can combine the ID and email filters. Internal IDs are omitted.
- **Feature** — View delivery history for a submission and resend a message to its original recipients using its linked template and current submission data. Each resend appears as a separate delivery attempt.

## 2026-12-08

- **Feature** — Add a `{{decisionAnnotation}}` email merge field populated from each submission's saved decision annotation in previews, individual messages, bulk sends, reminders, and submission confirmations.
- **Update** — Make the reviewer-form institution question optional in assignment matching. When omitted, topic matching remains available and institution variety uses the reviewer's profile Organization field, with directory names and aliases used for normalization.
- **Fix** — Apply submission form visibility rules to reviewer pages and final submission summaries. Show “Work in progress?” with the saved Yes or No when the question applies, and display identical answers from duplicate branches once.
- **Tests** — Use BigInt values compatible with the configured TypeScript target in the Comments to Authors email test.

## 2026-12-07

- **Feature** — Add a Degree merge field to all email template editors and populate it with the submitting author's degrees in previews and delivered emails.

## 2026-12-04

- **Fix** — Opening a late-submission link limits new dashboard submissions to the type selected for that link.
- **Update** — Late-submission recipients now land on the dashboard after sign-in. Until their private deadline, they can finish their own pending entries in the current instance and start additional submissions of the selected type. Existing installations must reapply `docs/database/late-submission-access.sql` to allow multiple submissions per link.
- **Fix** — Recipients can sign in from private late-submission links without triggering “Invalid login origin.” The private link code stays out of referrer headers.

## 2026-12-03

- **Update** — The reviewer assignment limit applies to new submissions in each run. Existing assignments still count toward workload balancing and projected totals.
- **Update** — Proposed Assignments shows how many assignments each reviewer would gain in the current run and their total workload afterward. Both matching modes show the same counts on every row for that reviewer.

## 2026-12-02

- **Fix** — Submission Quick View lists and exports only active, non-test submissions.
- **Update** — Dashboard test emails sample the most recently updated matching active submission whose linked submitting author has both a first and a last name. Submission-author template previews use the same lookup in both saved templates and the editor and show the full matching audience count. The test email confirmation displays the SES message ID, which the app also logs with the email history ID.

## 2026-12-01

- **Feature** — Add Manage Pages for submission types and sub-abstracts. Admins can add, rename, reorder, and delete empty pages, and move questions between pages while preserving saved responses. Authors use a single Questions screen.

## 2026-11-25

- Fix: Render presentation confirmation URLs as clickable links in email previews and delivery.
- Feature: Add a Comments to Authors merge field for completed reviews in author notification emails.

## 2026-11-23

- Maintenance: Refresh locked dependencies, including Next.js 15.5.29 and React 19.3.1. Update the Vitest JSX configuration and verify that clicking the dialog backdrop still prompts before discarding author edits.
- Feature: The Reports sidebar now groups Report Builder, Submission quick view, and Presentation Confirmation. In Submission quick view, admins can filter non-test submissions by friendly ID, expand a submission to see its main author, and export matching submissions and authors to Excel.
- Feature: Admins can review presentation confirmations in the selected instance and export an Excel workbook with confirmation answers, abstract identifiers and titles, main author details, and presentation schedules. The report and export include submitted abstracts with a recorded acceptance type and exclude test submissions and submissions explicitly marked inactive.
- Fix: Reports submenu links can wrap onto a second line without clipping on narrow sidebars.

## 2026-11-20

- Feature: Add an instance-specific Volunteer role in User Administration. Volunteers can start their own regular submissions for active top-level types outside public submission dates and without membership. Existing drafts and private late-submission links follow their current rules.
- Update: Show email and organization in User Administration and preserve roles such as Speaker when saving.
- Tests: Cover role assignment and removal, instance boundaries, submission type availability, and private-link expiration and revocation.

## 2026-11-19

- Feature: Choose blinded or unblinded abstract links when building reports. Saved reports retain the choice, and current and past-instance Excel exports use the corresponding link labels. Existing reports default to blinded links.
- Security: Sign links for their selected visibility so blinded links cannot be changed to reveal authors. Unblinded read-only pages include parent and sub-abstract author details without requiring sign-in.
- Tests: Cover visibility selection and restoration, export links, author display, and rejection of altered link modes.
- Fix: Accept whole-pixel rounding at login artwork aspect-ratio boundaries so images such as 1122 by 1402 pixels can be uploaded.
- Tests: Cover rounded 2:3 and 4:5 boundaries and reject dimensions beyond the rounding allowance.

## 2026-11-18

- Feature: Add a By Submission tab to Review Completion with assigned and completed review counts, including submissions with zero assignments. Both tabs share the submission-type selection. The submission tab has an editable target that defaults to three and a filter for entries below target. Conflict recusals are excluded from completed review counts.
- Tests: Cover tab navigation, target filtering, duplicate assignments, zero-review submissions, and conflict recusals.

## 2026-11-16

- Fix: Include sub-abstracts in submission-author email audiences when their child submission type is selected, while keeping unfiltered email audiences limited to top-level submissions.
- Tests: Cover direct child submission-type filtering for email recipients and merge fields.
- Feature: Add presentation date, presentation time, and presentation session merge fields to submission email templates.
- Tests: Cover presentation-detail substitution in submission email recipient data.
- Fix: Automatically grant portal Admin on MemberClicks sign-in only for the authenticated profile's Admin member type, ignoring broader MemberClicks administrative authorities. Preserve existing portal roles and validate profile responses before synchronization.
- Tests: Cover normalized Admin member types, non-Admin and malformed profiles, sign-in authority independence, and preservation of manually assigned roles.

## 2026-11-13

- Feature: Add optional presentation date, presentation time, and session name columns to decision imports, with omitted-column preservation and blank-cell clearing.
- Tests: Cover parsing, validating, preserving, clearing, and importing optional presentation details.

## 2026-11-12

- Feature: Add configurable Biography fields for submission and sub-abstract authors, with multiline entry, saved-value editing, clearing, and required-field completion checks. Biography is also available for MemberClicks field mapping.
- Maintenance: Add nullable `abstract_authors.author_bio`; manually apply `docs/database/author-biography.sql` before deployment. No database changes were applied.
- Tests: Cover biography creation, editing, clearing, disabled-field handling, required validation, and submission-type configuration.

- Feature: Add an optional dark mode logo with admin upload, removal, and preview before publishing. Landing, login, and dashboard pages fall back to the program logo when no dark mode logo is configured.
- Update: Allow dark previews using the default palette without enabling custom dark colors.
- Maintenance: Add nullable `abstract_instances.client_dark_theme_logo`; manually apply `docs/database/client-dark-theme-logo.sql` before deployment. No database changes were applied.
- Tests: Cover dark logo publishing, removal, invalid asset URLs, and preview switching with program-logo fallback.

- Update: Use the current instance name for browser tab titles and prefer valid HTTP(S) `favicon_url` images, retaining existing favicon fallbacks.
- Maintenance: Add nullable `abstract_instances.favicon_url`; apply `docs/database/instance-favicon-url.sql` before deployment. The migration remains unapplied because database authentication failed.
- Tests: Cover instance-name titles, custom favicon URLs, and fallback behavior for missing or invalid URLs.

## 2026-11-11

- Update: Rename the reviewer assignment list to Completed Submissions, add submission ID search and sortable data columns, and display results in an 80vh container with theme-matching scrollbars and sticky headers.

- Fix: Apply shared review-completion rules, including conditional question visibility, to reviewer email previews and distribution. Scoring complete: No includes only reviewers with outstanding assignments in the current instance and excludes unassigned reviewers.
- Tests: Verify matching preview and send audiences for both scoring-completion choices, conditional questions, and assignment scope.

- Fix: Match reviewer imports to User accounts by email within the selected instance. Create separate User/Reviewer accounts for new emails and co-author-only matches, and preserve existing roles when adding Reviewer.

- Update: Display panel quality, proposed assignments, blocked reviewer pairs, and unfilled submissions in separate 80vh sections with theme-matching scrollbars and keyboard-accessible scrolling.

- Feature: Add an “Include all reviewers” option for assignment runs that bypasses reviewer-form eligibility mappings for the selected submission types, while retaining team filters, conflict exclusions, workload limits, and saved mappings.
- Fix: Exclude Admin, admin, and ADMIN accounts from eligible reviewer lists, reviewer teams, and new automatic assignments. Preserve existing assignments and saved reviews.
- Tests: Cover all-reviewer preview and insertion, mapping visibility and restoration, and admin exclusions in reviewer pools and team eligibility.

- Fix: Save explicit negative conflict-of-interest responses so reopened reviews show the reviewer’s selection, while continuing to treat only affirmative responses as declared conflicts.

## 2026-11-10

- Feature: Add a reviewer completion report for administrators, with submission-type filtering, reviewer assignment totals, and completed and outstanding submission lists.
- Tests: Cover batched completion reporting, duplicate assignments, conditional and conflict responses, child-abstract reviews, empty states, and filter navigation.

## 2026-11-04

- Update: Use the configured title on the login page and remove the fixed “Annual Meeting” subtitle and its appended year.

## 2026-11-03

- Fix: Keep co-author-only profiles out of sign-in and reject existing sessions tied to them. Neon and MemberClicks reuse an eligible account when the same person is listed as a co-author, preserving reviewer assignments and submission credits.
- Fix: Let abstract forms save with attachments up to the existing 20 MB per-file limit by aligning Next.js request buffering with the server action limit.
- Fix: Block reviewer assignments to a submission they authored through a separate profile by matching provider IDs within the instance and honoring verified profile links.

## 2026-11-02

- Fix: Preserve standard submission topic selections when an answer also contains write-ins. Add exact administrator-approved write-in mappings as a single-topic fallback only when no standard topics were selected; keep original answers and strict reviewer eligibility unchanged.
- Update: Use author and coauthor identity as the sole automatic assignment conflict criterion. Sharing an author institution no longer blocks or flags a reviewer; retain institution variety as a soft preference and respect explicit reviewer recusals. Remove author-institution lookups and missing-affiliation warnings.
- Feature: Improve automatic reviewer panels using mapped topic expertise, reviewer-form and profile institution checks, exact institution aliases, varied reviewer pairs, and balanced total workloads. Add explicit source configuration and panel quality reporting.
- Update: Default to four reviewers per submission, fill only missing slots around preserved panels, and make workload caps optional. Retain every existing assignment and saved review; preserve recusals while adding eligible replacement slots. Team batches remain available.
- Tests: Cover partial and full panels, current preferences and recusals at insertion, institution conflicts, topic visibility and aliases, repeatability, shortages, configuration boundaries, and a synthetic 66-reviewer/94-submission run.
- Feature: Match new automatic reviewer assignments strictly to submission types selected on the Call for Reviewers form. Add administrator option-to-type mappings, excluded-reviewer reasons, and eligibility and shortage reporting by type while preserving existing assignments.
- Maintenance: Configure submission type matching separately in each instance before its next algorithm run. Reuse existing saved responses and question settings without a database migration; missing, invalid, or ambiguous selections grant no automatic eligibility.
- Tests: Cover mapping validation, conditional and legacy responses, type restrictions, preference changes between preview and insertion, existing assignment preservation, and mapping controls.
- Feature: Include clickable View blinded abstract links in current and past-instance Excel report exports. Committee members can open a read-only submission and its sub-abstracts without signing in, with author strings hidden regardless of the submission type's review settings.
- Security: Use dedicated, hostname-bound signatures for blinded access; reject altered links and removed submissions, prevent caching and indexing, and suppress referrers. No database migration is required.
- Tests: Cover export filtering and authorization, Excel hyperlinks, token and instance boundaries, forced blinding, conditional responses, attachments, and public read-only views.

## 2026-10-31

### Added

- Add an authenticated, instance-scoped Member Intel activity change feed with bounded pages, exact idempotent acknowledgments, durable deletion/relationship capture, and feed epochs. Existing member activity summaries remain compatible.
- Prepare the additive database journal, receipt tables, runtime-role grants, and capture triggers in `docs/database/member-intel-activity-changes.sql`. The production migration has not been applied. Deploy this source feed before Member Intel's daily 2 AM Central changes-only consumer; see `docs/member-intel-activity-changes.md`.
- Cover authentication, input validation, instance/consumer isolation, acknowledgments, and migration-required responses in contract tests.

## 2026-10-30

- Update: Enlarge and center logos on the login landing page, sign-in pages, and standalone account registration and recovery pages to match the sidebar logo sizing.
- Feature: Add an admin-only View blinded abstract option to report actions and individual submission pages. Show the abstract ID, title, and saved responses without parent or sub-abstract author strings, preserving report navigation and requiring no reviewer assignment.
- Tests: Cover author-string omission, admin and instance access boundaries, read-only draft views, report actions, and unchanged ordinary summaries.

## 2026-10-29

- Update: Enlarge and center the sidebar logo, and widen create and edit submission type dialogs while preserving mobile margins and vertical scrolling.
- Fix: Allow standalone password setup and recovery forms to pass same-origin validation by using an origin-only referrer policy. Keep invitation tokens out of referrers, reject untrusted origins, and preserve MemberClicks, Neon, and private late-submission behavior.
- Tests: Cover local-auth page and redirect policies, invitation completion and retries, untrusted-origin rejection, and unchanged SSO routes; verify native browser form submission.
- Update: Widen add and edit question dialogs for submissions, reviews, reviewer calls, and presentation confirmations to match the email dialog width while preserving field order, mobile stacking, and vertical scrolling.

## 2026-10-28

- Feature: Allow review checkbox questions to enforce a maximum selection count and conditional review questions to match multiple radio or dropdown answers.
- Update: Make completed reviews explicitly editable until their submission type's review deadline, then keep saved answers available to view and reject late saves.
- Tests: Cover selection limits, recommendation branching, saved-review edits, and deadline locking.
- Fix: Show active legacy email templates with unset type markers in the email administration list, while keeping default submission notifications on their separate page.

## 2026-10-22

- Feature: Add an optional report column that combines all coauthor names into one cell, while always showing the submitting author immediately before the contact email in report tables and Excel exports.
- Tests: Cover saved-report compatibility, author-name loading, and CSV and Excel column output.

## 2026-10-20

- Fix: Keep submission type names visible on existing dashboard submissions after the type is inactive or closed, while preserving availability rules for starting new submissions.
- Fix: Give reviewer teams separate batches when they review the same submission types. Skip every abstract with an existing reviewer assignment, including partially assigned abstracts, and insert new assignments without deleting or replacing existing rows.
- Fix: Include existing reviewer workloads across eligible submissions in the instance when enforcing reviewer limits. Recalculate and insert within a serializable transaction to protect concurrent team runs.
- Update: Show how many assigned abstracts were skipped, explain batch preservation, and require a fresh preview after insertion or an uncertain response.
- Tests: Reproduce sequential Team A/Team B runs over 81 abstracts, repeat-run capacity limits, manual and partial assignment preservation, deduplicated workloads, and concurrent-run conflicts.

## 2026-10-19

- Feature: Add standalone email/password authentication for explicitly enabled instances, including verified registration, password recovery, account settings, administrator invitations, suspension, and session revocation. Preserve existing MemberClicks and Neon login behavior.
- Security: Store Argon2id credentials separately from editable author profiles, hash single-use email tokens and revocable session secrets, and recheck login email under lock during recovery and login. Retain per-email and per-account limits without requiring a trusted-IP proxy header or a shared anonymous instance quota.
- Compatibility: Keep standalone submissions free and open to nonmembers, disable AMS search/payment paths for local instances, and limit local submission history to the current instance.
- Maintenance: Include manual standalone-auth SQL, activation and rollback instructions, dedicated auth-email SES configuration, and explicit administrator-bootstrap and cleanup commands. Apply the SQL separately before deploying; no migration or instance activation runs automatically.
- Tests: Cover standalone enrollment, recovery, email-change races, coauthor claiming, session revocation, role and instance boundaries, account/email rate-limit isolation, and preserved MemberClicks/Neon paths.
- Fix: Exclude deleted and test submissions from assignment algorithm previews and insertion while retaining eligible legacy submissions with an unset active flag.
- Feature: Add instance-specific reviewer teams with administrator-defined names and membership, including support for existing imported team numbers. Team changes preserve existing submission assignments.
- Feature: Run automatic assignments for a selected reviewer team and one or more submission types, preserving assignments outside the selected submission scope. Reject stale instance selections and invalid team, type, or reviewer selections.
- Maintenance: Add team-name storage and deployment SQL in `docs/database/reviewer-teams.sql`, plus administration and assignment-scope documentation.
- Tests: Cover assignment exclusions, scoped publication, team membership changes, authorization, instance isolation, legacy teams, and team/type selection controls.

## 2026-10-16

- Update: Store poster numbers as nullable text and preserve letter suffixes, prefixes, and leading zeros in journal previews, views, and exports. Coordinate deployment with `docs/database/poster-number-text.sql`.
- Fix: Sort poster labels naturally, with empty labels last and existing secondary sort criteria preserved. Add regression coverage for text labels, long numbers, grouping, and tie-breakers.

- Fix: Deleting a submission type question now marks it inactive, preserving the question and its existing answers. Update the confirmation and success messages to explain this behavior.
- Tests: Cover question deactivation, answer preservation, page-linked questions, admin authorization, and instance scoping.
- Fix: Load submission checkbox responses from their saved answer arrays without splitting choice labels or free-text Other answers at commas. Retain comma-separated text as a fallback for legacy answers without a populated array.
- Tests: Cover comma-containing category labels, existing extra values, genuine Other responses, and legacy scalar answers through the submission edit page. Preserve question configuration and saved responses.

## 2026-10-15

- Update: Send web and scheduled-reminder email directly through Amazon SES using the existing IAM group policy and dedicated `SES_*` settings, removing the AWS-API email relay dependency.
- Fix: Preserve CC/BCC, instance sender addresses, HTML/plain-text bodies, SES message IDs, and delivery-event tracking tags. Disable SDK retries and retain uncertain delivery outcomes for reconciliation rather than risking duplicate sends.
- Tests: Cover direct SES configuration, message payloads, tracking tags, and definite versus uncertain failures.
- Update: Search Neon author accounts directly through Neon CRM using existing instance credentials, removing the remaining AWS-API relay call. Preserve individual-account filtering, existing name/email rules, first-page results, and author identity handling.
- Fix: Bound Neon searches to ten seconds, report access/rate-limit/network/invalid-response failures, and ignore stale search results after the query or submission changes.
- Tests: Cover direct Neon request formatting, credential formats, preserved search behavior, failure handling, and stale responses.

## 2026-10-14

- Feature: Add private late-submission links in Submission Admin, with a recipient email, submission type, individual expiration in the instance timezone, and early revocation. Public submission deadlines remain unchanged.
- Update: Return recipients to their private link after MemberClicks or Neon sign-in, reuse an unfinished draft where available, and apply the private deadline to its sub-abstracts. Expired or revoked access blocks recipient edits, final submission, and new payment attempts while preserving normal admin access.
- Maintenance: Add late-submission access storage and deployment SQL in `docs/database/late-submission-access.sql`. Store token hashes and atomically claim each link for one top-level submission.
- Tests: Cover admin authorization, recipient and instance matching, expiration, revocation, timezone validation, repeated visits, concurrent-claim retries, SSO return handling, and deadline enforcement throughout the submission workflow.

## 2026-10-13

- Feature: Let administrators update the login page's Create Account URL in General Configuration, with URL validation and the option to leave it blank to disable the button. Uses the existing database field without a migration.
- Fix: Respect a cleared Create Account URL even when the instance cookie still contains an older link.
- Tests: Cover saving, clearing, and rejecting invalid account URLs, plus login button behavior with an outdated instance cookie.
- Feature: Add a sortable Symposium ID to web and Excel reports containing sub-abstract types, using the same grouping value for selected parent submissions and their children.
- Fix: Include sub-abstracts in reports filtered to Submitted when their parent abstract has been submitted.
- Update: Streamline report building to show questions only for selected submission types, simplify the default result columns, widen titles, separate filters from actions, and open a selected submission viewer in a new tab.

## 2026-10-12

- Fix: Accept the 42-character Server Action IDs generated by Next.js 15, restoring submission saves, finalization, and other form actions blocked by the malformed-request filter. Add regression coverage using a generated action ID and invalid ID lengths.
- Tests: Align malformed-cookie coverage with the existing quiet fallback behavior.
- Fix: Reject malformed Server Action requests before they reach Next.js action handling, preserving valid action IDs and API/webhook routes; malformed `INSTANCE` cookies now fall back quietly to fresh instance resolution.
- Fix: Keep review-question order numbers aligned with saved values so gaps do not incorrectly block conditional logic. Default new questions to the number after the highest saved order, and refresh logic eligibility when opening the add dialog.
- Fix: Save drag-and-drop order changes in one transaction, including renumbering that leaves the question sequence unchanged. Block edits during reordering and restore saved numbers when a reorder fails or is cancelled.
- Tests: Cover saved-order edits, conditional review questions, new-question defaults, drag saves under React Strict Mode, and failed or cancelled reorders.

## 2026-10-08

- Fix: Remove the separate final submission action from child abstracts and clarify that they are validated when the parent submission is finalized.

## 2026-10-07

- Fix: Preserve unsaved conditional answers when hiding and reopening reviewer-call and presentation-confirmation questions, and update nested visibility immediately for source changes and checkbox Select All.
- Fix: Exclude hidden saved answers from report values, review averages, and reviewer assignment exports while retaining them for later editing.
- Fix: Validate conditional child-review completion using source options and display order, and refresh question-logic source eligibility when opening add or edit dialogs after configuration changes.
- Tests: Add regression coverage for all five conditional-question review findings, including hidden-answer preservation, per-reviewer score filtering, nested branches, checkbox Select All, and refreshed or reordered dialogs.

## 2026-10-05

- Fix: Store review opening times separately from submission opening times so editing either schedule no longer changes the other.
- Maintenance: Add the nullable `review_open_date` column and manual deployment SQL in `docs/database/review-open-date.sql`, preserving existing submission dates and review deadlines. Administrators must enter intended review opening times and check any submission opening times overwritten by the previous shared setting.
- Tests: Cover independent schedule updates, instance-timezone conversion, and review-open display when a date is set or unset.

## 2026-10-02

- Removed: Retire the instance-54 SBSM reviewer assignment page, matching rules, exports, and supporting tests and documentation. Preserve the general reviewer assignment tools, CSV assignment import, and payment-test checkout-key correction.

## 2026-10-01

- Feature: Align conditional question logic across submission, review, call-for-reviewer, and presentation-confirmation forms, including any-earlier-question sources, checkbox any/all matching, invalid-rule warnings, nested visibility, and preservation of hidden answers.
- Update: Hide the add sub-abstract option once a submission reaches its configured child maximum, and enforce the same limit on the server.

## 2026-09-30

- Feature: Let administrators configure minimum and maximum child counts for submission types with sub-abstracts, treating zero as unlimited and validating every active child's required fields and author count before parent submission without requiring the children to be submitted separately.

## 2026-09-29

- Feature: Let submission types include a separate review form for every child abstract, store reviewer answers against each child, and require all child reviews for assignment completion.
- Feature: Add a review administration CSV import for up to 5,000 reviewer assignments using reviewer IDs and friendly abstract IDs, with instance-scoped validation, duplicate protection, and specific invalid-payload feedback.

## 2026-09-28

- Feature: Add filtered CSV and Excel exports for Call for Reviewers responses from the reviewer administration area.
- Feature: Add an instance-54 SBSM reviewer assignment page that matches submission types, topics, and clinical-trial experience, treats each symposium as one review, and balances workload within reviewer limits.
- Safety: Preview assignments and export CSVs before replacing only the included submissions' assignments. Require acknowledgement of shortages, reject stale previews, and block replacement after reviews have started. No database migration is required.
- Tests: Cover matching priorities, symposium aggregation, conflict exclusions, instance access, transactional replacement, and preview controls.

## 2026-09-23

- Feature: Allow an edited submission author to be made the submission's sole main author when changes are saved.
- Update: Add a Save responses button beside the back link at the top of submission questions and rename Final Submission to Finalize Submission.

- Update: Shorten the submission overview heading to “Submission Information.”

## 2026-09-22

- Maintenance: Upgrade Next.js and its matching ESLint configuration to version 15.5.26.
- Documentation: Refresh local setup and verification instructions and simplify TypeScript guidance while preserving existing compiler and lint settings.

## 2026-09-16

- Update: Clarify that the question inclusion checkbox applies to the submission type’s overall character/word limit.
- Feature: Add optional word or character limits to individual paragraph fields, with live response counts and enforcement on save and final submission, independently of the overall submission limit. Uses existing field settings without a database migration.
- Update: Display each posting's friendly submission ID across reports, exports, reviewer workflows, email content, historical views, assignment tools, and member activity instead of exposing its database primary key.
- Fix: Show a clear unavailable state for legacy postings without a friendly ID rather than falling back to the database primary key.
- Fix: Exclude child abstracts from dashboard totals, charts, and bulk or scheduled submission-author audiences while keeping them available for deliberate individual emails and normal reviewer notifications.
- Fix: Keep included and required author-field menus open while selecting multiple fields when creating or editing submission types.

## 2026-09-10

- Feature: Add independent review guidance with admin draft, preview, publish, and PDF controls; both reviewer guidelines links now open the published review content.
- Maintenance: Add the review guidance Prisma model and manual SQL in `docs/database/review-guidance.sql`; apply the SQL before deployment.
- Tests: Cover independent review publishing, draft visibility, access controls, and shared guidance editor behavior.
- Feature: Let administrators duplicate email templates into numbered copies and immediately edit them, preserving message content and recipient filters while leaving send history and scheduled reminders with the original.

## 2026-09-09

- Update: Clearly confirm successful reviewer application submission in both the toast notification and inline form message.
- Feature: Let administrators insert previewed reviewer assignments, replacing assignments for submitted abstracts in the selected instance in one transaction.
- Fix: Exclude main authors, submitting authors, and coauthors from reviewing their own submissions, including when organization information is missing.
- Feature: Add soft removal from the Call for Reviewers responses list while preserving accounts, responses, reviewer roles, and existing assignments.
- Maintenance: Add the reviewer-call removal timestamp and deployment SQL in `docs/database/reviewer-call-soft-removal.sql`; apply the SQL before deploying.
- Tests: Cover assignment insertion, author conflicts, and reviewer-call removal with server and UI regression tests.

## 2026-09-04

- Update: Displayed the configured instance name as the landing page heading instead of the generic abstract submission label and year.

## 2026-09-03

- Feature: Grant the local Admin role during MemberClicks login when the OAuth token contains the exact `ROLE_ADMIN` authority, while preserving existing roles and preventing duplicate Admin entries.

## 2026-09-02

- Feature: Let administrators configure included and required author fields for child sub-abstract submission types.
- Update: Separated Main author and Presenting author assignments so each badge can appear independently or together without presenter changes altering submission ownership.
- Fix: Kept newly created sub-abstracts on the parent overview as cards and stopped automatically assigning the parent submission's main author to them.
- Fix: Marked authorless sub-abstracts as needing attention and prevented submission until at least one author is added.

## 2026-09-01

- Fix: Persisted drag-and-drop author ordering so reordered authors remain in the selected sequence after refresh.

## 2026-08-31

- Update: Required one presenting author before submission or payment when the submission type includes the presenting-author question, while leaving other author forms unaffected.

## 2026-08-28

- Feature: Added conditional branching to review questions, including checkbox any/all matching and conditional-aware completion and export statuses.
- Update: Limited each submission to zero or one presenting author, automatically replacing the current presenter when another author is selected.
- Update: Renamed the submission overview action to “Add/Edit Submission Info” for consistency with the authors action.
- Fix: Extended the add-author unsaved-information warning to Cancel and backdrop dismissals, preserving entered details when users continue editing.
- Fix: Displayed call-for-reviewer heading-only fields as section headings without response inputs, metadata, or interruptions to question numbering.

## 2026-08-25

- Update: Upgraded Next.js and its matching ESLint configuration to version 15.5.24.

## 2026-08-21

- Fix: Made the add-author close warning reliably appear before entered author information is discarded, with an option to continue editing.

## 2026-08-20

- Feature: Added tracked payment receipt emails for successful paid submissions, including payment details in administrator email history.
- Update: Included ordered author names, degrees, and organizations in parent and child submission confirmation summaries.
- Update: Allowed each author to be marked independently as presenting, supporting zero, one, or multiple presenting authors without reassignment guardrails.
- Fix: Kept conditionally displayed submission questions visible after saving when their controlling radio-button answer remains selected.

## 2026-08-19

- Fix: Kept review question numbering consecutive when heading-only fields divide sections, without displaying numbers on those headings.
- Fix: Prevented submission and payment checkout until the instance-scoped main author profile satisfies every required author field, with overview guidance for missing details.

## 2026-08-18

- Feature: Added a configurable tri-state "All" control for checkbox questions that selects and stores every configured option without adding a synthetic answer value.
- Feature: Added an Other option to Career Level author fields with required custom details and support for preserving unmatched MemberClicks values.
- Feature: Added configurable per-instance browser tab titles with a safe default when no title is configured.
- Update: Restyled Back navigation controls to use the configured primary color consistently.
- Fix: Kept Other response text boxes usable for legacy choices with numeric stored values by recognizing the Other label consistently in admin and submission forms.
- Fix: Prevented checkbox Other responses from clearing as applicants type while conditional-question visibility updates.
- Fix: Counted historical reviewer assignments as completed when a matching reviewer response record exists, reflecting the archive's submitted-review data contract.
- Fix: Corrected historical submission and review selection responses to display configured labels and support legacy selection storage.

## 2026-08-12

- Feature: Added question duplication actions so admins can copy existing question configuration instead of rebuilding similar questions manually (`7ef3c8d`).
- Update: Added conditional navigation for submission history so users are routed through history views only when the relevant historical context exists (`53ec487`).

## 2026-08-11

- Update: Moved abstract counts under the submission heading to keep status context closer to the submission title (`4294342`).
- Update: Moved abstract length summaries into the submission overview to make length feedback easier to find during review (`cd5a265`).
- Feature: Added live abstract length counters for real-time word and character count visibility while editing (`a33f285`).

## 2026-08-10

- Feature: Added an isolated past instances archive for browsing old event instances without mixing archive workflows into current submissions (`5316dd0`).
- Feature: Added configurable MemberClicks attribute mapping for user search so lookup results can be matched to the right profile fields (`e17fc5a`).
- Fix: Normalized MemberClicks JSON during instance copy to make copied instance configuration more consistent (`a355527`).
- Update: Styled back buttons and adjusted submission headings for clearer navigation and page hierarchy (`c8b7831`).
- Update: Applied a schema update supporting the latest data model changes (`256ec03`).

## 2026-08-05

- Feature: Added checkbox any/all display logic so conditional questions can depend on whether any or all selected checkbox values match (`a3558cc`).
- Feature: Added email delivery history and resend support for tracking sent messages and replaying failed or needed deliveries (`149622f`).
- Feature: Added MemberClicks search to the add-author dialog to help populate coauthor data from MemberClicks records (`842d49c`).

## 2026-08-03

- Feature: Added configurable instance time zones so submission windows, reminders, and event timing can follow each event instance's local time (`2783540`).
- Feature: Added email delivery tracking and supporting text branding to improve communications visibility and per-instance email presentation (`001bc02`).

## 2026-08-01

- Fix: Corrected reminder worker schema resolution so scheduled email reminders can run against the expected database schema (`4ff1319`).
- Feature: Implemented scheduled email reminders, including a worker process for polling and sending reminders (`0905114`).

## 2026-07-29

- Update: Upgraded Next.js to version 15.5.21 (`99a7e0f`).
- Feature: Implemented DEG-320 NeonPay submission payments for paid submission flows (`b06d039`).
- Feature: Added a test submission cleanup workflow so admins can remove test data without affecting real submissions (`5c729d2`).
- Update: Started Neon login directly from the landing page to shorten the authentication path (`4bc7657`).

## 2026-07-28

- Fix: Preserved local author edits during MemberClicks login so imported profile data does not overwrite user-entered author changes unexpectedly (`384de69`).
- Update: Split admin configuration into collapsible sections for a more manageable administration interface (`129d837`).
- Update: Matched the login artwork background to the page styling (`0b6d565`).
- Update: Switched login artwork to a white background for cleaner visual integration (`7cbfe9b`).
- Feature: Added configurable login page artwork so each instance can customize the login visual treatment (`a43a565`).

## 2026-07-27

- Feature: Added alignment controls to admin rich text fields (`767bb4e`).
- Feature: Added rich text login copy and optional meeting details to improve configurable landing page content (`74d82c4`).
- Feature: Added selectable author profile fields for submission types (`91954fa`).
- Feature: Enabled resending saved email templates (`44d8b22`).
- Update: Included friendly submission IDs in email output (`b0a041e`).
- Update: Added the instance name to outgoing emails for clearer recipient context (`018a16c`).
- Feature: Added conflict-of-interest review emails (`e723f5a`).
- Update: Renamed a decision import column to better match import expectations (`4806b59`).
- Feature: Added heading-only questions to review forms (`b52b046`).

## 2026-07-26

- Update: Simplified decision import inputs to reduce import friction (`69237bd`).
- Feature: Added scheduler speaker conflict overrides for event scheduling exceptions (`d1ee022`).
- Feature: Added reviewer assignment exports with submission details (`375cf04`).
- Feature: Implemented audited submission decisions for traceable decision changes (`16e2b0d`).
- Feature: Added decision annotations so admins can capture context around submission decisions (`41e273a`).
- Feature: Implemented DEG-310 submission guidance (`d65d6d1`).

## 2026-07-25

- Feature: Added email preview and validation workflows (`b409011`).
- Feature: Added configurable branding and option ordering (`1a3e4fa`).
- Feature: Added managed images to email rich text content (`4437c95`).
- Feature: Added table support to rich text fields (`555c710`).

## 2026-07-24

- Feature: Added a built-in editable submission title field (`49466a5`).

## 2026-07-23

- Feature: Added an optional review conflict workflow (`3064ab1`).

## 2026-07-21

- Feature: Added reviewer assignment filtering by submission type (`02d2b5e`).
- Feature: Added user search to the admin area (`ed2c25e`).
- Update: Removed the "all" slice from dashboard pie charts to keep chart data focused (`d6e9c41`).

## 2026-07-14

- Feature: Added support for legacy Neon API credentials (`5cb08d9`).
- Fix: Corrected Neon callback cookie delivery (`63e70f7`, `68829ac`).
- Fix: Hardened the Neon CRM login flow (`5f5d614`).
- Fix: Resolved MemberClicks instances from callback hosts (`a7b1d0a`).
- Fix: Corrected MemberClicks token exchange handling (`6f50b36`).
- Feature: Added Neon CRM SSO login (`98cbb15`).

## 2026-07-06

- Update: Sent emails from `instance.contact_info` so sender identity follows instance configuration (`91672ba`).

## 2026-07-02

- Feature: Hid dashboard submission types based on configured dates (`1959c72`).
- Fix: Allowed submissions to proceed when questions use display logic (`c1c4232`).
- Feature: Added a call-for-reviewers toggle (`3220fa0`).
- Feature: Added optional selection limits for checkbox fields (`c0669ee`).

## 2026-07-01

- Fix: Resolved guidelines links from S3 so linked documents load from stored assets (`5f6bf13`).

## 2026-06-29

- Fix: Increased reliability of instance copy by addressing transaction timeouts (`ba559b9`).

## 2026-06-23

- Fix: Used SSO client names when constructing MemberClicks URLs (`2d067e7`).
- Update: Changed the submission title label (`4ed3056`).

## 2026-06-16

- Security: Rendered sanitized login page HTML to protect configurable login content (`a3262ed`).
- Fix: Bypassed the optimizer for landing hero images where direct rendering is required (`abdf8c8`).
- Security: Fixed high-risk security findings (`a9ca8ad`).

## 2026-06-15

- Security: Fixed signed authentication sessions and added stronger admin action guards (`f97502e`).

## 2026-06-12

- Infrastructure: Removed the Coolify deploy workflow (`ef7717a`).

## 2026-06-10

- Update: Made email text formatting match other rich text inputs and removed unnecessary formatting types (`8eb09ab`).
- Fix: Applied rich text fixes (`c6fce90`).
- Update: Adjusted labels and values for testing (`4d588a7`).
- Feature: Allowed admins to submit abstracts (`7cbcf1b`).
- Feature: Made submission titles editable from the submission overview (`69771f1`).

## 2026-06-04

- Fix: Preserved reviewer roles during login (`f243e09`).
- Feature: Displayed rich text in question subheadings (`c477524`).
- Update: Replaced the single role column with multi-select user administration roles (`718b99a`).
- Fix: Cleaned up reports toolbar merge issues (`069170a`).
- Feature: Made the call-for-reviewers form assign reviewer access (`8bf13f0`).

## 2026-05-29

- Feature: Added a service-offline maintenance page (`be06e89`).

## 2026-05-21

- Feature: Added XLSX workbook exports for reports (`26f5ee4`).

## 2026-05-20

- Fix: Corrected mail API `cc` and `bcc` payload handling (`67dc31f`).

## 2026-05-01

- Feature: Added a reports-page delete button; deleted abstracts are marked inactive and hidden from app views (`866de98`).

## 2026-04-30

- Update: Showed submission content alongside review questions (`bbd5621`).
- Feature: Added reviewer PDF packet downloads (`4e90e5b`).

## 2026-04-29

- Feature: Added reviewer read-only controls (`eac95c0`).

## 2026-04-24

- Infrastructure: Added auto-deploy support for Coolify (`71f66a1`).

## 2026-04-16

- Fix: Corrected member intel activity payload parsing (`d34ea83`).
- Fix: Added a `neon_id` fallback for member intel lookup (`c5b6413`).
- Fix: Made guidelines URLs link directly to documents and only display when present (`d4f3f14`).

## 2026-04-13

- Feature: Synced admin roles from MemberClicks groups during login (`25277bc`).

## 2026-04-06

- Feature: Added initial API options (`e67ddef`).

## 2026-03-31

- Feature: Added room filtering across all calendars (`ccf3213`).

## 2026-03-23

- Update: Improved admin submission flows and author role handling (`bb60564`).
- Maintenance: Removed login and favicon debug logging (`a1d5074`).
- Feature: Added a max-authors setting to submission types (`63b7b0c`).
- Fix: Treated a zero author limit as unlimited (`13a2d34`).
- Fix: Redirected logout to the app landing page (`db579a3`).
- Fix: Corrected dynamic favicon routing for Next.js builds (`9a93c5a`).
- Fix: Applied favicon fixes (`a33af2e`).
- Feature: Added per-instance favicon metadata support (`fc78c20`).

## 2026-03-20

- Fix: Corrected login instance resolution (`3cdbc48`).
- Fix: Corrected active instance host resolution (`84ee517`).
- Feature: Resolved instances from configured host fields (`1a3d24a`).
- Feature: Resolved instances by submission URL host (`2a17262`).
- Feature: Added member-only submission type access controls (`af1ee5f`).

## 2026-03-18

- Update: Renamed the "submission questions" card to "submission info" (`40a8173`).

## 2026-03-13

- Feature: Added a meeting-day calendar and AV event access (`12e5310`).

## 2026-03-12

- Test: Added coverage for report and review utilities (`7ebee64`).

## 2026-03-10

- Feature: Added a searchable canonical organization combobox (`0ad86b6`).

## 2026-03-08

- Feature: Added Textract-based OCR suggestions for submission questions (`446cb7d`).
- Feature: Added an assignment algorithm preview workflow and related UI updates (`a8ff43f`).

## 2026-03-07

- Test: Mocked Prisma `findMany` calls in organization action tests (`e148d8e`).
- Feature: Added a submission payment flow and gateway settings (`3a6150d`).
- Feature: Added an instance copy workflow in general configuration (`058b751`).
- Feature: Added decisions and reviewer CSV import flows for admins (`5338845`).
- Feature: Included canonical organization data in preview and review author summaries (`44834e2`).

## 2026-03-06

- Fix: Removed an invalid server action directive from the organization resolution utility (`af6af19`).

## 2026-03-05

- Feature: Added an organization resolution workflow and admin queue (`679bee9`).
- Maintenance: Removed instance lookup debug logging (`3da6d93`).
- Update: Switched submission window datetimes to Luxon time-zone-aware handling (`f227bfe`).
- Test: Added more unit tests (`b23de20`).

## 2026-03-03

- Maintenance: Removed old logging (`cc29a9a`).
- Test: Added a test coverage alias (`d2e0ed6`).

## 2026-03-02

- Documentation: Added initial admin documentation (`0c4954e`).

## 2026-02-27

- Feature: Added JSON output for the program builder and changed friendly IDs to start at 1000 (`519d145`).

## 2026-02-26

- Feature: Added initial journal output (`0207273`).

## 2026-02-25

- Feature: Added an "included in journal" option (`8371345`).
- Feature: Added an "included in word/char count" option (`e37b1f3`).
- Feature: Added initial program and instance copy links (`fd66cea`).
- Feature: Added User Administration and Individual Email sections to admin (`7daef18`).

## 2026-02-24

- Test: Added unit tests and verified they passed at the time (`dd33997`).

## 2026-02-23

- Feature: Completed the speaker section pending entry-point wiring (`4811076`).
- Feature: Added city and country dropdown question fields (`6dc25a5`).
- Feature: Added question show/hide logic (`e9e79c1`).
- Feature: Added "Other" and heading-only options to question creation (`8f0022d`).
- Feature: Expanded speaker functionality (`80ab5c4`).

## 2026-02-17

- Feature: Added the initial presentation room (`7586635`).
- Update: Polished materials upload (`ae6db5e`).
- Feature: Added the initial materials upload section (`c85dbc5`).

## 2026-02-13

- Fix: Resolved linting errors (`eae7f44`).
- Feature: Added confirmation merge fields and questions (`6d60018`).
- Feature: Added presentation confirmation questions (`adfc24c`).
- Feature: Added call-for-reviewers sections (`3653c71`).
- Feature: Added event import category colors (`da06017`).

## 2026-02-12

- Feature: Added the initial event import workflow (`46b768a`).

## 2026-02-10

- Feature: Added manual event scheduling with a color picker (`b6978d0`).
- Update: Removed color from the acceptance types section (`5ca244c`).

## 2026-02-06

- Feature: Added the initial acceptance types section (`7891348`).
- Fix: Resolved TypeScript errors (`5138eb3`).

## 2026-02-04

- Feature: Added symposium functionality and a speaker wireframe (`8c8312a`).

## 2026-01-28

- Update: Removed page-based behavior that was too complex for the abstracts workflow (`8400112`).
- Feature: Added initial symposium setup (`9a91795`).
- Fix: Reinforced dynamic paragraph height (`3d4704e`).

## 2026-01-26

- Feature: Added rich text editing (`3b2fe25`).
- Maintenance: Updated `package.json` dependencies or scripts (`c224f9f`).

## 2025-12-05

- Update: Updated the Next.js version (`1c97a97`).

## 2025-11-04

- Feature: Added rich text editor components (`824cb9a`).

## 2025-11-01

- Fix: Resolved remaining TypeScript errors known at the time (`379f6df`).

## 2025-10-31

- Fix: Fixed TypeScript build errors (`89f94d6`).

## 2025-10-30

- Feature: Added a submission preview option (`3e4c81d`).
- Feature: Added coauthor functionality (`849dee1`).

## 2025-10-29

- Feature: Added general configuration and author options to submission types (`ee7ac03`).

## 2025-10-28

- Update: Updated the login page to show instance dates, location, and a create-account button placeholder (`30ca22e`).
- Fix: Fixed Prisma build errors (`2bf764c`).

## 2025-10-27

- Fix: Fixed Prisma dotenv handling (`9ff20e1`).
- Feature: Added `.env`, Prisma, and updated database calls (`c09e690`).
- Foundation: Created the initial app commit (`57e22e0`).
