# Prompt Engineering Assignment

## 1. Basic Prompt Writing: Electricity

**Vague prompt:** “Tell me about electricity.”

> Electricity is a form of energy caused by the movement of electric charges. It can be static or current. Current may be direct (DC) or alternating (AC). It powers lighting, heating, motors and electronics, and is produced from coal, water, wind, sunlight and nuclear fuel.

**Specific prompt:** “Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students.”

> 1. **Generation:** A source such as steam, falling water or wind spins a turbine. The turbine turns a generator, where moving magnets and coils produce electricity.
> 2. **Step-up:** A transformer raises the voltage so less energy is lost on the way.
> 3. **Transmission:** High-voltage lines carry it over long distances.
> 4. **Step-down:** Substations and local transformers lower the voltage.
> 5. **Homes:** In India, homes receive about 230 V AC.

**Comparison:** The specific prompt gave the better answer. It set the topic (generation and distribution) and the audience (high school), so the reply was focused and ordered. The vague reply touched many things without explaining any.

## 2. Zero-Shot Prompting: Ohm’s Law

**Prompt:** “Explain Ohm’s Law.”

> Ohm’s Law states that the current through a conductor is directly proportional to the voltage across it, provided temperature and other physical conditions stay constant. V = I × R, where V is voltage (volts), I is current (amperes) and R is resistance (ohms).

**Evaluation:** Accurate, but abstract. It has no everyday example and assumes the reader knows the terms.

**Improved prompt:** “Explain Ohm’s Law in simple words. Give a real-life example using a household bulb circuit, and provide the formula with a short explanation.”

> Voltage is the push, current is the flow of charge, and resistance is what opposes the flow. A bulb connected to 230 V with a hot resistance of 529 Ω draws I = V / R = 230 / 529 ≈ 0.43 A, which makes it about a 100 W bulb. For the same voltage, more resistance means less current.

## 3. One-Shot and Few-Shot Prompting

**One-shot prompt:**

> Example: V = 10 V, I = 2 A, so R = V/I = 10/2 = 5 Ω.
> Now calculate the resistance if V = 12 V and I = 3 A.

**Response:** R = V/I = 12/3 = **4 Ω**

**Few-shot prompt:**

> Example 1: V = 10 V, I = 2 A → R = 10/2 = 5 Ω
> Example 2: V = 15 V, I = 3 A → R = 15/3 = 5 Ω
> Example 3: V = 20 V, I = 4 A → R = 20/4 = 5 Ω
> Now calculate the resistance if V = 18 V and I = 6 A.

**Response:** R = 18/6 = **3 Ω**

**Observation:** Both answers are correct. One example was enough for this easy task, and more examples mainly fixed the output format. All three examples give 5 Ω, so a weaker model might copy “5 Ω”. Varied answers make better examples.

## 4. Chain-of-Thought Prompting: Series Circuit

**Prompt:** “Use Ohm’s Law to find the current in a series circuit. Output 4 bullets: known values, equivalent resistance (show the sum), I = V/Req (show numbers), final answer with units to 2 decimals. Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω.”

- Known: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
- Req = 3 + 5 + 4 = 12 Ω
- I = 24 / 12
- **I = 2.00 A**

**Final question:** “Using the same format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?”

- Known: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
- Req = 2 + 2 + 1 + 3 = 8 Ω
- I = 18 / 8
- **I = 2.25 A**

**Analysis:** The steps force the series sum before the division, so a missed resistor is easy to spot.

## 5. Prompt Refinement: Water Cycle

| Version | Prompt | What the response was like |
|---|---|---|
| Ambiguous | “Tell me about the water cycle.” | Long and general: stages, groundwater, climate, importance. No clear level or length. |
| Refinement 1 | “Explain the water cycle briefly with its main stages.” | Four stages: evaporation, condensation, precipitation, collection. Still used terms without explaining them. |
| Refinement 2 | “Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.” | Short and student-friendly (below). |

