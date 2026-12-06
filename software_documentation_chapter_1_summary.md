# Software Documentation — Chapter 1: Understanding Task Orientation & Task Lists (Complete Study Summary)

> **Course:** Software Documentation — Department of Software Engineering, The Hashemite University  
> **Instructor:** Dr. Hani Bani-Salameh (`hani@hu.edu.jo`)  
> **Sources Synthesized:** All 5 Chapter 1 PDFs (*Lecture 1 Slides, Lecture 1 Detailed Explanation with Examples, Lecture 2 Slides, Lecture 2 Explanations Slides 1–22, and Lecture 2 Explanations Slides 23–36*)  
> **Purpose:** Complete, standalone study guide containing every concept, diagram, comparison, case study, and practical example from the chapter.

---

## Table of Contents

1. [Introduction to Software Documentation & SDLC Context](#1-introduction-to-software-documentation--sdlc-context)
2. [Core Definitions: Software Documentation & Task Orientation](#2-core-definitions-software-documentation--task-orientation)
3. [The 9 Strategies That Encourage Task Orientation](#3-the-9-strategies-that-encourage-task-orientation)
4. [Complete Case Study: Home Automation System User Guide](#4-complete-case-study-home-automation-system-user-guide)
5. [Principles of Software Documentation & The Manual Writer's Role](#5-principles-of-software-documentation--the-manual-writers-role)
6. [The Default Manual & Default User vs. Task-Oriented User](#6-the-default-manual--default-user-vs-task-oriented-user)
7. [The 3 Forms of Software Documentation (Tutorials, Procedures, References)](#7-the-3-forms-of-software-documentation-tutorials-procedures-references)
8. [Processes of Software Documentation & The Usability Process](#8-processes-of-software-documentation--the-usability-process)
9. [Part II: Task Lists & Task Descriptions](#9-part-ii-task-lists--task-descriptions)
10. [Quick-Review Summary Sheet](#10-quick-review-summary-sheet)

---

## 1. Introduction to Software Documentation & SDLC Context

### Where Documentation Fits in the Software Life Cycle
Every stage of software engineering produces essential documentation, culminating in **user documentation** once the software is delivered:

```mermaid
flowchart LR
    IDEA(("IDEA")) --> REQ["Req. Specifications\n• Functional\n• Non-Functional\n• Domain\n• System"]
    REQ --> DEV["Development\n• Design (UML: Use Cases,\n  Class, Sequence)\n• Implementation\n  (Code comments)"]
    DEV --> TEST["Testing"]
    TEST --> DEL(("SW is\ndelivered"))

    REQ --> SRS[/"SRS Document"/]
    DEV --> ADD[/"Architectural Design\nDocument"/]
    TEST --> TC[/"Test Cases"/]
    DEL --> USER["User Documentation Needed\nto Understand the SW:\n• Tutorials\n• References\n• Procedures"]
```

### Course Overview & Chapter 1 Goals
* **Course Objectives:** Equip students with writing skills to find practical steps to start and complete projects successfully, and explore software documentation as both a **discipline** and a **profession**.
* **Course Organization:**
  * **Part 1:** Forms of software documentation — introduces **task orientation** and the three forms (**Tutorials, Procedures, References**).
  * **Part 2:** The **task-oriented software documentation process**.
  * **Part 3:** The **software architecture documentation process**.
* **Fundamental Questions of Software Documentation:** *What is it? Why do we need it? Who uses it? How do we develop it? When do we develop it? Where do we start?*
* **Chapter 1 Objectives:** Help documentation writers achieve **two core goals**:
  1. Encourage users to **learn** the program (**Proficiency**).
  2. Encourage users to **apply** the program to workplace problems (**Efficiency**).
  * **The One Golden Principle:** *Always make the software **easy to use** and **usable**.*

---

## 2. Core Definitions: Software Documentation & Task Orientation

### 2.1 Software Documentation
Two complementary definitions from the chapter:
1. *"A **form of writing**, for both **print and online media**, that **supports the efficient and effective use of software** in its **intended environment**."*
2. *"A written text or illustration that accompanies computer software. It either explains **how it operates** or **how to use it**, and may mean different things to people in different roles."*

#### Breaking Down the 4 Key Phrases
1. **"A form of writing":** It is **structured**, clear, precise, and uses appropriate technical language — not casual notes or random comments *(e.g., a structured PDF User Manual for Microsoft Word)*.
2. **"For both print and online media":** Includes printed booklets/CD manuals *(print)* as well as PDFs, web pages, wikis, and integrated online help systems like Adobe Photoshop Help *(online)*.
3. **"Supports the efficient and effective use of software":** Helps users complete tasks accurately, save time, and reduce errors through step-by-step guides, screenshots, examples, and troubleshooting *(e.g., a help guide for Excel formulas)*.
4. **"In its intended environment":** Content must fit the actual setting (OS, industry, user role) and knowledge level *(e.g., hospital software manuals use patient/doctor/record examples; web developer API docs use code snippets and integration guides)*.

> **Why It Matters:** Documentation is the **bridge between software and people**. It helps **users** work faster, **developers** maintain/upgrade code, and **organizations** train staff while reducing support costs.

---

### 2.2 Task Orientation
Two complementary definitions:
1. *"An approach to software documentation that presents information in **chronological order** based on the **user's workplace sequences**."*
2. *"A **design strategy** for software documentation that attempts to increase user **knowledge of an application program** by **integrating the software with the user's work environment**."*

#### Core Philosophy
* Any manual that clearly shows the **connection between the user's work and the program** is **task-oriented**.
* **Key Principle:** A task-oriented manual **adapts the software to the user's job**, rather than forcing the user to adapt their job to the software! **Scenarios** and **examples** are crucial for achieving this.
* It focuses on **what to do, when to do it, and why it matters** — turning abstract features into meaningful job actions.

#### Feature-Oriented vs. Task-Oriented Documentation

| Aspect | Feature-Oriented Documentation *(Traditional)* | Task-Oriented Documentation *(Modern / User-Focused)* |
| :--- | :--- | :--- |
| **Organization** | Organized by menus, buttons, or software features | Organized by the real tasks users perform in chronological workflow order |
| **Core Question** | *"What does this button do?"* | *"What does the user want to achieve, and what steps do they follow?"* |
| **Learning Style** | Theoretical / isolated feature descriptions | Practical, job-related, **learn by doing** — reduces confusion & saves time |
| **Example (File Menu)** | *"The File menu allows you to open, save, and print."* | *"To print a report: open the File menu, select Print, and choose the report name."* |
| **Example (Teacher LMS)** | *"The 'Upload' button lets you add files."* | *"To share lesson slides: 1. Open course page → 2. Click Upload → 3. Select PowerPoint → 4. Click Save."* |
| **Example (Hospital)** | *"Click the 'Add Patient' button."* | *"To admit a new patient: 1. Open patient module → 2. Click Add Patient → 3. Enter details → 4. Assign room."* |

#### More Workplace Sequence Examples
* **Sales Management System (Complete a Sale):** `Log in → Search customer record → Add items → Apply discounts → Generate invoice → Print/email receipt`.
* **Hospital Management System:** `Register new patient → Assign doctor → Record diagnosis → Schedule follow-up`.
* **School Administration (Register Student):** `Open Student module → Enter personal details → Assign to class → Save record`.
* **Online Shopping (Confirm Order):** `Open order list → Check payment → Update status to 'Shipped' → Send confirmation email`.

#### Textbook Visual Example: *Figure 1.1 — Getting Started with PV-Wave*
This classic scientific software manual page demonstrates task orientation using **5 key design elements**:
1. **Motivating Introduction:** Emphasizes discovery and efficiency (what scientific end users care about).
2. **Balanced Images:** Visually connect real-world tasks (observing a galaxy via telescope) to software tasks (plotting an intensity graph).
3. **Cartoon Character:** Humanizes the program and creates a relatable user role model.
4. **Scenario (Story):** Narrates first-person steps showing how the user controls the program (*"I'll open a view window... drag the line..."*).
5. **Meaningful Example:** Shows the user accomplishing real, valuable scientific work (finding peak intensity), not clicking random buttons.

---

## 3. The 9 Strategies That Encourage Task Orientation

To build practical, user-friendly manuals aligned with real workflows, documentation writers apply **9 core strategies**:

### Strategy 1: Emphasize Problem Solving
* Documentation must be **solution-oriented, not feature-oriented**. Users open a manual when they face a problem or need to accomplish a workplace goal, such as:
  * *"How can I organize this project?"*
  * *"Where and how can I find this specific data?"*
  * *"How can I complete this specific task?"*
* Include an **"introductory overview"** that helps users recognize not only the steps to follow, but also the **goals and objectives** of the software.
* **Example:** Instead of *"This button creates a new project,"* write *"How to create and organize a new project for team collaboration"* (e.g., explaining how to build a Gantt chart, assign tasks, and track progress).

### Strategy 2: Provide Task-Oriented Organization
* Structure chapters and help topics to match the **logical chronological sequence of tasks** users actually perform — **NOT** alphabetically or by menu layout.
* Reduces cognitive load and prevents frustrating searches.
* **Examples:**
  * *Word processor:* `Open a file → Type words → Save the file → Print/Exit`.
  * *Photo editor:* `Importing Photos → Basic Adjustments → Applying Filters → Exporting Images` *(rather than random alphabetical entries like Brightness, Contrast, Export)*.

### Strategy 3: Encourage User's Control of Information *(Think About Scenarios)*
* Users must feel **in charge of the program**, deciding what the program does for them — never the other way around.
* Documentation should show users how to **make key decisions, supply key information, customize settings, and control program outputs**. When users feel in control, they trust the software and experience less frustration.
* **Examples:**
  * *Database search:* Letting the user choose what to search (name/ID/title), apply filters (grade/year), and pick which columns/results to show (vs. searching everything blindly).
  * *Photo editor:* Explaining manual brightness/contrast/color controls instead of only *"Click Auto-Enhance."*
  * *YouTube / Netflix:* Being able to turn autoplay **on or off** (forced autoplay = loss of control).
  * *Phone notifications:* Choosing which apps notify you, sound/vibration, and Do-Not-Disturb hours.
  * *Printing:* Choosing page range, copies, and color vs. B&W (auto-printing the whole file = bad control).
  * *Classroom software:* Asking *"Do you want to save changes / overwrite or save a copy?"* and providing **Undo** (vs. silently overwriting a student's file).

### Strategy 4: Orient Pages Semantically
* **Semantic orientation** means *"arranging the elements of the page meaningfully, according to the elements of the job the user needs to perform."*
* **How to do it:**
  1. Put **important elements first** (don't bury steps under walls of theory!).
  2. Use **larger fonts** and clear descriptive headings.
  3. Employ **visuals and graphics** (screenshots, icons, tip boxes) to balance text.
* **Real-Life Example ("How to Make Tea"):**
  * *Bad semantic order:* History of tea → Types of tea leaves → Finally say *"Boil water."*
  * *Good semantic order (job-focused):* `1. Boil water → 2. Put tea bag in cup → 3. Pour hot water → 4. Wait 3 minutes → 5. Add sugar/milk (optional)`.
* **Software Example ("Insert a Table in Word"):** Start with a clear title (**Insert a Table**), numbered steps immediately, screenshot right beside the step, and a highlighted tip box (*"Use Tab to move to next cell"*).

### Strategy 5: Facilitate Both Routine and Complex Tasks
Documentation must serve **both beginners and experienced users** by supporting two distinct kinds of tasks:

| Dimension | Routine Tasks *(Simple + Repeated)* | Complex Tasks *(Harder + Requires Knowledge)* |
| :--- | :--- | :--- |
| **Mindset** | **"Follow steps"** (`Do A → B → C`) | **"Think + decide"** (`Choose method → Set rules → Check results`) |
| **Characteristics** | Frequent, standard conventional procedures, little deep thinking, users want them **fast** | Less frequent, requires **user knowledge/experience**, planning, choices (*"If X, do Y"*), multiple valid ways |
| **Software Examples** | Save file, open file, delete record, print, log in/out, upload file, rename folder | Calculate employee salaries in Excel, annual performance reports, filtered DB queries, dashboards, setting permissions, troubleshooting errors |
| **Smartphone Example** | Turn on Wi-Fi, send message, take photo | Backup & restore data, set parental controls, fix storage issues |
| **How to Document** | **Quick help:** Short numbered procedures, clear menu/button names, screenshots/icons | **Deep help:** Explain goal first, show sample data/example table, include formulas & decision points, list common mistakes & troubleshooting tips |

> **Key Takeaway:** Routine tasks can often be guessed or learned quickly, whereas users struggle most with **complex tasks**. Therefore, **if a manual helps users perform complex tasks, they will value it much more!**

### Strategy 6: Design for Users
* Design manuals around **user needs**, NOT rigid pre-made templates or what simply looks "nice" *(one fixed template fails either beginners who need examples/explanations or experts who need shortcuts/quick references)*.
* Requires **extensive User Analysis** before writing (via interviews, surveys, observation): *Who are the users? What do they do most often? What mistakes do they make? What words do they use? Where do they get stuck?*
  * *Example:* New employees need basic steps and definitions; IT staff need configurations, error codes, and advanced troubleshooting.
* **User-driven design must allow users to do 3 things:**
  1. **Find what they need quickly** — clear task-based headings (*"How to Log In"* instead of *"Account Authentication Protocol"*), search box, table of contents, index.
  2. **Understand what they find easily** — simple everyday words (*"Enter your username and password, then click Log in"* instead of *"Authenticate using credentials via the interface"*), screenshots, examples, warnings.
  3. **Use/apply what they understand appropriately** — show expected output (*"What you should see after"*), prerequisites (*"What you need before you start"*), common mistakes (e.g., wrong Excel cell references, missing parentheses, dividing by zero), and troubleshooting (*"If you see this error, do this..."*).
* **Real-Life Analogy:** User-driven manuals are **"traveler maps"** (clear signs, landmarks, *"You are here"*), NOT **"map-maker maps"** (complicated symbols and unclear routes).

### Strategy 7: Facilitate Communication Tasks
* Users rarely use software in isolation — they use software to **communicate about their work** (sharing reports, data, and files).
* Manuals should focus on how users communicate through the program rather than narrowly listing isolated features.
* **Communication tasks depend on workplace roles** *(e.g., an accountant exports CSV spreadsheets for finance; a project manager emails progress reports)*.
* **Supporting functions:** Print functions, report functions, disk output, export, and file/data transfer functions.
* Designers must observe **how users share info**, **which tools they use** (email, shared drives, cloud), and **what obstacles they face** (e.g., file format mismatches).
* **Examples:**
  * *Printing:* Instead of *"Click File → Print,"* write *"To share your monthly report with your team, go to File → Print, select the printer, and choose 'Landscape' for better readability."*
  * *University Assignment Submission:* Instead of listing disconnected buttons (*Upload, Save, Disk output, Format selection*), present a single clear communication task: **Submit Assignment** (`1. Choose course → 2. Upload assignment → 3. Add comments → 4. Click Submit`).

### Strategy 8: Encourage User Communities
* Documentation should actively encourage users to **connect with and rely on other users** of the program.
* **Why peers matter:** Other users (*even non-experts*) often give uniquely valuable, practical help because they truly **understand real workplace job demands**.
* Modern user communities include **online forums, user groups, blogs, YouTube channels, and social media groups** *(e.g., Excel forums where users trade formulas and templates)*.
* Manuals should include direct **links or QR codes** inviting users to join communities (*"Join our online Excel Community to share tips or ask questions"*).

### Strategy 9: Support Cognitive Processing
* **Cognitive processing** is how people think, learn, and understand information.
* When completing tasks, users rely on internal mental models called **cognitive schemas** (*their existing mental framework of how things work*).
* Manuals support cognitive schemas by using simple language, familiar analogies, and logical sequences — helping users **learn**, **process**, and **apply** information at an **increasingly faster rate**:
  1. **Learn New Tasks Faster:** Users never start from zero; their brain links the new task to prior experience *(e.g., submitting a monthly report feels just like attaching a file in Gmail or WhatsApp)*.
  2. **Process Instructions Faster:** Logical sequences match existing mental patterns *(e.g., `Open → Select File → Print → Choose Printer → OK` is instant, whereas unfamiliar jargon like `Output Interface → Hardcopy Device Selection → Execute Print Function` breaks the schema and causes errors)*.
  3. **Apply & Transfer Learning in Real Work:** Once a **task schema** forms, users can repeat the task independently without re-reading the manual and **transfer** that knowledge to new tasks *(e.g., learning `Copy → Paste` to a USB drive transfers easily to uploading files to the Cloud; learning to submit one university assignment transfers to uploading projects, lab reports, and internship files)*.

---

## 4. Complete Case Study: Home Automation System User Guide

**Scenario:** You are a technical writer creating a comprehensive, task-oriented user guide for a **home automation mobile app** controlling lights, thermostats, and security cameras, used by **both beginners and experienced users**.

| Strategy Applied | Concrete Design Implementation in the User Guide |
| :--- | :--- |
| **1. Emphasize Problem Solving** | • **Introduction:** Overview of system benefits & addressing common user concerns.<br>• **Troubleshooting Section:** Dedicated chapter with step-by-step solutions & tips for common issues. |
| **2. Task-Oriented Organization** | • **Chapter Structure:** Divided by device categories (*Lights, Thermostats, Security Cameras*).<br>• **Task Subsections:** Specific user tasks inside each chapter (*"Setting Up Lights," "Adjusting Thermostat Settings," "Managing Security Cameras"*). |
| **3. User's Control (Scenarios)** | • **Scenario Introductions:** Start each chapter with daily-life usage scenarios.<br>• **Scenario-Based Navigation:** Let users jump straight to the devices they care about. |
| **4. Orient Pages Semantically** | • **Clear Descriptive Headings:** Reflect exact goals (*"Setting Up Lights for Different Moods"*).<br>• **Table of Contents & Index:** Detailed navigation aids for fast lookup. |
| **5. Routine & Complex Tasks** | • **Progressive Learning:** Start chapters with beginner routine tasks (*"Turning On Lights," "Setting Basic Thermostat Schedules," "Controlling Lights Remotely"*).<br>• **Advanced Sections:** Gradually introduce complex features (*"Creating Custom Lighting Scenes"*). |
| **6. Design for Users** | • **Clean Layout:** Modern, readable design with generous spacing.<br>• **Visuals:** Annotated screenshots, diagrams, and icons guiding app navigation and setup. |
| **7. Communication Tasks** | • **Support Contact Info:** Dedicated *"Need Help?" / "Contact Support"* section (phone & email).<br>• **Online Resources:** Direct links to FAQs, troubleshooting guides, video tutorials, and forums. |
| **8. User Communities** | • **User Stories:** Real-life stories/recommendations showing how other users benefit.<br>• **Community Links:** QR codes & links to user communities, social media groups, and forums. |
| **9. Support Cognitive Processing** | • **Everyday Language:** Use familiar analogies *(e.g., describe automation as a **"smart schedule"** for devices)*.<br>• **Glossary:** Technical term glossary + brief inline explanations on first appearance. |

*(Also spans all 3 documentation forms: **Tutorials** like "How to connect smart lights," **Procedures** like "How to schedule your thermostat," and **References** like "List of supported smart devices.")*

---

## 5. Principles of Software Documentation & The Manual Writer's Role

* **Core Principle:** The more a manual supports **productive work**, the higher the user's **acceptance and satisfaction**. The ultimate goal is to make users **Proficient** with the software and **Efficient** in their jobs *(e.g., a banking manual enabling fast transactions, accurate daily reports, and confident troubleshooting)*.
* **The 3 Key Responsibilities of a Manual Writer:**
  1. **Help users learn to work with programs in both standard and new ways** *(e.g., photo app: Standard = Open, Crop, Save; New/Advanced = Filters, Layers, Color correction)*.
  2. **Keep track of levels of user expertise** — cater to **beginners** (clear instructions), **intermediate users** (helpful examples), and **advanced users** (shortcuts & expert tips).
  3. **Adapt program/component capabilities to the specific purpose and goals of the job** *(e.g., spreadsheet docs tailored differently for **Accountants** [formulas/totals/reports], **Students** [charts/simple calculations], and **Managers** [dashboards/summaries])*.

---

## 6. The Default Manual & Default User vs. Task-Oriented User

### 6.1 The Default Manual *(Traditional Feature-Based Approach)*
* Covers software **features, menus, and commands** (e.g., sections titled *"Using the File Menu"* or *"Create Table or Form"*).
* Built on a **flawed past assumption:** *"If a user can understand how the program works, they can automatically figure out how to apply it in the workplace."*
  * *Example:* Saying *"The Insert menu allows you to add charts and tables"* without showing how to build a monthly sales report.
* **Key Flaws of the Default Manual:**
  1. Imposes an implicit role of **technological ignorance** on the user *(e.g., "Read this manual before proceeding")*.
  2. **Ignores** the user's actual workplace context and goals.
  3. **Assumes only one way of learning** (reading and memorizing technical instructions).

### 6.2 The Default User *(5 Negative Characteristics & Writer Challenges)*
The **Default User** is the imagined user defined by traditional feature-based manuals — representing the real psychological fears and barriers documentation writers must overcome:

1. **Perceives job skills as decreasing in importance:** Feels computers are replacing their expertise — *"My experience isn't good anymore."* *(e.g., automated checkout cashier or accounting clerk pressing buttons without understanding the math).*
2. **Sees computer work as abstract & separate from job goals:** Struggles to link manual work with computer actions — *"I just can't understand how this thing works."* *(e.g., a teacher entering grades without knowing how the system computes them).*
3. **Becomes increasingly isolated from other employees:** Stuck alone at a computer (especially in virtual organizations), losing face-to-face collaboration — *"I'm stuck in front of this computer."*
4. **Fears remote supervision:** Feels isolated yet constantly watched electronically by managers checking uploads/updates without visiting — *"My boss has an electronic leash on me."*
5. **Suffers from information overload ("Information Anxiety"):** Overwhelmed by long manuals, complex menus, and excessive screen data — *"Why do I need to know that?"* *(This is why software often uses step-by-step **wizards** for installation!)*

---

### 6.3 The Task-Oriented User *(5 Empowering Characteristics)*
The **Task-Oriented User** uses software as a natural tool to achieve workplace objectives:

#### 1. Challenged by Redefined Work Activities / Skilled Demands
* Even though software automates mechanical steps, complex workplace tasks still require **sophisticated professional knowledge** *(e.g., Word can check spelling, but only a human can structure a persuasive report)*.
* **Computer work consists of 3 nested levels — Activities, Actions, and Operations (Figure 1.6):**
  * **Activity:** The overall broad work context *(e.g., **Using a word processor**)*.
  * **Actions:** Meaningful real-world workplace tasks that require planning/thinking and often involve **communication** *(e.g., **Writing a letter**, **Writing a report**, **Taking notes**)*.
  * **Operations:** Small, mechanical, limited steps defined by the program's menu items *(e.g., **Opening a file**, **Setting margins**, **Checking spelling**, **Selecting a font**)*.

```mermaid
flowchart TD
    ACT["ACTIVITY\nUsing a Word Processor"]
    ACT --> A1["ACTION: Writing a Letter"]
    ACT --> A2["ACTION: Writing a Report"]
    ACT --> A3["ACTION: Taking Notes"]
    A2 --> O1["OPERATION:\nOpening a file"]
    A2 --> O2["OPERATION:\nSetting margins"]
    A2 --> O3["OPERATION:\nChecking spelling"]
    A2 --> O4["OPERATION:\nSelecting a font"]
```

*(Another Example — Action: Share project updates with team → Operations: Open file → Click Export → Choose PDF → Send via email.)*

#### 2. Conceptually Oriented
* *"This gives me something new to think about."*
* Modern software relies on abstract concepts (data types, processing logic, tables). Technical writers bridge this gap using **familiar real-world analogies**:
  * **Database Tables/Rows/Columns** → *Spreadsheet where each row is a record and each column is a category.*
  * **Data Types (Integer, String, Boolean)** → *Separate containers — numbers in one, words in another.*
  * **Cloud Storage** → *Storing photos in multiple lockers so they stay safe if one locker breaks.*
  * **Encryption** → *Locking a message in a box so only someone with the key can open it.*
  * **API** → *A restaurant menu — you order via the menu, and the kitchen knows what to prepare.*

#### 3. Aware of User Communities
* Corporate support divisions discovered that encouraging **user groups** increases software acceptance.
* Users rarely work alone; they coordinate activities, share work in progress, and exchange tips in company groups, forums, or YouTube channels *(e.g., teachers sharing Excel average formulas globally)*.
* **Information represents the source of power and authority.**

#### 4. Self-Managing
* *"My software helps me sort out my work."* — *"The program will do this and you can do this with the program."*
* Independent users treat software like a **personal assistant** — exploring, customizing workflows, organizing schedules, and tracking deadlines without waiting for constant manager instructions.

#### 5. Supplied with Resources / Information Rich
* *"My software gives me a better view of my tasks."*
* **Information has become the new currency.** Users who control and interpret production statistics, deadlines, sales trends, and histories (e.g., in a **CRM** system) gain power, make faster decisions, acquire resources, and plan effectively.

---

### 6.4 Direct Comparison: Default User vs. Task-Oriented User *(Table 1.3)*

| Default User *(Feature-Manual Mindset)* | Task-Oriented User *(Workplace-Goal Mindset)* |
| :--- | :--- |
| Decreased importance of job skills | Challenged by redefined work activities *(skilled demands)* |
| Increasingly abstract tasks *(separate from job goals)* | Conceptually oriented |
| Isolated from social networks | Aware of user communities |
| Remotely supervised *(fears electronic monitoring)* | Self-managing |
| Overloaded with information *(information anxiety)* | Supplied with resources *(information rich)* |

---

## 7. The 3 Forms of Software Documentation (Tutorials, Procedures, References)

Task-oriented documentation appears in **three primary forms** (both print and online), each matching a different user level and goal:

### 1. Tutorial Documentation — *"Learning Something New"*
* **Purpose:** Teaches **beginners** the basic functions and features of a program so they can start applying it to workplace tasks (*"Getting Started"* guides, Welcome Tours, introductory walkthroughs, TikTok first-time tutorial).
* **Characteristics:** Guided step-by-step lessons, high detail (explains **why** each step is done), includes screenshots, background info, tips, and practice exercises; longer than procedures.
* **Goal:** **Teach and build skills** (help users move from *"I don't know this program"* to *"I can do real work"*).

### 2. Procedural Documentation — *"How Do I Do This Step?"*
* **Purpose:** Guides **regular/everyday users** when they need quick, accurate help **at the time of use** (User guides, help files, FAQs, wizards, pop-up on-screen help tips).
* **Characteristics:** Short, direct, minimal explanation (no teaching — just necessary steps), often formatted as a numbered checklist.
* **Goal:** **Complete a specific routine task quickly and efficiently** *(e.g., "Steps to Print an Excel Spreadsheet," "How to change margins in Word," "WhatsApp: How to back up chats," "Windows: Connect to Wi-Fi")*.

### 3. Reference Documentation — *"I Know What I Want — Just Give Me the Details"*
* **Purpose:** Supplies detailed, technical, purely descriptive information about the **program itself** for **advanced/experienced users** (Quick reference guides, technical manuals, command descriptions, Python Reference Manual, Excel Functions List like `SUM`, `AVERAGE`, `VLOOKUP`, Photoshop tool specs).
* **Characteristics:** Functions like a **dictionary or encyclopedia**; **NOT** step-by-step. Reference users rarely read tutorials or user guides, and **the user (not the writer) defines the specific task**.

### Master Comparison Table *(Synthesizing Lecture 1 & Lecture 2 Slide 25)*

| Feature | Tutorial | Procedural | Reference |
| :--- | :--- | :--- | :--- |
| **Motivation / Purpose** | **Learn** (teach a new skill from scratch) | **Perform routine tasks** quickly & correctly | **Obtain info about the program** (look up details) |
| **Relationship** | **Teacher and learner** | **Guide and mentor** | **Resource and client** |
| **How Task Is Defined** | Through **scenarios, cases, and examples** | **Chronological, step-by-step** structure | **The user defines the task** |
| **Primary Focus** | **Basic actions** (foundations) | **Operations** organized around workplace actions | **The program itself** (purely descriptive) |
| **Target Audience** | Beginners | Regular / Intermediate–Advanced daily users | Advanced / Experienced users |
| **Detail & Length** | High (explains *why*); longer | Low (just steps / checklist); short & concise | Deep technical descriptions; lookup format |
| **Examples** | "Getting Started" guide; *"How to Insert a Table in Word"* (explains tables + screenshots + practice) | Help files, FAQs, wizards; *"Insert a Table: 1. Go to Insert → 2. Click Table → 3. Select rows/columns"* | Quick reference guide; Excel `VLOOKUP` / `SUM` list; keyboard shortcuts card |

> **One-Line Memory Aid:** **Tutorials** help you **learn** · **Procedures** help you **work** · **References** help you **look up details**.

---

## 8. Processes of Software Documentation & The Usability Process

### The Core Process Rule
* **User manuals must follow the users themselves — NOT the program** (*user-centered, not software-centered*).
* Writers must study users in their **actual work environment** to uncover the "texture of activities" into which the manual and software must fit *(e.g., before documenting inventory software, watch how warehouse staff actually receive goods, record stock, and report — then mirror those exact steps)*.

### The Usability Process *(3 Stages — Figure 1.8)*
The **Usability Process** is a human-centered approach that explores user needs first and **constantly involves real users throughout writing and testing** so users' needs drive every draft:

```mermaid
flowchart LR
    P["1. PLANNING STAGES\n• User Interviews\n• Focus Groups"] --> D["2. DEVELOPMENT STAGES\n• User Reviews\n• User Lab Tests\n• User Field Tests"]
    D --> E["3. EVALUATION STAGES\n• User Field Evaluation\n• User Usage Reports"]
    E -. "Improve subsequent releases" .-> P
```

| Stage | Technique / Activity | Specific Purpose |
| :--- | :--- | :--- |
| **1. Planning Stages** | • **User Interviews**<br>• **Focus Groups** | • Discover what **actions** users take while using the software & what difficulties they face.<br>• Discover **user needs** and **organizational constraints**. |
| **2. Development Stages** | • **User Reviews**<br>• **User Lab Tests**<br>• **User Field Tests** | • Check how well the draft manual **fits workplace tasks**.<br>• Measure the **clarity and accuracy** of the manual and help info in a controlled test.<br>• Observe real users in their actual workplace to **gather additional workplace usage info**. |
| **3. Evaluation Stages** | • **User Field Evaluation**<br>• **User Usage Reports** | • Assess the **overall value and effectiveness** of the published documents in real workplace situations.<br>• Gather interaction data (most-used sections, pain points) to **adjust writing and research processes for subsequent releases**. |

> **Real-World Flow Example (Mobile Banking & Online Learning):** Interview banking customers about top tasks → draft *"How to transfer money"* → run lab tests for clarity → run field tests on users' real phones → after launch (like an e-learning guide), collect usage reports (*"login instructions confusing, upload steps clear"*) to improve Version 2.

---

## 9. Part II: Task Lists & Task Descriptions

### 9.1 What Are Task Lists & Task Descriptions?
* **Task List:** A structured collection of **all tasks a software program can perform** from the user's point of view. It helps writers decide what activities to document and how to organize the manual.
  * **Example — NetBeans IDE Task List:** (1) Installing the software, (2) Creating a project, (3) Opening an existing project, (4) Compiling a project, (5) Running/Debugging a project, (6) Adding a file to a project, (7) Printing a file.
* **Task Description:** Expands each item in the task list into a full blueprint containing:
  * **Task name**
  * **Some descriptive detail**
  * **Who performs it**
  * **Starting state and goal state**
  * **Steps, options, and screens**

---

### 9.2 The 5 Guidelines for Constructing a Task List

1. **Determine the Right Level of Detail** — Depends on **two key factors**:
   * **Who will use/write the document:** **Groups or beginners** require **more detail** and explanations; **individuals or experts** need shorter instructions.
     * *Excel Example:* Beginner → *"Step 1: Click cell A1 → Step 2: Type 'Monthly Sales' → Step 3: Press Enter."* Advanced → *"Label column headers as needed."*
   * **Interface complexity:** **More complex interfaces** (e.g., Adobe Photoshop) $\rightarrow$ **more step-by-step detail**; simple interfaces (e.g., Calculator) $\rightarrow$ shorter steps.
   * *Writers must strike a balance: detailed enough to be clear, without becoming overwhelming.*

2. **Categorize the Program Tasks into 3 Core Categories:**

   | Task Category | Purpose | General Examples | School Management System Example | PowerPoint Example |
   | :--- | :--- | :--- | :--- | :--- |
   | **1. End-Use Tasks** | Put the software to work on real workplace activities | Starting program, processing, opening a file, searching a record, printing results | Add a new student, update attendance, print report card | Creating a new presentation |
   | **2. Installation Tasks** | Get the software onto the user's system | Getting from distribution media/download, running installer, entering license key | Install software and connect it to the school's database | Installing new templates |
   | **3. Configuration Tasks** | Get the software set up right | Setting options, preferences, customizing themes, user accounts | Set up user roles for teachers, students, and admins | Changing default fonts and colors |

3. **Link the Task with Menu Features:** Map each real-world task directly to the exact menus, commands, or buttons required.
4. **Write the Steps:** Use short, clear, direct sentences in exact execution order.
5. **Test Your Task List:** Execute every step yourself (or test with real users) to verify accuracy before publishing.

---

### 9.3 The 4 Major Elements of a Task Description *(With 3 Worked Examples)*

Every well-written task description includes **4 major elements** (with **Options** and **Screen** being especially important for **complex interfaces**):
* **A. Task Name** — Clear title of what the user will accomplish.
* **B. Steps** — Exact ordered actions the user performs.
* **C. Options** *(complex interfaces)* — Alternative choices or variations during the task.
* **D. Screen** *(complex interfaces)* — Visuals/descriptions of what appears on screen so users can confirm they are on track.

#### Worked Example 1: Transfer a File *(Slide 36)*
* **A. Task Name:** Transfer a file.
* **B. Steps:** (1) Select *Transfer* from the File menu → (2) Select the desired file → (3) Click the *Transfer* button.
* **C. Options:** Switch to another drive; Cancel the transfer operation.
* **D. Screen:** Show the transfer screen (progress bar / status window).

#### Worked Example 2: Schedule a Meeting in Microsoft Teams
* **A. Task Name:** Schedule a meeting in Microsoft Teams.
* **B. Steps:** (1) Open Microsoft Teams → (2) Select *Calendar* on left navigation bar → (3) Click *New Meeting* (top right) → (4) Enter meeting title → (5) Add participants in *Add required attendees* → (6) Choose date & time → (7) Add optional details in *Description* → (8) Click *Save*.
* **C. Options:** Add channel (assign to team channel); Add location (physical room); Repeat meeting (daily/weekly/custom); Cancel meeting.
* **D. Screen:** Calendar view (week/month), New Meeting form fields, participant availability side panel, and action buttons (*Save, Cancel, Add channel, Recurrence*).

#### Worked Example 3: Create a WhatsApp Group & Send the First Message
* **A. Task Name:** Create a WhatsApp group and send the first message.
* **B. Steps:** (1) Open WhatsApp → (2) Tap *Chats* tab → (3) Tap *New Chat* → (4) Select *New Group* → (5) Select contacts & tap *Next* → (6) Enter *Group subject* (and optional photo) → (7) Tap *Create* → (8) Type welcome message & tap *Send*.
* **C. Options:** Invite via link; Group settings (edit info, who can send messages/edit info); Add admins; Mute notifications (8 hrs / 1 wk / always); Disappearing messages (24 hrs / 7 days / 90 days); Media visibility / Save to gallery; Exit or Delete group.
* **D. Screen:** Chats screen (*New Chat* icon), New Group contact picker (*Next* button), Create Group screen (name/photo/description fields), and Group Chat screen (Header with count/calls/more options; Message area with text/emoji/attachment/send; Info panel with participants, link, settings, media).

---

## 10. Quick-Review Summary Sheet

* **2 Main Goals of Chapter 1:** **Proficiency** (learn the program) + **Efficiency** (apply it to workplace problems). **Golden Principle:** Make software **easy to use and usable**.
* **Task Orientation Core Idea:** Present info in **chronological workplace order**; **adapt software to the user's job** (not the user to the software).
* **9 Task-Orientation Strategies:**
  1. Emphasize problem solving · 2. Task-oriented organization · 3. User's control of information (scenarios) · 4. Orient pages semantically · 5. Facilitate routine & complex tasks · 6. Design for users (Find → Understand → Use; needs user analysis) · 7. Facilitate communication tasks · 8. Encourage user communities · 9. Support cognitive processing (*cognitive schemas*: Learn → Process → Apply).
* **3 Responsibilities of a Manual Writer:** Standard & new ways · Track expertise levels · Adapt capabilities to job goals.
* **Activity → Actions → Operations:** Activity = *Using Word* | Actions = *Writing a report/letter* (workplace goals) | Operations = *Open file, set margins, spell check* (menu clicks).
* **Default User vs. Task-Oriented User:**
  * *Default:* Decreased skills, abstract tasks, isolated, remotely supervised, info overload.
  * *Task-Oriented:* Challenged by skilled demands, conceptually oriented, user communities, self-managing, supplied with resources/info rich.
* **3 Documentation Forms:**
  * **Tutorial** = Learn (Teacher/Learner, scenarios, basic actions, beginners).
  * **Procedural** = Work (Guide/Mentor, step-by-step, workplace operations, daily users).
  * **Reference** = Lookup (Resource/Client, user defines task, program itself, advanced users).
* **3 Usability Process Stages:**
  * **Planning** (*interviews, focus groups*) → **Development** (*reviews, lab tests, field tests*) → **Evaluation** (*field evaluation, usage reports*).
* **Task List Construction (5 Guidelines):** (1) Right level of detail (*users/groups + interface complexity*), (2) Categorize (**End-use, Installation, Configuration**), (3) Link with menu features, (4) Write steps, (5) Test task list.
* **Task Description (4 Major Elements):** **A. Task Name · B. Steps · C. Options · D. Screen**.
