**Project Technology Stack and Practices**


**1. Core Stack (MERN):**

*   **Frontend:**
    *   **React:** JavaScript library for building user interfaces.
    *   **HTML, CSS:**  Fundamentals of web page structure and styling.
    *   **JavaScript (TypeScript):**  Programming language for both frontend and backend (strongly recommend using TypeScript for improved code quality and maintainability).
    *   **Tailwind CSS:** Utility-first CSS framework for rapid UI development.

*   **Backend:**
    *   **JavaScript (TypeScript):** Programming language.
    *   **NodeJS:** JavaScript runtime environment for server-side development.
    *   **Express:**  Web application framework for Node.js (routing, middleware).

*   **Database:**
    *   **MongoDB:** NoSQL document database.
    *   **(Implicit: Mongoose):** Object Data Modeling (ODM) library for MongoDB and Node.js (highly recommended for easier interaction with MongoDB).

**2. Development Environment and Practices:**

*   **DevOps:**
    *   **devcontainer:**  Defines a consistent development environment using Docker (eliminates "works on my machine" issues).
    *   **Docker:**  Containerization technology for packaging and running applications consistently across different environments.

*   **Deployment:**
    *   **CI/CD:** Continuous Integration and Continuous Deployment (automates building, testing, and deploying code).
    *   **Azure Cloud:** Cloud platform for hosting the application.
    *   **(Implicit: Azure DevOps Pipelines):** Service within Azure for implementing CI/CD pipelines.

*   **Testing:**
    *    **TDD (Test-Driven Development):** Writing tests *before* writing code (a core development practice).
    *    **(Implicit - Frontend Testing Libraries):** Jest, React Testing Library.
    *    **(Implicit - Backend Testing Libraries):** Jest, Mocha, or Chai.

**3. Design and Collaboration:**

*   **Design:**
    *   **Figma:** Collaborative interface design tool.

*   **Communication:**
    *   **Windows Teams:**  Platform for team communication, chat, and meetings.
    *   **Trello:** Project management tool for task tracking (using Kanban or Scrum).

*   **Version Control:**
    *   **Git:** Distributed version control system.
    *   **GitHub:** Web-based platform for hosting Git repositories and collaborating on code.

**4. Documentation:**

*   **REST API:**
    *   **Swagger:**  Tools for designing, building, documenting, and consuming RESTful APIs.
    *   **OpenAPI:** Specification for describing REST APIs (used by Swagger).
*   **(Implicit- Code Documentation):**
	*   JSDoc (for JavaScript).
	*   TSDoc (for TypeScript).

**Summary**

| Category               | Technology/Tool/Practice         | Description                                                                                                   |
| ---------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Frontend**           | React, HTML, CSS, JavaScript (TypeScript), Tailwind CSS | Building the user interface.                                                                               |
| **Backend**            | JavaScript (TypeScript), NodeJS, Express | Building the server-side logic and API.                                                                      |
| **Database**           | MongoDB, (Mongoose)                 | Storing and managing application data. (Mongoose for easier interaction)                                        |
| **DevOps**          | devcontainer, Docker                        | Creating consistent development environments and containerizing the application.                            |
| **Deployment**       | CI/CD (Azure DevOps Pipelines), Azure Cloud | Automating the build, test, and deployment process to the Azure cloud platform.                                |
| **Testing**       | TDD, Jest, React Testing Library, Mocha/Chai               |  Writing tests before code. Using appropriate testing library.|
| **Design**             | Figma                             | Designing the user interface.                                                                                |
| **Communication**      | Windows Teams, Trello                 | Facilitating team communication and project management.                                                        |
| **Version Control**    | Git, GitHub                         | Tracking code changes and collaborating on the codebase.                                                         |
| **Documentation** | Swagger, OpenAPI, (JSDoc/TSDoc)                   | Describing the REST API and documenting the code. |

