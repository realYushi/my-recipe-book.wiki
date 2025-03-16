**Phase 1: Shared Foundation (Everyone)**

1.  **Development Environment Setup (All):**
    *   Node.js and npm (or yarn).
    *   VS Code (with extensions: GitLens, Prettier, ESLint, and language support).
    *   Basic command-line familiarity.

2.  **Git and GitHub (All - Highest Priority):**
    *   Core Git commands: `init`, `add`, `commit`, `push`, `pull`, `branch`, `checkout`, `merge`.
    *   GitHub Flow (or a simple branching strategy).
    *   Pull Requests and *mandatory* code reviews.
    *   Conflict resolution practice.
    *   `.gitignore`.

3.  **Basic HTML, CSS, and JavaScript (All):**
    *   **HTML:** Basic structure and common tags.
    *   **CSS:** Basic selectors, properties, values, and the box model.
    *   **JavaScript:**
        *   Variables (`let`, `const`, `var`).
        *   Data types.
        *   Operators.
        *   Control flow (if/else, loops).
        *   Functions.
        *   Scope.
        *   Very basic DOM manipulation (emphasize React will handle this mostly).

4.  **RESTful API Concepts (All):**
    *   What is an API?
    *   What is REST?
    *   Resources, HTTP methods (GET, POST, PUT, DELETE), HTTP status codes.
    *   Request and response bodies (JSON).

5.  **Swagger/OpenAPI (Introduction - All):**
    *   What is Swagger/OpenAPI and its purpose?
    *   How to read a basic Swagger/OpenAPI specification.
    *   Swagger UI.
    *   *A and B initially take the lead on learning this.*

6.  **Trello Setup and Communication:**
    * Set up Trello Board
    * Setting Communication Way

**Phase 2: Branching Out (Role-Specific Learning)**

*   **Frontend (C, with heavy support from B):**
    *   **React Fundamentals:** Components, JSX, props, state (`useState`), event handling.  Build *very simple* components.  *Extensive pair programming with B*.
    *   **Mocking the API:**  Use `fetch-mock` (or similar) to simulate API responses based on the Swagger/OpenAPI spec. *Crucial for parallel development.*
    *   **Learn Tailwind CSS:**

*   **Backend (A and D, with support from B):**
    *   **Node.js and Express Fundamentals:** Create a basic server, define routes, handle requests and responses, use basic middleware.  Start with *very simple* endpoints.
    *   **MongoDB and Mongoose (Introduction):** Connect to a database, define a simple schema/model, perform basic CRUD operations.
    * **API Design:**
    *   **Learn TDD:**

**Phase 3: Integration and Iteration**

1.  **Integration (Led by B):**
    *   Replace mocked API calls in the frontend with calls to the real backend API.
    *   Run integration tests (led by B).
    *  Focus on one set of features.

2.  **Continued Learning (Role-Specific):**
    *   **Frontend (C):** React Router, Context API, more complex components, more testing.
    *   **Backend (A & D):** Authentication (JWT), data validation, more advanced MongoDB, more testing.
    *   **B:** DevOps (devcontainer, Docker, CI/CD) *after* initial integration.

3.  **Iterative Development:**
    *   Short sprints.
    *   Small, well-defined tasks.
    *   Constant communication.
    *   Regular code reviews.

**Key Strategies (Throughout):**

*   **Extensive Pair Programming:** B with C and D, A with D.
*   **Mandatory Code Reviews:** Every commit reviewed by B (and A for backend).
*   **Frequent Check-ins:** B checks in with C and D regularly.
*   **Start Very Small:** Simplest possible features first.
*   **Focus on Fundamentals:** Master the basics.
*   **Ask Questions:** Encourage a culture of asking for help.
*   **Celebrate Small Wins:** Acknowledge progress.
* **TDD:**
* **Communication:**
