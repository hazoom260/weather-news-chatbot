# SWE 323 — Requirements Engineering: Basics & Process (Study Guide)

> **Course:** SWE 323 – Requirements Engineering (The Hashemite University, Dept. of Software Engineering)  
> **Instructor:** Dr. Khaled Almakadmeh *(adapted from Prof. Gregor v. Bochmann, University of Ottawa — SEG-3101)*  
> **Reference Texts:** *Software Requirements* (3rd Ed.) by Karl Wiegers & Joy Beatty; *Software Engineering* by Ian Sommerville  
> **Coverage:** Part I — Basics of Requirements Engineering (Slides 1–29) & Part II — Requirements Engineering Process (Slides 30–46)

---

## Table of Contents

- [Part I: Basics of Requirements Engineering](#part-i-basics-of-requirements-engineering)
  1. [Why Requirements Matter: Real-World Failure Stories](#1-why-requirements-matter-real-world-failure-stories)
  2. [Core Definitions: Requirement, IEEE 830 & Requirements Engineering](#2-core-definitions-requirement-ieee-830--requirements-engineering)
  3. [Overview of Requirements Engineering Activities](#3-overview-of-requirements-engineering-activities)
  4. [Problems, Statistics & Industry Evidence (NIST, SEI, Success vs. Failure)](#4-problems-statistics--industry-evidence-nist-sei-success-vs-failure)
  5. [Types of Requirements (Goals, Functional, Non-Functional, User, System, Domain)](#5-types-of-requirements-goals-functional-non-functional-user-system-domain)
- [Part II: Requirements Engineering Process](#part-ii-requirements-engineering-process)
  6. [Requirements Within Software Development (Validation vs. Verification)](#6-requirements-within-software-development-validation-vs-verification)
  7. [Relationships Between Requirements Types & Documents](#7-requirements-relationships--the-continuous-nature-of-re)
  8. [The Problem Domain & Domain Model](#8-the-problem-domain--domain-model)
  9. [Deep Dive into the 6 RE Activities](#9-deep-dive-into-the-6-re-activities)
  10. [Requirements Documents & Levels of Detail](#10-requirements-documents--levels-of-detail)
- [Quick-Study Cheat Sheet (Exam Numbers, Comparisons & Highlights)](#quick-study-cheat-sheet-exam-numbers-comparisons--highlights)
- [Practice Quiz: Multiple-Choice Questions (20 MCQs)](#practice-quiz-multiple-choice-questions-20-mcqs)
- [Practice Quiz: True / False Questions (15 Questions)](#practice-quiz-true--false-questions-15-questions)

---

# Part I: Basics of Requirements Engineering

## 1. Why Requirements Matter: Real-World Failure Stories

Before writing a single line of code, engineers must understand **what** they are building and **why**. As illustrated by the **Dilbert comic** (Slide 3), customers often struggle to articulate what they want (*"I won't know what I can accomplish until you tell me what the software can do"*). Poor communication and unmanaged changes lead to catastrophic, real-world disasters:

| Project | Year | Budget / Cost | What Went Wrong? | RE Lesson Learned |
| :--- | :---: | :--- | :--- | :--- |
| **Mars Climate Orbiter** (NASA) | 1999 | **~$125M US** lost | Disappeared around Mars because a team in **Colorado** used the **English (Imperial) system** while a team in **California** used the **Metric system** for a key thruster function. | **Ambiguous/unaligned interface specifications** between teams can destroy an entire system. |
| **GIRES** *(Gestion intégrée des ressources — Quebec Gov.)* | 1998–2003 | Planned: **$80M** (8 yrs)<br>Actual: **$400M** after 5 yrs (cancelled) | Aimed to replace **>1,000 systems** across **140 organizations** affecting **68,000 employees**. Could not cope with changing requirements and fell far behind schedule. | **Unrealistic scope** + inability to handle **requirements changes** leads to total cancellation. |
| **Canadian Gun Registry** | 1995–2006 | Planned: **$119M** cost / **$117M** revenue (net **$2M**)<br>Actual: **$327M** (2000) → **$688M** (2002) → **~$1B** (2004) → **~$2B** est. | 30 permit types, long questionnaires (**90% error rate** in requests), political/legal scandals, and the customer asked for **>2,000 changes**! Registration requirement dropped May 17, 2006. | **Scope creep** (endless uncontrolled change requests) and poor usability destroy budgets and public trust. |

> **Everyday Real-Life Analogy:** Imagine hiring a contractor to build your house without blueprints. Halfway through, you decide you want a swimming pool on the second floor, the electrician uses 110V wiring while the appliances need 220V, and you change the kitchen layout 15 times. Costs explode and the house becomes unusable. Software behaves the exact same way!

---

## 2. Core Definitions: Requirement, IEEE 830 & Requirements Engineering

### What Is a Requirement?
A **requirement** is:
1. Capturing the **purpose** of a system.
2. An expression of the **ideas to be embodied** in the system or application under development.
3. A **statement about the proposed system** that **all stakeholders agree must be made true** in order for the customer's problem to be adequately solved.

A good requirement statement:
* Is a **short and concise** piece of information.
* **Says something** about the system.
* Has been **agreed upon as valid by all stakeholders**.
* **Helps solve** the customer's problem.

### Official IEEE 830 Definition of a Requirement
According to **IEEE 830**, a requirement is defined as:
1. A **condition or capability needed by a user** to solve a problem or achieve an objective.
2. A **condition or capability that must be met or possessed by a system** to satisfy a **contract, standard, specification, or other formally imposed document**.

> **Real-Life Example (University Registration Portal):**
> * *User need (Part 1):* "A student shall be able to register for up to 18 credit hours per semester."
> * *Standard/Contract (Part 2):* "The portal shall store all student grades in compliance with Ministry of Higher Education data retention standards."

### What Is Requirements Engineering (RE)?
**Requirements Engineering (RE)** is:
* The activity of **development, elicitation, specification, analysis, and management** of **stakeholder** requirements to be met by a new or evolving system.
* Concerned with identifying the **purpose** of a software system and the **contexts** in which it will be used (*how/where it will be used — the big picture matters!*).
* Capturing **real-world needs** of stakeholders and expressing them as **artifacts** (documents, models) that a computing system can implement.

Think of RE as the **bridge between the real world (stakeholders) and the technical world (design & construction)**. Key challenges of this bridge:
* How do we communicate and negotiate across different groups?
* Is anything **lost in translation** between business language and technical language?

> **Real-Life Example (Context Matters):** Building a note-taking app for **students in a quiet classroom** is very different from building a note-taking app for **surgeons in an operating room** (who cannot touch a keyboard and need voice commands!). Same basic idea, completely different **context**.

---

## 3. Overview of Requirements Engineering Activities

Requirements Engineering is organized into **three top-level branches**, with **Requirements Development** containing **four sub-activities**:

```mermaid
flowchart TD
    RE["Requirements Engineering"]
    RE --> INC["Requirements Inception"]
    RE --> DEV["Requirements Development"]
    RE --> MGT["Requirements Management"]
    DEV --> ELI["Elicitation"]
    DEV --> ANA["Analysis"]
    DEV --> SPE["Specification"]
    DEV --> VAL["Validation"]
```

| Activity | What Happens Here? | Simple Real-Life Analogy (Opening a Coffee Shop) |
| :--- | :--- | :--- |
| **1. Inception** | Start the process (business need, market opportunity, great idea); build business case, feasibility study, initial scope & risks. | Deciding *why* to open a coffee shop near campus, checking budget/rent, and confirming students actually want one. |
| **2. Elicitation** | Discover requirements through consultation with stakeholders. | Interviewing students and baristas to ask what drinks, seating, Wi-Fi, and ordering options they need. |
| **3. Analysis & Negotiation** | Analyze requirements and resolve conflicts through negotiation. | Students want $1 coffee, investors want high profit, space is tiny → negotiating a realistic menu and pricing. |
| **4. Specification** | Produce a precise, unambiguous requirements document. | Writing the exact architectural blueprint, equipment list, and recipe manual. |
| **5. Validation** | Check the requirements document for **consistency and completeness** with stakeholders. | Walking the owner and head barista through the blueprint to confirm nothing is missing or contradictory. |
| **6. Management** | Handle evolving needs and contexts over time (change control & traceability). | Six months later, adding iced matcha and drive-thru pickup without breaking existing kitchen workflows. |

---

## 4. Problems, Statistics & Industry Evidence (NIST, SEI, Success vs. Failure)

### General Problems with the Requirements Process
1. **Lack of the right expertise** (shortage of skilled software engineers, domain experts, etc.).
2. **Flawed initial ideas:** Often **incomplete**, **wildly optimistic**, and **firmly entrenched** in the minds of the people leading the acquisition process.
3. **Tool/method overload:** The difficulty of using complex tools and diverse methods can outweigh the anticipated benefits of a thorough approach.

### NIST Report Statistics *(High-Yield Exam Numbers!)*
The **NIST** (*National Institute of Standards and Technology*) published a **309-page** report based on data from a large number of software projects:
* **70%** of defects are introduced in the **specification phase**.
* **30%** of defects are introduced **later** in the technical solution process.
* Only **5%** of specification inadequacies are corrected during the specification phase.
* **95%** are detected **later** in the project or after delivery, where the cost to fix them is on average **22 times higher** than fixing them during specification!
* **Key Conclusion:** Extensive testing is essential, *however* testing detects these dominating specification errors **too late** in the process.

### Defect Origin vs. Cost to Fix (Pie Charts — Slide 14)

| Phase | Share of Total Defects | Share of Effort to Fix Defects |
| :--- | :---: | :---: |
| **Requirements** | **56%** | **82%** |
| **Design** | **27%** | **13%** |
| **Other** | **10%** | **4%** |
| **Code** | **7%** | **1%** |

> **Why is this so dramatic?** A coding typo (e.g., `>` instead of `>=`) takes 2 minutes to fix (1% of effort). A wrong requirement (e.g., forgetting multi-currency support in an e-commerce app after launch) forces you to redesign the database, APIs, UI, invoices, and accounting reports (82% of effort)!

### View of the Software Engineering Institute (SEI)
* Promotes improving software development via **CMM** (*Capability Maturity Model*), superseded for software development by **CMMI** (*Capability Maturity Model Integration*).
* **SEI's Vision:** *"The right software, delivered defect free, on time & on cost, every time."*
  * **"Right software"** = satisfies requirements for **functionality** and **qualities** (e.g., performance, cost) throughout its lifetime.
  * **"Defect free"** = achieved either through exhaustive testing after coding OR by developing the code **right the first time**.

### Project Success Factors vs. Problem Causes (Slides 16–17)

| Rank | Top Success Factors (%) | Top Problem Causes (%) |
| :---: | :--- | :--- |
| **1** | **User Involvement — 15.9%** | **Incomplete Requirements — 13.1%** |
| **2** | **Executive Management Support — 13.9%** | **Lack of User Involvement — 12.4%** |
| **3** | **Clear Statement of Requirements — 13.0%** | **Lack of Resources — 10.6%** |
| **4** | Proper Planning — 9.6% | Unrealistic Expectations — 9.9% |
| **5** | Realistic Expectation — 8.2% | Lack of Executive Support — 9.3% |
| **6** | Smaller Project Milestones — 7.7% | Changing Requirements & Specs — 8.7% |
| **7** | Competent Staff — 7.2% | Lack of Planning — 8.1% |
| **8** | Ownership — 5.3% | Didn't Need Any Longer — 7.5% |
| **9** | Clear Vision and Objectives — 2.9% | Lack of IT Management — 6.3% |
| **10** | Hard-Working Focused Staff — 2.4% | Technology Illiteracy — 4.3% |
| — | *Other — 13.9%* | *Other — 9.9%* |

> **Exam Takeaway:** Look at the top 3 in both columns! **User involvement** and **clear/complete requirements** dominate software project success and failure.

---

## 5. Types of Requirements (Goals, Functional, Non-Functional, User, System, Domain)

### 5.1 Goals vs. Requirements
* A **Goal** is an **objective or concern** that guides the RE process and conveys stakeholder **intention**.
* It helps discover and evaluate functional and non-functional requirements.
* **CRITICAL RULE:** **A goal is NOT yet a requirement!** Why? Because **all requirements must be verifiable** (testable objectively via test, inspection, audit, etc.), whereas goals are broad and unmeasurable.

#### Turning a Goal into Verifiable Requirements
* **Slide Example (Air Traffic / Controller System):**
  * *Goal (Not verifiable):* "The system should be easy to use by experienced controllers and organized so user errors are minimized."
  * *Verifiable Usability Requirements:*
    1. "Experienced controllers shall be able to use all system functions after a total of **3 hours of training**."
    2. "The average number of errors made by experienced controllers shall **not exceed 2 per day**."
* **Real-Life Example (Food Delivery App like Talabat/Uber Eats):**
  * *Goal:* "Ordering food should feel fast and effortless."
  * *Verifiable Requirement:* "A returning user shall be able to reorder a previous meal in **at most 3 taps** and **under 15 seconds**."

---

### 5.2 Functional Requirements (FRs)
Define **what the system should do** — its functions, services, and behavior. Specifically:
1. What **inputs** the system should accept.
2. What **outputs** the system should produce.
3. What data the system should **store** (that other systems might also use).
4. What **computations** the system should perform.
5. The **timing and synchronization** of the above.

* Depend on the type of software, expected users, and the type of system where the software is used.
* **User-level FRs** are high-level statements; **System-level FRs** describe system services in detail.

**Examples:**
* *From Slides:*
  * "The user shall be able to search either all of the initial set of databases or select a subset from it."
  * "The system shall provide appropriate viewers for the user to read documents in the document store."
  * "Every order shall be allocated a unique identifier (`ORDER_ID`) which the user shall be able to copy to the account's permanent storage area."
* *Real-Life Example (ATM Machine):*
  * "The ATM shall accept a 4-digit PIN, verify it against the bank's server, dispense cash in multiples of 10 JOD, deduct the amount from the user's balance, and print a receipt upon request."

---

### 5.3 Non-Functional Requirements (NFRs)
Requirements that are **not functional** — they define **how well** the system performs or **constraints** placed on it.
* **Aliases:** *Quality requirements*, *Quality of Service (QoS)*, or *Extra-functional requirements*.
* **Why they are critical:** **If NFRs are not met, the system is useless!** *(Imagine an emergency 911 dispatch app that has every feature, but takes 5 minutes to load or crashes every hour — it's completely useless!)*
* **Challenge:** Often very difficult to state precisely (especially early on), and imprecise NFRs are impossible to verify.

#### Three Main Categories of NFRs

| Category | What It Constrains / Reflects | Sub-Properties & Details | Real-Life Example (Banking App) |
| :--- | :--- | :--- | :--- |
| **1. Performance Requirements** *(Product / Quality)* | Reflects **usability, efficiency, reliability, maintainability, reusability**, and **security** | • Response time & throughput<br>• Resource usage (CPU/RAM)<br>• Reliability & availability<br>• Recovery from failure<br>• Allowances for maintainability, enhancement & reusability | "Money transfers shall complete in **< 2 seconds** for 99% of requests, with **99.99% uptime**, and **AES-256 encryption** for all personal data." |
| **2. Design Constraints** *(also called Process / Tech constraints)* | Constrains the **environment** and **technology** of the system (how it is designed & built) | • Platform (OS, minimal specs, devices)<br>• Technology (programming language, DB)<br>• Documentation & maintainability standards | "The mobile app must be built in **Flutter**, store records in **PostgreSQL**, and support **iOS 15+ and Android 12+**." |
| **3. Commercial Constraints** | Constrains the **project plan** and **development methods** | • Development process / methodology (e.g., Scrum, ISO process)<br>• **Cost** (budget) and **delivery date** (time frame) | "The system must be delivered before **September 1st** within a maximum budget of **$50,000** following Agile Scrum sprints." |

**Slide Examples of NFRs:**
* *Product requirement:* "All necessary communication between the APSE and the user shall be expressed in the standard Ada character set."
* *Process requirement:* "The system development process and deliverable documents shall conform to the process and deliverables defined."
* *Security requirement:* "The system shall not disclose any personal information about customers apart from their name and reference number to system operators."

#### Making NFRs Measurable (Slide 27 — Memorize This Table!)

| Property | Concrete Measures (Metrics) | Real-Life Example Metric |
| :--- | :--- | :--- |
| **Speed** | Processed transactions/second; User/Event response time; Screen refresh time | Handle **500 checkout transactions/sec**; search responds in **< 0.5 sec** |
| **Size** | K Bytes; Number of RAM chips | Mobile app download size **< 50 MB**; RAM usage **< 256 MB** |
| **Ease of Use** | Training time; Number of help frames | New cashiers learn POS system in **≤ 1 hour** of training |
| **Reliability** | Mean time to failure (MTTF); Probability of unavailability; Rate of failure occurrence (ROCOF); Availability | **99.95% availability**; MTTF **≥ 10,000 hours** |
| **Robustness** | Time to restart after failure; Percentage of events causing failure; Probability of data corruption on failure | Server restarts within **30 seconds** after a crash; **0%** data corruption |
| **Portability** | Percentage of target-dependent statements; Number of target systems | Runs on **3 platforms** (Windows, macOS, Linux) with **< 5%** OS-specific code |

---

### 5.4 User, System, and Application-Domain Requirements

| Type | Definition | Key Nuance | Real-Life Example |
| :--- | :--- | :--- | :--- |
| **User Requirement** | A desired goal or function that a user or stakeholder expects the system to achieve. | **Does NOT necessarily become a system requirement** (it might be too expensive, out of scope, or rejected during negotiation). | A student asks: *"I want the university app to automatically wake me up when a seat opens in a full course."* |
| **System Requirement** | Requirements for the **system as a whole**. A *system* = interrelated components working together (software + mechanical + electrical/electronic hardware + human operators). | Encompasses **more than just software** — includes hardware, sensors, people, and workflows. | An automated parking gate system: RFID reader (hardware) + barrier motor (mechanical) + billing app (software) + security guard (human). |
| **Application-Domain Requirement** *(Business Rules)* | Derived from **business practices** in an industry, company policies, **government regulations**, or **standards**. | May lead to system requirements; **can be functional OR non-functional!** | **Library:** Must comply with standard **Z39.50**; copyright laws require deleting certain docs immediately after printing.<br>**Train Protection:** Physics formula $D_{\text{train}} = D_{\text{control}} + D_{\text{gradient}}$ where $D_{\text{gradient}} = 9.81\,\text{m/s}^2 \times \text{compensated gradient} / \alpha$.<br>**E-Commerce (Real life):** Jordan 16% sales tax must be applied to taxable orders; pharmacies cannot sell prescription drugs without a valid doctor's prescription. |

---

# Part II: Requirements Engineering Process

## 6. Requirements Within Software Development (Validation vs. Verification)

In the **Step-Wise Quality Assurance** model (Figure 1.7, Slide 31), software moves through three core levels:
`Requirements (Functional + Non-Functional)` → `Design (Functional + Implementation)` → `Implementation (Hardware + Software)`

Two distinct quality checks operate at every stage:

| Concept | Core Question | Who Is Involved? | Focus | Real-Life Analogy (Ordering a Birthday Cake) |
| :--- | :--- | :--- | :--- | :--- |
| **Validation** | **"Are we building the RIGHT product?"** | **Owner & User** (Stakeholders) | Checks Requirements, Design, and Implementation against the **real needs of stakeholders**. **Main concern during RE!** | Asking the customer: *"Did you actually want a chocolate vegan cake for your daughter's allergy, or vanilla?"* |
| **Verification** | **"Are we building the product RIGHT?"** | **Developer** | Checks each technical step against the **previous specification** (Design vs. Requirements; Code vs. Design). | Checking the recipe: *"Did the baker actually bake it at 180°C for 35 minutes and use 200g of flour as written?"* |

### "What Is the Right System to Build?" (The Tree Swing Cartoon — Slide 32)
This famous 10-panel software engineering cartoon illustrates what happens when RE fails:
* *How the customer explained it* (3-tiered swing) vs. *How the Project Leader understood it* (ropes tied to wrong branches) vs. *How the Analyst designed it* (cut the tree trunk in half!) vs. *How the Programmer wrote it* (ropes tangled around the trunk) vs. *How the Business Consultant described it* (luxury armchair with sunbeams) vs. *How it was documented* (**completely empty!**) vs. *How the customer was billed* (a giant rollercoaster) vs. *What the customer REALLY needed* (**a simple tire swing**).
* **Lesson:** Without structured elicitation, clear documentation, and continuous **validation** with the customer, every role invents a different product.

---

## 7. Requirements Relationships & The Continuous Nature of RE

### How Requirements Documents Connect (Figure 1-1, Slide 33)

```mermaid
flowchart TD
    BR["Business Requirements"] --> VS["Vision & Scope Document"]
    VS --> UR["User Requirements"]
    UR --> UC["Use-Case Document"]
    UR -. "Professor's Note: Missing arrow!" .-> SYSR["System Requirements"]
    UC --> FR["Functional Requirements"]
    SYSR --> FR
    BRULES["Business Rules"] --> UC
    BRULES --> FR
    BRULES --> QA["Quality Attributes"]
    QA --> FR
    FR --> SRS["Software Requirements Specification (SRS)"]
    QA --> SRS
    EI["External Interfaces"] --> SRS
    CON["Constraints"] --> SRS
```

> **Professor's Exam Highlights (Slide 34):**
> 1. **Missing Arrow Fix:** There **needs to be an arrow from User Requirements to System Requirements**! *(Reason: The system must be able to perform certain use cases; those same use cases must be supported by the software, so they become software requirements.)*
> 2. **Business Rules Are NOT Only Non-Functional:** Business rules (including standards and regulations) also include **functional aspects** (notice the arrows going from *Business Rules* to *Use-Case Document* and *Functional Requirements*, as well as to *Quality Attributes*).

### RE Is a Set of Activities — NOT a One-Time Phase (Slide 35)
* **Traditional Approach:** Spend almost no time on requirements → huge, expensive development effort full of rework → high maintenance cost in operation.
* **Current Wisdom:** Invest significantly more effort upfront in requirements → dramatically smaller, cleaner development phase and lower maintenance.
* **Managing Requirements (Modern Reality):** Business requirements and system requirements **overlap with development and continue throughout the system's operational lifetime**. Requirements engineering never completely stops!

> **Real-Life Example:** Think of **WhatsApp** or **Instagram**. They did not freeze their requirements in 2010 and stop doing RE. Every time new regulations (like GDPR privacy laws), new hardware (foldable phones), or new user habits (voice notes, Reels, AI assistants) emerge, RE activities run continuously alongside development and operation.

---

## 8. The Problem Domain & Domain Model

> **Professor's Exam Highlight (Slide 36 — Heavily Highlighted & Circled!):**

* **Problem Domain:** The **context for requirements** — the part of the real world within which the problem exists. It must be thoroughly **understood** for effective RE.
* **Domain Model:** A set of **properties assumed / believed to be true** about the environment that are relevant to the problem. Problem domain requirements must hold in the proposed new version of the domain.

### The Golden Rule of Requirements Engineering
We define the **system requirements** ($S$) such that:
> **If** the built system **satisfies the system requirements** ($S$) **AND** the environment **satisfies the assumed domain properties** ($D$), **THEN** the **problem domain requirements** ($R$) **will be satisfied**.
>
> *(Formal shorthand: $S \land D \implies R$)*

> **Real-Life Example (Smart Traffic Light System):**
> * **Problem Domain Requirement ($R$):** Cars on intersecting streets shall never collide inside the intersection.
> * **System Requirement ($S$):** The traffic controller software shall never show green lights to both perpendicular roads simultaneously.
> * **Assumed Domain Property ($D$):** Drivers actually stop when they see a red light, and bulbs aren't burnt out.
> * Notice: Even if the software ($S$) is 100% bug-free, if the domain assumption ($D$) fails (a driver runs a red light), the real-world requirement ($R$) is violated! That's why understanding domain assumptions is vital.

---

## 9. Deep Dive into the 6 RE Activities

### 9.1 Requirements Inception (Slide 37)
* **Triggers (Starting the process):**
  * Identification of a **business need**
  * New **market opportunity**
  * A **great idea**
* **Key Tasks:**
  * Building a **business case** (is it worth investing in?)
  * **Preliminary feasibility assessment** (is it technically/financially possible?)
  * **Preliminary definition of project scope** (what is IN and what is OUT?)
* **Key Stakeholders:** Business managers, marketing people, product managers, etc.
* **Techniques:** **Brainstorming**, **Joint Application Development (JAD)** meetings, etc.

> **Real-Life Example:** Before building a ride-hailing app for a new city, product managers and marketing teams run a JAD workshop to estimate rider demand, check local transport laws (feasibility), calculate startup cost vs. projected revenue (business case), and decide that Version 1 will only include cars—not scooters or food delivery (scope).

---

### 9.2 Requirements Elicitation (Slides 38–39)
* **Goal:** Gather information about:
  1. The **problem domain**
  2. The **problems requiring a solution**
  3. **Constraints** related to the problem or solution
* **7 Core Questions to Answer:**
  1. What is the system?
  2. What are the goals of the system?
  3. How is the work done now?
  4. What are the problems?
  5. How will the system solve these problems?
  6. How will the system be used on a day-to-day basis?
  7. Will performance issues or other constraints affect the way the solution is approached?
* **Sources of Requirements:** Customers & other stakeholders, existing systems, documentation, domain experts, etc.
* **Elicitation Techniques:**
  * **Brainstorming** (generating ideas rapidly in a group)
  * **Interviews** (one-on-one structured/unstructured Q&A)
  * **Task observations** (shadowing users doing their real daily job — uncovers unspoken habits!)
  * **Use cases / scenarios** (walking through concrete user workflows step-by-step)
  * **Prototyping** (building quick mockups so users can react to something visual)

> **Real-Life Example (Why Task Observation Matters):** If you only *interview* hospital nurses about a new patient-charting app, they might forget to mention they wear sterile gloves and work in dim lighting at night. By doing **task observation** on a night shift, you immediately spot that the UI needs large buttons, dark mode, and badge-tap login!

---

### 9.3 Requirements Analysis (Slide 40)
* **Definition:** Studying and analyzing stakeholder needs to devise a **"solution"**.
* A solution may involve:
  1. A **new organization of the workflow** in the company (sometimes changing the process fixes the problem!).
  2. A **new system** (*system-to-be*, also called the **solution domain**) used in the existing or modified workflow.
  3. **New software** running on existing hardware or with modified/additional hardware.
* **3 Main Objectives *(Exam Highlights)*:**
  1. Detect and resolve **conflicts** between requirements (e.g., through **negotiation**).
  2. Discover the **boundaries of the system / software** and how it interacts with its environment.
  3. Elaborate **system requirements** to derive **software requirements**.

> **Real-Life Example (Resolving Conflict):** In an e-learning platform, the **Security Team** demands auto-logout after 5 minutes of inactivity, while **Students** demand staying logged in during a 2-hour exam without losing work. During **Requirements Analysis**, the analyst negotiates a compromise: extend session timeout to 120 minutes during active exams with auto-saving every 30 seconds, while keeping 15-minute timeouts on admin pages.

---

### 9.4 Requirements Specification (Slide 41)
* **Definition:** The invention and definition of the **behavior** of a new system (**solution domain**) such that it produces the required effects in the **problem domain**.
  * *Distinction:* **Analysis** defines the *problem domain & required effects*; **Specification** defines the *behavior* of the *solution domain*!
* **The Specification Document:**
  * Clearly and precisely describes every essential requirement: **functions, performance, design constraints, quality attributes**, and **external interfaces**.
  * Every requirement must be written so it can be **objectively verified** by a prescribed method:
    1. **Inspection** (reviewing docs/code)
    2. **Demonstration** (showing the feature working)
    3. **Analysis** (mathematical/logical proof or calculation)
    4. **Testing** (running test cases)
  * Follows standard guidelines and templates (e.g., IEEE 830 / ISO 29148).

---

### 9.5 Requirements Verification and Validation (Slide 42)
* Must be performed at **every stage** during the process to ensure delivery of what the client actually wants.
* **Validation** = building the **right product** (refers back to stakeholders — **main concern during RE**).
* **Verification** = building the **product right** (checks internal technical correctness against specs).
* **6 V&V Techniques Used During RE:**
  1. **Simple checks** (basic checklists for completeness, clarity, numbering)
  2. **Formal Review** (structured walkthroughs/inspections by stakeholders & engineers)
  3. **Logical analysis** (checking for contradictions or missing edge cases)
  4. **Prototypes and enactments** (letting users click through a mock UI to validate intent)
  5. **Design of functional tests** (if you can't write a test for a requirement, it's too vague!)
  6. **Development of user manual** (writing how a user operates the system early exposes confusing workflows)

---

### 9.6 Requirements Management (Slide 43)
* **Purpose:** Necessary to **cope with changes** to requirements over the project's lifetime.
* **3 Main Causes of Requirements Change:**
  1. **Business process changes** (e.g., company introduces a loyalty points program)
  2. **Technology changes** (e.g., Apple Pay or biometric login becomes standard)
  3. **Better understanding of the problem** (e.g., seeing a prototype helps users realize what they actually need)
* **Traceability** is essential for effective requirements management:
  * Links every artifact backward to its origin and forward to its implementation:
    `Elicitation Notes` ⟷ `Goals / Rationale` ⟷ `Requirements Document (e.g., Req 1.2)` ⟷ `Design Document ("...due to Requirement 1.2")`

> **Real-Life Example (Traceability in Action):** Suppose Jordan updates its e-invoicing tax format (a business rule change). With **traceability**, you look up Requirement `REQ-4.2 (Tax Calculation)` and instantly see which database tables, API endpoints, UI screens, and test cases depend on it—instead of guessing and breaking the app!

---

## 10. Requirements Documents & Levels of Detail

### Progression of RE Documents (Slide 44)
1. **Vision and Scope Document** — High-level business purpose, boundaries, and vision.
2. **Elicitation Notes** — **Raw** requirements gathered during elicitation; typically **unstructured, incomplete, and inconsistent**.
3. **(Problem Domain) Requirements Document** — Describes the problem world and desired effects.
4. **System Requirements Document** — Covers the entire system (hardware + software + people).
5. **Software Requirements Document (SRS)** — Covers the software component specifically.
   * *Note:* Because software is normally part of a larger system (hardware + software), **software requirements are normally a subset/part of system requirements**.

### Two Audience Levels (Slide 45)

| Document Version | Format & Style | Written For | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **User (Customer) Requirements** | Statements in **natural language** + simple **diagrams** of system services & operational constraints | **Customers / End Users** | Easy to read and agree upon with non-technical stakeholders. |
| **Detailed Requirements** | **Structured document** with detailed technical descriptions of system services | **Developers** | Serves as a **legal contract** between client & contractor, and as the **basis for design & implementation**. |

### Requirements Definition vs. Requirements Specification (Slide 46)

| Document Type | Description |
| :--- | :--- |
| **Requirements Definition** | An **informal outline** of the requirements using a **few paragraphs or simple diagrams**. |
| **Requirements Specification** | A **long, intricate list** of detailed specifications (can span **thousands of pages** for large systems) describing the system in full detail. |

* For **large systems**, requirements documents are normally arranged in a **hierarchy** (from high-level business/system documents down to detailed subsystem and software specifications).

---

# Quick-Study Cheat Sheet (Exam Numbers, Comparisons & Highlights)

### Must-Know Numbers
* **Mars Climate Orbiter:** 1999 | **~$125M** | Metric vs. English units (Colorado vs. California)
* **GIRES (Quebec):** 1998–2003 | >1,000 systems, 140 orgs, 68,000 employees | **$80M** budget → **$400M** spent → cancelled
* **Canadian Gun Registry:** 1995 | **$119M** cost / **$2M** net → **~$1B–$2B** | 90% request errors | **>2,000** change requests
* **NIST Report (309 pages):**
  * **70%** of defects introduced in specification (**30%** later)
  * Only **5%** fixed in specification (**95%** caught later)
  * Late fixes cost **22× more** on average!
* **Defect Share vs. Fix Effort (Slide 14):**
  * Requirements: **56%** of defects → **82%** of fix effort
  * Design: **27%** of defects → **13%** of fix effort
  * Other: **10%** of defects → **4%** of fix effort
  * Code: **7%** of defects → **1%** of fix effort
* **#1 Success Factor:** User Involvement (**15.9%**), followed by Executive Support (**13.9%**) and Clear Statement of Requirements (**13.0%**)
* **#1 Problem Cause:** Incomplete Requirements (**13.1%**), followed by Lack of User Involvement (**12.4%**) and Lack of Resources (**10.6%**)

### Rapid-Fire Distinctions (Classic Exam Traps!)
* **Goal vs. Requirement:** A goal is **not** a requirement; requirements **must be verifiable**.
* **Validation vs. Verification:** Validation = building the **right product** (stakeholders, main RE concern); Verification = building the **product right** (developers, against specs).
* **Problem Domain vs. Solution Domain:** Analysis defines the **problem domain**; Specification defines the **behavior** of the **solution domain** (*system-to-be*).
* **User Requirements vs. System Requirements:** User requirements do **not necessarily** become system requirements; Software requirements are normally a **part of** system requirements.
* **Business Rules:** Can be **both functional AND non-functional** (not solely non-functional!).
* **Requirements Definition vs. Specification:** Definition = **informal outline** (few paragraphs/diagrams); Specification = **detailed, intricate** list (potentially thousands of pages).
* **4 Objective Verification Methods (Slide 41):** **Inspection, Demonstration, Analysis, Testing**.
* **3 Causes of Requirements Change (Slide 43):** **Business process changes, Technology changes, Better understanding of the problem**.

---

# Practice Quiz: Multiple-Choice Questions (20 MCQs)

Choose the **single best answer** for each question. Check your answers in the collapsible Answer Key below!

**1. What was the primary root cause of the $125M Mars Climate Orbiter failure in 1999?**
- A) Hardware failure in the spacecraft's solar panels
- B) Over 2,000 uncontrolled change requests from NASA management
- C) A misunderstanding where one team used the metric system and the other used the English system
- D) Lack of executive management support

**2. Which of the following failure stories involved a Quebec government project intended to replace >1,000 systems across 140 departments, ballooning from an $80M budget to $400M before cancellation?**
- A) Canadian Gun Registry
- B) GIRES
- C) Mars Climate Orbiter
- D) APSE Project

**3. According to the NIST report, what percentage of software defects are introduced during the specification phase, and how much more expensive are they on average when corrected later?**
- A) 56% of defects; 10 times more expensive
- B) 70% of defects; 22 times more expensive
- C) 82% of defects; 5 times more expensive
- D) 95% of defects; 30 times more expensive

**4. Based on the defect distribution charts (Slide 14), requirements defects represent 56% of all defects, yet they account for what percentage of the total effort to fix defects?**
- A) 27%
- B) 56%
- C) 70%
- D) 82%

