1. [Programming Paradigms]()
   1. OOP principles, pros/cons
      1. Encapsulation
      2. Abstraction
      3. Inheritance
      4. Polymorphism
      5. Dependency injection
   2. Functional programming pros/cons
      1. Pure functions, side effects
      2. Immutability
      3. Functions as first-class entities
      4. Functions composition
      5. High order functions
      6. Recursion
      7. Currying/Partial Application/Memoization
   3. Functional Programming vs OOP paradigms, composition over inheritance
   4. Reactive programming (eg. RXJS) pros/cons
      1. streams, merging, writing declarative code, avoiding callback hell, threading and asynchronous mechanisms implementation, purity, etc.
      2. Disadvantages, only hard debugging, making documentation, memory consumption, time to start, managing concurrency, data immutability required, Complexity of testing, learning curve
2. [Communication Protocols]()
   1. HTTP vs HTTP 2.0 advantages
   2. WebSockets vs Polling
   3. What is REST? Maturity levels.
   4. REST vs GraphQL pros/cons?
   5. HTTPS purpose
   6. API Documentation (Swagger, Open API, Postman)
3. [Security Basics]()
   1. Man-in-the-Middle (MITM) Attacks)
   2. OWASP Top 10
      1. Injection
      2. Broken Authentication
      3. Sensitive data exposure
      4. XML External Entities (XXE)
      5. Broken Access control
      6. Security misconfigurations
      7. Cross-Site Scripting (XSS) and how to protect from it
      8. Insecure Deserialization
      9. Using Components with known vulnerabilities
      10. Insufficient logging and monitoring
   3. Explain what is CORS and how it works?
   4. Explain what is CSP (Content Security Policy)?
   5. Auth Types that you know (JWT, Cookies, Http-only Cookies, OAuth, Basic, …)
4. [Performance Optimizations]()
   1. Critical Rendering Path (how browser renders page)
   2. High performant animations, repaint/reflow, layout thrashing
   3. Improve loading performance and CRP (lazy loading, priority of the sources, gzip, minification/uglification)
   4. RAIL Model. Animation (fps), Click Response time, etc.
   5. PRPL pattern
   6. Performance measurement and profiling (Chrome Dev Tools, Lighthouse, PageSpeed)
   7. Network optimizations (images, gzipping, bundling, etc)
   8. Improving user perception with layout placeholders, async/defer for not blocking the browser.
   9. HTTP how web browsers load a web resources. lazy loading and resource pre-loading.
   10. CPU bound operations optimizations
   11. Web workers
   12. Service workers
   13. Memory leaks detection
   14. V8 hidden classes and inline caching techniques
   15. How Event Loop works, microtasks
5. [Web Application Design and Framework]()
   1. SPA vs MPA pros/cons
   2. SSR vs CSR pros/cons
   3. Micro-frontends, monorepos
   4. PWA (features list briefly)
   5. CSS methodologies: BEM, OOCSS, SMACSS, Atomic CSS, CSS-in-JS, CSS Modules
   6. Angular vs React vs etc how to choose next project framework?
   7. community, github stars, repos, forks, components
   8. documentation
   9. support, new versions
   10. popularity trends (npm, google, stackoverflow)
   11. learning curve
   12. features out of the box
   13. versions backward compatibility
   14. native/mobile apps support ?
   15. bundle size
   16. flexible/opinionated in project structure/configuration
   17. ease of integration to existing apps (micro frontends-friendliness)
   18. production case studies
6. [React -OR- Angular framework deep dive]()
   1. Good in ReactJS (hooks, benefits and weak sides)
   2. React Hooks? explain why
   3. What are the common cases to use HOC?
   4. React meets the functional programming concepts?
   5. React application performance? Is there some way to measure the react component rendering time?
   6. How to deal with JavaScript errors with React?
   7. What do you know about React Context vs redux
   8. React Fiber, Concurrent Mode (for non technical person)
   9. React new features ?
   10. What is reconciliation algorithm, how does it work?
   11. Redux benefits/drawbacks?
   12. State management tools – how to organize the global state of the app without Redux (the hooks, unstated, mobx or Apollo).
   13. What testing strategy do you use?
   14. How do you handle component reuse?
   15. When do you use server side rendering and why?
   16. What state do you put where and why?
   17. How do you avoid component duplication? (naming)
   18. How do you handle branding/themes?
   19. What approach for style scoping do you know?
   20. How do you handle translations?
   21. Hooks pros/cons?
7. [Architecture]()
   1. What is Software Architecture?
      1. software elements (modules)
      2. relations among them (connections and communication protocols)
      3. properties of both elements and relations (quality attributes)
      4. constraints
   2. Steps to define Architecture?
      1. Identify Stakeholders (to communicate with)
      2. Understand the Problem, Functional Requirements (solve a valid business problem or have a recognizable return on investment (ROI))
      3. Identify Design Elements and their Relationships (boundaries and context of the system).
      4. Evaluate the Architecture Design (Non-Functional Requirements, quality attributes, constraints)
      5. Prioritize quality attributes (trade-off analysis, suffer ones for others)
      6. Transform the Architecture Design (quality attributes oriented - optimization of solutions using various patterns)
      7. Document the results (to facilitate communication between stakeholders)
   3. Good Architecture principles?
      1. SOLID
      2. Separation of concerns (SoC): separate your application into different sections, and each section will address a separate concern.
      3. System Service Components should be business focused. Security, communications, or system services like logging, profiling, and configuration should be abstracted in the separate components
      4. Single Responsibility principle: Every module for a single functionality.
      5. Principle of Least Knowledge (Or Law of Demeter): An object should have limited knowledge about other objects
      6. DRY
      7. KISS
      8. Minimize upfront design: Only design what is necessary. YAGNI ("You ain’t gonna need it"). think Return for Investment (ROI)
      9. Composition over Inheritance while Reusing the Functionality
      10. Identify Components and Group them in Logical Layers
      11. Define the Communication Protocol, Data Format between Layers
      12. Design Exceptions and Exception Handling Mechanism
      13. Naming Convention
