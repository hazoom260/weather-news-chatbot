# SWE 323 — Requirements Inception & Requirements Elicitation (Study Guide)

> **Course:** SWE 323 – Requirements Engineering (The Hashemite University, Dept. of Software Engineering)  
> **Instructor:** Dr. Khaled Almakadmeh *(adapted from Prof. Gregor v. Bochmann, University of Ottawa — SEG-3101)*  
> **Reference Texts:** *Software Requirements* (3rd Ed.) by Karl Wiegers & Joy Beatty; *Software Engineering* by Ian Sommerville  
> **Coverage:** Part I — Requirements Inception (Slides 1–8) & Part II — Requirements Elicitation (Slides 9–33)  
> *(Note: Strictly stops at Slide 33 — Part III is excluded.)*

---

## Table of Contents

- [Part I: Requirements Inception (Slides 1–8)](#part-i-requirements-inception-slides-18)
  1. [Business Requirements](#1-business-requirements)
  2. [The Vision and Scope Document](#2-the-vision-and-scope-document)
- [Part II: Requirements Elicitation (Slides 9–33)](#part-ii-requirements-elicitation-slides-933)
  3. [What Is Requirements Elicitation & Its Goals?](#3-what-is-requirements-elicitation--its-goals)
  4. [Elicitation Risks, Challenges & The 20/80 Art-vs-Science Iceberg](#4-elicitation-risks-challenges--the-2080-art-vs-science-iceberg)
  5. [Sources of Requirements & Key Stakeholder Roles](#5-sources-of-requirements--key-stakeholder-roles)
  6. [Stakeholder Availability & Avoiding Perceived Threats](#6-stakeholder-availability--avoiding-perceived-threats)
  7. [Requirements Elicitation Tasks & Planning](#7-requirements-elicitation-tasks--planning)
  8. [The 4 Classic Elicitation Syndromes (Leffingwell & Widrig)](#8-the-4-classic-elicitation-syndromes-leffingwell--widrig)
  9. [Social and Organizational Factors ("No System Is an Island")](#9-social-and-organizational-factors-no-system-is-an-island)
- [Quick-Study Cheat Sheet](#quick-study-cheat-sheet)
- [Practice Quiz: Multiple-Choice Questions (20 MCQs)](#practice-quiz-multiple-choice-questions-20-mcqs)
- [Practice Quiz: True / False Questions (15 Questions)](#practice-quiz-true--false-questions-15-questions)

---

# Part I: Requirements Inception (Slides 1–8)

**Requirements Inception** is the starting point of a software project. Before interviewing users or designing screens, the organization must answer: *"Why are we building this? What business value will it create? Where does the project start and stop?"*

> **Comic Insight (Slide 3 — Dilbert):** A manager tells Dilbert to finish a project in 2 weeks and get input from all executive stakeholders—only for an executive's voicemail to say *"I'm not available... ever."* Even at inception, getting executive stakeholder alignment and time is a very real hurdle!

---

## 1. Business Requirements

**Business requirements** define the high-level **why** behind a project from the organization's perspective. They consist of **4 core components** (Slide 4):

| Component | What It Describes | Real-Life Example (Launching a Pharmacy Delivery App) |
| :--- | :--- | :--- |
| **1. Business Opportunity** | Market opportunity, competing market, business problem being solved or improved, and the competitive advantage of the proposed solution. | Local patients wait 30+ minutes in traffic to refill prescriptions; competitors only deliver groceries, not verified prescriptions. |
| **2. Business Objective & Success Criteria** | Important business benefits expressed in a **quantitative and measurable** way, how success will be measured, and key success factors. | Achieve **10,000 active monthly orders** within 6 months and **reduce average delivery time to under 45 minutes**, generating **15% net revenue growth**. |
| **3. Customer or Market Needs** | Problems customers currently encounter that the product will solve. | Elderly patients forget refill dates and cannot easily drive to pharmacies late at night. |
| **4. Business Risks** | Major risks of **developing OR NOT developing** the product (competition, timing, user acceptance, implementation issues). | *Developing:* Strict Ministry of Health prescription rules; low adoption by older users.<br>*Not developing:* A rival pharmacy chain launches first and captures 60% of the local market. |

### Why Business Requirements Matter (Slide 5)
1. Ensure **all project participants work for the same reasons** and reach stakeholder agreement.
2. All **user requirements** and **software requirements** must **align** with the context and objectives defined by the business requirements.
3. **Golden Filtering Rule:** **Requirements that do NOT help achieve the business objective should NOT be included!**

> **Real-Life Example of the Filtering Rule:** Suppose a university builds an Exam Scheduling System with the business objective of *"eliminating room conflicts and reducing scheduling time by 50%."* If someone asks to add a *social media chat feed* inside the scheduling tool, it does not serve the business objective—so it must be rejected!

---

## 2. The Vision and Scope Document

The **Vision and Scope Document** captures the business requirements and sets the project's boundaries. It contains **4 major sections** (Slides 6–8):

```mermaid
flowchart TD
    VS["Vision and Scope Document"]
    VS --> S1["1. Business Requirements"]
    VS --> S2["2. Vision of the Solution"]
    VS --> S3["3. Scope and Limitations"]
    VS --> S4["4. Business Context"]
    S2 --> S2a["Vision statement\nMajor features (numbered)\nAssumptions\nExternal dependencies"]
    S3 --> S3a["Concept & range (what it IS)\nLimitations (what it IS NOT + rejected reqs)\nScope of initial release\nScope of subsequent releases"]
    S4 --> S4a["Project priorities\nOperating environment"]
```

### Detailed Breakdown of Each Section

#### Section 1: Business Requirements
* Summarizes the business opportunity, quantitative objectives/success criteria, market needs, and risks (covered above).

#### Section 2: Vision of the Solution (Slide 6)
* **Vision Statement:** A concise, inspiring summary of the long-term purpose of the product.
* **Major Features:** A **numbered list** of major features or user capabilities unique to the new product.
* **Assumptions:** Beliefs taken as true while drafting the vision and scope (e.g., *"All partner clinics already have broadband internet"*).
* **Major Dependencies:** External factors **outside the project's control**, such as:
  * Pending industry standards or government regulations
  * Other parallel projects
  * Third-party suppliers or development partners *(e.g., depending on Visa/Mastercard or a national e-ID API to go live first)*.

#### Section 3: Scope and Limitations (Slide 7)
* **Concept and Range of Proposed Solution:** Clearly states **what the system IS**.
* **Limitations:**
  * Explicitly lists capabilities the product **will NOT include** (**what the system IS NOT**).
  * **Records rejected requirements ALONG WITH the reason for rejecting them** *(prevents people from re-proposing the exact same rejected feature 3 months later!)*.
* **Scope of Initial Release (v1.0):**
  * Major features planned for the first release.
  * Acceptable quality characteristics for the initial release.
* **Scope of Subsequent Releases (v2.0, v3.0...):**
  * Features deferred to later versions.

> **Real-Life Example (Campus Bus Tracking App):**
> * *What it IS:* Live GPS map of university shuttle buses + estimated arrival times.
> * *Limitations (What it IS NOT):* Does **not** handle ticket payments or seat reservations *(Rejected because university shuttles are free for students)*.
> * *Initial Release (v1.0):* Live bus map + route schedules on Android/iOS.
> * *Subsequent Release (v2.0):* Push notifications when a bus is 5 minutes away + crowdedness indicator.

#### Section 4: Business Context (Slide 8)
* **Project Priorities:**
  * Stakeholders must agree on priorities (e.g., is *delivery date*, *budget*, *security*, or *feature count* #1?) to enable **effective decision making** when trade-offs occur.
* **Operating Environment:**
  * The physical/technical environment where the system will operate (e.g., distributed cloud environment, hospital ER, underground mine).
  * Vital **availability, reliability, performance, and integrity** requirements directly linked to that operating environment.

---

# Part II: Requirements Elicitation (Slides 9–33)

> **Comic Insight (Slide 10):** A boss shouts: *"I'll go up and find out what they need and the rest of you start coding!"* This classic cartoon mocks teams that skip elicitation and start coding blind—guaranteeing massive rework.

---

## 3. What Is Requirements Elicitation & Its Goals?

### Definition (Slide 11)
* **Requirements Elicitation** is *"the process of **discovering** requirements for a system by **communicating** with customers, system users, and others who have a stake in the system development."*
* It is **more than a simple request or passive collection**—it must **evoke and provoke**!
* Literally, **elicitation** means **"to bring out, to evoke, to call forth."**
* Fundamentally, it is a **human activity** involving interaction among a diverse array of human beings.

> **Why "Elicitation" instead of "Requirements Gathering"?** "Gathering" sounds like picking up apples already lying on the ground. In real life, requirements are buried inside people's heads, habits, and unspoken assumptions—you have to **draw them out** through smart questions, workshops, and observation!

### Elicitation Goals (Slide 12)
1. Determine **sources of information** and **appropriate techniques**.
2. Gather information on the **domain, problem, and constraints** $\rightarrow$ **requirements** $\rightarrow$ **system development**.
3. Determine **scope and feasibility early**.
4. Produce a **first document**:
   * Mainly **user requirements** and **elicitation notes**.
   * Often **incomplete, disorganized, and inconsistent** — *but we must start somewhere!*

### Problem Domain vs. Solution System Interface (Diagram — Slide 12)

```mermaid
flowchart LR
    PD["Problem Domain\n(Domain properties & Requirements)"] --- INT(("Interface\n← Specification:\nDescription of Solution System\nneeded to satisfy Problem Domain"))
    INT --- SS["Solution System\n(Hardware & Software)"]
```

* The **Problem Domain** holds the domain properties and real-world requirements.
* The **Solution System** consists of the hardware and software being built.
* The **Specification** lives at the **interface** where the two overlap—describing how the solution system behaves to satisfy the problem domain.

---

## 4. Elicitation Risks, Challenges & The 20/80 Art-vs-Science Iceberg

> **Key Quote (Slide 13):** *"You need to extract information from the brain of your customer without damaging the customer, much less his brain. Good technology and good tools help, but cannot substitute adequate social interaction."*

### Categories of Elicitation Challenges (Slides 13–14)

| Challenge Category | Specific Problems | Real-Life Example |
| :--- | :--- | :--- |
| **1. Problems of Scope** | • System boundaries inadequately defined or defined **too soon**<br>• Unnecessary technical details introduced too early | A client insists on specifying database table names before deciding whether the system even needs an inventory module. |
| **2. Problems of Understanding** | • Stakeholder not sure what is needed<br>• Trouble communicating needs<br>• Doesn't understand capabilities/limitations of computing environment<br>• Doesn't have full understanding of domain<br>• Stakeholders state **conflicting requirements** | A store owner asks for *"an AI that predicts next year's exact daily sales with 100% accuracy"* (misunderstanding computing limits), while sales and finance disagree on discount rules (conflict). |
| **3. Problems of Volatility** | • Stakeholders **will not commit** to a set of written requirements (requirements keep changing constantly) | Every week, the marketing VP changes the checkout flow after seeing a competitor's new ad. |
| **4. Other Typical Issues** | • **Experts seldom available**<br>• Finding an adequate level of precision/detail<br>• **Common vocabulary often missing** | In a hospital system, doctors say *"discharge"* (medical clearance), while accounting means *"bill settled."* Same word, different meanings! |

### Hidden, Implicit Requirements & Resistance (Slide 14)
* **Requirements do NOT fall from the sky!**
  * Sometimes they are **hidden** (stakeholders forget rare edge cases, like year-end tax audits).
  * Sometimes they are **too obvious, implicit, or ordinary** (e.g., an ATM user forgets to tell you *"the cash dispenser should stop dispensing if I cancel"* because it seems too obvious to mention!).
* Participants often **lack motivation** and **resist change**—requiring patience, effort, and discussion to reach common understanding.

### Requirements Engineering: More an Art than Science (Slide 15 — PMI Iceberg)

```mermaid
flowchart TD
    TOP["ABOVE WATER — 20% SCIENCE\nMetrics • Standards • Tools\nMethods • Techniques • Templates\nTraining • Characteristics"]
    BOT["BELOW WATER — 80% ART\nCommunication • Negotiating • Language\nProblem Solving • Expectations • Assumptions\nInterpretation • Judgement • Perception\nListening Skills • Background • Culture"]
    TOP --- BOT
```

> **Exam Takeaway:** Only **20%** of RE is "hard science" (tools, templates, standards, metrics). A massive **80%** lies beneath the surface as **Art**—soft/human skills like communication, listening, negotiation, perception, assumptions, and navigating organizational culture!

---

## 5. Sources of Requirements & Key Stakeholder Roles

### 6 Main Sources of Requirements (Slide 16)
1. **Various stakeholders** — clients, customers, past & future users, buyers, managers, domain experts, developers, marketing, QA, lawyers, people in related systems (*anyone who can bring added value!*).
2. **Pre-existing systems** — *not necessarily software systems!* (e.g., paper filing cabinets, Excel spreadsheets, whiteboards).
3. **Pre-existing documentation** — manuals, business forms, old specs.
4. **Competing systems** — studying rivals to learn standard expectations and find ways to do better.
5. **Documentation about interfacing systems** — API docs or hardware specs of systems ours must talk to.
6. **Standards, policies, collective agreements, and legislation** — e.g., labor union rules, privacy laws, ISO standards.

### Detailed Breakdown of Key Stakeholder Roles (Slides 17–21)

| Stakeholder Role | Who Are They & What Do They Contribute? | Important Nuances / Examples |
| :--- | :--- | :--- |
| **Customer / Client** *(Slide 17)* | The person/party who **pays** for the software development and ultimately has the **final word** on what the product will be. | • **Internal product:** likely a **product manager**.<br>• **Consumer market:** likely the **marketing department**. |
| **User** *(Slide 18)* | End users of the **current** or **future** system.<br>• *Current-system experts:* tell you what to maintain/improve.<br>• *Competitor-product experts:* give ideas to build a superior product. | • Have special needs (usability, training, online help).<br>• **Do NOT neglect interest groups** (expert users, users with **disabilities or handicaps**).<br>• **Select users carefully:** mix of **seniority**; must speak with **authority**, be **responsible** and **motivated**. |
| **Domain Expert** *(Slide 19)* | Expert who **knows the work involved**, understands the problem to be solved, and knows the **environment** where the product will be used. | • Financial expert → finance software<br>• Aeronautical engineer → air navigation systems<br>• Meteorologist → weather forecasting system |
| **Software Engineer** *(Slide 20)* | Expert in **technology and process**.<br>• Determines **technical & economic feasibility**.<br>• Specifically **estimates cost and time** of development.<br>• **Educates** client on latest/innovative hardware & software and recommends beneficial new features. | Example: Recommending NFC tap-to-pay or offline caching when the client didn't know those were feasible on budget. |
| **Inspector** *(Slide 21)* | Expert in **governmental rules and safety** relevant to the project. | Safety inspectors, auditors, technical inspectors, government inspectors *(e.g., FDA inspector for medical device software)*. |
| **Market Research Specialist** *(Slide 21)* | Studies the market to identify trends and needs of potential customers. | **Can play the role of the customer** when software is developed for the **general public** *(mass-market apps)*. |
| **Interacting Systems Expert** *(Slide 21)* | Knows the **interfaces** of external systems that interact with our system. | May also suggest features if our new product can help their system perform its tasks *(e.g., bank payment gateway engineer)*. |

---

## 6. Stakeholder Availability & Avoiding Perceived Threats (Slide 22)

### Why Stakeholders Are Hard to Reach
* Stakeholders are **generally busy!**
  1. They have **priorities other than you**.
  2. They are rarely disconnected from their **daily routine and tasks**.
  3. They view participating in elicitation as a **supplementary (extra) task**.

### Avoid Being Perceived as a Threat!
If stakeholders feel your new software threatens them, they may hide information, delay meetings, or even sabotage the project. Watch out for **3 specific fears**:
1. **Loss of jobs** caused by automation/improved efficiency.
2. **Loss of autonomy, powers, or privileges** (e.g., losing control over approvals or budgets).
3. Threat to the **recognition and visibility** of their work.

> **Real-Life Example:** When introducing an automated warehouse inventory system, floor clerks may fear layoffs or fear that managers will stop noticing their expertise. Framing the project as *"removing tedious manual counting so clerks can become inventory analysts"* turns resistance into cooperation!

---

## 7. Requirements Elicitation Tasks & Planning

### The 3 Stages of Elicitation Tasks (Slide 23)
1. **Planning for Elicitation:** Answer **Why? Who? When? How? Risks?**
2. **During Elicitation:**
   * Examine the **viability** of the project (*is it worth it?*).
   * Understand the problem from **each stakeholder's perspective**.
   * Extract the **essence** of stakeholders' requirements.
   * **Invent better ways** to do the user's work *(don't just digitize a bad manual process!)*.
3. **Following Elicitation:**
   * **Analyse** results to understand the obtained information.
   * **Negotiate** a coherent set of requirements acceptable to all stakeholders and **establish priorities**.
   * **Record** results in the requirements specification.

### Elicitation Is Incremental & Iterative (Slide 24 — Figure 1.6 Spiral)
* **Repeat as needed** — elicitation is **incremental** and driven by newly obtained information.
* **Key Principle:** *"You always do a bit of **elicitation – analysis – specification – verification** at the same time."*
* **Figure 1.6 (The RE Spiral Process):** Iteratively loops outward from `Start` through four quadrants:
  1. **Domain understanding and elicitation** $\rightarrow$ *(Alternative proposals)*
  2. **Evaluation and negotiation** $\rightarrow$ *(Agreed requirements)*
  3. **Specification and documentation** $\rightarrow$ *(Documented requirements)*
  4. **Quality assurance** $\rightarrow$ *(Consolidated requirements)*

### The 5 Components of an Elicitation Plan (Slides 25–26)

| Plan Element | What You Define | Example |
| :--- | :--- | :--- |
| **1. Objectives** *(Why?)* | Purpose of the elicitation (validate market data, explore usage scenarios, develop requirements). | Explore daily check-in workflows for clinic receptionists. |
| **2. Strategies & Processes** *(How?)* | Combination of approaches tailored to stakeholder types and count (surveys/questionnaires, workshops, interviews). | Questionnaire for 200 patients + 1-on-1 interviews with 5 doctors + 1 workshop with receptionists. |
| **3. Products** *(Outputs)* | Written, audio, video notes and documentation — typically **un-organized, redundant, and incomplete** at first. | Recorded interview audio, whiteboard photos, raw bulleted notes. |
| **4. Estimates** *(Who & When?)* | Identify development & customer participants, estimate elicitation effort, schedule resources. | 2 analysts + 4 clinic staff, 30 total hours across 2 weeks. |
| **5. Risks** *(What could go wrong?)* | Identify impeding factors (e.g., **hostile stakeholders**), plus each risk's **severity**, **likelihood of occurrence**, and **mitigation strategy**. | *Risk:* Head nurse is unavailable (High severity, Medium likelihood) → *Mitigation:* Schedule two short 20-min sessions instead of one 2-hour meeting. |

---

## 8. The 4 Classic Elicitation Syndromes (Leffingwell & Widrig — Slides 27–31)

Authors **Dean Leffingwell and Don Widrig** identified **4 famous human/psychological problems** that happen in almost every software elicitation effort:

### 1. The "Yes, But" Syndrome (Slides 27–28)
* **What it is:** Unlike a physical chair or car, users cannot easily imagine software until they see it. The first time they see a working screen, their reaction is either *"Wow, this is cool!"* OR ***"Yes, but... now that I see it, what about THIS? Wouldn't it be nice if..."***
* **Nature:** Completely normal **human nature**; tends to be **user-interface (UI) centric** (the user touchpoints).
* **How to handle it:**
  * Use early techniques (mockups, prototypes) to get the *"yes, buts"* out **early**.
  * **Anticipate** them and budget extra **time and resources for feedback**.

> **Real-Life Example:** You build a student GPA calculator exactly as asked. The moment a student sees it, they say: *"Yes, this works, **but** what if I want to simulate retaking a failed course to see how my cumulative GPA changes?"*

---

### 2. The "Undiscovered Ruins" Syndrome (Slides 27 & 29)
* **What it is:** The more requirements you uncover, the more you realize might still be hidden. Teams struggle to know **when elicitation is finished** (*"Have we found all requirements, or at least enough?"*).
* **Analogy:** Like asking an archaeologist, ***"How many undiscovered ruins are left underground?"*** — by definition, you can't know what you haven't found!
* **How to handle it:**
  * First **scope** the elicitation effort tightly by defining the specific **problem(s)** to solve.
  * Use effective discovery techniques to find critical "ruins" and get **stakeholder buy-in** on when the set is sufficient.

---

### 3. The "User and Developer" Syndrome (Slides 27 & 30)
* **What it is:** Profound differences in background, mindset, and language between users and developers make communication difficult.
* **The 4 Characteristics & Recommended Responses (Memorize This Table!):**

| Characteristic (The Problem) | Recommended Response (The Fix) |
| :--- | :--- |
| **1.** Users do not know what they want, OR they know what they want but **cannot articulate it**. | Recognize and appreciate users as **domain experts**; try **different techniques**. |
| **2.** Users *think* they know what they want **until developers give them what they said they wanted**. | Provide **alternative elicitation techniques earlier**: **storyboards, role playing, prototypes**, etc. |
| **3.** **Analysts think they understand user problems better** than users do. | Put the analyst in the **user's place**; try **role playing** for an hour or a day! |
| **4.** **Everybody believes everybody else is politically motivated.** | Accept it — **it's part of human nature, so let's get on with the program!** |

---

### 4. "The Sins of Your Predecessors" Syndrome (Slides 27 & 31)
* **What it is:** Past bad experiences poison trust between **marketing (users)** and **developers**. Because they don't trust each other:
  * **Marketing asks for EVERYTHING** *(expecting half to be cut)*, AND
  * **Developers commit to NOTHING** *(afraid of being blamed for impossible deadlines)*.
* **Why it happens (People remember the past!):**
  * Past "quality programs" that promised things would change and failed.
  * Previous projects with vague requirements that delivered short of expectations.
  * Teams that **"unilaterally" cut important features** out of the last release without consulting users.
* **How to overcome it (3 Rules):**
  1. Build **trust, slowly**.
  2. Do **NOT over-commit** to features, schedule, or budget.
  3. Build credibility/success by **delivering the highest-priority features early** in the process.

> **Real-Life Example:** If an IT team previously promised a new HR portal in 3 months, delivered it 6 months late, and silently deleted the vacation-tracking tab, HR will mistrust the *next* IT team from day one—even if the engineers are brand new! Delivering a working, bug-free vacation-tracking MVP in Week 4 starts rebuilding trust.

---

## 9. Social and Organizational Factors ("No System Is an Island") (Slides 32–33)

### "No System Is an Island Unto Itself" (Slide 32)
* Every software system exists and operates inside a **technical AND social context**.
* **Social and organizational factors often DOMINATE system requirements.**
* Discovering them is **difficult and time-consuming** for **3 key reasons**:
  1. Developers are usually **outsiders** to the organization.
  2. People **don't always tell the truth** (due to office politics, fear, or embarrassment).
  3. Awareness of one's own **"culture"** is hard *(fish don't notice the water they swim in!)*.

### How Organizational Politics Cut Across Every Aspect of a System (Slide 33 Example)
Consider building a management dashboard that lets **senior managers access data directly without going through middle managers**. Look at the ripple effects across the entire system:
1. **Usability Impact:** The interface must be **simple enough** for busy senior managers to operate directly.
2. **Resistance Impact:** **Middle managers** may feel **threatened or encroached upon** (losing their gatekeeper role) and actively resist the new system.
3. **Behavioral Distortion:** **Lower-level users** may focus on activities that **impress senior managers** (gaming visible metrics) instead of doing what they actually ought to be doing.
4. **Workarounds / Hiding Data:** Users dislike **"random spot checks"** and may invent clever ways of **hiding** what they are doing from the system!

> **Everyday Real-Life Example:** A delivery company installs live GPS & idle-time tracking software so executives can monitor drivers directly. Instead of improving efficiency, supervisors feel bypassed, and drivers deliberately leave engines running or spoof stops so their dashboard numbers "look good" to senior management. Ignoring social dynamics ruins technically sound software!

---

# Quick-Study Cheat Sheet

### High-Yield Facts & Numbers
* **4 Components of Business Requirements:** Opportunity, Objective & Success Criteria (*quantitative & measurable*), Customer/Market Needs, Business Risks (*of developing OR not developing*).
* **4 Main Sections of Vision & Scope Document:** (1) Business Requirements, (2) Vision of the Solution, (3) Scope & Limitations, (4) Business Context.
* **RE Iceberg Ratio (Slide 15):** **20% Science** (above water: metrics, standards, tools, methods, techniques, templates, training, characteristics) vs. **80% Art** (below water: communication, negotiating, language, problem solving, expectations, assumptions, interpretation, judgement, perception, listening skills, background, culture).
* **Meaning of Elicitation:** *"To bring out, to evoke, to call forth"* (evoke and provoke — not passive collection!).
* **First Elicitation Document:** Mainly user requirements & elicitation notes; typically **incomplete, disorganized, and inconsistent** (and redundant).
* **3 Threats Perceived by Stakeholders (Slide 22):** (1) Loss of jobs, (2) Loss of autonomy/powers/privileges, (3) Loss of recognition/visibility of work.
* **5 Elements of Elicitation Planning (Slides 25–26):** Objectives, Strategies & Processes, Products, Estimates, Risks (*factors, severity, likelihood, mitigation*).
* **4 Leffingwell & Widrig Syndromes (Slide 27):**
  1. **"Yes, But"** → UI-centric, human nature → get them out early, budget feedback time.
  2. **"Undiscovered Ruins"** → hard to know when done (archaeologist analogy) → scope by defining problems first + stakeholder buy-in.
  3. **"User and Developer"** → communication gap → treat users as domain experts, use prototypes/storyboards/role-playing, accept politics as human nature.
  4. **"Sins of Your Predecessors"** → broken trust (marketing wants everything, devs commit to nothing) → build trust slowly, don't over-commit, deliver highest-priority features early.
* **3 Reasons Social/Org Factors Are Hard to Uncover (Slide 32):** Developers are outsiders, people don't always tell the truth, hard to be aware of one's own culture.

---

# Practice Quiz: Multiple-Choice Questions (20 MCQs)

Choose the **single best answer** for each question (strictly covering Slides 1–33).

**1. Which component of Business Requirements expresses the important business benefits of a product in a *quantitative and measurable* way?**
- A) Business Opportunity
- B) Business Objective and Success Criteria
- C) Customer or Market Needs
- D) Business Risks

**2. According to Slide 5, what should be done with a proposed requirement that does NOT help achieve the defined business objective?**
- A) Keep it as a hidden non-functional requirement
- B) Defer it automatically to Version 1.0
- C) It should NOT be included
- D) Convert it into a project assumption

**3. In the Vision and Scope Document, where are *pending industry standards, government regulations, and third-party suppliers* documented?**
- A) Major dependencies (under Vision of the Solution)
- B) Limitations (under Scope and Limitations)
- C) Project Priorities (under Business Context)
- D) Business Opportunity (under Business Requirements)

**4. Under *Limitations* in the Vision and Scope Document, what important practice should a team follow regarding rejected requirements?**
- A) Delete all records of rejected requirements to keep the document clean
- B) Record rejected requirements along with the reason for rejecting them
- C) Hide them from stakeholders to avoid conflict
- D) Move them directly into the Operating Environment section

