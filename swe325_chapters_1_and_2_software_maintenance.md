# SWE 325 — Software Maintenance: Chapters 1 & 2 Study Guide

> **Institution:** The Hashemite University — Faculty of Prince Al-Hussein Bin Abdallah II for Information Technology, Department of Software Engineering  
> **Course:** SWE 325 – Software Maintenance  
> **Instructor:** Dr. Khaled Almakadmeh  
> **Textbook:** *Software Evolution and Maintenance: A Practitioner's Approach* by Priyadarshi Tripathy & Kshirasagar Naik (Wiley)  
> **Coverage:** **Chapter 1** — Basic Concepts and Preliminaries (**Slides 1–25**) & **Chapter 2** — Taxonomy of Software Maintenance and Evolution (**Slides 1–43**) — **All 68 slides covered, zero slides skipped.**

---

## Table of Contents

- [Part I: Chapter 1 — Basic Concepts and Preliminaries (Slides 1–25)](#part-i-chapter-1--basic-concepts-and-preliminaries-slides-125)
  1. [Course & Chapter 1 Overview (Slides 1–2)](#1-course--chapter-1-overview-slides-12)
  2. [Evolution Versus Maintenance (Slides 3–4)](#2-evolution-versus-maintenance-slides-34)
  3. [Software Evolution, Lehman's Laws & FOSS Systems (Slides 5–8)](#3-software-evolution-lehmans-laws--foss-systems-slides-58)
  4. [Software Maintenance Classifications Overview (Slides 9–12)](#4-software-maintenance-classifications-overview-slides-912)
  5. [Software Maintenance Standards: IEEE/EIA 1219 & ISO/IEC 14764 (Slide 13)](#5-software-maintenance-standards-ieeeeia-1219--isoiec-14764-slide-13)
  6. [Software Configuration Management — SCM (Slide 14)](#6-software-configuration-management--scm-slide-14)
  7. [Reengineering (Slides 15–16)](#7-reengineering-slides-1516)
  8. [Legacy Systems & Management Options (Slides 17–18)](#8-legacy-systems--management-options-slides-1718)
  9. [Impact Analysis, Ripple Effect & Change Propagation (Slides 19–20)](#9-impact-analysis-ripple-effect--change-propagation-slides-1920)
  10. [Refactoring (Slide 21)](#10-refactoring-slide-21)
  11. [Program Comprehension (Slide 22)](#11-program-comprehension-slide-22)
  12. [Software Reuse & Reusability (Slides 23–25)](#12-software-reuse--reusability-slides-2325)
- [Part II: Chapter 2 — Taxonomy of Software Maintenance and Evolution (Slides 1–43)](#part-ii-chapter-2--taxonomy-of-software-maintenance-and-evolution-slides-143)
  13. [Introduction & The Maintenance "Iceberg" (Slides 1–3)](#13-introduction--the-maintenance-iceberg-slides-13)
  14. [Intention-Based Classification of Software Maintenance (Slides 4–8)](#14-intention-based-classification-of-software-maintenance-slides-48)
  15. [Activity-Based Classification — Kitchenham et al. (Slide 9)](#15-activity-based-classification--kitchenham-et-al-slide-9)
  16. [Evidence-Based Classification — Chapin et al. (Slides 10–18)](#16-evidence-based-classification--chapin-et-al-slides-1018)
  17. [Software Maintenance Process — The 4-Dimension Model (Slides 19–23)](#17-software-maintenance-process--the-4-dimension-model-slides-1923)
  18. [Evolution of Software Systems & Two Study Approaches (Slides 24–25)](#18-evolution-of-software-systems--two-study-approaches-slides-2425)
  19. [SPE Taxonomy: S-Type, P-Type, and E-Type Programs (Slides 26–28)](#19-spe-taxonomy-s-type-p-type-and-e-type-programs-slides-2628)
  20. [Laws of Software Evolution (Deep Dive) & Software Aging (Slides 29–39)](#20-laws-of-software-evolution-deep-dive--software-aging-slides-2939)
  21. [Evolution of FOSS / FLOSS Systems (Slide 40)](#21-evolution-of-foss--floss-systems-slide-40)
  22. [Maintenance of COTS-Based Systems — CBS (Slides 41–43)](#22-maintenance-of-cots-based-systems--cbs-slides-4143)
- [Quick-Study Exam Cheat Sheet](#quick-study-exam-cheat-sheet)
- [Practice Quiz: Multiple-Choice Questions (20 MCQs)](#practice-quiz-multiple-choice-questions-20-mcqs)
- [Practice Quiz: True / False Questions (15 Questions)](#practice-quiz-true--false-questions-15-questions)

---

# Part I: Chapter 1 — Basic Concepts and Preliminaries (Slides 1–25)

## 1. Course & Chapter 1 Overview (Slides 1–2)

* **Slide 1 (Course Cover):** SWE 325 – Software Maintenance, taught by **Dr. Khaled Almakadmeh** at **The Hashemite University** (Department of Software Engineering), based on *Software Evolution and Maintenance: A Practitioner's Approach* by **Priyadarshi Tripathy & Kshirasagar Naik** (Wiley).
* **Slide 2 (Chapter Title):** **Chapter 1: Basic Concepts and Preliminaries** introduces the foundational vocabulary of software maintenance and evolution — distinguishing evolution from maintenance, summarizing Lehman's laws, introducing maintenance taxonomies and standards, and defining core engineering concepts (SCM, reengineering, legacy systems, impact analysis, refactoring, program comprehension, and software reuse).

---

## 2. Evolution Versus Maintenance (Slides 3–4)

Although the terms **evolution** and **maintenance** are frequently used interchangeably in industry and literature, there is an important **semantic difference** between them **(Slide 3)**.

### Key Perspectives from Researchers

| Researcher(s) | Software Maintenance | Software Evolution | Slide |
| :--- | :--- | :--- | :---: |
| **Lowell Jay Arthur** | *"Software maintenance means to **preserve from failure or decline**."* | *"Software evolution means a **continuous change from lesser, simpler, or worse state to a higher or better state**."* | Slide 3 |
| **Keith H. Bennett & Lie Xu** | Uses *"maintenance for **all post-delivery support**..."* | *"...and evolution to **those driven by changes in requirements**."* | Slide 3 |
| **General Process View** | A **set of planned activities** carried out deliberately on the software. | Concerns **whatever happens to a system over time** (both planned and unplanned growth/change). | Slide 4 |
| **Mehdi Jazayeri** *(written "Jazayer's" on slide)* | — | *"Over time what evolves is **not the software but our knowledge about a particular type of software**."* | Slide 4 |

> **Simple Explanation & Analogy:**  
> Think of a smartphone operating system (like Android or iOS):
> * **Maintenance** is like servicing your car so it doesn't break down — fixing security bugs, patching crashes, and keeping it running reliably (*preserving from failure or decline*).
> * **Evolution** is how Android 1.0 grew over a decade into Android 15 — adding split-screen, AI assistants, biometrics, and modern UI as user expectations and our engineering knowledge matured (*moving from a simpler state to a better state*).

---

## 3. Software Evolution, Lehman's Laws & FOSS Systems (Slides 5–8)

### Origins of Software Evolution Research (Slide 5)
* **1965 — Mark Halpern:** First used the term **evolution** to define the **dynamic growth of software**.
* **Meir M. Lehman & IBM Collaborators:** Pioneered the research field of software evolution and formulated a set of empirical observations called the **Laws of Evolution**.
* **Scope of Lehman's Studies:** Derived from studying **large-scale proprietary or Closed Source Systems (CSS)** — specifically what Lehman called **E-type systems**:
  > *"Monolithic systems produced by a team within an organization that solve a real-world problem and have human users."*

### Overview of Lehman's 8 Laws of Software Evolution (Slides 6–7)

*(Note: Chapter 1 introduces the 8 laws concisely on Slides 6–7; Chapter 2 dives much deeper into each law on Slides 29–39.)*

| # | Law Name | Chapter 1 Summary Definition | Slide |
| :-: | :--- | :--- | :---: |
| **1st** | **Continuing change** | A system will become progressively less satisfying to its user over time, unless it is continually adapted to meet new needs. | Slide 6 |
| **2nd** | **Increasing complexity** | A system will become progressively more complex, unless work is done to explicitly reduce the complexity. | Slide 6 |
| **3rd** | **Self-regulation** | The process of software evolution is self-regulating with respect to the distributions of the products and process artifacts that are produced. | Slide 6 |
| **4th** | **Conservation of organizational stability** | The average effective global activity rate on an evolving system does not change over time — i.e., the average amount of work that goes into each release is about the same. | Slide 6 |
| **5th** | **Conservation of familiarity** | The amount of new content in each successive release of a system tends to stay constant or decrease over time. | Slide 7 |
| **6th** | **Continuing growth** | The amount of functionality in a system will increase over time to please its users. | Slide 7 |
| **7th** | **Declining quality** | A system will be perceived as losing quality over time, unless its design is carefully maintained and adapted to new operational constraints. | Slide 7 |
| **8th** | **Feedback system** | Successfully evolving a software system requires recognition that the development process is a **multi-loop, multi-agent, multi-level** feedback system. | Slide 7 |

### Software Evolution in FOSS Systems (Slide 8)
Do Lehman's laws apply equally to open-source software? Researchers found notable differences:
* **Circa 1988 — Pirzada:** Pointed out differences between the evolution of the **Unix OS** and the proprietary systems studied by Lehman.
* **Circa 2000 — Godfrey & Tu:** Conducted an empirical study of **Free and Open-Source Software (FOSS)** evolution. They found that growth trends from **1994–1999** for the **FOSS Linux OS** *(printed as "Lunix" on the slide)* were **super-linear** (i.e., **greater than linear** — growing faster and faster instead of slowing down or staying constant).
* **Robles & Collaborators:** Concluded that **Lehman's Laws 3, 4, and 5 do NOT fit** large-scale FOSS systems such as Linux.
  * *Why?* In closed-source companies, team size and release work are constrained by corporate budgets and management (Laws 3–5). In huge FOSS communities like Linux, thousands of global volunteers and companies continuously join, causing super-linear growth that breaks Laws 3, 4, and 5!
* **Official Definition of FOSS (Slide 8):**
  > *"FOSS is made available to the public with either relaxed or non-existent intellectual property restrictions. The **free** emphasizes the freedom to modify and redistribute under the terms of the original license while **open** emphasizes the accessibility to the source code."*

---

## 4. Software Maintenance Classifications Overview (Slides 9–12)

### Why Software Maintenance Is Inevitable (Slide 9)
* There will **always be defects** in delivered software applications because defect removal and quality control are **not perfect**.
* Therefore, software maintenance is required to repair these defects (and support/evolve the system) after release.

### The Three Major Maintenance Taxonomies Introduced in Chapter 1

1. **Swanson's Intention-Based Classification (Slide 9) & ISO/IEC 14764 Update (Slide 10):**
   * **E. Burton Swanson** originally defined **3 types** of maintenance based on the **intent of the developer** toward the system:
     1. **Corrective**
     2. **Adaptive**
     3. **Perfective**
   * **ISO/IEC 14764** later updated Swanson's classification by introducing a **4th category**:
     4. **Preventive maintenance**
   * *Important Exam Note (Slide 10):* Some researchers and developers view **preventive maintenance as a subset of perfective maintenance**.

2. **Kitchenham's Activity-Based Classification (Slide 11):**
   * **Kitchenham** described maintenance modifications **hierarchically** based on the concept of **activity**:
     * **Activities to make corrections:** Performed when there are **discrepancies between expected behavior and actual behavior** of a system, to eliminate or reduce those discrepancies.
     * **Activities to make enhancements:** Performed to implement a change to the system, changing its behavior or implementation. Divided into **3 subcategories**:
       1. Enhancements that **change an existing requirement**.
       2. Enhancements that **add new system requirements**.
       3. Enhancements that **change the implementation but not the requirements**.

3. **Chapin et al.'s Evidence-Based Classification (Slide 12):**
   * **Chapin et al.** expanded Swanson's typology into an **evidence-based classification of 12 types** of software maintenance:
     1. **Training**
     2. **Consultive**
     3. **Evaluative** *(written "Evaluate" on Slide 12)*
     4. **Reformative**
     5. **Updative**
     6. **Groomative**
     7. **Preventive**
     8. **Performance**
     9. **Adaptive**
     10. **Reductive**
     11. **Corrective**
     12. **Enhancive**

*(All three taxonomies are explained in full detail in Chapter 2, Slides 4–18.)*

---

## 5. Software Maintenance Standards: IEEE/EIA 1219 & ISO/IEC 14764 (Slide 13)

Two international standards define structured processes for performing software maintenance:

| Standard | Nature of Process | Ordered Phases / Activities |
| :--- | :--- | :--- |
| **IEEE/EIA 1219** | Organizes maintenance into **7 sequential phases** | 1. **Problem identification**<br>2. **Analysis**<br>3. **Design**<br>4. **Implementation**<br>5. **System test**<br>6. **Acceptance test**<br>7. **Delivery** |
| **ISO/IEC 14764** | Describes maintenance as an **iterative process** comprising **6 activities** | 1. **Process implementation**<br>2. **Problem and modification analysis**<br>3. **Modification implementation**<br>4. **Maintenance review/acceptance**<br>5. **Migration**<br>6. **Retirement** |

> **How to Remember the Difference:**  
> * **IEEE/EIA 1219 (7 phases)** looks like a mini-waterfall lifecycle for a single change (Identify → Analyze → Design → Implement → System Test → Acceptance Test → Deliver).  
> * **ISO/IEC 14764 (6 activities)** is **iterative** and covers the **full post-delivery lifecycle**, starting with setting up the maintenance process (`Process implementation`) and ending with moving platforms (`Migration`) and shutting the system down (`Retirement`).

---

## 6. Software Configuration Management — SCM (Slide 14)

* **Definition:** **SCM** is the discipline of **managing and controlling change** in the evolution of a software system.
* **Core Goal:** Ensures that released software is **not contaminated by uncontrolled or unapproved changes**.
* **The 4 Elements of an SCM System** (each addressing a distinct user need):
  1. **Identification of software configurations** — Naming, labeling, and versioning every configuration item (source files, docs, libraries) and defining baselines.
  2. **Control of software configurations** — Formal change control (change requests, review boards, approvals) before any modification enters a baseline.
  3. **Auditing software configurations** — Verifying that the built/released product matches its specifications, baselines, and authorized changes.
  4. **Accounting software configuration status** — Recording and reporting the history and current status of every change request and configuration item (*who changed what, when, and why*).

> **Real-Life Example:** Git + GitHub Pull Requests + CI Checks + Release Tags implement SCM in practice: files/commits are *identified*, protected branches with code reviews enforce *control*, release verification checklists perform *auditing*, and commit logs / issue trackers provide *status accounting*.

---

## 7. Reengineering (Slides 15–16)

### What Is Reengineering? (Slide 15)
* Done to transform an existing **"lesser or simpler"** system into a new **"better"** system.
* Involves the **examination, analysis, and restructuring** of an existing software system to reconstitute it in a new form, and the subsequent implementation of the new form.
* **Chikofsky & Cross II Definition:**
  > *"The examination and alteration of a subject system to reconstitute it in a new form and the subsequent implementation of the new form."*

### Jacobson & Lindstrom's Reengineering Formula (Slide 16)

$$\text{Reengineering} = \text{Reverse engineering} + \Delta + \text{Forward engineering}$$

* **1. Reverse Engineering:** Defining a **more abstract and easier-to-understand representation** of the existing system (e.g., extracting UML diagrams or design specs from old code).
  * **Crucial rule:** The core of reverse engineering is **examination, NOT change** — it does **not** modify the software under examination.
* **2. $\Delta$ (Delta):** Captures **alteration** — the actual **change** made to the system's design, architecture, or requirements.
* **3. Forward Engineering:** The traditional process of moving from **high-level abstraction and logical, implementation-independent designs** down to the **physical implementation** of the system (writing/building the new code).

> **Real-Life Example:** Suppose a bank has a 25-year-old COBOL payroll program with no documentation.
> 1. **Reverse engineering:** Engineers read the COBOL code and reconstruct its business rules and design diagrams *(code is untouched)*.
> 2. **$\Delta$ (Alteration):** They redesign the architecture to support cloud databases and mobile payslips.
> 3. **Forward engineering:** They implement the new design cleanly in Java/Spring Boot.

---

## 8. Legacy Systems & Management Options (Slides 17–18)

### What Is a Legacy System? (Slide 17)
* An **old system that is valuable** to the company that often developed and owns it.
* Represents the **phase-out stage** of the software evolution model of **Rajlich and Bennett** *(spelled "Bennet" on the slide)*.
* **Key Definitions:**
  * **Bennett:** *"Large software systems that we **don't know how to cope with** but that are **vital to our organization**."*
  * **Brodie & Stonebraker:** *"Any information system that **significantly resists modification and evolution** to meet new and constantly changing business requirements."*

### The 6 Typical Management Options for Legacy Systems (Slide 18)

| # | Option | Definition (Slide 18) | When It Makes Sense |
| :-: | :--- | :--- | :--- |
| **1** | **Freeze** | The organization decides **no further work** on the legacy system should be performed. | System is stable, rarely needs changes, and will be retired soon. |
| **2** | **Outsource** | Supporting the software is **not core business**, so it is outsourced to a specialist organization offering this service. | Company wants its internal engineers focused on new strategic products. |
| **3** | **Carry on maintenance** | Despite all the problems of support, the organization decides to **continue maintenance** for another period. | Replacement is too risky/expensive right now; system still works well enough. |
| **4** | **Discard and redevelop** | **Throw all the software away** and redevelop the application from scratch. | Legacy code is unsalvageable and business processes have changed completely. |
| **5** | **Wrap** | A **black-box modernization technique** — surrounds the legacy system with a software layer that **hides unwanted complexity** of existing data, individual programs, and application systems, and connects them to **new interfaces**. | Core legacy logic is reliable, and you only need modern APIs/UIs around it (e.g., putting a REST API in front of a mainframe). |
| **6** | **Migrate** | Moves an existing operational system to a **new platform**, **retaining the legacy system's functionality** while causing **minimal disruption** to the existing operational business environment. | Old hardware/OS is obsolete, but the software's business behavior must stay intact. |

---

## 9. Impact Analysis, Ripple Effect & Change Propagation (Slides 19–20)

### Impact Analysis (Slide 19)
* **Definition:** The task of **estimating the parts of the software that can be affected** if a proposed change request is made.
* **Two Classes of Impact Analysis Techniques:**
  1. **Traceability analysis:**
     * Identifies **high-level artifacts** — **requirements, design, code, and test cases** — related to the feature to be changed.
     * Constructs an **inter-artifact linking model** where each artifact at one level links to artifacts at other levels, helping locate pieces of design, code, and test cases that need maintenance.
  2. **Dependency (or source-code) analysis:**
     * Assesses the effects of a change on **semantic dependencies** (meaning/behavior dependencies) between program entities.
     * Achieved by identifying **syntactic dependencies** (e.g., function calls, shared variables, class inheritance) that may signal the presence of semantic dependencies.

### Two Related Practitioner Notions (Slide 20)
1. **Ripple Effect (Ripple Effect Analysis):**
   * Measures the **impact**, or **how likely it is**, that a change to a particular module may **cause problems in the rest of the program**.
   * Measuring ripple effect provides valuable knowledge about the system throughout its evolution.
2. **Change Propagation:**
   * The activity that **ensures a change made in one component is propagated properly throughout the entire system** (updating all dependent components so nothing breaks or becomes inconsistent).

> **Simple Distinction:**
> * **Impact Analysis** asks: *"If I change X, what else might be affected?"*
> * **Ripple Effect** measures: *"How big/likely is the chain reaction of bugs if I change module X?"*
> * **Change Propagation** performs the action: *"Now that I changed X, let me properly update Y and Z so everything stays consistent."*

---

## 10. Refactoring (Slide 21)

* **Definition:** The process of making a change to the **internal structure** of software to make it **easier to understand** and **cheaper to modify** **without changing its observable behavior**.
* **Key Relationship:** Refactoring is the **object-oriented equivalent of restructuring**.
* **How It Is Achieved:**
  * Removing duplicate code
  * Simplification
  * Making code easier to understand
  * Helping find defects
  * Adding flexibility so developers can program faster
* **Two Essential Aspects of Refactoring (Slide 21):**
  1. **Preserve "observable behavior"** of the software system — verified through **regression testing**.
  2. **Improve the internal structure** of the software system — which directly improves **maintainability**.

> **Real-Life Example:** Splitting a 400-line `calculateInvoice()` method into 4 clean, well-named helper methods (`computeSubtotal()`, `applyDiscount()`, `calculateTax()`, `formatReceipt()`). The user gets the **exact same invoice output** (verified by regression tests), but the code is now much cleaner to read and maintain.

---

## 11. Program Comprehension (Slide 22)

* **Definition:** Program understanding or comprehension is:
  > *"The task of **building mental models** of an underlying software system at **various abstraction levels**, ranging from models of the **code itself** to ones of the **underlying application domain**, for software maintenance, evolution, and re-engineering purposes."*
* **Core Focus:** Deals with the **cognitive processes** involved in constructing a mental model of the program.
* **The Hypothesis-Driven Understanding Cycle:**
  * A common element of cognitive models is **generating hypotheses** and investigating whether they **hold or must be rejected**.
  * Hypotheses allow developers to understand code **incrementally**:
    1. Gain some initial understanding of the code.
    2. **Form a hypothesis** (e.g., *"I think this function sorts orders by date before billing"*).
    3. **Verify or reject it** by reading the code.
    4. **Continuously repeat** — formulating new hypotheses and verifying them to understand more code in increasing detail.

---

## 12. Software Reuse & Reusability (Slides 23–25)

### Vision & Early Reuse Research (Slide 23)
* Goal: Developing an industry of **reusable source-code software components** and industrializing application production from **off-the-shelf components**.
* **Two Significant Early Reuse Research Developments:**
  1. **Program families:** Sets of programs whose **common properties are so extensive** that it becomes advantageous to study their **common properties before analyzing individual differences** (e.g., a family of payroll systems for different countries).
  2. **Domain analysis:** The activity of **identifying objects and operations** of a class of similar systems in a particular problem domain (e.g., identifying common objects like `Account`, `Transaction`, `Customer` across all banking systems).

### Definition & Capers Jones' 4 Types of Reusable Artifacts (Slide 24)
* **Software Reuse Definition:** Using **existing artifacts** or **software knowledge** during the construction of a new software system.
  * *Reusable assets* = either **reusable artifacts** OR **software knowledge**.
* **Capers Jones' 4 Types of Reusable Artifacts:**
  1. **Data reuse:** Involves **standardization of data formats** (e.g., JSON, XML, ISO date formats, standardized schemas).
  2. **Architectural reuse:** Standardizing a set of **design and programming conventions** dealing with the **logical organization** of software (e.g., MVC, Microservices, Layered architecture).
  3. **Design reuse:** Reusing designs for **common business applications** (e.g., design patterns, standard shopping-cart workflows).
  4. **Program reuse:** Deals with **reusing executable code** (e.g., libraries, packages, compiled components).

### Reusability & The 7 Characteristics of a Reusable Component (Slide 25)
* **Reusability Definition:** A property of a software asset that indicates the **degree to which it can be reused**.
* For a software component to be reusable, it must exhibit these **7 characteristics**:

| # | Characteristic | Definition (Slide 25) |
| :-: | :--- | :--- |
| **1** | **Environmental independence** | Components can be reused **irrespective of the environment** from which they were originally captured. |
| **2** | **High cohesion** | Components implement a **single operation** or a **set of closely related operations**. |
| **3** | **Loose coupling** | Components have **minimal links (dependencies)** to other components. |
| **4** | **Adaptability** | Components can be **customized** to fit a range of similar situations. |
| **5** | **Understandability** | Components are easily understood so users can **quickly interpret their functionality**. |
| **6** | **Reliability** | Components are **error-free**. |
| **7** | **Portability** | Components are **not restricted** in terms of the **software or hardware environment** they operate in. |

---

# Part II: Chapter 2 — Taxonomy of Software Maintenance and Evolution (Slides 1–43)

## 13. Introduction & The Maintenance "Iceberg" (Slides 1–3)

* **Slides 1–2:** SWE 325 – Software Maintenance (Dr. Khaled Almakadmeh) — **Chapter 2: Taxonomy of Software Maintenance and Evolution**.
* **Slide 3 — Historical Context & Broad Definition:**
  * **Circa 1972 — R. G. Canning:** Published his landmark article ***"The Maintenance 'Iceberg'"*** discussing the massive, often hidden problems and costs of software maintenance.
  * **The Narrow View (Historically):** Practitioners viewed maintenance narrowly as only **correcting errors** and **enhancing functionalities** of software.
  * **ISO/IEC 14764 Standard Definition (The Broad View):**
    > *"...the **totality of activities** required to provide **cost-effective support** to a software system. Activities are performed during the **pre-delivery stage** as well as the **post-delivery stage**."*
    * **Pre-delivery activities:** **Planning for post-delivery operations** (e.g., designing for maintainability, preparing support infrastructure and maintenance plans *before* release).
    * **Post-delivery activities:** **Changing software**, **providing training**, and **operating a help desk**.

> **Why "Iceberg"?** Just like an iceberg where 90% of its mass sits hidden underwater, most people only see initial software development (above water), while the massive long-term cost and effort of maintenance (below water) dominates the software lifecycle!

---

## 14. Intention-Based Classification of Software Maintenance (Slides 4–8)

This taxonomy classifies maintenance by **why** the developer is making the change (**4 groups — Slide 4**):

### 1. Corrective Maintenance (Slides 4–5)
* **Purpose:** Correct **failures** — specifically **processing failures** and **performance failures**.
  * *Example of processing failure:* A program producing a **wrong output**.
* **Process:** Includes **isolation and correction of defective elements** in the software (e.g., fixing a program that **aborts/crashes** or produces **incorrect results**).
* **Nature:** It is a **reactive process** — performed **after** detecting defects in the system.

### 2. Adaptive Maintenance (Slides 4, 6)
* **Purpose:** Enable the system to **adapt to changes in its data environment or processing environment**.
* Modifies software to **properly interface** with a changing or changed environment.
* Includes system **changes, additions, deletions, modifications, extensions, and enhancements** to meet the evolving needs of the operating environment.
* **3 Slide Examples (Slide 6):**
  1. Changing the system to support a **new hardware configuration**.
  2. Converting the system from **batch to on-line operation**.
  3. Changing the system to be **compatible with other applications**.

### 3. Perfective Maintenance (Slides 4, 7)
* **Purpose:** Make a variety of improvements in three areas: **user experience**, **processing efficiency**, and **maintainability**.
* **3 Slide Examples (Slide 7):**
  1. Making program outputs **more readable** → better **user experience**.
  2. Modifying the program to make it **faster** → increased **processing efficiency**.
  3. **Restructuring** the program to improve its readability → increased **maintainability**.
* **Typical Activities:** Restructuring code, creating and updating documentation, and tuning the system to improve performance.
* **Exam Note (Slide 7):** Also called **"reengineering"**.

### 4. Preventive Maintenance (Slides 4, 8)
* **Purpose:** **Prevent problems from occurring** by modifying software products *before* failures happen (proactive, unlike corrective!).
* **Where Most Used:** Very often performed on **safety-critical** and **high-availability** software systems (e.g., aviation, medical devices, banking servers).
* **Software Rejuvenation (Slide 8):**
  * A preventive maintenance measure to **prevent, or at least postpone, failures (crashes)** caused by continuously running a software system (e.g., memory leaks or resource exhaustion).
  * **How it works:** Occasionally **terminating** an application/system, **cleaning its internal state**, and **restarting** it.
  * **Trade-off:** Rejuvenation may **slightly increase planned downtime**, **however**, it **prevents more severe, unplanned failures**.

### Summary Comparison of the 4 Intention-Based Types

| Type | Proactive or Reactive? | Primary Trigger / Goal | Classic Example |
| :--- | :---: | :--- | :--- |
| **Corrective** | **Reactive** | Processing or performance failure already detected | Fixing a bug that crashes the app or prints wrong totals |
| **Adaptive** | Reactive/External | Change in **data or processing environment** | Supporting new hardware, OS upgrade, batch → online |
| **Perfective** | **Proactive** | Improve **UX, processing efficiency, or maintainability** | Speeding up queries, updating docs, restructuring code |
| **Preventive** | **Proactive** | **Prevent future problems** before they happen | **Software rejuvenation** (periodic clean restart), fixing latent risks |

---

## 15. Activity-Based Classification — Kitchenham et al. (Slide 9)

**Kitchenham et al.** organize maintenance modification activities into **2 main categories** (based on *what activity* is performed rather than developer intention):

1. **Corrections:**
   * Activities designed to **fix defects** in the system.
   * A **defect** is defined as a **discrepancy between the expected behavior and the actual behavior** of the system.
2. **Enhancements:**
   * Activities designed to **effect changes** to the system. Divided into **3 subcategories**:
     * **Subcategory 1:** Enhancement activities that **modify some of the existing requirements** implemented by the system.
     * **Subcategory 2:** Enhancement activities that **add new system requirements**.
     * **Subcategory 3:** Enhancement activities that **modify the implementation without changing the requirements** implemented by the system (e.g., refactoring, performance optimization).

---

## 16. Evidence-Based Classification — Chapin et al. (Slides 10–18)

Why did Chapin et al. create an **evidence-based** taxonomy? Because developer *intent* is subjective and hard to verify objectively! Instead, Chapin et al. classify maintenance by looking at **objective evidence** of what actually changed.

### Core Principle & Clustering Criteria (Slide 10)
* **12 types** of maintenance activities grouped into **4 clusters**.
* Clustering is based on modifications performed, detected, or observed on **four aspects** of the system being maintained *(Slide 10 explicitly lists the first three bullets, and Slide 11/18 shows all four clusters including business rules/functionality)*:
  1. **The whole software** *(whether software changed at all → Support interface)*
  2. **The external documentation** *(Documentation cluster)*
  3. **The properties of the program code** *(Software properties cluster)*
  4. **The business rules / functionality** *(Business rules cluster)*
* **How Evidence Is Gathered:** By **comparing the appropriate portions of the software BEFORE the activity** with the **appropriate parts AFTER the execution of the activity**.

### The 4 Clusters & 12 Types Hierarchy (Slide 11)

Arranged from **Low Impact** (bottom) to **High Impact** (top) on the software:

```mermaid
flowchart LR
    C["Cluster"] --> BR["Business rules<br/>(Highest Software Impact)"]
    C --> SP["Software properties"]
    C --> DOC["Documentation"]
    C --> SI["Support interface<br/>(Lowest Software Impact)"]

    BR --> BR1["Enhancive"]
    BR --> BR2["Corrective"]
    BR --> BR3["Reductive"]

    SP --> SP1["Adaptive"]
    SP --> SP2["Performance"]
    SP --> SP3["Preventive"]
    SP --> SP4["Groomative"]

    DOC --> D1["Updative"]
    DOC --> D2["Reformative"]

    SI --> S1["Evaluative"]
    SI --> S2["Consultive"]
    SI --> S3["Training"]
```

### Detailed Definitions of All 12 Types (Slides 12–15)

#### Cluster 1: Support Interface *(No change to software)* — Slide 12
1. **Training:** Training stakeholders about the implementation of the system.
2. **Consultive:** Estimating cost and length of time for maintenance work; running a help desk; assisting customers in preparing maintenance work requests; sharing expert knowledge about available resources and the system with others in the organization to improve efficiency.
3. **Evaluative:** Reviewing program code and documentation; examining the **ripple effect** of a proposed change; designing and executing tests; examining programming support provided by the operating system; finding required data and debugging.

#### Cluster 2: Documentation *(Software changed, source code NOT changed)* — Slide 13
4. **Reformative:** Improving the **readability** of documentation; making documentation consistent with other changes in the system; preparing training materials; adding entries to a **data dictionary**.
5. **Updative:** Substituting **out-of-date documentation with up-to-date documentation**; creating semi-formal models (e.g., **UML**) to document current program code; updating documentation with **test plans**.

#### Cluster 3: Software Properties *(Source code changed, function NOT changed)* — Slides 13–14
6. **Groomative** *(Slide 13)*: Substituting components and algorithms with **more efficient and simpler ones**; modifying conventions for **naming data**; changing **access authorizations**; **compiling source code**; **doing backups**.
7. **Preventive** *(Slide 14)*: Enhancing **maintainability** and establishing a base for making a **future transition to an emerging technology**.
8. **Performance** *(Slide 14)*: Activities producing results that **impact the user** — improving **system uptime** and replacing components/algorithms with **faster ones**.
9. **Adaptive** *(Slide 14)*: **Porting** the software to a different execution platform and increasing the utilization of **COTS components**.

#### Cluster 4: Business Rules *(Source code AND function changed)* — Slide 15
10. **Reductive:** Dropping some data generated for the customer; **decreasing** the amount of data input to the system; **decreasing** the amount of data produced by the system.
11. **Corrective:** **Correcting identified bugs**; adding **defensive programming** strategies; modifying how **exceptions are handled**.
12. **Enhancive:** Adding and modifying **business rules** to enhance the system's functionality available to the customer; adding **new data flows** into or out of the software.

---

### Table 2.2: Impact of the 12 Maintenance Types (Slides 16–17)

**Two Impact Dimensions (Slide 16):**
1. **First Dimension — Impact on Business:** The customer's ability to perform its business function while continuing to use the system. Shown by the **number of diamonds (`◇`)** from Low to High.
2. **Second Dimension — Impact on Software:** Arranged vertically from **top (Low impact)** to **bottom (High impact)**.

*(Exact reproduction of Table 2.2 from Slide 17 — © 2001 John Wiley)*

| Impact on Software | Cluster | Maintenance Type | Impact on Business (`Low ← → High`) | Diamond Count |
| :---: | :--- | :--- | :--- | :---: |
| **Low** ↓ | **Support interface** | **Training** | `◇ ◇ ◇ ◇ ◇` | **5** |
| | *Support interface* | **Consultive** | `◇ ◇ ◇ ◇` | **4** |
| | *Support interface* | **Evaluative** | `◇ ◇` | **2** |
| | **Documentation** | **Reformative** | `◇ ◇` | **2** |
| | *Documentation* | **Updative** | `◇ ◇` | **2** |
| | **Software properties** | **Groomative** | `◇ ◇` | **2** |
| | *Software properties* | **Preventive** | `◇ ◇ ◇` | **3** |
| | *Software properties* | **Performance** | `◇ ◇ ◇` | **3** |
| | *Software properties* | **Adaptive** | `◇ ◇` | **2** |
| | **Business rules** | **Reductive** | `◇` | **1** |
| | *Business rules* | **Corrective** | `◇ ◇ ◇` | **3** |
| **High** ↓ | *Business rules* | **Enhancive** | `◇ ◇ ◇ ◇ ◇ ◇` | **6** |

> **Exam Insight from Table 2.2:**
> * **Highest impact on BOTH software & business:** **Enhancive** (bottom row + **6 diamonds**).
> * **Lowest impact on software, yet VERY HIGH impact on business:** **Training** (top row + **5 diamonds**) and **Consultive** (**4 diamonds**)! Even though you don't touch a line of code, training employees heavily affects their ability to perform business functions.
> * **Lowest impact on business:** **Reductive** (**1 diamond**).

---

### Evidence-Based Decision Tree: Classifying a Maintenance Activity (Slide 18)

**Notes from the Slide 18 Diagram:**
* Types are read from **left to right, bottom to top** within each cluster.
* Questions correspond to the decision criteria; **italics** show the type name when the decision is `'Yes'`.
* `"cc"` means **"change to code"**.
* **`*` indicates the default type** in each cluster (if none of the lower types in the cluster apply):
  * Support interface default: **Evaluative\*** (`A-3`)
  * Documentation default: **Updative\*** (`B-2`)
  * Software properties default: **Adaptive\*** (`C-4`)
  * Business rules default: **Enhancive\*** (`D-3`)

```mermaid
flowchart LR
    QA{"A: Was software<br/>changed?"}
    QB{"B: Was source code<br/>changed?"}
    QC{"C: Was function<br/>changed?"}

    SI["Support interface<br/>A-3: Evaluative*<br/>A-2: Consultive<br/>A-1: Training"]
    DOC["Documentation<br/>B-2: Updative*<br/>B-1: Reformative"]
    SP["Software properties<br/>C-4: Adaptive*<br/>C-3: Performance<br/>C-2: Preventive<br/>C-1: Groomative"]
    BR["Business rules<br/>D-3: Enhancive*<br/>D-2: Corrective<br/>D-1: Reductive"]

    QA -- "No" --> SI
    QA -- "Yes" --> QB
    QB -- "No" --> DOC
    QB -- "Yes" --> QC
    QC -- "No" --> SP
    QC -- "Yes" --> BR
```

> **How to Use This Decision Tree in an Exam:**  
> Ask the 3 binary questions in order:
> 1. **Did the software (including docs/code) change?** → If **No**, it's **Support interface** (Training / Consultive / Evaluative*).
> 2. **Did the source code change?** → If **No** (only docs changed), it's **Documentation** (Reformative / Updative*).
> 3. **Did the system's functionality / business rules change?** → If **No**, it's **Software properties** (Groomative / Preventive / Performance / Adaptive*); if **Yes**, it's **Business rules** (Reductive / Corrective / Enhancive*).

---

## 17. Software Maintenance Process — The 4-Dimension Model (Slides 19–23)

Software maintenance is not just editing code; it sits at the intersection of **4 interacting dimensions** **(Slide 19)**:

```mermaid
flowchart TD
    MP["Maintained Product<br/>• Product<br/>• Product upgrade<br/>• Artifact"] --> PROC(("Maintenance<br/>Process"))
    MT["Maintenance Types<br/>• Activity<br/>• Investigation activity<br/>• Modification activity<br/>• Management activity<br/>• QA activity<br/>• Resources"] --> PROC
    PW["Peopleware<br/>• Client organization<br/>• Maintenance organization<br/>• Human resource"] --> PROC
    MOP["Maintenance Organization Processes<br/>• Service level agreement (SLA)<br/>• Maintenance management<br/>• Change Control<br/>• Configuration management<br/>• Management event<br/>• Investigation report"] --> PROC
```

### Dimension 1: Maintained Product (Slide 20)
Characterized by **3 concepts**:
1. **Product:** A coherent collection of several different artifacts. **Source code** is the key component of a software product.
2. **Product upgrade:**
   * A **Baseline** is an arrangement of related entities that make up a particular software configuration.
   * Any change or upgrade relates to a specific **baseline**.
   * An upgrade can produce: a **new version** of the system, a **patch code** for an object, or even a **notice explaining a restriction** on using the system.
3. **Artifacts:** Various items used in designing/building the software product: **textual and graphical documents**, **component off-the-shelf (COTS) products**, and **object code components**.

* **5 Key Elements of the Maintained Product:** **size**, **age**, **application type**, **composition**, and **quality**.

### Dimension 2: Maintenance Types — 4 Activity Categories (Slide 21)
Four types of maintenance activities are defined:
1. **Investigation activity:** Evaluate the **impact** of making a certain change to the system.
2. **Modification activity:** **Change the system's implementation**.
3. **Management activity:** Relate to **configuration control** of the maintained system or **management of the maintenance process**.
4. **Quality assurance (QA) activity:** Ensure that modifications performed on a system **do not damage the integrity** of the system.

### Dimension 3: Maintenance Organization Processes (Slide 22)
Two levels of maintenance processes are followed within a maintenance organization:
1. **Individual-level maintenance processes:** Followed by **maintenance personnel** to implement a **specific change request** (e.g., how one developer investigates, codes, and tests a bug fix).
2. **Organization-level process:** Followed to **manage change requests** coming from maintenance personnel, users, and customers/clients (e.g., SLAs, change control boards, configuration management, investigation reports, management events).

### Dimension 4: Peopleware (Slide 23)
Software production and maintenance are **human-intensive activities** — the human element cannot be ignored. Three people-centric concepts:
1. **Maintenance organization:** The organization that **maintains** the product(s).
2. **Client organization:** The organization that **uses** the maintained system.
3. **Human resource:** Includes **personnel from BOTH** the maintenance organization and the client organization.

---

## 18. Evolution of Software Systems & Two Study Approaches (Slides 24–25)

### Historical Overview (Slide 24)
* **Circa 1965 — Mark I. Halpern:** Used the term *evolution* to define the dynamic growth of software.
* **1980s:** The field attracted major attention after **Meir M. Lehman** proposed **eight broad principles** about how certain software systems evolve.
* **Bennett & Rajlich:** Researched the term *"software evolution"* and found **no widely accepted definition**.
* Some researchers and practitioners simply use **software evolution** as a **substitute** for **software maintenance**.

### Two Broad, Complementary Approaches to Studying Software Evolution (Slide 25)

| Approach | Core Question | Viewpoint | Goal & Focus |
| :--- | :---: | :---: | :--- |
| **Explanatory** | **What / Why?** | **Scientific viewpoint** | Explains the **causes** of software evolution, the **processes used**, and the **effects** of software evolution. |
| **Process Improvement** | **How?** | **Engineering viewpoint** | **Manages the effects** of software evolution by developing better **methods and tools** — namely **design, maintenance, refactoring, and reengineering**. |

> **Simple Way to Remember:**  
> * **Explanatory (Science):** *"Why does software get more complex over time?"* (Understanding the phenomenon — like Lehman's Laws.)  
> * **Process Improvement (Engineering):** *"How do we build better tools and refactoring techniques to control that complexity?"* (Solving the practical problem.)

---

## 19. SPE Taxonomy: S-Type, P-Type, and E-Type Programs (Slides 26–28)

### Origin of the SPE Scheme (Slide 26)
* **Circa 1980 — Meir M. Lehman** proposed the **SPE classification scheme** to explain how programs vary in their **evolutionary characteristics**.
* **Key Observation:** There is a fundamental difference between software developed to meet a **fixed set of requirements** vs. software developed to solve a **real-world problem that changes with time**.
* Leads to 3 program types: **S (Specified)**, **P (Problem)**, and **E (Evolving)**.

### Comparing S-Type, P-Type, and E-Type Programs (Slide 27)

| Type | Full Name | Core Characteristics (Slide 27) | Real-World Example |
| :---: | :--- | :--- | :--- |
| **S-type** | **Specified** | All functional and non-functional properties important to stakeholders are **formally and completely defined**. **Correctness with respect to the formal specification is the ONLY criterion of acceptability.** | A mathematical matrix-inversion routine or a binary search algorithm (problem spec never changes). |
| **P-type** | **Problem** | Based on a **practical abstraction** of the problem rather than a completely defined formal specification. Changes do **not** create a new solution to a new problem — rather, they are a **modification of the old solution to better fit the existing problem**. | A **chess-playing program** (the rules of chess are fixed, but you cannot enumerate every possible board state, so you refine heuristics to better fit the same problem). |
| **E-type** | **Evolving** | Embedded in the **real world**, and **changes as the world does**. | Banking systems, university portals, operating systems, e-commerce platforms. |

### The Two Defining Characteristics of E-Type Programs (Slide 28)
1. **First characteristic:** The **outcome of executing the program is not definitely predictable**.
2. **Second characteristic:** **Program execution changes its operational domain**, so the evolution process is viewed as a **feedback system**.

### E-Type Program Evolution Feedback Loop (Slide 28 Diagram)

```mermaid
flowchart LR
    EXO["Exogenous change<br/>(External world forces)"] --> DOM

    subgraph DOM["Program Domain (Real World)"]
        PC["Program concept"]
        OP["Operational program"]
    end

    PC --> B["Bounding"]
    B --> S1["Development Step 1"]
    S1 --> S2["Development Step 2"]
    S2 --> S3["Development Step 3"]
    S3 -.-> Si1["Development Step i - 1"]
    Si1 --> Si["Development Step i"]
    Si --> PRG["Program"]
    PRG --> OP
    OP -. "Continuous Feedback Loop<br/>(Execution alters domain)" .-> PC
```

> **Why Does Execution Change the Domain?** Think of Uber or a university course-registration portal: once you deploy the software into the real world (`Operational program`), users change how they behave because the software exists! That behavior creates new expectations and external pressures (`Exogenous change`), which alters the `Program domain` and forces a new development cycle.

---

## 20. Laws of Software Evolution (Deep Dive) & Software Aging (Slides 29–39)

### Background & Why They Are Called "Laws" (Slide 29)
* Lehman's laws evolved from **3 laws in 1974** to **8 laws by 1997**.
* Derived from empirical studies of **large-scale proprietary / Closed Source Systems (CSS)** — specifically **E-type systems**:
  > *"Monolithic systems produced by a team within an organization that solve a real-world problem and have human users."*
* **Why the term "laws"?** Because the observed phenomena were **beyond the influence of managers and developers** (they behaved like natural organizational/systemic forces rather than optional guidelines).

### Table 2.5: Summary of Lehman's 8 Laws with Exact Years (Slide 30)

*(Adapted from Lehman et al. [35], © 1997 IEEE)*

| Law | Name & Year | Brief Description (Exact Table 2.5) |
| :-: | :--- | :--- |
| **I** | **Continuing change (1974)** | E-type programs must be continually adapted, else they become progressively less satisfactory. |
| **II** | **Increasing complexity (1974)** | As an E-type program evolves, its complexity increases unless work is done to maintain or reduce it. |
| **III** | **Self regulation (1974)** | The evolution process of E-type programs is self regulating, with the time distribution of measures of processes and products being close to normal. |
| **IV** | **Conservation of organizational stability (1978)** | The average effective global activity rate in an evolving E-type program is invariant over the product's lifetime. |
| **V** | **Conservation of familiarity (1978)** | The average content of successive releases is constant during the life-cycle of an evolving E-type program. |
| **VI** | **Continuing growth (1991)** | To maintain user satisfaction with the program over its lifetime, the functional content of an E-type program must be continually increased. |
| **VII** | **Declining quality (1996)** | An E-type program is perceived by its stakeholders to have declining quality if it is not maintained and adapted to its environment. |
| **VIII** | **Feedback system (1971–1996)** | The evolution processes in E-type programs constitute multi-agent, multi-level, multi-loop feedback systems. |

---

### Deep Dive into Each of the 8 Laws (Slides 31–39)

#### Law I: Continuing Change (Slide 31)
* **Statement:** E-type programs must be continually adapted; else they become progressively less satisfactory.
* **Mechanism (4-Step Cycle):**
  1. Many **assumptions** are embedded in an E-type program; a subset of them is complete and valid at the initial release.
  2. As the application's environment changes (e.g., growing number of **sophisticated users**), more assumptions become **invalid** → **new requirements** and **new change requests** emerge.
  3. When the updated, modified program is reintroduced into the operational domain, it satisfies user needs **for a while**.
  4. More changes occur in the operational environment → additional user needs & change requests arise → cycle repeats indefinitely.

#### Law II: Increasing Complexity (Slide 32)
* **Statement:** As an E-type program evolves, its complexity increases unless work is done to maintain or reduce it.
* **Why it happens:** Imposing change after change adds more **objects, modules, and sub-systems**, which causes **product quality to decline** unless explicit work arrests the decline.
* **The Only Solution (Slide 32):** Invest in **preventive maintenance** — spending time to **improve the structure** of the software **without adding to its functionality** (e.g., refactoring/restructuring).

#### Law III: Self Regulation (Slide 33)
* **Statement:** The evolution process of E-type programs is self-regulating, with the time distribution of measures of processes and products being **close to normal** (normal distribution).
* **Observed Invariance:** Attributes such as **size**, **time between releases**, and **number of reported faults** are approximately invariant from release to release.
* **Mechanism:** Different groups inside a large organization apply **constraining information controls** (slowing down when bugs/backlog spike) and **reinforcing information controls** (pushing harder when behind goals), influenced by past and present performance indicators.
* This balances resource usage as a **feedback-driven growth and stabilization mechanism**, forming a **self-controlled dynamic system** whose parameters follow a normal distribution due to countless largely independent implementation and managerial decisions.

#### Law IV: Conservation of Organizational Stability (Slide 34)
* **Statement:** The average effective global activity rate in an evolving E-type program is **invariant** over the product's lifetime.
* **Key Implication:** Most large software projects operate in a **"stationary" state** — changes in **resources or staffing** have **small effects on long-term evolution**.
* Even though management controls resource allocation and planning, as suggested by the **3rd Law**, program evolution is **essentially independent of management decisions alone** — lifecycle activities are governed by a wide spectrum of controls and feedback inputs.

#### Law V: Conservation of Familiarity (Slide 35)
* **Statement:** The average content of successive releases is **constant** during the lifecycle of an evolving E-type program.
* **Practical Warning:** One should **not pack too many features** into a new release without accounting for the need to **fix newly introduced faults** (if you cram too much into release $N$, release $N+1$ gets stuck fixing bugs and slowing down).
* **Human Factor:** Maintenance engineers must maintain the **same high level of understanding (familiarity)** of a new release even after more functionalities have been added to it.

#### Law VI: Continuing Growth (Slide 36)
* **Statement:** To maintain user satisfaction over its lifetime, the **functional content** of an E-type program must be **continually increased**.
* **Critical Exam Distinction — Law VI vs. Law I:**
  * **Law I (Continuing Change):** Captures the fact that the software's **operational domain undergoes continual changes** (driven partly by installation/operation of the system itself and partly by external forces) — forcing adaptation.
  * **Law VI (Continuing Growth):** Focuses specifically on **continually increasing functional content** (adding new features/capabilities) to keep users satisfied.

#### Law VII: Declining Quality & Software Entropy (Slide 37)
* **Statement:** An E-type program is **perceived by its stakeholders to have declining quality** if it is not maintained and adapted to its environment.
* Adaptations and extensions needed for a changing operational domain are very likely to **degrade performance** and **potentially inject more faults**.
* Interaction complexity between components increases and program structure deteriorates.
* **Software Entropy (Must-Know Exam Fact):**
  * The term for this **increase in complexity over time** is **entropy**.
  * Average rate of increase of software entropy: **1–3% per calendar year**.

#### Software Aging: 2 Types & 4 Symptoms (Slide 38)
Closely tied to Laws II and VII, software experiences **aging** across its lifecycle:

* **Two Types of Software Aging:**
  1. **Software process execution aging:** Manifests as **degradation in performance** or **transient failures** in **continuously running** software systems *(addressed by software rejuvenation from Ch. 2 Slide 8!)*.
  2. **Software product aging:** Manifests as **degradation of the quality of software code and documentation** due to **frequent changes**.

* **Four Symptoms of Software Aging:**
  1. **Pollution:** Many **unused modules or components** remain in the system that are not used to deliver business functions (dead/obsolete code cluttering the codebase).
  2. **Embedded knowledge:** Application-domain knowledge is **spread throughout the program code** such that it **cannot be precisely gathered from the documentation**.
  3. **Poor lexicon:** Component identifiers (variable, function, or module names) have **little lexical meaning** or **conflict with the commonly understood meaning** of the components they identify.
  4. **Coupling:** Programs and their components become linked by an **elaborate network of control flows and data flows**, making isolated changes dangerous and hard to trace.

#### Law VIII: Feedback System (Slide 39)
* **Statement:** The evolution processes in E-type programs constitute **multi-agent, multi-level, multi-loop feedback systems**.
* **Exact Breakdown of the 3 "Multi-" Terms:**
  1. **Multi-loop:** Means that evolution is an **iterative process** (multiple interacting feedback loops).
  2. **Multi-level:** Refers to the fact that it occurs in **more than one aspect of the software and its documentation** (e.g., code level, architecture level, process level, business level).
  3. **Multi-agent:** A computational/organizational system where **software agents** (and human/organizational actors) **cooperate and compete** to achieve individual or collective tasks; **feedback determines and constrains** how these agents communicate to change their behavior.

---

## 21. Evolution of FOSS / FLOSS Systems (Slide 40)

* **Origin:** The FOSS movement is attributed to **Richard M. Stallman**, who started the **GNU (OS) project**.
* **Alternative Acronym:** Also referred to as **FLOSS** — **Free/Libre/Open Source Software**.
* **Definition:** A class of software that is **both free software and open source**, made available to the public with **relaxed or non-existent intellectual property restrictions**:
  * **Free (Libre):** Emphasizes the **freedom to modify and redistribute** under the terms of the original license *(not necessarily zero price — "free as in freedom")*.
  * **Open:** Emphasizes **accessibility to the source code**.

---

## 22. Maintenance of COTS-Based Systems — CBS (Slides 41–43)

### What Is a COTS Component & Why Use Them? (Slide 41)
* **COTS (Commercial Off-The-Shelf) Component Definition:**
  > *"A **unit of composition** with **contractually specified interfaces** and **explicit context dependencies only**. A software component can be **deployed independently** and is **subject to composition by third parties**."*
* **4 Reasons COTS Usage Is Increasing in Modern Software Development:**
  1. **Significant gain in productivity** due to reusing commercial components.
  2. **Time to market decreases** (faster product delivery).
  3. **Expected high product quality**, assuming the COTS components have been well tested.
  4. **Efficient use of human resources**, freeing development personnel for other tasks.

### The Black-Box Maintenance Reality of CBS (Slide 42)
* **Black-box nature:** Prevents system integrators from **modifying the COTS components** themselves to better meet user requirements.
* **No visibility:** Integrators have **no visibility** into the internal details of the components, their evolution, or their maintenance.
* **What Code Do Integrators Actually Write & Maintain?** Only the integration code needed to combine COTS components into a system:
  1. **Tailoring and Wrapping** individual components.
  2. **Glue code** required to put the components together.

### Integration Mechanisms & 5 Reasons CBS Maintenance Is Difficult (Slide 43)

* **3 Key COTS Integration Terms:**
  1. **Wrapper:** A piece of code built to **isolate** underlying components from other components of the system (hides/adapts interfaces and protects the rest of the system from vendor quirks).
  2. **Glue:** A glue component provides the functionality to **combine different components** together (mediates data/control flow between components).
  3. **Tailoring:** The ability to **enhance the functionality of a component** by adding elements that enrich it with functionality not provided by the vendor — **WITHOUT modifying the source code of the component**.

* **5 Reasons Why Maintenance of COTS-Based Systems (CBS) Is Difficult:**
  1. **Frozen functionality** — You cannot change vendor features if they don't fit new user needs.
  2. **Incompatibility of upgrades** — A vendor upgrades one component and breaks your wrappers, glue code, or other components.
  3. **Trojan horses** — Hidden malicious or undocumented code inside black-box third-party binaries.
  4. **Unreliable COTS components** — Vendor bugs you cannot inspect or fix yourself.
  5. **Defective middleware** — Bugs or limitations in the underlying communication/integration middleware connecting the COTS components.

---

# Quick-Study Exam Cheat Sheet

### 1. Must-Know Researchers, Years & Contributions
| Researcher / Standard | Year / Ref | Key Contribution |
| :--- | :---: | :--- |
| **Mark I. Halpern** | ~1965 | First used the term **evolution** to define dynamic growth of software. |
| **R. G. Canning** | ~1972 | Landmark article ***"The Maintenance 'Iceberg'"*** on maintenance problems. |
| **E. Burton Swanson** | — | **3 maintenance types** based on developer intent: Corrective, Adaptive, Perfective. |
| **Meir M. Lehman** | 1974–1997 / ~1980 | **SPE Taxonomy** (~1980) & **8 Laws of Software Evolution** (3 in 1974 → 8 by 1997). |
| **Pirzada** | ~1988 | Noted differences between **Unix OS** evolution and Lehman's proprietary systems. |
| **Godfrey & Tu** | ~2000 | Empirical study of **Linux OS (1994–1999)** → **super-linear** growth. |
| **Robles et al.** | — | Concluded **Lehman's Laws 3, 4, and 5** do **NOT** fit large-scale FOSS (like Linux). |
| **Richard M. Stallman** | — | Credited with **FOSS/FLOSS** movement; started the **GNU OS** project. |
| **Lowell Jay Arthur** | — | Maintenance = preserve from failure/decline; Evolution = lesser/worse → higher/better state. |
| **Keith H. Bennett & Lie Xu** | — | Maintenance = all post-delivery support; Evolution = driven by changes in requirements. |
| **Mehdi Jazayeri** | — | What evolves over time is **our knowledge** about a particular type of software. |
| **Kitchenham et al.** | — | **Activity-based classification:** Corrections + Enhancements (3 subcategories). |
| **Chapin et al.** | 2001 (Wiley) | **Evidence-based classification:** **12 types** in **4 clusters** (Table 2.2 + Decision Tree). |
| **Chikofsky & Cross II** | — | Classic definition of **Reengineering** (examine, alter, reconstitute, implement). |
| **Jacobson & Lindstrom** | — | Formula: `Reengineering = Reverse engineering + Δ + Forward engineering`. |
| **Rajlich & Bennett** | — | Software evolution model where **legacy systems** sit in the **phase-out stage**. |
| **Brodie & Stonebraker** | — | Legacy system = information system that **significantly resists modification and evolution**. |
| **Capers Jones** | — | **4 types of reusable artifacts:** Data, Architectural, Design, Program reuse. |
| **IEEE/EIA 1219** | Standard | **7 maintenance phases** (Problem ID → Analysis → Design → Impl → System Test → Acceptance Test → Delivery). |
| **ISO/IEC 14764** | Standard | **6 iterative activities**; added **Preventive** maintenance; covers **pre-delivery & post-delivery**. |

### 2. High-Yield Exam Numbers & Facts
* **3 → 8:** Lehman's laws grew from **3 (1974)** to **8 (1997)** *(1974: I, II, III; 1978: IV, V; 1991: VI; 1996: VII; 1971–1996: VIII)*.
* **Laws 3, 4, 5:** The exact Lehman laws that do **NOT** fit large-scale **FOSS** systems (Robles et al.).
* **1–3% per calendar year:** Average increase rate of **software entropy** (Law VII).
* **4 SCM Elements:** Identification, Control, Auditing, Status Accounting.
* **6 Legacy Options:** Freeze, Outsource, Carry on maintenance, Discard & redevelop, Wrap, Migrate.
* **7 Reusability Characteristics:** Environmental independence, High cohesion, Loose coupling, Adaptability, Understandability, Reliability, Portability.
* **12 Chapin Types in 4 Clusters (Default `*` in each):**
  * Support interface (No software change): Training, Consultive, **Evaluative\***
  * Documentation (No code change): Reformative, **Updative\***
  * Software properties (No function change): Groomative, Preventive, Performance, **Adaptive\***
  * Business rules (Function changed): Reductive, Corrective, **Enhancive\***
* **4 Software Aging Symptoms:** Pollution, Embedded knowledge, Poor lexicon, Coupling.
* **5 CBS Maintenance Difficulties:** Frozen functionality, Incompatibility of upgrades, Trojan horses, Unreliable COTS components, Defective middleware.

---

# Practice Quiz: Multiple-Choice Questions (20 MCQs)

1. **According to Lowell Jay Arthur, software maintenance means:**
   - A) Moving from a simpler state to a better state
   - B) Preserving from failure or decline
   - C) All changes driven by new requirements
   - D) Replacing legacy hardware with cloud platforms

2. **Who stated: *"Over time what evolves is not the software but our knowledge about a particular type of software"*?**
   - A) Meir M. Lehman
   - B) E. Burton Swanson
   - C) Mehdi Jazayeri
   - D) Mark I. Halpern

3. **Godfrey and Tu (2000) found that the growth trend of the Linux OS (1994–1999) was:**
   - A) Sub-linear
   - B) Linear
   - C) Super-linear
   - D) Stationary

4. **According to Robles and collaborators, which of Lehman's laws do NOT fit large-scale FOSS systems like Linux?**
   - A) Laws 1, 2, and 6
   - B) Laws 3, 4, and 5
   - C) Laws 6, 7, and 8
   - D) Laws 1, 4, and 8

5. **Which standard introduced "Preventive maintenance" as a fourth category alongside Swanson's original three?**
   - A) IEEE/EIA 1219
   - B) IEEE 830
   - C) ISO/IEC 14764
   - D) ISO 9001

6. **How many phases does IEEE/EIA 1219 define for the software maintenance process, and how many iterative activities does ISO/IEC 14764 define?**
   - A) 6 phases; 7 activities
   - B) 7 phases; 6 activities
   - C) 5 phases; 8 activities
   - D) 4 phases; 6 activities

7. **In Jacobson and Lindstrom's formula `Reengineering = Reverse engineering + Δ + Forward engineering`, what is true about Reverse Engineering?**
   - A) It modifies the source code to remove bugs
   - B) It is a process of examination, not change
   - C) It deploys the physical system to a new platform
   - D) It is identical to software rejuvenation

