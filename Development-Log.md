# QA-Agent Development Log

**Oisin Forde** · Updated 26 December 2026 · [48 commits on `main`](https://github.com/OisinForde05/qa-agent/commits/main/)

QA-Agent now lets a user enter a requirement manually or import a Jira ticket, review the details and save them in PostgreSQL. Gemini generates draft test cases that the user can edit, approve or reject. The latest change separates clearly labelled acceptance criteria from the rest of a Jira description.

[September](#week-1) · [October](#week-3) · [November](#week-8) · [December](#week-13) · [Latest week](#week-15) · [Next steps](#next-steps)

This retrospective log follows Monday-to-Sunday weeks. Commit dates show when changes entered Git. Verification notes draw on development records and local test reports. Week 15 covers work through Saturday, 26 December.

## Week 1

**14–20 September 2026 · Repository setup**

### Work completed

I created the QA-Agent repository and set up folders for the frontend, backend, AI service, demo application, documentation and Docker configuration. I also added an example environment file and rules for keeping credentials and generated files out of Git.

### Verification and challenges

I checked the repository after setup and confirmed the working tree was clean.

### AI assistance

ChatGPT helped me plan the folder structure and environment configuration.

**Concepts covered**  
Git, project structure and environment variables.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 16 September | [`5b961a3`](https://github.com/OisinForde05/qa-agent/commit/5b961a34d68ea50b2172bbd3c88751b7932f78f5) | Initial commit |
| 16 September | [`65f3765`](https://github.com/OisinForde05/qa-agent/commit/65f3765f4d78d49169bada5cecabfd74d1cf4f85) | Initialize QA-Agent project |

## Week 2

**21–27 September 2026 · No recorded commits**

There were no commits on `main` this week. I have no dated notes for testing or AI use during this period.

## Week 3

**28 September–4 October 2026 · First working services**

### Work completed

I set up the React and TypeScript frontend and the Spring Boot backend. The frontend could display the backend’s connection status. I also created a Python AI service with a health endpoint and documented how to start each service.

### Verification and challenges

An early Spring Boot test could not find the application configuration. Maven verification later passed with Java 21, as did the frontend build and lint checks. I could not confirm what caused the compiled files to disappear during the earlier build.

### AI assistance

ChatGPT helped explain the setup. I used Copilot to investigate the failing test and checked the command output locally.

**Concepts covered**  
HTTP health checks, Java 21, Maven and npm.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 2 October | [`809d4b3`](https://github.com/OisinForde05/qa-agent/commit/809d4b3a9db4ec50fdf6db6d7561c8fdbf3defc3) | feat: initialize React frontend |
| 2 October | [`fdb7afd`](https://github.com/OisinForde05/qa-agent/commit/fdb7afd987b0e35204a34c58c2c0994ba7c64ac6) | feat: initialize Spring Boot backend |
| 2 October | [`7c339c5`](https://github.com/OisinForde05/qa-agent/commit/7c339c5974558edd0e9e7d348755e1d2c9be7293) | feat: display backend connection status |
| 3 October | [`b5b85b0`](https://github.com/OisinForde05/qa-agent/commit/b5b85b0cde89fb8400539bdcb99df53cb9a59dce) | docs: add development references |
| 3 October | [`e68de6f`](https://github.com/OisinForde05/qa-agent/commit/e68de6f657be573335fed052723c63de0bd00d2f) | feat: initialise AI service with health endpoint |
| 3 October | [`24c8abd`](https://github.com/OisinForde05/qa-agent/commit/24c8abdb88a4c73b2e8daef9c0128f34dad7c501) | docs: add service startup guide |
| 4 October | [`307b31a`](https://github.com/OisinForde05/qa-agent/commit/307b31a984354d1bfaa8bd752018ad2284947b22) | docs: format service startup guide as Markdown |

## Week 4

**5–11 October 2026 · Requirement submission**

### Work completed

I connected Spring Boot to the Python health endpoint and displayed its status in React. I then added a form and API to validate and preview a requirement. At this stage, refreshing the page lost the preview.

### Verification and challenges

The Copilot review reported that valid submissions worked and that the API rejected missing fields, blank values and malformed JSON. A browser check also showed a clear message when the backend was unavailable.

### AI assistance

ChatGPT helped with the form and API. I reviewed Copilot’s findings and the updated error handling.

**Concepts covered**  
Controlled inputs, server-side validation and HTTP responses.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 7 October | [`d90b41c`](https://github.com/OisinForde05/qa-agent/commit/d90b41c365eb8c7989019dfbeca53fc6f9cccfa2) | feat: connect backend to AI service health endpoint |
| 10 October | [`b41d86d`](https://github.com/OisinForde05/qa-agent/commit/b41d86d9f70885224484a5be25c9dc7ac58c0ed9) | chore: tidy backend source layout and remove duplicate build files |
| 10 October | [`e207efe`](https://github.com/OisinForde05/qa-agent/commit/e207efee2c299c8dcf1a9c3c129ef41b623b481e) | feat: display AI service connection status |
| 10 October | [`d97cdaf`](https://github.com/OisinForde05/qa-agent/commit/d97cdaf82e6d901868b73a59d8f9cb78c427cef8) | feat: add requirement submission form and API |
| 10 October | [`5613805`](https://github.com/OisinForde05/qa-agent/commit/5613805b0082c42caf3fb83c45311b89bdfb593f) | fix: report backend unavailability on requirement submission |
| 10 October | [`5245ab8`](https://github.com/OisinForde05/qa-agent/commit/5245ab8dfbdf3daf84ef3db8b60b9dabb35b03e2) | fix: improve requirement submission error messages |

## Week 5

**12–18 October 2026 · Saving requirements in PostgreSQL**

### Work completed

I simplified the application to use one Spring Boot backend. I added PostgreSQL storage and displayed saved requirements in the frontend so users could return to them later.

### Verification and challenges

I confirmed the application could connect to PostgreSQL. A missing requirements table caused the application-context test to fail. I checked the database migrations and obtained a successful build.

### AI assistance

I used ChatGPT to compare the architecture options and investigate the migration failure.

**Concepts covered**  
Database migrations, entities and repositories.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 14 October | [`22d8794`](https://github.com/OisinForde05/qa-agent/commit/22d879476752d1ecf1e5dfe9eccdd714e0885507) | refactor: simplify application to a single backend |
| 14 October | [`6420e82`](https://github.com/OisinForde05/qa-agent/commit/6420e827bf9c3d31e4c22cd22f9de8757e626e3f) | feat: persist requirements in PostgreSQL |
| 14 October | [`88ac597`](https://github.com/OisinForde05/qa-agent/commit/88ac597d96b425229642fa20ba5fb4347a42688b) | feat: display saved requirements |

## Week 6

**19–25 October 2026 · Generating draft test cases**

### Work completed

I connected Spring Boot to Gemini. A saved requirement could now produce draft test cases with preconditions, steps and expected results. The response could also flag unclear requirements.

### Verification and challenges

I tested the endpoint in PowerShell. A vague placeholder prompted clarification and produced no cases. A task-creation example produced four cases covering valid input, trimming spaces, empty input and whitespace-only input. I also investigated a socket timeout and later received a successful response.

### AI assistance

ChatGPT helped explain the integration and response validation. I compared Gemini’s drafts with the submitted acceptance criteria.

**Concepts covered**  
Structured model output, timeouts and human review.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 19 October | [`a2108f4`](https://github.com/OisinForde05/qa-agent/commit/a2108f4001b0c2ba2c4e2e07da1e57fcdc1b2f0f) | feat: generate draft test cases from saved requirements using Gemini |

## Week 7

**26 October–1 November 2026 · Saving and retrieving test cases**

### Work completed

I added a Generate action to the frontend, displayed draft cases and saved the results against their requirement. Users could reopen an earlier generation without making another Gemini request.

### Verification and challenges

After a failed restart, I confirmed the backend started successfully. Later checks confirmed that saved drafts could be retrieved.

### AI assistance

I used ChatGPT to work through the changes and interpret the startup output.

**Concepts covered**  
Asynchronous requests, related records and temporary interface state.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 27 October | [`e63e018`](https://github.com/OisinForde05/qa-agent/commit/e63e01873d5be83aa54b79f468415472197cce12) | feat: generate and display draft test cases in the frontend |
| 30 October | [`2b1d1d5`](https://github.com/OisinForde05/qa-agent/commit/2b1d1d533f12b47aa63cfe5c618c8c60155daa11) | feat: persist generated test cases and retrieve them by requirement |

## Week 8

**2–8 November 2026 · Reviewing test cases and connecting Jira**

### Work completed

I added editing, approval and rejection for saved test cases. I also configured the Jira connection, built a client to retrieve tickets and improved the readability of the form and test cards.

### Verification and challenges

I resolved a startup issue involving `RestClient.Builder` and corrected a constructor error. I checked that the review status stayed visible after refresh while the temporary confirmation message disappeared.

### AI assistance

ChatGPT helped with the interface changes and explained dependency injection and saved review states.

**Concepts covered**  
Review status, dependency injection and user feedback.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 3 November | [`8204ae3`](https://github.com/OisinForde05/qa-agent/commit/8204ae393bac75651cd5c27bfd58bf8c4ae05da8) | feat: add editing and review of saved test cases |
| 6 November | [`4818740`](https://github.com/OisinForde05/qa-agent/commit/4818740c64ea63429630fae0da2f0bec3fffa3bb) | chore: add Jira connection configuration |
| 6 November | [`5d81682`](https://github.com/OisinForde05/qa-agent/commit/5d816822329628970e009383c9e678c9ad8ad3f9) | feat: add Jira ticket retrieval client |
| 7 November | [`4f4e8f4`](https://github.com/OisinForde05/qa-agent/commit/4f4e8f43808d30715b551ceb59095f55b4dc9023) | style: improve page header and requirement form layout |
| 7 November | [`470cc1b`](https://github.com/OisinForde05/qa-agent/commit/470cc1b8d7fdab2f4fe54a1180f773323976a2de) | style: improve requirement and test case readability |
| 7 November | [`54b7bfc`](https://github.com/OisinForde05/qa-agent/commit/54b7bfcbae493ad9d15cad2218a2814a8e9c8ef5) | fix: correct cursor for disabled test case buttons |

## Week 9

**9–15 November 2026 · Startup and deletion controls**

### Work completed

I made saved requirements expandable and added a Windows startup script that selects Java 21, prompts for credentials and offers a choice of Gemini model. I added confirmation before deleting individual test cases. On 15 November I added `DELETE /api/requirements/{id}` to remove a requirement and its related test data in one transaction.

### Verification and challenges

I confirmed individual test-case deletion through the interface and investigated a separate Gemini 503 response. The requirement deletion tests cover related records, unrelated data, requirements with no generations and missing IDs. All three passed in the 26 December backend report.

### AI assistance

ChatGPT helped draft the script, deletion service, controller and tests. I checked the interface and investigated whether the Gemini error was related to deletion.

**Concepts covered**  
Transactions, rollback, related records and HTTP error handling.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 9 November | [`c2e3777`](https://github.com/OisinForde05/qa-agent/commit/c2e3777223025bba9791ab23f60511d681f2a7ad) | feat: add expandable saved requirement cards |
| 10 November | [`1507cc0`](https://github.com/OisinForde05/qa-agent/commit/1507cc07ba7d5eaee14a53d5dcf6e6904d620205) | chore: add backend startup script for Windows |
| 10 November | [`8b4e020`](https://github.com/OisinForde05/qa-agent/commit/8b4e0200db22bbaf59ec71f24c7e8e4226b3e406) | feat: add Gemini model selection to startup script |
| 11 November | [`c60483e`](https://github.com/OisinForde05/qa-agent/commit/c60483e5f6668e97aee63f8d6d9dd7e10a1e4d56) | feat: add endpoint to delete saved test cases |
| 12 November | [`d49c8ed`](https://github.com/OisinForde05/qa-agent/commit/d49c8ed27acc55300ec0b9e3986f03cc0bbf36e9) | feat: add delete action to saved test case cards |
| 15 November | [`29eee46`](https://github.com/OisinForde05/qa-agent/commit/29eee466c070b5f875fa583469d22cef5bb2711f) | feat: add endpoint to delete requirements and related test data |

## Week 10

**16–22 November 2026 · Recovering from failed requests**

### Work completed

I added a delete button to each requirement card. The user must confirm deletion, and the card is removed only after the backend returns HTTP 204. I also added Gemini request timings and separate messages for timeouts, quota limits, authentication errors and service outages.

### Verification and challenges

I ran seven frontend tests covering 503 and 504 responses, a non-JSON error, a network failure, retrying, duplicate clicks and a three-minute timeout. All seven passed. The frontend build and lint checks also passed. The tests simulated failures, so they could check recovery without depending on Gemini’s availability.

### AI assistance

ChatGPT drafted the Vitest and React Testing Library setup and recovery tests. I installed the dependencies, added the files and ran the checks locally.

**Concepts covered**  
Mocked requests, retry behaviour, preserving saved results and preventing duplicate submissions.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 17 November | [`110045d`](https://github.com/OisinForde05/qa-agent/commit/110045d25a844c122f4a6e92737483d6fa4eb0f8) | feat: add delete button to requirement cards |
| 18 November | [`d03fa42`](https://github.com/OisinForde05/qa-agent/commit/d03fa423af516647c891d740b1c3faca3a9fbd7e) | fix: improve Gemini failure reporting and request timing |
| 22 November | [`79f01ce`](https://github.com/OisinForde05/qa-agent/commit/79f01ce844b7b340fccf6ce87789325de50ba08d) | test: verify test generation failure recovery |

## Week 11

**23–29 November 2026 · Keeping the form usable during slow requests**

### Work completed

I kept saved requirement cards visible while the list refreshed. I added 30-second timeouts to requirement submission, test-case saves and review requests. I also updated the startup guide for the current application.

### Verification and challenges

A timeout can occur after the server saves a change. The submission message now asks users to check the saved list before trying again, reducing the risk of a duplicate requirement.

### AI assistance

ChatGPT helped draft the timeout handling and startup guide changes, including how to preserve edits while a request is pending.

**Concepts covered**  
Request cancellation, uncertain save outcomes and preserving form state.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 24 November | [`d879ce2`](https://github.com/OisinForde05/qa-agent/commit/d879ce2309e2ead6ddf16b72073f4c4109d6b0d5) | fix: preserve requirement cards during list refresh |
| 25 November | [`8724f99`](https://github.com/OisinForde05/qa-agent/commit/8724f9963c514c5179d418f903ff195666c8e086) | fix: add timeouts to test case save and review requests |
| 27 November | [`dc72d57`](https://github.com/OisinForde05/qa-agent/commit/dc72d571a178c6d1c958685ff2005916baf720fc) | fix: add timeout handling to requirement submission |
| 29 November | [`2a18723`](https://github.com/OisinForde05/qa-agent/commit/2a187231d1b87db7af7c05710efca5deecfb9a50) | docs: update service startup guide for current application |

## Week 12

**30 November–6 December 2026 · Converting Jira tickets into previews**

### Work completed

I built a mapper that converts a Jira ticket into a preview containing the ticket key, title, description and acceptance criteria field. It handles plain text and Jira’s structured document format, including paragraphs, line breaks and lists.

### Verification and challenges

I added six tests for text formatting, lists, plain text, absent descriptions, missing required fields and unsupported content. The mapper reports unsupported content so users can check the original ticket. All six tests passed in the 26 December report.

### AI assistance

ChatGPT helped draft the preview record and mapper and explain how to handle structured Jira descriptions.

**Concepts covered**  
JSON parsing, Atlassian Document Format and input validation.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 30 November | [`5268a5a`](https://github.com/OisinForde05/qa-agent/commit/5268a5ad27ff237dfdb1b0f225844b525980b991) | feat: map Jira tickets into requirement previews |

## Week 13

**7–13 December 2026 · Importing a Jira preview into the form**

### Work completed

I added `GET /api/jira/requirements/preview?ticketKey=…` and a ticket lookup form. I moved the preview into the requirement form so users could copy the title, description and acceptance criteria into editable fields. The title field receives focus after import.

### Verification and challenges

Importing a preview could overwrite an unfinished requirement. The form now asks before replacing existing text. Users can review the imported fields before saving to PostgreSQL.

### AI assistance

ChatGPT helped draft the Jira preview form. The draft was checked with simulated Jira responses. A live Jira import still needs a separate end-to-end check.

**Concepts covered**  
API integration, React callbacks, focus management and protecting unsaved edits.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 8 December | [`9ef5d95`](https://github.com/OisinForde05/qa-agent/commit/9ef5d958ca0a25f08482b7180b6a4967f312fb03) | feat: add Jira requirement preview endpoint |
| 9 December | [`93b8efc`](https://github.com/OisinForde05/qa-agent/commit/93b8efc0572c294f9056101cf06ff7f7b6da8fac) | feat: add Jira ticket preview form |
| 12 December | [`90efbda`](https://github.com/OisinForde05/qa-agent/commit/90efbdade94c3a41a26ba8f08b1a0e14370715c0) | refactor: move Jira preview into requirement form |
| 13 December | [`90c7e22`](https://github.com/OisinForde05/qa-agent/commit/90c7e22f3b9a1ecf2ca7657295d188151f1e2d2e) | feat: populate requirement fields from Jira preview |
| 13 December | [`21c5e1e`](https://github.com/OisinForde05/qa-agent/commit/21c5e1ed9b51e30de100eb414a28770385e7614c) | feat: focus requirement form after Jira import |

## Week 14

**14–20 December 2026 · Restoring unfinished work**

### Work completed

I added a shared `useStoredInput` hook for the Jira ticket key, requirement title, description and acceptance criteria. These fields use browser `localStorage` so the user can resume a draft after refreshing the page.

### Verification and challenges

Clearing a field removes its stored value. A successful requirement submission clears the three requirement fields. If browser storage is unavailable, the form still accepts input for the current session.

### AI assistance

I used ChatGPT to clarify how the browser stores unfinished inputs and how this differs from cookies.

**Concepts covered**  
React hooks, browser storage and the difference between a local draft and a saved database record.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 15 December | [`4b2cb85`](https://github.com/OisinForde05/qa-agent/commit/4b2cb85597e39be679c387f0d833433e692ce9a5) | feat: preserve unfinished requirement and Jira inputs |

## Week 15

**21–27 December 2026 · Extracting acceptance criteria from Jira**

### Work completed

I updated the Jira mapper to place acceptance criteria in their own field when a description contains introductory text, one **Acceptance Criteria** heading and a bulleted or numbered list. If the structure is unclear, the preview keeps the full description and leaves the criteria field empty.

### Verification and challenges

The 26 December Maven reports show 21 passing backend tests before this commit. After the change, all six existing mapper test methods and eight additional local checks passed. The extra checks covered two valid list formats and six cases where the original description should stay intact. These eight checks are separate from the committed test suite.

### AI assistance

I used ChatGPT to review the mapping logic. Codex ran the isolated mapper checks and helped compile this retrospective log from Git history and development notes.

**Concepts covered**  
Regular expressions, recognising structured lists and preserving ambiguous input.

### Commits

| Date | Commit | Change |
| --- | --- | --- |
| 26 December | [`9d03497`](https://github.com/OisinForde05/qa-agent/commit/9d0349772abe2a56360becb36e9454a16c1ddbe2) | feat: extract acceptance criteria from Jira descriptions |

## Next steps

- Add the eight local acceptance criteria checks to the mapper test suite and rerun the full backend verification.
- Check the complete workflow with two live Jira tickets, one with a labelled list and one with an unstructured description. Confirm that the preview preserves the original text when the criteria are unclear.
- Save the imported requirements, generate draft test cases and compare each expected result with its acceptance criterion. Record any missing criteria or unsupported assumptions.