**5. Which section of the Vision and Scope Document covers *Project Priorities* and *Operating Environment*?**
- A) Business Requirements
- B) Vision of the Solution
- C) Scope and Limitations
- D) Business Context

**6. What does the word *"elicitation"* literally mean according to Slide 11?**
- A) To formally sign a legal software contract
- B) To passively collect a checklist from managers
- C) To bring out, to evoke, to call forth
- D) To translate code into user manuals

**7. In the Slide 12 Venn diagram connecting the *Problem Domain* and the *Solution System*, what sits at the *interface* between them?**
- A) Business Risks
- B) The Specification (description of the Solution System needed to satisfy the Problem Domain)
- C) Only the hardware components
- D) The Vision Statement

**8. A stakeholder insists on specifying exact database column names before system boundaries are even agreed upon. Which category of elicitation risk/challenge does this represent?**
- A) Problems of scope
- B) Problems of volatility
- C) Sins of your predecessors
- D) Undiscovered ruins

**9. When stakeholders refuse to commit to a written set of requirements and continuously change their minds, this is classified under:**
- A) Problems of scope
- B) Problems of understanding
- C) Problems of volatility
- D) Operating environment constraints

**10. According to the PMI "Art vs. Science" iceberg diagram (Slide 15), what percentage of Requirements Engineering is considered *Art* (below water), and which items belong to it?**
- A) 20% Art — Metrics, Standards, Tools, Templates
- B) 80% Art — Communication, Negotiating, Listening Skills, Assumptions, Culture
- C) 50% Art — Training, Methods, Characteristics
- D) 80% Art — Metrics, Standards, Methods, Techniques