**5. According to the project statistics charts (Slides 16–17), what are the #1 Success Factor and #1 Problem Cause in software projects, respectively?**
- A) Clear Vision & Objectives / Technology Illiteracy
- B) User Involvement / Incomplete Requirements
- C) Proper Planning / Lack of Resources
- D) Executive Management Support / Changing Requirements

**6. In the Requirements Engineering Activities hierarchy (Slide 10), which four sub-activities belong directly under *Requirements Development*?**
- A) Inception, Elicitation, Management, Validation
- B) Elicitation, Analysis, Specification, Validation
- C) Business Case, Feasibility, Design, Testing
- D) Inception, Analysis, Verification, Traceability

**7. According to IEEE 830, a requirement is defined as a condition or capability needed by a user to solve a problem, OR a condition/capability that a system must possess to:**
- A) Guarantee zero software maintenance costs
- B) Replace all manual human workflows
- C) Satisfy a contract, standard, specification, or other formally imposed document
- D) Achieve CMMI Level 5 certification

**8. Which statement best describes the relationship between a *goal* and a *requirement*?**
- A) A goal and a requirement are identical terms used interchangeably in IEEE 830
- B) A goal is a broad stakeholder intention that guides RE, whereas a requirement must be objectively verifiable
- C) Goals only apply to functional requirements, never non-functional requirements
- D) Every goal is automatically copied directly into the detailed specification contract