- The Sun heats water, which turns into vapour (**evaporation**).
- Plants also release vapour (**transpiration**).
- Vapour cools and forms clouds (**condensation**).
- Water falls as rain or snow (**precipitation**).
- It gathers in rivers, seas and underground (**collection**), and the cycle repeats.

## Role-Based Prompting: Newton’s Laws of Motion

**(a) “You are an expert mechanical engineer. Explain Newton’s Laws with technical depth and engineering applications.”**

> First law: with zero net force, velocity is constant, which is the basis of static equilibrium in structures. Second law: ΣF = dp/dt, or ma for constant mass, used to size actuators and brakes. Third law: forces act in equal and opposite pairs on different bodies, as in jet thrust.

**(b) “You are a high school physics teacher. Explain Newton’s Laws simply with everyday examples.”**

> 1. A book stays on the table until you push it.
> 2. An empty trolley speeds up more easily than a full one (F = ma).
> 3. When you push a wall, the wall pushes you back.

**(c) “Imagine you are a beginner who just learned Newton’s Laws. Explain them in your own words.”**

> So, things don’t start or stop by themselves. Heavier things need a harder push. And if I push something, it pushes me too!

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Formal | High | Equations and applications |
| Teacher | Friendly | Medium | Numbered, with examples |
| Beginner | Casual | Low | Conversational, less precise |

## 6. Creative Problem Prompt: Rural Water Purification

**Prompt:** “Brainstorm innovative ideas for a low-cost water purification system for rural areas. Focus on limited resources, local materials and sustainability. Present at least 3 ideas with brief explanations.”

1. **Biosand filter:** A concrete or plastic container with layers of gravel and sand. A biological layer on top removes many germs.
2. **Solar disinfection:** Clear PET bottles (up to 2 L) of clear water kept in full sun for at least 6 hours, or 2 days if cloudy.
3. **Ceramic pot filter:** Local clay mixed with sawdust and fired to make fine pores, followed by chlorination and covered storage.

*Limitation: these mainly target germs and particles, not arsenic, fluoride or most dissolved chemicals. Water should be tested first.*

## 7. Ethical Prompt Design

**Biased:** “Write a job description for a salesman who is energetic and young.”

**Inclusive:** “Write a job description for a sales representative, highlighting key skills and responsibilities. Use inclusive language free from age or gender bias.”

**Why it is more ethical:** “Salesman” suggests only men should apply, and “young” excludes people by age. The revision judges candidates on skills and gives everyone a fair chance.

## 8. Customer Support Chatbot

**Prompt:** “Act as a technical support agent. A customer reports that their electronic circuit is not working. Be friendly and professional. Ask one simple diagnostic question at a time about power, wiring and components, and guide them step by step. Remind them to disconnect power before touching wiring.”

> **Agent:** Sorry you’re having trouble! What should the circuit do, and what is it powered by?
> **Customer:** It should light an LED from a 9 V battery. Nothing happens.
> **Agent:** Thanks. Does a multimeter show close to 9 V across the battery?
> **Customer:** Yes, 9.1 V.
> **Agent:** Great, the battery seems fine. Please disconnect it, then check the LED’s direction. The longer leg usually goes to the positive side.
> **Customer:** It was reversed. It works now!
> **Agent:** Excellent! Also check that a resistor is in series with the LED to protect it.

**Observation:** Role, tone and task instructions together gave a realistic, step-by-step conversation.

## 9. Multi-Language Prompting (English to Kannada)

**Prompt 1:** “Translate into Kannada: Voltage, Current, Resistance, Power, Circuit.”

ವೋಲ್ಟೇಜ್, ವಿದ್ಯುತ್ ಪ್ರವಾಹ, ರೋಧ, ವಿದ್ಯುತ್ ಸಾಮರ್ಥ್ಯ, ವಿದ್ಯುತ್ ಮಂಡಲ