**11. Which of the following is TRUE about *Pre-existing systems* as a source of requirements (Slide 16)?**
- A) They must always be modern cloud-based software systems
- B) They are not necessarily software systems
- C) They should never be examined to avoid bias
- D) They only provide non-functional constraints

**12. When software is developed for the *general public* (consumer market), which stakeholder can play the role of the customer/client?**
- A) Safety inspector
- B) Interacting systems expert
- C) Market research specialist / Marketing department
- D) Database administrator

**13. Which stakeholder is specifically responsible for determining whether a project is *technically and economically feasible*, estimating cost and time, and educating the client on innovative technologies?**
- A) Domain Expert
- B) Software Engineer
- C) Inspector
- D) End User

**14. When selecting *Users* as stakeholders for elicitation (Slide 18), which guideline is explicitly recommended?**
- A) Only select senior executives and ignore junior staff
- B) Exclude users with disabilities to keep the first version simple
- C) Include different levels of seniority, do not neglect interest groups (including users with disabilities), and choose responsible, motivated users who speak with authority
- D) Avoid talking to users who have experience with competitors' products

**15. Which of the following is NOT one of the three perceived threats that can make stakeholders resist elicitation (Slide 22)?**
- A) Loss of jobs caused by the improved system
- B) Loss of autonomy, powers, or privileges
- C) Threat to the recognition and visibility of their work
- D) Fear that the software will run on a newer programming language