**9. A hospital portal states: *"The system shall calculate a patient's total bill including insurance deductions and generate a PDF invoice."* What type of requirement is this?**
- A) Functional requirement
- B) Commercial constraint
- C) Design constraint
- D) Robustness requirement

**10. A banking startup mandates: *"The backend must be written in Java, run on Linux servers, and use Oracle DB."* Which NFR category does this belong to?**
- A) Performance requirement
- B) Design constraint
- C) Commercial constraint
- D) Functional requirement

**11. A client states: *"The entire mobile app must be delivered within 4 months for a maximum cost of $40,000 using Scrum."* Which NFR category is this?**
- A) Performance requirement
- B) Design constraint
- C) Commercial constraint
- D) Security requirement

**12. Which of the following metrics is used to measure the *Robustness* property of a system?**
- A) Mean time to failure (MTTF)
- B) Number of help frames
- C) Percentage of target-dependent statements
- D) Time to restart after failure and probability of data corruption on failure

**13. A railway software requirement specifies: *"The deceleration of the train shall be computed as $D_{\text{train}} = D_{\text{control}} + D_{\text{gradient}}$."* This is a classic example of a(n):**
- A) Commercial constraint
- B) Application-domain requirement (business rule)
- C) Process requirement
- D) Ease-of-use requirement

