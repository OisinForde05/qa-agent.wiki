# QA-Agent Development Log

> Retrospective log compiled on 18 November 2026 from commit history and development notes, with ChatGPT assistance. Weeks run Monday to Sunday. Commit dates indicate when changes were committed, rather than every day on which work occurred. Testing details reflect recorded checks. The current week is incomplete.

## Week 1: 14–20 September 2026

### Work completed

- Created the QA-Agent repository.
- Added the initial folders for the frontend, backend, AI service, demo application, documentation and Docker configuration.
- Added `.gitignore` rules and an example environment configuration.

### Verification and challenges

- Checked the repository status after setup and confirmed a clean working tree.

### AI assistance

- Used ChatGPT for guidance on the project structure, environment configuration and development workflow.

### Concepts covered

- Repository organisation.
- Environment variables.
- Keeping credentials and generated files out of source control.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 16 September | [5b961a3](https://github.com/OisinForde05/qa-agent/commit/5b961a3) | Initial commit |
| 16 September | [65f3765](https://github.com/OisinForde05/qa-agent/commit/65f3765) | Initialize QA-Agent project |

## Week 2: 21–27 September 2026

### Recorded progress

No commits appear for this week in the available history. This does not necessarily mean no work took place, but research, planning or meetings would need separate dated notes.

No testing or AI-use details have been assigned to this week.

## Week 3: 28 September–4 October 2026

### Work completed

- Initialised the React and TypeScript frontend.
- Initialised the Spring Boot backend.
- Added a frontend indicator showing the backend connection status.
- Created an initial Python AI service with a health endpoint.
- Added development references and a service startup guide.
- Converted the startup guide to Markdown.

### Verification and challenges

- Ran Maven clean verification successfully.
- Ran the frontend build and lint checks successfully.
- Investigated an early Spring application-configuration test failure.
- The reported disappearance of compiled files was investigated, but a definitive cause was not established in the development notes.

### AI assistance

- Used ChatGPT for setup instructions, code explanations and troubleshooting.
- Used Copilot to investigate the backend test failure.
- Ran commands locally and reviewed their output.

### Concepts covered

- Frontend and backend responsibilities.
- HTTP health checks.
- Java 21 configuration.
- Maven and npm.
- Reading build and test output.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 2 October | [809d4b3](https://github.com/OisinForde05/qa-agent/commit/809d4b3) | feat: initialize React frontend |
| 2 October | [fdb7afd](https://github.com/OisinForde05/qa-agent/commit/fdb7afd) | feat: initialize Spring Boot backend |
| 2 October | [7c339c5](https://github.com/OisinForde05/qa-agent/commit/7c339c5) | feat: display backend connection status |
| 3 October | [b5b85b0](https://github.com/OisinForde05/qa-agent/commit/b5b85b0) | docs: add development references |
| 3 October | [e68de6f](https://github.com/OisinForde05/qa-agent/commit/e68de6f) | feat: initialise AI service with health endpoint |
| 3 October | [24c8abd](https://github.com/OisinForde05/qa-agent/commit/24c8abd) | docs: add service startup guide |
| 4 October | [307b31a](https://github.com/OisinForde05/qa-agent/commit/307b31a) | docs: format service startup guide as Markdown |

## Week 4: 5–11 October 2026

### Work completed

- Connected the Java backend to the AI service health endpoint.
- Displayed the AI service connection status in the frontend.
- Tidied the backend source layout and removed duplicate build files.
- Added a requirement submission form and API.
- Added validation and improved error messages.
- Requirements were validated and previewed but were not saved at this stage.

### Verification and challenges

The Copilot review recorded in the development notes reported:

- Passing Maven verification and frontend build/lint checks.
- Successful submissions with valid requirement data.
- Rejection of missing, empty and whitespace-only fields.
- Rejection of malformed JSON.
- A browser check confirming a clear error when the backend was unavailable.

These are recorded results from that review, rather than a new independent test run.

### AI assistance

- Used ChatGPT to help develop and explain the requirement form and API.
- Used Copilot to review the implementation and investigate error handling.
- Reviewed the reported findings and the updated form code.

### Concepts covered

- Client-side and server-side validation.
- JSON requests and HTTP status codes.
- Controlled React inputs.
- Handling unavailable services.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 7 October | [d90b41c](https://github.com/OisinForde05/qa-agent/commit/d90b41c) | feat: connect backend to AI service health endpoint |
| 10 October | [b41d86d](https://github.com/OisinForde05/qa-agent/commit/b41d86d) | chore: tidy backend source layout and remove duplicate build files |
| 10 October | [e207efe](https://github.com/OisinForde05/qa-agent/commit/e207efe) | feat: display AI service connection status |
| 10 October | [d97cdaf](https://github.com/OisinForde05/qa-agent/commit/d97cdaf) | feat: add requirement submission form and API |
| 10 October | [5613805](https://github.com/OisinForde05/qa-agent/commit/5613805) | fix: report backend unavailability on requirement submission |
| 10 October | [5245ab8](https://github.com/OisinForde05/qa-agent/commit/5245ab8) | fix: improve requirement submission error messages |

## Week 5: 12–18 October 2026

### Work completed

- Simplified the application to a single Java backend.
- Removed the need for the separate Python AI service.
- Added PostgreSQL persistence for requirements.
- Added a frontend list of saved requirements.
- Changed requirement submission from a temporary preview to stored data.

### Verification and challenges

- Confirmed a PostgreSQL connection using the application database user.
- Investigated a failing application-context test caused by a missing requirements table.
- Checked the migration setup and subsequently obtained a successful build.

### AI assistance

- Used ChatGPT to discuss the simpler architecture.
- Used AI guidance to understand persistence and diagnose the migration failure.
- Ran database connection and build commands locally.

### Concepts covered

- Relational databases.
- Entities and repositories.
- Database migrations.
- Reducing architectural complexity to fit the project scope.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 14 October | [22d8794](https://github.com/OisinForde05/qa-agent/commit/22d8794) | refactor: simplify application to a single backend |
| 14 October | [6420e82](https://github.com/OisinForde05/qa-agent/commit/6420e82) | feat: persist requirements in PostgreSQL |
| 14 October | [88ac597](https://github.com/OisinForde05/qa-agent/commit/88ac597) | feat: display saved requirements |

## Week 6: 19–25 October 2026

### Work completed

- Integrated Gemini with the Java backend.
- Added draft test-case generation from saved requirements.
- Returned requirement issues alongside structured test cases.
- Generated cases contained preconditions, steps and expected results.

### Verification and challenges

- Tested the generation endpoint using PowerShell.
- A placeholder requirement produced clarification issues without invented test cases.
- A task-creation requirement produced four cases covering valid input, trimming spaces, empty input and whitespace-only input.
- Investigated a socket timeout and later obtained a successful generation response.
- These checks demonstrated example responses; they were not a complete evaluation of generation quality.

### AI assistance

- Used ChatGPT for integration guidance, response-validation explanations and troubleshooting.
- Used Gemini within the application to generate draft cases.
- Inspected the generated output against the submitted acceptance criteria.

### Concepts covered

- External API integration.
- Structured model output.
- Timeouts and error handling.
- Validating generated content.
- Human review of AI-generated tests.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 19 October | [a2108f4](https://github.com/OisinForde05/qa-agent/commit/a2108f4) | feat: generate draft test cases from saved requirements using Gemini |

## Week 7: 26 October–1 November 2026

### Work completed

- Added frontend controls for generating and displaying draft test cases.
- Added persistence for generated test cases.
- Added retrieval of saved results by requirement.
- Established the basis for saved generation history.

### Verification and challenges

- Encountered a backend restart failure, followed by confirmation that startup was successful.
- Later development notes confirm that generated drafts survived persistence checks, although an exact date for that confirmation was not recorded here.

### AI assistance

- Used ChatGPT for incremental implementation guidance.
- Used AI assistance to interpret backend startup output.
- Ran the application locally and reported the observed results.

### Concepts covered

- Asynchronous frontend requests.
- Saving generated results.
- Retrieving related database records.
- Persistent data versus temporary UI state.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 27 October | [e63e018](https://github.com/OisinForde05/qa-agent/commit/e63e018) | feat: generate and display draft test cases in the frontend |
| 30 October | [2b1d1d5](https://github.com/OisinForde05/qa-agent/commit/2b1d1d5) | feat: persist generated test cases and retrieve them by requirement |

## Week 8: 2–8 November 2026

### Work completed

- Added editing and review of saved test cases.
- Added draft, approved and rejected review statuses.
- Added Jira connection configuration and a ticket retrieval client.
- Improved the page header, requirement form and test-case readability.
- Corrected the cursor shown on disabled review buttons.

The Jira client provided groundwork for importing requirements. A complete Jira-to-requirement workflow was not established by these commits.

### Verification and challenges

- Investigated an application-context failure caused by a missing `RestClient.Builder` dependency.
- Corrected a constructor syntax issue and obtained a successful build.
- Confirmed that the saved review-status badge remained after refresh.
- Clarified that the temporary review confirmation message was expected to disappear after refresh.

### AI assistance

- Used ChatGPT for implementation guidance and interface changes.
- Discussed dependency injection and the difference between saved status and temporary feedback.
- Ran builds locally and manually checked the interface.

### Concepts covered

- Human approval of generated content.
- Persistent review states.
- Dependency injection.
- Clear interface feedback.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 3 November | [8204ae3](https://github.com/OisinForde05/qa-agent/commit/8204ae3) | feat: add editing and review of saved test cases |
| 6 November | [4818740](https://github.com/OisinForde05/qa-agent/commit/4818740) | chore: add Jira connection configuration |
| 6 November | [5d81682](https://github.com/OisinForde05/qa-agent/commit/5d81682) | feat: add Jira ticket retrieval client |
| 7 November | [4f4e8f4](https://github.com/OisinForde05/qa-agent/commit/4f4e8f4) | style: improve page header and requirement form layout |
| 7 November | [470cc1b](https://github.com/OisinForde05/qa-agent/commit/470cc1b) | style: improve requirement and test case readability |
| 7 November | [54b7bfc](https://github.com/OisinForde05/qa-agent/commit/54b7bfc) | fix: correct cursor for disabled test case buttons |

## Week 9: 9–15 November 2026

### Work completed

- Added expandable requirement cards.
- Created a Windows backend startup script.
- Automated Java 21 selection, environment configuration and credential prompts.
- Added Gemini model selection to the startup script.
- Added an endpoint for deleting individual saved test cases.
- Added frontend deletion controls and a confirmation prompt.
- Handled saved generations with no remaining test cases.

### Verification and challenges

- Obtained a successful backend build after adding test-case deletion.
- Confirmed that individual test-case deletion worked through the interface.
- Investigated a Gemini 503 error occurring around the same time.
- Identified temporary Gemini unavailability as a separate issue from deletion.
- Whole-requirement deletion was requested but was not yet implemented in this commit history.

### AI assistance

- Used ChatGPT to help draft startup and deletion code.
- Discussed PowerShell execution policies and Gemini error handling.
- Ran the code locally and investigated whether deletion affected generation.
- The lecturer recommended maintaining a weekly record of development progress and AI use.

### Concepts covered

- Startup automation.
- Related database records.
- Deletion confirmation and feedback.
- Distinguishing external service failures from application defects.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 9 November | [c2e3777](https://github.com/OisinForde05/qa-agent/commit/c2e3777) | feat: add expandable saved requirement cards |
| 10 November | [1507cc0](https://github.com/OisinForde05/qa-agent/commit/1507cc0) | chore: add backend startup script for Windows |
| 10 November | [8b4e020](https://github.com/OisinForde05/qa-agent/commit/8b4e020) | feat: add Gemini model selection to startup script |
| 11 November | [c60483e](https://github.com/OisinForde05/qa-agent/commit/c60483e) | feat: add endpoint to delete saved test cases |
| 12 November | [d49c8ed](https://github.com/OisinForde05/qa-agent/commit/d49c8ed) | feat: add delete action to saved test case cards |

### Requirement deletion backend — 15 November 2026

#### Implementation

- Added `DELETE /api/requirements/{id}`.
- Added a deletion service that removes saved generations before deleting their requirement.
- Used the existing entity relationships to remove associated test cases, requirement issues, steps and preconditions.
- Wrapped deletion in a transaction to avoid partially deleting the data if an operation fails.
- Added responses for successful deletion, missing requirements and database conflicts.
- Added automated tests covering related-data deletion, preservation of another requirement, requirements without generations and missing IDs.

#### AI assistance and review

- Used ChatGPT to draft the service, controller and tests.
- The implementation follows the existing repository and entity structure.
- Local compilation and test results still need to be checked before marking the change complete.

#### Verification

- Pending: run `.\mvnw.cmd clean verify`.
- Pending: record the actual result and any changes needed.

#### Concepts covered

- Transactions and rollback.
- Parent and child database relationships.
- Cascading deletion.
- HTTP DELETE responses.
- Checking that deletion does not affect unrelated records.

#### Next step

Add an × button to requirement cards, with confirmation and error handling.

#### Commit

[29eee46 — feat: add endpoint to delete requirements and related test data](https://github.com/OisinForde05/qa-agent/commit/29eee466c070b5f875fa583469d22cef5bb2711f)

## Next steps as of 15 November 2026

- Complete and verify the requirement deletion endpoint.
- Confirm that deletion removes related data and leaves other requirements untouched.
- Add an × button and confirmation to requirement cards.
- Remove the card only after the backend confirms deletion.
- Continue the Jira import workflow.
- Update this log weekly with progress, AI assistance, verification and commit links.

## Next steps as of 18 November 2026

- Complete and verify improved Gemini error messages and request timing logs.
- Investigate recurring Gemini timeouts and service-unavailable responses.
- Check that the frontend exits its loading state and allows another attempt after generation fails.
- Prepare a repeatable demonstration for the December review, including saved examples if Gemini is unavailable.
- Continue the Jira import workflow once generation error handling is reliable.
- Update this log weekly with progress, AI assistance, verification and commit links.

## Next steps as of 22 November 2026

- Rerun frontend tests, build and lint after the dependency update; npm audit now reports zero known vulnerabilities.
- Commit the seven generation failure-recovery tests and record the verification results.
- Continue Jira integration by mapping retrieved ticket data into a requirement preview.
- Add and verify the Jira preview endpoint before connecting it to the frontend.
- Continue monitoring live Gemini failures; simulated frontend tests do not establish provider reliability.
- Prepare a repeatable December demonstration, including clearly labelled saved examples if Gemini is unavailable.
- Update this log weekly with progress, AI assistance, verification and commit links.

Earlier weekly plans have not been reconstructed from later commits, because later implementation does not establish what was planned at the time.