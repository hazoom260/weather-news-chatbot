# Chapter 02: Project Selection and Initiation (Study Guide)

> **Course:** Software Project Management (SPM)  
> **Textbook:** *Contemporary Project Management: Plan-Driven and Agile Approaches* (5th Edition, © 2023 Cengage) — Timothy J. Kloppenborg, Vittal S. Anantatmula, Kathryn N. Wells  
> **Topics Covered:** Part I: 2.1 Strategic Planning · 2.2 Portfolio Management · 2.3 Project Selection | Part II: 2.4–2.7 Project Charter

---

## Table of Contents

- [Part I: Project Selection and Prioritization](#part-i-project-selection-and-prioritization)
  1. [2.1 Strategic Planning (SWOT, Vision, Mission, SMART)](#21-strategic-planning-swot-vision-mission-smart)
  2. [2.2 Portfolio & Program Management](#22-portfolio--program-management)
  3. [2.3 Project Selection, Financial Models, Scoring & Resourcing](#23-project-selection-financial-models-scoring--resourcing)
- [Part II: Chartering Projects](#part-ii-chartering-projects)
  4. [2.4–2.6 What, Why & When Is a Project Charter Needed?](#2426-what-why--when-is-a-project-charter-needed)
  5. [2.7 The 11 Elements of a Project Charter](#27-the-11-elements-of-a-project-charter)
- [Quick-Study Cheat Sheet](#quick-study-cheat-sheet)
- [ملخص وشرح مختصر بالعربية (Brief Arabic Explanation & Translation)](#ملخص-وشرح-مختصر-بالعربية-brief-arabic-explanation--translation)
- [Practice Quiz: MCQs & True/False](#practice-quiz-mcqs--truefalse)

---

# Part I: Project Selection and Prioritization

## 2.1 Strategic Planning (SWOT, Vision, Mission, SMART)

### Step 1: Strategic Analysis — SWOT Analysis
The initial phase of strategic planning examines **Internal** and **External** environments:

| Environment | Positive Factors | Negative Factors |
| :--- | :--- | :--- |
| **Internal** *(inside the org)* | **S — Strengths** *(e.g., CX/UX experts, loyal brand, primary research, strong financials)* | **W — Weaknesses** *(e.g., over-reliance on public sector, no in-house salesforce, tech gap, skills deficit)* |
| **External** *(outside the org)* | **O — Opportunities** *(e.g., strategic partnerships, market/US expansion, recurring revenue streams)* | **T — Threats** *(e.g., fierce competition, buyer price pressure, global remote entrants, economic recession)* |

*(Examples above come directly from the **ForwardVu Solutions** Digital Transformation SWOT case study.)*

### Step 2: Vision, Mission & Strategic Objectives
* **Vision:** **One sentence** describing what the organization wants to become in the future (leads to the Mission Statement).
* **Mission Statement:** The **mechanism** for achieving the vision. Briefly describes:
  1. **What** your organization does *(primary business & customers)*
  2. **Why** you do it *(purpose & core values)*
  3. **How** you do it *(beliefs & culture)*
* **Strategic Objectives:**
  * A means of achieving the vision and mission (typically set **annually**).
  * Describe both **short-term and long-term results** plus **measures of achievement**.

### Step 3: SMART Objectives
Effective strategic objectives must be **SMART**:
* **S — Specific** *(clearly defined, not vague)*
* **M — Measurable** *(has a concrete number/metric)*
* **A — Achievable** *(realistic with available capability)*
* **R — Results-based** *(focused on outcomes, not just busywork)*
* **T — Time-specific** *(has a clear deadline)*

> **Real-Life Example:** *"Improve our app"* is NOT SMART. **"Increase mobile checkout conversion rate from 12% to 18% by December 31"** IS SMART!

---

## 2.2 Portfolio & Program Management

```mermaid
flowchart TD
    PORT["Company Portfolio\n(Projects + Programs + Sub-portfolios + Ongoing Operations)"]
    PORT --> PA["Program Alpha"]
    PORT --> PB["Program Beta"]
    PORT --> P3["Project 3"]
    PA --> PA1["Project A1"]
    PA --> PA2["Project A2"]
    P3 --> SP1["Subproject 3.1"]
    P3 --> SP2["Subproject 3.2"]
```

* **Portfolio:** Composed of projects, programs, sub-portfolios, and ongoing operations. Seeks a strategic **balance** between:
  * Large vs. small projects
  * High-risk/high-reward vs. low-risk projects
  * Quick completion vs. substantial-time projects
  * Helps enter new markets or create new products.
* **Program:** *"Related projects, subsidiary programs and program activities managed in a **coordinated manner** to obtain benefits not available from managing them individually."*
  * **Lasts as long as the organization lasts** *(unlike projects inside it, which have **limited duration**)*.
  * Managed at a level **above** the Project Manager.

---

## 2.3 Project Selection, Financial Models, Scoring & Resourcing

All organizational divisions (from frontline staff to senior executives) should participate. **Rule of thumb:** Identify approximately **twice as many** potential projects as the organization has time and resources to execute!

### The 6-Step Project Selection Process

#### Step (a): Assess Organization's Ability to Perform Projects (7 Factors)
1. **Teamwork** *(open communication, creativity, empowered decisions?)*
2. **PM Process** *(clearly defined PM process?)*
3. **Associates** *(right attitudes, skills, competencies?)*
4. **Leaders** *(willing to take appropriate personal risk?)*
5. **Foundation** *(strong senior leadership foundation?)*
6. **Leadership** *(exhibited by individuals & teams at every level?)*
7. **External Environment** *(monitored and understood?)*

#### Step (b): Identify Potential Projects (7 Drivers)
1. **Market demand** · 2. **Strategic opportunity** · 3. **Environmental consideration** · 4. **Social need** · 5. **Customer request** · 6. **Technological advance** · 7. **Legal requirement**  
*(Tip: Summarize each idea with a brief description / **"Elevator Pitch"**!)*

---

#### Step (c): Financial Analysis Models *(Exam Calculation Heavy!)*

Given the textbook cash-flow example (Initial Year 0 cost = **-100,000**; Year 1 = **10,000**; Year 2 = **10,000**; Year 3 = **10,000**; Year 4 = **20,000**; Year 5 = **100,000**):

1. **Net Profit:** Sum of all cash flows over the project lifetime.
   * $\text{Net Profit} = -100{,}000 + 10{,}000 + 10{,}000 + 10{,}000 + 20{,}000 + 100{,}000 = \mathbf{50{,}000}$
2. **Payback Period (PP):** Time required to pay back the initial investment and start generating a surplus. **Shorter is better.**
   * Accumulated cash flow: Y0 (`-100,000`) → Y1 (`-90,000`) → Y2 (`-80,000`) → Y3 (`-70,000`) → Y4 (`-50,000`) → Y5 (`+50,000`).
   * Paid back during **Year 5** (precisely $4 + \frac{50{,}000}{100{,}000} = \mathbf{4.5\text{ years}}$).
3. **Return on Investment (ROI):**
   $$\text{ROI} = \frac{\text{Average Annual Profit}}{\text{Total Investment}} \times 100$$
   * Average annual profit $= 50{,}000 / 5 = 10{,}000$
   * $\text{ROI} = \frac{10{,}000}{100{,}000} \times 100 = \mathbf{10\%}$
4. **Benefit-Cost Ratio (BCR):** Divide cash inflows (benefits) by initial cash outlay (costs). **BCR > 1.0** means the project is expected to profit.
5. **Net Present Value (NPV):** **Most widely accepted model!** Accounts for the *time value of money* (£100 today is worth more than £100 next year because you can earn interest on it).
   $$\text{Discount Factor} = \frac{1}{(1 + r)^t}$$
   *(where $r$ = discount/interest rate, e.g., $10\% = 0.10$, and $t$ = number of years)*

   **Worked NPV Example at $r = 10\%$:**

   | Year ($t$) | Cash Flow | Discount Factor ($1 / 1.10^t$) | Discounted Cash Flow |
   | :---: | :---: | :---: | :---: |
   | 0 | -100,000 | 1.0000 | -100,000 |
   | 1 | 10,000 | 0.9091 | 9,091 |
   | 2 | 10,000 | 0.8264 | 8,264 |
   | 3 | 10,000 | 0.7513 | 7,513 |
   | 4 | 20,000 | 0.6830 | 13,660 |
   | 5 | 100,000 | 0.6209 | 62,090 |
   | **Total** | **Net Profit = 50,000** | — | **NPV = +618** |

   *Since **NPV > 0 (+618)**, the project beats the 10% discount rate and is financially viable!*

6. **Internal Rate of Return (IRR):** The exact discount rate that produces an **NPV of 0** for the project.
   * Must be **above the current cost of capital**.
   * **Higher IRR is better** (easily calculated via Excel's `=IRR()` function).

---

#### Step (d): Scoring Models *(When Multiple Criteria Matter)*
Steps: **(1)** Identify potential criteria → **(2)** Determine mandatory criteria → **(3)** Weight criteria → **(4)** Evaluate projects → **(5)** Run **Sensitivity Analysis** (test how rankings change if weights/factors change).

**Worked Scoring Matrix Example (Score × Weight = Weighted Score):**

| Project | New Products (W=10) | Customer Relations (W=8) | Supplier Relations (W=5) | Success Probability (W=5) | **Total** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Project A** | 5 × 10 = **50** | 3 × 8 = **24** | 5 × 5 = **25** | 2 × 5 = **10** | **109** *(Rank #1)* |
| **Project B** | 5 × 10 = **50** | 2 × 8 = **16** | 3 × 5 = **15** | 5 × 5 = **25** | **106** *(Rank #2)* |
| **Project C** | 1 × 10 = **10** | 5 × 8 = **40** | 3 × 5 = **15** | 3 × 5 = **15** | **80** *(Rank #3)* |
| **Project D** | 2 × 10 = **20** | 4 × 8 = **32** | 1 × 5 = **5** | 2 × 5 = **10** | **67** *(Rank #4)* |

---

#### Step (e): Prioritizing & Step (f): Resourcing Projects
* **Prioritization Factors** beyond scoring models: **Urgency**, **cost of delaying expected benefits**, **practical timing details**, and **opportunity costs**.
* **Resource Assignment Matrix:** Even if a project scores well, you can only fund what fits your available PM hours, team hours, and budget!
  * *Slide Example:* Available budget = **\$30M**; PMs Deji (200h), Bud (400h), Cory (300h); Teams Bradley (300h), Rajeev (150h), Larry (150h).
  * Assigning **Project B** (\$5M), **Project A** (\$10M), and **Project C** (\$14M) uses \$29M, leaving only **\$1M** — so **Project D** (\$4M, 180 team hrs) **cannot be started right now**.

---

# Part II: Chartering Projects

## 2.4–2.6 What, Why & When Is a Project Charter Needed?

### What Is a Project Charter? (2.4)
A **Project Charter** is a **formal contract** between the **project team** and the **sponsor** (acting as the approval gate between **Initiating** and **Planning**). As a formal contract, it:
1. Is **entered into freely** by two or more parties.
2. **Cannot arbitrarily be changed**.
3. **Offers something of value** for each party.
4. Is a **living document** that can evolve with changing conditions.

### Why Is a Project Charter Used? (2.5 — 4 Key Reasons)
1. **Authorize the Project Manager** to proceed (and use organizational resources).
2. Help the PM, sponsor, and team develop a **common understanding** of the project.
3. Help the PM, sponsor, and team **commit to the spirit** of the project.
4. **Quickly screen out obviously poor projects.**

### When Is a Project Charter Needed? (2.6)
Organizations evaluate 9 factors (**Resources, Multidisciplinary impact, Complexity, Technology involvement, Approvals, Potential risk level, Staff commitment, Communication/Education, Metrics**):
* **Low / Minimal across most factors** → **No charter needed** *(e.g., 1 discipline, 2–3 people, no tech change, minimal risk)*.
* **Moderate across most factors** → **Complete a mini charter** *(e.g., 2–3 disciplines, IS consult, supervisor approval, moderate risk)*.
* **High / Significant across most factors** → **Complete a full project charter** *(e.g., >3 disciplines, significant FTEs, executive approval, significant risk, multi-department team)*.

---

## 2.7 The 11 Elements of a Project Charter

| # | Charter Element | Answers the Question | Key Details & Definitions |
| :---: | :--- | :---: | :--- |
| **1** | **Title** | *Name* | Unique and meaningful; reflects location, type, or technology. |
| **2** | **Scope Overview** | **What?** | Defines project boundaries & prevents **scope creep** (*uncontrolled expansion to what was agreed upon*). **Product Scope** = characteristic features & functions of what is being created. |
| **3** | **Business Case** | **Why?** | Purpose/justification tying project to strategy; high-level cost/benefit rationale to persuade & inspire. |
| **4** | **Background** | **Why?** | **Optional** — provides extra detail supporting the scope and business case. |
| **5** | **Milestone Schedule & Acceptance Criteria** | **When? / What?** | **Milestone Schedule:** summary-level schedule of major milestones/deliverables.<br>**Acceptance (Success) Criteria:** markers to evaluate deliverables for completeness & correctness. |
| **6** | **Risks, Assumptions & Constraints** | **What?** | • **Risk:** uncertain event with **negative** (threat → plan + assign an **owner**) OR **positive** (opportunity → capitalize!) effect; also consider risk of *NOT* doing the project.<br>• **Assumption:** treated as factual though unproven.<br>• **Constraint:** anything that limits implementation. |
| **7** | **Resource Estimates** | **How much?** | Preliminary budget + confidence level; distinguishes expenses the **PM** can authorize vs. expenses the **Sponsor** controls. |
| **8** | **Stakeholder List** | **Who?** | Identifies **Key** vs. **Other** stakeholders and what each cares about *(e.g., clinical trial: IRB, FDA, Site PIs [Key] vs. Pharma Company, Patients [Other])*. |
| **9** | **Team Operating Principles** | **How?** | Ground rules to boost effectiveness: how to run meetings, show respect, accomplish work, and make decisions. |
| **10** | **Lessons Learned** | **How?** | Knowledge gained from past projects applicable to future ones; stored in a **Lessons Learned Register**. |
| **11** | **Signatures & Commitment** | **Who?** | Lists who is involved, decision authority, and expected time commitment; signed by **Sponsor, PM, and core team members**. |

---

## Quick-Study Cheat Sheet

* **SWOT:** Internal = Strengths & Weaknesses | External = Opportunities & Threats.
* **SMART:** **S**pecific, **M**easurable, **A**chievable, **R**esults-based, **T**ime-specific.
* **Program vs. Project:** Program lasts as long as the organization (managed *above* PM); Projects inside it have *limited duration*.
* **Selection Rule:** Identify **~2× as many** potential projects as you have resources for.
* **Financial Formulas:**
  * $\text{ROI} = (\text{Avg Annual Profit} / \text{Total Investment}) \times 100$
  * $\text{Discount Factor} = 1 / (1 + r)^t$
  * **NPV > 0** = Good (most widely accepted model!) · **BCR > 1.0** = Profitable · **IRR** = discount rate where **NPV = 0** (higher is better) · **Payback Period** = shorter is better.
* **Charter = Formal Contract** between **Sponsor** and **Project Team** (gate between Initiating & Planning; living document; cannot be arbitrarily changed).
* **Scope Creep** = uncontrolled expansion beyond what was agreed upon.
* **Positive Risk** = Opportunity! Always assign an **owner** to each negative risk.

---

## ملخص وشرح مختصر بالعربية (Brief Arabic Explanation & Translation)

### الجزء الأول: التخطيط الاستراتيجي، المحافظ، واختيار المشاريع
1. **التخطيط الاستراتيجي (Strategic Planning):**
   * يبدأ بتحليل **SWOT**: العوامل الداخلية (**نقاط القوة Strengths** و**الضعف Weaknesses**) والعوامل الخارجية (**الفرص Opportunities** و**التهديدات Threats**).
   * **الرؤية (Vision):** جملة واحدة تصف مستقبل المنظمة. **الرسالة (Mission):** آلية تحقيق الرؤية وتجيب على (*ماذا نفعل؟ لماذا؟ وكيف؟*).
   * **الأهداف الاستراتيجية الذكية (SMART):** محددة (Specific)، قابلة للقياس (Measurable)، قابلة للتحقيق (Achievable)، مبنية على النتائج (Results-based)، ومحددة بزمن (Time-specific).
2. **إدارة المحفظة والبرنامج (Portfolio & Program Management):**
   * **المحفظة (Portfolio):** تضم المشاريع والبرامج والعمليات الجارية لتحقيق توازن بين المخاطر والأحجام والأزمنة.
   * **البرنامج (Program):** مجموعة مشاريع مترابطة تُدار معاً لتحقيق فوائد لا تتحقق بإدارتها منفردة؛ يستمر ما دامت المنظمة قائمة ويُدار في مستوى أعلى من مدير المشروع.
3. **اختيار المشاريع (Project Selection):** يُنصح بتحديد **ضعف عدد المشاريع** التي تتوفر لها موارد، ثم التصفية باستخدام:
   * **التحليل المالي (Financial Analysis):**
     * **صافي القيمة الحالية (NPV):** النموذج الأكثر قبولاً؛ يخصم التدفقات النقدية المستقبلية باستخدام معامل الخصم $1/(1+r)^t$ (كلما كان موجباً كان أفضل).
     * **معدل العائد الداخلي (IRR):** سعر الخصم الذي يجعل **NPV = 0** (الأعلى أفضل).
     * **العائد على الاستثمار (ROI):** (متوسط الربح السنوي ÷ إجمالي الاستثمار) × 100.
     * **فترة الاسترداد (Payback Period):** الوقت اللازم لاسترداد رأس المال (الأقصر أفضل).
     * **نسبة المنفعة إلى التكلفة (BCR):** إذا كانت **أكبر من 1.0** فالمشروع مربح.
   * **نماذج التقييم بالنقاط (Scoring Models):** ضرب درجة كل معيار في وزنه لاختيار الأعلى مجموعاً، مع إجراء تحليل الحساسية (Sensitivity Analysis) ثم تخصيص الموارد عبر مصفوفة الموارد.

### الجزء الثاني: ميثاق المشروع (Project Charter)
* **ما هو ميثاق المشروع؟** هو **عقد رسمي** بين **فريق المشروع** و**الراعي (Sponsor)** يقع بين مرحلتي البدء والتخطيط؛ لا يُغيّر عشوائياً، وهو وثيقة حية (Living Document).
* **لماذا يُستخدم؟** (1) لتخويل مدير المشروع بالبدء، (2) توحيد الفهم المشترك، (3) تعزيز الالتزام بروح المشروع، (4) استبعاد المشاريع الضعيفة مبكراً.
* **متى نحتاجه؟** حسب الحجم والمخاطر والتعقيد: لا حاجة لميثاق (بسيط جداً)، ميثاق مصغّر (متوسط)، أو ميثاق كامل (معقد وعالي المخاطر).
* **أهم عناصره الـ 11:** العنوان، **ملخص النطاق** (لمنع **زحف النطاق Scope Creep**)، دراسة الجدوى (*لماذا؟*)، الخلفية (اختيارية)، جدول المعالم ومعايير القبول، **المخاطر** (سلبية تُعيّن لها مسؤول، وإيجابية تُعد فرصة) و**الافتراضات** و**القيود**، تقدير الموارد والميزانية، قائمة أصحاب المصلحة، مبادئ عمل الفريق، الدروس المستفادة (Lessons Learned Register)، والتواقيع والالتزام.

---

## Practice Quiz: MCQs & True/False

### Multiple-Choice Questions
1. **In a SWOT analysis, which two factors belong to the *External Environment*?**
   - A) Strengths and Weaknesses
   - B) Opportunities and Threats
   - C) Vision and Mission
   - D) Risks and Assumptions
2. **Which financial selection model is described as the *most widely accepted model* and discounts future cash flows?**
   - A) Payback Period (PP)
   - B) Net Present Value (NPV)
   - C) Net Profit
   - D) Scoring Model
3. **What is the Internal Rate of Return (IRR)?**
   - A) The time required to recover the initial investment
   - B) The ratio of average annual profit to total investment
   - C) The discount rate that produces an NPV of 0 for the project
   - D) The total sum of undiscounted cash flows
4. **A Benefit-Cost Ratio (BCR) greater than what value indicates the project is expected to profit?**
   - A) 0.0
   - B) 0.5
   - C) 1.0
   - D) 10.0