8. **Which legacy-system management option is described as a "black-box modernization technique" that hides unwanted complexity behind a new layer?**
   - A) Migrate
   - B) Freeze
   - C) Wrap
   - D) Outsource

9. **Which impact analysis technique identifies high-level artifacts (requirements, design, code, test cases) through an inter-artifact linking model?**
   - A) Dependency analysis
   - B) Ripple effect analysis
   - C) Traceability analysis
   - D) Domain analysis

10. **What are the two core aspects of refactoring?**
    - A) Adding new features and updating documentation
    - B) Preserving observable behavior (via regression) and improving internal structure (maintainability)
    - C) Rewriting code in a new language and porting hardware
    - D) Deleting unused modules and restarting the server

11. **Which of the following is NOT one of Capers Jones' 4 types of reusable artifacts?**
    - A) Data reuse
    - B) Architectural reuse
    - C) Design reuse
    - D) Hardware reuse

12. **Who wrote the 1972 landmark article *"The Maintenance 'Iceberg'"*?**
    - A) R. G. Canning
    - B) E. Burton Swanson
    - C) Richard M. Stallman
    - D) Ned Chapin

13. **"Software rejuvenation" (periodically terminating, cleaning internal state, and restarting a continuously running system) is an example of:**
    - A) Corrective maintenance
    - B) Adaptive maintenance
    - C) Preventive maintenance
    - D) Reductive maintenance

