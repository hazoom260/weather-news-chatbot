# Chapter 01: Introduction to Project Management (Study Guide)

> **Course:** Software Project Management (SPM)  
> **Textbook:** *Contemporary Project Management: Plan-Driven and Agile Approaches* (5th Edition, © 2023 Cengage) — Timothy J. Kloppenborg, Vittal S. Anantatmula, Kathryn N. Wells  
> **Topics Covered:** 1.1 Introduction · 1.2 What Is a Project? · 1.3 Project Management (PM) · 1.4 PMBOK Knowledge Areas · 1.5 Ethics in Project Management

---

## Table of Contents

1. [1.1 Introduction & Industry Statistics](#11-introduction--industry-statistics)
2. [1.2 What Is a Project?](#12-what-is-a-project)
   - [1.2a Selecting, Prioritizing & Classifying Projects](#12a-selecting-prioritizing--classifying-projects)
   - [1.2b Project Goals and Constraints](#12b-project-goals-and-constraints)
   - [1.2c Project Life Cycle (Plan-Driven vs. Adaptive/Agile)](#12c-project-life-cycle-plan-driven-vs-adaptiveagile)
   - [1.2d Authority, Responsibility & Project Roles](#12d-authority-responsibility--project-roles)
   - [1.2e Soft Skills vs. Hard Skills](#12e-soft-skills-vs-hard-skills)
   - [1.2f Project Success & 1.2g Project Failure](#12f-project-success--12g-project-failure)
3. [1.3 Project Management (PM) & PMI](#13-project-management-pm--pmi)
4. [1.4 PMBOK's 10 Knowledge Areas](#14-pmboks-10-knowledge-areas)
5. [1.5 Ethics in Project Management](#15-ethics-in-project-management)
6. [Quick-Study Cheat Sheet](#quick-study-cheat-sheet)
7. [ملخص وشرح مختصر بالعربية (Brief Arabic Explanation & Translation)](#ملخص-وشرح-مختصر-بالعربية-brief-arabic-explanation--translation)
8. [Practice Quiz: MCQs & True/False](#practice-quiz-mcqs--truefalse)

---

## 1.1 Introduction & Industry Statistics

### The Element of Discipline
> *"A key to success in project management, as well as in mountain climbing, is to identify the pillars that will be practiced with discipline... I believe that project management is about applying common sense with uncommon discipline."*  
> — **Michael O'Brochta, PMP** (Founder of Zozer Inc., formerly Senior PM at the CIA)

### Why Project Management Matters (Key Numbers)
* **Worldwide IT Spending:** **\$3.5 trillion** in 2017 (a **2.4%** increase from 2016).
* **Job Growth (PMI):** Nearly **66 million** PM-oriented jobs in 2017 → projected to reach **87.7 million** by **2027**.
* **Average Annual Salary (2017, excluding bonuses):** **\$112,000** in the U.S. and **\$130,866** in Switzerland.
* **Top Skills Employers Want in New Graduates:** **Teamwork**, **problem-solving**, and **verbal communications** *(all core PM skills!)*.
* **Project Waste (PMI *Pulse of the Profession®*):** Organizations waste **\$97 million** for every **\$1 billion** spent on projects (~9.7%).
* **IT Project Track Record:**
  * **1995 Standish Group (CHAOS) Study:** Only **16.2%** of IT projects succeeded in meeting scope, time, and cost goals; over **31%** were canceled before completion.
  * **PricewaterhouseCoopers (PwC) Study:** Over **half** of all projects fail, and only **2.5%** of corporations consistently meet scope, time, and cost targets across all project types.

---

## 1.2 What Is a Project?

### Official PMBOK® Definitions
* **Project:** *"A **temporary** endeavor undertaken to create a **unique** product, service, or result."*
* **Stakeholders:** *"An individual, or organization who may **affect**, **be affected by**, or **perceive itself to be affected by** a decision, activity, or outcome of a project."*

### Key Characteristics of Every Project
Projects are subject to **time** and **resource** limitations, and require:
1. An **organized set of work efforts**
2. **Progressively elaborated detail** *(details get clearer step-by-step as you learn more)*
3. A **defined beginning and ending** *(temporary — unlike ongoing daily operations!)*
4. A **unique combination of stakeholders**

> **Real-Life Example:** Running a university's daily IT helpdesk is **ongoing operations** (repetitive, continuous). Building and launching a brand-new **AI Student Advising Portal** by next semester with a fixed budget is a **project** (temporary, unique deliverable).

---

### 1.2a Selecting, Prioritizing & Classifying Projects

#### 5 Questions to Select & Prioritize Projects
1. What **value** does each potential project bring to the organization?
2. Are the **demands** of performing each project understood?
3. Are the **resources** needed to perform the project available?
4. Which projects will **best help the organization achieve its goals**?
5. Is there **enthusiastic support** from both external customers and one or more internal champions?

#### 4 Ways to Classify Projects
1. **By Industry:** Finance, aerospace, healthcare, software, etc.
2. **By Size:** Small, medium, large, etc.
3. **By Timing of Project Scope Clarity:** How early in the project the PM and team can determine the project scope *(crucial for choosing Plan-Driven vs. Agile!)*.
4. **By Application:** Business information systems, real-time systems, etc.

---

### 1.2b Project Goals and Constraints

* **Performance Goals:** **Scope** and **Quality**.
  * **Scope** *(PMBOK®)*: *"The sum of the products, services, and results to be provided as a project."*
  * **Quality** *(PMBOK®)*: *"The degree to which a set of inherent characteristics fulfills requirements."*
* **Constraints:** **Time** and **Cost**.
* **The Triple Constraint Target:** Successful project management means hitting **all three goals** (**Scope**, **Time**, and **Cost**) **AND satisfying the project's sponsor!**

> **Real-Life Example:** If you build a food-delivery app on time and on budget, but half the payment features don't work (Scope/Quality failed), you missed the target. Likewise, if you build an amazing app 6 months late and triple the budget, you also missed the target!

---

### 1.2c Project Life Cycle (Plan-Driven vs. Adaptive/Agile)

* **Project Life Cycle** *(PMBOK®)*: *"The series of phases that a project goes through from its initiation to its closure."*
* A project must gain **approval (stage-ending gates)** to move from one stage to the next.
* **Additional Measurement Points:** **Selection**, **Progress reporting**, and **Benefits realization**.

#### Plan-Driven Life Cycle vs. Adaptive (Change-Driven) Life Cycle

```mermaid
flowchart LR
    subgraph PD["Plan-Driven Life Cycle"]
        A1["Selecting &\nInitiating"] -->|Charter| A2["Planning"]
        A2 -->|Kickoff| A3["Executing\n(+ Progress Reports)"]
        A3 -->|Project Result| A4["Closing &\nRealizing"]
        A4 -->|Admin Closure| A5["Benefits\nMeasures"]
    end
```

```mermaid
flowchart LR
    subgraph AD["Adaptive / Change-Driven Life Cycle"]
        B1["Selecting &\nInitiating"] -->|Charter| B2["Planning &\nExecuting #1"]
        B2 -->|Interim Result| B3["Planning &\nExecuting #2..."]
        B3 -->|Project Result| B4["Closing &\nRealizing"]
        B4 -->|Admin Closure| B5["Benefits\nMeasures"]
    end
```

*Notice how in both curves, **Level of Effort** starts low in Initiating, ramps up in Planning, peaks in Executing, drops sharply in Closing, and has a small bump later for **Benefits Measures**!*

#### Full Comparison: Plan-Driven vs. Agile (Adaptive)

| Dimension | Plan-Driven | Agile (Adaptive) |
| :--- | :--- | :--- |
| **Typical project timing** | Agreed end date | Time-boxed, yet can be ongoing |
| **Primary origins** | Construction and aerospace (**1950s**) | Information Technology (**1990s**) |
| **Primary source** | PMBOK 6e and 7e | Agile Manifesto, multiple Agile approaches, PMBOK Guide 7e |
| **Typical life cycle** | Initiate → Plan → Execute → Close | Initiate → series of time-boxes or continuous delivery (continual planning & executing) → Transition |
| **Typical roles** | Sponsor, Project Manager, Core Team Member, Subject Matter Expert (SME) | Sponsor, Product Owner, Scrum Master, Development Team Member |
| **Project characteristics** | Scope can be defined **early**; major changes not likely | Scope **hard to define** at the start; many changes expected |
| **How change is handled** | Baseline plans with firm design; **formal change control** | Emergent design; **no changes within a time-box**; may pivot or stop at end of time-box |
| **Common metrics** | On-time, on-budget, meet agreed specification | Viability & value, predictability, quality, happiness |

---

### 1.2d Authority, Responsibility & Project Roles

* **Single-point accountability:** One person (the PM) is assigned accountability for the project.
* Because PMs often have **limited formal power**, they must **negotiate with Functional Managers** and use strong communication and leadership skills to persuade team members.
* **Functional Manager** *(PMBOK®)*: *"Someone with management authority over an organizational unit... the manager of any group that actually makes a product or performs a service."*

#### Role Hierarchy & Responsibilities

| Level | Roles | Key Responsibilities |
| :--- | :--- | :--- |
| **Executive Roles** | • **Sponsor**<br>• **Customer**<br>• **Steering Team**<br>• **Project Management Office (PMO)** | Strategic oversight, funding, governance, and executive decisions. |
| **Managerial Roles** | • **Project Manager (PM)**<br>• **Functional Manager**<br>• **Facilitator** | • **PM:** Directly accountable for results, schedule, and budget; main communicator; leads planning & execution start-to-finish; **limited formal power**.<br>• **Functional Manager:** Department heads; determine the **"how"** of project work; supervise technical work; negotiate with the PM.<br>• **Facilitator:** Helps the PM with the process of running meetings and making decisions. |
| **Associate Roles** | • **Core Team Member (Project Team)**<br>• **Subject Matter Expert (SME)** | • **Project Team:** Participate in most planning (with the PM) and make most project-level decisions.<br>• **SME:** A **temporary** member brought onto the team on an **"as needed"** basis. |

---

### 1.2e Soft Skills vs. Hard Skills

| Soft Skills *(People / Leadership)* | Hard Skills *(Technical / Analytical)* |
| :--- | :--- |
| • **Communication** | • **Risk analysis** |
| • **Leadership** | • **Quality control** |
| • **Conflict resolution** | • **Scheduling work** |
| | • **Budgeting work** |

---

### 1.2f Project Success & 1.2g Project Failure

#### 4 Dimensions of Project Success
1. **Meeting Agreements:** Cost, schedule, and specifications met.
2. **Customer's Success:** Needs met, deliverables actually used, customer satisfied.
3. **Performing Organization's Success:** Market share, new products, new technology.
4. **Project Team's Success:** Loyalty, professional development, satisfaction.

#### 8 Common Causes of Project Failure
1. Incomplete or unclear requirements
2. Inadequate user involvement
3. Inadequate resources
4. Unrealistic time demands
5. Unclear or unrealistic expectations
6. Inadequate executive support
7. Changing requirements
8. Inadequate planning

---

## 1.3 Project Management (PM) & PMI

### Definition & The 5 PM Process Groups (1.3a)
**Project Management:** *"The application of knowledge, skills, tools and techniques to project activities to meet project requirements."*

| Process Group | Definition |
| :--- | :--- |
| **1. Initiating** | Define a project or a new phase by obtaining **authorization**. |
| **2. Planning** | Establish the project **scope**, refine objectives, and define actions to attain objectives. |
| **3. Executing** | **Complete the work** defined to satisfy project specifications. |
| **4. Monitoring & Controlling** | **Track, review, and regulate** progress and performance, identify changes required, and initiate changes. |
| **5. Closing** | **Finalize** all activities to formally close the project or phase. |

### Brief History of PM
* **1950s:** Emerged as a formal discipline for **aerospace and construction** (focused on determining & controlling schedules).
* **2001:** **Agile** was created for adaptive project planning, originally for **software projects**.
* **Recent Years:** Greater focus on **"soft skills"** — communications, leadership, and teamwork.

### The Project Management Institute — PMI (1.3b)
* The **largest professional organization** for project management worldwide.
* Publishes ***A Guide to the Project Management Body of Knowledge (PMBOK® Guide)***.
* **PMI Talent Triangle:**
  1. **Technical Project Management**
  2. **Leadership**
  3. **Strategic and Business Management**
* **Key Certifications:**
  * **PMP®** (*Project Management Professional*)
  * **CAPM** (*Certified Associate in Project Management*)

---

## 1.4 PMBOK's 10 Knowledge Areas

| # | Knowledge Area | Core Purpose (PMBOK®) |
| :---: | :--- | :--- |
| **1** | **Integration Management** | Identify, define, **combine, unify, and coordinate** the various PM processes and activities. |
| **2** | **Scope Management** | Ensure the project includes **all the work required, and ONLY the work required**, to complete the project successfully. |
| **3** | **Schedule Management** | Manage **timely completion** of the project. |
| **4** | **Cost Management** | Planning, estimating, budgeting, financing, funding, managing, and controlling costs to finish within the **approved budget**. |
| **5** | **Quality Management** | Determine quality policies, objectives, and responsibilities so the project **satisfies the needs** for which it was undertaken. |
| **6** | **Resource Management** | **Organize, manage, and lead** the project team (and resources). |
| **7** | **Communications Management** | Ensure timely and appropriate planning, collection, creation, distribution, storage, retrieval, control, and disposition of **project information**. |
| **8** | **Procurement Management** | **Purchase or acquire** products, services, or results from **outside** the project team. |
| **9** | **Stakeholder Management** | Identify people/groups/orgs impacted by the project, analyze expectations/impact, and develop strategies for **engaging them** and managing conflicting interests. |
| **10** | **Risk Management** | Conduct risk planning, identification, analysis, response planning, and control to **increase positive events** and **decrease negative events**. |

---

## 1.5 Ethics in Project Management

* **Ethics:** A set of principles guiding decision-making based on personal values of what is **"right"** and **"wrong"**.
* PMs frequently face ethical dilemmas (e.g., hiding a schedule slip from a client, accepting gifts from vendors, falsifying test results).
* To earn **PMP® certification**, applicants **must agree to PMI's *Code of Ethics and Professional Conduct***.
* Several questions on the PMP® exam test professional responsibility and ethics.

---

## Quick-Study Cheat Sheet

* **Project =** Temporary + Unique product/service/result.
* **Key Stats:** \$3.5T IT spend (2017) | 66M → 87.7M PM jobs (2027) | \$97M wasted per \$1B | Standish CHAOS: **16.2%** success, **>31%** canceled | PwC: **>50%** fail, only **2.5%** consistently hit targets.
* **Goals vs. Constraints:** Scope & Quality = performance goals; Time & Cost = constraints.
* **Plan-Driven vs. Agile:** 1950s (construction/aerospace, scope clear early, formal change control) vs. 1990s/2001 (IT/software, scope unclear early, time-boxed, emergent design).
* **PM vs. Functional Manager:** PM = accountable for results/schedule/budget (limited formal power); Functional Manager = department head who decides the **"how"** of work.
* **5 Process Groups:** Initiating, Planning, Executing, Monitoring & Controlling, Closing.
* **10 Knowledge Areas:** Integration, Scope, Schedule, Cost, Quality, Resource, Communications, Procurement, Stakeholder, Risk.

---

## ملخص وشرح مختصر بالعربية (Brief Arabic Explanation & Translation)

### 1. ما هو المشروع (Project) وإدارة المشاريع (Project Management)؟
* **المشروع (Project):** هو جهد **مؤقت (Temporary)** (له بداية ونهاية محددة) يُنفّذ لإنتاج منتج أو خدمة أو نتيجة **فريدة (Unique)**. يختلف عن العمل اليومي المتكرر (Operations).
* **أصحاب المصلحة (Stakeholders):** أي شخص أو جهة قد تؤثر أو تتأثر (أو تعتقد أنها تتأثر) بقرارات أو نتائج المشروع.
* **إدارة المشاريع (PM):** تطبيق المعرفة والمهارات والأدوات والتقنيات على أنشطة المشروع لتحقيق متطلباته. وتتلخص في **تطبيق المنطق السليم بانضباط عالٍ**.
* **إحصائيات مهمة:** يُهدر **97 مليون دولار** من كل مليار دولار يُنفق على المشاريع، ووفقاً لدراسة Standish نجح فقط **16.2%** من مشاريع تكنولوجيا المعلومات، بينما أشارت دراسة PwC إلى أن **2.5%** فقط من الشركات تحقق أهداف النطاق والوقت والتكلفة باستمرار.

### 2. أهداف وقيود المشروع ودورة الحياة (Goals, Constraints & Life Cycle)
* **الأهداف والقيود:** **النطاق (Scope)** و**الجودة (Quality)** هما أهداف الأداء، بينما **الوقت (Time)** و**التكلفة (Cost)** هما القيود. النجاح يعني تحقيق الثلاثية (**النطاق + الوقت + التكلفة**) مع **إرضاء راعي المشروع (Sponsor)**.
* **دورة حياة المشروع (Project Life Cycle):** تنقسم إلى منهجيتين رئيسيتين:
  1. **المبنية على الخطة (Plan-Driven):** نشأت في الخمسينات (البناء والطيران)، يُحدد النطاق مبكراً، التغييرات قليلة وتخضع لرقابة رسمية صارمة (Initiating → Planning → Executing → Closing).
  2. **التكيفية / الرشيقة (Agile / Adaptive):** نشأت لتقنية المعلومات في التسعينات (2001)، يُصعب تحديد النطاق مبكراً والتغييرات كثيرة، وتعتمد على فترات زمنية قصيرة متكررة (Time-boxes) مع تصميم متدرج ونتائج مرحلية (Interim Results).

### 3. الأدوار والمهارات والنجاح والفشل
* **الأدوار:** تنفيذية (الراعي Sponsor، العميل، اللجنة التوجيهية، مكتب PMO)، إدارية (**مدير المشروع PM** وهو المسؤول عن النتيجة والوقت والميزانية لكن سلطته الرسمية محدودة، **المدير الوظيفي Functional Manager** وهو مدير القسم الذي يحدد *كيف* يُنجز العمل، و**الميسّر Facilitator**)، وفريق العمل بالإضافة إلى **خبير المجال (SME)** الذي ينضم مؤقتاً عند الحاجة.
* **المهارات الناعمة (Soft Skills):** التواصل، القيادة، حل النزاعات. **المهارات التقنية (Hard Skills):** تحليل المخاطر، ضبط الجودة، الجدولة، الميزانية.
* **نجاح المشروع:** لا يقتصر على الوقت والتكلفة فقط، بل يشمل رضا العميل، نجاح المنظمة (حصة سوقية/منتجات جديدة)، ونجاح الفريق (التطور والرضا).

### 4. عمليات إدارة المشاريع ومعهد PMI ومجالات المعرفة العشرة
* **مجموعات العمليات الخمس (5 Process Groups):** البدء (Initiating)، التخطيط (Planning)، التنفيذ (Executing)، المراقبة والتحكم (Monitoring & Controlling)، والإغلاق (Closing).
* **معهد PMI:** أكبر منظمة عالمية لإدارة المشاريع، يصدر دليل **PMBOK**، ويعتمد **مثلث المواهب (Talent Triangle):** الإدارة التقنية + القيادة + الإدارة الاستراتيجية والأعمال، ويمنح شهادتي **PMP** و**CAPM**.
* **مجالات المعرفة العشرة (10 Knowledge Areas):** التكامل (Integration)، النطاق (Scope)، الجدول الزمني (Schedule)، التكلفة (Cost)، الجودة (Quality)، الموارد (Resource)، الاتصالات (Communications)، المشتريات (Procurement)، أصحاب المصلحة (Stakeholders)، والمخاطر (Risk).
* **الأخلاقيات (Ethics):** مبادئ التمييز بين الصواب والخطأ، والالتزام بمدونة أخلاقيات PMI شرط أساسي للحصول على شهادة PMP.

---

## Practice Quiz: MCQs & True/False

### Multiple-Choice Questions
1. **According to the PMBOK® Guide, a project is defined as:**
   - A) An ongoing daily operation that produces standard items
   - B) A temporary endeavor undertaken to create a unique product, service, or result
   - C) A permanent department within an organization
   - D) A software coding phase only
2. **Which two goals are classified as *performance goals* subject to time and cost constraints?**
   - A) Risk and Procurement
   - B) Scope and Quality
   - C) Ethics and Leadership
   - D) Scheduling and Budgeting
3. **In which project approach is scope difficult to define at the start, changes are expected, and work is delivered in time-boxes?**
   - A) Plan-Driven
   - B) Agile (Adaptive)
   - C) Construction-only
   - D) Functional Management
4. **Who is the department head that determines the *"how"* of project work and negotiates with the Project Manager?**
   - A) Subject Matter Expert (SME)
   - B) Facilitator
   - C) Functional Manager
   - D) Customer
