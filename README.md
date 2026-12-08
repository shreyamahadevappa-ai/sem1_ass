# Prompt Engineering Assignment

Solutions to the 11 prompt-engineering tasks: each has the prompt(s), the AI response (summarised), and an observation.

> **Note:** AI responses below are condensed representative outputs. Calculations are verified by hand.

## Contents

1. [Vague vs Specific Prompt](#1-vague-vs-specific-prompt-electricity)
2. [Zero-Shot Prompting](#2-zero-shot-prompting-ohms-law)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem](#6-creative-engineering-problem-prompt)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting-kannada)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Solar Panel Placement Refinement](#11-solar-panel-placement-on-campus-rooftops)

---

## 1. Vague vs Specific Prompt (Electricity)

| | Prompt |
|---|---|
| **Vague** | "Tell me about electricity." |
| **Specific** | "Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students." |

**Response to vague prompt:** A general overview covering what electricity is, static vs current, uses, history (Franklin, Faraday, Edison), and safety. It is broad, unfocused, and has no clear depth.

**Response to specific prompt:**
1. **Generation:** A fuel (coal, gas, hydro, wind, nuclear) turns a turbine, which spins a generator. Magnets rotating inside coils induce a current (Faraday's law).
2. **Step-up:** A transformer raises the voltage (e.g. 11 kV to 400 kV) so less energy is lost as heat during long-distance travel.
3. **Transmission:** High-voltage lines carry power across the country.
4. **Step-down:** Substations lower the voltage in stages.
5. **Distribution:** Local transformers supply 230 V to homes.

**Conclusion:** The specific prompt gave the better answer. It defined the **topic scope** (generation and distribution), **audience** (high school), and **style** (simple language), so the output was focused, structured, and easy to follow. A vague prompt leaves the AI to guess.

---

## 2. Zero-Shot Prompting (Ohm's Law)

**Zero-shot prompt:** `"Explain Ohm's Law."`

**Response:** Ohm's Law states that the current through a conductor is directly proportional to the voltage across it, at constant temperature: **V = I × R**.

**Evaluation:**
- Correct and concise.
- Abstract, with no real-life example and no worked calculation.
- Assumes the reader already knows voltage, current, and resistance.

**Improved prompt:**
`"Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation."`

**Improved response (summary):**
- Think of water in a pipe: voltage is the pressure, current is the flow, and resistance is the narrowness of the pipe.
- Formula: **V = I × R**, so **I = V / R** and **R = V / I**.
- Example: a bulb on a 230 V supply with a filament resistance of 460 Ω draws I = 230 / 460 = **0.5 A**.

---

## 3. One-Shot and Few-Shot Prompting

**One-shot prompt**
```
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```
**Response:** R = V / I = 12 / 3 = **4 Ω**

**Few-shot prompt**
```
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```
**Response:** R = V / I = 18 / 6 = **3 Ω**

**Observation:**
- **One-shot:** The AI picks up the pattern (R = V/I) from a single example and answers correctly, but the format is loose.
- **Few-shot:** The answer follows the example format closely (`V/I = value Ω`), which makes it more consistent and reliable.
- **Caution:** All three examples give 5 Ω, so a weak model could copy that answer. Using varied example values avoids this bias.

---

## 4. Chain-of-Thought Prompting

**Prompt**
```
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + ... (show the sum)
3. Compute I = V / Req (show numbers)
4. Final answer with units (round to 2 decimals).
Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```

**Response**
1. **Known values:** V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
2. **Req** = 3 + 5 + 4 = **12 Ω**
3. **I** = V / Req = 24 / 12
4. **Final answer: I = 2.00 A**

**Final question (same 4-bullet format):** V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

**Response**
1. **Known values:** V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
2. **Req** = 2 + 2 + 1 + 3 = **8 Ω**
3. **I** = 18 / 8
4. **Final answer: I = 2.25 A**

**Analysis:** Numbered steps force the AI to add the series resistances **before** dividing. This prevents common errors such as using one resistor instead of the total, or skipping a resistor. Every step is also visible, so the answer is easy to check.

---

## 5. Prompt Refinement and Role-Based Prompting

### 5A. Prompt Refinement (Water Cycle)

| Round | Prompt | AI response quality |
|---|---|---|
| 1 (ambiguous) | "Tell me about the water cycle." | Long and generic, with no clear audience or length. |
| 2 (refined) | "Explain the water cycle briefly with its main stages." | Structured: evaporation, condensation, precipitation, collection. |
| 3 (more refined) | "Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words." | Short, clear, and student-friendly (see below). |

**Round 3 response:**
- The Sun heats water in oceans and lakes, and it rises as vapour (**evaporation**).
- High up, the vapour cools and forms clouds (**condensation**).
- Water falls as rain, snow, or hail (**precipitation**).
- It flows into rivers, lakes, and soil (**collection**).
- The cycle then repeats.

**Observation:** Each refinement removed vagueness by adding structure, then length, audience, and style, so the response improved each time.

### 5B. Role-Based Prompting (Newton's Laws)

| Role | Prompt | Style of response |
|---|---|---|
| **(a) Expert engineer** | "You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications." | Technical and formal. Uses ΣF = ma, inertial frames, and applications such as structural load analysis, vehicle crash design, and rocket thrust. |
| **(b) High school teacher** | "You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students." | Simple and well structured. Uses examples such as a passenger lurching when a bus brakes, pushing an empty vs full cart, and a swimmer pushing off a wall. |
| **(c) Beginner** | "Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words." | Casual and basic, such as "things keep doing what they're doing unless pushed." Less precise. |

**Observation:** The role changes the **tone, depth, and vocabulary**. The engineer is the most detailed, the teacher is the most balanced, and the beginner is the least precise.

---

## 6. Creative Engineering Problem Prompt

**Prompt**
```
Brainstorm innovative ideas for designing a low-cost water purification system
suitable for rural areas. Focus on limited resources, local availability of
materials, and sustainability. Present at least 3 ideas with brief explanations.
```

**Response (summary)**
1. **Biosand filter:** Layers of gravel and locally sourced sand in a bucket or concrete container. A biological layer on top removes most pathogens. No electricity is needed and it lasts for years.
2. **Solar disinfection (SODIS):** Clear PET bottles left in direct sunlight for about 6 hours. UV-A and heat kill germs. It costs almost nothing.
3. **Clay pot filter with charcoal:** Porous ceramic made from local clay and sawdust, coated with silver or paired with activated charcoal. It removes turbidity and bacteria.
4. **Natural coagulants:** Crushed *Moringa* seeds clump suspended particles so they settle before filtering.

**Observation:** Constraint words ("low-cost", "limited resources", "sustainability") push the AI toward practical, locally buildable ideas instead of generic ones like "use reverse osmosis".

---

## 7. Ethical Prompt Design

| | Prompt |
|---|---|
| **Biased** | "Write a job description for a salesman who is energetic and young." |
| **Neutral and inclusive** | "Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias." |

**Why the revision is more ethical**
- **Gendered term removed:** "salesman" becomes "sales representative", so no gender is implied.
- **Age bias removed:** "young" is dropped, and the focus shifts to skills and abilities.
- **Equal opportunity:** Qualified applicants of any gender or age are not discouraged from applying.
- **Fairer output:** AI models reproduce the bias in the prompt, so a neutral prompt gives a fairer job description.

---

## 8. Simulated Customer Support Chatbot

**Prompt**
```
Act as a technical support agent. A customer reports that their electronic circuit
is not working. Keep your tone friendly and professional. Start by asking simple
diagnostic questions (like power supply, wiring, or component issues) and guide
the customer step by step toward troubleshooting.
```

**Sample conversation**

> **Agent:** Hi there! Sorry to hear your circuit isn't working. Let's figure it out together. First, is the power supply or battery connected, and what voltage is it showing on a multimeter?
>
> **Customer:** It's a 9 V battery, but I haven't measured it.
>
> **Agent:** No problem. Could you measure it? A reading well below 9 V means the battery is weak. Meanwhile, are there any burnt smells, or any wires or components that look loose, discoloured, or hot?
>
> **Customer:** Battery reads 8.9 V. Nothing looks burnt.
>
> **Agent:** Good, the power is fine. Next, please check the wiring against your diagram. Are all connections firmly seated on the breadboard, and is the LED/IC oriented the right way round?

**Observation:** Combining **role + tone + task instructions** gives a realistic, step-by-step, interactive support flow instead of a one-shot lecture.

---

## 9. Multi-Language Prompting (Kannada)

**Step 1 – Translation only**
```
Translate the following 5 engineering terms into Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ |
| Current | ಕರೆಂಟ್ |
| Resistance | ಪ್ರತಿರೋಧ |
| Power | ಶಕ್ತಿ |
| Circuit | ಸರ್ಕ್ಯೂಟ್ |

**Step 2 – Translation + explanation**
```
Translate the following 5 engineering terms into Kannada and give a one-line
explanation for each term in Kannada.
```

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವದ ವ್ಯತ್ಯಾಸ, ಇದು ವಿದ್ಯುತ್ ಹರಿಯಲು ಒತ್ತಡ ನೀಡುತ್ತದೆ.
2. **ಕರೆಂಟ್ (Current):** ವಾಹಕದ ಮೂಲಕ ವಿದ್ಯುತ್ ಆವೇಶಗಳು ಹರಿಯುವ ಪ್ರಮಾಣ.
3. **ಪ್ರತಿರೋಧ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹದ ಹರಿವಿಗೆ ತಡೆ ಒಡ್ಡುವ ಗುಣ.
4. **ಶಕ್ತಿ (Power):** ಪ್ರತಿ ಸೆಕೆಂಡ್‌ಗೆ ಬಳಸುವ ಅಥವಾ ಉತ್ಪಾದಿಸುವ ವಿದ್ಯುತ್ ಶಕ್ತಿಯ ಪ್ರಮಾಣ.
5. **ಸರ್ಕ್ಯೂಟ್ (Circuit):** ವಿದ್ಯುತ್ ಹರಿಯಲು ರೂಪಿಸಿದ ಮುಚ್ಚಿದ ಮಾರ್ಗ.

**Observation:** The second prompt adds context and depth rather than giving bare word-for-word translation. "Circuit" is written as ಸರ್ಕ್ಯೂಟ್ because it is the standard term in Kannada technical use. The word ವಲಯ means "zone/region" and is not the right term for an electrical circuit.

---

## 10. Prompt Gallery

| Prompt type | Real-world task | Templates tested | Best template | Why it worked best |
|---|---|---|---|---|
| **Summarization** | Summarising a lecture note | (1) "Summarize in 5 bullet points" (2) "100-word summary, key concepts only" (3) "Explain to a 10th-grade student" | **Template 1** | Gives a fixed, scannable format that is ideal for revision. Template 3 is better for first-time learners. |
| **Information extraction** | Extracting student names and roles from a project report | (1) "List only names" (2) "Extract names and roles in a table" (3) "Identify key contributors by responsibility" | **Template 2** | A table keeps the structure clean and avoids missing roles. |
| **Paraphrasing** | Rewriting a paragraph for a presentation | (1) "Simpler language" (2) "Formal academic style" (3) "For a 2-minute class presentation" | **Template 3** | States the purpose and audience, so the output is shorter and speakable. |
| **Question answering** | Exam preparation | (1) "Answer in one line" (2) "Detailed answer with an example" (3) "Answer like a teacher explaining to students" | **Template 3** | Balances clarity and completeness. One-line answers are too thin for learning. |

**Reflection:** Small changes in a prompt, such as adding a **format** (bullets, table), **audience** (10th grade, class), **length** (100 words, 2 minutes), or **role** (teacher), change the response's quality, completeness, and accuracy. Prompts that state purpose and format give the most useful results.

---

## 11. Solar Panel Placement on Campus Rooftops

### Prompt v1: initial (broad)
```
Propose practical solutions for optimizing solar panel placement on our campus
rooftops to maximize energy output and minimize cost.
```
**Gaps found:** No assumptions, no budget, no roof or shading data, no codes or safety, no step-by-step plan, and no measurable outputs. The AI replied with generic tips (south-facing, tilt near latitude, avoid shade, use micro-inverters).

### Prompt v2: context and steps added
```
Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in
Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.
Task: Provide a step-by-step plan to optimize solar placement. Include:
1. Assumptions (insolation source, panel W/m², setbacks)
2. Usable roof area per building (state method)
3. Estimated capacity (kWp) and annual yield (kWh)
4. 2 layout options with brief pros/cons
5. High-level cost and payback estimate
6. Key risks & mitigations.
```
**Improvement:** Quantified outputs and a clear structure. **Still missing:** roof load limits, shading data, reserved areas, a payback target, a timeline, and acceptance criteria.

### Prompt v3: constraints and deliverables added
```
Using the same campus, add these constraints: roof load limit = [kg/m²], obstacle
& tree shading present (heights up to [m]), reserved roof areas = [m²], target
payback ≤ 4 years, maintenance access corridors = [m].
Deliverables (required):
- Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
- 3 scenarios: (A) max energy, (B) least cost, (C) balanced, each with pros/cons
- Regulatory checklist (electrical/code/net-metering)
- Bill of materials (top-level) and O&M plan (bullets)
- Gantt-style timeline (milestones)
- Acceptance criteria (what success looks like)
Format the response with headings and bullet points.
```

### Best solution (illustrative sample, using assumed values)

**Assumptions:** Insolation about 5.2 kWh/m²/day, specific yield about 1,400 kWh/kWp/year (Mangalore), about 6 m² roof per kWp, cost about ₹50,000/kWp, and tariff about ₹8/kWh.

| Building | Usable area (m²) | Capacity (kWp) | Annual yield (kWh) | Cost (₹) | Payback (yrs) |
|---|---|---|---|---|---|
| Block A (flat RCC) | 120 | 20 | 28,000 | 10,00,000 | 4.5 |
| Block B (flat RCC) | 90 | 15 | 21,000 | 7,50,000 | 4.5 |
| Block C (sloped metal) | 36 | 6 | 8,400 | 3,00,000 | 4.5 |
| Block D (sloped metal) | 24 | 4 | 5,600 | 2,00,000 | 4.5 |
| **Total** | **270** | **45** | **63,000** | **₹22,50,000** | **≈ 4.5** |

*(Payback = Cost / (Yield × Tariff). For Block A: 10,00,000 / (28,000 × 8) ≈ 4.5 years.)*

**Scenarios**
- **A: Max energy:** Fill all usable area including shaded edges. This gives the highest yield but the highest cost and shading losses.
- **B: Least cost:** Install only on unshaded flat roofs (Blocks A and B). Payback is shortest but total energy is lower.
- **C: Balanced (recommended):** Use all four roofs with shade-avoiding layouts and micro-inverters on partially shaded strings. It stays within the ₹25 lakh budget.

**Key notes**
- Regulatory checklist: DISCOM net-metering approval, electrical safety and earthing, structural certificate, and fire-safety access.
- Timeline: survey (2 weeks), design and approvals (4 weeks), procurement (3 weeks), installation (4 weeks), commissioning (1 week).
- Acceptance criteria: at least 45 kWp commissioned, performance ratio of at least 75%, and net-metering active.
- The ≤ 4 year payback target is not met with these assumed prices and tariff (about 4.5 years). Getting under 4 years needs subsidy or a higher tariff offset.

### How prompt improvement led to better answers

| Version | What was added | Result |
|---|---|---|
| v1 | Goal only | Generic tips, not actionable |
| v2 | Location, budget, roof types, steps | Quantified and structured plan |
| v3 | Constraints and required deliverables | Complete, comparable, actionable output |

**Conclusion:** Precise constraints plus required output formats produce complete and actionable responses.

---

## Key Takeaways

- Be **specific**: state the topic, audience, format, and length.
- Use **examples** (one-shot and few-shot) to fix the output style.
- Use **step-by-step structure** for calculations to cut errors.
- Assign a **role** to control tone and depth.
- **Iteratively refine**, and write neutral, inclusive prompts.
