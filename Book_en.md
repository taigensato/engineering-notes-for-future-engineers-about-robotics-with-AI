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



---
title: "Part 1: Securing Your Footing"

---

(Beginner: $\mathbf{e}$ = Physical Variables $[\text{m}], [\text{rad}]$)
# Chapter 1: Why Linear Algebra and Calculus Can Describe Reality (And Where They Lie)

## 1.1 Derivation of Local Linearization (Taylor Expansion) and Proof of Breakdown via "Second- and Higher-Order Remainder Terms"

All real-world physical systems (robot joint torques, aerodynamic drag, friction, pendulum restoring forces) are nonlinear. The sole weapon that allows us to reduce these into linear algebra (matrix operations) solvable by hand or on a microcontroller is the **Taylor expansion**.

### 1.1.1 Derivation of Linear Approximation via Taylor Expansion

Let $\mathbf{e} = \mathbf{x} - \mathbf{x}_0$ (units: $[\text{m}], [\text{rad}]$) be the physical error vector measured from an equilibrium point (or target state) $\mathbf{x}_0 \in \mathbb{R}^n$. When a scalar function $f(\mathbf{x})$ is sufficiently smooth ($C^3$ class) in the neighborhood of $\mathbf{x}_0$, we introduce a 1-dimensional parameter $s \in [0, 1]$ and define an auxiliary function $g(s)$ connecting $\mathbf{x}_0$ to $\mathbf{x}_0 + \mathbf{e}$ along a straight line:

$$g(s) = f(\mathbf{x}_0 + s\mathbf{e})$$

Applying the single-variable Taylor's theorem to $g(s)$ around $s = 0$ and substituting $s = 1$ yields:

$$g(1) = g(0) + g'(0) + \frac{1}{2}g''(0) + \frac{1}{6}g'''(\xi) \quad (0 < \xi < 1)$$

Here, each component of $\mathbf{x}(s) = \mathbf{x}_0 + s\mathbf{e}$ is $x_i(s) = x_{0,i} + s e_i$, so $\frac{dx_i}{ds} = e_i$. Computing $g'(s)$ using the multivariable chain rule gives:

$$g'(s) = \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} \frac{dx_i}{ds} = \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} e_i = \nabla f(\mathbf{x}_0 + s\mathbf{e})^T \mathbf{e}$$

Differentiating once more with respect to $s$ gives the second derivative $g''(s)$:

$$\begin{aligned} g''(s) &= \frac{d}{ds} \left( \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} e_i \right) \\ &= \sum_{i=1}^n \left( \sum_{j=1}^n \frac{\partial^2 f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_j \partial x_i} \frac{dx_j}{ds} \right) e_i \\ &= \sum_{i=1}^n \sum_{j=1}^n \frac{\partial^2 f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i \partial x_j} e_i e_j \\ &= \mathbf{e}^T H(\mathbf{x}_0 + s\mathbf{e}) \mathbf{e} \end{aligned}$$

Here, $H(\mathbf{x})$ is the Hessian matrix whose $(i, j)$ entry is $\frac{\partial^2 f}{\partial x_i \partial x_j}$ (which is symmetric by Schwarz's theorem under the $C^3$ assumption). Substituting $s = 0$ into these expressions and setting $g(1) = f(\mathbf{x}_0 + \mathbf{e})$, $g(0) = f(\mathbf{x}_0)$, and the third- and higher-order remainder term $R_3(\mathbf{e}) = \frac{1}{6}g'''(\xi)$ yields the multivariable Taylor expansion:

$$f(\mathbf{x}_0 + \mathbf{e}) = f(\mathbf{x}_0) + \nabla f(\mathbf{x}_0)^T \mathbf{e} + \frac{1}{2}\mathbf{e}^T H(\mathbf{x}_0) \mathbf{e} + R_3(\mathbf{e})$$

For a vector-valued function $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$, applying this first-order approximation to each component $f_k(\mathbf{x})$ ($k = 1, \dots, m$) and stacking them vertically produces the linear approximation using the Jacobian matrix $J(\mathbf{x}_0) = \left.\frac{\partial \mathbf{f}}{\partial \mathbf{x}}\right|_{\mathbf{x}=\mathbf{x}_0}$:

$$\mathbf{f}(\mathbf{x}_0 + \mathbf{e}) - \mathbf{f}(\mathbf{x}_0) \approx J(\mathbf{x}_0)\mathbf{e}$$

### 1.1.2 Proof of Failure Conditions (Domain of Validity)

* **[Theory]**: If the target system is sufficiently smooth ($C^3$ class) and the physical error $\Vert{}\mathbf{e}\Vert{}$ is sufficiently small, second- and higher-order curvature terms (the Hessian matrix $H$) can be ignored, and the world can be described as a linear mapping via the matrix $J$.
* **[Derivation of Failure Conditions]**: First, as a case where the premise itself collapses, crossing a corner or step where the function is non-differentiable—such as a contact collision surface or an `if-else` branch in code—immediately invalidates the Taylor expansion and destroys local linearization (the prescription for this is covered in Part 2, Section 7.1).

  Next, considering the case where the function is smooth, examine a scalar function (or each component of a vector-valued function). Note that if a multidimensional vector $\mathbf{e}$ mixes different physical units such as $[\text{m}]$ and $[\text{rad}]$, the Euclidean norm $\|\mathbf{e}\|$ cannot be defined directly; we therefore assume each component has been normalized (made dimensionless) by dividing by a characteristic length or angle. Furthermore, the matrix norm $\|H(\mathbf{x}_0)\|_2$ denotes the spectral norm (the maximum absolute eigenvalue for a symmetric matrix).

  By the Cauchy–Schwarz inequality, $|\nabla f(\mathbf{x}_0)^T \mathbf{e}| \le \|\nabla f(\mathbf{x}_0)\|\|\mathbf{e}\|$, and by the definition of the spectral norm, $\left|\frac{1}{2}\mathbf{e}^T H(\mathbf{x}_0)\mathbf{e}\right| \le \frac{1}{2}\|H(\mathbf{x}_0)\|_2\|\mathbf{e}\|^2$. Solving for the critical radius $r_{\text{linear}}$ (*note: "radius" here refers not to physical length $[\text{m}]$, but to the norm magnitude in error space; for angular systems, its unit is $[\text{rad}]$*) where these two upper bounds become equal gives, under $\|H(\mathbf{x}_0)\|_2 > 0$:

$$\|\nabla f(\mathbf{x}_0)\| \|\mathbf{e}\| = \frac{1}{2}\|H(\mathbf{x}_0)\|_2 \|\mathbf{e}\|^2 \implies r_{\text{linear}} = \frac{2\|\nabla f(\mathbf{x}_0)\|}{\|H(\mathbf{x}_0)\|_2}$$

As a concrete example, consider the restoring force function of a simple pendulum, $f(\theta) = \sin\theta$:
1. Around $\theta_0 = 0$, the first derivative is $f'(0) = \cos 0 = 1$ and the second derivative is $f''(0) = -\sin 0 = 0$. The quadratic term vanishes, and the cubic term $-\frac{1}{6}\theta^3$ dominates (since the denominator of $r_{\text{linear}}$ becomes zero, comparison against the cubic term is required).
2. On the other hand, around an inclined operating point $\theta_0 = \frac{\pi}{4} \approx 0.785\text{ rad}$,
   $$f'\left(\frac{\pi}{4}\right) = \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2}, \qquad f''\left(\frac{\pi}{4}\right) = -\sin\frac{\pi}{4} = -\frac{\sqrt{2}}{2}$$
   so the effective radius from comparing against the quadratic term is:
   $$r_{\text{linear}} = \frac{2 \cdot \frac{\sqrt{2}}{2}}{\frac{\sqrt{2}}{2}} = 2.0\text{ rad}$$

However, there is a **trap here that field engineers must never overlook**. Just $r_{\text{sign}} = \frac{\pi}{2} - \frac{\pi}{4} = \frac{\pi}{4} \approx 0.785\text{ rad}$ beyond $\theta_0 = \frac{\pi}{4} \approx 0.785\text{ rad}$, the instant $\theta$ crosses $\frac{\pi}{2} \approx 1.571\text{ rad}$, the sign of the true gradient $f'(\theta) = \cos\theta$ itself flips from positive to negative.
For example, in an inverse problem tracking a desired output $f_d$ via Jacobian-transpose / gradient feedback ($u = -K J(\theta_0)^T (f(\theta) - f_d)$), if an engineer over-trusts the linear model—assuming "half of $r_{\text{linear}} = 2.0\text{ rad}$ ($1.0\text{ rad}$) should be safe"—and allows $\theta = 0.785 + 1.0 = 1.785\text{ rad}$, the positive gradient $J(\theta_0) > 0$ believed by the linear model clashes with the negative true gradient $f'(\theta) < 0$. The control law then acts in the **reverse direction (positive feedback)**, causing the system to run away rather than return to the target.

* **[Prescription]**: Treat $r_{\text{linear}}$ strictly as a local guideline from comparing against the quadratic term, and always check the distance $r_{\text{sign}}$ to the critical point where higher-order terms invert the gradient's sign. Furthermore, restrict the target error norm $\Vert{}\mathbf{e}\Vert{}$ fed into a linear controller to less than half of $\min(r_{\text{linear}}, r_{\text{sign}})$ (by inserting a reference governor that steps the target value incrementally).

### 1.1.3 Verification Code: Linearization Breakdown and Gradient Inversion of a Simple Pendulum (Pure NumPy)

```python
import numpy as np

print("=== 1.1 Simple Pendulum f(theta)=sin(theta): Linearization Breakdown & Gradient Inversion ===")
theta0 = np.pi / 4          # Operating point: 45 deg (approx. 0.785 rad)
f0 = np.sin(theta0)
J0 = np.cos(theta0)         # Gradient believed by the linearized model (+0.707)

# Compare true value, linear approximation, and true gradient as error e [rad] increases
for e in [0.1, 0.5, np.pi / 4, 1.0]:
    theta = theta0 + e
    true_val = np.sin(theta)
    linear_approx = f0 + J0 * e
    true_grad = np.cos(theta)
    if abs(true_grad) < 1e-12:
        warning = " <-- Critical point (Zero gradient!)"
    elif true_grad < 0:
        warning = " <-- Gradient inversion (Runaway via positive feedback!)"
    else:
        warning = ""
    print(f"Error e={e:5.3f} rad (theta={np.degrees(theta):5.1f} deg) | "
          f"True={true_val:6.3f}, Linear={linear_approx:6.3f} | "
          f"True grad={true_grad:6.3f}{warning}")
```

---

## 1.2 "Stability Proof" via Lyapunov Functions and "Energy Dissipation Breakdown"

### 1.2.1 Proof of Lyapunov's Direct Method

For a physical error $\mathbf{e} \in \mathbb{R}^n$, define a scalar function representing the system's virtual "energy," $V(\mathbf{e}) = \frac{1}{2}\mathbf{e}^T P \mathbf{e}$, where $P$ is a symmetric positive-definite matrix ($P = P^T$ and all eigenvalues $\lambda_i(P) > 0$).

1. **Positive Definiteness & Radial Unboundedness**: $V(\mathbf{0}) = 0$, and for any $\mathbf{e} \neq \mathbf{0}$, by properties of the Rayleigh quotient,
   $$\frac{1}{2}\lambda_{\min}(P)\|\mathbf{e}\|^2 \le V(\mathbf{e}) \le \frac{1}{2}\lambda_{\max}(P)\|\mathbf{e}\|^2$$
   holds, so $V(\mathbf{e}) > 0$. Moreover, since $\lambda_{\min}(P) > 0$, $\|\mathbf{e}\| \to \infty \implies V(\mathbf{e}) \to \infty$ (**radial unboundedness**).
コードは注意してご使用ください。
2. Negative Definiteness of the Time Derivative: Differentiating $V(\mathbf{e})$ with respect to time along the equation of motion $\dot{\mathbf{e}} = \mathbf{f}(\mathbf{e})$, and noting that $P$ is symmetric:
$$\dot{V}(\mathbf{e}) = \frac{1}{2}\dot{\mathbf{e}}^T P \mathbf{e} + \frac{1}{2}\mathbf{e}^T P \dot{\mathbf{e}} = \mathbf{e}^T P \dot{\mathbf{e}} = \mathbf{e}^T P \mathbf{f}(\mathbf{e})$$
Substituting linear feedback $\mathbf{f}(\mathbf{e}) = (A - BK)\mathbf{e}$: since $\mathbf{e}^T P (A - BK) \mathbf{e}$ is a scalar, it equals its transpose $(\mathbf{e}^T P (A - BK) \mathbf{e})^T = \mathbf{e}^T (A - BK)^T P^T \mathbf{e} = \mathbf{e}^T (A - BK)^T P \mathbf{e}$. Taking the average of both forms rewrites it in symmetric matrix form:
$$\dot{V}(\mathbf{e}) = \frac{1}{2}\mathbf{e}^T P(A - BK)\mathbf{e} + \frac{1}{2}\mathbf{e}^T (A - BK)^T P \mathbf{e} = \frac{1}{2}\mathbf{e}^T \left( (A - BK)^T P + P(A - BK) \right) \mathbf{e}$$
When the Lyapunov equation $(A - BK)^T P + P(A - BK) = -Q$ holds (where $Q$ is a symmetric positive-definite matrix; a unique symmetric positive-definite solution $P$ exists if and only if all eigenvalues of $A - BK$ have strictly negative real parts),
$$\dot{V}(\mathbf{e}) = -\frac{1}{2}\mathbf{e}^T Q \mathbf{e} \le -\frac{1}{2}\lambda_{\min}(Q)|\mathbf{e}|^2 < 0 \quad (\forall \mathbf{e} \neq \mathbf{0})$$
Because the energy $V(\mathbf{e}) > 0$ decreases monotonically while preserving radial unboundedness, $\mathbf{e}(t) \to \mathbf{0}$ as $t \to \infty$ is proven (global asymptotic stability).

1.2.2 Failure Conditions (Limit of the Region of Attraction) and Prescription

• [Derivation of Failure Conditions]: Real motors have a torque limit $\tau_{\max}$, so the control input passes through a saturation function $\operatorname{sat}(u) = \operatorname{clip}(u, -\tau_{\max}, \tau_{\max})$. In an unstable open-loop system (e.g., an undamped inverted pendulum model $\ddot{e} = a e - b \operatorname{sat}(k e)$ with $a > 0, b > 0, k > 0$, assuming $bk \ge a$ so it does not destabilize before saturation), once the error grows large enough that $\vert{}ke\vert{} > \tau_{\max}$, the control effort caps out at a constant $b\tau_{\max}$, whereas the gravitational toppling force $ae$ continues to grow proportionally with the error. Therefore, starting from rest ($\dot{e} = 0$) or with an outward velocity ($e\dot{e} \ge 0$), the moment the state exits the region
$$a|e| > b\tau_{\max} \iff |e| > \frac{b\tau_{\max}}{a}$$
(outside the Region of Attraction, ROA), the sign of the acceleration locks into expanding the error, making recovery physically impossible under any control law (guaranteed fall). Note that the condition $bk \ge a$ ensures that at the boundary $e_{\text{ROA}} = \frac{b\tau_{\max}}{a}$, we strictly have $k e_{\text{ROA}} \ge \tau_{\max}$, meaning the actuator is already saturated.
• [Prescription]: Always compute the static ROA boundary $e_{\text{ROA}} = \frac{b\tau_{\max}}{a}$ during design, account for momentum (inertia) from velocity components, and place a hard limit (mechanical stopper or pre-deceleration boundary) at $50%$ of that limit (safety factor of 2).

1.2.3 Verification Code: Torque Saturation and Region of Attraction (ROA) Breakdown of an Inverted Pendulum (Pure NumPy)

```python
import numpy as np
print("=== 1.2 Inverted Pendulum: Torque Saturation & Region of Attraction (ROA) Breakdown ===")
a, b, k, tau_max = 10.0, 1.0, 20.0, 3.0  # Satisfies b*k = 20.0 >= a = 10.0
e_roa = (b * tau_max) / a  # 0.30 rad
print(f"Theoretical static limit e_ROA = {e_roa:.2f} rad")
for e_init in [0.15, 0.35]:  # Inside 50% safety margin vs. outside limit
e, v = e_init, 0.0
dt = 0.01
for _ in range(150):  # 1.5 s simulation (makes divergence clear)
u = np.clip(k * e, -tau_max, tau_max)
acc = a * e - b * u
v += acc * dt
e += v * dt
# Since this model has no damping (D-term), it sustains simple harmonic motion inside the stable zone
status = "Recoverable (No fall, undamped oscillation)" if abs(e) < 1.0 else "Fall / Divergence!"
print(f"Initial error e0={e_init:.2f} rad (at rest) -> after 1.5s e={e:8.2f} rad | {status}")
```

---

# Chapter 2:.txt
100%
# Chapter 2: The Trap of Finite Boxes — Digital Computers, Discretization, and Asynchrony

In Chapter 1, we saw how "pure mathematics"—which assumes continuous time and infinite precision—bares its fangs at real-world boundaries. In this chapter, we uncover the rift between software and physics that occurs the moment those equations are crammed into a microcontroller or PC: a box with finite memory and a discrete clock.

## 2.1 Accumulation of "Almost Zero": Floating-Point Error and Loss of Significance

In the mathematical world, 0.1 + 0.2 = 0.3 and (10¹⁶ + 1) - 10¹⁶ = 1. However, IEEE 754 floating-point numbers (`float64` / `float32`) in computers merely approximate real numbers using a finite number of bits (`float32` has 23 explicit significand bits + 1 implicit leading bit = 24 effective bits, giving a machine epsilon of \(\epsilon_{\text{mach}} = 2^{-23} \approx 1.19 \times 10^{-7}\)).

* **[Theory]**: Repeated integration yields exact current positions or angles (\(\mathbf{x}_{t+1} = \mathbf{x}_t + \mathbf{v}_t \Delta t\)).
* **[Proof of Failure Conditions (Domain of Validity)]**: For a floating-point number \(X \in [2^k, 2^{k+1})\), the spacing between adjacent representable values (Unit in the Last Place: \(\operatorname{ULP}\)) in `float32` is \(\operatorname{ULP}(X) = 2^{k-23}\). When adding a small increment Δ x to a large value X, if \(\vert{}\Delta x\vert{}\) falls below half of \(\operatorname{ULP}(X)\)—that is,

\[\vert{}\Delta x\vert{} < \frac{1}{2}\operatorname{ULP}(X)\]

exponent alignment (right-shifting) and round-to-nearest-even completely discard Δ x, resulting in \(X \oplus \Delta x = X\) (identical to adding zero: **loss of significance** / absorption). In particular, when X is a power of two (\(X = 2^k\)), \(\operatorname{ULP}(X) = X\epsilon_{\text{mach}}\), so the threshold matches \(\frac{\vert{}\Delta x\vert{}}{X} < \frac{1}{2}\epsilon_{\text{mach}} = 2^{-24} \approx 5.96 \times 10^{-8}\).

For example, when accumulating a tiny displacement Δ x = 0.1 mm every 1 ms in `float32`, rounding distortion begins even before total absorption occurs:
1. Once X reaches 2²⁰ ≈ 1.05 × 10⁶ mm (approx. 1.05 km), \(\operatorname{ULP}(X) = 2^{-3} = 0.125\text{ mm}\), causing `float32(0.1)` to round up to 0.125 mm at every step (+25% inflation).
2. Once X exceeds 2²¹ ≈ 2.10 × 10⁶ mm (approx. 2.10 km), \(\operatorname{ULP}(X) = 2^{-2} = 0.25\text{ mm}\), making the half-step 0.125 mm > 0.1 mm. At this point, Δ x = 0.1 mm is truncated completely to zero, and the robot becomes blind to its own motion.

Furthermore, when subtracting two nearly equal numbers causes catastrophic cancellation, normalization calculations (\(\mathbf{e} / \Vert{}\mathbf{e}\Vert{}\)) can suddenly divide by zero and produce `NaN` (Not a Number).
* **[Real-World Accident Example]**: In long-running autonomous mobile robots or industrial machinery, accumulated odometry or integral terms suffer rounding drift and absorption, suddenly causing loss of control and runaway behavior (similarly, the 1991 Patriot missile interception failure was caused by finite-bit representation and accumulation error: repeatedly summing the binary truncation error of 0.1 s inside 24-bit **fixed-point** registers over prolonged operation).
* **[Prescription]**: Never accumulate coordinates or time as unbounded global absolutes; instead, constantly reset and compute them as relative errors \(\mathbf{e}\) anchored at the current local position (the *Tanden* or robot center). Always guard divisions with an epsilon (`+ 1e-8`) or `np.clip`.

## 2.2 The Illusion of Continuous Time: Sampling Period Δ t and Discretization Divergence

Differential equations \(\dot{\mathbf{e}} = f(\mathbf{e})\) assume that time flows infinitely finely. In reality, programs observe and update the world only at discrete ticks (\(t_k = k\Delta t\)), such as `time.sleep(0.05)`.

* **[Theory]**: Writing ė = -Ke with gain K > 0 pulls the system smoothly back toward the target (or pushes it away from an obstacle via strong repulsion).
* **[Proof of Failure Conditions (Domain of Validity)]**: Discretizing via the forward Euler method yields the recurrence relation:

\[e_{k+1} = e_k - K\Delta t \, e_k = (1 - K\Delta t) e_k = (1 - K\Delta t)^{k+1} e_0\]

This geometric sequence converges to zero if and only if the magnitude of the common ratio is strictly less than 1:

\[\vert{}1 - K\Delta t\vert{} < 1 \iff -1 < 1 - K\Delta t < 1 \iff 0 < K\Delta t < 2\]

1. Region 1 < KΔ t < 2: The common ratio becomes negative, causing the state to overshoot the target on every step and oscillate with decaying amplitude while flipping sign.
2. Region KΔ t ≥ 2: \(\vert{}1 - K\Delta t\vert{} \ge 1\), causing the error amplitude to grow exponentially with every step—resulting in numerical explosion (**discretization divergence**). When repulsive forces surge near an obstacle, a single step's displacement jumping completely across the obstacle's thickness (**tunneling**) stems from this exact same discretization mechanism.
* **[Real-World Accident Example]**: Approaching an obstacle, a robot computes an excessive repulsive force that warps its calculated next position to the "far side of the obstacle," causing it to plow straight into the wall—or causing motors to chatter violently and strip their gears.
* **[Prescription]**: Accept the physical limit of the control period Δ t and enforce **Kinematic Clipping** (`np.clip`) to cap the maximum change per step at physical limits (stride length or maximum motor angular velocity × Δ t).

## 2.3 "Simultaneous" Does Not Exist: Asynchronous Threads and Deadlock Traps

In real robots and systems, sensors operate at vastly different speeds and asynchronous timings—voice recognition (taking seconds), camera frames (tens of milliseconds), and foot-level LiDAR or IMUs (a few milliseconds).

* **[Theory]**: Align all sensor readings to the latest timestamp, fuse them, and decide the next action.
* **[Failure Conditions (Domain of Validity)]**:
  1. **Blind Flight via Blocking Waits**: If the main control loop waits for a slow process (heavy vision inference or network I/O of duration \(T_{\text{slow}}\)) to finish, the system flies completely "blind and deaf" under its own inertia across a distance \(v \cdot T_{\text{slow}}\) during those hundreds of milliseconds.
  2. **Race Conditions (Torn Reads)**: If multiple threads overwrite shared variables without synchronization, \(e_x\) of a 3D vector \((e_x, e_y, e_z)\) may update to a new timestamp while \(e_y\) and \(e_z\) remain stale, producing a phantom vector pointing in a nonexistent direction.
  3. **Deadlock (Permanent Freeze)**: If Thread A holds Lock 1 while waiting for Lock 2, and Thread B holds Lock 2 while waiting for Lock 1, circular wait freezes the control loop forever, leaving the actuators locked on their last torque command.
* **[Real-World Accident Example]**: While the CPU is tied up processing a shouted "Watch out!" or camera object classification, foot-level drop-off detection (LiDAR) is blocked, and the robot tumbles down a staircase—or lock contention freezes the motor thread, holding the last torque command indefinitely.
* **[Prescription]**: Decouple the high-speed loop governing survival (reflexes, emergency stop, foot-level avoidance: *System 1*) completely asynchronously from the low-speed loop governing deliberation and dialogue (*System 2*). Inside shared memory locks (`threading.Lock`), perform only fast variable copies (snapshots) to keep lock hold times on the order of microseconds. Furthermore, forbid nested locks in principle (or enforce a strict global lock acquisition order across all threads) and use timeouts to prevent permanent deadlock freezes.

## 2.4 Chapter 2 Accompanying Simulation Code (Pure NumPy)

```python
import numpy as np

print("=== 2.1 Reproduction of Loss of Significance ===")
big_val_32 = np.float32(1e7)  # ~10 km in mm (ULP = 1.0, half-step 0.5 > 0.1)
tiny_step_32 = np.float32(0.1)

for _ in range(10000):
    big_val_32 += tiny_step_32

print(f"Expected value: {1e7 + 10000 * 0.1}")
print(f"float32 result: {big_val_32}  <-- Tiny displacements completely vanish (robot stops moving)")

# Prescription: Accumulate in relative error coordinates (Tanden-origin reset)
local_pos = np.float32(0.0)
for _ in range(10000):
    local_pos += tiny_step_32
print(f"Relative-coord sum: {local_pos:.3f}  <-- Avoids absorption (only binary rounding error remains)\n")

print("=== 2.2 Reproduction of Discretization Divergence & Obstacle Tunneling ===")
def simulate_wall(dt, K, use_clipping=False):
    x = 1.0          # Initial position (1 m from wall)
    v = -4.0         # Approaching wall at high speed: 4.0 m/s
    max_step = 0.05  # Prescription: Max displacement per step (physical limit 5 cm)

    for step in range(20):
        a_repulsion = K / (max(x, 1e-4) ** 2)
        v += a_repulsion * dt
        dx = v * dt

        if use_clipping:
            dx = np.clip(dx, -max_step, max_step)
            # Prevent velocity windup (in real hardware, pair with physical braking deceleration limits)
            v = dx / dt

        x += dx
        if x <= 0:
            return f"Step {step}: Wall collision / penetration occurred! (x = {x:.3f})"
        if x > 5.0:
            return f"Step {step}: Diverged into outer space via excessive repulsion! (x = {x:.3f})"
    return f"20 steps completed: Safely decelerated & avoided (final x = {x:.3f})"

print("[No Guard]   dt=0.1s, K=0.5, v0=-4.0:", simulate_wall(dt=0.1, K=0.5, use_clipping=False))
print("[With Guard] dt=0.1s, K=0.5, v0=-4.0:", simulate_wall(dt=0.1, K=0.5, use_clipping=True))
```
# Chapter 3: Techniques to Eliminate "Heavy Computation" via Geometry (Tanden Origin, Spherical Coordinates, and the Law of Cosines)

The theme of this chapter is "design wisdom that does not rely on computational resources." Before mounting expensive GPUs or complex numerical optimization solvers, we derive techniques that eliminate heavy matrix computations (such as matrix inversion $J^{-1}$) directly from the equations simply by changing how we set up our coordinate system (where we place our point of view) and applying elementary geometry. Throughout this chapter, $\mathbf{e}$ continues to represent the physical error vector measured from the center of the body.

## 3.1 Abandoning World Coordinates and Transitioning to the "Tanden Origin (Egocentric Polar/Spherical Coordinates)"

### 3.1.1 Definition and Proof of Cartesian-to-Spherical Coordinate Transformation

Set the center of the body (*Tanden*) as the origin $O(0, 0, 0)$, and define a right-handed Cartesian coordinate system with the $+x$-axis pointing forward, the $+y$-axis pointing left, and the $+z$-axis pointing vertically upward. Represent any target point $P(x, y, z)$ in space (i.e., the physical error vector $\mathbf{e} = (x, y, z)^T$ viewed from the *Tanden*) using spherical coordinates $(R, \Theta, \Phi)$, consisting of the radial distance from the origin $R$, the horizontal rotation angle (azimuth) $\Theta$, and the elevation angle above the horizontal plane $\Phi$.

Let $H(x, y, 0)$ be the foot of the perpendicular dropped from point $P$ onto the $xy$-plane, and let $Q(x, 0, 0)$ be the foot of the perpendicular dropped from point $H$ onto the $x$-axis.
1. In the right triangle $\triangle OQH$, by the Pythagorean theorem, the projected distance on the $xy$-plane $r = OH$ is:
   $$r = \sqrt{x^2 + y^2}$$
2. Next, applying the Pythagorean theorem to the right triangle $\triangle OHP$ in the vertical plane yields the 3D straight-line distance (radius) $R = OP$ from the origin to point $P$:
   $$R = \sqrt{r^2 + z^2} = \sqrt{x^2 + y^2 + z^2}$$
3. Since the azimuth $\Theta$ is measured from the positive $x$-axis toward the positive $y$-axis, for $r > 0$, the trigonometric ratios of $\triangle OQH$ give:
   $$\cos\Theta = \frac{x}{r}, \quad \sin\Theta = \frac{y}{r} \implies \Theta = \operatorname{atan2}(y, x)$$
4. Since the elevation $\Phi$ is the angle looking up from the $xy$-plane (segment $OH$) to segment $OP$, for $R > 0$, the trigonometric ratios of $\triangle OHP$ give:
   $$\cos\Phi = \frac{r}{R}, \quad \sin\Phi = \frac{z}{R} \implies \Phi = \operatorname{atan2}\left(z, \sqrt{x^2 + y^2}\right)$$

Conversely, the transformation from spherical coordinates $(R, \Theta, \Phi)$ back to Cartesian coordinates $(x, y, z)$ is uniquely determined by substituting the ratios above:

$$\begin{aligned}
x &= r\cos\Theta = R\cos\Phi\cos\Theta \\
y &= r\sin\Theta = R\cos\Phi\sin\Theta \\
z &= R\sin\Phi
\end{aligned}$$

### 3.1.2 Derivation of the Jacobian Matrix and Proof of Singularities (Why We Discard Matrix Inversion)

In conventional control engineering, to compute infinitesimal changes in spherical coordinate parameters $(\Delta R, \Delta \Theta, \Delta \Phi)^T$ from infinitesimal target displacements $(\Delta x, \Delta y, \Delta z)^T$, engineers differentiate the transformation equations to construct the Jacobian matrix $J$ and invert $J^{-1}$ at every step. Let us explicitly differentiate to derive $J$:

$$J = \frac{\partial (x, y, z)}{\partial (R, \Theta, \Phi)} = \begin{pmatrix} \frac{\partial x}{\partial R} & \frac{\partial x}{\partial \Theta} & \frac{\partial x}{\partial \Phi} \\ \frac{\partial y}{\partial R} & \frac{\partial y}{\partial \Theta} & \frac{\partial y}{\partial \Phi} \\ \frac{\partial z}{\partial R} & \frac{\partial z}{\partial \Theta} & \frac{\partial z}{\partial \Phi} \end{pmatrix} = \begin{pmatrix} \cos\Phi\cos\Theta & -R\cos\Phi\sin\Theta & -R\sin\Phi\cos\Theta \\ \cos\Phi\sin\Theta & R\cos\Phi\cos\Theta & -R\sin\Phi\sin\Theta \\ \sin\Phi & 0 & R\cos\Phi \end{pmatrix}$$

Expanding along the third row to compute the determinant $\det(J)$:

$$\begin{aligned}
\det(J) &= \sin\Phi \begin{vmatrix} -R\cos\Phi\sin\Theta & -R\sin\Phi\cos\Theta \\ R\cos\Phi\cos\Theta & -R\sin\Phi\sin\Theta \end{vmatrix} + R\cos\Phi \begin{vmatrix} \cos\Phi\cos\Theta & -R\cos\Phi\sin\Theta \\ \cos\Phi\sin\Theta & R\cos\Phi\cos\Theta \end{vmatrix} \\
&= \sin\Phi \left( R^2\sin\Phi\cos\Phi\sin^2\Theta + R^2\sin\Phi\cos\Phi\cos^2\Theta \right) \\
&\quad + R\cos\Phi \left( R\cos^2\Phi\cos^2\Theta + R\cos^2\Phi\sin^2\Theta \right) \\
&= R^2\sin^2\Phi\cos\Phi (\sin^2\Theta + \cos^2\Theta) + R^2\cos^3\Phi (\cos^2\Theta + \sin^2\Theta) \\
&= R^2\cos\Phi (\sin^2\Phi + \cos^2\Phi) \\
&= R^2\cos\Phi
\end{aligned}$$

* **[Theory]**: Computing the inverse matrix $J^{-1} = \frac{1}{\det(J)}\operatorname{adj}(J)$ yields exact rates of change for each spherical parameter from Cartesian target velocities.
* **[Failure Conditions (Domain of Validity)]**: Whenever $\det(J) = R^2 \cos\Phi$ becomes zero—namely at **$R = 0$ (the exact center of the *Tanden*)** or **$\Phi = \pm \frac{\pi}{2}$ (the zenith/nadir singularities directly overhead or underfoot)**—$\det(J) = 0$ and the inverse matrix $J^{-1}$ ceases to exist. Furthermore, in their neighborhood ($R\cos\Phi \approx 0$), the tiny denominator causes minute sensor noise $\Delta x, \Delta y$ to blow up $\Delta\Theta \propto \frac{1}{R\cos\Phi}\sqrt{\Delta x^2 + \Delta y^2}$ toward infinity (the mathematical essence of gimbal lock).
* **[Prescription]**: Stop using differentiation (inverse Jacobians) to integrate infinitesimal increments into the next angle; instead, solve directly and algebraically in one shot from the target point $(x, y, z)$ to spherical coordinates $(R, \Theta, \Phi)$ using $\operatorname{atan2}$ and square roots (relying on direct algebraic transformation rather than differentiation or matrix inversion). Note, however, that even with analytical transformation, near $r = \sqrt{x^2 + y^2} \approx 0$, the azimuth $\Theta = \operatorname{atan2}(y, x)$ jumps wildly due to sensor noise; therefore, always pair it with a guard that holds the previous $\Theta$ when $r < \epsilon$. Moreover, keeping the coordinate frame anchored at the *Tanden* origin simultaneously eliminates the "loss of significance in huge global coordinates" shown in Chapter 2.

---

## 3.2 Solving 2-Link Inverse Kinematics Using Only the "Law of Cosines"

### 3.2.1 Proof of the Law of Cosines and Derivation of Joint Angles

Set the base joint (shoulder or hip) as the local origin $O'$ (translated from the Chapter 3.1 *Tanden* origin $O$ to the joint location), the middle joint (elbow or knee) as point $E$, and the end-effector (hand or foot) as point $P$. Let the link lengths be $O'E = L_1$ and $EP = L_2$, and let the straight-line distance from the local origin to the end-effector be $O'P = R$.

In $\triangle O'EP$, drop a perpendicular $PH$ from vertex $P$ onto side $O'E$ (or its extension). Letting the interior angle at the middle joint be $\angle O'EP = \gamma$, the exterior angle is $\angle PEH = \pi - \gamma$.

1. In the right triangle $\triangle EHP$,
   $$PH = L_2\sin(\pi - \gamma) = L_2\sin\gamma, \quad EH = L_2\cos(\pi - \gamma) = -L_2\cos\gamma$$
   (*Note: $EH$ is treated as a **signed length**, becoming negative when $\gamma$ is acute.*)
2. Apply the Pythagorean theorem to the right triangle $\triangle O'HP$. With hypotenuse $O'P = R$, base $O'H = O'E + EH = L_1 - L_2\cos\gamma$, and height $PH = L_2\sin\gamma$, the following holds (valid regardless of whether $\gamma$ is acute or obtuse):

$$\begin{aligned}
R^2 &= (L_1 - L_2\cos\gamma)^2 + (L_2\sin\gamma)^2 \\
&= L_1^2 - 2L_1 L_2\cos\gamma + L_2^2\cos^2\gamma + L_2^2\sin^2\gamma \\
&= L_1^2 + L_2^2 - 2L_1 L_2\cos\gamma
\end{aligned}$$

Solving this equation for $\cos\gamma$ uniquely determines the interior angle $\gamma$ of the middle joint (elbow/knee):

$$\cos\gamma = \frac{L_1^2 + L_2^2 - R^2}{2L_1 L_2}$$

Defining the fully extended state of the elbow or knee as flexion angle $\theta_2 = 0$, we have $\gamma = \pi - |\theta_2|$, so $\cos\gamma = \cos(\pi - |\theta_2|) = -\cos\theta_2$. Thus, the magnitude of the flexion angle is fixed as:

$$\cos\theta_2 = \frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2} \implies |\theta_2| = \arccos\left(\frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2}\right)$$

