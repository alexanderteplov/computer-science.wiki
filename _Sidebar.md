1. [Programming Paradigms]()
   - OOP principles, pros/cons
      - Encapsulation
      - Abstraction
      - Inheritance
      - Polymorphism
      - Dependency injection
   - Functional programming pros/cons
      - Pure functions, side effects
      - Immutability
      - Functions as first-class entities
      - Functions composition
      - High order functions
      - Recursion
      - Currying/Partial Application/Memoization
   - Functional Programming vs OOP paradigms, composition over inheritance
   - Reactive programming (eg. RXJS) pros/cons
      - streams, merging, writing declarative code, avoiding callback hell, threading and asynchronous mechanisms implementation, purity, etc.
      - Disadvantages, only hard debugging, making documentation, memory consumption, time to start, managing concurrency, data immutability required, Complexity of testing, learning curve
2. [Communication Protocols]()
   - HTTP vs HTTP 2.0 advantages
   - WebSockets vs Polling
   - What is REST? Maturity levels.
   - REST vs GraphQL pros/cons?
   - HTTPS purpose
   - API Documentation (Swagger, Open API, Postman)
3. [Security Basics]()
   - Man-in-the-Middle (MITM) Attacks)
   - OWASP Top 10
      - Injection
      - Broken Authentication
      - Sensitive data exposure
      - XML External Entities (XXE)
      - Broken Access control
      - Security misconfigurations
      - Cross-Site Scripting (XSS) and how to protect from it
      - Insecure Deserialization
      - Using Components with known vulnerabilities
      - Insufficient logging and monitoring
   - Explain what is CORS and how it works?
   - Explain what is CSP (Content Security Policy)?
   - Auth Types that you know (JWT, Cookies, Http-only Cookies, OAuth, Basic, …)
4. [Performance Optimizations]()
   - Critical Rendering Path (how browser renders page)
   - High performant animations, repaint/reflow, layout thrashing
   - Improve loading performance and CRP (lazy loading, priority of the sources, gzip, minification/uglification)
   - RAIL Model. Animation (fps), Click Response time, etc.
   - PRPL pattern
   - Performance measurement and profiling (Chrome Dev Tools, Lighthouse, PageSpeed)
   - Network optimizations (images, gzipping, bundling, etc)
   - Improving user perception with layout placeholders, async/defer for not blocking the browser.
   - HTTP how web browsers load a web resources. lazy loading and resource pre-loading.
   - CPU bound operations optimizations
   - Web workers
   - Service workers
   - Memory leaks detection
   - V8 hidden classes and inline caching techniques
   - How Event Loop works, microtasks
5. [Web Application Design and Framework]()
   - SPA vs MPA pros/cons
   - SSR vs CSR pros/cons
   - Micro-frontends, monorepos
   - PWA (features list briefly)
   - CSS methodologies: BEM, OOCSS, SMACSS, Atomic CSS, CSS-in-JS, CSS Modules
   - Angular vs React vs etc how to choose next project framework?
   - community, github stars, repos, forks, components
   - documentation
   - support, new versions
   - popularity trends (npm, google, stackoverflow)
   - learning curve
   - features out of the box
   - versions backward compatibility
   - native/mobile apps support ?
   - bundle size
   - flexible/opinionated in project structure/configuration
   - ease of integration to existing apps (micro frontends-friendliness)
   - production case studies
6. [React -OR- Angular framework deep dive]()
   - Good in ReactJS (hooks, benefits and weak sides)
   - React Hooks? explain why
   - What are the common cases to use HOC?
   - React meets the functional programming concepts?
   - React application performance? Is there some way to measure the react component rendering time?
   - How to deal with JavaScript errors with React?
   - What do you know about React Context vs redux
   - React Fiber, Concurrent Mode (for non technical person)
   - React new features ?
   - What is reconciliation algorithm, how does it work?
   - Redux benefits/drawbacks?
   - State management tools – how to organize the global state of the app without Redux (the hooks, unstated, mobx or Apollo).
   - What testing strategy do you use?
   - How do you handle component reuse?
   - When do you use server side rendering and why?
   - What state do you put where and why?
   - How do you avoid component duplication? (naming)
   - How do you handle branding/themes?
   - What approach for style scoping do you know?
   - How do you handle translations?
   - Hooks pros/cons?
7. [Architecture]()
   - What is Software Architecture?
      - software elements (modules)
      - relations among them (connections and communication protocols)
      - properties of both elements and relations (quality attributes)
      - constraints
   - Steps to define Architecture?
      - Identify Stakeholders (to communicate with)
      - Understand the Problem, Functional Requirements (solve a valid business problem or have a recognizable return on investment (ROI))
      - Identify Design Elements and their Relationships (boundaries and context of the system).
      - Evaluate the Architecture Design (Non-Functional Requirements, quality attributes, constraints)
      - Prioritize quality attributes (trade-off analysis, suffer ones for others)
      - Transform the Architecture Design (quality attributes oriented - optimization of solutions using various patterns)
      - Document the results (to facilitate communication between stakeholders)
   - Good Architecture principles?
      - SOLID
      - Separation of concerns (SoC): separate your application into different sections, and each section will address a separate concern.
      - System Service Components should be business focused. Security, communications, or system services like logging, profiling, and configuration should be abstracted in the separate components
      - Single Responsibility principle: Every module for a single functionality.
      - Principle of Least Knowledge (Or Law of Demeter): An object should have limited knowledge about other objects
      - DRY
      - KISS
      - Minimize upfront design: Only design what is necessary. YAGNI ("You ain’t gonna need it"). think Return for Investment (ROI)
      - Composition over Inheritance while Reusing the Functionality
      - Identify Components and Group them in Logical Layers
      - Define the Communication Protocol, Data Format between Layers
      - Design Exceptions and Exception Handling Mechanism
      - Naming Convention
8. [Patterns]()
   - Design Patterns that you know?
      - Creational (several patterns)
      - Structural (several patterns)
      - Behavioral (several patterns)
      - MV*
      - Flux/Redux
   - Describe the architecture and patterns of your current project, describe challenges?
   - JS module systems (ES6+ modules, CommonJS)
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