**16. During elicitation planning (Slide 26), what three attributes should be assessed for every identified elicitation *risk*?**
- A) Budget, deadline, and programming language
- B) Severity, likelihood of occurrence, and mitigation strategy
- C) Scope, vision, and operating environment
- D) Usability, portability, and reliability

**17. The first time a client sees a working prototype screen, they exclaim: *"Wow, nice! Yes, but now that I see it, wouldn't it be great if we also added a quick-filter button here?"* Which Leffingwell & Widrig syndrome is this?**
- A) Undiscovered Ruins
- B) The "Yes, But" syndrome
- C) The "Sins of Your Predecessors" syndrome
- D) The "User and Developer" syndrome

**18. A project team keeps finding more edge-case requirements every week and asks: *"How do we ever know when we are done with elicitation?"* This illustrates which syndrome?**
- A) "Yes, But" syndrome
- B) "Undiscovered Ruins" syndrome
- C) "Sins of Your Predecessors" syndrome
- D) Social isolation syndrome

**19. In the *"Sins of Your Predecessors"* syndrome, because of past mistrust, marketing asks for everything while developers commit to nothing. What is one recommended way to overcome this?**
- A) Promise every requested feature upfront to win them back immediately
- B) Unilaterally cut low-value features secretly right before launch
- C) Build trust slowly, do not over-commit, and deliver highest-priority features early
- D) Exclude marketing from all elicitation meetings