Next, the opening angle $\alpha = \angle EO'P$ of the base joint (shoulder/hip) relative to the reference line $O'P$ is derived immediately from the same Law of Cosines, $L_2^2 = L_1^2 + R^2 - 2 L_1 R \cos\alpha$ (assuming $R > 0$; when $L_1 = L_2$ and $R = 0$, the denominator becomes zero, making the clipping in Section 3.2.2 mandatory):

$$\cos\alpha = \frac{L_1^2 + R^2 - L_2^2}{2L_1 R} \implies \alpha = \arccos\left(\frac{L_1^2 + R^2 - L_2^2}{2L_1 R}\right)$$

Consequently, once the end-effector elevation angle $\Phi$ is known, the absolute base joint angle $\theta_1$ and middle joint flexion angle $\theta_2$ are obtained purely by addition and subtraction, with signs matching the chosen configuration (elbow-up vs. elbow-down):

$$\theta_1 = \Phi \pm \alpha, \qquad \theta_2 = \mp \arccos\left(\frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2}\right) \quad (\text{signs taken in the same order})$$

### 3.2.2 Proof of Failure Conditions (Physical Reachability Limits) via the Triangle Inequality

* **[Theory]**: Using the $\arccos$ formulas above, joint angles $(\theta_1, \theta_2)$ can be calculated instantaneously for any target distance $R$ without matrix operations.
* **[Failure Conditions (Domain of Validity)]**: The real-valued domain of $\arccos(u)$ is $-1 \le u \le 1$. Substituting the expression for $\cos\theta_2$ and solving the inequality:

$$-1 \le \frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2} \le 1$$

Multiplying through by the denominator $2 L_1 L_2 > 0$:

$$-2L_1 L_2 \le R^2 - L_1^2 - L_2^2 \le 2L_1 L_2$$

Adding $L_1^2 + L_2^2$ to all sides:

$$(L_1 - L_2)^2 \le R^2 \le (L_1 + L_2)^2$$

コードは注意してご使用ください。
Taking square roots for $R \ge 0$ directly reveals the Triangle Inequality of Euclidean geometry:
$$|L_1 - L_2| \le R \le L_1 + L_2$$
• When $R > L_1 + L_2$: Even with the arm fully extended, the target is out of reach ($\cos\theta_2 > 1$, outputting NaN and halting).
• When $R < \vert{}L_1 - L_2\vert{}$: The target is too close to the chest; even with the arm folded maximally, the hand cannot reach back ($\cos\theta_2 < -1$, likewise producing NaN).
• Furthermore, right before the boundary $R = L_1 + L_2$ (the full-extension singularity), the derivative $\frac{d}{du}\arccos(u) = -\frac{1}{\sqrt{1 - u^2}}$ diverges to $-\infty$, meaning attempting to reach just 1 mm further demands infinite joint angular velocity.
• [Prescription]: Turn the triangle inequality derived from thought experiment directly into a defensive wall in code. Before passing target distance $R$ to the Law of Cosines, always clamp (np.clip) it to a reachable workspace buffered by a physical margin $\epsilon > 0$ (e.g., 1–2% of link length). Additionally, to prevent floating-point rounding errors like 1.0000000000000002 from sneaking in, apply a second np.clip(..., -1.0, 1.0) directly to the argument of np.arccos:
$$R_{\text{safe}} = \operatorname{clip}\left(R,; |L_1 - L_2| + \epsilon,; L_1 + L_2 - \epsilon\right)$$

3.3 Traps in Rotation Representations: Proof of Rodrigues' Rotation Formula and Quaternion Milestones


3.3.1 Geometric Derivation of Rodrigues' Rotation Formula

Let $\mathbf{n}$ ($|\mathbf{n}| = 1$) be a unit vector representing the rotation axis, $\mathbf{v}$ be any 3D vector to be rotated, and $\psi$ be the rotation angle (positive according to the right-hand rule).
1. Orthogonally decompose $\mathbf{v}$ into a component $\mathbf{v}{\parallel}$ parallel to axis $\mathbf{n}$ and a component $\mathbf{v}{\perp}$ perpendicular to $\mathbf{n}$:
$$\mathbf{v}{\parallel} = (\mathbf{v} \cdot \mathbf{n})\mathbf{n}, \quad \mathbf{v}{\perp} = \mathbf{v} - (\mathbf{v} \cdot \mathbf{n})\mathbf{n}$$
2. Rotating $\mathbf{v}$ around axis $\mathbf{n}$ leaves the parallel component $\mathbf{v}{\parallel}$ completely unchanged ($\mathbf{v}'{\parallel} = (\mathbf{v} \cdot \mathbf{n})\mathbf{n}$).
3. In the plane perpendicular to $\mathbf{n}$, a vector orthogonal to $\mathbf{v}{\perp}$ with identical length is given by the cross product $\mathbf{w} = \mathbf{n} \times \mathbf{v} = \mathbf{n} \times \mathbf{v}{\perp}$. Rotating $\mathbf{v}{\perp}$ by angle $\psi$ within this plane is simply a standard 2D planar rotation:
$$\mathbf{v}'{\perp} = \mathbf{v}_{\perp}\cos\psi + \mathbf{w}\sin\psi = \left(\mathbf{v} - (\mathbf{v} \cdot \mathbf{n})\mathbf{n}\right)\cos\psi + (\mathbf{n} \times \mathbf{v})\sin\psi$$
4. Summing the parallel component and the rotated perpendicular component yields Rodrigues' Rotation Formula:
$$\mathbf{v}' = \mathbf{v}'{\parallel} + \mathbf{v}'{\perp} = \mathbf{v}\cos\psi + (\mathbf{n} \times \mathbf{v})\sin\psi + \mathbf{n}(\mathbf{n} \cdot \mathbf{v})(1 - \cos\psi)$$
• [Failure Conditions & Prescription]: When attempting to align a normalized current gaze vector $\mathbf{a}$ with a normalized target vector $\mathbf{b}$ ($\Vert{}\mathbf{a}\Vert{} = \Vert{}\mathbf{b}\Vert{} = 1$) by constructing the rotation axis via $\mathbf{n} = \frac{\mathbf{a} \times \mathbf{b}}{\Vert{}\mathbf{a} \times \mathbf{b}\Vert{}}$, if $\mathbf{a}$ and $\mathbf{b}$ are exactly parallel ($\psi = 0$) or antiparallel ($\psi = \pi$), the cross product vanishes ($\mathbf{a} \times \mathbf{b} = \mathbf{0}$), causing division by zero.
When the cross-product magnitude $s = |\mathbf{a} \times \mathbf{b}| < \epsilon$, branch based on the sign of the dot product $c = \mathbf{a} \cdot \mathbf{b}$:
	1. $c > 0$ (same direction): No rotation required ($\mathbf{v}' = \mathbf{v}$).
	2. $c < 0$ (directly opposite, $\psi = \pi$): To reliably flip $\mathbf{a}$ by $180^\circ$ to $-\mathbf{a}$, we need a rotation axis $\mathbf{n}$ strictly orthogonal to $\mathbf{a}$ (using a reference vector not as a fixed axis itself, but as a "seed" for a cross product). Prepare two mutually orthogonal unit vectors $\mathbf{u}{\text{up}}$ and $\mathbf{u}{\text{right}}$; choose $\mathbf{u}{\text{seed}} = \mathbf{u}{\text{up}}$ if $|\mathbf{a} \cdot \mathbf{u}{\text{up}}| < 1 - \delta$ (e.g., $\delta = 10^{-3}$), or $\mathbf{u}{\text{seed}} = \mathbf{u}{\text{right}}$ if nearly parallel, and construct:
$$\mathbf{n} = \frac{\mathbf{a} \times \mathbf{u}{\text{seed}}}{|\mathbf{a} \times \mathbf{u}_{\text{seed}}|}$$
Rotating by $\psi = \pi$ around $\mathbf{n}$ guarantees $\mathbf{a} \cdot \mathbf{n} = 0$ and a strictly nonzero denominator across all orientations in 3D space—providing a complete guard free of division by zero, flip failures, or fixed points.

3.3.2 Supplement: Quaternion Milestones and Domain of Validity

• Terminology Milestone (Geometric Identity): Discovered by Hamilton in 1843, a unit quaternion $q = (w, \mathbf{u}) = \left(\cos\frac{\psi}{2},; \mathbf{n}\sin\frac{\psi}{2}\right)$ is geometrically a "storage box for half-angle trigonometric ratios." Expanding the sandwich product $\mathbf{v}' = q \mathbf{v} q^$ of a pure imaginary quaternion $(0, \mathbf{v})$ by $q$ and its conjugate $q^ = (w, -\mathbf{u})$ matches Rodrigues' rotation formula identically via the double-angle identities $\cos^2\frac{\psi}{2} - \sin^2\frac{\psi}{2} = \cos\psi$ and $2\sin\frac{\psi}{2}\cos\frac{\psi}{2} = \sin\psi$.
• Domain of Validity:
	1. Scaling Breakdown via Norm Drift ($|q| \neq 1$): If numerical integration drift causes $|q| = 1 + \delta$, the sandwich product $q \mathbf{v} q^*$ scales vector lengths by $(1+\delta)^2$, causing rigid-body models to physically stretch or shrink. Re-normalizing $q \leftarrow q / |q|$ after every update is mandatory.
	2. Shortest-Path Inversion via Double Cover ($q$ vs. $-q$): Since $(-q)\mathbf{v}(-q^) = q\mathbf{v}q^$, both $q$ and $-q$ represent the exact same 3D orientation. During Spherical Linear Interpolation (SLERP), interpolating when $q_1 \cdot q_2 < 0$ takes the "long way around" (exceeding $180^\circ$, up to nearly $360^\circ$) instead of the shortest rotation—potentially twisting robot joints apart. Always check $q_1 \cdot q_2 < 0$ and negate one quaternion before interpolating.
	3. Axis Indeterminacy at $180^\circ$ ($\psi = \pi$) Rotation: At the exact antipodal flip ($\psi = \pi$), $\cos\frac{\pi}{2} = 0$, so no unique shortest great-circle path exists.

3.4 Chapter 3 Accompanying Verification Code (Pure NumPy)

```python
import numpy as np
print("=== 3.1 Verification of Zenith Singularity Explosion in Jacobian J^-1 ===")
R = 1.0
for deg in [45.0, 89.0, 89.999, 90.0]:
Phi = np.radians(deg)
det_J = (R ** 2) * np.cos(Phi)
noise_amplification = 1.0 / max(R * abs(np.cos(Phi)), 1e-16)
print(f"Elevation {deg:6.3f} deg | det(J) = {det_J:.2e} | Noise amplification = {noise_amplification:.2e}x")
print("\n=== 3.2 Verification of Triangle Inequality Violation & Clipping in Law of Cosines ===")
L1, L2 = 0.30, 0.25
def solve_ik_2link(R_target, use_clip=False):
eps = 0.005
if use_clip:
R = np.clip(R_target, abs(L1 - L2) + eps, (L1 + L2) - eps)
else:
R = R_target
cos_theta2 = (R2 - L12 - L2**2) / (2 * L1 * L2)
if use_clip:
cos_theta2 = np.clip(cos_theta2, -1.0, 1.0)
return np.arccos(cos_theta2)

Note: Without guard (use_clip=False), r_test=0.60 and 0.02 trigger


RuntimeWarning: invalid value encountered in arccos and output nan

for r_test in [0.40, 0.60, 0.02]:
t2_raw = solve_ik_2link(r_test, use_clip=False)
t2_safe = solve_ik_2link(r_test, use_clip=True)
print(f"Target R={r_test:.2f}m | Unprotected: {t2_raw} | Protected: {np.degrees(t2_safe):.1f} deg")
print("\n=== 3.3 Equivalence of Rodrigues' Rotation Formula & Quaternion Rotation ===")
def rodrigues_rotate(v, axis, psi):
n = axis / np.linalg.norm(axis)
return (v * np.cos(psi)
+ np.cross(n, v) * np.sin(psi)
+ n * np.dot(n, v) * (1.0 - np.cos(psi)))
def quat_rotate(v, axis, psi):
n = axis / np.linalg.norm(axis)
w = np.cos(psi / 2.0)
u = n * np.sin(psi / 2.0)
return v + 2.0 * np.cross(u, np.cross(u, v) + w * v)
v_init = np.array([1.0, 0.0, 0.0])
rot_axis = np.array([0.0, 1.0, 1.0])
angle = np.radians(73.0)
v_rod = rodrigues_rotate(v_init, rot_axis, angle)
v_quat = quat_rotate(v_init, rot_axis, angle)
print(f"Rodrigues result : {np.round(v_rod, 6)}")
print(f"Quaternion result: {np.round(v_quat, 6)}  <-- Exact match (error: {np.linalg.norm(v_rod - v_quat):.2e})")
```

---
# Part 1 Addendum: Lyapunov Stability Analysis and Design Checklist to Prevent Breakdown in Practice

## Role of This Addendum: Why the "Lyapunov Function $V$" Is Your Lifeline in Practical Design

When deploying a control system onto real hardware (a microcontroller or DSP), it is common for a system that converged flawlessly in continuous-time simulation to oscillate or diverge on the actual machine. Moreover, in practical systems such as robotic arms or motor drives, physical constraints often make it impossible to apply damping directly to position (allowing damping only on velocity), or sensor constraints prevent direct measurement of certain state variables or physical parameters.

Lyapunov stability theory is not merely an abstract mathematical proof tool. Under these real-world constraints, it serves as a **Design Checkpoint (Safety Criterion)** to verify that the entire system will reliably converge to the origin, and to determine safe control gains, sampling periods, and estimator structures.

To make cross-referencing with standard control engineering literature straightforward, this addendum denotes the state error vector as $\mathbf{x} = [x_1, x_2]^T \in \mathbb{R}^2$ (corresponding to the physical error vector $\mathbf{e}$ in Part 1, with units of $[\text{m}]$, $[\text{rad}]$, or their time derivatives). Using a 2D system as a baseline, we organize common misapplications of theory in practice alongside the proper construction of $V(\mathbf{x})$, pairing every derivation with its failure conditions.

### [Fundamental Premise] Definition of "Stability" in Practice and the 3 Core Conditions

For a control system to be asymptotically stable, **every component** of the state vector $\mathbf{x} = [x_1, x_2, \dots, x_n]^T$ (including internal states such as estimation errors) must simultaneously converge to the origin ($\mathbf{0}$). Under this premise, a candidate Lyapunov function $V(\mathbf{x})$ must satisfy three strict conditions:

1. **Positive Definiteness (Zero-Blind-Spot Principle)**: Include all state variables (including unmeasured internal states and estimation errors), ensuring $V(\mathbf{0}) = 0$ and $V(\mathbf{x}) > 0$ for all $\mathbf{x} \neq \mathbf{0}$.
2. **Radial Unboundedness (Guarantee of Global Stability)**: Ensure $V(\mathbf{x}) \to \infty$ as $\|\mathbf{x}\| \to \infty$ (guaranteeing the system cannot spill out of the evaluation basin even for large initial errors).
3. **Monotonic Decrease (Guarantee of Energy Dissipation)**: Satisfy $\dot{V}(\mathbf{x}) < 0$ in continuous time, or the per-step difference $\Delta V_k = V(\mathbf{x}_{k+1}) - V(\mathbf{x}_k) < 0$ in discrete time (digital implementation).

---

## A.1 Checkpoint 1: Verification via the "Discrete-Time Lyapunov Equation" for Digital Implementation

### 1. Theoretical Derivation (The Gap Between Continuous Time and Discrete Time)

Consider a 2D system that is asymptotically stable in continuous time (e.g., two independent axis position controllers):

$$\begin{cases} \dot{x}_1(t) = -a x_1(t) \\ \dot{x}_2(t) = -b x_2(t) \end{cases} \quad (a > 0,\; b > 0)$$

Choosing the Lyapunov function $V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2)$, its continuous-time derivative is:

$$\dot{V} = x_1\dot{x}_1 + x_2\dot{x}_2 = -a x_1^2 - b x_2^2 < 0 \quad (\forall \mathbf{x} \neq \mathbf{0})$$

which appears stable no matter how large gains $a$ and $b$ are set. However, when implemented on a microcontroller with sampling period $T > 0$ (via forward Euler discretization: $\mathbf{x}_{k+1} = \mathbf{x}_k + T\dot{\mathbf{x}}_k$), the state equations become:

$$\begin{cases} x_{1,k+1} = (1 - aT)x_{1,k} \\ x_{2,k+1} = (1 - bT)x_{2,k} \end{cases}$$

Expanding the per-step energy change $\Delta V_k = V(\mathbf{x}_{k+1}) - V(\mathbf{x}_k)$ step-by-step yields:

$$\begin{aligned} \Delta V_k &= \frac{1}{2}(x_{1,k+1}^2 + x_{2,k+1}^2) - \frac{1}{2}(x_{1,k}^2 + x_{2,k}^2) \\ &= \frac{1}{2}\left\{(1 - aT)^2 - 1\right\}x_{1,k}^2 + \frac{1}{2}\left\{(1 - bT)^2 - 1\right\}x_{2,k}^2 \\ &= \frac{1}{2}(1 - 2aT + a^2 T^2 - 1)x_{1,k}^2 + \frac{1}{2}(1 - 2bT + b^2 T^2 - 1)x_{2,k}^2 \\ &= \frac{1}{2}aT(aT - 2)x_{1,k}^2 + \frac{1}{2}bT(bT - 2)x_{2,k}^2 \end{aligned}$$

### 2. Failure Conditions (Domain of Validity) and Prescription

* **[Failure Condition]**: Even if the continuous-time system is stable ($a > 0, b > 0$), increasing gain $a$ for faster response—or experiencing an increase in sampling period $T$ due to CPU load—such that **$aT \ge 2$** causes the coefficient of $x_{1,k}^2$ to become non-negative ($\ge 0$). For instance, with $a = 1, b = 0.2, T = 2.5$, $x_2$ converges to $0$ while $x_1$ diverges to infinity with alternating signs ($1 \to -1.5 \to 2.25 \dots$).
* **[Prescription (Discrete-Time Lyapunov Equation)]**: For digital implementations, rather than using the continuous-time equation $A^T P + PA = -Q$, solve for a symmetric positive-definite matrix $P$ satisfying the **discrete-time Lyapunov equation** for the discrete system $\mathbf{x}_{k+1} = A_d \mathbf{x}_k$:

$$A_d^T P A_d - P = -Q \quad (Q > 0 \text{ is any symmetric positive-definite matrix})$$

This strictly guarantees $\Delta V_k = \mathbf{x}_k^T (A_d^T P A_d - P)\mathbf{x}_k = -\mathbf{x}_k^T Q \mathbf{x}_k < 0$, allowing you to calculate the exact design limits on your gains for a given sampling period $T$ beforehand (in this example, $0 < aT < 2$ and $0 < bT < 2$).

---

## A.2 Checkpoint 2: Designing $V(\mathbf{x})$ Under Physical Constraints (Variables Without Direct Damping)

### 1. Theoretical Derivation (LaSalle's Invariance Principle and Cross-Term Design)

It is tempting to say, "It diverges because you forgot a damping term." However, in practical physical systems (such as PD control of motor angle $x_1$ and angular velocity $x_2$), the kinematics dictate that the derivative of position *is* velocity ($\dot{x}_1 = x_2$); it is physically impossible to insert a direct damping term like $-kx_1$ into the position equation. Damping (viscous friction or D-gain) can only enter the velocity equation $x_2$:

$$\begin{cases} \dot{x}_1 = x_2 & (\text{Position rate} = \text{velocity; direct damping is physically impossible}) \\ \dot{x}_2 = -k_p x_1 - k_d x_2 & (\text{Acceleration equation; controlled via P-gain and D-gain}) \end{cases} \quad (k_p > 0,\; k_d > 0)$$

For simplicity, let us examine two verification steps using a baseline model with $k_p = 1, k_d = 1$ ($\dot{x}_1 = x_2,\; \dot{x}_2 = -x_1 - x_2$).

#### Verification Step A: Naive Energy Function and "LaSalle's Invariance Principle"
First, compute the time derivative of the naive physical total energy $V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2)$:

$$\dot{V} = x_1\dot{x}_1 + x_2\dot{x}_2 = x_1(x_2) + x_2(-x_1 - x_2) = -x_2^2 \le 0$$

Here, $\dot{V}$ is only **negative semi-definite ($\le 0$)** rather than strictly negative definite ($< 0$), because whenever $x_2 = 0$, $\dot{V} = 0$ even if a non-zero position error $x_1 \neq 0$ remains. The criterion used to bridge this gap is **LaSalle's Invariance Principle**.

> **[Practical Decision Rule: LaSalle's Invariance Principle]**
> For a positive-definite, radially unbounded function $V(\mathbf{x})$ satisfying $\dot{V}(\mathbf{x}) \le 0$, the system converges to the **largest invariant set $M$** contained within the set $E = \{\mathbf{x} \mid \dot{V}(\mathbf{x}) = 0\}$ where trajectories can remain forever.
> Therefore, if you can verify that *no trajectory satisfying the equations of motion can stay inside $\dot{V}(\mathbf{x}) \equiv 0$ other than the origin $\mathbf{x} = \mathbf{0}$*, all variables—including those without direct damping—are guaranteed to converge to the origin.

1. The set where $\dot{V} = -x_2^2 = 0$ is $E = \{(x_1, x_2) \mid x_2 = 0\}$.
2. If the system stays on $E$ forever ($x_2(t) \equiv 0$), its time derivative must also be identically zero ($\dot{x}_2(t) \equiv 0$).
3. Substituting $x_2 = 0$ and $\dot{x}_2 = 0$ into the second equation $\dot{x}_2 = -x_1 - x_2$ yields $0 = -x_1 - 0 \implies x_1 = 0$ (because the spring restoring force $-x_1$ acts on the mass, it is physically impossible to remain stationary at zero velocity when $x_1 \neq 0$).
4. Hence, the largest invariant set is solely the origin $M = \{(0, 0)\}$, guaranteeing convergence of the entire system.

#### Verification Step B: Active Design of $V(\mathbf{x})$ with "Cross Terms" (Constructing Strict $\dot{V} < 0$)
When you want to quantify robustness against disturbances or modeling errors (such as guaranteeing a convergence decay rate), do not stop at LaSalle's principle—construct $V(\mathbf{x})$ itself with a **cross term** to achieve strict negative definiteness ($\dot{V} < 0$). To pull the energy of the undamped variable $x_1$ into $\dot{V}$, add a cross term $\frac{1}{2}x_1 x_2$ (which corresponds to solving the Lyapunov equation $A^T P + PA = -Q$ for linear systems):

$$V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2) + \frac{1}{2}x_1 x_2 = \frac{1}{2}\begin{pmatrix} x_1 & x_2 \end{pmatrix}\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}\begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$$

* **[Proof 1] Positive Definiteness of $V(\mathbf{x})$**: Completing the square gives:
  $$V(x_1, x_2) = \frac{1}{2}\left(x_1^2 + x_1 x_2 + \frac{1}{4}x_2^2\right) - \frac{1}{8}x_2^2 + \frac{1}{2}x_2^2 = \frac{1}{2}\left(x_1 + \frac{1}{2}x_2\right)^2 + \frac{3}{8}x_2^2$$
  which strictly satisfies $V > 0$ for all $(x_1, x_2) \neq (0, 0)$.
* **[Proof 2] Strict Negative Definiteness of $\dot{V}(\mathbf{x})$**:
  $$\begin{aligned} \dot{V} &= x_1\dot{x}_1 + x_2\dot{x}_2 + \frac{1}{2}\dot{x}_1 x_2 + \frac{1}{2}x_1\dot{x}_2 \\ &= x_1 x_2 + x_2(-x_1 - x_2) + \frac{1}{2}x_2^2 + \frac{1}{2}x_1(-x_1 - x_2) \\ &= x_1 x_2 - x_1 x_2 - x_2^2 + \frac{1}{2}x_2^2 - \frac{1}{2}x_1^2 - \frac{1}{2}x_1 x_2 \\ &= -\frac{1}{2}x_1^2 - \frac{1}{2}x_1 x_2 - \frac{1}{2}x_2^2 \\ &= -\frac{1}{2}\left(x_1 + \frac{1}{2}x_2\right)^2 - \frac{3}{8}x_2^2 = -V(x_1, x_2) < 0 \quad ((x_1, x_2) \neq (0, 0)) \end{aligned}$$
コードは注意してご使用ください。
Thus $\dot{V} = -V$, immediately proving exponential stability with decay rate $V(t) = V(0)e^{-t}$.

2. Failure Conditions (Domain of Validity) and Prescription

• [Failure Condition 1: Missing Restoring Force ($k_p = 0$)]: If the P-gain is zero ($k_p = 0$) so $\dot{x}_2 = -k_d x_2$, substituting $x_2 = 0, \dot{x}_2 = 0$ into $\dot{V} = -k_d x_2^2 = 0$ yields $0 = 0$. The variable $x_1$ can remain at any arbitrary constant (the invariant set becomes the entire $x_1$-axis, leaving a permanent steady-state offset).
• [Failure Condition 2: Excessive Cross-Term Coefficient]: In a general cross-term function
$$V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2) + \epsilon x_1 x_2 = \frac{1}{2}\begin{pmatrix} x_1 & x_2 \end{pmatrix}\begin{pmatrix} 1 & \epsilon \ \epsilon & 1 \end{pmatrix}\begin{pmatrix} x_1 \ x_2 \end{pmatrix}$$
choosing $|\epsilon| \ge 1$ causes an eigenvalue ($1 \pm \epsilon$) of matrix $P$ to become zero or negative, destroying the positive definiteness of $V(\mathbf{x})$ itself.
• [Prescription]: For variables without direct damping, always verify the presence of a restoring force ($k_p > 0$) using LaSalle's invariance principle, and when guaranteeing a convergence time constant, use a cross-term $V(\mathbf{x})$ (solution $P$ to the Lyapunov equation) that preserves positive definiteness to establish $\dot{V} \le -\alpha V$.

A.3 Checkpoint 3: Eliminating "Apparent Stability" Caused by Design Oversights

When crafting $V(\mathbf{x})$ in practice (especially in nonlinear or adaptive control), omitting either of the following two conditions creates a fatal bug where "the math says $\dot{V} < 0$, yet the physical machine diverges."

1. Blind-Spot Omission (Positive Definiteness Violation): Leaving Variables Out of $V(\mathbf{x})$

• Target System: $\dot{x}_1 = -x_1,; \dot{x}_2 = +x_2$ (a 2D system containing an unstable internal mode $x_2$).
• Flawed Design: Using only the measurable state $x_1$ to define $V(x_1, x_2) = \frac{1}{2}x_1^2$ gives $\dot{V} = -x_1^2 \le 0$, making the system appear stable.
• Failure Condition (Domain of Validity): This corresponds directly to unobservable unstable modes (internal instability)—for instance, the output ($x_1$) tracks its target while an internal integrator or actuator current ($x_2$) saturates and diverges.
• Prescription: Include every system state variable (including integrator states and internal dynamics) inside $V(\mathbf{x})$, and verify $\mathbf{x} \neq \mathbf{0} \implies V(\mathbf{x}) > 0$.

2. Time-Decaying $V(\mathbf{x}, t)$ Illusion (Lack of a Uniform Lower Bound)

• Target System: $\dot{x}_1 = 0.1 x_1,; \dot{x}2 = 0.1 x_2$ (an unstable system whose solution $x_i(t) = x{i,0}e^{0.1t}$ diverges).
• Flawed Design: In time-varying or adaptive control analysis, attaching a decaying weight like $V(x_1, x_2, t) = (x_1^2 + x_2^2)e^{-t}$ gives, for all $t$:
$$\dot{V} = 2(0.1 x_1^2 + 0.1 x_2^2)e^{-t} - (x_1^2 + x_2^2)e^{-t} = -0.8(x_1^2 + x_2^2)e^{-t} < 0$$
• Failure Condition (Domain of Validity): Because the measuring stick itself shrinks as $e^{-t}$, the numerical value decreases even while the physical state $\mathbf{x}(t)$ blows up.
• Prescription: For non-autonomous systems (explicitly time-dependent), always verify that $V(\mathbf{x}, t)$ is bounded below by a time-invariant positive-definite function $W_1(\mathbf{x})$ ($0 < W_1(\mathbf{x}) \le V(\mathbf{x}, t)$).

A.4 Checkpoint 4: Designing Augmented $V$ Functions When States or Parameters Are Unmeasured

In practice, cost or space constraints often force us to omit a tachometer (velocity sensor), or physical parameters like payload mass and surface friction are unknown and time-varying. When substituting estimated values ($\hat{\mathbf{x}}$ or $\hat{\theta}$) for unmeasured quantities, construct an augmented Lyapunov function that includes both the control error $\mathbf{x}$ and the estimation error $\tilde{\mathbf{x}}$.

1. Partially Unmeasured State Variables (State Observer + Composite Lyapunov Function)

When position $x_1$ is measured but velocity $x_2$ is unmeasured, we feed back the observer's velocity estimate $\hat{x}_2$ via $\mathbf{u} = -K\hat{\mathbf{x}}$. Defining the estimation error $\tilde{\mathbf{x}} = \mathbf{x} - \hat{\mathbf{x}}$, the closed-loop dynamics become:
$$\begin{cases} \dot{\mathbf{x}} = (A - BK)\mathbf{x} + BK\tilde{\mathbf{x}} \ \dot{\tilde{\mathbf{x}}} = (A - LC)\tilde{\mathbf{x}} \end{cases}$$
Assuming both $A - BK$ and $A - LC$ are Hurwitz (stable), for any symmetric positive-definite matrices $Q_c > 0$ and $Q_o > 0$, there exist symmetric positive-definite matrices $P_c > 0$ and $P_o > 0$ satisfying:
$$(A - BK)^T P_c + P_c(A - BK) = -Q_c, \qquad (A - LC)^T P_o + P_o(A - LC) = -Q_o$$
• [Theoretical Derivation]: Combine the controller Lyapunov function $V_c(\mathbf{x}) = \mathbf{x}^T P_c \mathbf{x}$ with the observer error Lyapunov function $V_o(\tilde{\mathbf{x}}) = \tilde{\mathbf{x}}^T P_o \tilde{\mathbf{x}}$ weighted by $\gamma > 0$ to form a composite Lyapunov function:
$$V(\mathbf{x}, \tilde{\mathbf{x}}) = V_c(\mathbf{x}) + \gamma V_o(\tilde{\mathbf{x}}) = \mathbf{x}^T P_c \mathbf{x} + \gamma \tilde{\mathbf{x}}^T P_o \tilde{\mathbf{x}}$$
Computing $\dot{V}$ reveals an interconnection (cross) term between control and estimation:
$$\begin{aligned} \dot{V} &= \dot{\mathbf{x}}^T P_c \mathbf{x} + \mathbf{x}^T P_c \dot{\mathbf{x}} + \gamma \left(\dot{\tilde{\mathbf{x}}}^T P_o \tilde{\mathbf{x}} + \tilde{\mathbf{x}}^T P_o \dot{\tilde{\mathbf{x}}}\right) \ &= -\mathbf{x}^T Q_c \mathbf{x} + 2\mathbf{x}^T P_c BK \tilde{\mathbf{x}} - \gamma \tilde{\mathbf{x}}^T Q_o \tilde{\mathbf{x}} \ &\le -\lambda_{\min}(Q_c)|\mathbf{x}|^2 + 2|P_c BK|2|\mathbf{x}||\tilde{\mathbf{x}}| - \gamma \lambda{\min}(Q_o)|\tilde{\mathbf{x}}|^2 \end{aligned}$$
To ensure the right-hand quadratic form is strictly negative definite (negative discriminant), choose:
$$\gamma > \frac{|P_c BK|2^2}{\lambda{\min}(Q_c)\lambda_{\min}(Q_o)}$$
In other words, the math proves that designing the observer convergence rate ($\lambda_{\min}(Q_o)$) sufficiently faster than the controller response completely dominates the estimation error cross-term.
• [Failure Conditions (Domain of Validity) and Prescription]: Setting observer gain $L$ too high differentiates and amplifies position sensor noise, causing violent actuator chatter (peaking phenomenon / noise amplification). In noise-heavy edge robotics or low-cost microcontrollers, rather than aggressively estimating unmeasured states with high gains, bounding the system inside a safe invariant set (Input-to-State Stability, ISS) via physical output clipping and passive mechanical damping is far more reliable.

2. Unknown Physical Parameters (Inverse Design of Adaptation Laws)

When an unknown constant parameter $\theta$ (such as grasped payload weight or floor friction) enters the dynamics (e.g., $\dot{x} = -x + \theta \phi(x) + u$), compensating with an estimate $\hat{\theta}$ via $u = -\hat{\theta}\phi(x)$ leaves a parameter estimation error $\tilde{\theta} = \theta - \hat{\theta}$, yielding $\dot{x} = -x + \tilde{\theta}\phi(x)$.
• [Theoretical Derivation]: Monitor both state $x$ and parameter error $\tilde{\theta}$ with (where $\gamma > 0$ is the adaptation gain):
$$V(x, \tilde{\theta}) = \frac{1}{2}x^2 + \frac{1}{2\gamma}\tilde{\theta}^2$$
Since the true parameter $\theta$ is constant, $\dot{\tilde{\theta}} = -\dot{\hat{\theta}}$. Differentiating $V$ gives:
$$\begin{aligned} \dot{V} &= x\dot{x} + \frac{1}{\gamma}\tilde{\theta}\dot{\tilde{\theta}} \ &= x\left(-x + \tilde{\theta}\phi(x)\right) - \frac{1}{\gamma}\tilde{\theta}\dot{\hat{\theta}} \ &= -x^2 + \tilde{\theta}\left(x\phi(x) - \frac{1}{\gamma}\dot{\hat{\theta}}\right) \end{aligned}$$
Because the unknown $\tilde{\theta}$ in the second term prevents us from guaranteeing $\dot{V} \le 0$, we reverse-engineer the parameter update law (adaptation law) $\dot{\hat{\theta}}$ to cancel the bracketed term identically to zero:
$$\dot{\hat{\theta}} = \gamma x \phi(x)$$
Substituting this yields $\dot{V} = -x^2 \le 0$, keeping both $x$ and $\tilde{\theta}$ bounded. Furthermore, if $\phi(x)$ is bounded on bounded sets, $\dot{x}$ and $\ddot{V} = -2x\dot{x}$ are also bounded (uniform continuity of $\dot{V}$), so Barbalat's Lemma guarantees $x(t) \to 0$ as $t \to \infty$ without ever knowing the true $\theta$ (note: unless the reference signal satisfies the Persistently Exciting [PE] condition, $\hat{\theta}$ is guaranteed to remain bounded rather than necessarily converging to the true $\theta$).
• [Failure Conditions (Domain of Validity) and Prescription]: Under real-world disturbances or sensor offsets, pure $\dot{\hat{\theta}} = \gamma x \phi(x)$ causes $\hat{\theta}$ to drift unboundedly in one direction (parameter drift). In practice, always combine $\sigma$-modification ($\dot{\hat{\theta}} = \gamma x \phi(x) - \sigma\hat{\theta}$ with $\sigma > 0$, trading exact origin convergence for Uniform Ultimate Boundedness [UUB]) and a projection algorithm that clamps $\hat{\theta}$ within known physical bounds.

A.5 Checkpoint 5: Stabilization and Simplification via Coordinate Transformations

Even when finding a control law with $\dot{V} < 0$ is difficult in the original state variables $\mathbf{x}$, re-parameterizing the problem into a new coordinate frame $\mathbf{z} = T(\mathbf{x})$ tailored to the control objective can dramatically simplify both stabilization and the construction of $V(\mathbf{z})$.

1. Translation to Error Coordinates and Trajectory Tracking Surfaces

• [Theoretical Derivation]: When tracking a time-varying reference trajectory $x_d(t)$, setting $V(x) = \frac{1}{2}\Vert{}x - x_d(t)\Vert{}^2$ in the original coordinates injects reference velocity terms $\dot{x}_d(t)$ into $\dot{V}$, breaking monotonic decrease. Instead, redefine the tracking error $e = x - x_d(t)$ as the state so the reference trajectory sits at a fixed origin $e = 0$. Further, bundle position error $e_1$ and velocity error $e_2$ into a sliding variable (composite error coordinate):
$$s = \lambda e_1 + e_2 \quad (\lambda > 0)$$
This compresses a 2D problem into a 1D energy function $V(s) = \frac{1}{2}s^2$; once $s \to 0$ is achieved, the state slides exponentially to the origin along the manifold $\dot{e}_1 = -\lambda e_1$ (the foundation of sliding mode control and backstepping).
• [Failure Conditions and Prescription]: Forcing $s = 0$ with a discontinuous sign function $\operatorname{sgn}(s)$ causes high-frequency switching across $s = 0$ at every sampling period $T$ (chattering), damaging actuators. In practice, introduce a boundary layer $\Phi > 0$ and replace $\operatorname{sgn}(s)$ with a continuous saturation function $\operatorname{sat}(s/\Phi)$ or $\tanh(s/\Phi)$ to guarantee smooth convergence within a bounded neighborhood.