5. **In a Project Charter, which element answers the question *"Why?"* by justifying the necessity of the project and tying it to organizational strategy?**
   - A) Milestone Schedule
   - B) Business Case
   - C) Stakeholder List
   - D) Team Operating Principles
6. **What is *Scope Creep*?**
   - A) The controlled updating of a lessons learned register
   - B) Uncontrolled expansion to what was agreed upon
   - C) Assigning a risk owner to every negative risk
   - D) Removing unnecessary features during closing

### True / False Questions
1. **T / F:** A reasonable project selection goal is to identify approximately *twice as many* potential projects as the organization has time and resources to perform.
2. **T / F:** A longer Payback Period is generally more desirable than a shorter Payback Period.
3. **T / F:** A Project Charter is a formal contract between the project team and the sponsor that cannot arbitrarily be changed, yet acts as a living document.
4. **T / F:** In a Project Charter, the *Background* statement is strictly mandatory for every project.
5. **T / F:** A *positive risk* can be considered an opportunity that the team should plan to capitalize on.

<details>
<summary><strong>Click to Reveal Chapter 2 Answer Key</strong></summary>

* **MCQs:** **1-B** · **2-B** · **3-C** · **4-C** · **5-B** · **6-B**
* **True/False:**
  1. **True** (Section 2.3)
  2. **False** — **Shorter** payback periods are desirable (Section 2.3c).
  3. **True** (Section 2.4)
  4. **False** — The Background statement is **optional** (Section 2.7d).
  5. **True** (Section 2.7f)

</details>
