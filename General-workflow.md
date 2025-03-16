**I. Foundation & Learning (All Team Members)**

1.  **Initial Setup:**
    *   Install necessary software (Node.js, npm/yarn, VS Code, Git).
    *   Set up accounts (GitHub, Azure, potentially MongoDB Atlas if not using local MongoDB).
    *   B (SM/FM) creates the initial project repository on GitHub and invites team members.
    *   B sets up the initial `devcontainer` configuration.
    *  Team set up Trello and Windows Team.

2.  **Shared Foundational Learning:**
    *   **Git & GitHub:** *Everyone* masters the basics of Git and GitHub (branching, pull requests, code reviews). This is non-negotiable.
    *   **HTML, CSS, JavaScript Basics:** *Everyone* learns the fundamentals of web development.
    *   **RESTful API Concepts:** *Everyone* understands the basic principles of REST APIs (resources, HTTP methods, status codes).
    *   **Trello & Communication:** Get comfortable using Trello for task management and Windows Teams for communication. Establish clear communication protocols.

**II. API Design (A & B, with input from C & D)**

1.  **Project Scope & Core Functionality:**
    *   A (PO/BD) defines the initial scope of the project (the Minimum Viable Product - MVP). What is the *core* problem you're solving? What are the *essential* features?
2.  **API Design (Swagger/OpenAPI):**
    *   A and B collaboratively design the initial API using Swagger/OpenAPI.  This defines the API contract:
        *   Endpoints (URLs)
        *   Request methods (GET, POST, PUT, DELETE)
        *   Request parameters and body schemas
        *   Response codes and body schemas
    *   Use Swagger UI to generate interactive API documentation.
    *   *Involve C and D in reviewing the API design* to help them understand how the frontend and backend will interact. This is a learning opportunity.

**III. Parallel Development (Iterative Sprints)**

*This is the core of your workflow. It's repeated for each sprint (e.g., 1-2 weeks).*

1.  **Sprint Planning (All):**
    *   A (PO) presents the user stories for the sprint.
    *   The team (A, B, C, D) breaks down user stories into smaller, manageable tasks.  These tasks should be *very* small, especially since C and D are new programmers.
    *   B (SM/FM) facilitates the sprint planning meeting and ensures tasks are assigned appropriately.
    *   Estimate tasks (e.g., using story points or hours – keep it simple).
    * Create task in Trello.

2.  **Backend Development (A & D, with B's guidance):**
    *   **TDD:** For each API endpoint:
        1.  D (with A's help) writes *failing* unit tests *before* writing any implementation code.
        2.  D (with A's help) writes the Node.js/Express/MongoDB code to make the tests *pass*.
        3.  Refactor the code, ensuring tests continue to pass.
    *   **Code Reviews:** B reviews *every* commit from D (and A, if A is contributing code).
    * **Pair Programming**

3.  **Frontend Development (C, with B's guidance):**
    *   **Mocking:** C uses the Swagger/OpenAPI specification to mock API responses (using `fetch-mock`, `axios-mock-adapter`, or JSON Server).
    *   **TDD:** For each UI component:
        1.  C (with B's help) writes *failing* unit tests *before* writing any React code.
        2.  C (with B's help) writes the React/Tailwind code to make the tests *pass*.
        3.  Refactor the code, ensuring tests continue to pass.
    *   **Code Reviews:** B reviews *every* commit from C.
       * **Pair Programming**

4.  **Daily Stand-ups (All):**
    *   Short (15-minute) daily meetings.
    *   Everyone answers: What did I do yesterday? What will I do today? Are there any blockers?
    *   B (SM/FM) facilitates and removes impediments.

5.  **Integration (Led by B):**
    *   Once a backend endpoint is ready (and passing its tests) *and* the corresponding frontend component is ready (and passing its tests):
        *   B helps C replace the mocked API calls with calls to the *real* backend API.
        *   B leads integration testing to ensure the frontend and backend work together correctly.

**IV. Testing (Throughout Development)**

*   **Unit Tests:** Written by developers (A, C, D) for their respective code (backend endpoints, frontend components).
*   **Integration Tests:** Primarily led by B, testing the interaction between frontend and backend.
*   **End-to-End (E2E) Tests:** (Optional for initial prototype, but good to introduce later) B can set these up, with eventual involvement from C and D.

**V. Deployment (Initially Manual, then Automated)**

1.  **Initial Deployments (Manual):**
    *   B sets up the initial deployment to Azure Cloud (e.g., using Azure App Service for the backend and frontend, and potentially MongoDB Atlas for the database).
    *   This can be done manually at first to understand the process.

2.  **Automated Deployment (CI/CD):**
    *   B sets up CI/CD using Azure DevOps Pipelines:
        *   Automated builds on code pushes to GitHub.
        *   Automated running of unit and integration tests.
        *   Automated deployment to a staging environment (and eventually to production).

**VI. Sprint Review & Retrospective (All)**

1.  **Sprint Review:**
    *   At the end of each sprint, the team demonstrates the completed work to A (PO).
    *   A provides feedback.

2.  **Sprint Retrospective:**
    *   The team discusses what went well, what could be improved, and how to adjust the process for the next sprint.
    *   This is a crucial part of continuous improvement.

**VII. Continuous Learning**
    *   Frontend (C): React Router, Context API, more complex components, more testing.
    *   Backend (A & D): Authentication (JWT), data validation, more advanced MongoDB, more testing.
    *   B: DevOps (devcontainer, Docker, CI/CD) *after* initial integration.

**Key Principles (Reinforce Constantly):**

*   **API-First:** The Swagger/OpenAPI specification is the "source of truth."
*   **TDD:** Tests *before* code.
*   **Git & Code Reviews:** *Every* code change goes through Git and is reviewed.
*   **Mentorship (B):** B is crucial for guiding and supporting C and D.
*   **Communication:** Constant and open communication is essential.
*   **Iterative Development:** Short sprints, small tasks, frequent feedback.
*   **Start Small, Build Incrementally:** Focus on core functionality first, then add features iteratively.