8. [Patterns]()
   1. Design Patterns that you know?
      1. Creational (several patterns)
      2. Structural (several patterns)
      3. Behavioral (several patterns)
      4. MV*
      5. Flux/Redux
   2. Describe the architecture and patterns of your current project, describe challenges?
   3. JS module systems (ES6+ modules, CommonJS)
9. [Code quality]()
    1. tools and techniques for ensuring code quality
    2. test pyramid (All types of tests)
    3. Unit Testing vs Integration Testing vs E2E Testing
    4. effective testing strategy for a simple project?
    5. which code should be covered with unit tests
    6. code coverage
    7. Unit tests (What is good unit test? (FIRST principles) understandable and readable, independent and isolated, repeatable and fast,  should be well structured)
    8. Integration Testing, Acceptance Testing, API testing, UI testing, e2e tests
    9. TDD explanation
    10. code smells
    11. Code standards and lint rules
    12. complexity measurement (please check cyclomatic code complexity)
    13. common tools and metrics for measure code quality
    14. code review checklist that you follow?
    15. Code review (What to review and When to review, Code Duplication and how to deal with it)
    16. Convincing the Customer to write unit-tests
    17. Typescript advantages and disadvantages
    18. Process of handling Technical Debt, tools for managing technical debt (ex. Sonar)
10. [CI/CD/CD, GIT]()
    1. Describe your project CI/CD pipeline
    2. CI vs CD vs CD (https://www.atlassian.com/continuous-delivery/ci-vs-ci-vs-cd, https://youtu.be/aoMfbgF2D_4)
    3. How would you setup CI/CD on the next ideal project
    4. Preparing pre-hooks, commit styles, CI/CD setup and configuration, linters rules
    5. Branching Strategy types, their pros/cons (connection between branching strategy and development process, team size, project structure, available environments, large / small merges strategy, feature / protected branches)
        1. Feature Branch Workflow
        2. Git Flow
        3. GitHub flow
        4. Release Flow / One Flow
        5. Forking Workflow
    6. release strategies (Blue/Green, rolling release, canary deployments)
    7. Merge, Rebase, Interactive Rebase, Squash Rebase
11. [SDLC Methodologies]()
    1. What is SDLC? Its phases? SDLC models? (Predictive vs Iterative vs Adaptive)
    2. What methodology was used on your most recent project? (Its ceremonies, roles, artifacts)
    3. What Methodology will you choose for the new project?
    4. Waterfall – stages, pros/cons
    5. Agile explanation, manifesto pros/cons
    6. SCRUM, roles, ceremonies
    7. SCRUM - how to handle some nontrivial scenario (i.e. senior manager asks directly to do something -> only product owner can set up tasks, goals; critical issue before vacation -> check a process with PM, file a ticket, investigate, update the ticket with findings, delegate to the most experienced guy in that area).
    8. Scrum teams are by definition cross-functional. How do you understand this term?
    9. What is the length of sprint in SCRUM?
    10. Do you have grooming sessions? What is the format and the outcome of those?
    11. Kanban explanation, pros/cons, when to use
    12. Kanban metrics (e.g. WIP, average dashboard time, max parallel tickets on board, lead time vs cycle time)
    13. User story DoR and DoD
    14. Extreme Programming best practices
12. [Estimations]()
    1. Story Point - what for? (metrics Sprint Burndown, Velocity)
    2. Story Point vs Hours pros/cons
    3. Estimations techniques (story points, T-Shirt approach, Planning Poker, top-bottom, bottom-up, PERT, ….)
    4. Estimations in un-known position (unknown scope, unknown technology)
    5. Explanation on what to do when the estimation is failed
    6. Take risks into account? estimates multipliers (communication, bug fixing, additional effort on Accessibility, Tests, Cross-browser support, responsive/adaptive design, localization/globalization)
13. [Team management and Soft Skills]()
    1. Task delegation - what can be and what can’t be delegated
    2. Motivation techniques
    3. Deal with arguing junior dev who don’t want to make boring tasks
    4. Deal with low employee performance
    5. Time management techniques
    6. Onboarding process and it goals. Best practices of onboarding for newcomers.
    7. On-boarding documentation - description of the project, architecture, modules, not obvious solutions, installation process, CI/CD pipelines, branching strategies, environment(s), description of how to contribute and how to use the project.
    8. How to handle conflicts inside the team
    9. How to develop and mentor other team members
    10. How to decompose and assign tasks and how to manage situations when  less senior teammates want to get more and more complex tasks (i.e. assign a part of the task, control execution, create a separate task to get acquainted with a new technology)
    11. How do you interview candidate and define level
    12. Own recent failure and the way it was managed/handled.
    13. Negotiations techniques
    14. Effective meetings techniques (agenda, timeframe, discussion management, mfu)
