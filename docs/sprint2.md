# Sprint 2 — Refactor

- **Course:** COMP3613
- **Project:** Graduate Job Board System 
- **Team:** Digital Dream Team
- **Group Members:** Ayesha Sealey (816043899), Chernique Homer (816045448), D’mari Williams (816043902), Gabriella Forrester (816044301)

---

- **Repository:** `https://github.com/BossDNW/comp3613-job-board`
- **Sprint 2 Trello Board:** `https://trello.com/invite/b/6afa8cfe1b9a8a8ac800a57b/ATTI05a23ea152c3c3288007135868316918BAC830E1/digitaldreamteam-comp3613-project`


### 1. Planning (Sprint 2)

| Owner | Task Number & Title |
| :--- | :--- |
| Ayesha Sealey | #13 — Implement Application Lifecycle Unit Tests |
| Ayesha Sealey | #14 — Implement Authorization and Failure Tests |
| Ayesha Sealey | #15 — Generate Test and Coverage Evidence |
| Gabriella Forrester | #16 — Implement Application State Abstraction |
| Gabriella Forrester | #17 — Implement Concrete Application State Classes |
| Gabriella Forrester | #18 — Refactor Application to Use State Pattern |
| Chernique Homer | #19 — Implement Graduate Application Status Tracking |
| Chernique Homer | #20 — Add Application Status Feedback to UI |
| Chernique Homer | #21 — Prepare Sprint 2 Report and Evidence |
| D'mari Williams | #22 — Inspect Application Backend and Identify Integration Issues |
| D'mari Williams | #23 — Enforce Application Authentication and Role Authorization |
| D'mari Williams | #24 — Integrate State Pattern into Application Backend |


### 2. Review (Sprint 2)


| Owner | Task Number & Title | Status | Comments |
| :--- | :--- | :--- | :--- |
| Ayesha Sealey | #13 Implement Application Lifecycle Unit Tests | Completed | Application lifecycle unit tests implemented and verified. |
| Ayesha Sealey | #14 Implement Authorization and Failure Tests | Completed | Authorization and failure tests implemented and verified. |
| Ayesha Sealey | #15 Generate Test and Coverage Evidence | Completed | The latest full test run passed (`37 passed`). No coverage percentage/report is recorded in this repository; see the coverage note in Section 5. |
| Gabriella Forrester | #16 Implement application state abstraction | Completed | `ApplicationState.transition()` enforces each state's allowed actions. The full suite passed, including tests for rejected non-lifecycle actions and invalid transitions. |
| Gabriella Forrester | #17 Implement concrete application state classes | Completed | Concrete state behavior and terminal-state handling are covered by the passing transition and terminal-state tests in `test_application_authorization.py`. |
| Gabriella Forrester | #18 Refactor Application to use State Pattern | Completed | `Application.transition()` delegates to the state selected by `get_state()`. Passing tests verify a valid transition sequence persists and invalid or unauthorized transitions are rejected. |
| Chernique Homer | #19 Implement Graduate Application Status Tracking | Completed | Graduate tracking implemented in `app.html`, `app.css`, `app.js`, and `applications.py`. |
| Chernique Homer | #20 Add Application Status Feedback to UI | Completed | Added status feedback plus loading, empty, and error states to the UI. |
| Chernique Homer | #21 Prepare Sprint 2 Report and Evidence | Completed | Sprint 2 report and supporting evidence prepared. |
| D'mari Williams | #22 Inspect Application Backend and Identify Integration Issues | Completed | Inspected application backend and identified integration points. |
| D'mari Williams | #23 Enforce Application Authentication and Role Authorization | Completed | Enforced authentication and role/ownership authorization checks. |
| D'mari Williams | #24 Integrate State Pattern into Application Backend | Completed | Integrated State Pattern lifecycle transitions into the backend. |
---

## 3. Pattern Evidence

The special feature for the Graduate Job Board scenario is **application lifecycle and status transitions**. Sprint 1 selected the **State Design Pattern** so permitted behavior depends on an application's current state and invalid transitions are rejected rather than handled by scattered conditional logic.