2. Rotation into the Mobile Robot's "Body-Fixed Frame (Relative Coordinates)"

For drones, autonomous vehicles, and mobile robots, constructing a Lyapunov function in ground-fixed world coordinates $(X, Y, \theta)$ clutters $\dot{V}$ with $\sin\theta$ and $\cos\theta$ nonlinearities, making stabilizing gain selection difficult.
• [Theoretical Derivation]: Rotate the error vector into the local body-fixed coordinate frame attached to the vehicle using $R(\theta)^T$:
$$\begin{pmatrix} e_x \ e_y \ e_\theta \end{pmatrix} = \begin{pmatrix} \cos\theta & \sin\theta & 0 \ -\sin\theta & \cos\theta & 0 \ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} X_d - X \ Y_d - Y \ \theta_d - \theta \end{pmatrix}$$
Differentiating in this frame gives $\dot{e}x = \omega e_y - v + v_d\cos e\theta$, $\dot{e}y = -\omega e_x + v_d\sin e\theta$, and $\dot{e}_\theta = \omega_d - \omega$. Defining a Lyapunov function with $k_y > 0$ that represents heading error trigonometrically:
$$V = \frac{1}{2}(e_x^2 + e_y^2) + \frac{1}{k_y}(1 - \cos e_\theta)$$
causes the $\pm\omega e_x e_y$ cross terms to cancel cleanly upon differentiation:
$$\dot{V} = e_x(v_d\cos e_\theta - v) + \frac{\sin e_\theta}{k_y}\left(k_y v_d e_y + \omega_d - \omega\right)$$
Selecting forward speed $v$ and angular velocity $\omega$ with gains $k_x, k_y, k_\theta > 0$ as
$$v = v_d\cos e_\theta + k_x e_x, \qquad \omega = \omega_d + v_d\left(k_y e_y + k_\theta\sin e_\theta\right)$$
(Kanayama's tracking law) yields $\dot{V} = -k_x e_x^2 - \frac{k_\theta v_d}{k_y}\sin^2 e_\theta \le 0$, proving stability during forward motion ($v_d > 0$) with remarkable simplicity.
• [Failure Conditions and Prescription]:
	1. Loss of Controllability at Stop / In-Place Turn ($v_d = 0$): The $\sin^2 e_\theta$ term vanishes from $\dot{V}$, and due to the nonholonomic constraint of wheeled robots (inability to slide sideways), lateral error $e_y$ ceases to converge.
	2. Sign Inversion During Reverse Driving ($v_d < 0$): The second term in $\dot{V}$ flips sign to positive, causing heading error to diverge.
	3. Prescription: Restrict Kanayama's law to forward motion ($v_d > 0$), switching to a dedicated point-turn controller at low/zero speeds (and inverting coordinate signs for reverse motion), while clipping $(v, \omega)$ to physical actuator limits.

3. Diffeomorphism (Feedback Linearization Coordinates) to Cancel Nonlinearities

When strong nonlinearities (centrifugal, Coriolis, or nonlinear spring forces) prevent finding a cross-term $V(\mathbf{x})$ directly:
• [Theoretical Derivation]: For a system like $\dot{x}_1 = x_2 + x_1^2,; \dot{x}_2 = u$, the $x_1^2$ term defeats a naive quadratic $V(\mathbf{x})$. Transforming into curved coordinates (a diffeomorphism)
$$z_1 = x_1, \qquad z_2 = x_2 + x_1^2$$
rewrites the dynamics as $\dot{z}_1 = z_2,; \dot{z}_2 = u + 2x_1(x_2 + x_1^2)$. Choosing input $u = v - 2x_1(x_2 + x_1^2)$ cancels the nonlinearity into a pure linear system ($\dot{z}_1 = z_2,; \dot{z}_2 = v$), allowing direct application of the standard quadratic $V(\mathbf{z}) = \mathbf{z}^T P \mathbf{z}$ from Checkpoint 2.
• [Failure Conditions and Prescription]:
	1. Singularities: Always verify that the transformation $\mathbf{z} = T(\mathbf{x})$ has no singular points (zero Jacobian determinant, such as gimbal lock or kinematic singularities) inside the operating workspace.
	2. Cancellation Breakdown Under Actuator Saturation: The cancellation term $2x_1(x_2 + x_1^2)$ grows rapidly for large states; the instant input $u$ saturates at $u_{\max}$, exact cancellation fails and the raw unstable nonlinearity is exposed. Verify offline that peak cancellation torque stays well within actuator limits.
Because techniques relying on exact model cancellation or numerical differentiation are fragile whenever modeling errors or saturation occur, the main chapters of this book avoid over-reliance on them—favoring instead Tanden-origin coordinate resets, algebraic geometry, and deterministic masking to eliminate failure modes at the root.

A.6 Final Practical Design Checklist


Checkpoint	Practical Verification Question	Hardware Trouble If Violated
1. Discretization Limit	Instead of continuous $\dot{V} < 0$, does the design satisfy $\Delta V_k < 0$ for sampling period $T$ (discrete Lyapunov equation $A_d^T P A_d - P < 0$)?	Oscillatory divergence when gains are raised or CPU load increases.
2. Physical Constraints	For variables without direct damping (e.g., position), is convergence proven via LaSalle's principle or a cross-term $V(\mathbf{x})$?	Persistent steady-state offset or unguaranteed convergence time.
3. Blind Spots & Illusions	Are all state variables (integrators, internal states) included in $V(\mathbf{x})$? Are time-decaying weights $e^{-t}$ avoided?	Output converges while internal current or integrators saturate and diverge (internal instability).
4. Unmeasured / Unknowns	When using estimates ($\hat{\mathbf{x}}, \hat{\theta}$), are estimation errors ($\tilde{\mathbf{x}}, \tilde{\theta}$) included in an augmented $V$ (or bounded via clipping for ISS)?	Phase-lag oscillation from observer delay or runaway parameter drift.
5. Coordinate Frame	Have you chosen coordinates (error frame, body frame, feedback-linearized frame) that simplify $V$ without singularities, $v_d \le 0$, or saturation?	Uncanceled nonlinearities or time-varying terms remain in $\dot{V}$, blocking gain selection.

A.6 Final Practical Design Checklistスプレッドシートにエクスポート

[Reference] Lyapunov Stability Analysis and Boundedness Guarantee in Tanden Spherical Coordinates $(R, \Theta, \Phi)$

Adopting the Tanden-origin spherical coordinates $(R, \Theta, \Phi)$ introduced in Chapter 3 eliminates iterative inverse kinematics (IK) while allowing global system stability to be guaranteed via a remarkably simple Lyapunov function.

1. Definition of Lyapunov Function $V$ in Tanden Spherical Coordinates

Given current Tanden spherical coordinates $(R, \Theta, \Phi)$ and target coordinates $(R_{\text{target}}, \Theta_{\text{target}}, \Phi_{\text{target}})$, define the total system energy candidate $V$ (with positive weights $w_R, w_\Theta, w_\Phi > 0$):
$$V(R, \Theta, \Phi) = \frac{1}{2}w_R(R - R_{\text{target}})^2 + w_\Theta\left(1 - \cos(\Theta - \Theta_{\text{target}})\right) + \frac{1}{2}w_\Phi(\Phi - \Phi_{\text{target}})^2$$
• Positive Definiteness: $V = 0$ if and only if the posture matches the target exactly, and $V > 0$ everywhere else.
• Avoiding $\pm 180^\circ$ Discontinuity (Chattering) and Caveats: Azimuth $\Theta = \operatorname{atan2}(e_y, e_x)$ jumps discontinuously across $\pm 180^\circ$ directly behind the body. Defining the second term as $1 - \cos(\Theta - \Theta_{\text{target}})$ rather than $(\Theta - \Theta_{\text{target}})^2$ produces a smooth, periodic energy gradient around the entire circle, mathematically preventing chattering across the wrap boundary. Note that the gradient $w_\Theta\sin(\Theta - \Theta_{\text{target}})$ also vanishes at the exact antipode ($\pm\pi$), creating an unstable equilibrium (saddle / local maximum). While sensor noise naturally nudges real hardware left or right out of this point, purely noise-free simulations can stall there—so adding a small tie-breaking turn direction rule near $\pm\pi$ (deadlock avoidance) ensures complete safety.

2. Stability and Convergence in Discrete Time (Edge Deployment)

At each sampling tick $T$ on an edge device (microcontroller), parameters are updated so that per-step energy decreases ($\Delta V_k = V_{k+1} - V_k < 0$).
• Eliminating Singularities: While $R = 0$ is a coordinate singularity (undefined angles), imposing an inner-zone lower bound $R \in [R_{\min}, R_{\max}]$ (e.g., $R_{\min} = 0.30,\text{m}$) blocks any entry into the singularity.
• Preventing Discretization Divergence (Combining Kinematic Clipping with Local Gain Limits): In discrete time, excessive repulsive forces or gains can overshoot the target in a single step ($aT \ge 2$ trap). Placing a maximum step cap (np.clip) on $\Delta \mathbf{e}$ physically blocks large overshoots. However, np.clip alone cannot eliminate small-amplitude chattering near the target once the step size drops below the clip threshold if $aT \ge 2$. Therefore, always pair clipping with local gains kept strictly within $0 < aT < 2$ (and a small target deadband where appropriate).

3. Augmented Lyapunov Function and ISS During Human Physical Contact

During physical human-robot contact (such as hugging or physical assistance), when the contact mask $M_{\text{contact}}(c_t) \in [0, 1]$ activates according to contact pressure $c_t$, the entire system is evaluated using an augmented Lyapunov function $V_{\text{hug}}$ incorporating the error from the ideal contact pressure $c_{\text{ideal}}$ (in the two-layer masking model of Part 2, Chapter 7, where $m_{\text{soft}}$ is $1$ in free space and $0$ in full contact, this corresponds to $M_{\text{contact}} = 1 - m_{\text{soft}}$):
$$V_{\text{hug}}(R, \Theta, \Phi, c) = V(R, \Theta, \Phi) + \frac{1}{2}w_c M_{\text{contact}}(c_t)(c_t - c_{\text{ideal}})^2$$
Whenever contact pressure $c_t$ exceeds $c_{\text{ideal}}$, a yielding correction ($-k_{\text{soft}}(c_t - c_{\text{ideal}})$) pushes back the target radius $R_{\text{target}}$, rapidly dissipating compressive energy and achieving stable compliance that adapts naturally to a person's breathing and physique.
In real environments subject to bounded disturbances $\mathbf{d}t$ such as gravity and ground reaction forces (GRF), rather than strict asymptotic convergence to a single point, hardware safety is guaranteed via Input-to-State Stability (ISS): *as long as external disturbances remain bounded, the robot's posture and energy $V$ remain strictly confined within a safe invariant set $\Omega{\text{safe}}$.*

---
title: "Part 2: Compromising with Reality"
free: false
---

(Intermediate: $\mathbf{e}$ = Dimensionless Composite State, Error, and Penalty)
Here we climb one rung up the "Ladder of Abstraction." In Part 1, we treated $\mathbf{e}$ as physical quantities such as distance and angle ($[\text{m}], [\text{rad}]$). In real machines, however, elements with completely different physical units arise simultaneously: "distance to goal (meters)," "proximity risk to an obstacle (dimensionless)," "contact torque (Newton-meters)," and "motor temperature (degrees Celsius)."

In Part 2, we elevate $\mathbf{e}$ into a **dimensionless composite state, error, and penalty vector** by normalizing each physical quantity against a characteristic scale (such as safety radius $d_0$ or allowable upper limits). Aligning all units allows us to add attractive forces toward the goal and penalties from obstacles inside the same vector space, enabling rigorous stability and safety analysis.

---

# Chapter 4: Dual-Tabu Potential Fields and $L_2$ Norm Limiting

In this chapter, we carry over the ***Tanden* origin (egocentric coordinates)** and **right-handed coordinate convention ($+x$: forward, $+y$: left, $+z$: vertically upward, azimuth $\Theta = \operatorname{atan2}(y, x)$)** adopted in Part 1 (Chapters 2 and 3), and operate in a dimensionless workspace obtained by dividing relative coordinates and distances by a characteristic length scale $L_{\text{scale}}$ (e.g., $L_{\text{scale}} = 1.0\,\text{m}$). Anchoring at the *Tanden* origin prevents loss of significance in global coordinates, while dimensionless scaling unifies position errors and obstacle proximity penalties into vectors in the same space.

Note that while Section 4.1 uses potential field gradients and second derivatives for *offline analysis* to diagnose why local minima emerge, the runtime control loop performs zero matrix inversions and zero Hessian calculations—generating trajectories purely through algebraic vector addition and $L_2$ clipping (Sections 4.2–4.4).

## 4.1 Formulation of Artificial Potential Fields and the Inevitability of "Local Minima (Dead Ends)"

In the dimensionless egocentric space, let $\mathbf{p} \in \mathbb{R}^2$ (or $\mathbb{R}^3$; under *Tanden*-origin operation, $\mathbf{p} = \mathbf{0}$ while goal and obstacle coordinates are updated relatively) be the robot's current position, $\mathbf{p}_g$ be the goal position, and $\mathbf{p}_o$ be an obstacle position. Define the goal error vector as $\mathbf{e}_g = \mathbf{p} - \mathbf{p}_g$, and for $\mathbf{p} \neq \mathbf{p}_g$, define the unit vector pointing toward the goal as $\hat{\mathbf{u}}_g = \frac{\mathbf{p}_g - \mathbf{p}}{\|\mathbf{p}_g - \mathbf{p}\|_2}$ (pay close attention to sign direction; in implementation, add a small $\epsilon$ to the denominator).

We define a virtual energy landscape (potential field $U(\mathbf{p})$) across space and generate paths by moving along the "negative gradient of the potential (steepest descent direction)," just like a ball rolling down a hill.

### 4.1.1 Derivation of Attractive and Repulsive Potentials and Gradient Vectors

**1. Attractive Potential $U_{\text{att}}(\mathbf{p})$**

Define a bowl-shaped quadratic potential centered at the goal position $\mathbf{p}_g$ (where $k_a > 0$ is the attractive gain):

$$U_{\text{att}}(\mathbf{p}) = \frac{1}{2}k_a\|\mathbf{p} - \mathbf{p}_g\|_2^2 = \frac{1}{2}k_a\|\mathbf{e}_g\|_2^2 = \frac{1}{2}k_a\sum_{j=1}^n (p_j - p_{g,j})^2$$

Differentiating partially with respect to each component $p_i$ yields $\frac{\partial U_{\text{att}}}{\partial p_i} = k_a(p_i - p_{g,i})$, so the gradient vector $\nabla U_{\text{att}} = \left(\frac{\partial U_{\text{att}}}{\partial p_1}, \dots, \frac{\partial U_{\text{att}}}{\partial p_n}\right)^T$ produces a linear spring-like vector field:

$$\nabla U_{\text{att}}(\mathbf{p}) = k_a(\mathbf{p} - \mathbf{p}_g) = k_a\mathbf{e}_g$$

Thus, the attractive force vector $\mathbf{F}_{\text{att}}$ pulling the robot toward the goal is obtained as the negative gradient:

$$\mathbf{F}_{\text{att}}(\mathbf{p}) = -\nabla U_{\text{att}}(\mathbf{p}) = -k_a\mathbf{e}_g = k_a(\mathbf{p}_g - \mathbf{p})$$

**2. Repulsive Potential $U_{\text{rep}}(\mathbf{p})$**

Let $d(\mathbf{p}) = \|\mathbf{p} - \mathbf{p}_o\|_2$ be the dimensionless distance from an obstacle, and define a steep barrier that activates only inside an influence radius $d_0 > 0$ (specifically $0 < d(\mathbf{p}) \le d_0$, excluding the singularity at $d(\mathbf{p}) = 0$, with repulsive gain $k_r > 0$):

$$U_{\text{rep}}(\mathbf{p}) = \begin{cases} \dfrac{1}{2}k_r\left(\dfrac{1}{d(\mathbf{p})} - \dfrac{1}{d_0}\right)^2 & (0 < d(\mathbf{p}) \le d_0) \\ 0 & (d(\mathbf{p}) > d_0) \end{cases}$$

In the region $0 < d(\mathbf{p}) < d_0$, apply the chain rule to compute the gradient $\nabla U_{\text{rep}}(\mathbf{p})$. First, differentiating distance $d(\mathbf{p}) = \sqrt{\sum_{j=1}^n (p_j - p_{o,j})^2}$ with respect to $p_i$ gives $\frac{\partial d}{\partial p_i} = \frac{2(p_i - p_{o,i})}{2d(\mathbf{p})} = \frac{p_i - p_{o,i}}{d(\mathbf{p})}$, meaning the gradient of distance equals the outward unit normal vector $\mathbf{n}_o$ pointing away from the obstacle:

$$\nabla d(\mathbf{p}) = \frac{\mathbf{p} - \mathbf{p}_o}{\|\mathbf{p} - \mathbf{p}_o\|_2} = \mathbf{n}_o$$

Using this to differentiate $U_{\text{rep}}(\mathbf{p})$:

$$\begin{aligned} \nabla U_{\text{rep}}(\mathbf{p}) &= k_r\left(\frac{1}{d(\mathbf{p})} - \frac{1}{d_0}\right) \cdot \left(-\frac{1}{d(\mathbf{p})^2}\right)\nabla d(\mathbf{p}) \\ &= -k_r\left(\frac{1}{d(\mathbf{p})} - \frac{1}{d_0}\right)\frac{1}{d(\mathbf{p})^2}\mathbf{n}_o \end{aligned}$$

Hence, the repulsive force vector $\mathbf{F}_{\text{rep}}(\mathbf{p}) = -\nabla U_{\text{rep}}(\mathbf{p})$ pushing away from the obstacle is (at the boundary $d(\mathbf{p}) = d_0$, both left and right limits equal $0$, making both value and gradient continuous):

$$\mathbf{F}_{\text{rep}}(\mathbf{p}) = k_r\left(\frac{1}{d(\mathbf{p})} - \frac{1}{d_0}\right)\frac{1}{d(\mathbf{p})^2}\frac{\mathbf{p} - \mathbf{p}_o}{d(\mathbf{p})}$$

### 4.1.2 Proof of Failure Conditions: Why Local Minima (Stagnation Points) Inevitably Emerge

The net propulsion force $\mathbf{F}_{\text{total}}(\mathbf{p})$ under the composite potential $U(\mathbf{p}) = U_{\text{att}}(\mathbf{p}) + \sum_i U_{\text{rep}, i}(\mathbf{p})$ is the vector sum of attractive and repulsive forces:

$$\mathbf{F}_{\text{total}}(\mathbf{p}) = \mathbf{F}_{\text{att}}(\mathbf{p}) + \sum_i \mathbf{F}_{\text{rep}, i}(\mathbf{p})$$

* **[Theory]**: Moving along $\Delta \mathbf{p} \propto \mathbf{F}_{\text{total}}(\mathbf{p})$ at every step automatically avoids obstacles and reaches the global potential minimum at the goal $\mathbf{p}_g$.
* **[Proof of Failure Conditions (Domain of Validity)]**:

**1. Collinear Equilibrium (Saddle Point) and Uniqueness**

Suppose a single obstacle $\mathbf{p}_o$ lies directly on the line segment connecting the current position $\mathbf{p}$ and the goal $\mathbf{p}_g$, with the distance between goal and obstacle $D_{og} = \|\mathbf{p}_g - \mathbf{p}_o\|_2$ exceeding the influence radius ($D_{og} > d_0$). Then the unit vector toward the goal $\hat{\mathbf{u}}_g = \frac{\mathbf{p}_g - \mathbf{p}}{\|\mathbf{p}_g - \mathbf{p}\|_2}$ and the unit vector away from the obstacle $\mathbf{n}_o = \frac{\mathbf{p} - \mathbf{p}_o}{\|\mathbf{p} - \mathbf{p}_o\|_2}$ point in exact opposite directions ($\mathbf{n}_o = -\hat{\mathbf{u}}_g$).

Any point on this line segment can be parameterized by distance $d = \|\mathbf{p} - \mathbf{p}_o\|_2 \in (0, d_0]$ as $\mathbf{p} = \mathbf{p}_o - d\hat{\mathbf{u}}_g$, making the distance to the goal $\|\mathbf{p}_g - \mathbf{p}\|_2 = D_{og} + d$. Define the difference $g(d)$ between repulsive and attractive force magnitudes:

$$g(d) = \|\mathbf{F}_{\text{rep}}(d)\|_2 - \|\mathbf{F}_{\text{att}}(d)\|_2 = k_r\left(\frac{1}{d^3} - \frac{1}{d_0 d^2}\right) - k_a(D_{og} + d)$$

At the endpoints, $\lim_{d \to 0^+} g(d) = +\infty$ and $g(d_0) = -k_a(D_{og} + d_0) < 0$. Differentiating $g(d)$ with respect to $d$ gives:

$$g'(d) = k_r\left(-\frac{3}{d^4} + \frac{2}{d_0 d^3}\right) - k_a = \frac{k_r}{d^4}\left(-3 + \frac{2d}{d_0}\right) - k_a$$

For $0 < d \le d_0$, we have $-3 + \frac{2d}{d_0} \le -1 < 0$ and $-k_a < 0$, so $g'(d) < 0$ (strictly monotonically decreasing) everywhere on $(0, d_0]$. By the Intermediate Value Theorem and strict monotonicity, there exists a **unique** distance $d^* \in (0, d_0)$ such that $g(d^*) = 0$, i.e.,

$$\|\mathbf{F}_{\text{rep}}(d^*)\|_2 = \|\mathbf{F}_{\text{att}}(d^*)\|_2$$

At this point $\mathbf{p}^*$,

$$\mathbf{F}_{\text{total}}(\mathbf{p}^*) = \mathbf{F}_{\text{att}}(\mathbf{p}^*) + \mathbf{F}_{\text{rep}}(\mathbf{p}^*) = \|\mathbf{F}_{\text{att}}\|_2\hat{\mathbf{u}}_g - \|\mathbf{F}_{\text{rep}}\|_2\hat{\mathbf{u}}_g = \mathbf{0}$$

so velocity drops strictly to zero and the robot stalls permanently. Note that while the second derivative along the line of approach ($d$-direction) is $-g'(d^*) > 0$ (local minimum), the second derivative along the orthogonal lateral direction ($y$-direction) is:

$$\left.\frac{\partial^2 U}{\partial y^2}\right|_{\mathbf{p}^*} = k_a - \frac{\|\mathbf{F}_{\text{rep}}(d^*)\|_2}{d^*} = k_a - \frac{k_a(D_{og} + d^*)}{d^*} = -k_a\frac{D_{og}}{d^*} < 0$$

(local maximum). Therefore, this stagnation point directly in front of a single obstacle is a **Saddle Point**.

**2. Trapping Inside U-Shaped Obstacles (Concave Geometry)**

When multiple obstacles form a U-shape whose opening faces away from the goal, a true **Local Minimum** forms inside the pocket where $\nabla U(\mathbf{p}) = \mathbf{0}$ and the Hessian matrix $H = \nabla^2 U(\mathbf{p})$ is strictly positive definite (all eigenvalues positive). Because gradient descent can only move downhill, once the robot falls into the bottom of this bowl, it can never climb out on its own.

コードは注意してご使用ください。
3. Goals Non-Reachable with Obstacles Nearby (GNRON)
If the goal $\mathbf{p}_g$ itself lies inside an obstacle's influence radius ($0 < |\mathbf{p}_g - \mathbf{p}_o|2 < d_0$), then at the goal $\mathbf{F}{\text{att}}(\mathbf{p}g) = \mathbf{0}$ while $\mathbf{F}{\text{rep}}(\mathbf{p}g) \neq \mathbf{0}$. Consequently, $\mathbf{F}{\text{total}}(\mathbf{p}_g) \neq \mathbf{0}$, and attractive and repulsive forces balance out short of the goal, preventing arrival forever.
4. The "Sign-Inversion Bug" in Implementation (When Repulsion Turns Into Attraction)
If code defines attraction as a force $\mathbf{F}{\text{att}} = k_a(\mathbf{p}g - \mathbf{p})$ and adds it directly, but confuses $-\nabla U{\text{rep}}$ with $\nabla U{\text{rep}}$ for repulsion—writing total_force = f_att - f_rep (or subtracting the outward vector $\mathbf{p} - \mathbf{p}_o$)—the robot actively sucks itself into obstacles and fatal taboos and crashes (in fact, this exact sign confusion occurred in the author's own early prototype code). Enforce a strict rule: express all attractive and repulsive terms uniformly as forces ($-\nabla U$) and add them together.
• [Prescription]: For single-obstacle saddle points, introduce lateral slip forces (Section 4.2); for concave U-shaped traps, introduce Dual-Tabu Potential Fields and dynamic bias (Section 4.3). For GNRON, either design $d_0$ smaller than the clearance around the goal or multiply the repulsive potential by $\Vert{}\mathbf{p} - \mathbf{p}_g\Vert{}_2^2$ (modified potential field method) so repulsion vanishes at the goal.

4.2 Prescription 1: Lateral Slip Force (Vortex Vector Field) and Shortest Turn-Direction Rule

The reason $\mathbf{F}{\text{att}}$ and $\mathbf{F}{\text{rep}}$ collide head-on and cancel to zero along a straight line is that all forces are generated solely as gradients of scalar potential functions (conservative vector fields: $\nabla \times \mathbf{F} = \mathbf{0}$). To break this symmetry, we introduce a non-conservative rotational (vortex) component orthogonal to the repulsive vector $\mathbf{F}{\text{rep}}$: the lateral slip force $\mathbf{F}{\text{slip}}$.

4.2.1 Derivation of Lateral Slip Force and Proof of Orthogonality

In the right-handed 2D plane ($+x$: forward, $+y$: left), let $\mathbf{n}o = (n{ox}, n_{oy})^T$ be the unit normal vector pointing away from the obstacle. Define the unit tangent vector $\mathbf{t}_o$ rotated by $90^\circ$ (where $s \in {+1, -1}$ is the turn sign):
$$\mathbf{t}o = s\begin{pmatrix} 0 & -1 \ 1 & 0 \end{pmatrix}\begin{pmatrix} n{ox} \ n_{oy} \end{pmatrix} = s\begin{pmatrix} -n_{oy} \ n_{ox} \end{pmatrix}$$
Taking the dot product gives $\mathbf{n}o \cdot \mathbf{t}o = s(-n{ox}n{oy} + n_{oy}n_{ox}) = 0$, proving strict orthogonality at all times. Define the lateral slip force $\mathbf{F}{\text{slip}}$ (with slip coefficient $\alpha{\text{slip}} > 0$) as:
$$\mathbf{F}{\text{slip}}(\mathbf{p}) = \alpha{\text{slip}}|\mathbf{F}_{\text{rep}}(\mathbf{p})|_2,\mathbf{t}_o$$
To incorporate body dimensions and motion state, this can be extended to a dynamic slip coefficient $\alpha_{\text{slip}} = \alpha_0 W_{\text{sh}} \hat{v} \hat{L} \kappa_{\text{label}}$, scaling by shoulder width $W_{\text{sh}}$, normalized speed $\hat{v} = \operatorname{clip}(v / v_{\text{ref}}, 0.5, 1.5)$, normalized stride length $\hat{L} = L_{\text{stride}} / L_{\text{ref}}$ (dynamically calibrated in Section 5.4), and object class factor $\kappa_{\text{label}}$ (e.g., $1.3$ for humans, $1.0$ for static objects).

4.2.2 Determining Shortest Detour Direction via Cross-Product Sign (2D) and 3D Extension

1. Determining Shortest Turn Sign $s \in {+1, -1}$ in 2D
Compute the 2D cross product ($z$-component) of the outward obstacle normal $\mathbf{n}o = (n{ox}, n_{oy})^T$ and the unit vector toward the goal $\hat{\mathbf{u}}g = (u{gx}, u_{gy})^T$:
$$c_z = \mathbf{n}o \times \hat{\mathbf{u}}g = n{ox}u{gy} - n_{oy}u_{gx}$$
Then $\mathbf{t}o \cdot \hat{\mathbf{u}}g = s(-n{oy}u{gx} + n_{ox}u_{gy}) = s,c_z$. Thus, when the obstacle lies to the left of the goal direction ($c_z > 0$), choose counterclockwise ($s = +1$: passing to the right of the obstacle from the robot's heading); when to the right ($c_z < 0$), choose clockwise ($s = -1$: passing to the left); and on exact head-on alignment ($c_z = 0$), default to $s = +1$:
$$s = \begin{cases} +1 & (c_z \ge 0) \ -1 & (c_z < 0) \end{cases}$$
This guarantees $\mathbf{t}_o \cdot \hat{\mathbf{u}}_g = |c_z| \ge 0$, uniquely selecting the shortest detour direction.
2. Deriving the Slip Tangent Vector in 3D Space (Gram–Schmidt Orthogonalization)
In 3D space ($\mathbf{n}_o, \hat{\mathbf{u}}_g \in \mathbb{R}^3$), subtracting the obstacle-normal component from $\hat{\mathbf{u}}_g$ strictly yields a tangent vector orthogonal to $\mathbf{n}o$ that points toward the goal side (provided $|\mathbf{u}\perp|_2 \ge \epsilon$):
$$\mathbf{u}_\perp = \hat{\mathbf{u}}_g - (\hat{\mathbf{u}}_g \cdot \mathbf{n}_o)\mathbf{n}o, \qquad \mathbf{t}o = \frac{\mathbf{u}\perp}{|\mathbf{u}\perp|_2}$$
Here $\mathbf{u}_\perp \cdot \mathbf{n}o = 0$ and $\mathbf{u}\perp \cdot \hat{\mathbf{u}}_g = 1 - (\hat{\mathbf{u}}_g \cdot \mathbf{n}o)^2 = |\mathbf{u}\perp|_2^2 \ge 0$, ensuring $\mathbf{t}_o \cdot \hat{\mathbf{u}}g = |\mathbf{u}\perp|_2 \ge 0$.

4.2.3 Proof of Stagnation Elimination and Failure Conditions of This Prescription

Inside a single obstacle's influence zone ($0 < d < d_0$), take the dot product of the total force $\mathbf{F}{\text{total}} = \mathbf{F}{\text{att}} + \mathbf{F}{\text{rep}} + \mathbf{F}{\text{slip}}$ with the tangent unit vector $\mathbf{t}o$. Since $\mathbf{F}{\text{rep}} \parallel \mathbf{n}_o \perp \mathbf{t}o$ gives $\mathbf{F}{\text{rep}} \cdot \mathbf{t}_o = 0$, and $\hat{\mathbf{u}}_g \cdot \mathbf{t}_o \ge 0$ holds in both 2D and 3D:
$$\mathbf{F}_{\text{total}}(\mathbf{p}) \cdot \mathbf{t}o = |\mathbf{F}{\text{att}}(\mathbf{p})|2(\hat{\mathbf{u}}g \cdot \mathbf{t}o) + 0 + \alpha{\text{slip}}|\mathbf{F}{\text{rep}}(\mathbf{p})|2 \ge \alpha{\text{slip}}|\mathbf{F}{\text{rep}}(\mathbf{p})|_2 > 0$$
By the Cauchy–Schwarz inequality, $|\mathbf{F}{\text{total}}(\mathbf{p})|2 \ge \mathbf{F}{\text{total}}(\mathbf{p}) \cdot \mathbf{t}o \ge \alpha{\text{slip}}|\mathbf{F}{\text{rep}}(\mathbf{p})|2 > 0$. Thus, zero-velocity stagnation points are mathematically eliminated everywhere inside a single obstacle's influence zone (*note: in GNRON cases where $\mathbf{F}{\text{att}} = \mathbf{0}$, speed remains non-zero, though the robot orbits continuously around the obstacle*).
Specifically, in the worst-case collinear configuration ($\mathbf{n}_o = -\hat{\mathbf{u}}_g$), since $\hat{\mathbf{u}}_g \perp \mathbf{t}_o$, the Pythagorean theorem gives:
$$\begin{aligned} |\mathbf{F}_{\text{total}}(\mathbf{p})|2^2 &= \left|\left(|\mathbf{F}{\text{att}}|2 - |\mathbf{F}{\text{rep}}|2\right)\hat{\mathbf{u}}g + \alpha{\text{slip}}|\mathbf{F}{\text{rep}}|_2\mathbf{t}o\right|2^2 \ &= \left(|\mathbf{F}{\text{att}}|2 - |\mathbf{F}{\text{rep}}|2\right)^2 + \alpha{\text{slip}}^2|\mathbf{F}{\text{rep}}|_2^2 \end{aligned}$$
So even at the exact balance distance $d^$, $|\mathbf{F}_{\text{total}}(\mathbf{p}^)|2 = \alpha{\text{slip}}|\mathbf{F}_{\text{rep}}(d^*)|_2 > 0$, smoothly sweeping the robot around the obstacle.
• [Failure Conditions (Domain of Validity)]:
	1. Sign-Flip Chattering Near 2D Head-On Alignment ($c_z \approx 0$): Because $s$ switches discontinuously between $+1$ and $-1$ across $c_z = 0$, sensor noise causes the avoidance direction to flip left and right on every step, stalling and oscillating in front of the obstacle.
	2. Zenith Singularity & Axis-Switch Discontinuity in 3D Head-On Alignment: In 3D head-on alignment ($|\mathbf{u}_\perp|_2 < \epsilon$), one must fall back to a cross product with an auxiliary vector $\mathbf{k} = (0,0,1)^T$, $\mathbf{t}_o = \frac{\mathbf{k} \times \mathbf{n}_o}{|\mathbf{k} \times \mathbf{n}_o|2}$. If approaching from directly above or below ($|n{oz}| > 0.9$), $\mathbf{k} \times \mathbf{n}_o \approx \mathbf{0}$ causes division by zero, requiring a branch to $\mathbf{i} = (1,0,0)^T$—which itself introduces a switching discontinuity.
	3. Limit Cycles Inside Deep U-Shaped Mazes: In concave traps where opposing walls exert alternating reverse slip forces, speed never hits zero, yet the robot oscillates endlessly in a closed loop without escaping.
• [Prescription]: Add hysteresis around $c_z = 0$ in 2D and around auxiliary axis switching in 3D, locking the chosen turn sign (or auxiliary axis) until $\vert{}c_z\vert{}$ clears a threshold or the robot exits the influence zone. For limit cycles inside deep U-shaped mazes, combine this with Dual-Tabu Potential Fields and dynamic bias (Section 4.3).

4.3 Prescription 2: Dual-Tabu Potential Fields and Dynamic Bias (Meta-Tabu Search)

To escape dead ends and limit cycles inside deep U-shaped mazes without retraining, we detect stagnation over a sliding window of the past $W$ steps $\mathbf{p}_{t-W:t}$ using two metrics: positional variance and path efficiency (net straight-line displacement divided by total path length):
$$\operatorname{Stuck}(t) = \begin{cases} 1 & \text{if } \operatorname{Var}(\mathbf{p}{t-W:t}) < \epsilon{\text{var}} ;\lor; \dfrac{|\mathbf{p}t - \mathbf{p}{t-W}|2}{\sum{k=t-W}^{t-1}|\mathbf{p}_{k+1} - \mathbf{p}_k|2 + \epsilon} < \eta{\text{stuck}} \ 0 & \text{otherwise} \end{cases}$$
The instant stagnation is detected, a Gaussian tabu repulsive potential is dynamically spawned at the window centroid $\mathbf{p}{\text{tabu}} = \frac{1}{W+1}\sum{k=t-W}^t \mathbf{p}_k$, raising and filling in the bottom of the potential basin:
$$U_{\text{tabu}}(\mathbf{p}) = A_{\text{tabu}}(t)\exp\left(-\frac{|\mathbf{p} - \mathbf{p}_{\text{tabu}}|2^2}{2\sigma{\text{tabu}}^2}\right)$$
Differentiating with respect to $\mathbf{p}$ via $\frac{\partial}{\partial p_i}\left(-\frac{|\mathbf{p} - \mathbf{p}{\text{tabu}}|2^2}{2\sigma{\text{tabu}}^2}\right) = -\frac{p_i - p{\text{tabu},i}}{\sigma_{\text{tabu}}^2}$ and taking the negative gradient yields the tabu repulsive force vector (which equals strictly $\mathbf{0}$ at the center $\mathbf{p} = \mathbf{p}_{\text{tabu}}$, avoiding $1/r^3$-style division-by-zero explosions):
$$\mathbf{F}{\text{tabu}}(\mathbf{p}) = -\nabla U{\text{tabu}}(\mathbf{p}) = +\frac{A_{\text{tabu}}(t)}{\sigma_{\text{tabu}}^2}\exp\left(-\frac{|\mathbf{p} - \mathbf{p}{\text{tabu}}|2^2}{2\sigma{\text{tabu}}^2}\right)(\mathbf{p} - \mathbf{p}{\text{tabu}})$$
• Dual-Tabu Memory Operation:
	1. Short-Term Tabu: Decays exponentially over time via $A_{\text{soft}}(t) = A_0 e^{-\lambda(t)(t - t_0)}$, allowing re-traversal after transient obstacles (such as pedestrians) pass or after human verbal corrections ("Not that way") expire (in discrete-step implementations, computed as $e^{-\lambda_{\text{step}}(k - k_0)}$ using $\lambda_{\text{step}} = \lambda\Delta t$; note that the reference repository denotes this decay rate as $\gamma$).
	2. Permanent Tabu: Fatal failure memories (such as falls or hazardous near-misses) or structural dead ends where a short-term tabu is respawned 3 or more times within the same neighborhood are promoted to permanent barriers with decay rate $\lambda = 0$.
• Dynamic Bias and Meta-Tabu Search:
Dynamically warp the potential field gains according to environment and body state to balance escape capability with safety margins:
	1. Relaxing Attractive Gain When Stuck: When $\operatorname{Stuck}(t) = 1$, reduce attractive gain $k_a$ (e.g., $k_a \to 0.2,k_{a,0}$) to prioritize escape and repulsion over pulling toward the blocked goal.
	2. Accelerating Short-Term Tabu Forgetting (Meta-Tabu Search): To prevent the robot from boxing itself in with stale short-term tabus, raise the decay rate during persistent stagnation via $\lambda(t) = \lambda_{\text{base}} + \Delta\lambda \cdot \operatorname{Stuck}(t)$ (separate the decay acceleration of older tabus from the retention grace period of newly spawned escape tabus so fresh escape tabus do not evaporate immediately).
	3. Speed-Scaled Amplification of Permanent Tabus: Because inertial braking distance grows with speed $v$, scale permanent tabu amplitude via $A_{\text{fatal}}(v) = A_{\text{fatal}, 0} \cdot \operatorname{clip}\left(\frac{v}{v_{\text{ref}}},; 1.0,; 2.0\right)$ to repel the robot from farther away at higher speeds.
	4. Human-in-the-Loop Help Request: If autonomous escape repeatedly fails, trigger an asynchronous interrupt utterance decoupled from casual dialogue ("Which way should I go?") and insert the human's directional guidance ("right," "left," or a landmark) as an immediate relative waypoint.
• Derivation of Parameter Design Inequalities:
1. Geometric Condition on Radius
$\sigma_{\text{tabu}}$ must cover the robot body radius $R_{\text{body}}$ and trajectory sway $R_{\text{traj}}$ without blocking a navigable corridor of width $W_{\text{path}}$:
$$\max(R_{\text{body}}, R_{\text{traj}}) \le \sigma_{\text{tabu}} < \frac{W_{\text{path}}}{2}$$
2. Lower-Bound Condition on Amplitude
Differentiating tabu force magnitude $f(r) = \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}^2} r \exp\left(-\frac{r^2}{2\sigma_{\text{tabu}}^2}\right)$ with respect to distance $r = |\mathbf{p} - \mathbf{p}_{\text{tabu}}|_2$:
$$\frac{df}{dr} = \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}^2}\left(1 - \frac{r^2}{\sigma_{\text{tabu}}^2}\right)\exp\left(-\frac{r^2}{2\sigma_{\text{tabu}}^2}\right) = 0 \implies r = \sigma_{\text{tabu}}$$
The force peaks at the inflection radius $r = \sigma_{\text{tabu}}$ with magnitude $|\mathbf{F}{\text{tabu}}(\sigma{\text{tabu}})|2 = \frac{A{\text{tabu}}}{\sigma_{\text{tabu}}} e^{-\frac{1}{2}} \approx 0.6065 \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}}$. For a single tabu to reliably overcome goal attraction $|\mathbf{F}_{\text{att}}|_2$ (rounding $e^{\frac{1}{2}} \approx 1.6487$ up to $1.65$):
$$0.6065\frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}} > |\mathbf{F}{\text{att}}|2 \implies A{\text{tabu}} > 1.65,\sigma{\text{tabu}}|\mathbf{F}_{\text{att}}|_2$$
• [Failure Conditions (Domain of Validity)]:
	1. False Triggers and Missed Traps Using Variance Alone: Waiting at a crosswalk or intentional stopping yields $\operatorname{Var}(\mathbf{p}_{t-W:t}) \approx 0$ (false positive), whereas wide limit-cycle oscillations inside a large U-trap can exceed the variance threshold (false negative).
	2. Unstable Equilibrium at Tabu Center ($r = 0$): Directly atop the Gaussian peak $\mathbf{p} = \mathbf{p}{\text{tabu}}$, $\mathbf{F}{\text{tabu}} = \mathbf{0}$, so in ideal noise-free math, a tabu spawned at the exact robot position provides no push direction by itself.
	3. Corridor Blockage & Memory Bloat: Setting $\sigma_{\text{tabu}} \ge \frac{W_{\text{path}}}{2}$ seals off the only valid corridor, while unbounded growth of $N_{\text{tabu}}$ inflates runtime complexity to $O(N_{\text{tabu}})$.