**20. In the Slide 33 organizational example (a system allowing senior managers to access data directly without going through middle managers), what unintended behavior might *lower-level users* exhibit?**
- A) They may completely stop using computers altogether
- B) They may concentrate on activities that impress senior managers rather than what they ought to be doing, and devise ways to hide work from random spot checks
- C) They will automatically become software engineers
- D) They will immediately ask for a more complex user interface

<details>
<summary><strong>Click to Reveal MCQ Answer Key & Explanations</strong></summary>

1. **B** — Business Objective and Success Criteria state benefits in a quantitative and measurable way (Slide 4).
2. **C** — Slide 5 explicitly states: *"Requirements that do not help achieve business objective should not be included."*
3. **A** — Pending standards, regulations, other projects, suppliers, and partners are Major Dependencies under Vision of the Solution (Slide 6).
4. **B** — Limitations should record rejected requirements **along with the reason** for rejecting them (Slide 7).
5. **D** — Business Context contains Project Priorities and Operating Environment (Slide 8).
6. **C** — Elicitation means *"to bring out, to evoke, to call forth"* (Slide 11).
7. **B** — The Specification describes the Solution System needed at the interface to satisfy the Problem Domain (Slide 12).
8. **A** — Inadequately defined boundaries and unnecessary technical details are **Problems of scope** (Slide 13).
9. **C** — Refusing to commit to written requirements is a **Problem of volatility** (Slide 14).
10. **B** — 80% is Art (communication, negotiating, listening, language, assumptions, culture, etc.); 20% is Science (metrics, standards, tools, methods, templates, etc.) (Slide 15).
11. **B** — Pre-existing systems are *not necessarily software systems* (Slide 16).
12. **C** — Marketing department (Slide 17) / Market research specialist (Slide 21) can play the role of customer for general-public consumer products.
13. **B** — Software Engineer determines technical/economic feasibility, estimates cost & time, and educates clients on tech (Slide 20).
14. **C** — Slide 18 emphasizes including interest groups (expert users & users with disabilities), varied seniority, and responsible/motivated users with authority.
15. **D** — The three threats on Slide 22 are loss of jobs, loss of autonomy/powers/privileges, and loss of recognition/visibility.
16. **B** — Slide 26 lists: Severity, Likelihood of occurrence, and Mitigation strategy for each risk.
17. **B** — Classic UI-centric *"Yes, but, now that I see it..."* human reaction (Slide 28).
18. **B** — "Undiscovered Ruins" compares knowing when elicitation is done to asking an archaeologist how many undiscovered ruins remain (Slide 29).
19. **C** — Slide 31 recommends building trust slowly, not over-committing, and delivering highest-priority features early.
20. **B** — Slide 33 notes lower-level users may focus on impressing senior managers rather than doing what they should, and may hide work from "random spot checks."