14. **In Chapin et al.'s Evidence-Based Classification, if the software changed, the source code changed, and the functionality did NOT change, which cluster does the activity belong to?**
    - A) Support interface
    - B) Documentation
    - C) Software properties
    - D) Business rules

15. **In Chapin et al.'s Table 2.2, which maintenance type has the HIGHEST impact on business (6 diamonds) and the HIGHEST impact on software?**
    - A) Training
    - B) Corrective
    - C) Adaptive
    - D) Enhancive

16. **Which of the following is the DEFAULT type (`*`) in the "Documentation" cluster of Chapin et al.'s decision diagram?**
    - A) Reformative
    - B) Updative
    - C) Evaluative
    - D) Groomative

17. **In Lehman's SPE Taxonomy, a program where correctness with respect to a complete formal specification is the ONLY criterion of acceptability is:**
    - A) S-type
    - B) P-type
    - C) E-type
    - D) COTS-type

18. **What is the average rate at which software entropy increases per calendar year (Law VII)?**
    - A) 0.1–0.5%
    - B) 1–3%
    - C) 5–10%
    - D) 15–20%

19. **Which symptom of software aging describes domain knowledge spread throughout the code so it cannot be precisely gathered from documentation?**
    - A) Pollution
    - B) Poor lexicon
    - C) Embedded knowledge
    - D) Coupling

