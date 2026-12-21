# Chapter 0 Preface: Engineering as a Baton and Human Observation

*Engineering Notes From A Retired Engineer to Future Ones — Engineering Mathematics That Won't Betray Reality*

Updated on 2026.12.18 by taigen

## 0.1 Respect for Preceding Wisdom and the Responsibility of Those Who Inherit It

The calculus, linear algebra, and control theory we use every day are the crystallization of blood and sweat from predecessors over hundreds of years. Because Newton and Leibniz created the language to describe motion, Euler and Lagrange refined it, and Lyapunov established criteria for stability, we can now move robots and launch rockets with a few lines of code.

The equations of our predecessors are beautiful. Yet between "an equation being beautiful" and "a real machine operating safely" flows a deep, dark river. In textbook exercises, friction is zero, sensors have no noise, computation is infinitely fast, and angles are cleanly continuous between $-\pi$ and $\pi$. In the real world, however, cables tangle, motors heat up, and sensors suddenly emit anomalous values.

Passing the baton received from predecessors to the next generation without dropping it does not mean merely memorizing and applying formulas. It means discerning "what of reality did this equation discard?" and designing safety envelopes so that when reality betrays the assumptions of the math, the system holds back safely and harms no one.

## 0.2 Verification Habits to Avoid Stopping at "Copy and Paste"

We now live in an era where plausible equations and polished control code can be generated in seconds by asking AI. Yet with just one inverted sign in generated code—or one missing divide-by-zero guard—real hardware turns into a weapon.

In this book, every chapter pairs "rigorous theoretical derivation (proof)" with "failure conditions (Domain of Validity)." Whenever you see an equation, develop the habit of questioning these three things first:

1. **Do the units (dimensions) match?** Are meters ($[\mathrm{m}]$) and radians ($[\mathrm{rad}]$) being added directly? In an abstract space where units disappear, do you grasp the sensitivity scaling?
2. **What happens at boundaries (limits and singularities)?** How does the system behave when a denominator hits zero, when an angle wraps around $\pm\pi$, or when computation delay exceeds its limit?
3. **Do humans and the environment act as assumed?** Users do not operate according to manuals. Floors are not flat, and unknown obstacles always appear.

## 0.3 Tragedies Born Between Mathematical Models and "Human Operation"

Engineering accidents do not arise from pure hardware failure alone. Many of the most painful—and most instructive—accidents occur in the gap between the "ideal human" assumed by a mathematical model and the "real human" acting amid panic or familiarity.

### 1. Tug-of-War Between "Well-Intentioned Auto-Correction" and Human Panic (Control Contention)

- **Model premise:** "Sensor values are correct, the system always steers to stabilize the aircraft, and the human trusts and assists the system."
- **Real-world tragedy:** Due to angle-of-attack sensor failure or icing, the system misdiagnosed that the aircraft was stalling and repeatedly commanded aggressive nose-down control. Terrified of crashing into the ground, the pilot pulled hard back on the stick, but the model treated that as "pilot error (disturbance)" and output even stronger nose-down force.
- **Lesson:** When a human and a system fight over the same controlled plant (such as a control surface), advanced control theory can drive people to their deaths unless the math encodes "who holds override authority" and "fail-safe conditions under which the system lets go on anomaly."

### 2. Reversal and Runaway Born of "Mode Confusion" (Interface Disconnect)

- **Model premise:** "If the state variable `mode` is A, move forward; if B, reverse. Since it is shown on the screen (UI), the operator naturally understands."
- **Real-world tragedy:** On an electronic gear selector or medical radiation therapy UI, an operator pressed hard assuming "I am in safety-check mode (or forward gear)." In reality, it was in another mode, and the device produced the exact opposite of the intent (sudden reverse or over-irradiation). In panic, humans do not suspect their own perception; they hallucinate "insufficient output," push even harder, and amplify the tragedy.
- **Lesson:** State transitions that ignore human cognitive limits become weapons. Physical separation of control feel and deterministic safety envelopes (hard limits) that detect and cut off abnormal panic inputs are essential.

### 3. Boundary Breaches Triggered by "Overconfidence in Safety Systems" (Risk Homeostasis)

- **Model premise:** "Inside the tire friction circle (grip limit), the car turns and stops according to the control law."
- **Real-world tragedy:** Because electronic controls are so capable, a driver does not notice icy road conditions (extreme drop in friction coefficient $\mu$) and enters a curve at normal speed. The instant the vehicle crosses the absolute limit of physics (the friction circle) by even a millimeter, electronics that were previously flawless suddenly become "uncontrollable" and hand off, crashing into a wall at speeds impossible for a human to recover from.
- **Lesson:** A model behaving "perfectly right up to the edge" does not necessarily mean safety. Warning humans before approaching the Domain of Validity and degrading performance smoothly (graceful degradation) is what protects people from cliffs of physics.

## 0.4 How to Read This Book: The "Abstraction Staircase" of Variable $e$ and the Engineer's Responsibility

Starting from first-year undergraduate mathematics and connecting computer science, physical engineering, optimization, and probability limits into a single thread, this book drives its narrative around one state variable symbol: $e$. Using the same control/optimization skeleton, the meaning of $e$ abstracts in stages as chapters progress:

- **Part 1 (Chapters 1–3): Solidifying the Grounding [Beginner: $e$ = Physical Variables]** After proving "failure conditions" of calculus and linear algebra as well as computers' "finite precision and time delay," we first treat $e$ as visible physical quantities: "position and angle errors ($[\mathrm{m}], [\mathrm{rad}]$)." Holding onto physical units as a "lifeline," we build foundations in potential fields (Lyapunov functions) and singularity avoidance via "tanden origin / spherical coordinates."
- **Part 2 (Chapters 4–7): Coming to Terms with Reality [Intermediate: $e$ = State, Error, Penalty]** Learning "dual taboo potential fields" and $L_2$ constraints to escape local minima, we elevate $e$ into a "dimensionless composite state/penalty space." Further confronting probability and AI's limits—out-of-distribution (OOD) inputs and one-shot reality—we construct algebraic structures for deterministic safety envelopes (cages) that bind uncertain AI inference from the outside.
- **Part 3 (Chapters 8–9 & Appendix): Seeing the Whole Picture [Advanced: $e$ = Policy Space / Temperament]** Finally, $e$ sublimates into a "policy space / temperament vector" governing blends of motion policies and behavioral tendencies. Because physical units as a lifeline are completely gone here, we verify closed-loop stability of the entire system using Hadamard-product sensitivity analysis and the "small-gain theorem," connecting to case studies of robots and gait-assist devices.

Creating brilliant algorithms or human-like behaviors (policies) is where engineers show their craft. Yet no matter how clever a policy is, guaranteeing with mathematical and physical cages that it harms no one under unimagined conditions (out-of-design) is the non-negotiable duty of an engineer.
