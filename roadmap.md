# Professional Roadmap: Frontend Developer / Junior Full Stack Developer

## Integrated project: NutriTrack

I will build NutriTrack as a web platform for recording the meals consumed during the day, estimating calorie intake and comparing the results with the user's personal goals.

The user will be able to create a profile including age, weight, height, activity level and personal goal: losing weight, maintaining weight or gaining weight. Based on this information, the application will estimate a daily calorie target.

In the first version, the user will manually record their food. In the final stage, I will add an artificial intelligence assistant capable of analyzing a meal description or image, estimating its calories and macronutrients, and allowing the user to review and confirm the information.

| User | Function |
| --- | --- |
| Registered user | Can create a profile, configure personal goals, record meals, check daily calories and review progress |
| Administrator | Can manage foods, categories, measurement units and general platform data |
| AI nutritional assistant | Analyzes meal descriptions or images and generates an estimation of calories and macronutrients for the user to confirm |

> NutriTrack is an informational project and does not replace professional nutritional or medical advice.

---

# Stage 0: Professional preparation

**Symbolic timeline:** 1–2 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 0 | Prepare my development environment and properly define my project | VS Code; terminal; folder structure; Git; GitHub; repositories; commits; branches; pull requests; README; issues; user stories; basic technical English | I will install my tools; create the repository; define users and features; create wireframes; create a task board; write the README in Spanish and English | NutriTrack: Specification and repository |

### Project description

I will define the problem NutriTrack will solve, its users, their personal goals and the main application flow.

I will define the initial features: profile creation, daily goal configuration, meal recording, consumed calorie calculation, remaining calories and history review.

The evidence will be the initial repository with a bilingual README, wireframes, user stories, task board and initial project structure.

---

# Stage 1: HTML and CSS

**Symbolic timeline:** 3–4 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 1 | Build a structured, responsive and accessible web interface | Semantic HTML; header; main; section; nav; footer; forms; label; input; select; textarea; button; CSS selectors; cascade; specificity; box model; display; Flexbox; Grid; media queries; CSS variables; pseudo-classes; contrast; focus states; accessibility | I will create the home page; design the daily dashboard; create the food registration form; adapt the interface to mobile, tablet and desktop; review accessibility and responsiveness | NutriTrack: Landing page and daily dashboard |

### Project description

I will build the initial visual structure of NutriTrack through a landing page, a daily dashboard, a meal registration form, a profile settings section and a screen for registering new foods.

The dashboard will display the daily calorie target, consumed calories, remaining calories and the list of recorded meals.

The evidence will be a responsive interface with semantic HTML, structured forms, accessible design, screenshots and a README with project setup instructions.

---

# Stage 2: JavaScript

**Symbolic timeline:** 4–6 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 2 | Add logic and interactivity to my application | let; const; primitive types; operators; strict equality; truthy and falsy values; conditionals; loops; functions; scope; arrays; objects; destructuring; spread; map; filter; find; reduce; ES modules; DOM; events; forms; validation; JSON; localStorage; Promises; async; await; fetch; try; catch | I will create meals; edit meals; delete meals; filter foods; validate forms; save information in localStorage; simulate an API; separate the code into modules | NutriTrack: Local calorie diary |

### Project description

I will create a functional version without a backend where the user can configure a daily goal, record foods, enter quantities, select the meal type and view the saved data.

I will implement the calculation of consumed and remaining calories using the following formula:

`Remaining calories = Daily target - Consumed calories`

The evidence will be a functional application with modular code, validation, localStorage persistence, calorie calculations, organized commits and a short demonstration video.

---

# Stage 3: TypeScript

**Symbolic timeline:** 2–3 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 3 | Add static typing to my project | Primitive types; typed arrays and objects; interfaces; type; optional properties; unions; intersections; literal types; typed functions; unknown; any versus unknown; basic generics; Partial; Pick; Record; typed API responses; tsconfig | I will create the User, UserProfile, Goal, Meal, Food, FoodEntry and DailySummary types; migrate the JavaScript code to TypeScript; type functions, events and API responses; fix compiler errors | NutriTrack: Typed migration |

### Project description

I will migrate the previous NutriTrack version to TypeScript and define the application's main models.

I will type the user, profile, goal, food, meal, entry and daily summary data.

The evidence will be the TypeScript migration, defined data models, error-free compilation, typed functions and events, model documentation and preparation for connecting a real API.

---

# Stage 4: React

