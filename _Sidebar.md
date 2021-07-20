These comprehensive notes try to cover a wide area of computer science knowledge related to Front-end.

1.
   <details>
      <summary>
         Programming Paradigms
      </summary>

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
   </details>

1.
   <details>
      <summary>
      Communication Protocols
      </summary>

      - HTTP vs HTTP 2.0 advantages
      - WebSockets vs Polling
      - What is REST? Maturity levels.
      - REST vs GraphQL pros/cons?
      - HTTPS purpose
      - API Documentation (Swagger, Open API, Postman)
   </details>

1.
   <details>
      <summary>
      Security Basics
      </summary>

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
   </details>

1.
   <details>
      <summary>
      Performance Optimizations
      </summary>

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
   </details>

1.
   <details>
      <summary>
      Web Application Design and Framework
      </summary>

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
   </details>

1.
   <details>
      <summary>
      React -OR- Angular framework deep dive
      </summary>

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
   </details>

1.
   <details>
      <summary>
      Architecture
      </summary>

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
   </details>

1.
   <details>
      <summary>
      Patterns
      </summary>

      - Design Patterns that you know?
         - Creational (several patterns)
         - Structural (several patterns)
         - Behavioral (several patterns)
         - MV*
         - Flux/Redux
      - Describe the architecture and patterns of your current project, describe challenges?
      - JS module systems (ES6+ modules, CommonJS)
   </details>

1.
   <details>
      <summary>
      Code quality
      </summary>

      - tools and techniques for ensuring code quality
      - test pyramid (All types of tests)
      - Unit Testing vs Integration Testing vs E2E Testing
      - effective testing strategy for a simple project?
      - which code should be covered with unit tests
      - code coverage
      - Unit tests (What is good unit test? (FIRST principles) understandable and readable, independent and isolated, repeatable and fast,  should be well structured)
      - Integration Testing, Acceptance Testing, API testing, UI testing, e2e tests
      - TDD explanation
      - code smells
      - Code standards and lint rules
      - complexity measurement (please check cyclomatic code complexity)
      - common tools and metrics for measure code quality
      - code review checklist that you follow?
      - Code review (What to review and When to review, Code Duplication and how to deal with it)
      - Convincing the Customer to write unit-tests
      - Typescript advantages and disadvantages
      - Process of handling Technical Debt, tools for managing technical debt (ex. Sonar)
   </details>

1.
   <details>
      <summary>
      CI/CD/CD, GIT
      </summary>

      - Describe your project CI/CD pipeline
      - CI vs CD vs CD (https://www.atlassian.com/continuous-delivery/ci-vs-ci-vs-cd, https://youtu.be/aoMfbgF2D_4)
      - How would you setup CI/CD on the next ideal project
      - Preparing pre-hooks, commit styles, CI/CD setup and configuration, linters rules
      - Branching Strategy types, their pros/cons (connection between branching strategy and development process, team size, project structure, available environments, large / small merges strategy, feature / protected branches)
         - Feature Branch Workflow
         - Git Flow
         - GitHub flow
         - Release Flow / One Flow
         - Forking Workflow
      - release strategies (Blue/Green, rolling release, canary deployments)
      - Merge, Rebase, Interactive Rebase, Squash Rebase
   </details>

1.
   <details>
      <summary>
      SDLC Methodologies
      </summary>

      - What is SDLC? Its phases? SDLC models? (Predictive vs Iterative vs Adaptive)
      - What methodology was used on your most recent project? (Its ceremonies, roles, artifacts)
      - What Methodology will you choose for the new project?
      - Waterfall – stages, pros/cons
      - Agile explanation, manifesto pros/cons
      - SCRUM, roles, ceremonies
      - SCRUM - how to handle some nontrivial scenario (i.e. senior manager asks directly to do something -> only product owner can set up tasks, goals; critical issue before vacation -> check a process with PM, file a ticket, investigate, update the ticket with findings, delegate to the most experienced guy in that area).
      - Scrum teams are by definition cross-functional. How do you understand this term?
      - What is the length of sprint in SCRUM?
      - Do you have grooming sessions? What is the format and the outcome of those?
      - Kanban explanation, pros/cons, when to use
      - Kanban metrics (e.g. WIP, average dashboard time, max parallel tickets on board, lead time vs cycle time)
      - User story DoR and DoD
      - Extreme Programming best practices
   </details>

1.
   <details>
      <summary>
      Estimations
      </summary>

      - Story Point - what for? (metrics Sprint Burndown, Velocity)
      - Story Point vs Hours pros/cons
      - Estimations techniques (story points, T-Shirt approach, Planning Poker, top-bottom, bottom-up, PERT, ….)
      - Estimations in un-known position (unknown scope, unknown technology)
      - Explanation on what to do when the estimation is failed
      - Take risks into account? estimates multipliers (communication, bug fixing, additional effort on Accessibility, Tests, Cross-browser support, responsive/adaptive design, localization/globalization)
   </details>

1.
   <details>
      <summary>
      Team management and Soft Skills
      </summary>

      - Task delegation - what can be and what can’t be delegated
      - Motivation techniques
      - Deal with arguing junior dev who don’t want to make boring tasks
      - Deal with low employee performance
      - Time management techniques
      - Onboarding process and it goals. Best practices of onboarding for newcomers.
      - On-boarding documentation - description of the project, architecture, modules, not obvious solutions, installation process, CI/CD pipelines, branching strategies, environment(s), description of how to contribute and how to use the project.
      - How to handle conflicts inside the team
      - How to develop and mentor other team members
      - How to decompose and assign tasks and how to manage situations when  less senior teammates want to get more and more complex tasks (i.e. assign a part of the task, control execution, create a separate task to get acquainted with a new technology)
      - How do you interview candidate and define level
      - Own recent failure and the way it was managed/handled.
      - Negotiations techniques
      - Effective meetings techniques (agenda, timeframe, discussion management, mfu)
   </details>