**14. What is the difference between *Validation* and *Verification*?**
- A) Validation checks "are we building the product right?"; Verification checks "are we building the right product?"
- B) Validation checks "are we building the right product?" (with stakeholders); Verification checks "are we building the product right?" (against specs)
- C) Validation is only done after coding; Verification is only done during inception
- D) Validation is done exclusively by developers; Verification is done exclusively by customers

**15. Regarding the Problem Domain and Domain Model (Slide 36), problem domain requirements will be satisfied IF:**
- A) The code passes 100% of unit tests regardless of the environment
- B) The built system satisfies the system requirements AND the environment satisfies the assumed properties
- C) The customer signs the Vision and Scope document
- D) The developers avoid using natural language in all documents

**16. Which RE activity is specifically responsible for building a business case, performing a preliminary feasibility assessment, and defining preliminary project scope?**
- A) Requirements Inception
- B) Requirements Elicitation
- C) Requirements Specification
- D) Requirements Management

**17. Detecting and resolving conflicts between stakeholder requirements (e.g., via negotiation) and discovering system boundaries are key objectives of:**
- A) Requirements Inception
- B) Requirements Analysis
- C) Requirements Validation
- D) Requirements Management

**18. Which of the following is NOT listed as one of the three main causes of requirements change in Requirements Management (Slide 43)?**
- A) Business process changes
- B) Technology changes
- C) Better understanding of the problem
- D) Lack of programming language compilers