**Symbolic timeline:** 4–6 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 4 | Build the main frontend with React and TypeScript | Vite; components; JSX; props; state; useState; useEffect; controlled forms; React Router; dynamic routes; Context API; custom hooks; reusable components; loading states; error states; API consumption | I will split the application into components; create the home, diary, history and settings routes; create reusable forms; create filters; create panels according to the user type; prepare the frontend to consume the API | NutriTrack: React nutritional dashboard |

### Project description

I will build the main NutriTrack dashboard with the daily target, consumed calories, remaining calories, meal list, daily progress, history, profile and goal settings.

I will create reusable components for the daily summary, meal form, meal list, progress bar, history and user profile.

The evidence will be a functional React application with reusable components, configured routes, controlled forms, loading and error states, and TypeScript code.

---

# Stage 5: APIs and backend with Python

**Symbolic timeline:** 4–6 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 5 | Create the basic backend for my platform | Python for backend development; virtual environments; functions; modules; exceptions; FastAPI; routes; controllers; Pydantic; HTTP methods; status codes; JSON; CRUD; validation; error handling; CORS; Swagger; OpenAPI | I will create the backend; create endpoints; implement CRUD operations for profiles, goals, foods and meals; validate the data; document the API; test endpoints with Postman or Insomnia; connect the frontend to the backend | NutriTrack: Nutritional API |

### Project description

I will create a FastAPI application to manage users, profiles, goals, foods, daily records and consumption summaries.

I will create endpoints to create and retrieve profiles, create and retrieve goals, record and retrieve meals, retrieve daily consumption and retrieve calorie summaries.

The first version may use in-memory data before connecting PostgreSQL.

The evidence will be a functional API with documented endpoints, available Swagger documentation, Pydantic validation, error handling, tests performed with Postman or Insomnia and a README with instructions.

---

# Stage 6: SQL and PostgreSQL

**Symbolic timeline:** 3–5 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 6 | Design and use a relational database | Entity-relationship model; tables; rows; columns; primary keys; foreign keys; normalization; CREATE TABLE; INSERT; SELECT; WHERE; ORDER BY; JOIN; GROUP BY; HAVING; subqueries; constraints; indexes; transactions; PostgreSQL; SQLAlchemy; Alembic | I will create the tables; define relationships between users, profiles, goals, foods and meals; write SQL queries; connect PostgreSQL to FastAPI; create SQLAlchemy models; create migrations; replace temporary data with persistent data | NutriTrack: PostgreSQL database |

### Project description

I will create the NutriTrack database with the `users`, `profiles`, `goals`, `foods`, `meals`, `food_entries` and `daily_summaries` tables.

I will define the relationships between the tables, primary keys, foreign keys, constraints and the queries needed to retrieve the user's daily consumption and history.

The evidence will be the entity-relationship diagram, SQL scripts, SQLAlchemy models, Alembic migrations, SQL queries and the functional connection with FastAPI.

---

# Stage 7: Full stack application

**Symbolic timeline:** 4–6 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 7 | Integrate the frontend, backend and database into a complete application | React API consumption; authentication; JWT; password hashing; authorization; roles; protected routes; pagination; backend filters; environment variables; error handling; frontend-backend architecture | I will create registration and login; protect routes; implement permissions; connect forms to the API; save real records; create the daily summary; create history and filters; compare progress with the personal goal | NutriTrack: Full stack application |

### Project description

I will integrate the complete platform so users can register, log in, create a profile, configure a goal, record foods, check daily calories, review history and track progress.

I will implement authentication, authorization, roles, protected routes, API-based data management and PostgreSQL persistence.

The evidence will be a functional full stack application with authentication, authorization, roles, complete CRUD operations, a frontend connected to the API, persistent PostgreSQL data and a demonstration video or link.

---

# Stage 8: Testing and professional environment

**Symbolic timeline:** 3–4 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 8 | Improve my code quality and simulate a professional environment | Jest; React Testing Library; Pytest; unit testing; integration testing; mocks; debugging; Clean Code; refactoring; ESLint; Prettier; code review; Scrum; Kanban; user stories; acceptance criteria; estimation; technical documentation | I will create tests for forms, components, endpoints, authentication, food records, daily calculations and error handling; configure linting; apply automatic formatting; create pull requests; register issues; document technical decisions; use commits and issues in English | NutriTrack: Automated quality and testing |

### Project description

I will create a quality strategy for NutriTrack and verify that the calculations, forms, endpoints and main flows work correctly.

I will apply unit and integration tests to the frontend and backend, as well as formatting, linting and code review tools.