• [Prescription]: Gate variance stagnation checks with "task active and not intentionally stopped" AND combine them with the path efficiency ratio. Constrain $\sigma_{\text{tabu}}$ below half the narrowest passable corridor width, and enforce a strict memory cap (FIFO or garbage collection prioritizing expired short-term tabus).

4.4 $L_2$ Norm Limiting and CCD Ray-Casting for "Direction Preservation" and "Anti-Tunneling"

1. Why $L_2$ Limiting—Not Per-Axis clip ($L_\infty$)—Is Mandatory
The propulsion command vector $\mathbf{v}{\text{cmd}}$ sums an obstacle-normal repulsive component ($\mathbf{F}{\text{rep}} \parallel \mathbf{n}o$) and an orthogonal lateral avoidance component ($\mathbf{F}{\text{slip}} \parallel \mathbf{t}o$). Applying independent per-axis np.clip(-v_max, v_max) ($L\infty$ limiting) distorts the ratio between normal and tangential components and can even invert the avoidance direction.
Consider a concrete counterexample. Given $\mathbf{n}o = (-0.8, 0.6)^T$ and orthogonal tangent $\mathbf{t}o = (-0.6, -0.8)^T$, suppose repulsion $\mathbf{F}{\text{rep}} = 10\mathbf{n}o = (-8.0, 6.0)^T$ and lateral slip $\mathbf{F}{\text{slip}} = 2\mathbf{t}o = (-1.2, -1.6)^T$ sum to $\mathbf{v}{\text{cmd}} = (-9.2, 4.4)^T$ (tangential component $\mathbf{v}{\text{cmd}} \cdot \mathbf{t}o = +2.0 > 0$). Comparing under speed cap $v{\max} = 3.0$:
• Per-Axis $L_\infty$ Clip: Yields $\mathbf{v}_\infty = (-3.0, 3.0)^T$, whose speed exceeds the limit at $\sqrt{18} \approx 4.24 > 3.0$, while its tangential component becomes $(-3.0)(-0.6) + (3.0)(-0.8) = \mathbf{-0.6 < 0}$—flipping sign and pushing the robot the wrong way!
• $L_2$ Norm Projection: Scales all components uniformly by $\frac{3.0}{\sqrt{104}} \approx 0.294$, keeping total speed at exactly $3.0$ while strictly preserving the ratio and signs of both normal ($+2.94 > 0$) and tangential ($+0.59 > 0$) components:
$$\mathbf{v}{L_2} = \mathbf{v}{\text{cmd}} \cdot \min\left(1,; \frac{v_{\max}}{|\mathbf{v}_{\text{cmd}}|_2 + \epsilon}\right)$$
2. Complete Derivation of Continuous Collision Detection (CCD / Ray-Casting)
When stepping over discrete interval $\Delta t$ from $\mathbf{p}_0 = \mathbf{p}_t$ to $\mathbf{p}_0 + L\hat{\mathbf{v}}$ ($L = |\Delta\mathbf{p}|_2 > 0$, $\hat{\mathbf{v}} = \Delta\mathbf{p}/L$; if $L = 0$, return zero motion immediately), if $L$ exceeds the thickness of a thin wall or obstacle, the robot tunnels straight through to the other side. For legged robots, first apply $L_2$ limiting using the step cap max_step calibrated from stride length (Section 5.4), and then cascade CCD in series.
Setting the condition where the motion ray $\mathbf{p}(\tau) = \mathbf{p}0 + \tau\hat{\mathbf{v}}$ ($\tau \in [0, L]$) intersects the effective collision circle (center $\mathbf{c} = \mathbf{p}o$, radius $R{\text{safe}} = R{\text{body}} + R_{\text{obs}} + \epsilon_{\text{margin}}$), $|\mathbf{p}_0 + \tau\hat{\mathbf{v}} - \mathbf{c}|2^2 = R{\text{safe}}^2$, and substituting relative vector $\mathbf{m} = \mathbf{p}_0 - \mathbf{c}$ with $|\hat{\mathbf{v}}|_2 = 1$ expands into a quadratic equation:
$$|\mathbf{m} + \tau\hat{\mathbf{v}}|_2^2 = |\mathbf{m}|2^2 + 2(\mathbf{m}\cdot\hat{\mathbf{v}})\tau + \tau^2 = R{\text{safe}}^2 \implies \tau^2 + 2(\mathbf{m}\cdot\hat{\mathbf{v}})\tau + (|\mathbf{m}|2^2 - R{\text{safe}}^2) = 0$$
Letting $b = \mathbf{m}\cdot\hat{\mathbf{v}}$ and $c = |\mathbf{m}|2^2 - R{\text{safe}}^2$, the quadratic formula gives $\tau = -b \pm \sqrt{b^2 - c}$. Whenever discriminant $D/4 = b^2 - c \ge 0$ and the near-side intersection distance $\tau_{\text{hit}} = -b - \sqrt{b^2 - c}$ satisfies $0 \le \tau_{\text{hit}} < L$, clamping step distance to $\tau_{\text{safe}} = \max(0,; \tau_{\text{hit}} - \delta_{\text{stop}})$ (Ray-Casting Clipping) geometrically eliminates tunneling.
• [Failure Conditions (Domain of Validity)]:
	1. Tunneling When Already Penetrating ($c \le 0$): If sensor noise or initial placement puts the robot inside the effective collision circle ($c \le 0$), the near-side root $\tau_{\text{hit}}$ becomes negative, so checking only $0 \le \tau_{\text{hit}} < L$ fails to stop inward penetration.
	2. Gap Leakage in Point-Cloud Walls: When representing a continuous wall as discrete points, if adjacent points are spaced by $2R_{\text{safe}}$ or more, gaps open between collision circles through which rays can slip.
	3. Dynamic Obstacles: The formulation above assumes obstacle center $\mathbf{c}$ is stationary over $\Delta t$.
• [Prescription]: When $c \le 0$ and $b < 0$ (moving deeper toward the obstacle center), immediately halt with $\tau_{\text{safe}} = 0$ (while permitting outward escape when $b \ge 0$). Represent walls as line segments/capsules or space discrete points closer than $2R_{\text{safe}}$ (ideally $\le R_{\text{safe}}$), and perform ray-casting in relative velocity coordinates $\mathbf{v}{\text{rel}} = \mathbf{v}{\text{robot}} - \mathbf{v}_{\text{obs}}$ for moving obstacles.

4.5 Chapter 4 Accompanying Verification Code (U-Maze Escape, Dynamic Bias, $L_2$ vs. $L_\infty$, CCD — Pure NumPy)

```python
import numpy as np

Right-handed frame (+x: forward, +y: left)

goal = np.array([8.0, 0.0])

Max point spacing is 0.333 (< 2 * r_safe = 0.90), preventing CCD gap leakage

obstacles = [np.array([5.0, y]) for y in np.linspace(-2.0, 2.0, 15)] + 
[np.array([x, 2.0]) for x in np.linspace(2.0, 5.0, 10)] + 
[np.array([x, -2.0]) for x in np.linspace(2.0, 5.0, 10)]
def limit_l2(vec, max_norm, eps=1e-12):
norm = np.linalg.norm(vec)
if norm <= max_norm:
return vec
return vec * (max_norm / (norm + eps))
def ccd_clip_step(pos, step_vec, obs_list, r_safe=0.45):
L = np.linalg.norm(step_vec)
if L < 1e-9:
return step_vec, False
v_hat = step_vec / L
min_tau = L
hit = False
for c in obs_list:
m = pos - c
b = np.dot(m, v_hat)
c_val = np.dot(m, m) - r_safe ** 2
if c_val <= 0.0:
if b < 0.0:
return np.zeros_like(step_vec), True
continue
if b > 0.0:
continue
disc = b * b - c_val
if disc >= 0.0:
tau_hit = -b - np.sqrt(disc)
if 0.0 <= tau_hit < min_tau:
min_tau = max(0.0, tau_hit - 0.01)
hit = True
return v_hat * min_tau, hit
def run_potential_nav(use_slip=False, use_tabu=False, use_dynamic_bias=False):
pos = np.array([0.0, 0.0])
dt, k_att_base, k_rep, d0 = 0.05, 1.0, 0.8, 1.2
history = [pos.copy()]
tabu_list = []  # (coord, spawn_step, permanent_flag)
is_stuck = False
est_speed = 0.0
for step in range(600):
if np.linalg.norm(goal - pos) < 0.3:
return f"Step {step:3d}: Goal reached! (Final pos: {np.round(pos, 2)})"
u_g = (goal - pos) / (np.linalg.norm(goal - pos) + 1e-8)
# Dynamic bias: relax attractive gain when stuck to prioritize escape
k_att = (0.2 * k_att_base) if (use_dynamic_bias and is_stuck) else k_att_base
f_att = k_att * (goal - pos)
f_rep_total, f_slip_total = np.zeros(2), np.zeros(2)
for obs in obstacles:
diff = pos - obs
dist = np.linalg.norm(diff)
if 1e-4 < dist < d0:
n_o = diff / dist
mag = k_rep * (1.0 / dist - 1.0 / d0) / (dist ** 2)
f_rep_total += mag * n_o
if use_slip:
c_z = n_o[0] * u_g[1] - n_o[1] * u_g[0]
s = 1.0 if c_z >= 0 else -1.0
f_slip_total += 0.65 * mag * (s * np.array([-n_o[1], n_o[0]]))
f_tabu_total = np.zeros(2)
if use_tabu:
if len(history) > 40 and step % 20 == 0:
recent = np.array(history[-40:])
net_disp = np.linalg.norm(recent[-1] - recent[0])
path_len = np.sum(np.linalg.norm(np.diff(recent, axis=0), axis=1))
var_xy = np.var(recent, axis=0).sum()
is_stuck = (net_disp / (path_len + 1e-6) < 0.25) or (var_xy < 0.02)
if is_stuck:
center = np.mean(recent, axis=0)
perm = 1 if sum(1 for tp in tabu_list if np.linalg.norm(tp[0] - center) < 1.0) >= 2 else 0
if len(tabu_list) >= 50:
drop = next((i for i, tp in enumerate(tabu_list) if tp[2] == 0), 0)
tabu_list.pop(drop)
tabu_list.append((center, step, perm))
# Speed-scaled permanent tabu amplification (dynamic bias)
speed_ratio = np.clip(est_speed / 1.5, 1.0, 2.0) if use_dynamic_bias else 1.0
for t_pos, t_step, perm in tabu_list:
age = step - t_step
# Meta-tabu search: accelerate decay of old short-term tabus while stuck
lam_step = 0.015 if (use_dynamic_bias and is_stuck and age > 40) else 0.005
decay = 1.0 if perm == 1 else np.exp(-lam_step * age)
diff_t = pos - t_pos
sigma = 1.5
# Against max attraction inside U-maze |F_att| <= sqrt(6^2 + 2^2) ~ 6.32,
# satisfies Section 4.3 inequality A_tabu > 1.65 * 1.5 * 6.32 ~ 15.65
A_tabu = 16.0 * (speed_ratio if perm == 1 else 1.0)
f_tabu_total += (A_tabu * decay / (sigma  2)) * np.exp(-np.dot(diff_t, diff_t) / (2 * sigma  2)) * diff_t
# Always add all terms uniformly as forces (-grad U) to prevent sign-inversion attraction bugs
v_cmd = limit_l2(f_att + f_rep_total + f_slip_total + f_tabu_total, max_norm=3.0)
step_vec, _ = ccd_clip_step(pos, v_cmd * dt, obstacles)
pos = pos + step_vec
est_speed = np.linalg.norm(step_vec) / dt
history.append(pos.copy())
return f"600 steps elapsed: Stalled in dead end! (Current pos: {np.round(pos, 2)})"
print("=== 4.1-4.3 U-Maze Escape Verification ===")
print("[Conventional (Gradient Descent Only)]         :", run_potential_nav(False, False, False))
print("[Slip Force Only Added]                       :", run_potential_nav(True, False, False))
print("[Slip + Dual-Tabu + Dynamic Bias]             :", run_potential_nav(True, True, True))
print("\n=== 4.4 Why L2 Limiting Instead of L_inf (Lateral Force Inversion Counterexample) ===")
n_o = np.array([-0.8, 0.6])
t_o = np.array([-0.6, -0.8])
v_raw = 10.0 * n_o + 2.0 * t_o  # (-9.2, 4.4)
v_linf = np.clip(v_raw, -3.0, 3.0)
v_l2 = limit_l2(v_raw, 3.0)
print(f"Original tangential component : {np.dot(v_raw, t_o):+.3f} (positive detour direction)")
print(f"L_inf clip result: {np.round(v_linf, 3)} | speed={np.linalg.norm(v_linf):.2f} | tangent={np.dot(v_linf, t_o):+.3f} <-- Inverted!")
print(f"L2 projection    : {np.round(v_l2, 3)} | speed={np.linalg.norm(v_l2):.2f} | tangent={np.dot(v_l2, t_o):+.3f} <-- Direction preserved")
print("\n=== 4.4 CCD Ray-Casting (Anti-Tunneling) Verification ===")
thin_wall = [np.array([1.0, 0.0])]
p_start = np.array([0.0, 0.0])
big_step = np.array([2.0, 0.0])
clipped_step, did_hit = ccd_clip_step(p_start, big_step, thin_wall, r_safe=0.45)
print(f"[Without CCD] Arrival coord: {p_start + big_step}  <-- Tunneled straight through wall [1.0, 0.0]!")
print(f"[With CCD]    Arrival coord: {np.round(p_start + clipped_step, 3)} (hit={did_hit})  <-- Stopped safely before boundary")
p_inside = np.array([0.7, 0.0])
inward_step, in_hit = ccd_clip_step(p_inside, np.array([0.5, 0.0]), thin_wall, r_safe=0.45)
outward_step, out_hit = ccd_clip_step(p_inside, np.array([-0.5, 0.0]), thin_wall, r_safe=0.45)
print(f"[Penetrating - Inward]  Displacement: {inward_step} (halted={in_hit})")
print(f"[Penetrating - Escape]  Displacement: {outward_step} (halted={out_hit})")
```
# Chapter 5: Sensors Always Lie (Noise, Latency, Proprioceptive Feedback, and Stride Learning)

In this chapter, we derive the mathematics to strip away noise, bias, spike outliers, and communication delays spit out by raw sensors, dynamically calibrate self-motion (stride length and walking speed) from actual measurements, and refine the dimensionless state and penalty vector $\mathbf{e}_{\text{state}}$ handed over to the safety cages in Chapters 6 and 7.

## 5.1 Proof of Gyro Drift and Accelerometer Vibration, and Derivation of the Complementary Filter

### 5.1.1 Proof of Failure Conditions

**1. Integration Divergence of Gyroscopes**

Write the measured angular velocity as $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + b_0 + w(t)$, where $b_0$ is a constant bias ($[\text{rad/s}]$) and $w(t)$ is continuous-time zero-mean white Gaussian noise with power spectral density $S_w$ ($[\text{rad}^2/\text{s}]$, i.e., autocorrelation $\mathbb{E}[w(t)w(t')] = S_w\delta(t - t')$, where $\sqrt{S_w}$ is the angle random walk coefficient in $[\text{rad}/\sqrt{\text{s}}]$). Integrating from time $0$ to $t$ gives:

$$\theta_{\text{gyro}}(t) = \theta_{\text{true}}(0) + \int_0^t \omega_{\text{meas}}(\tau)\,d\tau = \theta_{\text{true}}(t) + b_0 t + \int_0^t w(\tau)\,d\tau$$

The bias error $b_0 t$ diverges linearly with time. Furthermore, the variance of the integrated noise term $W(t) = \int_0^t w(\tau)\,d\tau$ (a Wiener process) is:

$$\mathbb{E}\left[W(t)^2\right] = \int_0^t \int_0^t \mathbb{E}[w(\tau_1)w(\tau_2)]\,d\tau_1\,d\tau_2 = \int_0^t S_w\,d\tau = S_w t$$

so its standard deviation grows unboundedly as $\sqrt{S_w t}$ ($[\text{rad}]$) (*note: in discrete time with period $\Delta t$ and per-sample noise variance $\sigma_w^2$ $[\text{rad}^2/\text{s}^2]$ summed over $N = t/\Delta t$ steps, the variance is $N\sigma_w^2\Delta t^2 = \sigma_w^2\Delta t \cdot t$, giving a standard deviation of $\sigma_w\sqrt{\Delta t \cdot t}$ $[\text{rad}]$*).

**2. Vibration Contamination of Accelerometers**

An accelerometer cannot physically distinguish gravitational acceleration $\mathbf{g}$ from linear body acceleration $\mathbf{a}_{\text{body}}(t)$ or foot-strike impact/vibration acceleration $\mathbf{a}_{\text{vib}}(t)$ ($\mathbf{a}_{\text{meas}} = \mathbf{g}(\theta_{\text{true}}) + \mathbf{a}_{\text{body}} + \mathbf{a}_{\text{vib}}$). Whenever high-frequency vibration occurs, the accelerometer-derived angle estimate $\theta_{\text{acc}}(t)$ thrashes violently.

### 5.1.2 Prescription: Laplace-Domain Derivation of the Complementary Filter

* **[Theory]**: Let $\Theta(s)$ be the true angle. Pass the accelerometer-derived angle $\Theta_{\text{acc}}(s) = \Theta(s) + N_{\text{high}}(s)$ through a first-order low-pass filter $G_{\text{LPF}}(s) = \frac{1}{\tau s + 1}$ with time constant $\tau$, and pass the integrated gyro angle $\frac{\Omega_{\text{gyro}}(s)}{s} = \Theta(s) + \frac{B_{\text{low}}(s)}{s}$ through a first-order high-pass filter $G_{\text{HPF}}(s) = \frac{\tau s}{\tau s + 1}$ with the exact same time constant, then sum them:

$$\begin{aligned} \hat{\Theta}(s) &= G_{\text{LPF}}(s)\Theta_{\text{acc}}(s) + G_{\text{HPF}}(s)\frac{\Omega_{\text{gyro}}(s)}{s} \\ &= \frac{1}{\tau s + 1}\left(\Theta(s) + N_{\text{high}}(s)\right) + \frac{\tau s}{\tau s + 1}\left(\Theta(s) + \frac{B_{\text{low}}(s)}{s}\right) \\ &= \underbrace{\left(\frac{1}{\tau s + 1} + \frac{\tau s}{\tau s + 1}\right)}_{=\,1}\Theta(s) + \frac{1}{\tau s + 1}N_{\text{high}}(s) + \frac{\tau}{\tau s + 1}B_{\text{low}}(s) \end{aligned}$$

The transfer function acting on the true angle $\Theta(s)$ is identically $1$ (zero phase lag), while high-frequency noise $N_{\text{high}}(s)$ is attenuated and the gyro integration pole $\frac{1}{s}$ cancels cleanly against the $s$ in the numerator of the high-pass filter.

To convert this into discrete implementation, rearrange the equation as $\hat{\Theta}(s) = \frac{1}{\tau s + 1}\Theta_{\text{acc}}(s) + \frac{\tau}{\tau s + 1}\Omega_{\text{gyro}}(s)$, multiply both sides by $(\tau s + 1)$, and substitute the backward Euler approximation $s \approx \frac{1 - z^{-1}}{\Delta t}$:

$$\begin{aligned} (\tau s + 1)\hat{\Theta}(s) &= \Theta_{\text{acc}}(s) + \tau\Omega_{\text{gyro}}(s) \\ \left(\tau\frac{1 - z^{-1}}{\Delta t} + 1\right)\hat{\Theta}(z) &= \Theta_{\text{acc}}(z) + \tau\Omega_{\text{gyro}}(z) \\ (\tau + \Delta t)\hat{\Theta}(z) &= \tau z^{-1}\hat{\Theta}(z) + \tau\Delta t\,\Omega_{\text{gyro}}(z) + \Delta t\,\Theta_{\text{acc}}(z) \end{aligned}$$

Dividing both sides by $\tau + \Delta t$ and defining $\alpha = \frac{\tau}{\tau + \Delta t}$ (so $1 - \alpha = \frac{\Delta t}{\tau + \Delta t}$), we obtain:

$$\hat{\Theta}(z) = \alpha\left(z^{-1}\hat{\Theta}(z) + \Omega_{\text{gyro}}(z)\Delta t\right) + (1 - \alpha)\Theta_{\text{acc}}(z)$$

which reduces in the time domain to a single multiply-accumulate line:

$$\hat{\theta}_t = \alpha\left(\hat{\theta}_{t-1} + \omega_{\text{gyro}, t}\Delta t\right) + (1 - \alpha)\theta_{\text{acc}, t}$$

* **[Failure Conditions (Domain of Validity)]**:
  1. **Sustained Linear Acceleration or Turning**: During prolonged turns or continuous acceleration, linear acceleration $\mathbf{a}_{\text{body}}$ passes through $G_{\text{LPF}}(s)$ as a low-frequency component, locking the attitude estimate into a false tilt.
  2. **Residual Steady-State Bias Offset**: Applying the Final Value Theorem to a constant bias $b_0$ ($B_{\text{low}}(s) = \frac{b_0}{s}$) yields $\lim_{s\to 0} s\cdot\frac{\tau}{\tau s + 1}\frac{b_0}{s} = \tau b_0$; while it does not diverge to infinity, a constant offset of $\tau b_0$ remains.
  3. **Angle Wrap-Around Breakdown at $\pm\pi$**: Averaging raw angles linearly across $\pm 180^\circ$ causes $+179^\circ$ and $-179^\circ$ to average to $0^\circ$ (pointing completely backward) instead of $\pm 180^\circ$.
* **[Prescription]**: Whenever the accelerometer vector magnitude deviates significantly from gravity $g$ ($\vert{}\Vert{}\mathbf{a}_{\text{meas}}\Vert{}_2 - g\vert{} > \delta_a$), gate the filter by temporarily shifting $\alpha \to 1$ to trust the gyro. Subtract constant bias $b_0$ online during detected stationary intervals, and always compute angular updates using wrapped differences $\operatorname{atan2}(\sin\Delta\theta, \cos\Delta\theta)$ (or use a quaternion / $SO(3)$ complementary filter in 3D).

---

## 5.2 Spike Outlier Rejection (Median Filter) and Latency Compensation (Taylor Prediction)

**1. Breakdown Point Proof of the Median Filter**

* **[Theory]**: A linear moving-average filter has a **breakdown point** (the minimum fraction of outliers required to corrupt the output arbitrarily) of $0\%$: a single LiDAR spike destroys the output. By contrast, an order-statistic median filter over $2k+1$ samples tolerates up to $k$ outliers and breaks down only when $k+1$ outliers enter the window (breakdown point $\frac{k+1}{2k+1}$, asymptotically $50\%$). Even a minimal 3-point median filter ($k=1$) completely blocks isolated single-step spikes at the cost of just 1 step of latency (replacing outliers with valid neighboring readings rather than reconstructing the exact uncorrupted signal).
* **[Failure Conditions (Domain of Validity)]**: While a 3-point median filter is impervious to single-step spikes, consecutive outliers lasting 2 or more steps (burst noise) pass straight through. Widening the window $2k+1$ increases phase lag (group delay $k\Delta t$).
* **[Prescription]**: Place a 3- to 5-point median filter at the front end for isolated spikes, and combine it with physical maximum rate-of-change (slew-rate) limiting and range checks to reject burst anomalies or stuck sensors.

**2. Taylor-Series Predictive Compensation for Communication/Processing Delay $T_{\text{delay}}$**

* **[Theory]**: When a delay $T_{\text{delay}}$ causes the phase lag $\omega T_{\text{delay}}$ to reach $\pi$ at a frequency where loop gain is $\ge 1$, negative feedback flips into positive feedback, triggering self-excited oscillation (closed-loop instability). We reconstruct the current position from delayed camera coordinates $\mathbf{p}_{\text{cam}}(t - T_{\text{delay}})$ by extrapolating forward via a first-order Taylor expansion using fast local velocity $\dot{\mathbf{p}}_{\text{fast}}(t)$:

$$\hat{\mathbf{p}}(t) = \mathbf{p}_{\text{cam}}(t - T_{\text{delay}}) + \dot{\mathbf{p}}_{\text{fast}}(t)\,\min(T_{\text{delay}},\; T_{\max})$$

* **[Failure Conditions (Domain of Validity)]**: First-order extrapolation assumes constant velocity during the delay interval. During sharp acceleration/deceleration (where the quadratic term $\frac{1}{2}\ddot{\mathbf{p}}T_{\text{delay}}^2$ is non-negligible), or when $\dot{\mathbf{p}}_{\text{fast}}$ carries high-frequency noise or bias, predicted positions overshoot severely and destabilize control.
* **[Prescription]**: Always clamp the prediction horizon with an upper cap $T_{\max}$, apply appropriate low-pass filtering and bias removal to the fast velocity signal, and abort prediction to enter a deceleration/safe-stop mode if measured latency far exceeds $T_{\max}$.

---

## 5.3 "Proprioception (Minimal Disturbance Observer)" via Current and Tracking Error

* **[Theory]**: Rewrite the motor rotational equation of motion $J\ddot{\theta} + D\dot{\theta} = K_t I - \tau_{\text{ext}}$ as $\tau_{\text{ext}} = K_t I - D\dot{\theta} - J\ddot{\theta}$. Taking the Laplace transform (under zero initial velocity) and applying a first-order low-pass filter $\frac{1}{\tau_f s + 1}$ to both sides, we use the algebraic identity $\frac{s}{\tau_f s + 1} = \frac{1}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)$ to estimate external contact torque $\hat{\tau}_{\text{ext}}$ without ever taking a noise-exploding numerical derivative for angular acceleration $\ddot{\theta}$:

コードは注意してご使用ください。
$$\begin{aligned} \hat{\tau}_{\text{ext}}(s) &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{Js}{\tau_f s + 1}\dot{\Theta}(s) \ &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{J}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)\dot{\Theta}(s) \end{aligned}$$
Even on low-cost hobby servos lacking current sensors, approximating motor torque $K_t I$ with proportional gain times position error $K_p(\theta_{\text{cmd}} - \theta_{\text{meas}})$ turns every actuator on the body into a tactile sensor (proprioceptor) (noting that this approximation neglects internal D-terms, back-EMF, and torque saturation). Dividing by the allowable yield limit $\tau_{\text{yield}}$ produces the dimensionless contact penalty $e_{\text{contact}} = \frac{|\hat{\tau}{\text{ext}}|}{\tau{\text{yield}}}$.
• [Failure Conditions (Domain of Validity)]: A disturbance observer outputs every deviation from the nominal model as $\hat{\tau}_{\text{ext}}$. Consequently, identification errors in inertia $J$ or damping $D$, gear static friction, backlash, and changes in grasped payload mass are all misdetected as "external contact." Moreover, setting $\tau_f$ too small amplifies velocity noise, while setting it too large delays collision detection.
• [Prescription]: Always include a deadband (the smoothstep lower threshold $c_{\text{touch}}$ in Chapter 7) to absorb modeling inaccuracies, and tune $\tau_f$ to balance structural stiffness against required collision detection latency.

5.4 Dynamic Auto-Calibration of Stride Length and Speed via LiDAR Range Difference and IMU Peaks (Stride Learning)