**19. What is the main purpose of *traceability* in Requirements Management?**
- A) To measure the CPU speed of the deployed system
- B) To link design elements back to specific requirements, goals/rationale, and elicitation notes to manage change effectively
- C) To replace the need for formal reviews and prototypes
- D) To eliminate the Vision and Scope document

**20. How does a *Requirements Definition* differ from a *Requirements Specification* (Slide 46)?**
- A) A definition is written only in code; a specification is written only in diagrams
- B) A definition is an informal outline (a few paragraphs or simple diagrams); a specification is a long, intricate, detailed list of requirements
- C) A definition is for developers; a specification is only for marketing managers
- D) There is no difference; they are synonyms

<details>
<summary><strong>Click to Reveal MCQ Answer Key & Explanations</strong></summary>

1. **C** — The Colorado and California teams mismatched Imperial vs. Metric units (Slide 4).
2. **B** — GIRES was the Quebec government project cancelled in 2003 after hitting $400M (Slide 5).
3. **B** — NIST found 70% of defects are introduced in specification, 95% caught later, at 22× higher average cost (Slide 13).
4. **D** — Requirements account for 56% of defects but a massive **82%** of the effort to fix defects (Slide 14).
5. **B** — User Involvement (15.9%) is the #1 success factor; Incomplete Requirements (13.1%) is the #1 problem cause (Slides 16–17).
6. **B** — Under Requirements Development sit Elicitation, Analysis, Specification, and Validation (Slide 10).
7. **C** — Second part of the IEEE 830 definition (Slide 8).
8. **B** — A goal conveys intention and is *not yet* a requirement because all requirements must be verifiable (Slides 18, 28).
9. **A** — Describing computations and outputs ("what the system should do") is a functional requirement (Slide 21).
10. **B** — Language, OS, and DB choices constrain environment/technology → Design constraints (Slide 25).
11. **C** — Budget, delivery date, and development methodology → Commercial constraints (Slide 25).
12. **D** — Robustness is measured by time to restart, % of events causing failure, and probability of data corruption on failure (Slide 27). *(MTTF = Reliability; Help frames = Ease of use; Target-dependent statements = Portability.)*
13. **B** — Derived from physical/engineering rules of the railway domain (Slide 29).
14. **B** — Validation = right product (stakeholders, main concern in RE); Verification = built right (developers) (Slides 31, 42).
15. **B** — System satisfies system requirements + environment satisfies assumed properties ⇒ problem domain requirements satisfied (Slide 36).
16. **A** — Inception starts the process with business case, feasibility, and preliminary scope (Slide 37).
17. **B** — Resolving conflicts via negotiation and finding system boundaries are core Analysis objectives (Slide 40).
18. **D** — The three causes are business process changes, technology changes, and better understanding of the problem (Slide 43).
19. **B** — Traceability links Design → Requirements → Goals/Rationale → Elicitation Notes (Slide 43).
20. **B** — Requirements definition = informal outline; Requirements specification = long, intricate, detailed list (Slide 46).