</details>

---

# Practice Quiz: True / False Questions (15 Questions)

Decide whether each statement is **True** or **False** (strictly covering Slides 1–33).

1. **T / F:** Business risks only examine the risks of *developing* a product, not the risks of *not developing* it.
2. **T / F:** In the Vision and Scope Document, *Limitations* describe what the system is NOT, while *Concept and range* describe what the system IS.
3. **T / F:** Good software tools and technology can fully substitute for adequate social interaction during requirements elicitation.
4. **T / F:** The first document produced by requirements elicitation is expected to be complete, well-organized, and 100% consistent.
5. **T / F:** According to the PMI iceberg model, 80% of Requirements Engineering is Science (tools, templates, metrics) and 20% is Art (communication, listening, culture).
6. **T / F:** For an internal company software product, the client is probably a product manager.
7. **T / F:** A meteorologist helping design a weather forecasting system is an example of a *Domain Expert* stakeholder.
8. **T / F:** Stakeholders usually treat participating in requirements elicitation as their #1 daily priority rather than a supplementary task.
9. **T / F:** Requirements elicitation is strictly sequential—you must completely finish elicitation before doing any analysis, specification, or verification.
10. **T / F:** Elicitation planning often uses a *combination* of approaches (such as surveys, workshops, and interviews) depending on the types and number of stakeholders.
11. **T / F:** The *"Yes, But"* syndrome tends to be user-interface centric and is simply part of human nature.
12. **T / F:** When analysts think they understand user problems better than users do (part of the *User and Developer* syndrome), a recommended response is putting the analyst in the user's place via role-playing for an hour or a day.
13. **T / F:** To overcome *"The Sins of Your Predecessors"*, teams should over-commit to aggressive schedules and features to prove they are motivated.
14. **T / F:** Social and organizational factors often dominate system requirements, yet are hard to uncover partly because developers are usually outsiders and people don't always tell the truth.
15. **T / F:** Requirements do not fall from the sky—some are hidden, while others are so obvious and implicit that stakeholders forget to mention them.

