# Engineering Notes From A Retired Engineer to Future Ones: Applied Engineering Mathematics That Doesn't Betray Reality

- **Author:** [taigen](https://zenn.dev/taigensato)


## Overview

> "How do we design a human-friendly robot without over-relying on computing resources?" That is the core design problem of this book. Inspired by a mentor who taught him to design things that are safe and lightweight, a retired engineer put together these notes—combining control theory, optimization methods, and computer science—by testing what is possible on an inexpensive tablet in front of him and bouncing ideas off AI (Gemini). While I am neither a researcher nor a specialist, I welcome peer review and hope it proves useful.

The foundational idea—also included in the book as a design problem—is documented on [GitHub](https://github.com/taigensato/-Emotion-Tabu-Edge-Biped-Autonomous-Night-Escort-Robot-Architecture-2-AI-).



# Chapter 0: Preface — Engineering as a Baton and Human Observation

- **Book:** [Engineering Notes From A Retired Engineer to Future Ones: Applied Engineering Mathematics That Doesn't Betray Reality](https://zenn.dev/taigensato/books/f4129c06a76119)
- **Author:** [taigen](https://zenn.dev/taigensato)
- **Updated:** December 18, 2026
- **Chapters:** [01 Chapter 0](https://zenn.dev/taigensato/books/f4129c06a76119/viewer/349088) | [02 Part 1](https://zenn.dev/taigensato/books/f4129c06a76119/viewer/d0c075) | [03 Part 2](https://zenn.dev/taigensato/books/f4129c06a76119/viewer/7cc001) | [04 Part 3](https://zenn.dev/taigensato/books/f4129c06a76119/viewer/462cde)

## 0.1 Respect for the Wisdom of Predecessors and the Responsibility of Those Who Inherit It

The calculus, linear algebra, and control theory we use every day are the crystallized blood and sweat of predecessors over hundreds of years. Because Newton and Leibniz created a language to describe motion, Euler and Lagrange refined it, and Lyapunov established criteria for stability, we can now move robots and launch rockets with a few lines of code.

Equations from our predecessors are beautiful. Yet between "an equation being beautiful" and "a real machine moving safely" flows a deep, dark river. In textbook exercises, friction is zero, sensors have no noise, computation is infinitely fast, and angles are cleanly continuous between $-\pi$ and $\pi$. In the real world, however, cables tangle, motors heat up, and sensors suddenly spit out anomalies.

Passing the baton received from predecessors to the next generation without dropping it does not mean merely memorizing and using formulas. It means discerning "what of reality did this equation discard?" and designing safety guardrails (a safety envelope) so that when reality betrays the equation's assumptions, the system safely holds back without hurting anyone.

## 0.2 Verification Habits to Go Beyond "Cut and Paste"

We now live in an era where asking AI can generate plausible equations and polished control code in seconds. Yet with just one flipped sign in generated code—or one missing divide-by-zero guard—real hardware turns into a weapon.

In this book, every chapter pairs "rigorous derivation (proof) of theory" with "failure conditions (Domain of Validity)." Whenever you see an equation, develop the habit of questioning these three things first:

1. **Are the units (dimensions) right?** Have you added meters ($\text{m}$) and radians ($\text{rad}$) directly? In an abstract space where units disappear, do you grasp the sensitivity gain?
2. **What happens at boundaries (limits and singularities)?** When the denominator hits zero, when an angle wraps around $\pm\pi$, or when computation delay exceeds its limit, how does the system behave?
3. **Do humans and the environment act as assumed?** Users do not operate by the manual. Floors are not flat, and unknown obstacles always appear.

## 0.3 Tragedies in the Gap Between Mathematical Models and Human Operation

Engineering accidents do not arise from pure hardware failure alone. Many of the most painful—and instructive—accidents occur in the gap between the "ideal human" assumed by a mathematical model and the "real human" acting amid panic or complacency.

### 1. Tug-of-War Between "Well-Intentioned Auto-Correction" and Human Panic (Control Contention)

- **Model premise:** "Sensor readings are valid, and the system always steers to stabilize the craft. Humans trust and assist the system."
- **Real-world tragedy:** Due to angle-of-attack sensor failure or icing, the system misidentified the craft as stalling and repeatedly triggered aggressive nose-down control. Terrified of crashing into the ground, the pilot pulled back on the stick with all their might, but the model treated that as "pilot error (disturbance)" and output even stronger nose-down force.
- **Lesson:** When humans and systems fight over the same controlled plant (control surfaces), unless "who holds override authority" and "conditions under which the system voluntarily backs off (fail-safe)" are built into the mathematics, more advanced control theory can drive humans toward disaster.

### 2. Reversal and Runaway Born of "Mode Confusion" (Interface Disconnection)

- **Model premise:** "If state variable `mode` is A, move forward; if B, move backward. Since it is shown on the UI, the operator naturally understands."
- **Real-world tragedy:** On an electronically controlled shift lever or medical radiation therapy UI, an operator pushed hard assuming "I am in safety-check mode (or forward gear)." In reality it had entered another mode, and the device began the exact opposite behavior (sudden reverse or over-irradiation). In panic, people rarely suspect their own perception is wrong; they assume "output is insufficient" and push harder, escalating the tragedy.
- **Lesson:** State transitions that ignore human cognitive limits become weapons. Physically separating tactile controls and hard limits (deterministic safety guardrails) that detect and cut off abnormal panic inputs are essential.

### 3. Boundary Breakthroughs Triggered by "Overconfidence in Safety Devices" (Risk Homeostasis)

- **Model premise:** "Inside the tire friction circle (grip limit), the car turns and stops according to the control law."
- **Real-world tragedy:** Because electronic controls are so capable, a driver enters a curve at normal speed without realizing the road is icy (friction coefficient $\mu$ has dropped drastically). The instant it crosses the absolute limit of physical law (outside the friction circle) by even a millimeter, the previously flawless electronic control suddenly becomes "uncontrollable" and lets go, crashing into a wall at speeds impossible for a human to recover from.
- **Lesson:** A mathematical model "behaving perfectly right up to the limit" does not necessarily mean safety. Warning humans before approaching the Domain of Validity and degrading performance gradually (graceful degradation) is what protects people from the cliff of physical law.

## 0.4 How to Read This Book: The "Abstraction Ladder" of Variable $e$ and Engineers' Responsibilities

Starting from first-year undergraduate mathematics and connecting computer science, physics/engineering, optimization, and the limits of probability into a single thread, this book advances its story around one state variable symbol: $e$. Using the same control/optimization skeleton, the meaning of $e$ abstracts in stages as chapters progress:

- **Part 1 (Chapters 1–3): Solidifying the Foundation [Beginner: $e$ = Physical Variable]** After proving "failure conditions" of calculus and linear algebra as well as "finite precision and time delay" in computers, we first treat $e$ as visible physical quantities: "position or angle error ($\text{m}$, $\text{rad}$)." Holding onto physical units as a "lifeline," we build foundations for singularity avoidance via potential fields (Lyapunov functions) and "tanden origin / spherical coordinates."
- **Part 2 (Chapters 4–7): Coming to Terms with Reality [Intermediate: $e$ = State, Error, Penalty]** We learn "dual tabu potential fields" and $L^2$ bounds to escape local minima, elevating $e$ to a "dimensionless composite state/penalty space." Confronting the limits of probability and AI—"out-of-distribution (OOD) and one-shot reality"—we construct the algebraic structure of deterministic safety guardrails (cages) that bind uncertain AI inference from the outside.
- **Part 3 (Chapters 8–9 & Appendix): Seeing the Big Picture [Advanced: $e$ = Policy Space, Temperament]** Finally, $e$ sublimates into a "policy space / temperament vector" governing blends of motion policies and behavioral tendencies. Because the lifeline of physical units disappears completely here, we verify closed-loop stability of the whole system using Hadamard-product sensitivity analysis and the "small-gain theorem," connecting to case studies of robots and gait-assist devices.

Creating brilliant algorithms or human-like behavior (policies) is where engineers show their craft. Yet no matter how clever a policy is, safeguarding the system with mathematical and physical cages so nobody gets hurt in "out-of-design" situations is an engineer's non-negotiable responsibility.