</details>

---

# Practice Quiz: True / False Questions (15 Questions)

Decide whether each statement is **True** or **False**. Watch out for subtle exam traps!

1. **T / F:** A system goal is already considered a valid, complete requirement as long as stakeholders agree on it.
2. **T / F:** According to the NIST report, extensive software testing catches specification errors early enough to avoid high correction costs.
3. **T / F:** If a system meets all its functional requirements but fails to meet its non-functional requirements, the system may be considered useless.
4. **T / F:** Every user requirement must automatically become a system requirement.
5. **T / F:** Application-domain requirements (business rules) are strictly non-functional and never include functional aspects.
6. **T / F:** Requirements Engineering is strictly a separate, one-time phase that ends completely before software development starts.
7. **T / F:** In SEI's view, CMM was superseded by CMMI (*Capability Maturity Model Integration*) for software development.
8. **T / F:** During Requirements Engineering, **validation** (checking that the right product is being built) is the main concern.
9. **T / F:** Elicitation notes are typically well-structured, complete, consistent, and ready to be signed as a legal contract.
10. **T / F:** Because software is normally part of a broader system that includes hardware and software, software requirements are normally part of system requirements.
11. **T / F:** User (customer) requirements are written in natural language plus diagrams specifically for customers, whereas detailed requirements are structured documents used by developers and often act as a contract.
12. **T / F:** Writing a user manual and designing functional tests can both be used as Verification & Validation techniques during Requirements Engineering.
13. **T / F:** In the Canadian Gun Registry failure, the customer requested over 2,000 changes to the computer system.
14. **T / F:** Requirements Analysis defines the behavior of the new solution domain, whereas Requirements Specification only defines the problem domain.
15. **T / F:** In Figure 1-1 (Relationship of requirements information), there should be an arrow connecting *User Requirements* to *System Requirements*.