| Component / Evidence | File or Link | What to Verify / Explain |
| :--- | :--- | :--- |
| **Application model** | [application.py](../app/models/application.py) | `Application.state` stores the canonical status string (initially `submitted`). `Application.transition(action)` obtains the matching state behavior using `get_state`, then delegates the action to it. Convenience methods such as `review()` and `shortlist()` use the same transition path. |
| **State abstraction** | [application_state.py](../app/models/application_state.py) | `ApplicationState` defines `allowed_actions` and the shared `transition()` algorithm. It rejects actions not allowed by the current state, calls an allowed state method, and reports success only if the status changed. |
| **Concrete states** | [states.py](../app/models/states.py) | The active mapping permits `submitted → reviewed → shortlisted → rejected or hired`. `hired`, `rejected`, and `withdrawn` have no permitted outgoing actions. `InterviewState` and `OfferedState` are declared but are not registered in `STATE_CLASSES`, so they are not active transitions in the current implementation. |
| **Transition service** | [applications.py](../app/services/applications.py) | `transition_application()` loads the application, derives the actor's role from the role tables, requires an employer who owns the listing, validates the action, delegates to `Application.transition()`, and commits only a successful transition. |
| **API integration** | [board.py](../app/routers/board.py) | The authenticated transition route derives the actor from `current_user`, rejects non-employers, then calls the service. The service independently verifies that the employer owns the application's listing. |
| **Class diagram** | [class_diagram.puml](./sprint1/member2/diagrams/class_diagram.puml), [PNG](./sprint1/member2/diagrams/class_diagram.png), [SVG](./sprint1/member2/diagrams/class_diagram.svg) | The Sprint 1 class diagram was not changed in Sprint 2. It remains a conceptual State Pattern diagram. |

- **Pattern Implementation Note:** `Application` is the context object and its persisted `state` string is the canonical lifecycle value. For each requested action, `get_state()` maps that value to a concrete state behavior; the concrete state restricts which action may run. A valid action changes the status, after which the service commits it. An unsupported action returns a transition error without committing a change. The authenticated route and service check that only the employer who owns the listing may request a transition.


---

## 4. Testing and Evidence

### Automated Tests
- **Test Command:** `python -m pytest tests -q`
- **Latest full-suite result:** `37 passed`. This is the suite-wide result, not 37 tests specific to the tracking UI.
- **Lifecycle and authorization run:** `python -m pytest tests\test_application_authorization.py -q` — `25 passed`.
- **Other unit, integration, and scenario tests:** `python -m pytest tests\test_unit.py tests\test_integration.py tests\test_scenario.py -q` — `12 passed`.
- **Frontend syntax check:** `node --check app\static\js\app.js` — passed.
- **Special-Feature Tests:** `tests/test_application_authorization.py::test_employer_can_complete_valid_transition_and_persist` verifies a valid transition sequence is persisted. `test_state_transition_rejects_non_lifecycle_actions`, `test_legacy_lifecycle_paths_are_inactive`, and `test_terminal_application_cannot_be_reopened` cover rejected actions and terminal states.
- **Failure and Authorization Tests:** `tests/test_application_authorization.py` includes `test_application_requests_require_authentication`, `test_application_endpoint_returns_validation_and_conflict_statuses`, `test_employer_ownership_and_invalid_transition`, `test_graduate_cannot_execute_employer_transition_via_http`, `test_admin_cannot_execute_application_transition`, and `test_employer_cannot_transition_another_employers_application`.
- **Graduate tracking tests:** `test_scenario.py::test_my_applications_filters_by_graduate_and_includes_listing` verifies the service returns only the requested graduate's application and includes listing details. `test_application_authorization.py::test_graduate_cannot_access_another_graduates_applications` verifies API scoping to the authenticated graduate.
- **Application creation tests:** `test_application_authorization.py::test_graduate_starts_application_at_submitted`, `test_graduate_other_programme_cannot_apply`, and `test_external_listing_cannot_create_application` cover the initial status and key creation restrictions.
- **Execution note:** The 12-test subset passed and exited with code 0, but Python printed a Windows `PermissionError` while cleaning up the temporary SQLite test database after the tests completed.

### Tasks 19 and 20 — Tracking and Status Feedback

The test result above is suite-wide. It includes a test for graduate application scoping and listing details; it does not represent 37 UI-specific tests. The screenshot below manually demonstrates the graduate view, its `Reviewed` status, and the matching status feedback.

![Graduate application tracking showing the Reviewed status and feedback](./sprint2/graduate-application-tracking.png)


---

## 5. Retrospective

### Retrospective
Responsibilities were divided by workstream: Gabriella began the State Pattern model work; D'mari owns backend integration and authorization; Ayesha owns lifecycle, authorization, and failure testing; and Chernique owns graduate tracking and sprint documentation. The existing authenticated applications API was reused for tracking instead of duplicating identity checks in the browser. The dashboard was verified locally displaying a listing, its company, the current status, and matching feedback. The latest full project test suite passed with 37 tests, including checks that a graduate receives only their own application results.
The class diagram remains unchanged and should be checked against the implementation. On the graduate side, statuses refresh when the page is opened or reloaded, not automatically while it stays open. Local verification also involved resolving a port-5000 conflict and distinguishing test-created application data from a real submission.

For Sprint 3 , the team will finalize any remaining lifecycle and UI integration fixes, freeze our final commit SHA, deploy a reachable live demo on Render, record our unlisted YouTube presentation demonstrating the State Pattern special feature across all team members, prepare for our individual technical exit interviews and compile the final consolidated PDF report.

---