20. **In COTS-Based Systems (CBS), enhancing a component's functionality by adding elements not provided by the vendor WITHOUT modifying its source code is called:**
    - A) Wrapping
    - B) Glue code
    - C) Tailoring
    - D) Rejuvenation

<details>
<summary><strong>Click to Reveal MCQ Answer Key</strong></summary>

1. **B** — Preserving from failure or decline *(Ch. 1, Slide 3)*  
2. **C** — Mehdi Jazayeri *(Ch. 1, Slide 4)*  
3. **C** — Super-linear *(Ch. 1, Slide 8)*  
4. **B** — Laws 3, 4, and 5 *(Ch. 1, Slide 8)*  
5. **C** — ISO/IEC 14764 *(Ch. 1, Slide 10)*  
6. **B** — 7 phases (IEEE/EIA 1219); 6 activities (ISO/IEC 14764) *(Ch. 1, Slide 13)*  
7. **B** — Examination, not change *(Ch. 1, Slide 16)*  
8. **C** — Wrap *(Ch. 1, Slide 18)*  
9. **C** — Traceability analysis *(Ch. 1, Slide 19)*  
10. **B** — Preserving observable behavior + improving internal structure *(Ch. 1, Slide 21)*  
11. **D** — Hardware reuse *(The 4 types are Data, Architectural, Design, and Program reuse — Ch. 1, Slide 24)*  
12. **A** — R. G. Canning *(Ch. 2, Slide 3)*  
13. **C** — Preventive maintenance *(Ch. 2, Slide 8)*  
14. **C** — Software properties *(Ch. 2, Slide 18)*  
15. **D** — Enhancive *(Ch. 2, Slide 17)*  
16. **B** — Updative\* *(Ch. 2, Slide 18)*  
17. **A** — S-type *(Ch. 2, Slide 27)*  
18. **B** — 1–3% per calendar year *(Ch. 2, Slide 37)*  
19. **C** — Embedded knowledge *(Ch. 2, Slide 38)*  
20. **C** — Tailoring *(Ch. 2, Slide 43)*  