<details>
<summary><strong>Click to Reveal True / False Answer Key & Explanations</strong></summary>

1. **False** — A goal is **not yet** a requirement; every requirement must be objectively **verifiable** (Slide 18).
2. **False** — NIST concludes that while extensive testing is essential, it detects dominating specification errors **late** in the process, when fixing them is 22× costlier (Slide 13).
3. **True** — Slide 24 explicitly states: *"If they [NFRs] are not met, the system is useless."*
4. **False** — A user requirement **does not necessarily** become a system requirement (Slide 20).
5. **False** — Professor's highlight (Slides 20 & 34): Business rules/domain requirements **can be both functional and non-functional**.
6. **False** — Slide 35 explicitly states: *"Requirements engineering is a **set of activities** but **not necessarily a separate phase**"* (it continues alongside development and operation).
7. **True** — Slide 15 states CMM was superseded by CMMI for software development.
8. **True** — Slide 42 notes that Validation refers back to stakeholders and is the **main concern during RE**.
9. **False** — Elicitation notes contain *raw* requirements and are often **unstructured, incomplete, and inconsistent** (Slide 44).
10. **True** — Explicitly stated on Slide 44.
11. **True** — Explicitly stated on Slide 45.
12. **True** — Both *Design of functional tests* and *Development of user manual* are listed on Slide 42 as RE V&V techniques.
13. **True** — Explicitly stated on Slide 6.
14. **False** — It is the **opposite**! Requirements **Analysis** defines the problem domain and required effects; Requirements **Specification** invents and defines the **behavior** of the new system (solution domain) (Slide 41).
15. **True** — Professor's explicit highlight on Slide 34!

</details>