**Prompt 2:** “Translate these terms into Kannada and give a one-line explanation of each in Kannada.”

| English | Kannada | Explanation |
|---|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ | ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವದ ವ್ಯತ್ಯಾಸ. |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ | ವಾಹಕದಲ್ಲಿ ವಿದ್ಯುದಾವೇಶಗಳ ಹರಿವು. |
| Resistance | ರೋಧ | ವಿದ್ಯುತ್ ಪ್ರವಾಹವನ್ನು ವಿರೋಧಿಸುವ ಗುಣ. |
| Power | ವಿದ್ಯುತ್ ಸಾಮರ್ಥ್ಯ | ವಿದ್ಯುತ್ ಶಕ್ತಿ ಬಳಕೆಯಾಗುವ ಅಥವಾ ಉತ್ಪತ್ತಿಯಾಗುವ ದರ. |
| Circuit | ವಿದ್ಯುತ್ ಮಂಡಲ | ವಿದ್ಯುತ್ ಹರಿಯುವ ಮುಚ್ಚಿದ ಮಾರ್ಗ. |

**Observation:** The second prompt added meaning and context, not just the words.

## 10. Prompt Gallery Testing

### Summarization

Test text: “Ohm’s Law relates voltage, current and resistance as V = IR. In series, resistances add and the current is the same through each. In parallel, the voltage is the same across each branch and total resistance is lower than the smallest branch.”

| Template | Outcome |
|---|---|
| “Summarize in 5 bullet points.” | Clear and complete, slightly repetitive for a short note |
| “Write a 100-word summary of key concepts only.” | Compact paragraph, but the length target invited padding |
| “Summarize as if explaining to a 10th-grade student.” | Easiest to understand, less compact |

**Best:** Bullet points, for quick revision.

### Information extraction

Test text (made-up): “Asha led the team, Ravi designed the circuit and Meena tested the prototype.”

| Template | Outcome |
|---|---|
| “List only the names of students.” | Asha, Ravi, Meena. Roles lost |
| “Extract names with roles in a table.” | Asha: Team leader; Ravi: Designer; Meena: Tester |
| “Identify contributors and categorize by responsibility.” | Grouped as Leadership, Design, Testing |

**Best:** The table, because it keeps name and role together.

### Paraphrasing

Test text: “Renewable energy sources are replenished naturally and can reduce dependence on fossil fuels.”

| Template | Outcome |
|---|---|
| “Paraphrase in simpler language.” | “Renewable energy comes from sources that nature refills, so we need less coal and oil.” |
| “Rewrite in formal academic style.” | “Naturally replenished energy resources offer a means of reducing fossil fuel dependence.” |
| “Rephrase for a 2-minute class presentation.” | A spoken-style opening with everyday examples of sun and wind |

**Best:** The presentation version, when the goal is speaking to a class. For plain rewording, the first.

### Question answering

Test question: “Why is high voltage used in transmission?”

| Template | Outcome |
|---|---|
| “Answer in one line.” | “It lowers current, which reduces heat loss.” |
| “Give a detailed answer with an example.” | Showed that loss = I²R, so 10× the voltage for the same power gives 1/100 of the loss |
| “Answer as a teacher explaining to students.” | Used a simple analogy, then the I²R idea |

**Best:** Teacher style for learning; one line for last-minute revision.

**Reflection:** Small changes in format, audience and length changed how complete and useful the answers were.

## 11. Challenge: Solar Panel Placement on Campus Rooftops

### Prompt v1 (broad)

“Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost.”

> Face panels south, set a suitable tilt, avoid shade, clean regularly, use efficient modules and compare vendor quotes.

**Missing:** location, roof data, budget, safety, capacity, cost and steps.

### Prompt v2 (context and steps)