In walking robots and wearable assistive devices, actual stride length and walking speed vary continuously due to shoe sole slip, terrain slope, and wearer fatigue. To calibrate these on-device without expensive motion-capture systems, we fuse forward LiDAR range $d(t)$ with IMU vertical acceleration $a_z(t)$ (in units of $[g]$).
• [Theory]: Lock the calibration window start time $t_0$ and initial reference distance $d(t_0)$. Once at least window duration $T_{\text{win}}$ (e.g., $1.0,\text{s}$) has elapsed at $t_1 = t_0 + \Delta t_{\text{calib}}$ ($\Delta t_{\text{calib}} \ge T_{\text{win}}$), measure the approach distance $\Delta d = d(t_0) - d(t_1)$. Simultaneously, count the number of steps $N_{\text{peak}}$ as the number of rising-edge transitions (inactive-to-active crossings) where $\vert{}a_z(t) - 1.0\vert{} > a_{\text{th}}$ inside the window:
$$v_{\text{raw}} = \frac{\Delta d}{\Delta t_{\text{calib}}}, \qquad L_{\text{stride, raw}} = \frac{\Delta d}{N_{\text{peak}}} \quad (N_{\text{peak}} \ge 1)$$
Clamp outliers to physical bounds and update smoothly using an Exponential Moving Average (EMA, smoothing factor $\beta \in (0, 1)$, e.g., $\beta = 0.3$):
$$v_t = (1 - \beta)v_{t-1} + \beta,\operatorname{clip}(v_{\text{raw}},; 0,; v_{\text{phys-max}})$$
$$L_{\text{stride}, t} = (1 - \beta)L_{\text{stride}, t-1} + \beta,\operatorname{clip}(L_{\text{stride, raw}},; L_{\min},; L_{\max})$$
Normalizing $v_t$ and $L_{\text{stride}, t}$ by nominal references $v_{\text{ref}}, L_{\text{ref}}$ plugs directly into the lateral slip width factors ($\hat{v}, \hat{L}$) in Section 4.2, speed-scaled repulsion in Section 4.3, and the per-step cap max_step in Section 4.4.
• [Failure Conditions (Domain of Validity)]:
	1. The Per-Packet Reference Overwrite Trap: Overwriting d(t_0) with the latest reading d(t) on every incoming packet mid-window causes $\Delta d$ computed 1 second later to measure only the final single packet (tens of milliseconds) rather than the full 1-second travel, underestimating speed and stride length by orders of magnitude (a classic bug encountered in the author's own initial prototype code).
	2. Multi-Counting Foot-Strike Impacts (Double Counting): Simply summing every sample where $|a_z - 1.0| > a_{\text{th}}$ counts a single foot strike lasting 3–5 samples as 3–5 steps, shrinking estimated stride length to a fraction of its true value.
	3. Assumption Breakdown Under Moving Obstacles or Turning: LiDAR range change matches self-displacement only when approaching a stationary object straight ahead. If an oncoming pedestrian approaches or the robot turns, $\Delta d$ decouples from self-stride.
	4. Division by Zero ($N_{\text{peak}} = 0$): Standing still or ultra-smooth gliding yields zero detected peaks.
• [Prescription]: Lock reference distance $d(t_0)$ once at window start and never overwrite it until window completion or reset. Count steps strictly via rising-edge detection (with hysteresis if needed), and accept calibration windows only when passing angular rate gating ($\vert{}\omega_z\vert{} < \omega_{\text{gate}}$), plausibility bounds (e.g., $0.05,\text{m} < \Delta d < 1.5,\text{m}$), and object class checks (pause updates if person).

5.5 Chapter 5 Accompanying Verification Code (Pure NumPy)

```python
import numpy as np
np.random.seed(123)
steps, dt = 400, 0.01
t = np.arange(steps) * dt
theta_true = 0.3 * np.sin(1.5 * t)
omega_true = 0.45 * np.cos(1.5 * t)
tau_ext_true = np.where(t >= 2.0, 4.5, 0.0)
omega_gyro = omega_true + 0.15 + np.random.normal(0, 0.02, steps)
theta_acc = theta_true + np.random.normal(0, 0.18, steps)
theta_acc[::15] += 2.5  # Spike outliers
J, D, Kt, tau_f = 0.05, 0.1, 1.0, 0.08
alpha_true = -0.675 * np.sin(1.5 * t)
current_meas = (J * alpha_true + D * omega_true + tau_ext_true) / Kt + np.random.normal(0, 0.15, steps)
theta_gyro_only, theta_comp, tau_est = np.zeros(steps), np.zeros(steps), np.zeros(steps)
buf = [theta_acc[0]] * 3
alpha_cf, alpha_dob = 0.96, tau_f / (tau_f + dt)
lpf_t = Kt * current_meas[0] - D * omega_gyro[0]
lpf_v = omega_gyro[0]
for i in range(1, steps):
theta_gyro_only[i] = theta_gyro_only[i-1] + omega_gyro[i] * dt
buf.pop(0); buf.append(theta_acc[i])
theta_comp[i] = alpha_cf * (theta_comp[i-1] + omega_gyro[i] * dt) + (1 - alpha_cf) * np.median(buf)
lpf_t = alpha_dob * lpf_t + (1 - alpha_dob) * (Kt * current_meas[i] - D * omega_gyro[i])
lpf_v = alpha_dob * lpf_v + (1 - alpha_dob) * omega_gyro[i]
tau_est[i] = lpf_t - (J / tau_f) * (omega_gyro[i] - lpf_v)
print("=== 5.1-5.3 Complementary Filter, Disturbance Observer & Latency Compensation ===")
print(f"t={t[-1]:.2f}s True: {theta_true[-1]:+.4f} | Gyro-only: {theta_gyro_only[-1]:+.4f} | Comp+Median: {theta_comp[-1]:+.4f}")
print(f"t={t[300]:.2f}s True ext torque: {tau_ext_true[300]:.2f} Nm | DOB estimate: {tau_est[300]:.2f} Nm")
idx, delay_steps, T_max = 200, 15, 0.20
theta_cam_delayed = theta_true[idx - delay_steps]
theta_pred = theta_cam_delayed + omega_true[idx] * min(delay_steps * dt, T_max)
print(f"t={t[idx]:.2f}s True: {theta_true[idx]:+.4f} | Raw delayed: {theta_cam_delayed:+.4f} (err {abs(theta_cam_delayed - theta_true[idx]):.4f}) "
f"| Taylor pred: {theta_pred:+.4f} (err {abs(theta_pred - theta_true[idx]):.4f})")
print("\n=== 5.4 Stride Learning (Fixed Window & Edge Detection vs. Packet Overwrite & Double-Counting) ===")
dt_w, n_w = 0.05, 80  # 20 Hz, 4.0 s
v_true = 0.60         # True speed: 0.60 m/s
step_period = 13      # 13 * 0.05 = 0.65 s period -> true stride: 0.39 m
true_stride = v_true * (step_period * dt_w)
dist_series = 10.0 - v_true * (np.arange(n_w) * dt_w)
acc_z_series = np.array([1.5 if (k % step_period) in (4, 5, 6) else 1.0 for k in range(n_w)])
def run_stride_calib(fix_window=True, edge_detect=True):
d_ref, t_ref = -1.0, 0.0
peaks, in_peak = 0, False
speed_est, stride_est = 0.0, 0.20
for k in range(n_w):
tk, dk, az = k * dt_w, dist_series[k], acc_z_series[k]
is_p = abs(az - 1.0) > 0.3
if edge_detect:
if is_p and not in_peak:
peaks += 1
in_peak = is_p
else:
if is_p:
peaks += 1
if d_ref < 0.0:
d_ref, t_ref, peaks = dk, tk, 0
else:
if tk - t_ref >= 1.0:
dd = d_ref - dk
if 0.01 < dd < 1.5 and peaks > 0:
speed_est = 0.7 * speed_est + 0.3 * (dd / (tk - t_ref)) if speed_est > 0 else (dd / (tk - t_ref))
stride_est = 0.7 * stride_est + 0.3 * np.clip(dd / peaks, 0.05, 0.80)
d_ref, t_ref, peaks = dk, tk, 0
elif not fix_window:
d_ref = dk  # Bug reproduction: overwrite reference distance on every packet
return speed_est, stride_est
v_bug, l_bug = run_stride_calib(fix_window=False, edge_detect=False)
v_ok, l_ok = run_stride_calib(fix_window=True, edge_detect=True)
print(f"Ground Truth    : speed={v_true:.2f} m/s, stride={true_stride:.3f} m")
print(f"[Buggy Version] : speed={v_bug:.3f} m/s, stride={l_bug:.3f} m  <-- Severely underestimated!")
print(f"[Fixed (Rev1)]  : speed={v_ok:.3f} m/s, stride={l_ok:.3f} m  <-- Converges near ground truth")
```
# Chapter 5: Sensors Always Lie (Noise, Latency, Proprioceptive Feedback, and Stride Learning)

In this chapter, we derive the mathematics to strip away noise, bias, spike outliers, and communication delays spit out by raw sensors, dynamically calibrate self-motion (stride length and walking speed) from actual measurements, and refine the dimensionless state and penalty vector $\mathbf{e}_{\text{state}}$ handed over to the safety cages in Chapters 6 and 7.

## 5.1 Proof of Gyro Drift and Accelerometer Vibration, and Derivation of the Complementary Filter

### 5.1.1 Proof of Failure Conditions

**1. Integration Divergence of Gyroscopes**

Write the measured angular velocity as $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + b_0 + w(t)$, where $b_0$ is a constant bias ($[\text{rad/s}]$) and $w(t)$ is continuous-time zero-mean white Gaussian noise with power spectral density $S_w$ ($[\text{rad}^2/\text{s}]$, i.e., autocorrelation $\mathbb{E}[w(t)w(t')] = S_w\delta(t - t')$, where $\sqrt{S_w}$ is the angle random walk coefficient in $[\text{rad}/\sqrt{\text{s}}]$). Integrating from time $0$ to $t$ gives:

$$\theta_{\text{gyro}}(t) = \theta_{\text{true}}(0) + \int_0^t \omega_{\text{meas}}(\tau)\,d\tau = \theta_{\text{true}}(t) + b_0 t + \int_0^t w(\tau)\,d\tau$$

The bias error $b_0 t$ diverges linearly with time. Furthermore, the variance of the integrated noise term $W(t) = \int_0^t w(\tau)\,d\tau$ (a Wiener process) is:

$$\mathbb{E}\left[W(t)^2\right] = \int_0^t \int_0^t \mathbb{E}[w(\tau_1)w(\tau_2)]\,d\tau_1\,d\tau_2 = \int_0^t S_w\,d\tau = S_w t$$

so its standard deviation grows unboundedly as $\sqrt{S_w t}$ ($[\text{rad}]$) (*note: in discrete time with period $\Delta t$ and per-sample noise variance $\sigma_w^2$ $[\text{rad}^2/\text{s}^2]$ summed over $N = t/\Delta t$ steps, the variance is $N\sigma_w^2\Delta t^2 = \sigma_w^2\Delta t \cdot t$, giving a standard deviation of $\sigma_w\sqrt{\Delta t \cdot t}$ $[\text{rad}]$*).

**2. Vibration Contamination of Accelerometers**

An accelerometer cannot physically distinguish gravitational acceleration $\mathbf{g}$ from linear body acceleration $\mathbf{a}_{\text{body}}(t)$ or foot-strike impact/vibration acceleration $\mathbf{a}_{\text{vib}}(t)$ ($\mathbf{a}_{\text{meas}} = \mathbf{g}(\theta_{\text{true}}) + \mathbf{a}_{\text{body}} + \mathbf{a}_{\text{vib}}$). Whenever high-frequency vibration occurs, the accelerometer-derived angle estimate $\theta_{\text{acc}}(t)$ thrashes violently.

### 5.1.2 Prescription: Laplace-Domain Derivation of the Complementary Filter

* **[Theory]**: Let $\Theta(s)$ be the true angle. Pass the accelerometer-derived angle $\Theta_{\text{acc}}(s) = \Theta(s) + N_{\text{high}}(s)$ through a first-order low-pass filter $G_{\text{LPF}}(s) = \frac{1}{\tau s + 1}$ with time constant $\tau$, and pass the integrated gyro angle $\frac{\Omega_{\text{gyro}}(s)}{s} = \Theta(s) + \frac{B_{\text{low}}(s)}{s}$ through a first-order high-pass filter $G_{\text{HPF}}(s) = \frac{\tau s}{\tau s + 1}$ with the exact same time constant, then sum them:

$$\begin{aligned} \hat{\Theta}(s) &= G_{\text{LPF}}(s)\Theta_{\text{acc}}(s) + G_{\text{HPF}}(s)\frac{\Omega_{\text{gyro}}(s)}{s} \\ &= \frac{1}{\tau s + 1}\left(\Theta(s) + N_{\text{high}}(s)\right) + \frac{\tau s}{\tau s + 1}\left(\Theta(s) + \frac{B_{\text{low}}(s)}{s}\right) \\ &= \underbrace{\left(\frac{1}{\tau s + 1} + \frac{\tau s}{\tau s + 1}\right)}_{=\,1}\Theta(s) + \frac{1}{\tau s + 1}N_{\text{high}}(s) + \frac{\tau}{\tau s + 1}B_{\text{low}}(s) \end{aligned}$$

The transfer function acting on the true angle $\Theta(s)$ is identically $1$ (zero phase lag), while high-frequency noise $N_{\text{high}}(s)$ is attenuated and the gyro integration pole $\frac{1}{s}$ cancels cleanly against the $s$ in the numerator of the high-pass filter.

To convert this into discrete implementation, rearrange the equation as $\hat{\Theta}(s) = \frac{1}{\tau s + 1}\Theta_{\text{acc}}(s) + \frac{\tau}{\tau s + 1}\Omega_{\text{gyro}}(s)$, multiply both sides by $(\tau s + 1)$, and substitute the backward Euler approximation $s \approx \frac{1 - z^{-1}}{\Delta t}$:

$$\begin{aligned} (\tau s + 1)\hat{\Theta}(s) &= \Theta_{\text{acc}}(s) + \tau\Omega_{\text{gyro}}(s) \\ \left(\tau\frac{1 - z^{-1}}{\Delta t} + 1\right)\hat{\Theta}(z) &= \Theta_{\text{acc}}(z) + \tau\Omega_{\text{gyro}}(z) \\ (\tau + \Delta t)\hat{\Theta}(z) &= \tau z^{-1}\hat{\Theta}(z) + \tau\Delta t\,\Omega_{\text{gyro}}(z) + \Delta t\,\Theta_{\text{acc}}(z) \end{aligned}$$

Dividing both sides by $\tau + \Delta t$ and defining $\alpha = \frac{\tau}{\tau + \Delta t}$ (so $1 - \alpha = \frac{\Delta t}{\tau + \Delta t}$), we obtain:

$$\hat{\Theta}(z) = \alpha\left(z^{-1}\hat{\Theta}(z) + \Omega_{\text{gyro}}(z)\Delta t\right) + (1 - \alpha)\Theta_{\text{acc}}(z)$$

which reduces in the time domain to a single multiply-accumulate line:

$$\hat{\theta}_t = \alpha\left(\hat{\theta}_{t-1} + \omega_{\text{gyro}, t}\Delta t\right) + (1 - \alpha)\theta_{\text{acc}, t}$$

* **[Failure Conditions (Domain of Validity)]**:
  1. **Sustained Linear Acceleration or Turning**: During prolonged turns or continuous acceleration, linear acceleration $\mathbf{a}_{\text{body}}$ passes through $G_{\text{LPF}}(s)$ as a low-frequency component, locking the attitude estimate into a false tilt.
  2. **Residual Steady-State Bias Offset**: Applying the Final Value Theorem to a constant bias $b_0$ ($B_{\text{low}}(s) = \frac{b_0}{s}$) yields $\lim_{s\to 0} s\cdot\frac{\tau}{\tau s + 1}\frac{b_0}{s} = \tau b_0$; while it does not diverge to infinity, a constant offset of $\tau b_0$ remains.
  3. **Angle Wrap-Around Breakdown at $\pm\pi$**: Averaging raw angles linearly across $\pm 180^\circ$ causes $+179^\circ$ and $-179^\circ$ to average to $0^\circ$ (pointing completely backward) instead of $\pm 180^\circ$.
* **[Prescription]**: Whenever the accelerometer vector magnitude deviates significantly from gravity $g$ ($\vert{}\Vert{}\mathbf{a}_{\text{meas}}\Vert{}_2 - g\vert{} > \delta_a$), gate the filter by temporarily shifting $\alpha \to 1$ to trust the gyro. Subtract constant bias $b_0$ online during detected stationary intervals, and always compute angular updates using wrapped differences $\operatorname{atan2}(\sin\Delta\theta, \cos\Delta\theta)$ (or use a quaternion / $SO(3)$ complementary filter in 3D).

---

## 5.2 Spike Outlier Rejection (Median Filter) and Latency Compensation (Taylor Prediction)

**1. Breakdown Point Proof of the Median Filter**

* **[Theory]**: A linear moving-average filter has a **breakdown point** (the minimum fraction of outliers required to corrupt the output arbitrarily) of $0\%$: a single LiDAR spike destroys the output. By contrast, an order-statistic median filter over $2k+1$ samples tolerates up to $k$ outliers and breaks down only when $k+1$ outliers enter the window (breakdown point $\frac{k+1}{2k+1}$, asymptotically $50\%$). Even a minimal 3-point median filter ($k=1$) completely blocks isolated single-step spikes at the cost of just 1 step of latency (replacing outliers with valid neighboring readings rather than reconstructing the exact uncorrupted signal).
* **[Failure Conditions (Domain of Validity)]**: While a 3-point median filter is impervious to single-step spikes, consecutive outliers lasting 2 or more steps (burst noise) pass straight through. Widening the window $2k+1$ increases phase lag (group delay $k\Delta t$).
* **[Prescription]**: Place a 3- to 5-point median filter at the front end for isolated spikes, and combine it with physical maximum rate-of-change (slew-rate) limiting and range checks to reject burst anomalies or stuck sensors.

**2. Taylor-Series Predictive Compensation for Communication/Processing Delay $T_{\text{delay}}$**

* **[Theory]**: When a delay $T_{\text{delay}}$ causes the phase lag $\omega T_{\text{delay}}$ to reach $\pi$ at a frequency where loop gain is $\ge 1$, negative feedback flips into positive feedback, triggering self-excited oscillation (closed-loop instability). We reconstruct the current position from delayed camera coordinates $\mathbf{p}_{\text{cam}}(t - T_{\text{delay}})$ by extrapolating forward via a first-order Taylor expansion using fast local velocity $\dot{\mathbf{p}}_{\text{fast}}(t)$:

$$\hat{\mathbf{p}}(t) = \mathbf{p}_{\text{cam}}(t - T_{\text{delay}}) + \dot{\mathbf{p}}_{\text{fast}}(t)\,\min(T_{\text{delay}},\; T_{\max})$$

* **[Failure Conditions (Domain of Validity)]**: First-order extrapolation assumes constant velocity during the delay interval. During sharp acceleration/deceleration (where the quadratic term $\frac{1}{2}\ddot{\mathbf{p}}T_{\text{delay}}^2$ is non-negligible), or when $\dot{\mathbf{p}}_{\text{fast}}$ carries high-frequency noise or bias, predicted positions overshoot severely and destabilize control.
* **[Prescription]**: Always clamp the prediction horizon with an upper cap $T_{\max}$, apply appropriate low-pass filtering and bias removal to the fast velocity signal, and abort prediction to enter a deceleration/safe-stop mode if measured latency far exceeds $T_{\max}$.

---

## 5.3 "Proprioception (Minimal Disturbance Observer)" via Current and Tracking Error

* **[Theory]**: Rewrite the motor rotational equation of motion $J\ddot{\theta} + D\dot{\theta} = K_t I - \tau_{\text{ext}}$ as $\tau_{\text{ext}} = K_t I - D\dot{\theta} - J\ddot{\theta}$. Taking the Laplace transform (under zero initial velocity) and applying a first-order low-pass filter $\frac{1}{\tau_f s + 1}$ to both sides, we use the algebraic identity $\frac{s}{\tau_f s + 1} = \frac{1}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)$ to estimate external contact torque $\hat{\tau}_{\text{ext}}$ without ever taking a noise-exploding numerical derivative for angular acceleration $\ddot{\theta}$:

コードは注意してご使用ください。
$$\begin{aligned} \hat{\tau}_{\text{ext}}(s) &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{Js}{\tau_f s + 1}\dot{\Theta}(s) \ &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{J}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)\dot{\Theta}(s) \end{aligned}$$
Even on low-cost hobby servos lacking current sensors, approximating motor torque $K_t I$ with proportional gain times position error $K_p(\theta_{\text{cmd}} - \theta_{\text{meas}})$ turns every actuator on the body into a tactile sensor (proprioceptor) (noting that this approximation neglects internal D-terms, back-EMF, and torque saturation). Dividing by the allowable yield limit $\tau_{\text{yield}}$ produces the dimensionless contact penalty $e_{\text{contact}} = \frac{|\hat{\tau}{\text{ext}}|}{\tau{\text{yield}}}$.
• [Failure Conditions (Domain of Validity)]: A disturbance observer outputs every deviation from the nominal model as $\hat{\tau}_{\text{ext}}$. Consequently, identification errors in inertia $J$ or damping $D$, gear static friction, backlash, and changes in grasped payload mass are all misdetected as "external contact." Moreover, setting $\tau_f$ too small amplifies velocity noise, while setting it too large delays collision detection.
• [Prescription]: Always include a deadband (the smoothstep lower threshold $c_{\text{touch}}$ in Chapter 7) to absorb modeling inaccuracies, and tune $\tau_f$ to balance structural stiffness against required collision detection latency.

5.4 Dynamic Auto-Calibration of Stride Length and Speed via LiDAR Range Difference and IMU Peaks (Stride Learning)

In walking robots and wearable assistive devices, actual stride length and walking speed vary continuously due to shoe sole slip, terrain slope, and wearer fatigue. To calibrate these on-device without expensive motion-capture systems, we fuse forward LiDAR range $d(t)$ with IMU vertical acceleration $a_z(t)$ (in units of $[g]$).
• [Theory]: Lock the calibration window start time $t_0$ and initial reference distance $d(t_0)$. Once at least window duration $T_{\text{win}}$ (e.g., $1.0,\text{s}$) has elapsed at $t_1 = t_0 + \Delta t_{\text{calib}}$ ($\Delta t_{\text{calib}} \ge T_{\text{win}}$), measure the approach distance $\Delta d = d(t_0) - d(t_1)$. Simultaneously, count the number of steps $N_{\text{peak}}$ as the number of rising-edge transitions (inactive-to-active crossings) where $\vert{}a_z(t) - 1.0\vert{} > a_{\text{th}}$ inside the window:
$$v_{\text{raw}} = \frac{\Delta d}{\Delta t_{\text{calib}}}, \qquad L_{\text{stride, raw}} = \frac{\Delta d}{N_{\text{peak}}} \quad (N_{\text{peak}} \ge 1)$$
Clamp outliers to physical bounds and update smoothly using an Exponential Moving Average (EMA, smoothing factor $\beta \in (0, 1)$, e.g., $\beta = 0.3$):
$$v_t = (1 - \beta)v_{t-1} + \beta,\operatorname{clip}(v_{\text{raw}},; 0,; v_{\text{phys-max}})$$
$$L_{\text{stride}, t} = (1 - \beta)L_{\text{stride}, t-1} + \beta,\operatorname{clip}(L_{\text{stride, raw}},; L_{\min},; L_{\max})$$
Normalizing $v_t$ and $L_{\text{stride}, t}$ by nominal references $v_{\text{ref}}, L_{\text{ref}}$ plugs directly into the lateral slip width factors ($\hat{v}, \hat{L}$) in Section 4.2, speed-scaled repulsion in Section 4.3, and the per-step cap max_step in Section 4.4.
• [Failure Conditions (Domain of Validity)]:
	1. The Per-Packet Reference Overwrite Trap: Overwriting d(t_0) with the latest reading d(t) on every incoming packet mid-window causes $\Delta d$ computed 1 second later to measure only the final single packet (tens of milliseconds) rather than the full 1-second travel, underestimating speed and stride length by orders of magnitude (a classic bug encountered in the author's own initial prototype code).
	2. Multi-Counting Foot-Strike Impacts (Double Counting): Simply summing every sample where $|a_z - 1.0| > a_{\text{th}}$ counts a single foot strike lasting 3–5 samples as 3–5 steps, shrinking estimated stride length to a fraction of its true value.
	3. Assumption Breakdown Under Moving Obstacles or Turning: LiDAR range change matches self-displacement only when approaching a stationary object straight ahead. If an oncoming pedestrian approaches or the robot turns, $\Delta d$ decouples from self-stride.
	4. Division by Zero ($N_{\text{peak}} = 0$): Standing still or ultra-smooth gliding yields zero detected peaks.
• [Prescription]: Lock reference distance $d(t_0)$ once at window start and never overwrite it until window completion or reset. Count steps strictly via rising-edge detection (with hysteresis if needed), and accept calibration windows only when passing angular rate gating ($\vert{}\omega_z\vert{} < \omega_{\text{gate}}$), plausibility bounds (e.g., $0.05,\text{m} < \Delta d < 1.5,\text{m}$), and object class checks (pause updates if person).

5.5 Chapter 5 Accompanying Verification Code (Pure NumPy)

```python
import numpy as np
np.random.seed(123)
steps, dt = 400, 0.01
t = np.arange(steps) * dt
theta_true = 0.3 * np.sin(1.5 * t)
omega_true = 0.45 * np.cos(1.5 * t)
tau_ext_true = np.where(t >= 2.0, 4.5, 0.0)
omega_gyro = omega_true + 0.15 + np.random.normal(0, 0.02, steps)
theta_acc = theta_true + np.random.normal(0, 0.18, steps)
theta_acc[::15] += 2.5  # Spike outliers
J, D, Kt, tau_f = 0.05, 0.1, 1.0, 0.08
alpha_true = -0.675 * np.sin(1.5 * t)
current_meas = (J * alpha_true + D * omega_true + tau_ext_true) / Kt + np.random.normal(0, 0.15, steps)
theta_gyro_only, theta_comp, tau_est = np.zeros(steps), np.zeros(steps), np.zeros(steps)
buf = [theta_acc[0]] * 3
alpha_cf, alpha_dob = 0.96, tau_f / (tau_f + dt)
lpf_t = Kt * current_meas[0] - D * omega_gyro[0]
lpf_v = omega_gyro[0]
for i in range(1, steps):
theta_gyro_only[i] = theta_gyro_only[i-1] + omega_gyro[i] * dt
buf.pop(0); buf.append(theta_acc[i])
theta_comp[i] = alpha_cf * (theta_comp[i-1] + omega_gyro[i] * dt) + (1 - alpha_cf) * np.median(buf)
lpf_t = alpha_dob * lpf_t + (1 - alpha_dob) * (Kt * current_meas[i] - D * omega_gyro[i])
lpf_v = alpha_dob * lpf_v + (1 - alpha_dob) * omega_gyro[i]
tau_est[i] = lpf_t - (J / tau_f) * (omega_gyro[i] - lpf_v)
print("=== 5.1-5.3 Complementary Filter, Disturbance Observer & Latency Compensation ===")
print(f"t={t[-1]:.2f}s True: {theta_true[-1]:+.4f} | Gyro-only: {theta_gyro_only[-1]:+.4f} | Comp+Median: {theta_comp[-1]:+.4f}")
print(f"t={t[300]:.2f}s True ext torque: {tau_ext_true[300]:.2f} Nm | DOB estimate: {tau_est[300]:.2f} Nm")
idx, delay_steps, T_max = 200, 15, 0.20
theta_cam_delayed = theta_true[idx - delay_steps]
theta_pred = theta_cam_delayed + omega_true[idx] * min(delay_steps * dt, T_max)
print(f"t={t[idx]:.2f}s True: {theta_true[idx]:+.4f} | Raw delayed: {theta_cam_delayed:+.4f} (err {abs(theta_cam_delayed - theta_true[idx]):.4f}) "
f"| Taylor pred: {theta_pred:+.4f} (err {abs(theta_pred - theta_true[idx]):.4f})")
print("\n=== 5.4 Stride Learning (Fixed Window & Edge Detection vs. Packet Overwrite & Double-Counting) ===")
dt_w, n_w = 0.05, 80  # 20 Hz, 4.0 s
v_true = 0.60         # True speed: 0.60 m/s
step_period = 13      # 13 * 0.05 = 0.65 s period -> true stride: 0.39 m
true_stride = v_true * (step_period * dt_w)
dist_series = 10.0 - v_true * (np.arange(n_w) * dt_w)
acc_z_series = np.array([1.5 if (k % step_period) in (4, 5, 6) else 1.0 for k in range(n_w)])
def run_stride_calib(fix_window=True, edge_detect=True):
d_ref, t_ref = -1.0, 0.0
peaks, in_peak = 0, False
speed_est, stride_est = 0.0, 0.20
for k in range(n_w):
tk, dk, az = k * dt_w, dist_series[k], acc_z_series[k]
is_p = abs(az - 1.0) > 0.3
if edge_detect:
if is_p and not in_peak:
peaks += 1
in_peak = is_p
else:
if is_p:
peaks += 1
if d_ref < 0.0:
d_ref, t_ref, peaks = dk, tk, 0
else:
if tk - t_ref >= 1.0:
dd = d_ref - dk
if 0.01 < dd < 1.5 and peaks > 0:
speed_est = 0.7 * speed_est + 0.3 * (dd / (tk - t_ref)) if speed_est > 0 else (dd / (tk - t_ref))
stride_est = 0.7 * stride_est + 0.3 * np.clip(dd / peaks, 0.05, 0.80)
d_ref, t_ref, peaks = dk, tk, 0
elif not fix_window:
d_ref = dk  # Bug reproduction: overwrite reference distance on every packet
return speed_est, stride_est
v_bug, l_bug = run_stride_calib(fix_window=False, edge_detect=False)
v_ok, l_ok = run_stride_calib(fix_window=True, edge_detect=True)
print(f"Ground Truth    : speed={v_true:.2f} m/s, stride={true_stride:.3f} m")
print(f"[Buggy Version] : speed={v_bug:.3f} m/s, stride={l_bug:.3f} m  <-- Severely underestimated!")
print(f"[Fixed (Rev1)]  : speed={v_ok:.3f} m/s, stride={l_ok:.3f} m  <-- Converges near ground truth")
```
# Chapter 5: Sensors Always Lie (Noise, Latency, Proprioceptive Feedback, and Stride Learning)

In this chapter, we derive the mathematics to strip away noise, bias, spike outliers, and communication delays spit out by raw sensors, dynamically calibrate self-motion (stride length and walking speed) from actual measurements, and refine the dimensionless state and penalty vector $\mathbf{e}_{\text{state}}$ handed over to the safety cages in Chapters 6 and 7.

## 5.1 Proof of Gyro Drift and Accelerometer Vibration, and Derivation of the Complementary Filter

### 5.1.1 Proof of Failure Conditions

**1. Integration Divergence of Gyroscopes**

Write the measured angular velocity as $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + b_0 + w(t)$, where $b_0$ is a constant bias ($[\text{rad/s}]$) and $w(t)$ is continuous-time zero-mean white Gaussian noise with power spectral density $S_w$ ($[\text{rad}^2/\text{s}]$, i.e., autocorrelation $\mathbb{E}[w(t)w(t')] = S_w\delta(t - t')$, where $\sqrt{S_w}$ is the angle random walk coefficient in $[\text{rad}/\sqrt{\text{s}}]$). Integrating from time $0$ to $t$ gives:

$$\theta_{\text{gyro}}(t) = \theta_{\text{true}}(0) + \int_0^t \omega_{\text{meas}}(\tau)\,d\tau = \theta_{\text{true}}(t) + b_0 t + \int_0^t w(\tau)\,d\tau$$

The bias error $b_0 t$ diverges linearly with time. Furthermore, the variance of the integrated noise term $W(t) = \int_0^t w(\tau)\,d\tau$ (a Wiener process) is:

$$\mathbb{E}\left[W(t)^2\right] = \int_0^t \int_0^t \mathbb{E}[w(\tau_1)w(\tau_2)]\,d\tau_1\,d\tau_2 = \int_0^t S_w\,d\tau = S_w t$$

so its standard deviation grows unboundedly as $\sqrt{S_w t}$ ($[\text{rad}]$) (*note: in discrete time with period $\Delta t$ and per-sample noise variance $\sigma_w^2$ $[\text{rad}^2/\text{s}^2]$ summed over $N = t/\Delta t$ steps, the variance is $N\sigma_w^2\Delta t^2 = \sigma_w^2\Delta t \cdot t$, giving a standard deviation of $\sigma_w\sqrt{\Delta t \cdot t}$ $[\text{rad}]$*).

**2. Vibration Contamination of Accelerometers**

An accelerometer cannot physically distinguish gravitational acceleration $\mathbf{g}$ from linear body acceleration $\mathbf{a}_{\text{body}}(t)$ or foot-strike impact/vibration acceleration $\mathbf{a}_{\text{vib}}(t)$ ($\mathbf{a}_{\text{meas}} = \mathbf{g}(\theta_{\text{true}}) + \mathbf{a}_{\text{body}} + \mathbf{a}_{\text{vib}}$). Whenever high-frequency vibration occurs, the accelerometer-derived angle estimate $\theta_{\text{acc}}(t)$ thrashes violently.

### 5.1.2 Prescription: Laplace-Domain Derivation of the Complementary Filter

* **[Theory]**: Let $\Theta(s)$ be the true angle. Pass the accelerometer-derived angle $\Theta_{\text{acc}}(s) = \Theta(s) + N_{\text{high}}(s)$ through a first-order low-pass filter $G_{\text{LPF}}(s) = \frac{1}{\tau s + 1}$ with time constant $\tau$, and pass the integrated gyro angle $\frac{\Omega_{\text{gyro}}(s)}{s} = \Theta(s) + \frac{B_{\text{low}}(s)}{s}$ through a first-order high-pass filter $G_{\text{HPF}}(s) = \frac{\tau s}{\tau s + 1}$ with the exact same time constant, then sum them:

$$\begin{aligned} \hat{\Theta}(s) &= G_{\text{LPF}}(s)\Theta_{\text{acc}}(s) + G_{\text{HPF}}(s)\frac{\Omega_{\text{gyro}}(s)}{s} \\ &= \frac{1}{\tau s + 1}\left(\Theta(s) + N_{\text{high}}(s)\right) + \frac{\tau s}{\tau s + 1}\left(\Theta(s) + \frac{B_{\text{low}}(s)}{s}\right) \\ &= \underbrace{\left(\frac{1}{\tau s + 1} + \frac{\tau s}{\tau s + 1}\right)}_{=\,1}\Theta(s) + \frac{1}{\tau s + 1}N_{\text{high}}(s) + \frac{\tau}{\tau s + 1}B_{\text{low}}(s) \end{aligned}$$

The transfer function acting on the true angle $\Theta(s)$ is identically $1$ (zero phase lag), while high-frequency noise $N_{\text{high}}(s)$ is attenuated and the gyro integration pole $\frac{1}{s}$ cancels cleanly against the $s$ in the numerator of the high-pass filter.

To convert this into discrete implementation, rearrange the equation as $\hat{\Theta}(s) = \frac{1}{\tau s + 1}\Theta_{\text{acc}}(s) + \frac{\tau}{\tau s + 1}\Omega_{\text{gyro}}(s)$, multiply both sides by $(\tau s + 1)$, and substitute the backward Euler approximation $s \approx \frac{1 - z^{-1}}{\Delta t}$:

$$\begin{aligned} (\tau s + 1)\hat{\Theta}(s) &= \Theta_{\text{acc}}(s) + \tau\Omega_{\text{gyro}}(s) \\ \left(\tau\frac{1 - z^{-1}}{\Delta t} + 1\right)\hat{\Theta}(z) &= \Theta_{\text{acc}}(z) + \tau\Omega_{\text{gyro}}(z) \\ (\tau + \Delta t)\hat{\Theta}(z) &= \tau z^{-1}\hat{\Theta}(z) + \tau\Delta t\,\Omega_{\text{gyro}}(z) + \Delta t\,\Theta_{\text{acc}}(z) \end{aligned}$$

Dividing both sides by $\tau + \Delta t$ and defining $\alpha = \frac{\tau}{\tau + \Delta t}$ (so $1 - \alpha = \frac{\Delta t}{\tau + \Delta t}$), we obtain:

$$\hat{\Theta}(z) = \alpha\left(z^{-1}\hat{\Theta}(z) + \Omega_{\text{gyro}}(z)\Delta t\right) + (1 - \alpha)\Theta_{\text{acc}}(z)$$

which reduces in the time domain to a single multiply-accumulate line:

$$\hat{\theta}_t = \alpha\left(\hat{\theta}_{t-1} + \omega_{\text{gyro}, t}\Delta t\right) + (1 - \alpha)\theta_{\text{acc}, t}$$

* **[Failure Conditions (Domain of Validity)]**:
  1. **Sustained Linear Acceleration or Turning**: During prolonged turns or continuous acceleration, linear acceleration $\mathbf{a}_{\text{body}}$ passes through $G_{\text{LPF}}(s)$ as a low-frequency component, locking the attitude estimate into a false tilt.
  2. **Residual Steady-State Bias Offset**: Applying the Final Value Theorem to a constant bias $b_0$ ($B_{\text{low}}(s) = \frac{b_0}{s}$) yields $\lim_{s\to 0} s\cdot\frac{\tau}{\tau s + 1}\frac{b_0}{s} = \tau b_0$; while it does not diverge to infinity, a constant offset of $\tau b_0$ remains.
  3. **Angle Wrap-Around Breakdown at $\pm\pi$**: Averaging raw angles linearly across $\pm 180^\circ$ causes $+179^\circ$ and $-179^\circ$ to average to $0^\circ$ (pointing completely backward) instead of $\pm 180^\circ$.
* **[Prescription]**: Whenever the accelerometer vector magnitude deviates significantly from gravity $g$ ($\vert{}\Vert{}\mathbf{a}_{\text{meas}}\Vert{}_2 - g\vert{} > \delta_a$), gate the filter by temporarily shifting $\alpha \to 1$ to trust the gyro. Subtract constant bias $b_0$ online during detected stationary intervals, and always compute angular updates using wrapped differences $\operatorname{atan2}(\sin\Delta\theta, \cos\Delta\theta)$ (or use a quaternion / $SO(3)$ complementary filter in 3D).

---

## 5.2 Spike Outlier Rejection (Median Filter) and Latency Compensation (Taylor Prediction)

**1. Breakdown Point Proof of the Median Filter**

* **[Theory]**: A linear moving-average filter has a **breakdown point** (the minimum fraction of outliers required to corrupt the output arbitrarily) of $0\%$: a single LiDAR spike destroys the output. By contrast, an order-statistic median filter over $2k+1$ samples tolerates up to $k$ outliers and breaks down only when $k+1$ outliers enter the window (breakdown point $\frac{k+1}{2k+1}$, asymptotically $50\%$). Even a minimal 3-point median filter ($k=1$) completely blocks isolated single-step spikes at the cost of just 1 step of latency (replacing outliers with valid neighboring readings rather than reconstructing the exact uncorrupted signal).
* **[Failure Conditions (Domain of Validity)]**: While a 3-point median filter is impervious to single-step spikes, consecutive outliers lasting 2 or more steps (burst noise) pass straight through. Widening the window $2k+1$ increases phase lag (group delay $k\Delta t$).
* **[Prescription]**: Place a 3- to 5-point median filter at the front end for isolated spikes, and combine it with physical maximum rate-of-change (slew-rate) limiting and range checks to reject burst anomalies or stuck sensors.

**2. Taylor-Series Predictive Compensation for Communication/Processing Delay $T_{\text{delay}}$**

* **[Theory]**: When a delay $T_{\text{delay}}$ causes the phase lag $\omega T_{\text{delay}}$ to reach $\pi$ at a frequency where loop gain is $\ge 1$, negative feedback flips into positive feedback, triggering self-excited oscillation (closed-loop instability). We reconstruct the current position from delayed camera coordinates $\mathbf{p}_{\text{cam}}(t - T_{\text{delay}})$ by extrapolating forward via a first-order Taylor expansion using fast local velocity $\dot{\mathbf{p}}_{\text{fast}}(t)$:

$$\hat{\mathbf{p}}(t) = \mathbf{p}_{\text{cam}}(t - T_{\text{delay}}) + \dot{\mathbf{p}}_{\text{fast}}(t)\,\min(T_{\text{delay}},\; T_{\max})$$

* **[Failure Conditions (Domain of Validity)]**: First-order extrapolation assumes constant velocity during the delay interval. During sharp acceleration/deceleration (where the quadratic term $\frac{1}{2}\ddot{\mathbf{p}}T_{\text{delay}}^2$ is non-negligible), or when $\dot{\mathbf{p}}_{\text{fast}}$ carries high-frequency noise or bias, predicted positions overshoot severely and destabilize control.
* **[Prescription]**: Always clamp the prediction horizon with an upper cap $T_{\max}$, apply appropriate low-pass filtering and bias removal to the fast velocity signal, and abort prediction to enter a deceleration/safe-stop mode if measured latency far exceeds $T_{\max}$.

---

## 5.3 "Proprioception (Minimal Disturbance Observer)" via Current and Tracking Error

* **[Theory]**: Rewrite the motor rotational equation of motion $J\ddot{\theta} + D\dot{\theta} = K_t I - \tau_{\text{ext}}$ as $\tau_{\text{ext}} = K_t I - D\dot{\theta} - J\ddot{\theta}$. Taking the Laplace transform (under zero initial velocity) and applying a first-order low-pass filter $\frac{1}{\tau_f s + 1}$ to both sides, we use the algebraic identity $\frac{s}{\tau_f s + 1} = \frac{1}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)$ to estimate external contact torque $\hat{\tau}_{\text{ext}}$ without ever taking a noise-exploding numerical derivative for angular acceleration $\ddot{\theta}$:

コードは注意してご使用ください。
$$\begin{aligned} \hat{\tau}_{\text{ext}}(s) &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{Js}{\tau_f s + 1}\dot{\Theta}(s) \ &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{J}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)\dot{\Theta}(s) \end{aligned}$$
Even on low-cost hobby servos lacking current sensors, approximating motor torque $K_t I$ with proportional gain times position error $K_p(\theta_{\text{cmd}} - \theta_{\text{meas}})$ turns every actuator on the body into a tactile sensor (proprioceptor) (noting that this approximation neglects internal D-terms, back-EMF, and torque saturation). Dividing by the allowable yield limit $\tau_{\text{yield}}$ produces the dimensionless contact penalty $e_{\text{contact}} = \frac{|\hat{\tau}{\text{ext}}|}{\tau{\text{yield}}}$.
• [Failure Conditions (Domain of Validity)]: A disturbance observer outputs every deviation from the nominal model as $\hat{\tau}_{\text{ext}}$. Consequently, identification errors in inertia $J$ or damping $D$, gear static friction, backlash, and changes in grasped payload mass are all misdetected as "external contact." Moreover, setting $\tau_f$ too small amplifies velocity noise, while setting it too large delays collision detection.
• [Prescription]: Always include a deadband (the smoothstep lower threshold $c_{\text{touch}}$ in Chapter 7) to absorb modeling inaccuracies, and tune $\tau_f$ to balance structural stiffness against required collision detection latency.