</details>

---

# Practice Quiz: True / False Questions (15 Questions)

1. **T / F:** According to ISO/IEC 14764, software maintenance activities are performed *only* during the post-delivery stage.
2. **T / F:** Corrective maintenance is a reactive process performed after detecting defects in the system.
3. **T / F:** Perfective maintenance is also called "reengineering" in the slides.
4. **T / F:** Software rejuvenation decreases application downtime to zero.
5. **T / F:** In Kitchenham et al.'s activity-based classification, enhancements include activities that change implementation without changing requirements.
6. **T / F:** In Chapin et al.'s taxonomy, "Training" has a low impact on software (top row of Table 2.2) but a high impact on business (5 diamonds).
7. **T / F:** In the 4-dimension Software Maintenance Process model, "Human resource" includes personnel from *both* the maintenance organization and the client organization.
8. **T / F:** The "Explanatory" approach to studying software evolution takes an engineering viewpoint focused on "How", whereas "Process improvement" takes a scientific viewpoint focused on "What/Why".
9. **T / F:** Changes to a P-type program produce a modification of the old solution to better fit the existing problem, rather than a new solution to a new problem.
10. **T / F:** Executing an E-type program changes its operational domain, creating a feedback system.
11. **T / F:** According to Lehman's Law II (Increasing Complexity), the only way to prevent declining quality from growing complexity is to invest in preventive maintenance without adding functionality.
12. **T / F:** Law I (Continuing Change) and Law VI (Continuing Growth) mean the exact same thing.
13. **T / F:** "Software product aging" manifests as degradation in code and documentation quality due to frequent changes.
14. **T / F:** In FOSS, the word "open" emphasizes the freedom to modify and redistribute, while "free" emphasizes accessibility to the source code.
15. **T / F:** System integrators of COTS-based systems can freely inspect and modify the internal source code of commercial components to meet user requirements.