<details>
<summary><strong>Click to Reveal True / False Answer Key & Explanations</strong></summary>

1. **False** — Business risks include major risks associated with developing **OR NOT developing** the product (Slide 4).
2. **True** — Slide 7 defines Concept/range as *what the system is* and Limitations as *what the system is not*.
3. **False** — Slide 13 explicitly states: *"Good technology and good tools help, but **cannot substitute** adequate social interaction."*
4. **False** — Slides 12 and 25 emphasize that the first elicitation document/products are generally **incomplete, disorganized, redundant, and inconsistent** (*"but we must start somewhere!"*).
5. **False** — It is the **opposite**: **20% Science** (above water) and **80% Art** (below water) (Slide 15).
6. **True** — Explicitly stated on Slide 17.
7. **True** — Explicitly given as an example on Slide 19.
8. **False** — Stakeholders are busy with daily routines and see elicitation as a **supplementary task** (Slide 22).
9. **False** — Elicitation is **incremental** and iterative (Spiral Figure 1.6): *"You always do a bit of elicitation – analysis – specification – verification at the same time"* (Slide 24).
10. **True** — Explicitly stated on Slide 25.
11. **True** — Explicitly stated on Slide 28.
12. **True** — Directly from the Characteristic → Response table on Slide 30.
13. **False** — Slide 31 explicitly warns: **"Do not over-commit to features, schedule, or budget."**
14. **True** — Explicitly stated on Slide 32 (*"No system is an island unto itself"*).
15. **True** — Explicitly stated on Slide 14.

</details>