5.4 Dynamic Auto-Calibration of Stride Length and Speed via LiDAR Range Difference and IMU Peaks (Stride Learning)

In walking robots and wearable assistive devices, actual stride length and walking speed vary continuously due to shoe sole slip, terrain slope, and wearer fatigue. To calibrate these on-device without expensive motion-capture systems, we fuse forward LiDAR range $d(t)$ with IMU vertical acceleration $a_z(t)$ (in units of $[g]$).
• [Theory]: Lock the calibration window start time $t_0$ and initial reference distance $d(t_0)$. Once at least window duration $T_{\text{win}}$ (e.g., $1.0,\text{s}$) has elapsed at $t_1 = t_0 + \Delta t_{\text{calib}}$ ($\Delta t_{\text{calib}} \ge T_{\text{win}}$), measure the approach distance $\Delta d = d(t_0) - d(t_1)$. Simultaneously, count the number of steps $N_{\text{peak}}$ as the number of rising-edge transitions (inactive-to-active crossings) where $\vert{}a_z(t) - 1.0\vert{} > a_{\text{th}}$ inside the window:
$$v_{\text{raw}} = \frac{\Delta d}{\Delta t_{\text{calib}}}, \qquad L_{\text{stride, raw}} = \frac{\Delta d}{N_{\text{peak}}} \quad (N_{\text{peak}} \ge 1)$$
Clamp outliers to physical bounds and update smoothly using an Exponential Moving Average (EMA, smoothing factor $\beta \in (0, 1)$, e.g., $\beta = 0.3$):
$$v_t = (1 - \beta)v_{t-1} + \beta,\operatorname{clip}(v_{\text{raw}},; 0,; v_{\text{phys-max}})$$
$$L_{\text{stride}, t} = (1 - \beta)L_{\text{stride}, t-1} + \beta,\operatorname{clip}(L_{\text{stride, raw}},; L_{\min},; L_{\max})$$
Normalizing $v_t$ and $L_{\text{stride}, t}$ by nominal references $v_{\text{ref}}, L_{\text{ref}}$ plugs directly into the lateral slip width factors ($\hat{v}, \hat{L}$) in Section 4.2, speed-scaled repulsion in Section 4.3, and the per-step cap max_step in Section 4.4.
• [Failure Conditions (Domain of Validity)]:
	1. The Per-Packet Reference Overwrite Trap: Overwriting d(t_0) with the latest reading d(t) on every incoming packet mid-window causes $\Delta d$ computed 1 second later to measure only the final single packet (tens of milliseconds) rather than the full 1-second travel, underestimating speed and stride length by orders of magnitude (a classic bug encountered in the author's own initial prototype code).
	2. Multi-Counting Foot-Strike Impacts (Double Counting): Simply summing every sample where $|a_z - 1.0| > a_{\text{th}}$ counts a single foot strike lasting 3–5 samples as 3–5 steps, shrinking estimated stride length to a fraction of its true value.
	3. Assumption Breakdown Under Moving Obstacles or Turning: LiDAR range change matches self-displacement only when approaching a stationary object straight ahead. If an oncoming pedestrian approaches or the robot turns, $\Delta d$ decouples from self-stride.
	4. Division by Zero ($N_{\text{peak}} = 0$): Standing still or ultra-smooth gliding yields zero detected peaks.
• [Prescription]: Lock reference distance $d(t_0)$ once at window start and never overwrite it until window completion or reset. Count steps strictly via rising-edge detection (with hysteresis if needed), and accept calibration windows only when passing angular rate gating ($\vert{}\omega_z\vert{} < \omega_{\text{gate}}$), plausibility bounds (e.g., $0.05,\text{m} < \Delta d < 1.5,\text{m}$), and object class checks (pause updates if person).

5.5 Chapter 5 Accompanying Verification Code (Pure NumPy)

```python
import numpy as np
np.random.seed(123)
steps, dt = 400, 0.01
t = np.arange(steps) * dt
theta_true = 0.3 * np.sin(1.5 * t)
omega_true = 0.45 * np.cos(1.5 * t)
tau_ext_true = np.where(t >= 2.0, 4.5, 0.0)
omega_gyro = omega_true + 0.15 + np.random.normal(0, 0.02, steps)
theta_acc = theta_true + np.random.normal(0, 0.18, steps)
theta_acc[::15] += 2.5  # Spike outliers
J, D, Kt, tau_f = 0.05, 0.1, 1.0, 0.08
alpha_true = -0.675 * np.sin(1.5 * t)
current_meas = (J * alpha_true + D * omega_true + tau_ext_true) / Kt + np.random.normal(0, 0.15, steps)
theta_gyro_only, theta_comp, tau_est = np.zeros(steps), np.zeros(steps), np.zeros(steps)
buf = [theta_acc[0]] * 3
alpha_cf, alpha_dob = 0.96, tau_f / (tau_f + dt)
lpf_t = Kt * current_meas[0] - D * omega_gyro[0]
lpf_v = omega_gyro[0]
for i in range(1, steps):
theta_gyro_only[i] = theta_gyro_only[i-1] + omega_gyro[i] * dt
buf.pop(0); buf.append(theta_acc[i])
theta_comp[i] = alpha_cf * (theta_comp[i-1] + omega_gyro[i] * dt) + (1 - alpha_cf) * np.median(buf)
lpf_t = alpha_dob * lpf_t + (1 - alpha_dob) * (Kt * current_meas[i] - D * omega_gyro[i])
lpf_v = alpha_dob * lpf_v + (1 - alpha_dob) * omega_gyro[i]
tau_est[i] = lpf_t - (J / tau_f) * (omega_gyro[i] - lpf_v)
print("=== 5.1-5.3 Complementary Filter, Disturbance Observer & Latency Compensation ===")
print(f"t={t[-1]:.2f}s True: {theta_true[-1]:+.4f} | Gyro-only: {theta_gyro_only[-1]:+.4f} | Comp+Median: {theta_comp[-1]:+.4f}")
print(f"t={t[300]:.2f}s True ext torque: {tau_ext_true[300]:.2f} Nm | DOB estimate: {tau_est[300]:.2f} Nm")
idx, delay_steps, T_max = 200, 15, 0.20
theta_cam_delayed = theta_true[idx - delay_steps]
theta_pred = theta_cam_delayed + omega_true[idx] * min(delay_steps * dt, T_max)
print(f"t={t[idx]:.2f}s True: {theta_true[idx]:+.4f} | Raw delayed: {theta_cam_delayed:+.4f} (err {abs(theta_cam_delayed - theta_true[idx]):.4f}) "
f"| Taylor pred: {theta_pred:+.4f} (err {abs(theta_pred - theta_true[idx]):.4f})")
print("\n=== 5.4 Stride Learning (Fixed Window & Edge Detection vs. Packet Overwrite & Double-Counting) ===")
dt_w, n_w = 0.05, 80  # 20 Hz, 4.0 s
v_true = 0.60         # True speed: 0.60 m/s
step_period = 13      # 13 * 0.05 = 0.65 s period -> true stride: 0.39 m
true_stride = v_true * (step_period * dt_w)
dist_series = 10.0 - v_true * (np.arange(n_w) * dt_w)
acc_z_series = np.array([1.5 if (k % step_period) in (4, 5, 6) else 1.0 for k in range(n_w)])
def run_stride_calib(fix_window=True, edge_detect=True):
d_ref, t_ref = -1.0, 0.0
peaks, in_peak = 0, False
speed_est, stride_est = 0.0, 0.20
for k in range(n_w):
tk, dk, az = k * dt_w, dist_series[k], acc_z_series[k]
is_p = abs(az - 1.0) > 0.3
if edge_detect:
if is_p and not in_peak:
peaks += 1
in_peak = is_p
else:
if is_p:
peaks += 1
if d_ref < 0.0:
d_ref, t_ref, peaks = dk, tk, 0
else:
if tk - t_ref >= 1.0:
dd = d_ref - dk
if 0.01 < dd < 1.5 and peaks > 0:
speed_est = 0.7 * speed_est + 0.3 * (dd / (tk - t_ref)) if speed_est > 0 else (dd / (tk - t_ref))
stride_est = 0.7 * stride_est + 0.3 * np.clip(dd / peaks, 0.05, 0.80)
d_ref, t_ref, peaks = dk, tk, 0
elif not fix_window:
d_ref = dk  # Bug reproduction: overwrite reference distance on every packet
return speed_est, stride_est
v_bug, l_bug = run_stride_calib(fix_window=False, edge_detect=False)
v_ok, l_ok = run_stride_calib(fix_window=True, edge_detect=True)
print(f"Ground Truth    : speed={v_true:.2f} m/s, stride={true_stride:.3f} m")
print(f"[Buggy Version] : speed={v_bug:.3f} m/s, stride={l_bug:.3f} m  <-- Severely underestimated!")
print(f"[Fixed (Rev1)]  : speed={v_ok:.3f} m/s, stride={l_ok:.3f} m  <-- Converges near ground truth")
```
# Chapter 6: The Limits of Probability Theory and AI (Out-of-Distribution): How to Protect "Single-Shot Reality"

In modern engineering, designs where deep learning, reinforcement learning, or large Vision-Language-Action (VLA) models directly output control commands $\mathbf{u}_{\text{AI}}$ are becoming increasingly common. In this chapter, we expose the mathematical inevitability with which probabilistic models break down in the physical world, and establish the design philosophy of a **Deterministic Safety Cage** that binds AI 100% from the outside.

## 6.1 Why "On-Average Accurate AI" Causes Accidents in the Field (The Trap of the Law of Large Numbers)

A machine learning model $\pi_\theta(\mathbf{s})$ is designed to minimize expected loss (expected risk) over its training distribution $P_{\text{train}}(\mathbf{s})$ ($\min_\theta \mathbb{E}_{\mathbf{s} \sim P_{\text{train}}}[\mathcal{L}(\pi_\theta(\mathbf{s}))]$; in practice, minimizing empirical risk $\frac{1}{M}\sum_{j=1}^M \mathcal{L}(\pi_\theta(\mathbf{s}_j))$ over a finite dataset of $M$ training samples).

* **[Theory]**: Using an AI policy that achieves a $99.99\%$ success rate across millions of simulations and training episodes enables far more flexible environmental adaptation than hand-crafted rules.
* **[Proof of Failure Conditions (Domain of Validity)]**:
  1. **Extrapolation Runaway Under Out-of-Distribution (OOD) Inputs**: While a neural network performs smooth interpolation inside the support of its training data $\operatorname{supp}(P_{\text{train}})$, the instant it encounters an unseen real-world input $\mathbf{s}_{\text{ood}} \notin \operatorname{supp}(P_{\text{train}})$—such as camera whiteout from backlighting, an oil slick on the floor, or sudden component breakage—an unbounded output layer can emit baseless extreme spikes or `NaN`, and even bounded activations like `tanh` can output saturated full-scale commands in the exact wrong direction with high confidence, causing runaway behavior.
  2. **Mismatch Between "Single-Shot Reality" and Expected Value**: Probability theory (the Law of Large Numbers) guarantees average success rates as the number of trials $N \to \infty$. However, for the robot, medical device, or vehicle right in front of you, real-world operation is always an unrepeatable **$N = 1$ trial**. Even under a simple independent-failure model where the probability of a fatal error on any single step is just $p = 10^{-4}$ ($0.01\%$), operating at $100\,\text{Hz}$ for $T = 36{,}000$ steps (merely 6 minutes) reduces the probability of finishing accident-free to:

$$(1 - 10^{-4})^{36000} \approx e^{-3.6} \approx 2.7\%$$

In other words, an accident will occur with overwhelming probability ($97.3\%$).
* **[Prescription]**: Instead of trying to push an AI's internal success rate marginally higher from $99.99\%$, place a deterministic safety cage in series outside the AI's output, as detailed in the next section (6.2).

## 6.2 Prescription: Do Not Fix the Inside of the AI—Enclose the Outside in a "Deterministic Algebraic Cage"

No matter how much data you add or how many times you retrain the interior of an AI black box, deterministic zero-accident guarantees against unseen OOD inputs are impossible in principle. Therefore, the proper architecture takes the following structure:

1. Define the AI's output $\mathbf{u}_{\text{AI}}$ and conversational/deliberative threads (*System 2*) as **Untrusted Proposals**.
2. Place a deterministic projection operator (**Safety Cage**) $\mathcal{C}(\mathbf{u}_{\text{AI}}, \mathbf{e}_{\text{risk}})$ in series outside them, taking as input the dimensionless risk penalty vector $\mathbf{e}_{\text{risk}} \in [0, 1]^n$ refined in Chapter 5 (contact load, joint limit proximity, fault severity, temperature). Furthermore, upon receiving a critical hazard cue via audio or vision ("Stop!" or a large oncoming object), immediately kill any conversational output and preempt with a halt command (**Interrupt**).
3. Even when the input $\mathbf{u}_{\text{AI}}$ contains `NaN`, `Inf`, or extreme anomalous commands, the cage $\mathcal{C}$ relies purely on algebraic operations—explicitly targeted sanitization (`np.nan_to_num(u, nan=0.0, posinf=0.0, neginf=0.0)`; *note: by default, `np.nan_to_num` maps `posinf` to the maximum finite floating-point number rather than zero, so explicit replacement values are essential*), smoothstep masks, CCD ray-casting, and $L_2$ norm clipping—to guarantee 100% deterministically that the final command output $\mathbf{u}_{\text{out}}$ always belongs to the physical safe set $\mathcal{S}_{\text{safe}}$.

* **[Failure Conditions (Domain of Validity)]**:
  1. **Stuck-At Faults in Sensors or Limit Switches**: While the safety cage $\mathcal{C}$ itself is deterministic, if the sensors or physical limit switches generating its input $\mathbf{e}_{\text{risk}}$ fail completely (stuck-at fault), the cage cannot perceive the danger.
  2. **Gap Between Command Safety and Physical State Safety (Inertia and Braking Distance)**: Even if the cage outputs $\mathbf{u}_{\text{out}} = \mathbf{0}$ so the *command* is safe, if the body retains velocity $v$ (kinetic energy $\frac{1}{2}mv^2$), it will continue advancing through its physical braking distance $d_{\text{brake}} = \frac{v^2}{2a_{\max}}$ (plus coasting distance during control delay $v T_{\text{delay}}$) before stopping under maximum deceleration $a_{\max}$.
* **[Prescription]**: Always place an independent hardware Emergency Stop circuit (E-Stop) and mechanical hard stops outside the software cage. In addition, define safety boundaries not at the point where a stop command is issued, but as pre-deceleration and protective zones buffered ahead by the sum of braking distance and delay coasting distance.
# Chapter 7: Algebraic Structure of the Deterministic Safety Cage: Two-Layer Separated Dynamic Masking and Fault Redistribution

In this chapter, we construct the concrete algebraic structure of the "Safety Cage $\mathcal{C}$" defined in Chapter 6, completely eliminating spaghetti code caused by conventional `if-else` conditional branches. Furthermore, we derive two-layer separated masking that allows self-defense (overheating, overcurrent, joint limits) and physical human contact (hugging, assistive care) to coexist without conflict, along with load redistribution that allows a robot to keep walking while dragging a broken leg.

## 7.1 Proof of Breakdown in `if-else` Branching and Rigorous Derivation of Smoothstep Masks

### 7.1.1 Proof of Discontinuity and Infinite Acceleration

* **[Theory]**: An `if-else` statement that switches commands at threshold $x_{\text{th}}$ can be written using the Heaviside step function $H(x)$ as $\mathbf{u}(x) = \mathbf{u}_A + (\mathbf{u}_B - \mathbf{u}_A)H(x_{\text{th}} - x)$, switching into another mode the moment the state enters the danger zone.
* **[Failure Conditions (Domain of Validity)]**: Because left and right limits do not match at the boundary $x = x_{\text{th}}$, the time derivative (acceleration/jerk) becomes a Dirac delta function $\Delta\mathbf{u}\,\delta(t - t_{\text{th}}) \to \infty$, inflicting infinite shock loads on gears and motors. Moreover, whenever sensor noise $\eta(t)$ is present, the system rapidly flips back and forth at every control cycle near the boundary (**chattering**).
* **[Prescription]**: Abolish discontinuous `if-else` switching and blend commands smoothly using the continuous mask function (Smoothstep) derived below.

### 7.1.2 Derivation of Cubic Hermite Interpolation (Smoothstep) via Simultaneous Equations

We derive a mask function that equals strictly $0$ and $1$ outside the transition interval $[a, b]$ ($a < b$), and is continuous in both value and first derivative ($C^1$ class) at the boundaries $x = a, b$. For the normalized variable $t = \operatorname{clip}\left(\frac{x - a}{b - a},\; 0,\; 1\right)$, solve for a cubic polynomial $f(t) = c_3 t^3 + c_2 t^2 + c_1 t + c_0$ satisfying boundary conditions $f(0) = 0, \; f(1) = 1, \; f'(0) = 0, \; f'(1) = 0$:

1. $f(0) = 0 \implies c_0 = 0$
2. $f'(t) = 3c_3 t^2 + 2c_2 t + c_1$, so $f'(0) = 0 \implies c_1 = 0$
3. $f(1) = c_3 + c_2 = 1 \implies c_2 = 1 - c_3$
4. $f'(1) = 3c_3 + 2(1 - c_3) = c_3 + 2 = 0 \implies c_3 = -2, \; c_2 = 3$

Thus, the unique mask function whose derivative lands smoothly at zero on both boundaries is determined:

$$S(x; a, b) = \begin{cases} 0 & (x \le a) \\ 3t^2 - 2t^3 \quad \left(t = \dfrac{x - a}{b - a}\right) & (a < x < b) \\ 1 & (x \ge b) \end{cases}$$

The maximum of its derivative $S'(x) = \frac{6t(1-t)}{b-a}$ is bounded at $\frac{3}{2(b-a)}$ (attained at $t = \frac{1}{2}$), and ensuring a transition width $b - a \ge 4\sigma_{\text{noise}}$ dramatically suppresses boundary chattering (*note: in Part 3, Section 8.3.1, without relying on calculus, we prove via algebraic factoring and completing the square alone that $|S(x_2; a, b) - S(x_1; a, b)| \le \frac{3}{2(b-a)}|x_2 - x_1|$ holds across arbitrary finite jumps spanning the boundaries, linking directly to the closed-loop Small-Gain stability condition*).

* **[Failure Conditions (Domain of Validity)]**:
  1. **Second-Derivative Discontinuity ($C^1$ Class Limit)**: Since $f''(t) = 6 - 12t$, the second derivative jumps discontinuously at the endpoints: $f''(0^+) = +6$ (while $0$ outside) and $f''(1^-) = -6$ (while $0$ outside). Thus, while position and velocity are continuous, step changes in torque rate (jerk) remain.
  2. **Interval Collapse ($a \ge b$)**: If the denominator $b - a \le 0$, division by zero or gradient sign inversion occurs.
  3. **Re-Chattering from Noise Tails**: The transition width $b - a \ge 4\sigma_{\text{noise}}$ covers $\pm 2\sigma$ (approx. $95.4\%$) under a Gaussian distribution; extreme outliers or non-Gaussian disturbance spikes spanning the entire interval will still cause mask oscillation.
* **[Prescription]**: For precision mechanisms requiring smoother $C^2$ continuity, use the quintic polynomial (Smootherstep: $6t^5 - 15t^4 + 10t^3$). In implementation, always guard against $b \le a$ (e.g., `np.maximum(b - a, 1e-12)`) and place Chapter 5's median filter upstream to strip outlier spikes.

---

## 7.2 Two-Layer Separated Continuous Dynamic Masking via Hadamard Product and Hug Compliance

### 7.2.1 Separating the Self-Defense Mask $M_{\text{injury}}$ and Contact Mask $M_{\text{contact}}$

In conventional single-mask anomaly avoidance, during intimate interactions such as hugging or physical assistance, gentle contact with a person is misidentified as "collision / imminent injury," causing the robot to pull its arms away. To solve this, we introduce independent normalized variables for each joint $j$: anomaly severity $p_{j,t} \in [0, 1]$ (overheating, overcurrent, joint limit proximity) and normalized human contact pressure $c_{j,t} \in [0, 1]$ ($c_{j,t} = |\hat{\tau}_{\text{ext}, j}| / \tau_{\text{yield}}$), governed by two layers of continuous masks:

* **Self-Defense Mask (Outer Layer, Highest Priority)**: $M_{\text{injury}}(p_{j,t}) = S(p_{j,t};\; p_{\text{warn}},\; 1.0) \in [0, 1]$ (cooperative form $m_{\text{hard}, j} = 1 - M_{\text{injury}}(p_{j,t})$). Reaches strictly $1$ at the hazard ceiling $p_{j,t} \ge 1.0$.
* **Contact Mask (Inner Layer, Soft)**: $M_{\text{contact}}(c_{j,t}) = S(c_{j,t};\; c_{\text{touch}},\; c_{\max}) \in [0, 1]$ (cooperative form $m_{\text{soft}, j} = 1 - M_{\text{contact}}(c_{j,t})$).

**1. Two-Layer Blending in Policy Weight Space and Proof of Conservation Law**

Define the blending weight $w_{i,j}$ on joint $j$ across multiple motion policies (nominal behavior $\operatorname{Softmax}(\mathbf{e}_t)_i$, yielding/hug behavior $\delta_{i,\text{hug}}$, and emergency safe behavior $\delta_{i,\text{safe}}$) as:

$$w_{i,j}(\mathbf{e}_t, p_{j,t}, c_{j,t}) = \left(1 - M_{\text{injury}}(p_{j,t})\right)\left[\operatorname{Softmax}(\mathbf{e}_t)_i\left(1 - M_{\text{contact}}(c_{j,t})\right) + \delta_{i,\text{hug}}\,M_{\text{contact}}(c_{j,t})\right] + \delta_{i,\text{safe}}\,M_{\text{injury}}(p_{j,t})$$

Since $\sum_i \operatorname{Softmax}(\mathbf{e}_t)_i = 1$, $\sum_i \delta_{i,\text{hug}} = 1$, $\sum_i \delta_{i,\text{safe}} = 1$, and $M_{\text{injury}}, M_{\text{contact}} \in [0, 1]$, the sum of weights on every joint $j$ is strictly conserved at $1$ at all times:

$$\begin{aligned} \sum_i w_{i,j} &= (1 - M_{\text{injury}})\left[1\cdot(1 - M_{\text{contact}}) + 1\cdot M_{\text{contact}}\right] + 1\cdot M_{\text{injury}} \\ &= (1 - M_{\text{injury}})\cdot 1 + M_{\text{injury}} = 1 \end{aligned}$$

Moreover, since each $w_{i,j} \in [0, 1]$, the final joint command $\mathbf{u}_t = \sum_i (\mathbf{w}_i \odot \pi_i(\mathbf{s}_t))$ (via Hadamard element-wise product) is guaranteed per component to stay strictly between the minimum and maximum of the constituent policy outputs (**component-wise convex combination $L_\infty$ bound invariance**). Furthermore, whenever $p_{j,t} \ge 1.0$, $M_{\text{injury}} = 1$ unconditionally crushes all other weights to $0$ and forces $w_{i,j} = \delta_{i,\text{safe}}$ (**Veto Power**).

**2. Equivalent Expression in Command Space and One-Way Guarding**

When directly blending a Layer-1 proposed command $\mathbf{u}_{\text{prop}}$ with a compliance/yielding command $\mathbf{u}_{\text{comp}}$, the exact same structure applies:

$$\mathbf{u}_{\text{layer1}} = (\mathbf{1} - \mathbf{M}_{\text{contact}}) \odot \mathbf{u}_{\text{prop}} + \mathbf{M}_{\text{contact}} \odot \mathbf{u}_{\text{comp}}$$

$$\mathbf{u}_{\text{out}} = (\mathbf{1} - \mathbf{M}_{\text{injury}}) \odot \mathbf{u}_{\text{layer1}} = \mathbf{m}_{\text{hard}} \odot \mathbf{u}_{\text{layer1}}$$

*Note: In implementation, for joint limits, block only commands moving toward the limit (the hazardous direction) while restoring the mask to $1$ for commands moving away from the limit (the recovery direction) so escape is never impeded—deploying this **one-way guard** symmetrically at both upper and lower joint limits.*

### 7.2.2 Compliance Correction of Target Radius $R_{\text{target}}$ in *Tanden* Spherical Coordinates

Corresponding to the augmented Lyapunov function $V_{\text{hug}}$ in the Part 1 Addendum `[Reference]`, during hugging or assistive contact, we let the contact mask $M_{\text{contact}}(c_t)$ modulate the *Tanden*-referenced target radius $R_{\text{mlp}}$ output by `TinyMLP` so as to maintain an ideal contact pressure $c_{\text{ideal}}$ (e.g., normalized equivalent of $300\text{–}500\,\text{g}$):

$$R_{\text{target}} = \operatorname{clip}\left(R_{\text{mlp}} - k_{\text{soft}}\,M_{\text{contact}}(c_t)\,(c_t - c_{\text{ideal}}),\; R_{\text{inner-min}},\; R_{\max\text{-reach}}\right)$$

When the person inhales and contact pressure $c_t$ rises above $c_{\text{ideal}}$, the arms gently yield by a few millimeters; when they exhale and $c_t$ drops, the arms softly embrace them. Simultaneously, the lower bound $R_{\text{inner-min}}$ prevents self-collision with the robot's own torso, while the upper bound $R_{\max\text{-reach}} < L_1 + L_2 - \epsilon$ strictly prevents triangle-inequality violation in the Law of Cosines (full-extension singularity / `NaN`).

* **[Failure Conditions (Domain of Validity)]**:
  1. **Full-Extension Breakdown from Missing Upper Clip on $R_{\text{target}}$**: If only the lower bound $R_{\text{inner-min}}$ is enforced, the moment the person steps back or the pressure sensor sticks at $0$ ($c_t \ll c_{\text{ideal}}$), the target radius exceeds link length $L_1 + L_2$, causing `arccos` to output `NaN`.
コードは注意してご使用ください。
2. Bouncing Oscillation from Excessive Compliance Gain: Letting $k_{\text{env}}$ denote the stiffness of the human chest, if the effective single-step loop gain $k_{\text{soft}} k_{\text{env}} \Delta t$ reaches $2$ or higher (Part 1, Section 2.2), push-back and pull-in oscillate, causing the robot to pat/tap the person rapidly.
3. Model Error in Yielding Command $\mathbf{u}_{\text{comp}}$ & Unchecked Lower Limit: If gravity compensation is off due to payload changes, an arm can drop under its own weight the instant contact triggers. Likewise, monitoring only the upper joint limit leaves runaway toward the lower limit $\theta_{\min}$ unguarded.
4. $L_2$ Norm Expansion Under Component-Wise Masking (When Total Thrust Is Capped): While independent per-joint limits are unaffected, in systems requiring a circular $L_2$ cap on the full vector (Section 4.4), component-wise masking can inflate the $L_2$ norm by up to $\sqrt{n}$.
• [Prescription]: Always enforce double clipping (both upper and lower bounds) on $R_{\text{target}}$, keep $k_{\text{soft}}$ within $0 < k_{\text{soft}} k_{\text{env}} \Delta t < 2$ (comfortably below $1$), include viscous damping or drop-speed clipping inside $\mathbf{u}_{\text{comp}}$, and place a final $L_2$ limiter at the output stage whenever total thrust or power is bounded.

7.3 Applied Proof: Walking While Dragging a Broken Leg (Load Redistribution via Health Mask $\mathbf{h}$)

From each joint $i \in {1, \dots, n}$'s dimensionless tracking error penalty $e_{\text{err}, i}$ and overheating penalty $e_{\text{temp}, i}$, define the physical health mask $\mathbf{h} \in [0, 1]^n$:
$$h_i = \left(1 - S(e_{\text{err}, i};; 0.25,; 1.0)\right) \cdot \left(1 - S(e_{\text{temp}, i};; 0.75,; 1.0)\right)$$
Multiplying the nominal load-sharing ratio vector $\mathbf{w}0$ ($\sum{i=1}^n w_{0, i} = 1$) element-wise by $\mathbf{h}$ and normalizing (masked normalization) yields the dynamic load redistribution vector $\mathbf{w}_{\text{active}}$:
$$\mathbf{w}_{\text{active}} = \frac{\mathbf{h} \odot \mathbf{w}_0}{\mathbf{1}^T(\mathbf{h} \odot \mathbf{w}0) + \epsilon} = \frac{\mathbf{h} \odot \mathbf{w}0}{\sum{j=1}^n h_j w{0, j} + \epsilon}$$
• [Proof of Conservation Law]: When joint $k$ fails and $h_k \to 0$, its command drops to $u_{\text{out}, k} = w_{\text{active}, k} F_{\text{req}} \to 0$, transitioning the damaged leg into a passive limp state (dragging along the ground). Simultaneously, the total output across the remaining healthy legs $S_{\text{alive}} = {i \mid h_i > 0}$ satisfies:
$$\sum_{i \in S_{\text{alive}}} u_{\text{out}, i} = F_{\text{req}} \frac{\sum_{i \in S_{\text{alive}}} h_i w_{0, i}}{\sum_{j=1}^n h_j w_{0, j} + \epsilon} \approx F_{\text{req}}$$
automatically redistributing the propulsion and body-support load carried by the broken leg onto the healthy legs with zero conditional branches and zero retraining.
• [Failure Conditions (Domain of Validity)]:
	1. Breakdown of Conservation Law via Torque Saturation on Healthy Legs: If the redistributed load $w_{\text{active}, i} F_{\text{req}}$ exceeds the physical torque limit $F_{\max}$ of a healthy leg, outer clipping engages so $\sum u_{\text{out}, i} < F_{\text{req}}$; the robot gracefully slows down or halts rather than burning out its remaining actuators.
	2. Cascading Overheat on Healthy Legs: Concentrating single-leg loads onto the healthy leg pushes it above continuous rated torque, eventually driving it into thermal protection over time.
	3. Simultaneous Total Failure ($\sum h_j w_{0, j} = 0$): The small denominator term $\epsilon > 0$ prevents division by zero, bringing all actuator outputs smoothly to zero (safe limp stop).
• [Prescription]: Run thermal monitoring ($e_{\text{temp}, i}$) continuously on the healthy legs as well, and progressively reduce mission demand $F_{\text{req}}$ under sustained overload (Graceful Degradation).

7.4 Chapter 7 Accompanying Verification Code (Two-Layer Masks, Conservation Law, R_target Guard, Fault Redistribution — Pure NumPy)

```python
import numpy as np
def smoothstep(x, a, b):
t = np.clip((x - a) / np.maximum(b - a, 1e-12), 0.0, 1.0)
return t * t * (3.0 - 2.0 * t)
print("=== 7.1 & 7.2 if-else Chattering Breakdown vs. Two-Layer Dynamic Masking ===")
np.random.seed(42)
def run_joint_safety(use_mask=False):
theta = np.array([0.0, 1.35])
u_task, u_comp = np.array([1.0, 0.8]), np.array([-0.1, 0.0])
theta_max = np.array([2.0, 1.50])
# Note: This check tests the upper limit only. On real hardware, add a symmetric one-way guard for theta_min
tau_yield = 6.0  # Allowable contact torque ceiling [Nm]
vel_hist, max_accel, chatter_accel, violated = [], 0.0, 0.0, False
for s in range(200):
base_tau = 0.5 + 4.6 * np.clip((s - 40) / 20.0, 0.0, 1.0)
tau_ext = np.array([base_tau + np.random.normal(0, 0.3), 0.2])
theta_obs = theta + np.random.normal(0, 0.005, size=2)
if not use_mask:
u_out = u_task.copy()
if abs(tau_ext[0]) > 5.0: u_out[0] = u_comp[0]
if theta_obs[1] >= theta_max[1]: u_out[1] = 0.0
else:
e_contact = np.abs(tau_ext) / tau_yield
e_limit = theta_obs / theta_max
m_contact = smoothstep(e_contact, 4.0 / tau_yield, 1.0)
m_soft = 1.0 - m_contact
u_l1 = m_soft * u_task + m_contact * u_comp
m_injury = np.where(u_l1 > 0, smoothstep(e_limit, 0.85, 1.0), 0.0)
u_out = (1.0 - m_injury) * u_l1
if vel_hist:
acc = np.max(np.abs(u_out - vel_hist[-1])) / 0.01
max_accel = max(max_accel, acc)
if s >= 60:
chatter_accel = max(chatter_accel, acc)
vel_hist.append(u_out.copy())
theta += u_out * 0.01
if np.any(theta > theta_max + 1e-4): violated = True
return round(max_accel, 1), round(chatter_accel, 1), violated, np.round(theta, 4)
print("[Legacy if-else]   (peak accel, steady chatter accel, limit violated, final angle):", run_joint_safety(False))
print("[2-Layer Masking]  (peak accel, steady chatter accel, limit violated, final angle):", run_joint_safety(True))
print("\n=== 7.2 Policy Weight Conservation Law & Hug R_target Double-Clip Verification ===")
base_w = np.array([0.5, 0.3, 0.2])  # Simulated Softmax output (sum = 1.0)
delta_hug = np.array([0.0, 1.0, 0.0])
delta_safe = np.array([0.0, 0.0, 1.0])
for p_val, c_val in [(0.0, 0.0), (0.0, 0.6), (0.9, 0.6), (1.0, 0.6)]:
mi = smoothstep(p_val, 0.8, 1.0)
mc = smoothstep(c_val, 0.2, 0.8)
w = (1.0 - mi) * (base_w * (1.0 - mc) + delta_hug * mc) + delta_safe * mi
print(f"Anomaly p={p_val:.1f}, contact c={c_val:.1f} -> weights={np.round(w, 3)} | sum={np.sum(w):.3f}")
L1, L2, eps = 0.35, 0.35, 0.02
R_inner_min, R_max_reach = 0.30, L1 + L2 - eps  # 0.68 m
for R_mlp, c_t in [(0.75, 0.0), (0.62, 0.9), (0.62, 2.0)]:
mc = smoothstep(c_t, 0.2, 0.8)
R_target = np.clip(R_mlp - 0.25 * mc * (c_t - 0.4), R_inner_min, R_max_reach)
print(f"R_mlp={R_mlp:.2f}m, pressure c_t={c_t:.1f} -> R_target={R_target:.3f}m (safe zone [{R_inner_min:.2f}, {R_max_reach:.2f}])")
print("\n=== 7.3 Walking While Dragging a Broken Leg (Load Redistribution via Health Mask) ===")
def simulate_limping_walk(use_health_mask=False):
pos_x, vel_x = 0.0, 0.0
dt, F_req, w0, F_max_leg = 0.05, 100.0, np.array([0.5, 0.5]), 95.0
err_max, temp_max = 1.0, 85.0
tracking_err, motor_temp = np.array([0.0, 0.0]), np.array([40.0, 40.0])
for s in range(160):
if s >= 40:
tracking_err[0] = 1.0
if not use_health_mask:
motor_temp[0] += 1.2
if not use_health_mask:
if motor_temp[0] > temp_max:
return f"Step {s:3d}: Left leg motor burned out (thermal shutdown)! Distance: {pos_x:.2f}m"
f_cmd = w0 * F_req
f_actual = np.array([f_cmd[0] * 0.2 if s >= 40 else f_cmd[0], f_cmd[1]])
else:
# Note: This simplified model omits temperature rise on the healthy (right) leg,
# though F_max_leg=95N saturates at 1.9x the 50N rating; real hardware requires
# thermal monitoring on healthy legs and gradual F_req reduction (Graceful Degradation).
e_err = tracking_err / err_max
e_temp = motor_temp / temp_max
h = (1.0 - smoothstep(e_err, 0.25, 1.0)) * (1.0 - smoothstep(e_temp, 0.75, 1.0))
w_active = (h * w0) / (np.sum(h * w0) + 1e-8)
f_cmd = np.clip(w_active * F_req, 0.0, F_max_leg)
f_actual = np.array([0.0 if s >= 40 else f_cmd[0], f_cmd[1]])
current_drag = 96.0 if s >= 40 else 80.0
vel_x += ((np.sum(f_actual) - current_drag * vel_x) / 40.0) * dt
pos_x += vel_x * dt
return f"160 steps completed: Safely walked while dragging broken leg! Distance: {pos_x:.2f}m (Right leg: {f_actual[1]:.1f}N / Req {F_req:.1f}N)"
print("[Legacy (Equal Split)]       :", simulate_limping_walk(False))
print("[Health-Mask Redistribution] :", simulate_limping_walk(True))
```
title: "Part 3: Surveying the Whole Picture"
free: false
---

(Advanced: $\mathbf{e}$ = Policy Space & Temperament Vector)

In Part 1, we treated $\mathbf{e}$ as physical errors such as distance and angle ($[\text{m}], [\text{rad}]$), and in Part 2, we elevated it to dimensionless composite states and penalties normalized by characteristic scales.

In the final part, Part 3, we climb to the top rung of the Ladder of Abstraction. The variable $\mathbf{e}$ no longer represents individual positions or contact torques; instead, it sublimates into a dimensionless **policy space / temperament vector** governing the overall behavioral tendencies and bodily posture of the system. To avoid any confusion, Part 3 clearly distinguishes between two dimensionless temperament/intent vectors:

* **4D Temperament Profile $\mathbf{e}_{\text{temp}} \in [0, 1]^4$**: Represents *caution*, *curiosity/exploration*, *yielding/flexibility*, and *stubbornness/persistence*, continuously modulating navigation and compliance gains (Sections 8.1–8.2).
* **2D Movement Intent Vector $\mathbf{e}_{\text{intent}} \in \mathbb{R}^2$ ($\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2 < 1$)**: Obtained by normalizing the net force output of Chapter 4's potential field to strip away position scale (corresponding to $\mathbf{e}_t$ in `README.md` of the reference repository), and translated directly into *Tanden* spherical coordinates $(R, \Theta, \Phi)$ (Section 8.3).

Here is one rule you must never forget: **Just as we discarded the kinematic inverse matrix $J^{-1}$ in Chapter 3, do not rely on differentiation (Jacobians or iterative inverse kinematics) in abstract space either.** Differentiation hides "steps at boundaries" and "jumps across discrete ticks," and the more a system gets dragged into coupled multi-axis matrix inversions, the more fragile it becomes. In this book, we guarantee closed-loop stability in regions completely detached from the lifeline of physical units using **component-wise Hadamard-product sensitivity analysis** and the **finite-difference Small-Gain Theorem**.

---

# Chapter 8: Continuous Modulation of Policy Space & "Temperament Vectors," *Tanden* Translation, and the Small-Gain Theorem

## 8.1 The 4 Basis Dimensions of the Temperament Vector and Continuous Modulation Equations

Returning to human observation, even when facing the exact same path or obstacle, human behavior shifts continuously depending on a person's "temperament (caution, curiosity, flexibility, stubbornness)" and their "instantaneous margin (fatigue or urgency)." Implementing this via discrete state machines (`if-else` blocks for "Cautious Mode" vs. "Hurry Mode") causes step jumps in gains across mode boundaries, leading to sudden braking or falls.

In this book, we define the system's behavioral tendency as a dimensionless **Temperament Vector** $\mathbf{e}_{\text{temp}} \in [0, 1]^4$ inside the 4D unit hypercube, continuously modulating the parameters of Chapters 4 and 7:

$$\mathbf{e}_{\text{temp}} = \begin{pmatrix} e_{\text{caution}} \\ e_{\text{curiosity}} \\ e_{\text{yield}} \\ e_{\text{stubborn}} \end{pmatrix} \in [0, 1]^4$$

1. **Caution $e_{\text{caution}} \in [0, 1]$ (Vigilance & Safety-Margin Orientation)**:
   Higher values amplify obstacle repulsion gain $k_r$ and throttle maximum movement speed $v_{\max}$:

$$k_r(\mathbf{e}_{\text{temp}}) = k_{r, 0}(1 + 0.8\,e_{\text{caution}}), \qquad v_{\max}(\mathbf{e}_{\text{temp}}) = v_{\max, 0}(1 - 0.5\,e_{\text{caution}})$$

2. **Curiosity / Exploration $e_{\text{curiosity}} \in [0, 1]$ (Lateral Slip & Detour Orientation)**:
   Higher values increase the lateral slip coefficient $\alpha_{\text{slip}}$, favoring proactive sideways detours over stopping in front of obstacles:

$$\alpha_{\text{slip}}(\mathbf{e}_{\text{temp}}) = \alpha_0(0.5 + 1.5\,e_{\text{curiosity}})$$

3. **Yielding / Flexibility $e_{\text{yield}} \in [0, 1]$ (Soft-Mask Priority Orientation)**:
   Higher values lower the dimensionless contact lower threshold $c_{\text{touch}}$ of Layer 1 (contact mask $M_{\text{contact}} = 1 - m_{\text{soft}}$), yielding force immediately to gentle external contact or proximity:

$$c_{\text{touch}}(\mathbf{e}_{\text{temp}}) = c_{\text{touch}, 0}(1.2 - 0.8\,e_{\text{yield}})$$

4. **Stubbornness / Persistence $e_{\text{stubborn}} \in [0, 1]$ (Forgetting Resistance of Tabu Memory)**:
   Higher values reduce the short-term tabu decay rate $\lambda$ (retaining memory longer) to avoid revisiting failed dead ends; lower values encourage retrying under changing environments:

$$\lambda(\mathbf{e}_{\text{temp}}) = \lambda_0(1.5 - 1.3\,e_{\text{stubborn}})$$

* **[Failure Conditions (Domain of Validity)]**:
  1. **Transition Interval Collapse ($c_{\text{touch}} \ge 1.0$)**: If baseline $c_{\text{touch}, 0} \ge \frac{1}{1.2} \approx 0.833$, then at $e_{\text{yield}} = 0$ (bold/unyielding extreme), $c_{\text{touch}} \ge 1.0$, inverting and collapsing Chapter 7's smoothstep transition interval $[c_{\text{touch}}, 1.0]$.
  2. **Crossing the Divergence Boundary via Combined Modulation**: When $e_{\text{caution}} = 1.0$ ($1.8\times$ $k_r$) and $e_{\text{curiosity}} = 1.0$ ($2.0\times$ $\alpha_{\text{slip}}$) occur simultaneously, the effective lateral slip gain $\alpha_{\text{slip}}\|\mathbf{F}_{\text{rep}}\|_2$ surges by $1.8 \times 2.0 = 3.6\times$, risking saturation pinning or breaching Chapter 2's discretization divergence boundary ($K\Delta t \ge 2$).
  3. **Lower Bound on Forgetting Rate**: Even at $e_{\text{stubborn}} = 1.0$, $\lambda = 0.2\lambda_0 > 0$ (extending retention roughly $5\times$); by itself, it never creates a permanent tabu.
* **[Prescription]**: To guarantee a transition width margin of $4\sigma_e$ against noise standard deviation $\sigma_e$, lock the design ceiling at $c_{\text{touch}, 0} < \frac{1.0 - 4\sigma_e}{1.2}$. Pre-verify Chapter 2's discretization stability under the worst-case combination ($e_{\text{caution}} = e_{\text{curiosity}} = 1.0$), and delegate permanentizing structural dead ends to Chapter 4 Section 4.3's "3 respawns in the same neighborhood promotes to permanent tabu" rule.

---

## 8.2 Four-Tier Classification of Temperament Levels and Continuous Interpolation via Environmental Stress

To let designers intuitively select an initial operating profile in the field while enabling seamless continuous adaptation at runtime, we systematize anchor points of $\mathbf{e}_{\text{temp}}$ into four levels (Level 0 to Level 3):

| Level | Temperament Profile Name | Anchor Vector $\mathbf{e}^{(L)} = (e_{\text{caution}}, e_{\text{curiosity}}, e_{\text{yield}}, e_{\text{stubborn}})^T$ | Physical & Behavioral Characteristics and Applications |
| :--- | :--- | :--- | :--- |
| **Level 0** | Self-Defense / Retreat (Defensive / Turtle) | $(1.0,\; 0.1,\; 1.0,\; 1.0)^T$ | Halves speed and maximizes safety margins. Yields immediately on contact and extends short-term tabu retention ~5x to avoid failed spots longer (never forgets once promoted to permanent tabu). Safest behavior for faults, low battery, or dense crowds. |
| **Level 1** | Cautious / Polite (Cautious / Polite) | $(0.7,\; 0.4,\; 0.8,\; 0.7)^T$ | Standard setting for indoor offices, caregiving/wearable assistance, and close human proximity. Performs smooth avoidance and yielding without startling people. |
| **Level 2** | Balanced / Practical (Balanced / Standard) | $(0.4,\; 0.6,\; 0.5,\; 0.5)^T$ | Baseline balancing arrival efficiency and safety. Standard profile for general autonomous navigation and agricultural transport. |
| **Level 3** | Bold / Explorer (Bold / Explorer) | $(0.1,\; 0.9,\; 0.2,\; 0.3)^T$ | Rough-terrain traversal mode that actively slips through narrow gaps and complex mazes, pushing lightly past branches or tall grass. |

### Convex-Combination Continuous Transition Driven by Environmental Stress $s_{\text{env}}$

At runtime, compute a continuous stress index $s_{\text{env}} \in [0, 1]$ from joint health $\mathbf{h} \in [0, 1]^n$ (Chapter 7, Section 7.3) and obstacle density $\rho_{\text{obs}} \in [0, 1]$, and continuously blend between the nominal level $\mathbf{e}^{(L_{\text{base}})}$ and the self-defense level $\mathbf{e}^{(0)}$ via smoothstep $w_0(s_{\text{env}}) = S(s_{\text{env}};\; s_{\text{low}},\; s_{\text{high}})$ ($\Delta s = s_{\text{high}} - s_{\text{low}} > 0$):

$$s_{\text{env}} = \max\left(1 - \min_i h_i,\; \rho_{\text{obs}}\right)$$

$$\mathbf{e}_{\text{temp}}(s_{\text{env}}) = \left(1 - w_0(s_{\text{env}})\right)\mathbf{e}^{(L_{\text{base}})} + w_0(s_{\text{env}})\mathbf{e}^{(0)}$$

* **[Proof of Hypercube Invariance]**: Since $\mathbf{e}^{(L_{\text{base}})}, \mathbf{e}^{(0)} \in [0, 1]^4$ and $0 \le w_0 \le 1$, their convex combination $\mathbf{e}_{\text{temp}}(s_{\text{env}})$ always remains strictly inside $[0, 1]^4$. Because every modulation equation (Section 8.1) remains strictly positive on $[0, 1]^4$ (given $c_{\text{touch}, 0} < \frac{1}{1.2}$), jumping to negative gains or division by zero is mathematically impossible.
* **[Invariance of Outer Hard Mask]**: No matter how bold a profile (e.g., Level 3) is selected, the temperament vector can modulate only Layer 1 (soft compliance) and navigation gains; it has zero authority over the absolute boundaries of Layer 2 (self-defense mask $M_{\text{injury}}$ / hard safety mask $\mathbf{m}_{\text{hard}}$).
* **[Failure Conditions (Domain of Validity) and Prescription]**:
  1. **Fault Dilution via Mean Health**: Using average health $1 - \bar{h}$ instead of $1 - \min_i h_i$ dilutes a single completely failed leg ($h_1 = 0$) on a quadruped to $\bar{h} = 0.75$ (stress $0.25$), resulting in an incomplete shift toward self-defense. Using $\min_i h_i$ (or a weighted minimum prioritizing critical joints) ensures even a single-joint anomaly drives the system toward Level 0.
コードは注意してご使用ください。
2. Stuck-At Sensor Causing Liveness Drop: If a health or obstacle sensor fails stuck at $s_{\text{env}} = 1.0$, the robot locks into Level 0 (maximum safety)—preserving safety at the cost of reduced operational liveness.

8.3 Continuous Translation from 2D Movement Intent $\mathbf{e}_{\text{intent}}$ to Tanden Spherical Coordinates $(R, \Theta, \Phi)$ and Defensive Convergence

Passing raw net potential force $\mathbf{f}{\text{total}} \in \mathbb{R}^2$ directly into Softmax or posture control causes input saturation whenever the goal is far away. Therefore, define a dimensionless, strictly bounded 2D movement intent vector $\mathbf{e}{\text{intent}}$ (corresponding to $\mathbf{e}_t$ in the reference repository's README.md, in right-handed frame: $+x$ forward, $+y$ left):
$$\mathbf{e}{\text{intent}} = \begin{pmatrix} e_x \ e_y \end{pmatrix} = \frac{\mathbf{f}{\text{total}}}{|\mathbf{f}_{\text{total}}|2 + F_0} \qquad (F_0 > 0,; |\mathbf{e}{\text{intent}}|_2 < 1)$$
Simultaneously, define a threat scalar $s_{\text{threat}} = S(|\mathbf{f}{\text{soft}} + \mathbf{f}{\text{fatal}}|2;; f{\text{low}},; f_{\text{high}}) \in [0, 1]$ ($0$ = calm, $1$ = maximum alert) normalizing total tabu repulsion magnitude via smoothstep.

8.3.1 Three Tanden Coordinate Mapping Rules (Smoothing & Defensive Posture Convergence Guarantee)

Taking the relaxed upright posture as $(R_0, \Theta_0, \Phi_0) = (0.50,\text{m},; 0^\circ,; 0^\circ)$, translate 2D intent directly into 3D bodily posture via the following three algebraic formulas (no matrix inversion, no if-else branching):
1. Azimuth $\Theta$ (Body Heading / Leaning Angle)
$$\Theta = \begin{cases} \operatorname{atan2}(e_y, e_x) & (|\mathbf{e}{\text{intent}}|2 \ge \epsilon\Theta) \ \Theta{t-1} & (|\mathbf{e}_{\text{intent}}|2 < \epsilon\Theta) \end{cases}$$
Strong forward intent ($+e_x$) faces forward ($0^\circ$), left avoidance ($+e_y$) turns positive, and right avoidance ($-e_y$) turns negative. Below threshold $\epsilon_\Theta$ (e.g., $0.05$), hold the previous angle to prevent noise jitter near the origin.
2. Radius $R$ (Stance Reach Extension & Defensive Convergence)
$$R_{\text{nom}} = R_0 + k_R |\mathbf{e}_{\text{intent}}|_2$$
$$R = \operatorname{clip}\left((1 - s_{\text{threat}}),R_{\text{nom}} + s_{\text{threat}},R_{\min},; R_{\min},; R_{\max}\right)$$
Example parameters: $k_R = 0.15,\text{m}$, minimum inner-zone radius $R_{\min} = 0.30,\text{m}$, maximum reachable radius $R_{\max} = 0.70,\text{m}$.
3. Elevation $\Phi$ (Tanden Center-of-Gravity Drop & Corner Smoothing)
$$\Phi_{\text{nom}} = k_{\text{fwd}} e_x - k_{\text{lat}}\left(\sqrt{e_y^2 + \epsilon_\Phi^2} - \epsilon_\Phi\right)$$
$$\Phi = \operatorname{clip}\left((1 - s_{\text{threat}}),\Phi_{\text{nom}} + s_{\text{threat}}(-30^\circ),; -30^\circ,; +15^\circ\right)$$
Example parameters: $k_{\text{fwd}} = 10^\circ$, $k_{\text{lat}} = 20^\circ$, smoothing width $\epsilon_\Phi = 0.05$. Writing the lateral vigilance term as $-k_{\text{lat}}|e_y|$ would create a sharp corner at $e_y = 0$; replacing it with the pseudo-norm $\sqrt{e_y^2 + \epsilon_\Phi^2} - \epsilon_\Phi$ evaluates strictly to $0$ at $e_y = 0$ while remaining smooth everywhere (eliminating hip jitter from micro-sways).

8.3.2 Proof of Failure Conditions and Defensive Convergence (Resolving Early Prototype Contradictions)

• [Theoretical Proof (Convergence Under Maximum Alert)]: In the limit $s_{\text{threat}} \to 1$, $(1 - s_{\text{threat}}) \to 0$, so regardless of the magnitude or direction of $\mathbf{e}{\text{intent}}$, posture converges unconditionally and continuously to:
$$R \to R{\min} = 0.30,\text{m}, \qquad \Phi \to -30.0^\circ$$
(tucking limbs close to the body and lowering the center of gravity into a protective stance). Conversely, under calm conditions ($s_{\text{threat}} = 0$), stronger intent $|\mathbf{e}_{\text{intent}}|_2$ extends $R$ for longer strides and upright posture (around $+10^\circ$).
• [Failure Conditions (Domain of Validity)]:
	1. The Inverse-$R$ Convergence Bug in Early Prototypes: Writing $R = \operatorname{clip}(R_0 + k_R |\mathbf{e}{\text{intent}}|2,; R{\min},; R{\max})$ without threat blending forces $R \ge R_0 = 0.50,\text{m}$ everywhere because $k_R > 0$ and $|\mathbf{e}{\text{intent}}|2 \ge 0$; thus, strong repulsion (large $|\mathbf{e}{\text{intent}}|2$) drives the limbs to fully extended $R{\max} = 0.70,\text{m}$ instead of retracting to $R{\min} = 0.30,\text{m}$ (a classic contradiction found in the author's early notes).
	2. Discontinuity at $\pm\pi$: Turning directly behind jumps between $+180^\circ$ and $-180^\circ$; always wrap angle differences via $\operatorname{atan2}(\sin\Delta\Theta, \cos\Delta\Theta)$ when interpolating or rate-limiting.
	3. Threshold Jitter Around $\epsilon_\Theta$: Noise oscillating across $\epsilon_\Theta$ alternates between updating and holding $\Theta$.
	4. Mismatch with Link Physical Limits: Leaving $R_{\max} \ge L_1 + L_2$ violates Chapter 3 Section 3.2.2's triangle inequality and produces NaN.
• [Prescription]: Always use convex blending with $s_{\text{threat}} \in [0, 1]$ to pull toward the defensive posture, enforce $R_{\max} < L_1 + L_2 - \epsilon$, add hysteresis around $\epsilon_\Theta$ (e.g., release at $0.06$, latch at $0.04$), and compute all angular deltas via $\operatorname{atan2}(\sin\Delta\Theta, \cos\Delta\Theta)$.

8.3.3 Numerical Verification Table (Four Night-Escort Scenarios)


Scenario	Input $\mathbf{e}_{\text{intent}} = (e_x, e_y)$	Threat $s_{\text{threat}}$	$\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2$	Azimuth $\Theta$	Radius $R$	Elevation $\Phi$
A: Straight Escort ($F_0 \to 0$ limit)	$(1.0,; 0.0)$	$0.0$	$1.000$	$0.0^\circ$	$0.65,\text{m}$	$+10.0^\circ$
B: Bicycle from Right $\to$ Evade Left	$(0.2,; +0.8)$	$0.6$	$0.825$	$+76.0^\circ$	$0.43,\text{m}$	$-23.2^\circ$
C: Surrounded & Stuck (Hesitating)	$(-0.05,; +0.05)$	$0.2$	$0.071$	$+135.0^\circ$	$0.47,\text{m}$	$-6.7^\circ$
Extreme: Maximum Alert	Any	$1.0$	Any	Held or heading	$0.30,\text{m}$	$-30.0^\circ$

8.3.3 Numerical Verification Table (Four Night-Escort Scenarios)スプレッドシートにエクスポート

8.4 Safety Guarantees in Unitless Abstract Space: Hadamard-Product Sensitivity Analysis and the Small-Gain Theorem

The variable $\mathbf{e}{\text{temp}}$ has shed the lifeline of physical units ($[\text{m}], [\text{rad}]$). We now prove purely algebraically—without differentiation or matrix inversion— that the closed feedback loop in which environmental stress $s{\text{env}}$ modulates temperament, altering output $\mathbf{u}$, which in turn affects sensor readings and $s_{\text{env}}$, cannot enter self-excited oscillation (hunting).

8.4.1 "Derivative-Free" Global Lipschitz Bound of Smoothstep and Hadamard-Product Sensitivity

Local derivatives lose validity across boundaries $x = a, b$ or across finite jumps between discrete time steps. For Chapter 7's smoothstep function $S(t) = 3t^2 - 2t^3$ ($t \in [0, 1]$), we bound its rate of change between any two points $0 \le t_1 < t_2 \le 1$ using only factoring and completing the square:
$$\begin{aligned}
S(t_2) - S(t_1) &= 3(t_2^2 - t_1^2) - 2(t_2^3 - t_1^3) \
&= (t_2 - t_1)\left[3(t_1 + t_2) - 2(t_1^2 + t_1 t_2 + t_2^2)\right]
\end{aligned}$$
Define the midpoint $p = \frac{t_1 + t_2}{2} \in [0, 1]$ and half-width $q = \frac{t_2 - t_1}{2} > 0$ (so $t_1 = p - q, ; t_2 = p + q$), and rewrite the bracketed polynomial $h(t_1, t_2) = 3(t_1 + t_2) - 2(t_1^2 + t_1 t_2 + t_2^2)$. Since $t_1 + t_2 = 2p$ and $t_1^2 + t_1 t_2 + t_2^2 = (p - q)^2 + (p^2 - q^2) + (p + q)^2 = 3p^2 + q^2$, completing the square yields:
$$\begin{aligned}
h(t_1, t_2) &= 6p - 2(3p^2 + q^2) = 6p - 6p^2 - 2q^2 \
&= \frac{3}{2} - 6\left(p - \frac{1}{2}\right)^2 - 2q^2 \le \frac{3}{2}
\end{aligned}$$
Moreover, on $0 \le t_1, t_2 \le 1$, $2t_1 + t_2 \le 3$ and $t_1 + 2t_2 \le 3$, so $h(t_1, t_2) = t_1(3 - 2t_1 - t_2) + t_2(3 - t_1 - 2t_2) \ge 0$. Hence $0 \le S(t_2) - S(t_1) \le \frac{3}{2}(t_2 - t_1)$. Because clamping $\tilde{t} = \operatorname{clip}\left(\frac{s - s_{\text{low}}}{\Delta s},; 0,; 1\right)$ always satisfies $|\tilde{t}2 - \tilde{t}1| \le \frac{|s_2 - s_1|}{\Delta s}$, for all real numbers $s_1, s_2 \in \mathbb{R}$, including finite jumps spanning $s{\text{low}}$ or $s{\text{high}}$, the global Lipschitz inequality holds strictly:
$$|w_0(s_2) - w_0(s_1)| = |S(\tilde{t}_2) - S(\tilde{t}_1)| \le \frac{3}{2\Delta s}|s_2 - s_1|$$
Apply this to Hadamard-product modulation $\mathbf{u}(s_{\text{env}}) = \mathbf{m}(s_{\text{env}}) \odot \mathbf{u}{\text{base}}$, where each channel transitions independently via $m_i(s{\text{env}}) = (1 - w_0(s_{\text{env}})) m_{i,\text{base}} + w_0(s_{\text{env}}) m_{i,\text{def}}$. Defining each channel's effective output swing as $\Delta u_i^{\text{eff}} = |m_{i,\text{def}} - m_{i,\text{base}}| \cdot |u_{\text{base}, i}|$, each channel decouples cleanly without cross-axis mixing:
$$|u_i(s_2) - u_i(s_1)| = |m_i(s_2) - m_i(s_1)| \cdot |u_{\text{base}, i}| = |w_0(s_2) - w_0(s_1)| \cdot \Delta u_i^{\text{eff}} \le \frac{3}{2\Delta s}\Delta u_i^{\text{eff}},|s_2 - s_1|$$
Squaring both sides, summing over $i = 1, \dots, n$, and taking the square root determines the global finite-difference gain bound $\gamma_{\text{ctrl}}$ of the entire vector without using a single matrix:
$$|\mathbf{u}(s_2) - \mathbf{u}(s_1)|2 \le \underbrace{\frac{3}{2\Delta s}|\Delta\mathbf{u}^{\text{eff}}|2}{\gamma{\text{ctrl}}},|s_2 - s_1|$$
(Note: whenever $|m_{i,\text{def}} - m_{i,\text{base}}| \le 1$, $|\Delta\mathbf{u}^{\text{eff}}|2 \le |\mathbf{u}{\text{base}}|2 \le \sqrt{n}|\mathbf{u}{\text{base}}|\infty$, and for a single channel $n = 1$, $\gamma{\text{ctrl}} = \frac{3}{2\Delta s}\Delta u^{\text{eff}}$.)

8.4.2 Closed-Loop Stability Proof via the Small-Gain Theorem

Let $\gamma_{\text{plant}} > 0$ be the gain upper bound (incremental $L_2$ signal gain or single-step finite-difference bound) of the physical robot-environment dynamics mapping output change $\Delta\mathbf{u} \to$ observed stress change $\Delta s_{\text{env}}$.
By the Small-Gain Theorem, if the product of gains around the closed feedback loop is strictly less than $1$, responses to any bounded perturbation or disturbance remain contracted and bounded ($L_2$-stable), guaranteeing freedom from infinite divergence or hunting oscillations:
$$\gamma_{\text{plant}} \cdot \gamma_{\text{ctrl}} < 1 \iff \gamma_{\text{plant}} \cdot \left(\frac{3}{2\Delta s}|\Delta\mathbf{u}^{\text{eff}}|_2\right) < 1$$
Solving for the minimum temperament interpolation transition width $\Delta s$ uniquely yields the design lower-bound inequality to eradicate hunting:
$$\Delta s > \frac{3}{2},\gamma_{\text{plant}},|\Delta\mathbf{u}^{\text{eff}}|_2$$
For example, in Section 8.5's single-channel verification, with $u_{\text{base}} = 1.2$, as $e_{\text{caution}}$ moves across $[0.1, 1.0]$, $m = 1 - 0.5 e_{\text{caution}}$ spans $[0.95, 0.50]$ (width $0.45$), giving $\Delta u^{\text{eff}} = 0.45 \times 1.2 = 0.54$. For $\gamma_{\text{plant}} = 1.5$, stability requires:
$$\Delta s > \frac{3}{2} \times 1.5 \times 0.54 = 1.215$$
This inequality serves as the engineer's new lifeline in Part 3 (policy and temperament space) once physical units are left behind.
• [Failure Conditions (Domain of Validity)]:
	1. Discretization Overshoot and Unmodeled Resonances: While a pure time delay has unit $L_2$ gain ($1$), forward-Euler discretization overshoot or structural frame resonances can push the true $\gamma_{\text{plant}}$ above its nominal desk value, violating $\gamma_{\text{plant}}\gamma_{\text{ctrl}} < 1$.
	2. Slope Steepening from Nested Masks ($c_{\text{touch}}$ Modulation): When $w_0(s_{\text{env}})$ shifts Layer 1's lower threshold $c_{\text{touch}}$ close to $1.0$, Layer 1's own transition width $1.0 - c_{\text{touch}}$ shrinks, spiking its slope $\frac{3}{2(1.0 - c_{\text{touch}})}$.
	3. Tracking Bounds Under Persistent Disturbances: The Small-Gain Theorem guarantees boundedness (preventing divergence and self-excited oscillation); under continuous external disturbances, the system converges to a bounded invariant neighborhood (ISS) rather than a single static point.
• [Prescription]: Apply a safety margin (e.g., $\ge 1.2\times$) above the theoretical lower bound on $\Delta s$, cap $c_{\text{touch}}$ via Section 8.1's constraint to prevent nested-mask steepening, and measure $\gamma_{\text{plant}}$ empirically from step-disturbance response ratios on real hardware to re-verify the inequality.

8.5 Chapter 8 Accompanying Verification Code (Temperament Modulation, Tanden Mapping, Small-Gain Theorem — Pure NumPy)

```python
import numpy as np
def smoothstep(x, a, b):
t = np.clip((x - a) / np.maximum(b - a, 1e-12), 0.0, 1.0)
return t * t * (3.0 - 2.0 * t)
TEMPERAMENT_LEVELS = {
0: np.array([1.0, 0.1, 1.0, 1.0]),  # Level 0: Self-Defense / Retreat
1: np.array([0.7, 0.4, 0.8, 0.7]),  # Level 1: Cautious / Polite
2: np.array([0.4, 0.6, 0.5, 0.5]),  # Level 2: Balanced / Standard
3: np.array([0.1, 0.9, 0.2, 0.3]),  # Level 3: Bold / Explorer
}
print("=== 8.1 & 8.2 Stress-Driven Continuous Interpolation of Temperament Levels ===")
for stress in [0.0, 0.2, 0.35, 0.6]:
w0 = smoothstep(stress, 0.1, 0.5)
e_temp = (1.0 - w0) * TEMPERAMENT_LEVELS[3] + w0 * TEMPERAMENT_LEVELS[0]
v_max = 1.2 * (1.0 - 0.5 * e_temp[0])
print(f"Stress {stress:.2f} -> Retreat weight w0={w0:.2f} | Temperament={np.round(e_temp, 2)} | v_max={v_max:.2f} m/s")
print("\n=== 8.3 2D Intent e_intent -> Tanden Spherical (R, Theta, Phi) & Defensive Convergence ===")
def intent_to_tanden(e_intent, s_threat, last_theta=0.0):
e_norm = float(np.linalg.norm(e_intent))
theta = float(np.arctan2(e_intent[1], e_intent[0])) if e_norm >= 0.05 else last_theta
R_nom = 0.50 + 0.15 * e_norm
R = float(np.clip((1.0 - s_threat) * R_nom + s_threat * 0.30, 0.30, 0.70))
smooth_abs_ey = np.sqrt(e_intent[1]  2 + 0.05  2) - 0.05
phi_nom_deg = 10.0 * e_intent[0] - 20.0 * smooth_abs_ey
phi_deg = float(np.clip((1.0 - s_threat) * phi_nom_deg + s_threat * (-30.0), -30.0, 15.0))
return R, np.degrees(theta), phi_deg
for name, e_vec, s_th in [
("A: Straight Escort ", np.array([1.0, 0.0]), 0.0),
("B: Evade Bike Left ", np.array([0.2, 0.8]), 0.6),
("C: Hesitating/Stuck", np.array([-0.05, 0.05]), 0.2),
("Extreme: Max Alert ", np.array([1.0, 0.0]), 1.0),
]:
R, th_deg, ph_deg = intent_to_tanden(e_vec, s_th)
print(f"{name} | R={R:.2f} m, Theta={th_deg:+6.1f} deg, Phi={ph_deg:+5.1f} deg")
print("\n=== 8.4 Closed-Loop Oscillation Check via Small-Gain Theorem (gamma_plant * gamma_ctrl < 1) ===")

u_base = 1.2, e_caution in [0.1, 1.0] -> m = 1 - 0.5*e_caution in [0.95, 0.50] -> du_eff = 0.45 * 1.2 = 0.54


For gamma_plant = 1.5, stability requires delta_s > 1.5 * 1.5 * 0.54 = 1.215

def sim_closed_loop_temperament(delta_s):
u = 1.0
gamma_plant = 1.5
du_eff = 0.45 * 1.2
loop_gain = gamma_plant * (1.5 / delta_s) * du_eff
history = []
for _ in range(30):
# Plant response (closed loop returning stress with 1-step delay)
stress = gamma_plant * abs(u - 0.5)
w0 = smoothstep(stress, 0.2, 0.2 + delta_s)
e_caution = (1.0 - w0) * 0.1 + w0 * 1.0
u = 1.2 * (1.0 - 0.5 * e_caution)
history.append(u)
oscillation = np.std(history[-10:])
status = "[Stable Convergence] Small-gain condition satisfied" if oscillation < 1e-3 else "[Self-Excited Oscillation!] Hunting due to excessive loop gain"
return (f"Width delta_s={delta_s:.2f} (loop gain bound={loop_gain:.3f}) -> "
f"steady={history[-1]:.4f}, std={oscillation:.5f} ({status})")
print(sim_closed_loop_temperament(delta_s=0.02))  # Ultra-narrow width (nearly if-else) oscillates violently
print(sim_closed_loop_temperament(delta_s=0.60))  # Seemingly wide, yet still hunts because < 1.215
print(sim_closed_loop_temperament(delta_s=1.50))  # Exceeds 1.215, satisfying small-gain condition and converging
```
# Chapter 9: Practical Case Studies and Epilogue

## 9.1 Full-Chapter Integrated Architecture (Pure NumPy Reference Implementation)

We now integrate all the mathematical components derived across Chapters 1 through 8—

1. Per-step inverse-transform reset to the *Tanden* origin (right-handed egocentric coordinates) (Chapters 2 & 3)
2. Dual-Tabu Potential Fields + dynamic bias + dynamic lateral slip force (incorporating shoulder width, speed, and stride length) + $L_2$ norm limiting + CCD ray-casting (Chapter 4)
3. Median filter + complementary filter + disturbance observer for proprioception + **dynamic auto-calibration of stride length and walking speed** (Chapter 5)
4. Deterministic Safety Cage binding AI and uncertain inputs 100% from the outside + **two-layer separated masking ($M_{\text{injury}}$ / $M_{\text{contact}}$) + double-clip protection on hug target radius `R_target`** + broken-leg load redistribution (Chapters 6 & 7)
5. Continuous modulation of temperament profile $\mathbf{e}_{\text{temp}}$ and defensive-convergence mapping from movement intent $\mathbf{e}_{\text{intent}} \to$ *Tanden* spherical coordinates $(R, \Theta, \Phi)$ (Chapter 8)

—into a closed-loop reference implementation written in pure NumPy with zero external libraries. This engine navigates an unknown U-shaped maze while simultaneously enduring sensor spike outliers and a mid-run single-leg failure—without using matrix inversion, derivative-based control, or `if-else` state transitions (*note: while the closed-form 2-link cosine transformation `solve_leg_ik_cosine` from Chapter 3 is also included for standalone verification, the core of control-loop safety rests on the Tanden-origin reset, spherical coordinate mapping, and deterministic masking*).

```python
import time
import numpy as np

def smoothstep(x, a, b):
    t = np.clip((x - a) / np.maximum(b - a, 1e-12), 0.0, 1.0)
    return t * t * (3.0 - 2.0 * t)

def limit_l2(vec, max_norm, eps=1e-12):
    norm = np.linalg.norm(vec)
    if norm <= max_norm:
        return vec
    return vec * (max_norm / (norm + eps))

TEMPERAMENT_LEVELS = {
    0: np.array([1.0, 0.1, 1.0, 1.0]),  # Level 0: Self-Defense / Retreat
    1: np.array([0.7, 0.4, 0.8, 0.7]),  # Level 1: Cautious / Polite
    2: np.array([0.4, 0.6, 0.5, 0.5]),  # Level 2: Balanced / Standard
    3: np.array([0.1, 0.9, 0.2, 0.3]),  # Level 3: Bold / Explorer
}

class RealitySafeController:
    """
    Autonomous control engine integrating the mathematics of Chapters 1-8 without heavy compute
    (Right-handed +x: forward, +y: left / Pure NumPy, no matrix inversion, no if-else state transitions, no retraining)
    """
    def __init__(self, dt=0.02, r_body=0.25, shoulder_width=0.60,
                 base_v_max=1.2, L1=0.35, L2=0.35, base_temperament=3, max_tabu=50):
        self.dt = dt
        self.r_body = r_body
        self.shoulder_width = shoulder_width
        self.base_v_max = base_v_max
        self.L1, self.L2 = L1, L2
        self.base_temperament = base_temperament
        self.max_tabu = max_tabu

        # Chapter 5: Sensor filter states (initialized on first observation to avoid startup transient spikes)
        self.yaw_est = 0.0
        self.mag_buf = None
        self.lpf_tau = None
        self.lpf_vel = None

        # Chapter 5.4: Dynamic auto-calibration of stride length & speed (fixed 1s window + IMU rising-edge detection)
        self.current_stride = 0.20
        self.current_speed = 0.0
        self.calib_d_ref = -1.0
        self.calib_t_ref = 0.0
        self.acc_peaks = 0
        self.in_acc_peak = False

        # Chapter 8.3: Held Tanden azimuth
        self.last_theta = 0.0

        # Chapter 4: Egocentric history, stuck flag, dual-tabu memory [rel_x, rel_y, step_idx, amp, is_perm]
        self.rel_history = []
        self.tabu_points = []
        self.is_stuck = False

    def update_perception(self, gyro_z, mag_yaw_raw, currents, wheel_vels):
        """Chapter 5: Median + Complementary Filter + Disturbance Observer (Proprioception)"""
        if self.mag_buf is None:
            self.mag_buf = [mag_yaw_raw] * 3
            self.yaw_est = mag_yaw_raw
        else:
            self.mag_buf.pop(0)
            self.mag_buf.append(mag_yaw_raw)
        clean_yaw = np.median(self.mag_buf)

        tau_cf = 0.48
        alpha_cf = tau_cf / (tau_cf + self.dt)
        pred_yaw = self.yaw_est + gyro_z * self.dt
        diff_yaw = np.arctan2(np.sin(clean_yaw - pred_yaw), np.cos(clean_yaw - pred_yaw))
        self.yaw_est = pred_yaw + (1.0 - alpha_cf) * diff_yaw

        J, D, Kt, tau_f = 0.02, 0.05, 1.0, 0.06
        alpha_dob = tau_f / (tau_f + self.dt)
        raw_tau = Kt * currents - D * wheel_vels
        if self.lpf_tau is None:
            self.lpf_tau = raw_tau.copy()
            self.lpf_vel = wheel_vels.copy()
        else:
            self.lpf_tau = alpha_dob * self.lpf_tau + (1.0 - alpha_dob) * raw_tau
            self.lpf_vel = alpha_dob * self.lpf_vel + (1.0 - alpha_dob) * wheel_vels
        tau_ext = self.lpf_tau - (J / tau_f) * (wheel_vels - self.lpf_vel)
        return self.yaw_est, tau_ext

    def update_stride_calibration(self, now_t, front_dist_m, acc_z_g, gyro_z, obj_label="static"):
        """Chapter 5.4: Dynamically calibrate stride length & speed while approaching a stationary object straight ahead"""
        is_peak = abs(acc_z_g - 1.0) > 0.3
        if is_peak and not self.in_acc_peak:
            self.acc_peaks += 1
        self.in_acc_peak = is_peak

        # Reset calibration window during dynamic obstacles, close stops, or turns
        if front_dist_m < 0.8 or abs(gyro_z) > 0.25 or obj_label == "person":
            self.calib_d_ref = -1.0
            self.acc_peaks = 0
            return

        if self.calib_d_ref < 0.0:
            self.calib_d_ref = front_dist_m
            self.calib_t_ref = now_t
            self.acc_peaks = 0
        elif now_t - self.calib_t_ref >= 1.0:
            dt_win = now_t - self.calib_t_ref
            delta_d = self.calib_d_ref - front_dist_m
            if 0.05 < delta_d < 1.5:
                v_raw = np.clip(delta_d / dt_win, 0.0, 2.0)
                self.current_speed = 0.7 * self.current_speed + 0.3 * v_raw
                if self.acc_peaks > 0:
                    stride_raw = np.clip(delta_d / self.acc_peaks, 0.05, 0.80)
                    self.current_stride = 0.7 * self.current_stride + 0.3 * stride_raw
            self.calib_d_ref = front_dist_m
            self.calib_t_ref = now_t
            self.acc_peaks = 0

    def compute_temperament(self, h, obs_density):
        """Chapter 8.1-8.2: Continuous modulation of temperament profile e_temp under environmental stress (using min(h))"""
        p_base = TEMPERAMENT_LEVELS[self.base_temperament]
        p_def = TEMPERAMENT_LEVELS[0]
        health_min = float(np.min(h))
        w_def = np.clip(max(smoothstep(1.0 - health_min, 0.1, 0.5),
                            smoothstep(obs_density, 0.3, 0.8)), 0.0, 1.0)
        e_temp = (1.0 - w_def) * p_base + w_def * p_def
        return {
            "e_temp": e_temp,
            "k_rep": 0.7 * (1.0 + 0.8 * e_temp[0]),
            "v_max": self.base_v_max * (1.0 - 0.5 * e_temp[0]),
            "slip_alpha": 0.75 * (0.5 + 1.5 * e_temp[1]),
            "c_touch": 0.20 * (1.2 - 0.8 * e_temp[2]),  # Dimensionless contact lower bound (c_touch_0 < 0.833)
            "tau_touch": 3.0 * (1.2 - 0.8 * e_temp[2]),
            "tabu_decay": 0.008 * (1.5 - 1.3 * e_temp[3]),
        }

    def intent_to_tanden_spherical(self, e_intent, s_threat):
        """Chapter 8.3: Map 2D movement intent e_intent & threat s_threat to Tanden spherical coordinates (R, Theta, Phi)"""
        e_norm = float(np.linalg.norm(e_intent))
        if e_norm >= 0.05:
            theta = float(np.arctan2(e_intent[1], e_intent[0]))
            self.last_theta = theta
        else:
            theta = self.last_theta

        R_nom = 0.50 + 0.15 * e_norm
        R_max_safe = min(0.70, self.L1 + self.L2 - 0.02)
        R = float(np.clip((1.0 - s_threat) * R_nom + s_threat * 0.30, 0.30, R_max_safe))

        eps_phi = 0.05
        smooth_abs_ey = np.sqrt(e_intent[1] ** 2 + eps_phi ** 2) - eps_phi
        phi_nom_deg = 10.0 * e_intent[0] - 20.0 * smooth_abs_ey
        phi_deg = float(np.clip((1.0 - s_threat) * phi_nom_deg + s_threat * (-30.0), -30.0, 15.0))
        return R, theta, np.radians(phi_deg)

    def compute_navigation_vector(self, rel_goal, rel_obstacles, step_idx, params):
        """Chapters 3 & 4: Tanden-origin potential + dynamic bias + dynamic slip + dual-tabu + L2/CCD"""
        dist_goal = np.linalg.norm(rel_goal)
        if dist_goal < 0.15:
            return np.zeros(2), np.zeros(2), 0.0
        e_g = rel_goal / (dist_goal + 1e-8)

        if len(self.rel_history) >= 35 and step_idx % 15 == 0:
            hist_arr = np.array(self.rel_history[-35:])
            net_disp = np.linalg.norm(hist_arr[-1] - hist_arr[0])
            path_len = np.sum(np.linalg.norm(np.diff(hist_arr, axis=0), axis=1))
            var_xy = np.var(hist_arr, axis=0).sum()
            self.is_stuck = (net_disp / (path_len + 1e-6) < 0.25) or (var_xy < 0.005)
            if self.is_stuck:
                near_cnt = sum(1 for tp in self.tabu_points if np.hypot(tp[0], tp[1]) < 1.0)
                self.tabu_points.append([0.0, 0.0, step_idx, 5.0, 1 if near_cnt >= 2 else 0])
                if len(self.tabu_points) > self.max_tabu:
                    drop_idx = next((i for i, tp in enumerate(self.tabu_points) if tp[4] == 0), 0)
                    self.tabu_points.pop(drop_idx)

        # Dynamic bias #1: Relax attractive gain when stuck to prioritize escape
        k_att = 0.3 if self.is_stuck else 1.5
        f_att = min(k_att * dist_goal, 2.0) * e_g

        # Dynamic slip width (incorporating shoulder width, speed, and calibrated stride)
        speed_factor = float(np.clip(self.current_speed / 1.0, 0.5, 1.5))
コードは注意してご使用ください。
stride_factor = self.current_stride / 0.20
slip_gain = params["slip_alpha"] * (self.shoulder_width / 0.60) * speed_factor * stride_factor
f_rep, f_slip = np.zeros(2), np.zeros(2)
d0 = 1.3
for obs in rel_obstacles:
diff = -obs
dist = np.linalg.norm(diff)
if 1e-4 < dist < d0:
n_o = diff / dist
mag = params["k_rep"] * (1.0 / dist - 1.0 / d0) / (dist ** 2)
f_rep += mag * n_o
c_z = n_o[0] * e_g[1] - n_o[1] * e_g[0]
s = 1.0 if c_z >= 0 else -1.0
f_slip += slip_gain * mag * (s * np.array([-n_o[1], n_o[0]]))
# Dynamic bias #2 & #3: Speed-scaled permanent tabu amplification + accelerated decay of old short-term tabus when stuck
speed_ratio = float(np.clip(self.current_speed / 0.5, 1.0, 2.0))
f_tabu = np.zeros(2)
sigma_t = 1.4
for tp in self.tabu_points:
t_pos = np.array([tp[0], tp[1]])
age = step_idx - tp[2]
lam_step = params["tabu_decay"] * (2.5 if (self.is_stuck and age > 40) else 1.0)
decay = 1.0 if tp[4] == 1 else np.exp(-lam_step * age)
amp = tp[3] * (speed_ratio if tp[4] == 1 else 1.0)
diff_t = -t_pos
f_tabu += (amp * decay / (sigma_t  2)) * np.exp(-np.dot(diff_t, diff_t) / (2 * sigma_t  2)) * diff_t
f_total = f_att + f_rep + f_slip + f_tabu
e_intent = f_total / (np.linalg.norm(f_total) + 1.0)
s_threat = float(smoothstep(np.linalg.norm(f_rep + f_tabu), 0.5, 4.0))
# L2 norm limit (preserves direction & normal-to-tangent ratio, paired with stride-derived step cap)
max_step = min(params["v_max"] * self.dt, max(self.current_stride * 0.2, 0.01))
step_vec = limit_l2(f_total * self.dt, max_step)
# CCD ray-casting (quadratic equation) to block tunneling
L = np.linalg.norm(step_vec)
if L > 1e-8 and len(rel_obstacles) > 0:
v_hat = step_vec / L
min_tau = L
r_safe = self.r_body + 0.15
for c in rel_obstacles:
m = -c
b = np.dot(m, v_hat)
c_val = np.dot(m, m) - r_safe ** 2
if c_val <= 0.0:
if b < 0.0:
return np.zeros(2), e_intent, s_threat
continue
if b > 0.0:
continue
disc = b * b - c_val
if disc >= 0.0:
tau_hit = -b - np.sqrt(disc)
if 0.0 <= tau_hit < min_tau:
min_tau = max(0.0, tau_hit - 0.01)
step_vec = v_hat * min_tau
return step_vec / self.dt, e_intent, s_threat
def apply_deterministic_cage(self, u_proposal, tau_ext, h, temps, params):
"""Chapters 6 & 7: NaN/Inf safe stop + fault load redistribution + 2-layer separated masks (M_contact / M_injury)"""
u_clean = np.nan_to_num(u_proposal, nan=0.0, posinf=0.0, neginf=0.0)
w0 = np.array([0.5, 0.5])
w_active = (h * w0) / (np.sum(h * w0) + 1e-8)
v_fwd_est = np.mean(u_clean)
u_redist = h * u_clean + (1.0 - np.mean(h)) * v_fwd_est * 2.0 * w_active
m_contact = smoothstep(np.abs(tau_ext), params["tau_touch"], params["tau_touch"] + 3.0)
u_layer1 = (1.0 - m_contact) * u_redist
m_injury = smoothstep(temps, 75.0, 90.0)
return np.clip((1.0 - m_injury) * u_layer1, -self.base_v_max, self.base_v_max)
def compute_hug_radius(self, R_mlp, c_t, params, c_ideal=0.40, k_soft=0.25):
"""Chapter 7.2.2: Compliance adjustment of hug target radius R_target (with upper/lower double clipping)"""
m_contact = smoothstep(c_t, params["c_touch"], 0.80)
R_max_reach = self.L1 + self.L2 - 0.02
return float(np.clip(R_mlp - k_soft * m_contact * (c_t - c_ideal), 0.30, R_max_reach))
def solve_leg_ik_cosine(self, target_xz):
"""Chapter 3 (Reference / Standalone): Closed-form 2-link IK via Law of Cosines & triangle-inequality clipping"""
R_safe = np.clip(np.hypot(target_xz[0], target_xz[1]), abs(self.L1 - self.L2) + 0.01, self.L1 + self.L2 - 0.01)
theta2_mag = np.arccos(np.clip((R_safe2 - self.L12 - self.L22) / (2.0 * self.L1 * self.L2), -1.0, 1.0))
alpha = np.arccos(np.clip((self.L12 + R_safe2 - self.L22) / (2.0 * self.L1 * R_safe), -1.0, 1.0))
return np.arctan2(target_xz[1], target_xz[0]) + alpha, -theta2_mag
def shift_egocentric_memory(self, dx_local, d_yaw):
"""Chapters 2 & 3: Inverse-transform past trajectory & tabu coordinates by motion increment to keep Tanden at origin"""
c, s = np.cos(-d_yaw), np.sin(-d_yaw)
R_inv = np.array([[c, -s], [s, c]])
self.rel_history.append(np.zeros(2))
if len(self.rel_history) > 50:
self.rel_history.pop(0)
for i in range(len(self.rel_history)):
self.rel_history[i] = R_inv @ (self.rel_history[i] - dx_local)
for tp in self.tabu_points:
p_new = R_inv @ (np.array([tp[0], tp[1]]) - dx_local)
tp[0], tp[1] = p_new[0], p_new[1]

=== Closed-Loop Field Run Test (U-Maze + Yaw Spikes + Stride Calibration + Mid-Run Single-Leg Fault -> Level 0 Shift) ===


Note: This simplified test fixes vehicle heading at yaw=0 (non-rotating) to verify 2D translational behavior

np.random.seed(42)
ctrl = RealitySafeController(base_temperament=3)
pos = np.array([0.0, 0.0])
goal_world = np.array([7.0, 0.0])
obs_world = [np.array([3.5, y]) for y in np.linspace(-1.5, 1.5, 11)] + 
[np.array([x, 1.5]) for x in np.linspace(1.5, 3.5, 7)] + 
[np.array([x, -1.5]) for x in np.linspace(1.5, 3.5, 7)]
max_steps = 2500
t0 = time.perf_counter()
reached_step = None
last_tanden = (0.50, 0.0, 0.0)
for step in range(max_steps):
now_t = step * ctrl.dt
err = np.array([0.85 if step >= 200 else 0.0, 0.0])
temps = np.array([45.0, 45.0])
h = (1.0 - smoothstep(np.abs(err), 0.3, 0.9)) * (1.0 - smoothstep(temps, 65.0, 85.0))
# Inject sensor noise, isolated spike outliers, and walking IMU vertical acceleration pulses
yaw_spike = 2.5 if (step % 25 == 10) else 0.0
gyro_z_meas = np.random.normal(0.0, 0.01)
mag_yaw_meas = yaw_spike + np.random.normal(0.0, 0.01)
curr_meas = np.array([0.4, 0.4]) + np.random.normal(0.0, 0.05, size=2)
vel_meas = np.array([0.5, 0.5]) + np.random.normal(0.0, 0.02, size=2)
acc_z_meas = 1.45 if (step % 30 in (5, 6, 7)) else 1.0
yaw, tau = ctrl.update_perception(gyro_z_meas, mag_yaw_meas, curr_meas, vel_meas)
rel_goal = goal_world - pos
rel_obs = [o - pos for o in obs_world]
front_obs_dists = [o[0] for o in rel_obs if o[0] > 0.0 and abs(o[1]) < 0.6]
front_dist = min(front_obs_dists) if front_obs_dists else 10.0
ctrl.update_stride_calibration(now_t, front_dist, acc_z_meas, gyro_z_meas)
obs_density = min(1.0, sum(1 for o in rel_obs if np.linalg.norm(o) < 1.5) / 5.0)
params = ctrl.compute_temperament(h, obs_density)
v_cmd, e_intent, s_threat = ctrl.compute_navigation_vector(rel_goal, rel_obs, step, params)
last_tanden = ctrl.intent_to_tanden_spherical(e_intent, s_threat)
w_turn = np.clip(v_cmd[1] * 2.0, -1.5, 1.5)
u_prop = np.array([v_cmd[0] - 0.3 * w_turn, v_cmd[0] + 0.3 * w_turn])
u_out = ctrl.apply_deterministic_cage(u_prop, tau, h, temps, params)
# Standalone closed-form leg IK check (reference)
_q1, _q2 = ctrl.solve_leg_ik_cosine(np.array([0.15, -0.55]))
actual_u = np.array([0.0 if step >= 200 else u_out[0], u_out[1]])
u_mag_sum = np.sum(np.abs(u_out))
drive_ratio = np.clip(np.sum(np.abs(actual_u)) / (u_mag_sum + 1e-8), 0.0, 1.0) if u_mag_sum > 1e-6 else 0.0
dx = v_cmd * drive_ratio * ctrl.dt
pos += dx
ctrl.shift_egocentric_memory(dx, 0.0)
if np.linalg.norm(goal_world - pos) < 0.35:
reached_step = step
break
elapsed_ms = (time.perf_counter() - t0) * 1000.0
steps_run = (reached_step + 1) if reached_step is not None else max_steps
R_end, th_end, ph_end = last_tanden
if reached_step is not None:
print(f"Verification complete: Goal reached! (Step {steps_run}, final coord {np.round(pos, 2)}, "
f"est. stride {ctrl.current_stride:.3f}m, Tanden R={R_end:.2f}m/Phi={np.degrees(ph_end):+.1f} deg, "
f"est. yaw {yaw:+.3f} rad, {elapsed_ms/steps_run:.4f} ms/step)")
else:
print(f"Not reached within {max_steps} steps "
f"(final coord {np.round(pos, 2)}, est. stride {ctrl.current_stride:.3f}m, est. yaw {yaw:+.3f} rad)")
```

9.2 Cross-Domain Deployment Across Three Real-World Fields (Parameter Translation Table)

Without changing a single line of the mathematical skeleton, simply substituting physical scales (distance, mass, time constants) and mask thresholds adapts this architecture directly to three completely different domains:

Design Element	Case A: Autonomous Mobile Robot (Indoor / Night-Escort)	Case B: Wearable Walking Assist (Exoskeleton / Hat-Mounted Aid)	Case C: Agricultural Assist Machinery (Orchard / Inter-Row Navigation)
Definition of Tanden Origin $(0,0,0)$	Geometric center of chassis (LiDAR reference point)	Wearer's pelvic center (or head-mounted reference point)	Vehicle center of gravity (or tow-hitch reference point)
Attraction, Repulsion & Slip Force	Waypoint guidance and smooth detouring around walls and people	Assisting wearer's forward lean intent and alerting/avoiding overhead or step obstacles	Row-centerline guidance and avoiding tree trunks and field workers
Dual-Tabu Memory	Remembering and escaping dead ends, human verbal corrections, and near-misses	Avoiding stumble-prone stride lengths or awkward routes	Registering mud traps (slip-stuck spots) as permanent tabus
Dynamic Calibration of Stride & Speed	Adapting shoulder clearance and slip width via LiDAR range delta + IMU vertical peaks	On-device tracking of wearer's natural stride & speed (assistive aid, not a replacement for white canes or guide dogs)	Speed compensation according to wheel/crawler slip ratios
Deterministic Cage (2-Layer Separated Masks)	Human contact / hug compliance ($M_{\text{contact}}$) + thermal / joint limit cutoff ($M_{\text{injury}}$)	Compliant muscle-force assistance + absolute protection of human joint ROM	Yielding past overhanging branches + steep-slope rollover & overcurrent cutoff
Health Mask $\mathbf{h}$	Limp-home return operation during single-wheel or single-leg failure	Gradual assist fade-out on low battery (preventing sudden collapse from abrupt power loss)	Torque redistribution to opposite track when one crawler clogs with mud
Temperament $\mathbf{e}_{\text{temp}}$ / Tanden Stance	Normal Level 2 $\to$ Level 0 + defensive crouch ($0.30,\text{m}, -30^\circ$) on fault or crowd	Level 1 baseline $\to$ Level 0 on fatigue (retaining standing support torque while throttling speed cap)	Farm road Level 2 $\to$ Level 3 when traversing dense foliage between rows

9.2 Cross-Domain Deployment Across Three Real-World Fields (Parameter Translation Table)スプレッドシートにエクスポート

9.3 Three Golden Rules for Field Parameter Tuning

Even when equations are sound, setting gains or time constants haphazardly in the field will cause oscillation. Derived from first principles, these three golden rules establish the mandatory sequence and inequalities for tuning:
1. Rule 1: Tune from the Outside (Hard Safety Cage) Toward the Inside (Task & Temperament)
	• Step 1 (Lock Physical Limits): Measure actuator maximum velocity $v_{\max}$, joint ROM $[\theta_{\min}, \theta_{\max}]$, control period $\Delta t$, and reach limits $[R_{\min}, R_{\max\text{-reach}}]$, then lock the self-defense mask $M_{\text{injury}}$ and $L_2$ Kinematic Clipping ($L_{\max} = v_{\max}\Delta t$) first. Verify via unit tests that no matter how crazy a command the upper layer emits, the hardware cannot be damaged.
	• Step 2 (Lock Sensor Filter Time Constants): With the machine stationary, measure sensor noise standard deviation $\sigma_{\text{noise}}$ and set median filter window width and complementary filter time constant $\tau$ (typically $10\text{–}30\times$ the control period: e.g., $\tau = 0.1\text{–}0.3,\text{s}$ for $\Delta t = 10,\text{ms}$).
	• Step 3 (Tune Soft Compliance, Navigation & Temperament): Finally, tune attractive gain $k_a$, repulsive gain $k_r$, slip coefficient $\alpha_{\text{slip}}$, and baseline temperament level. If stress-coupled temperament modulation is enabled, lock the lower bound on transition width using Section 8.4's Small-Gain condition ($\Delta s > \frac{3}{2}\gamma_{\text{plant}}\Vert{}\Delta\mathbf{u}^{\text{eff}}\Vert{}_2$).
2. Rule 2: Set Smoothstep Transition Width to at Least $4\times$ Noise Amplitude
If the transition width $\Delta x = b - a$ of mask $S(x; a, b)$ is too narrow, it degenerates into an if-else step and revives boundary chattering (a minimum baseline covering $\approx 95.4%$ under Gaussian noise; pair with an upstream median filter for outlier spikes):
$$\Delta x = b - a \ge 4,\sigma_{\text{noise}}$$
3. Rule 3: Set Repulsion Influence Radius $d_0$ to at Least $2\times$ Braking Distance Plus Delay Coasting Distance
A vehicle moving at $v_{\max}$ requires physical braking distance $d_{\text{brake}} = \frac{v_{\max}^2}{2 a_{\max}}$ to come to a complete stop under maximum deceleration $a_{\max}$. Failing to add coasting distance $v_{\max} T_{\text{delay}}$ accumulated during control/communication latency $T_{\text{delay}}$ (Part 2, Section 6.2) means that by the time the obstacle is detected, stopping is already physically impossible:
$$d_0 \ge 2,d_{\text{brake}} + v_{\max} T_{\text{delay}} + R_{\text{body}} = \frac{v_{\max}^2}{a_{\max}} + v_{\max} T_{\text{delay}} + R_{\text{body}}$$

9.4 Limitations and Failure Conditions of This Architecture (When Not to Use It)

Every mathematical framework has a Domain of Validity outside which it must not be applied. This book's architecture (Tanden-origin spherical coordinates, Dual-Tabu potential fields, continuous temperament modulation, and two-layer separated safety masks) is specialized for "low computational cost, safe human coexistence, and gritty survival in unknown environments"—it is not a silver bullet for high-speed dynamic control or global optimal planning.
Whenever stepping outside the six boundaries below, do not force this method through alone; combine it with hierarchical coordinates or complementary theories (such as MPC or global planners).

Six Structural Limitations of This Architecture

1. Sacrifice of Global Optimality and Detours (Lack of Global Path Planning)
	• Issue: Because artificial potential fields + tabu search operate purely on locally visible forces (gradients) and past failure memories, global shortest paths are not guaranteed.
	• Where It Breaks: In massive mazes or terrain requiring a multi-kilometer detour directly away from the goal, the robot will wander inefficiently while piling up tabu memories. Factory AGVs prioritizing minimum cycle time require pairing with global planners like A* or RRT.
2. Unsuitability of a Single Tanden Model for Redundant Multi-Link Arms (e.g., 7-DOF Manipulators)
	• Issue: Closed-form geometric conversion via a single Tanden origin, spherical coordinates, and the Law of Cosines relies on the geometric symmetry of 2-link (or equivalent 3-DOF) chains.
	• Where It Breaks: For 6- to 7-DOF manipulators that must control end-effector orientation (roll, pitch, yaw) while simultaneously avoiding obstacles, a single origin leaves the redundant solution underdetermined.
3. Neglect of Dynamic Balance (ZMP and Angular Momentum)
	• Issue: This method focuses on smoothly connecting kinematics (position/velocity) and quasi-static forces (disturbance observers), without directly computing whole-body moments of inertia or dynamic center-of-pressure balance (ZMP: Zero-Moment Point).
	• Where It Breaks: On high-center-of-gravity bipeds or high-speed vehicles, sudden evasion triggered by a permanent tabu or abrupt halting by a hard mask can keep individual limbs inside safe limits while the reaction torque topples the whole body. A lower-level high-rate balance controller (MPC or ZMP compensation) is mandatory.
4. Deadlock (Loss of Liveness) Induced by Absolute Self-Defense (Hard Masks)
	• Issue: Layer-2 hard masks (absolute cutoff on overheating, overcurrent, or contact limits) protect human and machine, but carry an inherent trade-off: as long as danger persists, the machine cannot move (loss of liveness).
	• Where It Breaks: If thermal masking cuts motor torque mid-way up a steep slope on a robot lacking mechanical brakes, "cutting power for safety" causes the robot to slide backward down the hill—creating a classic fail-safe vs. fail-operational dilemma.
5. Weak Future Prediction in Dynamic Environments (Fast-Moving Obstacles)
	• Issue: CCD ray-casting and tabu memories operate on current relative positions and velocities without predictive trajectory models for other agents (bicycles or pedestrians).
	• Where It Breaks: In dense crowds, avoiding a "stale tabu memory" (where a pedestrian stood seconds ago) can steer the robot straight into the path of another approaching person (the Freezing Robot Problem).
6. Memory Bloat and the "Ghosts of the Past" Problem
	• Issue: Because permanent tabus never decay, long-term operation in the same environment leaves behind permanent walls for obstacles that have long since been removed or for transient sensor glitches.
	• Where It Breaks: Once a permanent tabu is registered inside a narrow hallway, that corridor remains permanently blocked unless manually reset or cleared via map-merging/re-evaluation logic.

Summary of Mitigations and Hybrid Architectures for the Six Limitations


Limitation (Failure Condition)	Observable Phenomenon	Mitigation / Hybrid Architecture
1. Lack of Global Optimality (Local gradient + tabu only)	Takes long detours avoiding walls in huge mazes or building complexes.	Place a "Map + A (Dijkstra) Brain" on Top*
Let a global planner emit coarse intermediate waypoints (subgoals) a few meters ahead, delegating local obstacle avoidance and human passing to this architecture (hierarchical hybrid).
2. Redundant Multi-Link DOFs (Single Tanden model limit)	6–7 DOF arm solutions are non-unique when constraining both pose and obstacle clearance.	Nest into "Hierarchical Tanden Frames" (Primary $\to$ Secondary $\to$ Terminal Tanden)
Solve torso via pelvis (primary), 2-link Law of Cosines via shoulder/hip (secondary), and wrist orientation via wrist (terminal). Preserves $O(1)$ compute, zero matrix inversion, and independent 2-layer safety masks per tier.
3. Neglect of Dynamic Balance (No ZMP / angular momentum)	High-CoG biped tips over from reaction forces during abrupt evasion or stop.	Couple a Lower-Level "ZMP Compensation / IMU Reflex Loop"
Or link temperament caution $e_{\text{caution}}$ directly to current CoG sway (angular velocity norm), automatically shortening stride and throttling max speed the instant wobble starts.
4. Hard-Mask Deadlock (Halting motion for absolute safety)	Robot goes limp from motor overheat mid-slope and slides down the hill.	Distinguish Between "Limp (Zero Torque)" and "Mechanical Brake (Lock)"
Avoid a one-size-fits-all limp policy: go limp on flat ground or human contact, but engage electromagnetic brakes automatically whenever tilt sensors exceed a slope threshold.
5. Lack of Dynamic Prediction (Uses current pos/vel only)	Dodging a stale tabu in a crowd steers into another pedestrian's path.	Attach Velocity Vectors (Drift) to Dynamic Tabus
For obstacles classified as moving agents by vision/LiDAR, propagate tabu coordinates $\mathbf{p}{\text{tabu}}(t)$ forward using estimated obstacle velocity $\hat{\mathbf{v}}{\text{obs}}$.
6. Stale Permanent Tabus ("Ghosts of the past")	Continues avoiding a spot long after temporary cargo was cleared away.	Add Ray-Pass Clearing to Erode Tabu Amplitude
Analogous to occupancy-grid free-space updates, progressively reduce tabu amplitude $A_{\text{tabu}}$ whenever a LiDAR ray passes cleanly through that coordinate (observing empty space); consider GMM merging for long-term compression.

Summary of Mitigations and Hybrid Architectures for the Six Limitationsスプレッドシートにエクスポート

9.5 Epilogue: Passing the Baton to Future Engineers

As I wrote at the very beginning of these notes, I am neither an extraordinary genius nor someone backed by a massive research budget. I simply made a habit of pausing before translating equations into code—asking stubborn, skeptical questions with paper, pencil, and thought experiments: "What happens if this denominator hits zero?" "What if this sensor lies?" "What if this single part breaks?"
Modern engineering is blessed with astonishing computational power and sophisticated AI libraries. With just a few lines of code, anyone can now invoke complex matrix decompositions, computer vision, and reinforcement learning. That is a wonderful achievement.
Yet, "convenient and powerful black boxes" will betray reality without warning the instant their training distribution or underlying assumptions (Domain of Validity) are violated. And in the physical world, there is no Ctrl + Z (undo). Broken gears do not unbreak, fallen machines suffer real damage, and the trust of people working alongside them vanishes in a heartbeat.
That is why I urge you never to let go of your ability to derive principles with your own mind and protect reality with mathematical cages:
• Before leaning on heavy inverse matrices or derivatives, try placing your own stance (Tanden) at the origin and redrawing the geometry.
• Before buying ever more expensive sensors, listen closely to the trembling of motor currents and tracking errors you already have.
• Before blindly trusting uncertain AI proposals, design the resilience to "keep walking even after something breaks" using continuous masks and conservation laws.
The equations and code left in these pages are not a finished scripture. They are a modest workbench and baton for you to overcome the unseen walls you will encounter in the field.
Please take this baton, rewrite it through your own thought experiments and hands-on wisdom, and build beautiful systems that never betray reality. As a retired engineer, I wish you—the engineers of the future—every success from the bottom of my heart.

---
# End-of-Book Appendix: Automated Verification and Counterexample Testing via Python (SymPy / NumPy)

To put into practice the "habits of verification to avoid copy-and-paste engineering" introduced in Chapter 0, Section 0.2, we present sample scripts for offline symbolic verification using **SymPy** and 100,000-iteration adversarial stress-testing (fuzzing) of the deterministic safety cage using **NumPy**.

```python
import sympy as sp
import numpy as np

print("=== Appendix A: Symbolic Verification of Spherical-Coordinate Jacobian Singularities via SymPy (Why Runtime Inversion Is Discarded) ===")
R, Theta, Phi = sp.symbols('R Theta Phi', real=True)
X = sp.Matrix([
    R * sp.cos(Phi) * sp.cos(Theta),
    R * sp.cos(Phi) * sp.sin(Theta),
    R * sp.sin(Phi)
])
J = X.jacobian(sp.Matrix([R, Theta, Phi]))
det_J = sp.simplify(J.det())
print("Symbolically derived determinant det(J):", det_J)
# Note: Depending on the SymPy version, Phi may be returned as pi/2, 3*pi/2 (equivalent to ±pi/2 modulo 2*pi)
print("Singularities (failure conditions det(J)=0):", sp.solve(det_J, [R, Phi]))

print("\n=== Appendix B: Symbolic Verification of Smoothstep Boundary Continuity (C^1 Continuous, C^2 Step) & Peak Slope via SymPy ===")
t = sp.symbols('t', real=True)
S = 3 * t**2 - 2 * t**3
dS = sp.diff(S, t)
d2S = sp.diff(S, t, 2)
print(f"Boundary t=0: value={S.subs(t, 0)}, 1st deriv={dS.subs(t, 0)}, 2nd deriv={d2S.subs(t, 0)} (0 outside)")
print(f"Boundary t=1: value={S.subs(t, 1)}, 1st deriv={dS.subs(t, 1)}, 2nd deriv={d2S.subs(t, 1)} (0 outside)")
print(f"Maximum slope (t=0.5): {dS.subs(t, sp.Rational(1, 2))}  ", ds_min, f"= {float(ds_min):.3f}")

print("\n=== Appendix D: Symbolic Verification of Tanden Maximum-Alert Convergence & Pseudo-Norm Smoothing via SymPy ===")
e_y, eps_phi, R_nom, phi_nom, s_th = sp.symbols('e_y eps_phi R_nom phi_nom s_th', real=True)
R_expr = (1 - s_th) * R_nom + s_th * sp.Rational(3, 10)
phi_expr = (1 - s_th) * phi_nom + s_th * (-30)
smooth_abs = sp.sqrt(e_y**2 + eps_phi**2) - eps_phi
print(f"Limit at s_th=1.0: R={R_expr.subs(s_th, 1)} m, Phi={phi_expr.subs(s_th, 1)} deg (full convergence to defensive stance)")
print(f"Smoothed |e_y| at e_y=0: value={smooth_abs.subs(e_y, 0).subs(eps_phi, sp.Rational(1, 20))}, "
      f"derivative={sp.diff(smooth_abs, e_y).subs(e_y, 0).subs(eps_phi, sp.Rational(1, 20))} (no sharp corner)")

print("\n=== Appendix E: 100,000-Iteration Adversarial Fuzzing Counterexample Test of the Deterministic Safety Cage via NumPy ===")
def deterministic_cage(u_ai, theta_obs, theta_min=-1.5, theta_max=1.5, u_limit=2.0):
    # 1. Block NaN / Inf contamination (map to safe 0.0 just as in Part 2, Section 6.2)
    u_clean = np.nan_to_num(u_ai, nan=0.0, posinf=0.0, neginf=0.0)
    # 2. Self-defense mask (symmetric one-way guards for both upper and lower joint limits)
    tau_hi = np.clip((theta_obs - (theta_max - 0.1)) / 0.1, 0.0, 1.0)
    tau_lo = np.clip(((theta_min + 0.1) - theta_obs) / 0.1, 0.0, 1.0)
    m_injury_hi = tau_hi * tau_hi * (3.0 - 2.0 * tau_hi)
    m_injury_lo = tau_lo * tau_lo * (3.0 - 2.0 * tau_lo)
    m_hard = (1.0 - m_injury_hi) if u_clean > 0 else ((1.0 - m_injury_lo) if u_clean < 0 else 1.0)
    # 3. Physical maximum actuator output clipping
    return np.clip(m_hard * u_clean, -u_limit, u_limit)

np.random.seed(0)
violations = 0
for _ in range(100000):
    u_crazy = np.random.choice([np.nan, np.inf, -np.inf, 1e9, -1e9, np.random.normal(0, 10)])
    theta_rand = np.random.uniform(-2.0, 2.0)
    u_safe = deterministic_cage(u_crazy, theta_rand)
    # Counterexample conditions: NaN output, limit exceedance, or hazardous-direction command at/beyond upper or lower limit
    if (np.isnan(u_safe)
            or abs(u_safe) > 2.0 + 1e-9
            or (theta_rand >= 1.5 and u_safe > 1e-9)
            or (theta_rand <= -1.5 and u_safe < -1e-9)):
        violations += 1

print(f"Safety cage breaches across 100,000 adversarial AI & dual-boundary attacks: {violations} (100% deterministic defense verified)")
```

---