<details>
<summary><strong>Click to Reveal True / False Answer Key</strong></summary>

1. **False** — ISO/IEC 14764 explicitly includes **both pre-delivery and post-delivery** stages *(Ch. 2, Slide 3)*.  
2. **True** *(Ch. 2, Slide 5)*.  
3. **True** *(Ch. 2, Slide 7)*.  
4. **False** — Rejuvenation **may increase downtime** slightly, but prevents more severe failures *(Ch. 2, Slide 8)*.  
5. **True** *(Ch. 1, Slide 11; Ch. 2, Slide 9)*.  
6. **True** *(Ch. 2, Slide 17)*.  
7. **True** *(Ch. 2, Slide 23)*.  
8. **False** — Reversed! **Explanatory (What/Why)** = **scientific** viewpoint; **Process improvement (How)** = **engineering** viewpoint *(Ch. 2, Slide 25)*.  
9. **True** *(Ch. 2, Slide 27)*.  
10. **True** *(Ch. 2, Slide 28)*.  
11. **True** *(Ch. 2, Slide 32)*.  
12. **False** — Law I focuses on continual changes in the **operational domain**, while Law VI focuses on continually increasing **functional content** *(Ch. 2, Slide 36)*.  
13. **True** *(Ch. 2, Slide 38)*.  
14. **False** — Reversed! **Free** = freedom to modify and redistribute under the original license; **Open** = accessibility to the source code *(Ch. 1, Slide 8; Ch. 2, Slide 40)*.  
15. **False** — COTS components are **black-box**; integrators have no visibility and cannot modify component source code — they only write wrappers, glue code, and tailoring *(Ch. 2, Slides 42–43)*.  

</details>