“Our campus in Mangalore has 4 buildings with flat RCC and sloped metal roofs. Budget is ₹25,00,000, grid-tied with net metering. Give a step-by-step plan with assumptions, usable area per building, capacity (kWp), annual yield, 2 layout options with pros and cons, cost, payback, and risks.”

> Assumed about ₹45,000–50,000 per kWp, so the budget buys roughly 50–55 kWp at about 1,320–1,400 kWh per kWp a year. Option 1, metal roofs: cheaper, but roof strength must be checked. Option 2, RCC roofs: better tilt, but costlier structure. Payback about 4.6–4.8 years at ₹8 per kWh.

**Still missing:** load limits, shading, access space, a payback target and a timeline.

### Prompt v3 (constraints and deliverables)

“Using the same campus: roof load limit 20 kg/m² (metal) and 100 kg/m² (RCC), trees up to 8 m, 50 m² per building reserved, 0.9 m access corridors, target payback 4 years or less. Give a per-building table, 3 scenarios (max energy, least cost, balanced), regulatory checklist, bill of materials, maintenance plan, timeline and acceptance criteria.”

#### Best solution (balanced plan)

*All figures are planning assumptions, not survey results or quotes.* Usable area is assumed after reserved space, shade and corridors. Cost: ₹45,000/kWp (metal), ₹50,000/kWp (RCC). Yield: 1,320 and 1,400 kWh/kWp/year. Tariff: ₹8/kWh. Maintenance: ₹800/kWp/year.

| Building | Roof | Usable area (m²) | Capacity (kWp) | Yield (kWh/year) | Cost (₹ lakh) | Payback (years) |
|---|---|---|---|---|---|---|
| A | RCC | 240 | 18 | 25,200 | 9.0 | 4.8 |
| B | RCC | 180 | 0 | 0 | 0 | – |
| C | Metal | 245 | 30 | 39,600 | 13.5 | 4.6 |
| D | Metal | 175 | 0 | 0 | 0 | – |
| **Total** | | **840** | **48** | **64,800** | **22.5** | **4.7** |

| Scenario | Capacity | Cost (₹ lakh) | Yield (kWh/year) | Payback (years) | Pros | Cons |
|---|---|---|---|---|---|---|
| Max energy (C 40 + D 15 kWp) | 55 kWp | 24.75 | 72,600 | 4.6 | Most energy | Little reserve; relies on metal roofs |
| Least cost (C 30 kWp) | 30 kWp | 13.5 | 39,600 | 4.6 | Lowest spend, simple | Least energy |
| Balanced (C 30 + A 18 kWp) | 48 kWp | 22.5 | 64,800 | 4.7 | Spreads risk; ₹2.5 lakh reserve | Slightly longer payback |

**Key finding:** None of the scenarios meets the 4-year target at ₹8/kWh. The balanced plan needs a tariff of about ₹9.3/kWh, or a lower installed cost. The budget, not roof area, limits system size.

- **Regulatory checklist:** MESCOM net-metering approval, current KERC rules, electrical inspection, earthing and lightning protection, structural certificate.
- **Bill of materials:** modules, inverters, mounting structure, DC and AC cables, protection boxes, earthing kit, net meter, monitoring unit.
- **Maintenance:** clean every 2–4 weeks in dry months, inspect before and after monsoon, check generation monthly.
- **Risks:** roof leaks (sealed mounts), coastal corrosion (suitable coatings), monsoon yield drop (seasonal planning), weak roofs (survey first).
- **Timeline:** survey (weeks 1–2), design and approvals (3–6), procurement (7–9), installation (10–12), testing and net meter (13–14).
- **Acceptance criteria:** tests and inspection passed, safe access kept, measured output close to the weather-adjusted estimate.

### How refinement helped

v1 gave general advice. v2 added local context, so the answer had numbers. v3 added limits and required outputs, which made options comparable and showed that the payback target was not met.

## Conclusion

Clear prompts state the task, audience, format and constraints. Adding these made the responses more focused and easier to check.