5. **Which PMBOK® Knowledge Area ensures the project includes *all the work required, and ONLY the work required*?**
   - A) Integration Management
   - B) Scope Management
   - C) Quality Management
   - D) Procurement Management
6. **Which of the following is a *Hard Skill* rather than a *Soft Skill*?**
   - A) Conflict resolution
   - B) Leadership
   - C) Communication
   - D) Risk analysis

### True / False Questions
1. **T / F:** According to PMI's *Pulse of the Profession®*, organizations waste \$97 million for every \$1 billion spent on projects.
2. **T / F:** A Subject Matter Expert (SME) is a permanent executive role responsible for funding the entire project.
3. **T / F:** PMI's Talent Triangle consists of Technical PM, Leadership, and Strategic and Business Management.
4. **T / F:** Procurement Management deals with acquiring products, services, or results from *outside* the project team.
5. **T / F:** Applicants for PMP® certification are not required to agree to PMI's Code of Ethics and Professional Conduct.

<details>
<summary><strong>Click to Reveal Chapter 1 Answer Key</strong></summary>

* **MCQs:** **1-B** · **2-B** · **3-B** · **4-C** · **5-B** · **6-D**
* **True/False:**
  1. **True** (Section 1.1)
  2. **False** — An SME is a *temporary* associate role brought in on an "as needed" basis (Section 1.2d).
  3. **True** (Section 1.3b)
  4. **True** (Section 1.4c)
  5. **False** — Applicants **must** agree to PMI's Code of Ethics and Professional Conduct (Section 1.5).

</details>