The evidence will be automated tests, a coverage report, pull requests, issues, acceptance criteria, technical documentation, ESLint and Prettier configuration, and an organized work history.

---

# Stage 9: Docker and deployment

**Symbolic timeline:** 3–4 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 9 | Run and publish my application in a professional-like environment | Dockerfile; images; containers; Docker Compose; environment variables; .env files; Linux; processes; logs; health checks; CORS; basic security; GitHub Actions; CI/CD; frontend deployment; backend deployment; PostgreSQL deployment | I will create containers for the application; create a Docker Compose file; run tests automatically; configure environment variables; review logs; publish the application; create an installation guide | NutriTrack: Deployed application |

### Project description

I will publish NutriTrack using Docker and configure a basic continuous integration and deployment workflow.

I will prepare the frontend, backend and PostgreSQL to run through containers and configure the required environment variables.

The evidence will be the Dockerfile, Docker Compose configuration, published application, functional URL, GitHub Actions workflow, documented environment variables, logs, installation guide and deployment documentation.

---

# Stage 10: Basic artificial intelligence

**Symbolic timeline:** 2–3 weeks

| Stage | Objective | Topics and content | Key activities | Deliverable |
| --- | --- | --- | --- | --- |
| Stage 10 | Add a simple AI feature without making it the center of my application | Language model APIs; prompts; structured responses; JSON; response validation; usage limits; costs; data privacy; error handling; timeouts; retries | I will create an analysis endpoint; analyze a meal description; estimate calories and macronutrients; validate the response; allow the user to review and confirm the information; avoid sending sensitive data; document the feature | NutriTrack: Intelligent nutritional assistant |

### Project description

I will add an assistant capable of analyzing meal descriptions or images and generating an estimation of calories, protein, carbohydrates and fats.

The user will be able to edit and confirm the information before saving it to the meal diary.

The evidence will be the AI endpoint, documented prompts, structured responses, validation, error handling, security and privacy considerations, and a short demonstration video.

---

# Overview of my roadmap

| Block | Stages | Symbolic timeline | Outcome |
| --- | --- | --- | --- |
| Web foundations | 0–2 | 8–12 weeks | Professional repository, responsive interface and local calorie diary |
| Modern frontend | 3–4 | 6–9 weeks | Typed React and TypeScript frontend |
| Backend and complete application | 5–7 | 11–17 weeks | API, PostgreSQL and full stack application |
| Quality, deployment and AI | 8–10 | 8–11 weeks | Tested and deployed application with a basic nutritional assistant |

**Total estimated duration:** approximately 8–12 months with part-time dedication.

I will practice Git, technical English, documentation and professional organization throughout all stages.

---

# My technical roadmap by priority

| Priority | Area | Related stages |
| --- | --- | --- |
| Priority 1 | Tools, Git, HTML, CSS and JavaScript | Stages 0–2 |
| Priority 2 | TypeScript and React | Stages 3–4 |
| Priority 3 | Python, FastAPI, APIs and PostgreSQL | Stages 5–6 |
| Priority 4 | Authentication, roles and full stack integration | Stage 7 |
| Priority 5 | Testing, quality and professional workflow | Stage 8 |
| Priority 6 | Docker, CI/CD and deployment | Stage 9 |
| Priority 7 | Basic AI integration | Stage 10 |

My main priority will be:

`JavaScript + TypeScript + React + HTML/CSS`

I will use Python and FastAPI as my backend foundation, together with SQL and PostgreSQL. I will study AI at the end as a complementary specialization.

---

# How I will know I am ready

| Area | I will be able to demonstrate that I am ready when… |
| --- | --- |
| Frontend | I can build responsive interfaces with HTML, CSS, JavaScript, TypeScript and React |
| Backend | I can create and consume REST APIs with Python and FastAPI |
| Databases | I can design tables and queries in PostgreSQL |
| Full stack | I can connect the frontend, backend and database |
| Authentication | I can implement registration, login, roles and protected routes |
| Testing | I can create basic tests for components, forms and endpoints |
| Git | I can work with branches, commits, pull requests and issues |
| Technical English | I can explain my technical decisions in Spanish and English |
| Deployment | I can show a published and documented application |
| Portfolio | I can present NutriTrack as a real project and explain its evolution |

When I complete Stage 7, I will have a full stack application that I can present in internship or junior position processes.

Stages 8 and 9 will make my project more professional and demonstrable. Stage 10 will be an additional differentiator, but it should not delay the development of my core foundations.
