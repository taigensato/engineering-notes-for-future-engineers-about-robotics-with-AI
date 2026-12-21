---
"How can we design human-friendly robots without overly relying on computational resources?" — This is the central question of this book. Inspired by a mentor who taught me to design safe and lightweight systems, I spent my retirement exploring how far I could go using just an inexpensive tablet in front of me. Through brainstorming with an AI (Gemini), I organized these notes by combining control theory, optimization methods, and computer science. I am neither a researcher nor an expert, but I would greatly appreciate your peer review and hope you find these notes helpful.

The foundational idea, which is also presented as a design challenge in this book, is documented on the following GitHub repository:

https://github.com/taigensato/-Emotion-Tabu-Edge-Biped-Autonomous-Night-Escort-Robot-Architecture-2-AI-
---
title: "Chapter 0 Preface: Engineering as a Baton, and Observing Humans"
---

## 0.1 Respect for the Wisdom of Our Predecessors and the Responsibility of Those Who Inherit It

The calculus, linear algebra, and control theory we use every day are the crystallization of centuries of blood and sweat by those who came before us. Because Newton and Leibniz created the language to describe motion, Euler and Lagrange refined it, and Lyapunov established the criteria for stability, we can now move robots and launch rockets with just a few lines of code.

The equations of our predecessors are beautiful. However, between "an equation being beautiful" and "a real machine operating safely," there flows a deep, dark river. In textbook exercises, friction is zero, sensors have no noise, computation speed is infinitely fast, and angles are cleanly continuous between $-\pi$ and $\pi$. In the real world, however, cables tangle, motors heat up, and sensors suddenly spit out anomalous values.

Passing the baton received from our predecessors to the next generation without dropping it does not mean simply memorizing formulas and applying them. It means seeing through *"What part of reality was discarded to construct this equation?"* and building a design (a safety cage) that allows the system to stop safely without hurting anyone when reality betrays the equation's assumptions.

## 0.2 The Habit of Sanity-Checking to Avoid "Copy-Paste" Engineering

Today, we live in an era where AI can generate plausible-looking equations and polished control code in seconds. Yet, if just one sign in the generated code is flipped, or if a single line guarding against division by zero is missing, real hardware turns into a weapon.

Throughout this book, every chapter pairs a **rigorous theoretical derivation (proof)** with its **failure conditions (Domain of Validity)**. Whenever you look at an equation, get into the habit of questioning the following three things first:

1. **Do the units (dimensions) match?** Are you directly adding meters ($[\text{m}]$) and radians ($[\text{rad}]$)? In an abstract space where units disappear, do you know the sensitivity scaling factors?
2. **What happens at the boundaries (limits and singularities)?** How does the system behave when a denominator becomes zero, when an angle wraps around $\pm \pi$, or when computation delay exceeds its limit?
3. **Do humans and the environment behave as assumed?** Users do not operate machines according to the manual. Floors are not flat, and unknown obstacles always appear.

## 0.3 Tragedies Born in the Gap Between Mathematical Models and Human Operation

Engineering accidents do not happen purely from hardware failures. Many of the most painful and instructive tragedies occur in the gap between *"the ideal human assumed by the mathematical model"* and *"the real human acting in panic or complacency."*

### 1. Tug-of-War Between "Well-Intentioned Auto-Correction" and Human Panic (Control Conflict)
* **Assumption of the model:** "Sensor values are accurate, and the system always steers to stabilize the vehicle/aircraft. The human trusts and assists the system."
* **Real-world tragedy:** Due to a faulty or iced-over angle-of-attack sensor, the system mistakenly judged that the aircraft was stalling and repeatedly triggered automatic control to pitch the nose down forcefully. Terrified of crashing into the ground, the pilot pulled the control stick back desperately, but the mathematical model treated this as a "pilot error (disturbance)" and output an even stronger nose-down force.
* **Lesson:** When a human and a system fight over the same control surface (actuator), unless the math explicitly incorporates *who holds override authority* and *when the system must step back (fail-safe)* during anomalies, the more advanced the control theory, the more effectively it drives the human toward death.

### 2. Reversing and Runaways Caused by "Mode Illusion" (Interface Disconnect)
* **Assumption of the model:** "If state variable `mode` is A, go forward; if B, go backward. Since it is displayed on the screen (UI), the operator obviously understands it."
* **Real-world tragedy:** In electronically controlled gear shifters or medical radiation therapy consoles, the operator pressed the input hard while firmly believing they were in a safe verification mode (or forward gear). In reality, the device was in a different mode and began behaving in the exact opposite way intended (sudden reversing or over-irradiation). When panicked, humans rarely suspect their own perception is wrong; they assume "the output isn't enough," push even harder, and amplify the tragedy.
* **Lesson:** State transitions that ignore human cognitive limits are lethal. Physical separation of operating feel and hard limits (a deterministic safety cage) that detect and block panic inputs are indispensable.

### 3. Boundary Breakthrough Caused by "Overconfidence in Safety Devices" (Risk Homeostasis)
* **Assumption of the model:** "As long as we stay inside the tire's friction circle (grip limit), the car turns and stops exactly according to the control law."
* **Real-world tragedy:** Because electronic stability control is so remarkably good, the driver fails to notice that the road is icy (the friction coefficient $\mu$ has dropped drastically) and enters a curve at their usual speed. The moment they cross the absolute physical limit (outside the friction circle) by even a millimeter, the electronic control that had been working flawlessly suddenly loses authority, leaving the human hurtling into a wall at an unrecoverable speed.
* **Lesson:** A mathematical model performing "flawlessly right up to the limit" does not necessarily mean it is safe. Designs that warn the human well before reaching the Domain of Validity and gradually degrade performance (graceful degradation) are what protect humans from the cliff of physical laws.

## 0.4 How to Read This Book: The "Abstraction Ladder" of Variable $\mathbf{e}$ and an Engineer's Duty

To connect undergraduate liberal arts mathematics, computer science, physics, optimization, and the limits of probability with a single thread, this book tells its story around one unified symbol: the state variable $\mathbf{e}$. While keeping the same control and optimization backbone, the meaning of $\mathbf{e}$ is progressively abstracted across the parts:

* **Part 1 (Chapters 1–3): Securing Your Footing [Beginner: $\mathbf{e}$ = Physical Variables]**
  After proving the failure conditions of calculus/linear algebra and the finite precision and time delays of computers, we first treat $\mathbf{e}$ as visible physical quantities: position and angle errors ($[\text{m}], [\text{rad}]$). Holding tightly onto the lifeline of physical units, we solidify the foundations of potential fields (Lyapunov functions) and singularity avoidance via "Tanden-origin spherical coordinates."
* **Part 2 (Chapters 4–7): Coming to Terms with Reality [Intermediate: $\mathbf{e}$ = States, Errors, and Penalties]**
  We learn the "Dual Tabu Potential Field" and $L_2$ limiting to escape local minima, lifting $\mathbf{e}$ into a "dimensionless composite state and penalty space." Furthermore, we confront the limits of probability and AI—out-of-distribution (OOD) inputs and one-shot reality—and build the algebraic structure of a deterministic safety cage that binds uncertain AI inference 100% from the outside.
* **Part 3 (Chapters 8–9 & Appendix): Seeing the Whole Picture [Advanced: $\mathbf{e}$ = Policy Space & Temperament]**
  Finally, $\mathbf{e}$ ascends into a "policy-space / temperament vector" governing the blending of multiple motion policies and behavioral tendencies. Here, the lifeline of physical units is completely detached, so we verify the closed-loop stability of the entire system using Hadamard-product sensitivity analysis and the Small-Gain Theorem, leading into case studies for robots and walking-assist devices.

Creating brilliant algorithms and human-like behaviors (policies) is where an engineer shows their skill. However, no matter how clever a policy may be, ensuring through mathematics and physics that the system hurts no one in situations the designer never anticipated (out-of-design scenarios) is the non-negotiable duty of an engineer.
---
title: "Part 1: Securing Your Footing"
free: false
---

(Beginner: $\mathbf{e}$ = Physical Variables $[\text{m}], [\text{rad}]$)
# Chapter 1 Why Linear Algebra and Calculus Can Describe Reality (And Where They Lie)

## 1.1 Derivation of Local Linearization (Taylor Expansion) and Proof of Failure for "Higher-Order Remainder Terms"

Every real-world physical system (robot joint torque, air resistance, friction, the restoring force of a pendulum) is nonlinear. The **Taylor expansion** is our sole weapon for reducing these nonlinearities into linear algebra (matrix operations) that we can solve by hand or on a microcontroller.

### 1.1.1 Derivation of Linear Approximation via Taylor Expansion

Let $\mathbf{e} = \mathbf{x} - \mathbf{x}_0$ (units: $[\text{m}], [\text{rad}]$) be the physical error vector measured from an equilibrium point (or target state) $\mathbf{x}_0 \in \mathbb{R}^n$. Assuming a scalar function $f(\mathbf{x})$ is sufficiently smooth ($C^3$ class) in the neighborhood of $\mathbf{x}_0$, we introduce a one-dimensional parameter $s \in [0, 1]$ and define an auxiliary function $g(s)$ along the straight line connecting $\mathbf{x}_0$ to $\mathbf{x}_0 + \mathbf{e}$:

$$g(s) = f(\mathbf{x}_0 + s\mathbf{e})$$

Applying the single-variable Taylor's theorem to $g(s)$ around $s = 0$ and substituting $s = 1$ yields:

$$g(1) = g(0) + g'(0) + \frac{1}{2}g''(0) + \frac{1}{6}g'''(\xi) \quad (0 < \xi < 1)$$

Here, each component of $\mathbf{x}(s) = \mathbf{x}_0 + s\mathbf{e}$ is $x_i(s) = x_{0,i} + s e_i$, so $\frac{dx_i}{ds} = e_i$. Computing $g'(s)$ using the multivariable chain rule:

$$g'(s) = \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} \frac{dx_i}{ds} = \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} e_i = \nabla f(\mathbf{x}_0 + s\mathbf{e})^T \mathbf{e}$$

Differentiating once more with respect to $s$, we obtain the second derivative $g''(s)$:

$$\begin{aligned} g''(s) &= \frac{d}{ds} \left( \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} e_i \right) \\ &= \sum_{i=1}^n \left( \sum_{j=1}^n \frac{\partial^2 f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_j \partial x_i} \frac{dx_j}{ds} \right) e_i \\ &= \sum_{i=1}^n \sum_{j=1}^n \frac{\partial^2 f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i \partial x_j} e_i e_j \\ &= \mathbf{e}^T H(\mathbf{x}_0 + s\mathbf{e}) \mathbf{e} \end{aligned}$$

Here, $H(\mathbf{x})$ is the Hessian matrix whose $(i, j)$-entry is $\frac{\partial^2 f}{\partial x_i \partial x_j}$ (by Schwarz's theorem under the $C^3$ assumption, $H$ is symmetric). Substituting $s = 0$, noting $g(1) = f(\mathbf{x}_0 + \mathbf{e})$ and $g(0) = f(\mathbf{x}_0)$, and defining the third- and higher-order remainder as $R_3(\mathbf{e}) = \frac{1}{6}g'''(\xi)$, we derive the multivariable Taylor expansion:

$$f(\mathbf{x}_0 + \mathbf{e}) = f(\mathbf{x}_0) + \nabla f(\mathbf{x}_0)^T \mathbf{e} + \frac{1}{2}\mathbf{e}^T H(\mathbf{x}_0) \mathbf{e} + R_3(\mathbf{e})$$

For a vector-valued function $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$, applying this first-order approximation to each component $f_k(\mathbf{x})$ ($k = 1, \dots, m$) and stacking them gives the linear approximation using the Jacobian matrix $J(\mathbf{x}_0) = \left.\frac{\partial \mathbf{f}}{\partial \mathbf{x}}\right\vert{}_{\mathbf{x}=\mathbf{x}_0}$:

$$\mathbf{f}(\mathbf{x}_0 + \mathbf{e}) - \mathbf{f}(\mathbf{x}_0) \approx J(\mathbf{x}_0)\mathbf{e}$$

### 1.1.2 Proof of Failure Conditions (Domain of Validity)

* **Theory:** If the target system is sufficiently smooth ($C^3$ class) and the physical error $\Vert{}\mathbf{e}\Vert{}$ is sufficiently small, the quadratic and higher-order curvature terms (the Hessian $H$) can be ignored, and the world can be described as a linear map via the matrix $J$.
* **Derivation of Failure Conditions:** First, as a case where the premise itself collapses, crossing a corner or step (a non-differentiable discontinuity) such as a contact collision surface or an `if-else` branch in code invalidates the Taylor expansion itself, causing local linearization to fail immediately (the remedy for this is covered in Part 2, Section 7.1).

  With that noted, consider a scalar function (or each component of a vector-valued function) where the function is smooth. If a multidimensional vector $\mathbf{e}$ mixes different physical units such as $[\text{m}]$ and $[\text{rad}]$, the Euclidean norm $\Vert{}\mathbf{e}\Vert{}$ cannot be defined directly; we therefore assume it is normalized (made dimensionless) by dividing by representative lengths or angles. We also use the spectral norm $\Vert{}H(\mathbf{x}_0)\Vert{}_2$ (for a symmetric matrix, the maximum absolute value of its eigenvalues).

  By the Cauchy–Schwarz inequality, $\vert{}\nabla f(\mathbf{x}_0)^T \mathbf{e}\vert{} \le \Vert{}\nabla f(\mathbf{x}_0)\Vert{}\Vert{}\mathbf{e}\Vert{}$, and by the definition of the spectral norm, $\left\vert{}\frac{1}{2}\mathbf{e}^T H(\mathbf{x}_0)\mathbf{e}\right\vert{} \le \frac{1}{2}\Vert{}H(\mathbf{x}_0)\Vert{}_2\Vert{}\mathbf{e}\Vert{}^2$. As a rule of thumb for when the linear approximation holds, we solve for the limiting radius $r_{\text{linear}}$ (*note: this "radius" is the norm magnitude in error space, not necessarily a physical length $[\text{m}]$; for an angular system its unit is $[\text{rad}]$*) where the two upper bounds become equal, assuming $\Vert{}H(\mathbf{x}_0)\Vert{}_2 > 0$:

$$\Vert{}\nabla f(\mathbf{x}_0)\Vert{} \Vert{}\mathbf{e}\Vert{} = \frac{1}{2}\Vert{}H(\mathbf{x}_0)\Vert{}_2 \Vert{}\mathbf{e}\Vert{}^2 \implies r_{\text{linear}} = \frac{2\Vert{}\nabla f(\mathbf{x}_0)\Vert{}}{\Vert{}H(\mathbf{x}_0)\Vert{}_2}$$

As a concrete example, consider the restoring force function of a simple pendulum, $f(\theta) = \sin\theta$:
1. Around $\theta_0 = 0$, the first derivative is $f'(0) = \cos 0 = 1$ and the second derivative is $f''(0) = -\sin 0 = 0$. The quadratic term vanishes, leaving the cubic term $-\frac{1}{6}\theta^3$ dominant (since the denominator of $r_{\text{linear}}$ is zero, we must compare against the cubic term instead).
2. On the other hand, around a tilted operating point $\theta_0 = \frac{\pi}{4} \approx 0.785\text{ rad}$,
   $$f'\left(\frac{\pi}{4}\right) = \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2}, \qquad f''\left(\frac{\pi}{4}\right) = -\sin\frac{\pi}{4} = -\frac{\sqrt{2}}{2}$$
   so the effective radius obtained by comparing against the quadratic term is:
   $$r_{\text{linear}} = \frac{2 \cdot \frac{\sqrt{2}}{2}}{\frac{\sqrt{2}}{2}} = 2.0\text{ rad}$$

However, there is **a trap here that a field engineer must never overlook**. Just $r_{\text{sign}} = \frac{\pi}{2} - \frac{\pi}{4} = \frac{\pi}{4} \approx 0.785\text{ rad}$ beyond $\theta_0 = \frac{\pi}{4} \approx 0.785\text{ rad}$, crossing $\theta = \frac{\pi}{2} \approx 1.571\text{ rad}$ flips the sign of the true gradient $f'(\theta) = \cos\theta$ itself from positive to negative.
For example, in an inverse problem tracking a target output $f_d$ with $f(\theta) = \sin\theta$ (using Jacobian-transpose / gradient feedback $u = -K J(\theta_0)^T (f(\theta) - f_d)$), if you overconfidently assume "half of $r_{\text{linear}} = 2.0\text{ rad}$ ($1.0\text{ rad}$) should be safe" and allow motion up to $\theta = 0.785 + 1.0 = 1.785\text{ rad}$, the positive gradient $J(\theta_0) > 0$ believed by the linear model conflicts with the true negative gradient $f'(\theta) < 0$. The control law then acts in the **opposite direction (positive feedback)** and runs away instead of returning to the target.

* **Remedy:** Treat $r_{\text{linear}}$ strictly as a "local guideline comparing against the quadratic term," and always check the distance $r_{\text{sign}}$ to the boundary (critical point) where higher-order terms flip the gradient's sign. Then, restrict the norm of the target error $\Vert{}\mathbf{e}\Vert{}$ passed to the linear controller to less than half of $\min(r_{\text{linear}}, r_{\text{sign}})$ (by inserting a reference governor that moves the target value in small steps).

### 1.1.3 Sanity-Check Code: Linearization Failure and Gradient Inversion of a Simple Pendulum (NumPy Only)

```python
import numpy as np

print("=== 1.1 Linearization Failure and Gradient Inversion of f(theta)=sin(theta) ===")
theta0 = np.pi / 4          # Reference point: 45 deg (~0.785 rad)
f0 = np.sin(theta0)
J0 = np.cos(theta0)         # Gradient believed by the linear model (+0.707)

# Compare true value, linear approximation, and true gradient as error e [rad] grows
for e in [0.1, 0.5, np.pi / 4, 1.0]:
    theta = theta0 + e
    true_val = np.sin(theta)
    linear_approx = f0 + J0 * e
    true_grad = np.cos(theta)
    if abs(true_grad) < 1e-12:
        warning = " <-- Critical point (zero gradient!)"
    elif true_grad < 0:
        warning = " <-- Gradient inversion (runaway via positive feedback!)"
    else:
        warning = ""
    print(f"Error e={e:5.3f} rad (theta={np.degrees(theta):5.1f} deg) | "
          f"True={true_val:6.3f}, Linear={linear_approx:6.3f} | "
          f"True grad={true_grad:6.3f}{warning}")
## 1.2 "Proof of Stability" via Lyapunov Functions and "Energy Dissipation Failure"

### 1.2.1 Proof of Lyapunov's Direct Method

For a physical error $\mathbf{e} \in \mathbb{R}^n$, we define a scalar function $V(\mathbf{e}) = \frac{1}{2}\mathbf{e}^T P \mathbf{e}$ representing the virtual "energy" of the system, where $P$ is a symmetric positive definite matrix ($P = P^T$ and all eigenvalues $\lambda_i(P) > 0$).

1. **Positive Definiteness & Radial Unboundedness:** $V(\mathbf{0}) = 0$, and for any $\mathbf{e} \neq \mathbf{0}$, the Rayleigh quotient property gives
   $$\frac{1}{2}\lambda_{\min}(P)\Vert{}\mathbf{e}\Vert{}^2 \le V(\mathbf{e}) \le \frac{1}{2}\lambda_{\max}(P)\Vert{}\mathbf{e}\Vert{}^2$$
   so $V(\mathbf{e}) > 0$. Moreover, since $\lambda_{\min}(P) > 0$, we have $V(\mathbf{e}) \to \infty$ as $\Vert{}\mathbf{e}\Vert{} \to \infty$ (**radial unboundedness**).
2. **Negative Definiteness of the Time Derivative:** Differentiate $V(\mathbf{e})$ with respect to time along the equation of motion $\dot{\mathbf{e}} = \mathbf{f}(\mathbf{e})$. Since $P$ is symmetric:

$$\dot{V}(\mathbf{e}) = \frac{1}{2}\dot{\mathbf{e}}^T P \mathbf{e} + \frac{1}{2}\mathbf{e}^T P \dot{\mathbf{e}} = \mathbf{e}^T P \dot{\mathbf{e}} = \mathbf{e}^T P \mathbf{f}(\mathbf{e})$$

Substituting the linear feedback $\mathbf{f}(\mathbf{e}) = (A - BK)\mathbf{e}$, note that $\mathbf{e}^T P (A - BK) \mathbf{e}$ is a scalar, so it equals its own transpose $(\mathbf{e}^T P (A - BK) \mathbf{e})^T = \mathbf{e}^T (A - BK)^T P^T \mathbf{e} = \mathbf{e}^T (A - BK)^T P \mathbf{e}$. Taking the average of both expressions lets us rewrite it in symmetric matrix form:

$$\dot{V}(\mathbf{e}) = \frac{1}{2}\mathbf{e}^T P(A - BK)\mathbf{e} + \frac{1}{2}\mathbf{e}^T (A - BK)^T P \mathbf{e} = \frac{1}{2}\mathbf{e}^T \left( (A - BK)^T P + P(A - BK) \right) \mathbf{e}$$

When this satisfies the Lyapunov equation $(A - BK)^T P + P(A - BK) = -Q$ (where $Q$ is a symmetric positive definite matrix; the necessary and sufficient condition for a unique symmetric positive definite solution $P$ to exist is that all eigenvalues of $A - BK$ have strictly negative real parts):

$$\dot{V}(\mathbf{e}) = -\frac{1}{2}\mathbf{e}^T Q \mathbf{e} \le -\frac{1}{2}\lambda_{\min}(Q)\Vert{}\mathbf{e}\Vert{}^2 < 0 \quad (\forall \mathbf{e} \neq \mathbf{0})$$

Because the energy $V(\mathbf{e}) > 0$ remains radially unbounded while strictly decreasing, global asymptotic convergence $\mathbf{e}(t) \to \mathbf{0}$ as $t \to \infty$ is proved.

### 1.2.2 Failure Condition (Limit of the Region of Attraction) and Remedy

* **Derivation of Failure Condition:** Real motors have a maximum torque limit $\tau_{\max}$, so the control input passes through a saturation function $\operatorname{sat}(u) = \operatorname{clip}(u, -\tau_{\max}, \tau_{\max})$. In an unstable open-loop system (e.g., an undamped inverted pendulum model $\ddot{e} = a e - b \operatorname{sat}(k e)$ with $a > 0, b > 0, k > 0$, assuming $bk \ge a$ so it does not go unstable before saturating), once the error grows such that $\vert{}ke\vert{} > \tau_{\max}$, the control effort caps at a constant $b\tau_{\max}$, whereas the destabilizing gravity term $ae$ continues to grow linearly with the error. Therefore, **starting from rest ($\dot{e} = 0$) or with an outward velocity ($e\dot{e} \ge 0$)**, in the region

$$a\vert{}e\vert{} > b\tau_{\max} \iff \vert{}e\vert{} > \frac{b\tau_{\max}}{a}$$

(outside the Region of Attraction, ROA), the sign of acceleration is locked in the direction that expands the error, making recovery physically impossible regardless of the control law (fall confirmed). Under the assumption $bk \ge a$, the boundary $e_{\text{ROA}} = \frac{b\tau_{\max}}{a}$ is guaranteed to be saturated ($k e_{\text{ROA}} \ge \tau_{\max}$).
* **Remedy:** Always calculate the static boundary of the Region of Attraction $e_{\text{ROA}} = \frac{b\tau_{\max}}{a}$ at design time. Accounting for momentum (velocity) as well, set a hard limit (mechanical stopper or pre-deceleration boundary) at $50\%$ of that value (a safety factor of 2).

### 1.2.3 Sanity-Check Code: Torque Saturation and ROA Failure of an Inverted Pendulum (NumPy Only)

```python
import numpy as np

print("=== 1.2 Torque Saturation and Region of Attraction (ROA) Failure ===")
a, b, k, tau_max = 10.0, 1.0, 20.0, 3.0  # Satisfies b*k = 20.0 >= a = 10.0
e_roa = (b * tau_max) / a  # 0.30 rad
print(f"Theoretical static limit e_ROA = {e_roa:.2f} rad")

for e_init in [0.15, 0.35]:  # Inside 50% safety margin vs. outside the limit
    e, v = e_init, 0.0
    dt = 0.01
    for _ in range(150):  # 1.5s simulation (makes divergence clearly visible)
        u = np.clip(k * e, -tau_max, tau_max)
        acc = a * e - b * u
        v += acc * dt
        e += v * dt
    # This model has no damping (D term), so it sustains oscillation inside the safe region
    status = "Recoverable (no fall / undamped oscillation)" if abs(e) < 1.0 else "Fall / Divergence!"
    print(f"Initial error e0={e_init:.2f} rad (at rest) -> after 1.5s e={e:8.2f} rad | {status}")
```
# Chapter 2 Traps of the Finite Box: Digital Computers, Discretization, and the Wall of Asynchrony

In Chapter 1, we saw how "pure mathematics"—which assumes continuity and infinite precision—bares its fangs at the boundaries of reality. In this chapter, we unravel the disconnect between software and physics that occurs the moment those equations are forced into a "box with finite memory and a discrete clock" (a microcontroller or PC).

## 2.1 Accumulation of "Almost Zero": Floating-Point Error and Loss of Significance

In the mathematical world, $0.1 + 0.2 = 0.3$ and $(10^{16} + 1) - 10^{16} = 1$. However, IEEE 754 floating-point numbers (`float64` / `float32`) in computers merely approximate real numbers with a limited number of bits (`float32` has 23 explicit mantissa bits + 1 implicit bit = 24 effective bits, with machine epsilon $\epsilon_{\text{mach}} = 2^{-23} \approx 1.19 \times 10^{-7}$).

* **Theory:** By repeatedly integrating (accumulating), the current position or angle can be obtained accurately ($\mathbf{x}_{t+1} = \mathbf{x}_t + \mathbf{v}_t \Delta t$).
* **Proof of Failure Conditions (Domain of Validity):** For a floating-point number $X \in [2^k, 2^{k+1})$, the spacing between adjacent representable values (the weight of the least significant bit: ULP) is $\operatorname{ULP}(X) = 2^{k-23}$ in `float32`. When adding a small value $\Delta x$ to a large value $X$, if $\vert{}\Delta x\vert{}$ falls below half of $\operatorname{ULP}(X)$, i.e.,

$$\vert{}\Delta x\vert{} < \frac{1}{2}\operatorname{ULP}(X)$$

bit alignment (right-shifting) and round-to-nearest-even completely destroy the information in $\Delta x$, resulting in $X \oplus \Delta x = X$ (the same result as adding zero: loss of significance / absorption). In particular, when $X$ is a power of 2 ($X = 2^k$), $\operatorname{ULP}(X) = X\epsilon_{\text{mach}}$, so the boundary matches $\frac{\vert{}\Delta x\vert{}}{X} < \frac{1}{2}\epsilon_{\text{mach}} = 2^{-24} \approx 5.96 \times 10^{-8}$.

For example, when accumulating a tiny displacement $\Delta x = 0.1\text{ mm}$ every $1\text{ ms}$ in `float32`, rounding distortion actually begins even before complete absorption:
1. Once $X = 2^{20} \approx 1.05 \times 10^6\text{ mm}$ (approx. $1.05\text{ km}$), $\operatorname{ULP}(X) = 2^{-3} = 0.125\text{ mm}$, so `float32(0.1)` is rounded up to $0.125\text{ mm}$ on every single step ($+25\%$ inflation).
2. Once $X \ge 2^{21} \approx 2.10 \times 10^6\text{ mm}$ (approx. $2.10\text{ km}$), $\operatorname{ULP}(X) = 2^{-2} = 0.25\text{ mm}$. Since the half-step $0.125\text{ mm} > 0.1\text{ mm}$, $\Delta x = 0.1\text{ mm}$ is completely truncated to zero, and the robot can no longer recognize its own movement.

Furthermore, when subtraction between two nearly equal numbers drastically reduces the number of significant digits (catastrophic cancellation), the denominator of a normalization calculation ($\mathbf{e} / \Vert{}\mathbf{e}\Vert{}$) suddenly becomes zero, producing `NaN` (Not a Number).
* **Real-World Accident Example:** In autonomous mobile robots or industrial machinery operating for long periods, accumulated odometry (distance traveled) or integral terms suffer rounding-error accumulation and loss of significance, causing sudden loss of control and runaway. (The 1991 Patriot missile interception failure was also caused by accumulating the truncation error of the binary representation of $0.1$ seconds over a long duration in a 24-bit **fixed-point** register.)
* **Remedy:** Always compute coordinates and time as relative errors $\mathbf{e}$ reset to an origin at your current location (the Tanden / robot body itself) rather than as absolute (world) coordinates. And always insert an epsilon (`+ 1e-8`) or `np.clip` guard before any division.

## 2.2 The Illusion of Continuous Time: Sampling Period $\Delta t$ and Discretization Divergence

The differential equation $\dot{\mathbf{e}} = f(\mathbf{e})$ assumes that "time flows infinitely finely." However, actual programs can only observe and update the world at discrete moments (discrete time $t_k = k\Delta t$), such as via `time.sleep(0.05)`.

* **Theory:** Writing $\dot{e} = -Ke$ to pull the system toward a target with gain $K > 0$ (or push it away from an obstacle with strong repulsion) causes the system to converge smoothly to the target value.
* **Proof of Failure Conditions (Domain of Validity):** Discretizing with the forward Euler method yields the recurrence relation

$$e_{k+1} = e_k - K\Delta t \, e_k = (1 - K\Delta t) e_k = (1 - K\Delta t)^{k+1} e_0$$

The necessary and sufficient condition for this geometric sequence to converge to zero is that the absolute value of the common ratio is less than 1:

$$\vert{}1 - K\Delta t\vert{} < 1 \iff -1 < 1 - K\Delta t < 1 \iff 0 < K\Delta t < 2$$

1. Region $1 < K\Delta t < 2$: The common ratio becomes negative, so the system overshoots the target on every step, oscillating with flipped signs while decaying.
2. Region $K\Delta t \ge 2$: $\vert{}1 - K\Delta t\vert{} \ge 1$, so the amplitude of the error grows exponentially at each step, causing numerical explosion (discretization divergence). When repulsion spikes near an obstacle and a single step's displacement jumps right past the obstacle's thickness (passing through / tunneling), it is driven by the exact same discretization principle.
* **Real-World Accident Example:** A robot approaching an obstacle calculates an excessive repulsion force that teleports its computed position to "the other side of the obstacle" on the next instant, driving it straight into the obstacle. Or a motor enters violent micro-vibration (chattering) and burns out its gears.
* **Remedy:** Acknowledge the limit of the control period $\Delta t$, and always implement Kinematic Clipping (`np.clip`) to forcibly clamp the maximum change per step to a physical limit (stride length or maximum motor angular velocity $\times \Delta t$).

## 2.3 "Simultaneous" Does Not Exist: Asynchronous Threads and the Deadlock Trap

In real robots and systems, sensors with completely different processing speeds run on staggered schedules: audio (takes seconds), camera images (tens of milliseconds), and foot-level LiDAR/IMU (a few milliseconds).

* **Theory:** Gather all sensor values into the latest consistent state, integrate them, and decide the next action.
* **Failure Conditions (Domain of Validity):**
  1. **Blind Progression from Blocking Waits:** If the main control loop waits for a slow process (heavy image recognition or communication wait taking time $T_{\text{slow}}$) to finish, the system barrels forward blindly by inertia for a distance $v \cdot T_{\text{slow}}$ during those hundreds of milliseconds.
  2. **Race Conditions:** Spawning threads without discipline and overwriting shared variables causes torn reads: in a 3D vector $(e_x, e_y, e_z)$, $e_x$ might be updated to a new timestamp while $e_y, e_z$ remain at an old timestamp, synthesizing a phantom vector pointing in a nonexistent direction.
  3. **Deadlocks (Permanent Freeze):** If multiple threads enter a circular wait—holding Lock A while waiting for Lock B, and holding Lock B while waiting for Lock A—the entire control loop halts forever, either freezing or running away while holding the last output command.
* **Real-World Accident Example:** While the CPU is tied up with speech recognition ("Watch out!") or camera classification, floor/step detection (LiDAR) is blocked, and the robot falls down a staircase. Or lock contention on shared data halts the motor control thread, leaving the previous torque command applied continuously.
* **Remedy:** Completely decouple the high-speed loop governing survival (reflexes, emergency stop, foot-level avoidance: System 1) asynchronously from the low-speed loop governing situational judgment and dialogue (System 2). Inside shared memory (`threading.Lock`), only copy variables (take a snapshot) to keep lock hold times in the microsecond range. Additionally, forbid nested locks in principle (if multiple locks are unavoidable, strictly fix the acquisition order across all threads) and use timeout-guarded acquisition to prevent permanent freezes from deadlocks.

## 2.4 Chapter 2 Simulation Code (NumPy Only)

```python
import numpy as np

print("=== 2.1 Reproducing Loss of Significance ===")
big_val_32 = np.float32(1e7)  # ~10 km in mm (ULP = 1.0, half-step 0.5 > 0.1)
tiny_step_32 = np.float32(0.1)

for _ in range(10000):
    big_val_32 += tiny_step_32

print(f"Expected value: {1e7 + 10000 * 0.1}")
print(f"float32 result: {big_val_32}  <-- Tiny displacement vanished (robot stops moving)")

# Remedy: Accumulate in relative error (reset to Tanden origin)
local_pos = np.float32(0.0)
for _ in range(10000):
    local_pos += tiny_step_32
print(f"Accumulated in relative coords: {local_pos:.3f}  <-- Avoided vanishing displacement (only binary rounding remains)\n")

print("=== 2.2 Reproducing Discretization Divergence and Obstacle Tunneling ===")
def simulate_wall(dt, K, use_clipping=False):
    x = 1.0          # Initial position (1 m from wall)
    v = -4.0         # Approaching wall rapidly at 4.0 m/s
    max_step = 0.05  # Remedy: Max displacement per step (physical limit 5 cm)

    for step in range(20):
        a_repulsion = K / (max(x, 1e-4) ** 2)
        v += a_repulsion * dt
        dx = v * dt

        if use_clipping:
            dx = np.clip(dx, -max_step, max_step)
            # Prevent velocity windup (pair with physical braking deceleration limits on real hardware)
            v = dx / dt

        x += dx
        if x <= 0:
            return f"Step {step}: Wall collision / penetration! (x = {x:.3f})"
        if x > 5.0:
            return f"Step {step}: Diverged to infinity via excessive repulsion! (x = {x:.3f})"
    return f"20 steps complete: Safely decelerated and avoided (final x = {x:.3f})"

print("[No guard] dt=0.1s, K=0.5, v0=-4.0:", simulate_wall(dt=0.1, K=0.5, use_clipping=False))
print("[Guarded]  dt=0.1s, K=0.5, v0=-4.0:", simulate_wall(dt=0.1, K=0.5, use_clipping=True))
```
# Chapter 3 Eliminating "Heavy Computation" with Geometry (Tanden-Origin Spherical Coordinates and the Law of Cosines)

The theme of this chapter is "the wisdom of designing without relying on computational resources." Before piling on expensive GPUs or complex numerical optimization solvers, we derive a technique that erases heavy matrix computations (the inverse matrix $J^{-1}$) right off the page simply by changing how we set up our coordinate system (our point of view) and applying elementary geometry. Throughout this chapter, $\mathbf{e}$ continues to represent the physical error vector measured from the center of the body.

## 3.1 Abandoning World Coordinates and Shifting to the "Tanden Origin (Egocentric Polar Coordinates)"

### 3.1.1 Definition and Proof of the Cartesian-to-Spherical Transformation

Place the origin $O(0, 0, 0)$ at the center of the body (the **Tanden**), and define a right-handed Cartesian frame with $+x$ pointing forward, $+y$ pointing left, and $+z$ pointing vertically upward. Any target point $P(x, y, z)$ in space (i.e., the physical error vector $\mathbf{e} = (x, y, z)^T$ viewed from the Tanden) is expressed in spherical coordinates $(R, \Theta, \Phi)$ using the distance from the origin $R$, the horizontal rotation angle (azimuth) $\Theta$, and the elevation angle from the horizontal plane $\Phi$.

Let $H(x, y, 0)$ be the foot of the perpendicular dropped from $P$ to the $xy$-plane, and let $Q(x, 0, 0)$ be the foot of the perpendicular dropped from $H$ to the $x$-axis.
1. In right triangle $\triangle OQH$, the Pythagorean theorem gives the projected distance $r = OH$ on the $xy$-plane:
   $$r = \sqrt{x^2 + y^2}$$
2. Next, applying the Pythagorean theorem to right triangle $\triangle OHP$ in the vertical plane yields the 3D straight-line distance (radius) $R = OP$ from the origin to $P$:
   $$R = \sqrt{r^2 + z^2} = \sqrt{x^2 + y^2 + z^2}$$
3. Since the azimuth $\Theta$ is measured from the $+x$-axis toward the $+y$-axis, the trigonometric ratios of $\triangle OQH$ give, for $r > 0$:
   $$\cos\Theta = \frac{x}{r}, \quad \sin\Theta = \frac{y}{r} \implies \Theta = \operatorname{atan2}(y, x)$$
4. Since the elevation $\Phi$ is the angle looking up from the $xy$-plane (segment $OH$) to segment $OP$, the trigonometric ratios of $\triangle OHP$ give, for $R > 0$:
   $$\cos\Phi = \frac{r}{R}, \quad \sin\Phi = \frac{z}{R} \implies \Phi = \operatorname{atan2}\left(z, \sqrt{x^2 + y^2}\right)$$

Conversely, transforming from spherical coordinates $(R, \Theta, \Phi)$ back to Cartesian coordinates $(x, y, z)$ is uniquely determined by substituting these ratios:

$$\begin{aligned} x &= r\cos\Theta = R\cos\Phi\cos\Theta \\ y &= r\sin\Theta = R\cos\Phi\sin\Theta \\ z &= R\sin\Phi \end{aligned}$$

### 3.1.2 Derivation of the Jacobian Matrix and Proof of Singularities (Why We Discard the Matrix Inverse)

In conventional control engineering, to obtain small changes in spherical parameters $(\Delta R, \Delta \Theta, \Delta \Phi)^T$ from a small displacement of the target $(\Delta x, \Delta y, \Delta z)^T$, one differentiates the transformation equations to form the Jacobian matrix $J$ and computes its inverse $J^{-1}$ at every step. Let us actually compute the partial derivatives to derive $J$:

$$J = \frac{\partial (x, y, z)}{\partial (R, \Theta, \Phi)} = \begin{pmatrix} \frac{\partial x}{\partial R} & \frac{\partial x}{\partial \Theta} & \frac{\partial x}{\partial \Phi} \\ \frac{\partial y}{\partial R} & \frac{\partial y}{\partial \Theta} & \frac{\partial y}{\partial \Phi} \\ \frac{\partial z}{\partial R} & \frac{\partial z}{\partial \Theta} & \frac{\partial z}{\partial \Phi} \end{pmatrix} = \begin{pmatrix} \cos\Phi\cos\Theta & -R\cos\Phi\sin\Theta & -R\sin\Phi\cos\Theta \\ \cos\Phi\sin\Theta & R\cos\Phi\cos\Theta & -R\sin\Phi\sin\Theta \\ \sin\Phi & 0 & R\cos\Phi \end{pmatrix}$$

Let us compute the determinant $\det(J)$ by cofactor expansion along the third row:

$$\begin{aligned} \det(J) &= \sin\Phi \begin{vmatrix} -R\cos\Phi\sin\Theta & -R\sin\Phi\cos\Theta \\ R\cos\Phi\cos\Theta & -R\sin\Phi\sin\Theta \end{vmatrix} + R\cos\Phi \begin{vmatrix} \cos\Phi\cos\Theta & -R\cos\Phi\sin\Theta \\ \cos\Phi\sin\Theta & R\cos\Phi\cos\Theta \end{vmatrix} \\ &= \sin\Phi \left( R^2\sin\Phi\cos\Phi\sin^2\Theta + R^2\sin\Phi\cos\Phi\cos^2\Theta \right) \\ &\quad + R\cos\Phi \left( R\cos^2\Phi\cos^2\Theta + R\cos^2\Phi\sin^2\Theta \right) \\ &= R^2\sin^2\Phi\cos\Phi (\sin^2\Theta + \cos^2\Theta) + R^2\cos^3\Phi (\cos^2\Theta + \sin^2\Theta) \\ &= R^2\cos\Phi (\sin^2\Phi + \cos^2\Phi) \\ &= R^2\cos\Phi \end{aligned}$$

* **Theory:** Computing the inverse matrix $J^{-1} = \frac{1}{\det(J)}\operatorname{adj}(J)$ yields the exact rates of change of the spherical parameters from the target velocity vector in Cartesian coordinates.
* **Failure Conditions (Domain of Validity):** When $\det(J) = R^2 \cos\Phi = 0$—that is, at **$R = 0$ (the exact center of the Tanden)** or **$\Phi = \pm \frac{\pi}{2}$ (the zenith/nadir singularities straight up or down)**—we have $\det(J) = 0$ and the inverse matrix $J^{-1}$ ceases to exist. Furthermore, in their neighborhood ($R\cos\Phi \approx 0$), the denominator becomes tiny, so slight sensor noise $\Delta x, \Delta y$ causes $\Delta\Theta \propto \frac{1}{R\cos\Phi}\sqrt{\Delta x^2 + \Delta y^2}$ to explode toward infinity (the mathematical essence of gimbal lock).
* **Remedy:** Stop using differentiation (the inverse Jacobian) to "integrate small changes into the next angle." Instead, compute the spherical coordinates $(R, \Theta, \Phi)$ directly and algebraically in one shot from $(x, y, z)$ using $\operatorname{atan2}$ and square roots (relying on direct algebraic conversion rather than derivatives or matrix inversion). However, even in analytical coordinate conversion, the azimuth $\Theta = \operatorname{atan2}(y, x)$ jumps wildly with sensor noise near $r = \sqrt{x^2 + y^2} \approx 0$, so always pair it with a guard that holds the previous $\Theta$ when $r < \epsilon$. Moreover, keeping the coordinate frame pinned to the Tanden origin simultaneously eliminates the "loss of significance in huge world coordinates" shown in Chapter 2.

---

## 3.2 Solving 2-Link Inverse Kinematics Using Only the "Law of Cosines"

### 3.2.1 Proof of the Law of Cosines and Derivation of Joint Angles

Let the root joint (shoulder or hip) be a local origin $O'$ (translated from the Tanden origin $O$ in Section 3.1 to the joint position), the intermediate joint (elbow or knee) be $E$, and the end-effector (hand or foot) be $P$. Denote the link lengths by $O'E = L_1$ and $EP = L_2$, and the straight-line distance from the local origin to the end-effector by $O'P = R$.

In $\triangle O'EP$, drop a perpendicular $PH$ from vertex $P$ to side $O'E$ (or its extension). Let the interior angle of the intermediate joint be $\angle O'EP = \gamma$; then the exterior angle is $\angle PEH = \pi - \gamma$.

1. In right triangle $\triangle EHP$:
   $$PH = L_2\sin(\pi - \gamma) = L_2\sin\gamma, \quad EH = L_2\cos(\pi - \gamma) = -L_2\cos\gamma$$
   (*$EH$ is treated as a **signed length**, which is negative when $\gamma$ is acute.*)
2. Apply the Pythagorean theorem to right triangle $\triangle O'HP$. With hypotenuse $O'P = R$, base $O'H = O'E + EH = L_1 - L_2\cos\gamma$, and height $PH = L_2\sin\gamma$, the following holds (including signs, whether $\gamma$ is acute or obtuse):

$$\begin{aligned} R^2 &= (L_1 - L_2\cos\gamma)^2 + (L_2\sin\gamma)^2 \\ &= L_1^2 - 2L_1 L_2\cos\gamma + L_2^2\cos^2\gamma + L_2^2\sin^2\gamma \\ &= L_1^2 + L_2^2 - 2L_1 L_2\cos\gamma \end{aligned}$$

Solving this equation for $\cos\gamma$ uniquely gives the interior angle $\gamma$ of the intermediate joint (elbow/knee):

$$\cos\gamma = \frac{L_1^2 + L_2^2 - R^2}{2L_1 L_2}$$

Now, if we define the flexion angle $\theta_2 = 0$ when the elbow or knee is "fully straight," then $\gamma = \pi - \vert{}\theta_2\vert{}$, so $\cos\gamma = \cos(\pi - \vert{}\theta_2\vert{}) = -\cos\theta_2$. Therefore, the magnitude of the flexion angle is:

$$\cos\theta_2 = \frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2} \implies \vert{}\theta_2\vert{} = \arccos\left(\frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2}\right)$$

Next, the opening angle $\alpha = \angle EO'P$ of the root joint (shoulder/hip) relative to the reference line $O'P$ is immediately derived from the same law of cosines, $L_2^2 = L_1^2 + R^2 - 2 L_1 R \cos\alpha$ (assuming $R > 0$; when $L_1 = L_2$ and $R = 0$, the denominator becomes zero, so the clipping in Section 3.2.2 is mandatory):

$$\cos\alpha = \frac{L_1^2 + R^2 - L_2^2}{2L_1 R} \implies \alpha = \arccos\left(\frac{L_1^2 + R^2 - L_2^2}{2L_1 R}\right)$$

Thus, once the direction angle (elevation $\Phi$) of the end-effector is known, the absolute angle $\theta_1$ of the root joint and the flexion angle $\theta_2$ of the intermediate joint are found using only addition and subtraction, choosing signs according to the posture (elbow-up / elbow-down):

$$\theta_1 = \Phi \pm \alpha, \qquad \theta_2 = \mp \arccos\left(\frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2}\right) \quad (\text{matching signs})$$

### 3.2.2 Proof of Failure Conditions (Physical Reach Limits) via the Triangle Inequality

* **Theory:** Using the $\arccos$ formulas above, joint angles $(\theta_1, \theta_2)$ can be computed instantly for any target distance $R$ without matrix operations.
* **Failure Conditions (Domain of Validity):** The real-valued domain of $\arccos(u)$ is $-1 \le u \le 1$. Substituting the expression for $\cos\theta_2$ and solving the inequality:

$$-1 \le \frac{R^2 - L_1^2 - L_2^2}{2L_1 L_2} \le 1$$

Multiplying through by the positive denominator $2 L_1 L_2 > 0$:

$$-2L_1 L_2 \le R^2 - L_1^2 - L_2^2 \le 2L_1 L_2$$

Adding $L_1^2 + L_2^2$ to all sides:

$$(L_1 - L_2)^2 \le R^2 \le (L_1 + L_2)^2$$

Taking square roots (since $R \ge 0$), the **triangle inequality** of Euclidean geometry emerges directly:

$$\vert{}L_1 - L_2\vert{} \le R \le L_1 + L_2$$

* When $R > L_1 + L_2$: Even fully extended, the arm cannot reach the target ($\cos\theta_2 > 1$, causing `NaN` and a halt).
* When $R < \vert{}L_1 - L_2\vert{}$: The target is too close to the body; even maximally folded, the hand cannot pull back far enough ($\cos\theta_2 < -1$, also causing `NaN`).
* Furthermore, right before the boundary $R = L_1 + L_2$ (the full-extension singularity), the derivative $\frac{d}{du}\arccos(u) = -\frac{1}{\sqrt{1 - u^2}}$ diverges to $-\infty$, meaning trying to extend the hand by just 1 mm demands infinite joint angular velocity.
* **Remedy:** Turn the triangle inequality derived from our thought experiment directly into a defensive wall in code. Before passing the target distance $R$ into the law of cosines, always apply clipping (`np.clip`) with a physical safety margin $\epsilon > 0$ (e.g., 1–2% of link length). Moreover, in implementation, apply a double clip `np.clip(..., -1.0, 1.0)` to the argument of `np.arccos` itself to guard against floating-point rounding values like `1.0000000000000002`.

$$R_{\text{safe}} = \operatorname{clip}\left(R,\; \vert{}L_1 - L_2\vert{} + \epsilon,\; L_1 + L_2 - \epsilon\right)$$

---

## 3.3 The Trap of Rotation Representations: Proof of Rodrigues' Rotation Formula and the Quaternion Milestone

### 3.3.1 Geometric Derivation of Rodrigues' Rotation Formula

Let $\mathbf{n}$ ($\Vert{}\mathbf{n}\Vert{} = 1$) be the unit vector along the rotation axis, $\mathbf{v}$ be any 3D vector to be rotated, and $\psi$ be the rotation angle (positive by the right-hand rule).

1. Orthogonally decompose $\mathbf{v}$ into a component parallel to the axis $\mathbf{v}_{\parallel}$ and a component perpendicular to it $\mathbf{v}_{\perp}$:
   $$\mathbf{v}_{\parallel} = (\mathbf{v} \cdot \mathbf{n})\mathbf{n}, \quad \mathbf{v}_{\perp} = \mathbf{v} - (\mathbf{v} \cdot \mathbf{n})\mathbf{n}$$
2. Rotating $\mathbf{v}$ around axis $\mathbf{n}$ leaves the parallel component completely unchanged ($\mathbf{v}'_{\parallel} = (\mathbf{v} \cdot \mathbf{n})\mathbf{n}$).
3. In the plane perpendicular to the axis, the vector orthogonal to $\mathbf{v}_{\perp}$ with equal length is the cross product $\mathbf{w} = \mathbf{n} \times \mathbf{v} = \mathbf{n} \times \mathbf{v}_{\perp}$. Therefore, rotating $\mathbf{v}_{\perp}$ by angle $\psi$ in this plane is simply a 2D planar rotation:
   $$\mathbf{v}'_{\perp} = \mathbf{v}_{\perp}\cos\psi + \mathbf{w}\sin\psi = \left(\mathbf{v} - (\mathbf{v} \cdot \mathbf{n})\mathbf{n}\right)\cos\psi + (\mathbf{n} \times \mathbf{v})\sin\psi$$
4. Summing the parallel component and the rotated perpendicular component yields **Rodrigues' rotation formula**:
   $$\mathbf{v}' = \mathbf{v}'_{\parallel} + \mathbf{v}'_{\perp} = \mathbf{v}\cos\psi + (\mathbf{n} \times \mathbf{v})\sin\psi + \mathbf{n}(\mathbf{n} \cdot \mathbf{v})(1 - \cos\psi)$$

* **Failure Conditions & Remedy:** When trying to "align the current unit gaze vector $\mathbf{a}$ with a target unit vector $\mathbf{b}$" ($\Vert{}\mathbf{a}\Vert{} = \Vert{}\mathbf{b}\Vert{} = 1$) by forming the rotation axis $\mathbf{n} = \frac{\mathbf{a} \times \mathbf{b}}{\Vert{}\mathbf{a} \times \mathbf{b}\Vert{}}$, if $\mathbf{a}$ and $\mathbf{b}$ are exactly parallel ($\psi = 0$) or antiparallel ($\psi = \pi$), the cross product becomes $\mathbf{a} \times \mathbf{b} = \mathbf{0}$, causing division by zero.
  When the cross-product magnitude satisfies $s = \Vert{}\mathbf{a} \times \mathbf{b}\Vert{} < \epsilon$, branch on the sign of the dot product $c = \mathbf{a} \cdot \mathbf{b}$:
  1. $c > 0$ (same direction): No rotation needed ($\mathbf{v}' = \mathbf{v}$).
  2. $c < 0$ (directly behind, $\psi = \pi$): To reliably flip $\mathbf{a}$ by 180 degrees to $-\mathbf{a}$, we need **a rotation axis $\mathbf{n}$ strictly orthogonal to $\mathbf{a}$** (using a reference vector as a "seed" for the cross product rather than as the axis itself). Prepare two mutually orthogonal unit vectors $\mathbf{u}_{\text{up}}$ and $\mathbf{u}_{\text{right}}$. If $\vert{}\mathbf{a} \cdot \mathbf{u}_{\text{up}}\vert{} < 1 - \delta$ (e.g., $\delta = 10^{-3}$), pick $\mathbf{u}_{\text{seed}} = \mathbf{u}_{\text{up}}$; if nearly parallel, pick $\mathbf{u}_{\text{seed}} = \mathbf{u}_{\text{right}}$. Then rotate by $\psi = \pi$ about
     $$\mathbf{n} = \frac{\mathbf{a} \times \mathbf{u}_{\text{seed}}}{\Vert{}\mathbf{a} \times \mathbf{u}_{\text{seed}}\Vert{}}$$
     This guarantees $\mathbf{a} \cdot \mathbf{n} = 0$ and a nonzero denominator for every orientation in 3D space—a complete guard with zero division-by-zero, missed flips, or fixed points.

### 3.3.2 Supplement: The Quaternion Milestone and Its Limits of Applicability

* **Geometric Meaning:** A quaternion $q = (w, \mathbf{u}) = \left(\cos\frac{\psi}{2},\; \mathbf{n}\sin\frac{\psi}{2}\right)$, discovered by Hamilton in 1843, is simply a "storage box for half-angle trigonometric ratios." Expanding the sandwich product $\mathbf{v}' = q \mathbf{v} q^*$ of a pure imaginary quaternion $(0, \mathbf{v})$ with $q$ and its conjugate $q^* = (w, -\mathbf{u})$ matches Rodrigues' rotation formula identically via the double-angle identities $\cos^2\frac{\psi}{2} - \sin^2\frac{\psi}{2} = \cos\psi$ and $2\sin\frac{\psi}{2}\cos\frac{\psi}{2} = \sin\psi$.
* **Domain of Validity:**
  1. **Scaling Failure from Norm Drift ($\Vert{}q\Vert{} \neq 1$):** If integration error lets $\Vert{}q\Vert{} = 1 + \delta$, the length of the vector computed by $q \mathbf{v} q^*$ inflates/shrinks by $(1+\delta)^2$, physically stretching or compressing the rigid body model. Always renormalize $q \leftarrow q / \Vert{}q\Vert{}$ on every update.
  2. **Shortest-Path Flip from Double Cover ($q$ vs. $-q$):** Since $(-q)\mathbf{v}(-q^*) = q\mathbf{v}q^*$, $q$ and $-q$ represent the exact same orientation. During spherical linear interpolation (SLERP), if $q_1 \cdot q_2 < 0$ is left uncorrected, the robot takes the "long way around" (over 180 degrees, up to nearly 360 degrees) instead of the shortest rotation, twisting its joints apart. Always flip the sign of one quaternion if $q_1 \cdot q_2 < 0$ before interpolating.
  3. **Axis Indeterminacy at 180° ($\psi = \pi$):** When facing straight backward ($\psi = \pi$), $\cos\frac{\pi}{2} = 0$, and no unique shortest great-circle path is defined.

## 3.4 Chapter 3 Verification Code (NumPy Only)

```python
import numpy as np

print("=== 3.1 Zenith Singularity Explosion of Jacobian Inverse J^-1 ===")
R = 1.0
for deg in [45.0, 89.0, 89.999, 90.0]:
    Phi = np.radians(deg)
    det_J = (R ** 2) * np.cos(Phi)
    noise_amplification = 1.0 / max(R * abs(np.cos(Phi)), 1e-16)
    print(f"Elevation {deg:6.3f} deg | det(J) = {det_J:.2e} | Noise amplification = {noise_amplification:.2e}x")

print("\n=== 3.2 Triangle Inequality Violation & Clipping in Law of Cosines ===")
L1, L2 = 0.30, 0.25

def solve_ik_2link(R_target, use_clip=False):
    eps = 0.005
    if use_clip:
        R = np.clip(R_target, abs(L1 - L2) + eps, (L1 + L2) - eps)
    else:
        R = R_target
    cos_theta2 = (R**2 - L1**2 - L2**2) / (2 * L1 * L2)
    if use_clip:
        cos_theta2 = np.clip(cos_theta2, -1.0, 1.0)
    return np.arccos(cos_theta2)

# Note: With use_clip=False, r_test=0.60 and 0.02 trigger
# RuntimeWarning: invalid value encountered in arccos and output nan
for r_test in [0.40, 0.60, 0.02]:
    t2_raw = solve_ik_2link(r_test, use_clip=False)
    t2_safe = solve_ik_2link(r_test, use_clip=True)
    print(f"Target R={r_test:.2f}m | Unclipped: {t2_raw} | Clipped: {np.degrees(t2_safe):.1f} deg")

print("\n=== 3.3 Equivalence of Rodrigues' Rotation Formula and Quaternions ===")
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
# Part 1 Appendix: Lyapunov Stability Analysis and Design Checklist for Avoiding Failure in Practice

## Role of This Appendix: Why the "Lyapunov Function $V$" Becomes a Design Lifeline

When deploying a control system onto real hardware (a microcontroller or DSP), it is a frequent headache that a system converges flawlessly in simulation (continuous time) yet oscillates or diverges on the physical machine. Moreover, in real-world robotics and motor control, situations where "physical constraints prevent adding damping directly to position—damping can only be added to velocity" or "sensor constraints prevent directly observing some state variables or physical parameters" are completely routine.

Lyapunov stability theory is not merely a tool for mathematical proofs. Under these practical constraints, it is a **design checkpoint (safety standard)** used to verify whether "the entire system reliably converges to the origin" and to determine safe gains, sampling periods, and estimator structures.

In this appendix, to make cross-referencing with standard control engineering literature easier, we denote the state error vector as $\mathbf{x} = [x_1, x_2]^T \in \mathbb{R}^2$ (corresponding to the physical error vector $\mathbf{e}$ in Part 1, with units of $[\text{m}]$, $[\text{rad}]$, and their time derivatives). Using a 2D system as our baseline, we organize common theoretical misuses in practice and the correct design methods for $V(\mathbf{x})$, pairing derivations with their failure conditions.

### [Prerequisite] Practical Definition of "Stability" and the 3 Fundamental Conditions

Asymptotic stability of a control system means that **all components** of the state vector $\mathbf{x} = [x_1, x_2, \dots, x_n]^T$ (including internal estimation errors and all other states) **converge simultaneously to the origin ($\mathbf{0}$)**. Under this premise, three strict conditions are imposed on a Lyapunov function candidate $V(\mathbf{x})$:

1. **Positive Definiteness (Zero Blind-Spot Principle):** It must include all state variables (including unobservable internal states and estimation errors), satisfying $V(\mathbf{x}) > 0$ for all $\mathbf{x} \neq \mathbf{0}$ (and $V(\mathbf{0}) = 0$).
2. **Radial Unboundedness (Guarantee of Global Stability):** As $\|\mathbf{x}\| \to \infty$, we must have $V(\mathbf{x}) \to \infty$ (ensuring the state does not spill out of the basin of attraction even for large initial values).
3. **Monotonic Decrease (Guarantee of Energy Dissipation):** In continuous time, $\dot{V}(\mathbf{x}) < 0$; in discrete time (digital implementation), the one-step difference must satisfy $\Delta V_k = V(\mathbf{x}_{k+1}) - V(\mathbf{x}_k) < 0$.

---

## A.1 Checkpoint 1: Verification via the "Discrete-Time Lyapunov Equation" for Digital Implementation

### 1. Theoretical Derivation (The Gap Between Continuous and Discrete Time)

Consider a 2D system that is asymptotically stable in continuous time (e.g., an independent 2-axis position controller):

$$\begin{cases} \dot{x}_1(t) = -a x_1(t) \\ \dot{x}_2(t) = -b x_2(t) \end{cases} \quad (a > 0,\; b > 0)$$

Choosing the Lyapunov function $V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2)$ gives, in continuous time:

$$\dot{V} = x_1\dot{x}_1 + x_2\dot{x}_2 = -a x_1^2 - b x_2^2 < 0 \quad (\forall \mathbf{x} \neq \mathbf{0})$$

so the system appears stable no matter how large the gains $a, b$ are. However, when implemented on a microcontroller with sampling period $T > 0$ (forward Euler method: $\mathbf{x}_{k+1} = \mathbf{x}_k + T\dot{\mathbf{x}}_k$), the state equations are discretized as:

$$\begin{cases} x_{1,k+1} = (1 - aT)x_{1,k} \\ x_{2,k+1} = (1 - bT)x_{2,k} \end{cases}$$

Expanding the one-step energy change $\Delta V_k = V(\mathbf{x}_{k+1}) - V(\mathbf{x}_k)$ carefully step by step yields:

$$\begin{aligned} \Delta V_k &= \frac{1}{2}(x_{1,k+1}^2 + x_{2,k+1}^2) - \frac{1}{2}(x_{1,k}^2 + x_{2,k}^2) \\ &= \frac{1}{2}\left\{(1 - aT)^2 - 1\right\}x_{1,k}^2 + \frac{1}{2}\left\{(1 - bT)^2 - 1\right\}x_{2,k}^2 \\ &= \frac{1}{2}(1 - 2aT + a^2 T^2 - 1)x_{1,k}^2 + \frac{1}{2}(1 - 2bT + b^2 T^2 - 1)x_{2,k}^2 \\ &= \frac{1}{2}aT(aT - 2)x_{1,k}^2 + \frac{1}{2}bT(bT - 2)x_{2,k}^2 \end{aligned}$$

### 2. Failure Condition (Domain of Validity) and Remedy

* **Failure Condition:** Even if the system is stable in continuous time ($a > 0, b > 0$), if you raise gain $a$ to speed up response—or if microcontroller load stretches the sampling period $T$—such that **$aT \ge 2$**, the coefficient of $x_{1,k}^2$ turns non-negative ($\ge 0$). For example, when $a = 1, b = 0.2, T = 2.5$, $x_2$ converges to $0$ while $x_1$ flips sign and diverges to infinity: $1 \to -1.5 \to 2.25 \dots$.
* **Remedy (Discrete-Time Lyapunov Equation):** For digital implementation, instead of the continuous-time equation $A^T P + PA = -Q$, solve for a symmetric positive definite matrix $P$ satisfying the **discrete-time Lyapunov equation** for $\mathbf{x}_{k+1} = A_d \mathbf{x}_k$:

$$A_d^T P A_d - P = -Q \quad (Q > 0 \text{ is any symmetric positive definite matrix})$$

This strictly guarantees $\Delta V_k = \mathbf{x}_k^T (A_d^T P A_d - P)\mathbf{x}_k = -\mathbf{x}_k^T Q \mathbf{x}_k < 0$, allowing you to calculate the exact design limit ("how high can I raise the gain for this sampling period $T$?"—in this example, $0 < aT < 2,\; 0 < bT < 2$) in advance.

---

## A.2 Checkpoint 2: Designing $V(\mathbf{x})$ Under Physical Constraints (Variables Without Direct Damping)

### 1. Theoretical Derivation (LaSalle's Invariance Principle and Cross-Term Design)

It is often assumed that "systems diverge because you forgot to add damping." However, in real physical systems (such as PD control of motor angle $x_1$ and angular velocity $x_2$), the structure of the equation of motion dictates that the derivative of position *is* velocity ($\dot{x}_1 = x_2$); it is physically impossible to insert a direct damping term like $-kx_1$ into the position equation. Damping (viscous friction or D-gain) can only enter the velocity equation $x_2$:

$$\begin{cases} \dot{x}_1 = x_2 & (\text{change in position} = \text{velocity; no direct damping allowed}) \\ \dot{x}_2 = -k_p x_1 - k_d x_2 & (\text{acceleration equation; controlled by P and D gains}) \end{cases} \quad (k_p > 0,\; k_d > 0)$$

For simplicity, we demonstrate two verification steps using the baseline model $k_p = 1, k_d = 1$ ($\dot{x}_1 = x_2,\; \dot{x}_2 = -x_1 - x_2$).

#### Verification Step A: Naive Energy Function and LaSalle's Invariance Principle
First, compute the time derivative of the naive function $V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2)$ corresponding to total physical energy:

$$\dot{V} = x_1\dot{x}_1 + x_2\dot{x}_2 = x_1(x_2) + x_2(-x_1 - x_2) = -x_2^2 \le 0$$

Here $\dot{V}$ is only "negative semidefinite ($\le 0$)," not "negative definite ($< 0$)" (because at any instant where $x_2 = 0$, $\dot{V} = 0$ even if position error $x_1 \neq 0$ remains). The criterion used here is **LaSalle's Invariance Principle**:

> **[Practical Rule: LaSalle's Invariance Principle]**
> For a positive definite, radially unbounded $V(\mathbf{x})$ with $\dot{V}(\mathbf{x}) \le 0$, the system converges to the largest invariant set $M$ contained within the set $E = \{\mathbf{x} \mid \dot{V}(\mathbf{x}) = 0\}$.
> Therefore, if you can confirm that "no trajectory satisfying the equations of motion can remain inside $\dot{V}(\mathbf{x}) \equiv 0$ other than the origin $\mathbf{x} = \mathbf{0}$," then all variables—including those without direct damping—converge to the origin.

1. The set where $\dot{V} = -x_2^2 = 0$ is $E = \{(x_1, x_2) \mid x_2 = 0\}$.
2. If the system stays on set $E$ ($x_2(t) \equiv 0$), its derivative must also be identically zero ($\dot{x}_2(t) \equiv 0$).
3. Substituting $x_2 = 0, \dot{x}_2 = 0$ into the second equation $\dot{x}_2 = -x_1 - x_2$ yields $0 = -x_1 - 0 \implies x_1 = 0$ (because the spring restoring force $-x_1$ acts, it is physically impossible to remain motionless with zero velocity while $x_1 \neq 0$).
4. Hence the largest invariant set is only the origin $M = \{(0, 0)\}$, guaranteeing that the entire system converges to the origin.

#### Verification Step B: Active Design of $V(\mathbf{x})$ with a "Cross Term" (Constructing Strict $\dot{V} < 0$)
When you want to quantitatively evaluate robustness to disturbances or modeling errors (such as guaranteeing a convergence rate), the true power of Lyapunov theory is going beyond LaSalle's principle to *design $V(\mathbf{x})$ itself with a cross term* so that $\dot{V} < 0$ holds strictly. To pull the energy of the undamped variable $x_1$ into $\dot{V}$, add a cross term $\frac{1}{2}x_1 x_2$ (equivalent to solving the Lyapunov equation $A^T P + PA = -Q$ for linear systems):

$$V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2) + \frac{1}{2}x_1 x_2 = \frac{1}{2}\begin{pmatrix} x_1 & x_2 \end{pmatrix}\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}\begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$$

* **[Proof 1] Positive Definiteness of $V(\mathbf{x})$:** Completing the square gives
  $$V(x_1, x_2) = \frac{1}{2}\left(x_1^2 + x_1 x_2 + \frac{1}{4}x_2^2\right) - \frac{1}{8}x_2^2 + \frac{1}{2}x_2^2 = \frac{1}{2}\left(x_1 + \frac{1}{2}x_2\right)^2 + \frac{3}{8}x_2^2$$
  so $V > 0$ holds strictly whenever $(x_1, x_2) \neq (0, 0)$.
* **[Proof 2] Strict Negative Definiteness of $\dot{V}(\mathbf{x})$:**
  $$\begin{aligned} \dot{V} &= x_1\dot{x}_1 + x_2\dot{x}_2 + \frac{1}{2}\dot{x}_1 x_2 + \frac{1}{2}x_1\dot{x}_2 \\ &= x_1 x_2 + x_2(-x_1 - x_2) + \frac{1}{2}x_2^2 + \frac{1}{2}x_1(-x_1 - x_2) \\ &= x_1 x_2 - x_1 x_2 - x_2^2 + \frac{1}{2}x_2^2 - \frac{1}{2}x_1^2 - \frac{1}{2}x_1 x_2 \\ &= -\frac{1}{2}x_1^2 - \frac{1}{2}x_1 x_2 - \frac{1}{2}x_2^2 \\ &= -\frac{1}{2}\left(x_1 + \frac{1}{2}x_2\right)^2 - \frac{3}{8}x_2^2 = -V(x_1, x_2) < 0 \quad ((x_1, x_2) \neq (0, 0)) \end{aligned}$$
  Thus $\dot{V} = -V$, immediately yielding the exponential convergence rate $V(t) = V(0)e^{-t}$.

### 2. Failure Conditions (Domain of Validity) and Remedy

* **Failure Condition 1: Lack of Restoring Force ($k_p = 0$):** If the P-gain is zero ($k_p = 0$) so $\dot{x}_2 = -k_d x_2$, substituting $x_2 = 0, \dot{x}_2 = 0$ into the set $\dot{V} = -k_d x_2^2 = 0$ yields $0 = 0$. Position $x_1$ can sit at any arbitrary constant forever (the invariant set becomes the entire $x_1$-axis, leaving a steady-state error).
* **Failure Condition 2: Excessive Cross Term:** In the general cross-term function
  $$V(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2) + \epsilon x_1 x_2 = \frac{1}{2}\begin{pmatrix} x_1 & x_2 \end{pmatrix}\begin{pmatrix} 1 & \epsilon \\ \epsilon & 1 \end{pmatrix}\begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$$
  if $|\epsilon| \ge 1$ (since the eigenvalues are $1 \pm \epsilon$), an eigenvalue of $P$ becomes zero or negative, destroying the positive definiteness of $V(\mathbf{x})$ itself.
* **Remedy:** For variables without direct damping, always verify the existence of a restoring force ($k_p > 0$) via LaSalle's invariance principle. When you need to guarantee a convergence rate (time constant), construct $\dot{V} \le -\alpha V$ using a cross term (the solution $P$ to a Lyapunov equation) within the range that preserves positive definiteness.

---

## A.3 Checkpoint 3: Eliminating "Apparent Stability" Caused by Design Bugs

When crafting custom $V(\mathbf{x})$ functions in practice (especially in nonlinear or adaptive control), the following two omissions produce fatal bugs where "$\dot{V} < 0$ on paper, yet the real machine diverges."

### 1. Blind Spots (Positive Definiteness Violation): Omitting Variables from $V(\mathbf{x})$

* **Target System:** $\dot{x}_1 = -x_1,\; \dot{x}_2 = +x_2$ (a 2D system containing an unstable internal mode $x_2$).
* **Flawed Design:** Defining $V(x_1, x_2) = \frac{1}{2}x_1^2$ using only the observable $x_1$ gives $\dot{V} = -x_1^2 \le 0$, making the system look stable.
* **Failure Condition (Domain of Validity):** This directly mirrors overlooking an **unobservable unstable mode (internal instability)** in control engineering—for instance, output $x_1$ tracks the target cleanly while an internal integrator or actuator current $x_2$ saturates and explodes.
* **Remedy:** Always include all state variables of the system (including integrator states and internal variables) in $V(\mathbf{x})$, and verify $\mathbf{x} \neq \mathbf{0} \implies V(\mathbf{x}) > 0$.

### 2. The Illusion of Time-Decaying $V(\mathbf{x}, t)$ (Lack of a Uniform Lower Bound)

* **Target System:** $\dot{x}_1 = 0.1 x_1,\; \dot{x}_2 = 0.1 x_2$ (a diverging system with solution $x_i(t) = x_{i,0}e^{0.1t}$).
* **Flawed Design:** In time-varying gain or adaptive control analysis, attaching a shrinking weight like $V(x_1, x_2, t) = (x_1^2 + x_2^2)e^{-t}$ yields, at all times:
  $$\dot{V} = 2(0.1 x_1^2 + 0.1 x_2^2)e^{-t} - (x_1^2 + x_2^2)e^{-t} = -0.8(x_1^2 + x_2^2)e^{-t} < 0$$
* **Failure Condition (Domain of Validity):** Because the yardstick (evaluation metric) itself is shrinking by $e^{-t}$, the number appears to decrease even while the actual state $\mathbf{x}(t)$ diverges.
* **Remedy:** For non-autonomous systems (explicitly dependent on time), always verify that there exists a time-independent positive definite lower bound $W_1(\mathbf{x})$ such that $0 < W_1(\mathbf{x}) \le V(\mathbf{x}, t)$.

---

## A.4 Checkpoint 4: Designing Augmented $V$ Functions When States or Parameters Are Unobservable

In practice, it is common to omit a tachometer (velocity sensor) due to cost or space limits, or to deal with unknown, changing object masses and friction coefficients. When substituting estimated values ($\hat{\mathbf{x}}$ or $\hat{\theta}$) for unobservable variables, we design an **augmented Lyapunov function** that includes not only the control error $\mathbf{x}$ but also the estimation error $\tilde{\mathbf{x}}$.

### 1. Partially Unobservable States (State Observer + Composite Lyapunov Function)

When only position $x_1$ is measured and velocity $x_2$ is unobservable, we use an observer estimate $\hat{x}_2$ for state feedback ($\mathbf{u} = -K\hat{\mathbf{x}}$). Defining estimation error $\tilde{\mathbf{x}} = \mathbf{x} - \hat{\mathbf{x}}$, the closed-loop system becomes:

$$\begin{cases} \dot{\mathbf{x}} = (A - BK)\mathbf{x} + BK\tilde{\mathbf{x}} \\ \dot{\tilde{\mathbf{x}}} = (A - LC)\tilde{\mathbf{x}} \end{cases}$$

Assuming both $A - BK$ and $A - LC$ are designed to be stable (Hurwitz), pick symmetric positive definite matrices $P_c > 0,\; P_o > 0$ satisfying the Lyapunov equations for any $Q_c > 0,\; Q_o > 0$:

$$(A - BK)^T P_c + P_c(A - BK) = -Q_c, \qquad (A - LC)^T P_o + P_o(A - LC) = -Q_o$$

* **Theoretical Derivation:** Construct a **composite Lyapunov function** by adding the observer Lyapunov function $V_o(\tilde{\mathbf{x}}) = \tilde{\mathbf{x}}^T P_o \tilde{\mathbf{x}}$ with weight $\gamma > 0$ to the controller Lyapunov function $V_c(\mathbf{x}) = \mathbf{x}^T P_c \mathbf{x}$:

$$V(\mathbf{x}, \tilde{\mathbf{x}}) = V_c(\mathbf{x}) + \gamma V_o(\tilde{\mathbf{x}}) = \mathbf{x}^T P_c \mathbf{x} + \gamma \tilde{\mathbf{x}}^T P_o \tilde{\mathbf{x}}$$

Computing the time derivative $\dot{V}$ exposes a coupling (cross) term between control and estimation:

$$\begin{aligned} \dot{V} &= \dot{\mathbf{x}}^T P_c \mathbf{x} + \mathbf{x}^T P_c \dot{\mathbf{x}} + \gamma \left(\dot{\tilde{\mathbf{x}}}^T P_o \tilde{\mathbf{x}} + \tilde{\mathbf{x}}^T P_o \dot{\tilde{\mathbf{x}}}\right) \\ &= -\mathbf{x}^T Q_c \mathbf{x} + 2\mathbf{x}^T P_c BK \tilde{\mathbf{x}} - \gamma \tilde{\mathbf{x}}^T Q_o \tilde{\mathbf{x}} \\ &\le -\lambda_{\min}(Q_c)\|\mathbf{x}\|^2 + 2\|P_c BK\|_2\|\mathbf{x}\|\|\tilde{\mathbf{x}}\| - \gamma \lambda_{\min}(Q_o)\|\tilde{\mathbf{x}}\|^2 \end{aligned}$$

To make the right-hand side a negative definite quadratic form (negative discriminant), choose:

$$\gamma > \frac{\|P_c BK\|_2^2}{\lambda_{\min}(Q_c)\lambda_{\min}(Q_o)}$$

In other words, the math directly shows that **designing the observer convergence rate ($\lambda_{\min}(Q_o)$) to be sufficiently faster than the controller response** completely suppresses the coupling term from estimation error.

* **Failure Condition (Domain of Validity) and Remedy:** Pushing observer gain $L$ too high differentiates and amplifies position-sensor measurement noise, shaking the actuator violently (peaking phenomenon / noise amplification). On noisy field hardware (edge AI or small microcontrollers), a highly effective alternative is to "avoid high-gain estimation of unobservable variables and instead confine the system within a bounded region (ISS: Input-to-State Stability) using physical output clipping and hardware damping."

### 2. Unknown Parameters (Back-Calculating the Update Law in Adaptive Control)

When an unknown constant parameter $\theta$ (such as payload mass or road friction) appears in the equation of motion (e.g., $\dot{x} = -x + \theta \phi(x) + u$), compensating with an estimate $\hat{\theta}$ via $u = -\hat{\theta}\phi(x)$ leaves the estimation error $\tilde{\theta} = \theta - \hat{\theta}$ ($\dot{x} = -x + \tilde{\theta}\phi(x)$).

* **Theoretical Derivation:** To monitor both state $x$ and parameter error $\tilde{\theta}$, define (with adaptation gain $\gamma > 0$):

$$V(x, \tilde{\theta}) = \frac{1}{2}x^2 + \frac{1}{2\gamma}\tilde{\theta}^2$$

Since the true value $\theta$ is constant, $\dot{\tilde{\theta}} = -\dot{\hat{\theta}}$. Computing $\dot{V}$ gives:

$$\begin{aligned} \dot{V} &= x\dot{x} + \frac{1}{\gamma}\tilde{\theta}\dot{\tilde{\theta}} \\ &= x\left(-x + \tilde{\theta}\phi(x)\right) - \frac{1}{\gamma}\tilde{\theta}\dot{\hat{\theta}} \\ &= -x^2 + \tilde{\theta}\left(x\phi(x) - \frac{1}{\gamma}\dot{\hat{\theta}}\right) \end{aligned}$$

Because the second term containing the unknown $\tilde{\theta}$ prevents us from guaranteeing $\dot{V} \le 0$, we back-calculate the parameter update law (adaptation law) $\dot{\hat{\theta}}$ so that the expression inside the parentheses cancels to zero:

$$\dot{\hat{\theta}} = \gamma x \phi(x)$$

Substituting this gives $\dot{V} = -x^2 \le 0$, proving that both $x$ and $\tilde{\theta}$ remain bounded. Moreover, if $\phi(x)$ is bounded on bounded sets, then $\dot{x}$ and $\ddot{V} = -2x\dot{x}$ are also bounded (uniform continuity of $\dot{V}$), so by **Barbalat's Lemma**, the state error converges to $x(t) \to 0$ as $t \to \infty$ even without knowing the true value of $\theta$ (*note: unless the input signal is sufficiently rich—the Persistently Exciting (PE) condition—convergence of $\hat{\theta}$ itself to the true $\theta$ is not guaranteed*).

* **Failure Condition (Domain of Validity) and Remedy:** In real environments with disturbances or sensor offsets, $\dot{\hat{\theta}} = \gamma x \phi(x)$ alone causes $\hat{\theta}$ to drift infinitely in one direction (**parameter drift**). In practice, always combine it with a **$\sigma$-modification** adding a forgetting term ($\dot{\hat{\theta}} = \gamma x \phi(x) - \sigma\hat{\theta}$, $\sigma > 0$, trading exact convergence to the origin for Uniform Ultimate Boundedness: UUB) or a **Projection algorithm** that clamps $\hat{\theta}$ within upper and lower bounds.

---

## A.5 Checkpoint 5: Stabilization and Simplification via Coordinate Transformations

Even when it is hard to find a control law achieving $\dot{V} < 0$ in the original state variables $\mathbf{x}$, simply switching to a **new coordinate system $\mathbf{z} = T(\mathbf{x})$** tailored to the control objective can instantly make stabilization and $V(\mathbf{z})$ design trivial.

### 1. Translation to Error Coordinates and Trajectory Tracking

* **Theoretical Derivation:** When tracking a target trajectory $x_d(t)$, defining $V(x) = \frac{1}{2}\|x - x_d(t)\|^2$ in original coordinates mixes the target velocity $\dot{x}_d(t)$ into $\dot{V}$ and breaks monotonic decrease. Instead, redefine the tracking error $e = x - x_d(t)$ as the new state variable, pinning the moving target to the "new origin $e = 0$." Furthermore, bundle position error $e_1$ and velocity error $e_2$ into a single **sliding variable (composite error coordinate)**:

$$s = \lambda e_1 + e_2 \quad (\lambda > 0)$$

This compresses a 2D problem into a simple 1D energy function $V(s) = \frac{1}{2}s^2$: once $s \to 0$ is achieved, the state slides exponentially down to the origin along the constraint manifold $\dot{e}_1 = -\lambda e_1$ (the foundation of sliding mode control and backstepping).
* **Failure Condition and Remedy:** Forcing $s = 0$ with a discontinuous sign function $\operatorname{sgn}(s)$ causes high-frequency **chattering** across $s = 0$ every sampling period $T$ in discrete-time implementation, damaging actuators. In practice, introduce a boundary layer $\Phi > 0$ and replace $\operatorname{sgn}(s)$ with a continuous saturation function $\operatorname{sat}(s/\Phi)$ or $\tanh(s/\Phi)$ to guarantee smooth convergence within a bounded error.

### 2. Rotation to the "Body Frame (Relative Coordinates)" for Mobile Robots

For drones, autonomous vehicles, and mobile robots, constructing a Lyapunov function in a ground-fixed world frame $(X, Y, \theta)$ spawns a swarm of nonlinear $\sin\theta$ and $\cos\theta$ terms, making gain design for $\dot{V} < 0$ extremely difficult.

* **Theoretical Derivation:** Transform into the robot's own local frame (body frame) using the rotation matrix $R(\theta)^T$:

$$\begin{pmatrix} e_x \\ e_y \\ e_\theta \end{pmatrix} = \begin{pmatrix} \cos\theta & \sin\theta & 0 \\ -\sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} X_d - X \\ Y_d - Y \\ \theta_d - \theta \end{pmatrix}$$

Differentiating in this frame yields $\dot{e}_x = \omega e_y - v + v_d\cos e_\theta$, $\dot{e}_y = -\omega e_x + v_d\sin e_\theta$, and $\dot{e}_\theta = \omega_d - \omega$. Defining the Lyapunov function (with $k_y > 0$) using trigonometric functions for the heading error:

$$V = \frac{1}{2}(e_x^2 + e_y^2) + \frac{1}{k_y}(1 - \cos e_\theta)$$

the cross terms $\pm\omega e_x e_y$ cancel out cleanly upon differentiation:

$$\dot{V} = e_x(v_d\cos e_\theta - v) + \frac{\sin e_\theta}{k_y}\left(k_y v_d e_y + \omega_d - \omega\right)$$

Therefore, choosing forward speed $v$ and angular velocity $\omega$ with design gains $k_x, k_y, k_\theta > 0$ as

$$v = v_d\cos e_\theta + k_x e_x, \qquad \omega = \omega_d + v_d\left(k_y e_y + k_\theta\sin e_\theta\right)$$

(Kanayama's tracking law) gives $\dot{V} = -k_x e_x^2 - \frac{k_\theta v_d}{k_y}\sin^2 e_\theta \le 0$, proving stability for forward motion ($v_d > 0$) with remarkable simplicity.
* **Failure Conditions and Remedy:**
  1. **Uncontrollability During Stop / Turn-in-Place ($v_d = 0$):** The $\sin^2 e_\theta$ term vanishes from $\dot{V}$, and due to the nonholonomic constraint of wheeled robots (inability to slide sideways), lateral error $e_y$ fails to converge.
  2. **Sign Flip When Reversing ($v_d < 0$):** The second term of $\dot{V}$ flips positive, causing heading error to diverge.
  3. **Remedy:** Use Kanayama's law strictly for forward motion ($v_d > 0$), switching to turn-in-place control when stopped or moving slowly (and flipping the law/frame definition when reversing). Always clamp $(v, \omega)$ to physical speed and angular-velocity limits.

### 3. Diffeomorphism (Feedback Linearization Coordinates) to Cancel Nonlinearities

When strong nonlinearities (centrifugal force, Coriolis force, nonlinear springs) prevent finding a cross-term $V(\mathbf{x})$ directly:

* **Theoretical Derivation:** For a system like $\dot{x}_1 = x_2 + x_1^2,\; \dot{x}_2 = u$, the $x_1^2$ term defeats a naive quadratic $V(\mathbf{x})$. Transform to a curved coordinate frame (diffeomorphism):

$$z_1 = x_1, \qquad z_2 = x_2 + x_1^2$$

In the new coordinates $\mathbf{z} = (z_1, z_2)^T$, the dynamics become $\dot{z}_1 = z_2,\; \dot{z}_2 = u + 2x_1(x_2 + x_1^2)$. Canceling the nonlinearity via $u = v - 2x_1(x_2 + x_1^2)$ turns the system completely linear ($\dot{z}_1 = z_2,\; \dot{z}_2 = v$), allowing direct application of the standard quadratic $V(\mathbf{z}) = \mathbf{z}^T P \mathbf{z}$ from Checkpoint 2 to guarantee stability of the original nonlinear system.
* **Failure Conditions and Remedy:**
  1. **Singularities:** Whenever applying a general coordinate map $\mathbf{z} = T(\mathbf{x})$, verify that no singularities (zero Jacobian, such as gimbal lock or kinematic singularities) exist inside the operating region.
  2. **Cancellation Failure Under Actuator Saturation:** The nonlinear canceling term $2x_1(x_2 + x_1^2)$ grows rapidly with state magnitude. The instant $u$ hits saturation $u_{\max}$, exact cancellation breaks down, exposing the raw unstable nonlinearity and causing rapid divergence. Always check beforehand that the worst-case canceling torque within the operating envelope fits inside actuator limits.

Because methods relying on exact model cancellation or differentiation collapse so brittlely under modeling error and saturation, the main body of this book avoids leaning on them heavily—favoring coordinate resets to the Tanden origin, algebraic geometric conversions, and deterministic masking to shrink the room for failure itself.

---

## A.6 Final Checklist for Practical Design

| Check Item | What to Verify in Practice | Real-Hardware Failure When Violated |
| :--- | :--- | :--- |
| **1. Discretization Limit** | Did you verify $\Delta V_k < 0$ (discrete Lyapunov equation $A_d^T P A_d - P < 0$) accounting for sampling period $T$, instead of only continuous $\dot{V} < 0$? | Oscillates and diverges when gains are raised or MCU load increases. |
| **2. Physical Constraints** | For variables without direct damping (e.g., position), did you prove convergence using LaSalle's principle or a cross-term $V(\mathbf{x})$? | Steady-state error remains, or convergence rate cannot be guaranteed. |
| **3. Blind Spots & Illusions** | Are all state variables (including integrators/internal states) inside $V(\mathbf{x})$? Did you avoid shrinking weights $e^{-t}$ that fake decrease? | Output looks fine while internal current or integrators saturate and blow up (internal instability). |
| **4. Unobservable / Unknown** | When using estimates ($\hat{\mathbf{x}}, \hat{\theta}$), did you include estimation errors ($\tilde{\mathbf{x}}, \tilde{\theta}$) in an augmented $V$? (Or preserve ISS via physical clipping?) | Phase-lag oscillation from slow estimation, or runaway from parameter drift. |
| **5. Coordinate Choice** | Did you choose a frame (tracking error, body frame, or canceling coordinates) that simplifies $V$? (Checked singularities, $v_d \le 0$, and saturation?) | Nonlinear or time-varying terms remain in $\dot{V}$, preventing stabilizing gain selection. |

---

## [Reference] Lyapunov Stability Analysis and Boundedness in Tanden Spherical Coordinates $(R, \Theta, \Phi)$

By adopting the Tanden-origin spherical coordinates $(R, \Theta, \Phi)$ introduced in Chapter 3, we can eliminate heavy iterative inverse kinematics (IK) while guaranteeing overall system stability with an extraordinarily simple Lyapunov function.

### 1. Definition of Lyapunov Function $V$ in Tanden Spherical Coordinates

Given the current Tanden spherical coordinates $(R, \Theta, \Phi)$ and target coordinates $(R_{\text{target}}, \Theta_{\text{target}}, \Phi_{\text{target}})$, define the candidate Lyapunov function $V$ representing total system energy (with positive weights $w_R, w_\Theta, w_\Phi > 0$):

$$V(R, \Theta, \Phi) = \frac{1}{2}w_R(R - R_{\text{target}})^2 + w_\Theta\left(1 - \cos(\Theta - \Theta_{\text{target}})\right) + \frac{1}{2}w_\Phi(\Phi - \Phi_{\text{target}})^2$$

* **Positive Definiteness:** $V = 0$ if and only if the posture matches the target exactly; $V > 0$ for all other postures.
* **Avoiding $\pm 180^\circ$ Discontinuity (Chattering) and Caveat:** The azimuth $\Theta = \operatorname{atan2}(e_y, e_x)$ jumps discontinuously behind the robot ($\pm 180^\circ$). Using $1 - \cos(\Theta - \Theta_{\text{target}})$ instead of $(\Theta - \Theta_{\text{target}})^2$ creates a smooth, periodic energy gradient around the full circle, eliminating chattering at the wrap-around boundary at the math level. However, the gradient $w_\Theta\sin(\Theta - \Theta_{\text{target}})$ also vanishes when facing directly opposite ($\pm\pi$), creating an **unstable equilibrium point (saddle/maximum)**. Real hardware naturally escapes left or right via sensor noise, but a noise-free simulation can stall there—so adding a tiny tie-breaking turn rule near $\pm\pi$ (deadlock avoidance) is good safety practice.

### 2. Stability and Convergence Conditions in Discrete Time (Edge Implementation)

At every update of sampling period $T$ on an edge device (microcontroller, etc.), each parameter is updated so that the one-step energy change satisfies $\Delta V_k = V_{k+1} - V_k < 0$.

* **Excluding the Singularity:** In spherical coordinates, $R = 0$ is a singularity (undefined angle), but clamping the inner zone to $R \in [R_{\min}, R_{\max}]$ (e.g., $R_{\min} = 0.30\,\text{m}$) physically blocks reaching the singularity.
* **Preventing Discretization Divergence (Combining Kinematic Clipping with Local Gain Limits):** In discrete-time systems, excessive repulsion or gain risks jumping past the target in a single step and diverging (the $aT \ge 2$ trap). Applying a maximum step limit (`np.clip`) to $\Delta \mathbf{e}$ physically blocks large overshoots. **However, `np.clip` alone does not eliminate micro-oscillation (chattering) from $aT \ge 2$ near the target once clipping disengages.** Always pair it with keeping local gains strictly within $0 < aT < 2$ (and adding a tiny deadband near the target if needed).

### 3. Augmented Lyapunov Function and ISS During Interpersonal Contact

During interpersonal contact (such as hugging or caregiving), when the contact mask $M_{\text{contact}}(c_t) \in [0, 1]$ activates in response to contact pressure $c_t$, we evaluate the entire system using the augmented Lyapunov function $V_{\text{hug}}$ including the error from ideal contact pressure $c_{\text{ideal}}$ (*in the dual-layer masking model of Part 2, Chapter 7, this corresponds to $M_{\text{contact}} = 1 - m_{\text{soft}}$*):

$$V_{\text{hug}}(R, \Theta, \Phi, c) = V(R, \Theta, \Phi) + \frac{1}{2}w_c M_{\text{contact}}(c_t)(c_t - c_{\text{ideal}})^2$$

When contact pressure $c_t$ exceeds $c_{\text{ideal}}$, a push-back correction ($-k_{\text{soft}}(c_t - c_{\text{ideal}})$) is applied to the target radius $R_{\text{target}}$, rapidly dissipating pushing energy and achieving stable compliance that follows the other person's breathing and body size.

In real environments with disturbances $\mathbf{d}_t$ such as gravity and ground reaction forces (GRF), we prevent hardware failure not by demanding strict convergence to the origin (asymptotic stability), but via **ISS (Input-to-State Stability)**: *"as long as disturbances remain bounded, the robot's posture and energy $V$ are guaranteed to remain inside a safe bounded region $\Omega_{\text{safe}}$."*
---
---
title: "Part 2: Coming to Terms with Reality"
free: false
---

(Intermediate: $\mathbf{e}$ = Dimensionless Composite State, Error, and Penalty)
Here we climb one step up the "abstraction ladder." In Part 1, we treated $\mathbf{e}$ as physical quantities such as distance and angle ($[\text{m}], [\text{rad}]$). However, in real machines, quantities with different units occur simultaneously: "distance to the goal (meters)," "risk of approaching an obstacle (dimensionless)," "contact torque (newton-meters)," and "motor temperature (degrees Celsius)."

In Part 2, we elevate $\mathbf{e}$ into a "composite state, error, and penalty vector" made dimensionless by dividing each physical quantity by a representative scale (such as a safety radius $d_0$ or an allowable upper limit). Unifying the units allows us to add attraction toward the goal and penalties from obstacles in the same space, enabling rigorous discussion of stability and safety.

---

# Chapter 4 Dual Tabu Potential Field and $L_2$ Limiting

In this chapter, we inherit the **Tanden origin (egocentric coordinates)** and **right-handed coordinate convention ($+x$: forward, $+y$: left, $+z$: vertically upward, azimuth $\Theta = \operatorname{atan2}(y, x)$)** adopted in Part 1 (Chapters 2 and 3), and proceed in a workspace made dimensionless by dividing relative coordinates and distances by a representative scale $L_{\text{scale}}$ (e.g., $L_{\text{scale}} = 1.0\,\text{m}$). Remaining at the Tanden origin prevents loss of significance in world coordinates, while nondimensionalization allows position error and obstacle proximity penalties to be integrated as vectors in the same space.

Note that in Section 4.1 we use the gradient and second derivatives of the potential field as an offline analysis to diagnose "why local minima arise," but in the runtime control loop we perform zero heavy matrix inversions or Hessian computations—generating paths solely via algebraic vector addition and $L_2$ clipping (Sections 4.2–4.4).

## 4.1 Formulation of Artificial Potential Fields and the Inevitability of "Local Minima (Dead Ends)"

In the dimensionless egocentric space, let the robot's current position be $\mathbf{p} \in \mathbb{R}^2$ (or $\mathbb{R}^3$; in Tanden-origin operation, $\mathbf{p} = \mathbf{0}$ and the target/obstacles are updated relatively), the goal position be $\mathbf{p}_g$, and the obstacle position be $\mathbf{p}_o$. Define the goal error vector $\mathbf{e}_g = \mathbf{p} - \mathbf{p}_g$, and for $\mathbf{p} \neq \mathbf{p}_g$, the unit direction vector pointing toward the goal as $\hat{\mathbf{u}}_g = \frac{\mathbf{p}_g - \mathbf{p}}{\Vert{}\mathbf{p}_g - \mathbf{p}\Vert{}_2}$ (watch the sign convention; in implementation, add a small $\epsilon$ to the denominator).

We define a virtual energy landscape (potential field $U(\mathbf{p})$) across space and generate paths by moving in the "negative gradient direction (steepest descent)" of the potential, like a ball rolling downhill.

### 4.1.1 Derivation of Attractive/Repulsive Potentials and Gradient Vectors

**1. Attractive Potential $U_{\text{att}}(\mathbf{p})$**

Define a bowl-shaped quadratic function bottoming out at the goal position $\mathbf{p}_g$ (where $k_a > 0$ is the attraction gain):

$$U_{\text{att}}(\mathbf{p}) = \frac{1}{2}k_a\Vert{}\mathbf{p} - \mathbf{p}_g\Vert{}_2^2 = \frac{1}{2}k_a\Vert{}\mathbf{e}_g\Vert{}_2^2 = \frac{1}{2}k_a\sum_{j=1}^n (p_j - p_{g,j})^2$$

Differentiating with respect to each component $p_i$ gives $\frac{\partial U_{\text{att}}}{\partial p_i} = k_a(p_i - p_{g,i})$, so the gradient vector $\nabla U_{\text{att}} = \left(\frac{\partial U_{\text{att}}}{\partial p_1}, \dots, \frac{\partial U_{\text{att}}}{\partial p_n}\right)^T$ yields a linear vector field identical to a spring restoring force:

$$\nabla U_{\text{att}}(\mathbf{p}) = k_a(\mathbf{p} - \mathbf{p}_g) = k_a\mathbf{e}_g$$

Thus, the attractive force vector $\mathbf{F}_{\text{att}}$ pulling toward the goal is obtained as the negative gradient:

$$\mathbf{F}_{\text{att}}(\mathbf{p}) = -\nabla U_{\text{att}}(\mathbf{p}) = -k_a\mathbf{e}_g = k_a(\mathbf{p}_g - \mathbf{p})$$

**2. Repulsive Potential $U_{\text{rep}}(\mathbf{p})$**

Let $d(\mathbf{p}) = \Vert{}\mathbf{p} - \mathbf{p}_o\Vert{}_2$ be the dimensionless distance from the obstacle, and define a wall that rises sharply only inside an influence radius $d_0 > 0$ ($0 < d(\mathbf{p}) \le d_0$, excluding the singularity $d(\mathbf{p}) = 0$), where $k_r > 0$ is the repulsion gain:

$$U_{\text{rep}}(\mathbf{p}) = \begin{cases} \dfrac{1}{2}k_r\left(\dfrac{1}{d(\mathbf{p})} - \dfrac{1}{d_0}\right)^2 & (0 < d(\mathbf{p}) \le d_0) \\ 0 & (d(\mathbf{p}) > d_0) \end{cases}$$

Applying the chain rule in the region $0 < d(\mathbf{p}) < d_0$ to find $\nabla U_{\text{rep}}(\mathbf{p})$: first, differentiating $d(\mathbf{p}) = \sqrt{\sum_{j=1}^n (p_j - p_{o,j})^2}$ with respect to each component $p_i$ gives $\frac{\partial d}{\partial p_i} = \frac{2(p_i - p_{o,i})}{2d(\mathbf{p})} = \frac{p_i - p_{o,i}}{d(\mathbf{p})}$, so the gradient of distance equals the unit normal vector $\mathbf{n}_o$ pointing away from the obstacle:

$$\nabla d(\mathbf{p}) = \frac{\mathbf{p} - \mathbf{p}_o}{\Vert{}\mathbf{p} - \mathbf{p}_o\Vert{}_2} = \mathbf{n}_o$$

Using this to differentiate $U_{\text{rep}}(\mathbf{p})$:

$$\begin{aligned} \nabla U_{\text{rep}}(\mathbf{p}) &= k_r\left(\frac{1}{d(\mathbf{p})} - \frac{1}{d_0}\right) \cdot \left(-\frac{1}{d(\mathbf{p})^2}\right)\nabla d(\mathbf{p}) \\ &= -k_r\left(\frac{1}{d(\mathbf{p})} - \frac{1}{d_0}\right)\frac{1}{d(\mathbf{p})^2}\mathbf{n}_o \end{aligned}$$

Hence, the repulsive force vector $\mathbf{F}_{\text{rep}}(\mathbf{p}) = -\nabla U_{\text{rep}}(\mathbf{p})$ pushing away from the obstacle is (with both left and right limits matching at $0$ on the boundary $d(\mathbf{p}) = d_0$, ensuring continuity of value and gradient):

$$\mathbf{F}_{\text{rep}}(\mathbf{p}) = k_r\left(\frac{1}{d(\mathbf{p})} - \frac{1}{d_0}\right)\frac{1}{d(\mathbf{p})^2}\frac{\mathbf{p} - \mathbf{p}_o}{d(\mathbf{p})}$$

### 4.1.2 Proof of Failure Conditions: Why Local Minima (Stagnation Points) Arise

The total propulsion force $\mathbf{F}_{\text{total}}(\mathbf{p})$ from the composite potential $U(\mathbf{p}) = U_{\text{att}}(\mathbf{p}) + \sum_i U_{\text{rep}, i}(\mathbf{p})$ is the vector sum of attraction and repulsion:

$$\mathbf{F}_{\text{total}}(\mathbf{p}) = \mathbf{F}_{\text{att}}(\mathbf{p}) + \sum_i \mathbf{F}_{\text{rep}, i}(\mathbf{p})$$

* **Theory:** Stepping along $\Delta \mathbf{p} \propto \mathbf{F}_{\text{total}}(\mathbf{p})$ at each iteration automatically reaches the goal $\mathbf{p}_g$ (the potential minimum) while avoiding obstacles.
* **Proof of Failure Conditions (Domain of Validity):**

**1. Collinear Balance (Saddle Point) and Uniqueness**

Suppose a single obstacle $\mathbf{p}_o$ lies on the line segment between the current position $\mathbf{p}$ and the goal $\mathbf{p}_g$, and the distance between the goal and obstacle $D_{og} = \Vert{}\mathbf{p}_g - \mathbf{p}_o\Vert{}_2$ exceeds the influence radius ($D_{og} > d_0$). Then the unit vector toward the goal $\hat{\mathbf{u}}_g = \frac{\mathbf{p}_g - \mathbf{p}}{\Vert{}\mathbf{p}_g - \mathbf{p}\Vert{}_2}$ and the unit normal away from the obstacle $\mathbf{n}_o = \frac{\mathbf{p} - \mathbf{p}_o}{\Vert{}\mathbf{p} - \mathbf{p}_o\Vert{}_2}$ are strictly opposite ($\mathbf{n}_o = -\hat{\mathbf{u}}_g$).

Any point on the segment can be written using $d = \Vert{}\mathbf{p} - \mathbf{p}_o\Vert{}_2 \in (0, d_0]$ as $\mathbf{p} = \mathbf{p}_o - d\hat{\mathbf{u}}_g$, with goal distance $\Vert{}\mathbf{p}_g - \mathbf{p}\Vert{}_2 = D_{og} + d$. Define the magnitude difference between repulsion and attraction as $g(d)$:

$$g(d) = \Vert{}\mathbf{F}_{\text{rep}}(d)\Vert{}_2 - \Vert{}\mathbf{F}_{\text{att}}(d)\Vert{}_2 = k_r\left(\frac{1}{d^3} - \frac{1}{d_0 d^2}\right) - k_a(D_{og} + d)$$

At the endpoints, $\lim_{d \to 0^+} g(d) = +\infty$ and $g(d_0) = -k_a(D_{og} + d_0) < 0$. Differentiating $g(d)$ with respect to $d$:

$$g'(d) = k_r\left(-\frac{3}{d^4} + \frac{2}{d_0 d^3}\right) - k_a = \frac{k_r}{d^4}\left(-3 + \frac{2d}{d_0}\right) - k_a$$

On $0 < d \le d_0$, we have $-3 + \frac{2d}{d_0} \le -1 < 0$ and $-k_a < 0$, so $g'(d) < 0$ (strictly decreasing) everywhere. By the Intermediate Value Theorem and strict monotonicity, there exists a **unique** distance $d^* \in (0, d_0)$ such that $g(d^*) = 0$, i.e.,

$$\Vert{}\mathbf{F}_{\text{rep}}(d^*)\Vert{}_2 = \Vert{}\mathbf{F}_{\text{att}}(d^*)\Vert{}_2$$

At this point $\mathbf{p}^*$:

$$\mathbf{F}_{\text{total}}(\mathbf{p}^*) = \mathbf{F}_{\text{att}}(\mathbf{p}^*) + \mathbf{F}_{\text{rep}}(\mathbf{p}^*) = \Vert{}\mathbf{F}_{\text{att}}\Vert{}_2\hat{\mathbf{u}}_g - \Vert{}\mathbf{F}_{\text{rep}}\Vert{}_2\hat{\mathbf{u}}_g = \mathbf{0}$$

Velocity drops strictly to zero, trapping the robot permanently. Note that the second derivative along the line ($d$-direction) is $-g'(d^*) > 0$ (local minimum), while the second derivative in the orthogonal lateral ($y$) direction is

$$\left.\frac{\partial^2 U}{\partial y^2}\right\vert{}_{\mathbf{p}^*} = k_a - \frac{\Vert{}\mathbf{F}_{\text{rep}}(d^*)\Vert{}_2}{d^*} = k_a - \frac{k_a(D_{og} + d^*)}{d^*} = -k_a\frac{D_{og}}{d^*} < 0$$

(local maximum). Thus, this stagnation point directly in front of a single obstacle is a **saddle point**.

**2. Trapping Inside U-Shaped Obstacles (Concave Terrain)**

When multiple obstacles form a U-shape whose opening faces away from the goal, a true local minimum forms inside where $\nabla U(\mathbf{p}) = \mathbf{0}$ and the Hessian $H = \nabla^2 U(\mathbf{p})$ is positive definite (all eigenvalues positive). Because gradient descent can only move downhill, once the robot drops to the bottom of this bowl it can never climb out on its own.

**3. Goals Non-Reachable with Obstacles Nearby (GNRON)**

If the goal $\mathbf{p}_g$ itself lies inside an obstacle's influence radius ($0 < \Vert{}\mathbf{p}_g - \mathbf{p}_o\Vert{}_2 < d_0$), then $\mathbf{F}_{\text{att}}(\mathbf{p}_g) = \mathbf{0}$ at the goal while $\mathbf{F}_{\text{rep}}(\mathbf{p}_g) \neq \mathbf{0}$. Consequently $\mathbf{F}_{\text{total}}(\mathbf{p}_g) \neq \mathbf{0}$, so attraction and repulsion balance just short of the goal and prevent arrival permanently.

**4. The "Sign-Flip Bug" Common in Implementation (Repulsion Turning into Attraction)**

If code adds attraction $\mathbf{F}_{\text{att}} = k_a(\mathbf{p}_g - \mathbf{p})$ as a force, but confuses $-\nabla U_{\text{rep}}$ with $\nabla U_{\text{rep}}$ and writes `total_force = f_att - f_rep` (or subtracts $\mathbf{p} - \mathbf{p}_o$), the robot gets **sucked straight into obstacles and fatal taboos** (in fact, this exact sign confusion appeared in the author's early draft code). Always enforce the rule of unifying both attraction and repulsion into **forces ($-\nabla U$)** and **adding** them.

* **Remedy:** Introduce lateral slip force (Section 4.2) for single-obstacle saddle points, and the Dual Tabu Potential Field with dynamic bias (Section 4.3) for concave traps. For GNRON, set $d_0$ smaller than the clearance around the goal or adopt a modified repulsive potential multiplied by $\Vert{}\mathbf{p} - \mathbf{p}_g\Vert{}_2^2$ so repulsion vanishes at the goal.

---

## 4.2 Remedy 1: Lateral Slip Force (Vortex Vector Field) and Shortest-Detour Rule

The reason $\mathbf{F}_{\text{att}}$ and $\mathbf{F}_{\text{rep}}$ cancel head-on to zero is that all forces come purely from the gradient of a potential function (a conservative field: $\nabla \times \mathbf{F} = \mathbf{0}$). To break this symmetry, we introduce a non-conservative (rotational/vortex) lateral slip force $\mathbf{F}_{\text{slip}}$ orthogonal to the repulsive force $\mathbf{F}_{\text{rep}}$.

### 4.2.1 Derivation of Lateral Slip Force and Proof of Orthogonality

In the right-handed 2D plane ($+x$: forward, $+y$: left), let $\mathbf{n}_o = (n_{ox}, n_{oy})^T$ be the unit normal pointing away from the obstacle. Define the unit tangent vector $\mathbf{t}_o$ obtained by rotating $\mathbf{n}_o$ by $90^\circ$ (with turn sign $s \in \{+1, -1\}$):

$$\mathbf{t}_o = s\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}\begin{pmatrix} n_{ox} \\ n_{oy} \end{pmatrix} = s\begin{pmatrix} -n_{oy} \\ n_{ox} \end{pmatrix}$$

Their dot product is $\mathbf{n}_o \cdot \mathbf{t}_o = s(-n_{ox}n_{oy} + n_{oy}n_{ox}) = 0$, proving strict orthogonality at all times. Define the lateral slip force $\mathbf{F}_{\text{slip}}$ (with slip coefficient $\alpha_{\text{slip}} > 0$) as:

$$\mathbf{F}_{\text{slip}}(\mathbf{p}) = \alpha_{\text{slip}}\Vert{}\mathbf{F}_{\text{rep}}(\mathbf{p})\Vert{}_2\,\mathbf{t}_o$$

To reflect body size and motion state, this extends naturally to a dynamic slip coefficient $\alpha_{\text{slip}} = \alpha_0 W_{\text{sh}} \hat{v} \hat{L} \kappa_{\text{label}}$, using shoulder width $W_{\text{sh}}$, normalized speed $\hat{v} = \operatorname{clip}(v / v_{\text{ref}}, 0.5, 1.5)$, normalized stride $\hat{L} = L_{\text{stride}} / L_{\text{ref}}$ (dynamically calibrated in Section 5.4), and object-label scale $\kappa_{\text{label}}$ (e.g., $1.3$ for humans, $1.0$ for static objects).

### 4.2.2 Determining Shortest Detour Direction via Cross-Product Sign (2D) and 3D Extension

**1. Determining Shortest Turn Sign $s \in \{+1, -1\}$ in 2D**

Compute the 2D cross product ($z$-component) of the obstacle unit normal $\mathbf{n}_o = (n_{ox}, n_{oy})^T$ and the goal unit direction $\hat{\mathbf{u}}_g = (u_{gx}, u_{gy})^T$:

$$c_z = \mathbf{n}_o \times \hat{\mathbf{u}}_g = n_{ox}u_{gy} - n_{oy}u_{gx}$$

The dot product is $\mathbf{t}_o \cdot \hat{\mathbf{u}}_g = s(-n_{oy}u_{gx} + n_{ox}u_{gy}) = s\,c_z$. Thus, when the obstacle lies to the left of the goal line ($c_z > 0$), take counter-clockwise ($s = +1$: passing on the right side from the robot's view); when to the right ($c_z < 0$), take clockwise ($s = -1$: passing on the left); for an exact head-on hit ($c_z = 0$), default to $s = +1$:

$$s = \begin{cases} +1 & (c_z \ge 0) \\ -1 & (c_z < 0) \end{cases}$$

This guarantees $\mathbf{t}_o \cdot \hat{\mathbf{u}}_g = \vert{}c_z\vert{} \ge 0$, uniquely selecting the shortest detour.

**2. Deriving the 3D Slip Tangent Vector (Gram–Schmidt Orthogonalization)**

In 3D space ($\mathbf{n}_o, \hat{\mathbf{u}}_g \in \mathbb{R}^3$), subtracting the obstacle-normal component from $\hat{\mathbf{u}}_g$ strictly yields a tangent vector orthogonal to $\mathbf{n}_o$ and pointing toward the goal (provided $\Vert{}\mathbf{u}_\perp\Vert{}_2 \ge \epsilon$):

$$\mathbf{u}_\perp = \hat{\mathbf{u}}_g - (\hat{\mathbf{u}}_g \cdot \mathbf{n}_o)\mathbf{n}_o, \qquad \mathbf{t}_o = \frac{\mathbf{u}_\perp}{\Vert{}\mathbf{u}_\perp\Vert{}_2}$$

Checking dot products: $\mathbf{u}_\perp \cdot \mathbf{n}_o = 0$ and $\mathbf{u}_\perp \cdot \hat{\mathbf{u}}_g = 1 - (\hat{\mathbf{u}}_g \cdot \mathbf{n}_o)^2 = \Vert{}\mathbf{u}_\perp\Vert{}_2^2 \ge 0$, so $\mathbf{t}_o \cdot \hat{\mathbf{u}}_g = \Vert{}\mathbf{u}_\perp\Vert{}_2 \ge 0$.

### 4.2.3 Proof of Stagnation-Point Elimination and Failure Conditions

Inside a single obstacle's influence zone ($0 < d < d_0$), take the dot product of $\mathbf{F}_{\text{total}} = \mathbf{F}_{\text{att}} + \mathbf{F}_{\text{rep}} + \mathbf{F}_{\text{slip}}$ with $\mathbf{t}_o$. Because $\mathbf{F}_{\text{rep}} \parallel \mathbf{n}_o \perp \mathbf{t}_o$ gives $\mathbf{F}_{\text{rep}} \cdot \mathbf{t}_o = 0$ and $\hat{\mathbf{u}}_g \cdot \mathbf{t}_o \ge 0$ in both 2D and 3D:

$$\mathbf{F}_{\text{total}}(\mathbf{p}) \cdot \mathbf{t}_o = \|\mathbf{F}_{\text{att}}(\mathbf{p})\|_2(\hat{\mathbf{u}}_g \cdot \mathbf{t}_o) + 0 + \alpha_{\text{slip}}\|\mathbf{F}_{\text{rep}}(\mathbf{p})\|_2 \ge \alpha_{\text{slip}}\|\mathbf{F}_{\text{rep}}(\mathbf{p})\|_2 > 0$$

By Cauchy–Schwarz, $\|\mathbf{F}_{\text{total}}(\mathbf{p})\|_2 \ge \mathbf{F}_{\text{total}}(\mathbf{p}) \cdot \mathbf{t}_o \ge \alpha_{\text{slip}}\|\mathbf{F}_{\text{rep}}(\mathbf{p})\|_2 > 0$. Thus **zero-velocity stagnation points are mathematically eliminated everywhere inside a single obstacle's influence zone** (*note: in GNRON where $\mathbf{F}_{\text{att}} = \mathbf{0}$, speed does not drop to zero, but the robot orbits the obstacle continuously*).

In the worst-case collinear collision ($\mathbf{n}_o = -\hat{\mathbf{u}}_g$), $\hat{\mathbf{u}}_g \perp \mathbf{t}_o$ gives by the Pythagorean theorem:

$$\begin{aligned} \|\mathbf{F}_{\text{total}}(\mathbf{p})\|_2^2 &= \left\|\left(\|\mathbf{F}_{\text{att}}\|_2 - \|\mathbf{F}_{\text{rep}}\|_2\right)\hat{\mathbf{u}}_g + \alpha_{\text{slip}}\|\mathbf{F}_{\text{rep}}\|_2\mathbf{t}_o\right\|_2^2 \\ &= \left(\|\mathbf{F}_{\text{att}}\|_2 - \|\mathbf{F}_{\text{rep}}\|_2\right)^2 + \alpha_{\text{slip}}^2\|\mathbf{F}_{\text{rep}}\|_2^2 \end{aligned}$$

So even at the exact balance distance $d^*$, the robot smoothly slides sideways with $\|\mathbf{F}_{\text{total}}(\mathbf{p}^*)\|_2 = \alpha_{\text{slip}}\|\mathbf{F}_{\text{rep}}(d^*)\|_2 > 0$.

* **Failure Conditions (Domain of Validity):**
  1. **Sign-Flip Chattering Near Head-On 2D Collision ($c_z \approx 0$):** Because $s$ switches discontinuously between $+1$ and $-1$ across $c_z = 0$, sensor noise flips the avoidance side every step, stalling and oscillating in front of the obstacle.
  2. **Vertical Singularity and Axis-Switch Discontinuity in 3D:** At an exact 3D head-on collision ($\Vert{}\mathbf{u}_\perp\Vert{}_2 < \epsilon$), we must fall back to $\mathbf{t}_o = \frac{\mathbf{k} \times \mathbf{n}_o}{\|\mathbf{k} \times \mathbf{n}_o\|_2}$ using $\mathbf{k} = (0,0,1)^T$. Approaching from directly above/below ($\vert{}n_{oz}\vert{} > 0.9$) makes $\mathbf{k} \times \mathbf{n}_o \approx \mathbf{0}$, forcing a switch to $\mathbf{i} = (1,0,0)^T$, which itself introduces a boundary discontinuity.
  3. **Limit Cycles in Deep U-Shaped Mazes:** Inside concave traps where opposing walls apply opposite slip forces, speed stays nonzero yet the robot oscillates back and forth forever without escaping.
* **Remedy:** Add hysteresis around $c_z = 0$ in 2D and on the 3D auxiliary-axis switch, locking the chosen turn sign (or axis) until $\vert{}c_z\vert{}$ clearly exceeds a threshold or the robot exits the influence zone. To break limit cycles in deep U-shaped mazes, combine this with the Dual Tabu Potential Field and dynamic bias in Section 4.3.

---

## 4.3 Remedy 2: Dual Tabu Potential Field and Dynamic Bias (Meta-Tabu Search)

To escape dead-end stalls and back-and-forth oscillations (limit cycles) in deep U-shaped mazes without retraining, we detect stagnation over the past $W$ position steps $\mathbf{p}_{t-W:t}$ using two metrics: **movement variance** and **path efficiency (net displacement ÷ total path length)**:

$$\operatorname{Stuck}(t) = \begin{cases} 1 & \text{if } \operatorname{Var}(\mathbf{p}_{t-W:t}) < \epsilon_{\text{var}} \;\lor\; \dfrac{\|\mathbf{p}_t - \mathbf{p}_{t-W}\|_2}{\sum_{k=t-W}^{t-1}\|\mathbf{p}_{k+1} - \mathbf{p}_k\|_2 + \epsilon} < \eta_{\text{stuck}} \\ 0 & \text{otherwise} \end{cases}$$

The instant stagnation is detected, a Gaussian tabu repulsive potential is dynamically spawned at the centroid $\mathbf{p}_{\text{tabu}} = \frac{1}{W+1}\sum_{k=t-W}^t \mathbf{p}_k$ to fill in and elevate the bottom of the energy bowl:

$$U_{\text{tabu}}(\mathbf{p}) = A_{\text{tabu}}(t)\exp\left(-\frac{\|\mathbf{p} - \mathbf{p}_{\text{tabu}}\|_2^2}{2\sigma_{\text{tabu}}^2}\right)$$

Differentiating with respect to $\mathbf{p}$ using $\frac{\partial}{\partial p_i}\left(-\frac{\|\mathbf{p} - \mathbf{p}_{\text{tabu}}\|_2^2}{2\sigma_{\text{tabu}}^2}\right) = -\frac{p_i - p_{\text{tabu},i}}{\sigma_{\text{tabu}}^2}$ and negating yields the tabu repulsion vector (strictly $\mathbf{0}$ even at the exact center $\mathbf{p} = \mathbf{p}_{\text{tabu}}$, completely free of $1/r^3$-type division-by-zero explosions):

$$\mathbf{F}_{\text{tabu}}(\mathbf{p}) = -\nabla U_{\text{tabu}}(\mathbf{p}) = +\frac{A_{\text{tabu}}(t)}{\sigma_{\text{tabu}}^2}\exp\left(-\frac{\|\mathbf{p} - \mathbf{p}_{\text{tabu}}\|_2^2}{2\sigma_{\text{tabu}}^2}\right)(\mathbf{p} - \mathbf{p}_{\text{tabu}})$$

* **Dual Tabu Memory Operation:**
  1. **Soft (Short-Term) Tabu:** Carries time decay $A_{\text{soft}}(t) = A_0 e^{-\lambda(t)(t - t_0)}$, allowing re-entry after temporary obstacles (passersby) or human corrections ("not that way") clear (in discrete-step code, use $\lambda_{\text{step}} = \lambda\Delta t$ with $e^{-\lambda_{\text{step}}(k - k_0)}$; note that the original concept repo denotes this decay rate by $\gamma$).
  2. **Permanent Tabu:** Promotes fatal failure memories (falls, dangerous proximity) or structural dead ends where a soft tabu regenerated 3+ times in the same neighborhood into absolute barriers with decay rate $\lambda = 0$.

* **Dynamic Bias and Meta-Tabu Search:**
  Dynamically distort the potential field gains according to environment and body state to balance escape with safety margin:
  1. **Relaxing Goal Attraction When Stuck:** When $\operatorname{Stuck}(t) = 1$, lower $k_a$ (e.g., $k_a \to 0.2\,k_{a,0}$) to prioritize escape and repulsion.
  2. **Accelerating Soft-Tabu Forgetting (Meta-Tabu Search):** To avoid being boxed in by old soft taboos, raise decay rate $\lambda(t) = \lambda_{\text{base}} + \Delta\lambda \cdot \operatorname{Stuck}(t)$ during prolonged stagnation (*keep acceleration on existing taboos separate from retention of newly spawned ones so fresh escape barriers do not evaporate immediately*).
  3. **Speed-Scaled Permanent Tabu Amplification:** Because braking distance grows with inertia at high speed, scale permanent tabu strength by velocity: $A_{\text{fatal}}(v) = A_{\text{fatal}, 0} \cdot \operatorname{clip}\left(\frac{v}{v_{\text{ref}}},\; 1.0,\; 2.0\right)$.
  4. **Human-in-the-Loop Help Requests:** If autonomous escape repeatedly fails, emit an interrupt utterance from a thread decoupled from casual chat—*"Which way should I go?"*—and prepend the human's answer ("right", "left", or a landmark) as a relative waypoint.

* **Derivation of Parameter Design Inequalities:**

**1. Geometric Condition on Radius**

$\sigma_{\text{tabu}}$ must cover body radius $R_{\text{body}}$ and trajectory sway $R_{\text{traj}}$ without sealing off the path width $W_{\text{path}}$:

$$\max(R_{\text{body}}, R_{\text{traj}}) \le \sigma_{\text{tabu}} < \frac{W_{\text{path}}}{2}$$

**2. Lower Bound on Strength**

Differentiating the tabu force magnitude $f(r) = \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}^2} r \exp\left(-\frac{r^2}{2\sigma_{\text{tabu}}^2}\right)$ with respect to distance $r = \|\mathbf{p} - \mathbf{p}_{\text{tabu}}\|_2$:

$$\frac{df}{dr} = \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}^2}\left(1 - \frac{r^2}{\sigma_{\text{tabu}}^2}\right)\exp\left(-\frac{r^2}{2\sigma_{\text{tabu}}^2}\right) = 0 \implies r = \sigma_{\text{tabu}}$$

The force peaks at the inflection point $r = \sigma_{\text{tabu}}$ with magnitude $\|\mathbf{F}_{\text{tabu}}(\sigma_{\text{tabu}})\|_2 = \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}} e^{-\frac{1}{2}} \approx 0.6065 \frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}}$. For a single tabu to reliably overcome goal attraction $\|\mathbf{F}_{\text{att}}\|_2$ (rounding $e^{\frac{1}{2}} \approx 1.6487$ up to $1.65$):

$$0.6065\frac{A_{\text{tabu}}}{\sigma_{\text{tabu}}} > \|\mathbf{F}_{\text{att}}\|_2 \implies A_{\text{tabu}} > 1.65\,\sigma_{\text{tabu}}\|\mathbf{F}_{\text{att}}\|_2$$

* **Failure Conditions (Domain of Validity):**
  1. **False Positives/Negatives from Variance Alone:** Waiting at a traffic light yields $\operatorname{Var}(\mathbf{p}_{t-W:t}) \approx 0$ (false positive), while wide back-and-forth limit cycles inside a large U-shape exceed the variance threshold (false negative).
  2. **Unstable Equilibrium at Tabu Center ($r = 0$):** At the peak of the Gaussian hill $\mathbf{p} = \mathbf{p}_{\text{tabu}}$, $\mathbf{F}_{\text{tabu}} = \mathbf{0}$, so in ideal noise-free arithmetic a centered tabu gives no push direction by itself.
  3. **Blocking Narrow Corridors & Memory Bloat:** If $\sigma_{\text{tabu}} \ge \frac{W_{\text{path}}}{2}$, the sole passage gets sealed off. Unbounded tabu count $N_{\text{tabu}}$ inflates runtime to $O(N_{\text{tabu}})$.
* **Remedy:** Always pair variance checks with the "active task & not intentionally stopped" flag and **path efficiency ratio**. Bound $\sigma_{\text{tabu}}$ below half the narrowest navigable passage, and enforce hard array caps (FIFO or evicting oldest soft taboos first).

---

## 4.4 $L_2$ Limiting and CCD Ray-Casting for "Direction Preservation" and "Warp Prevention"

**1. Why We Must Use $L_2$ Limiting Instead of Axis-Wise `clip` ($L_\infty$)**

The propulsion command $\mathbf{v}_{\text{cmd}}$ sums a normal avoidance force ($\mathbf{F}_{\text{rep}} \parallel \mathbf{n}_o$) and an orthogonal lateral detour force ($\mathbf{F}_{\text{slip}} \parallel \mathbf{t}_o$). Applying axis-wise `np.clip(-v_max, v_max)` ($L_\infty$ limiting) **breaks the ratio between normal and tangential components and can even reverse the avoidance direction**.

Concrete counterexample: for $\mathbf{n}_o = (-0.8, 0.6)^T$ and orthogonal tangent $\mathbf{t}_o = (-0.6, -0.8)^T$, combining repulsion $\mathbf{F}_{\text{rep}} = 10\mathbf{n}_o = (-8.0, 6.0)^T$ with slip $\mathbf{F}_{\text{slip}} = 2\mathbf{t}_o = (-1.2, -1.6)^T$ gives $\mathbf{v}_{\text{cmd}} = (-9.2, 4.4)^T$ (tangential component $\mathbf{v}_{\text{cmd}} \cdot \mathbf{t}_o = +2.0 > 0$). Comparing at speed cap $v_{\max} = 3.0$:
* **Axis-wise $L_\infty$ clip:** $\mathbf{v}_\infty = (-3.0, 3.0)^T$ has speed $\sqrt{18} \approx 4.24 > 3.0$, and its tangential component flips to $(-3.0)(-0.6) + (3.0)(-0.8) = \mathbf{-0.6 < 0}$ (**reversed** backward!).
* **$L_2$ norm projection:** Scaling uniformly by $\frac{3.0}{\sqrt{104}} \approx 0.294$ caps speed at exactly $3.0$ while strictly preserving both normal ($+2.94 > 0$) and tangential ($+0.59 > 0$) ratio and direction:

$$\mathbf{v}_{L_2} = \mathbf{v}_{\text{cmd}} \cdot \min\left(1,\; \frac{v_{\max}}{\|\mathbf{v}_{\text{cmd}}\|_2 + \epsilon}\right)$$

**2. Complete Derivation of Continuous Collision Detection (CCD / Ray-Casting)**

When stepping from $\mathbf{p}_0 = \mathbf{p}_t$ to $\mathbf{p}_0 + L\hat{\mathbf{v}}$ ($L = \|\Delta\mathbf{p}\|_2 > 0$, $\hat{\mathbf{v}} = \Delta\mathbf{p}/L$; return zero early if $L = 0$) in discrete step $\Delta t$, if $L$ exceeds a thin wall's thickness, the robot teleports (tunnels) right through it. (On legged robots, place CCD directly in series after $L_2$-clipping `max_step` from the stride calibrated in Section 5.4.)

The condition that segment $\mathbf{p}(\tau) = \mathbf{p}_0 + \tau\hat{\mathbf{v}}$ ($\tau \in [0, L]$) touches the effective collision circle (center $\mathbf{c} = \mathbf{p}_o$, radius $R_{\text{safe}} = R_{\text{body}} + R_{\text{obs}} + \epsilon_{\text{margin}}$) is $\|\mathbf{p}_0 + \tau\hat{\mathbf{v}} - \mathbf{c}\|_2^2 = R_{\text{safe}}^2$. Letting $\mathbf{m} = \mathbf{p}_0 - \mathbf{c}$ and using $\|\hat{\mathbf{v}}\|_2 = 1$:

$$\|\mathbf{m} + \tau\hat{\mathbf{v}}\|_2^2 = \|\mathbf{m}\|_2^2 + 2(\mathbf{m}\cdot\hat{\mathbf{v}})\tau + \tau^2 = R_{\text{safe}}^2 \implies \tau^2 + 2(\mathbf{m}\cdot\hat{\mathbf{v}})\tau + (\|\mathbf{m}\|_2^2 - R_{\text{safe}}^2) = 0$$

With $b = \mathbf{m}\cdot\hat{\mathbf{v}}$ and $c = \|\mathbf{m}\|_2^2 - R_{\text{safe}}^2$, the quadratic formula gives $\tau = -b \pm \sqrt{b^2 - c}$. Whenever discriminant $D/4 = b^2 - c \ge 0$ and the closer root $\tau_{\text{hit}} = -b - \sqrt{b^2 - c}$ lies in $0 \le \tau_{\text{hit}} < L$, clamp step length to $\tau_{\text{safe}} = \max(0,\; \tau_{\text{hit}} - \delta_{\text{stop}})$ just before impact, geometrically eliminating tunneling.

* **Failure Conditions (Domain of Validity):**
  1. **Already Penetrating ($c \le 0$):** If sensor error or initial placement puts the robot inside the collision circle ($c \le 0$), the nearer root $\tau_{\text{hit}}$ turns negative, so checking only $0 \le \tau_{\text{hit}} < L$ lets the robot pass right through.
  2. **Gaps Between Discrete Wall Points:** When modeling a continuous wall with discrete points, spacing $\ge 2R_{\text{safe}}$ leaves gaps between circles through which rays slip.
  3. **Dynamic Obstacles:** The equation assumes $\mathbf{c}$ is stationary over step $\Delta t$.
* **Remedy:** If $c \le 0$ and $b < 0$ (moving deeper toward obstacle center), force $\tau_{\text{safe}} = 0$ immediately (while allowing escape moves with $b \ge 0$). Represent walls as segments/capsules or space discrete points closer than $2R_{\text{safe}}$ (ideally $\le R_{\text{safe}}$), and cast rays using relative velocity $\mathbf{v}_{\text{rel}} = \mathbf{v}_{\text{robot}} - \mathbf{v}_{\text{obs}}$ for moving obstacles.

---

## 4.5 Chapter 4 Verification Code (U-Maze Escape, Dynamic Bias, $L_2$ vs. $L_\infty$, CCD — NumPy Only)

```python
import numpy as np

# Right-handed frame (+x: forward, +y: left)
goal = np.array([8.0, 0.0])
# Max point spacing is 0.333 (< 2 * r_safe = 0.90), preventing CCD gap tunneling
obstacles = [np.array([5.0, y]) for y in np.linspace(-2.0, 2.0, 15)] + \
            [np.array([x, 2.0]) for x in np.linspace(2.0, 5.0, 10)] + \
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
    tabu_list = []  # (position, spawn_step, is_permanent)
    is_stuck = False
    est_speed = 0.0

    for step in range(600):
        if np.linalg.norm(goal - pos) < 0.3:
            return f"Step {step:3d}: Goal reached! (final pos: {np.round(pos, 2)})"
        u_g = (goal - pos) / (np.linalg.norm(goal - pos) + 1e-8)

        # Dynamic bias: relax goal attraction while stuck to prioritize escape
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
                # Meta-tabu search: accelerate decay of older soft taboos while stuck
                lam_step = 0.015 if (use_dynamic_bias and is_stuck and age > 40) else 0.005
                decay = 1.0 if perm == 1 else np.exp(-lam_step * age)
                diff_t = pos - t_pos
                sigma = 1.5
                # Max goal force in U-maze is |F_att| <= sqrt(6^2 + 2^2) ~ 6.32, so
                # A_tabu = 16.0 satisfies Sec. 4.3 inequality A_tabu > 1.65 * 1.5 * 6.32 ~ 15.65
                A_tabu = 16.0 * (speed_ratio if perm == 1 else 1.0)
                f_tabu_total += (A_tabu * decay / (sigma ** 2)) * np.exp(-np.dot(diff_t, diff_t) / (2 * sigma ** 2)) * diff_t

        # Always add forces as -grad(U) to avoid sign-flip attraction to taboos
        v_cmd = limit_l2(f_att + f_rep_total + f_slip_total + f_tabu_total, max_norm=3.0)
        step_vec, _ = ccd_clip_step(pos, v_cmd * dt, obstacles)
        pos = pos + step_vec
        est_speed = np.linalg.norm(step_vec) / dt
        history.append(pos.copy())

    return f"600 steps done: Stuck in dead end! (pos {np.round(pos, 2)})"

print("=== 4.1-4.3 U-Maze Escape Verification ===")
print("[Gradient descent only]           :", run_potential_nav(False, False, False))
print("[+ Lateral slip only]             :", run_potential_nav(True, False, False))
print("[+ Slip + Dual Tabu + Dyn Bias]   :", run_potential_nav(True, True, True))

print("\n=== 4.4 Why L2 Limiting Instead of L_inf (Tangential Reversal Counterexample) ===")
n_o = np.array([-0.8, 0.6])
t_o = np.array([-0.6, -0.8])
v_raw = 10.0 * n_o + 2.0 * t_o  # (-9.2, 4.4)
v_linf = np.clip(v_raw, -3.0, 3.0)
v_l2 = limit_l2(v_raw, 3.0)
print(f"Original tangential comp : {np.dot(v_raw, t_o):+.3f} (correct detour side)")
print(f"L_inf clip result        : {np.round(v_linf, 3)} | speed={np.linalg.norm(v_linf):.2f} | tangent={np.dot(v_linf, t_o):+.3f} <-- Reversed!")
print(f"L2 projection result     : {np.round(v_l2, 3)} | speed={np.linalg.norm(v_l2):.2f} | tangent={np.dot(v_l2, t_o):+.3f} <-- Direction preserved")

print("\n=== 4.4 CCD Ray-Casting (Wall Tunneling Prevention) ===")
thin_wall = [np.array([1.0, 0.0])]
p_start = np.array([0.0, 0.0])
big_step = np.array([2.0, 0.0])
clipped_step, did_hit = ccd_clip_step(p_start, big_step, thin_wall, r_safe=0.45)
print(f"[No CCD] Final pos: {p_start + big_step}  <-- Warped right through wall [1.0, 0.0]!")
print(f"[CCD on] Final pos: {np.round(p_start + clipped_step, 3)} (hit={did_hit})  <-- Stopped before boundary")

p_inside = np.array([0.7, 0.0])
inward_step, in_hit = ccd_clip_step(p_inside, np.array([0.5, 0.0]), thin_wall, r_safe=0.45)
outward_step, out_hit = ccd_clip_step(p_inside, np.array([-0.5, 0.0]), thin_wall, r_safe=0.45)
print(f"[Penetrating, inward move] step: {inward_step} (stopped={in_hit})")
print(f"[Penetrating, escape move] step: {outward_step} (stopped={out_hit})")
```
# Chapter 5 Sensors Always Lie (Noise, Delay, Physical Feedback, and Stride Learning)

In this chapter, we eliminate noise, bias, spike outliers, and communication delays spit out by raw sensors, and calibrate self-motion (stride length and speed) from real measurements, refining the dimensionless state/penalty vector $\mathbf{e}_{\text{state}}$ to be passed to the safety cage in Chapters 6 and 7.

## 5.1 Proof of Gyro Drift and Accelerometer Vibration, and Derivation of the Complementary Filter

### 5.1.1 Proof of Failure Conditions

**1. Integral Divergence of Gyroscopes**

Let the measured angular velocity be $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + b_0 + w(t)$, where $b_0$ is a steady bias ($[\text{rad/s}]$) and $w(t)$ is continuous-time zero-mean white Gaussian noise with power spectral density $S_w$ ($[\text{rad}^2/\text{s}]$, i.e., autocorrelation $\mathbb{E}[w(t)w(t')] = S_w\delta(t - t')$; its square root $\sqrt{S_w}$ is the angle random walk coefficient $[\text{rad}/\sqrt{\text{s}}]$). Integrating over time from $0$ to $t$ yields:

$$\theta_{\text{gyro}}(t) = \theta_{\text{true}}(0) + \int_0^t \omega_{\text{meas}}(\tau)\,d\tau = \theta_{\text{true}}(t) + b_0 t + \int_0^t w(\tau)\,d\tau$$

The bias error $b_0 t$ diverges linearly with time. Moreover, the variance of the noise integral $W(t) = \int_0^t w(\tau)\,d\tau$ (a Wiener process) is:

$$\mathbb{E}\left[W(t)^2\right] = \int_0^t \int_0^t \mathbb{E}[w(\tau_1)w(\tau_2)]\,d\tau_1\,d\tau_2 = \int_0^t S_w\,d\tau = S_w t$$

Therefore, its standard deviation is $\sqrt{S_w t}$ (units: $[\text{rad}]$), growing toward infinity over time (*in discrete time with period $\Delta t$, per-sample variance $\sigma_w^2$ $[\text{rad}^2/\text{s}^2]$, and $N = t/\Delta t$ steps, the variance is $N\sigma_w^2\Delta t^2 = \sigma_w^2\Delta t \cdot t$, giving standard deviation $\sigma_w\sqrt{\Delta t \cdot t}$ $[\text{rad}]$*).

**2. Vibration Contamination of Accelerometers**

An accelerometer cannot physically distinguish gravitational acceleration $\mathbf{g}$ from the body's translational acceleration $\mathbf{a}_{\text{body}}(t)$ or landing-impact/vibration acceleration $\mathbf{a}_{\text{vib}}(t)$ ($\mathbf{a}_{\text{meas}} = \mathbf{g}(\theta_{\text{true}}) + \mathbf{a}_{\text{body}} + \mathbf{a}_{\text{vib}}$). Every time high-frequency vibration hits, the angle estimate $\theta_{\text{acc}}(t)$ swings wildly.

### 5.1.2 Remedy: Laplace-Domain Derivation of the Complementary Filter

* **Theory:** Let the true angle be $\Theta(s)$. Pass the accelerometer-derived angle $\Theta_{\text{acc}}(s) = \Theta(s) + N_{\text{high}}(s)$ through a first-order low-pass filter $G_{\text{LPF}}(s) = \frac{1}{\tau s + 1}$ with time constant $\tau$, and pass the gyro-integrated angle $\frac{\Omega_{\text{gyro}}(s)}{s} = \Theta(s) + \frac{B_{\text{low}}(s)}{s}$ through a first-order high-pass filter $G_{\text{HPF}}(s) = \frac{\tau s}{\tau s + 1}$ with the same time constant, then sum them:

$$\begin{aligned} \hat{\Theta}(s) &= G_{\text{LPF}}(s)\Theta_{\text{acc}}(s) + G_{\text{HPF}}(s)\frac{\Omega_{\text{gyro}}(s)}{s} \\ &= \frac{1}{\tau s + 1}\left(\Theta(s) + N_{\text{high}}(s)\right) + \frac{\tau s}{\tau s + 1}\left(\Theta(s) + \frac{B_{\text{low}}(s)}{s}\right) \\ &= \underbrace{\left(\frac{1}{\tau s + 1} + \frac{\tau s}{\tau s + 1}\right)}_{=\,1}\Theta(s) + \frac{1}{\tau s + 1}N_{\text{high}}(s) + \frac{\tau}{\tau s + 1}B_{\text{low}}(s) \end{aligned}$$

The transfer function to the true angle $\Theta(s)$ is identically $1$ (zero phase lag), while high-frequency noise $N_{\text{high}}(s)$ is attenuated and the gyro's $\frac{1}{s}$ integral divergence cancels cleanly with the $s$ in the numerator of the high-pass filter.

To obtain the discrete-time implementation, rewrite the equation as $\hat{\Theta}(s) = \frac{1}{\tau s + 1}\Theta_{\text{acc}}(s) + \frac{\tau}{\tau s + 1}\Omega_{\text{gyro}}(s)$, multiply both sides by $(\tau s + 1)$, and substitute the backward Euler approximation $s \approx \frac{1 - z^{-1}}{\Delta t}$:

$$\begin{aligned} (\tau s + 1)\hat{\Theta}(s) &= \Theta_{\text{acc}}(s) + \tau\Omega_{\text{gyro}}(s) \\ \left(\tau\frac{1 - z^{-1}}{\Delta t} + 1\right)\hat{\Theta}(z) &= \Theta_{\text{acc}}(z) + \tau\Omega_{\text{gyro}}(z) \\ (\tau + \Delta t)\hat{\Theta}(z) &= \tau z^{-1}\hat{\Theta}(z) + \tau\Delta t\,\Omega_{\text{gyro}}(z) + \Delta t\,\Theta_{\text{acc}}(z) \end{aligned}$$

Dividing both sides by $\tau + \Delta t$ and defining $\alpha = \frac{\tau}{\tau + \Delta t}$ (so $1 - \alpha = \frac{\Delta t}{\tau + \Delta t}$) yields:

$$\hat{\Theta}(z) = \alpha\left(z^{-1}\hat{\Theta}(z) + \Omega_{\text{gyro}}(z)\Delta t\right) + (1 - \alpha)\Theta_{\text{acc}}(z)$$

In the time domain, this collapses to a single line of multiply-add arithmetic:

$$\hat{\theta}_t = \alpha\left(\hat{\theta}_{t-1} + \omega_{\text{gyro}, t}\Delta t\right) + (1 - \alpha)\theta_{\text{acc}, t}$$

* **Failure Conditions (Domain of Validity):**
  1. **Sustained Translational Acceleration or Turning:** During prolonged turns or hard acceleration, translational acceleration $\mathbf{a}_{\text{body}}$ slips through $G_{\text{LPF}}(s)$ as a low-frequency component, locking the estimated attitude at a tilt.
  2. **Residual Error from Steady Bias:** Applying the Final Value Theorem to a steady bias $b_0$ ($B_{\text{low}}(s) = \frac{b_0}{s}$ in the Laplace domain) gives $\lim_{s\to 0} s\cdot\frac{\tau}{\tau s + 1}\frac{b_0}{s} = \tau b_0$. It does not diverge, but a steady offset of $\tau b_0$ remains.
  3. **Angle Wrap-Around Failure at $\pm\pi$:** Linearly averaging angles turns the weighted average of $+179^\circ$ and $-179^\circ$ into $0^\circ$ (the exact opposite direction) instead of $\pm 180^\circ$.
* **Remedy:** When the magnitude of the measured acceleration deviates significantly from gravity $g$ ($\vert{}\Vert{}\mathbf{a}_{\text{meas}}\Vert{}_2 - g\vert{} > \delta_a$), apply a gate that temporarily pushes $\alpha \to 1$ to trust the gyro. Subtract steady bias $b_0$ online during detected rest intervals, and always apply wrap correction via $\operatorname{atan2}(\sin\Delta\theta, \cos\Delta\theta)$ when updating angle differences (or use a quaternion / $SO(3)$ complementary filter in 3D).

---

## 5.2 Outlier Spike Removal (Median Filter) and Delay Compensation (Taylor Prediction)

**1. Breakdown-Point Proof for the Median Filter**

* **Theory:** A linear moving-average filter has a breakdown point (the minimum fraction of outliers that can destroy the output toward infinity) of $0\%$: a single LiDAR spike corrupts the output completely. In contrast, a $(2k+1)$-point median filter (an order statistic) tolerates up to $k$ outliers and breaks only when $k+1$ are present (breakdown point $\frac{k+1}{2k+1}$, asymptotically $50\%$). Even the minimal 3-point median ($k=1$) completely blocks isolated single-step spikes with only 1 step of delay (replacing them with a neighboring valid reading rather than reconstructing the exact true value).
* **Failure Conditions (Domain of Validity):** While a 3-point median is invincible against isolated spikes, 2 or more consecutive outliers (burst noise) pass straight through. Widening the window $2k+1$ increases phase lag (group delay $k\Delta t$).
* **Remedy:** Place a 3- to 5-point median filter in front to kill single spikes, and combine it with physical rate limits (slew-rate limiting) and range checks to block consecutive anomalies or stuck sensors.

**2. Taylor-Prediction Compensation for Communication/Processing Delay $T_{\text{delay}}$**

* **Theory:** At a frequency where loop gain is $\ge 1$, a delay $T_{\text{delay}}$ introducing phase lag $\omega T_{\text{delay}} = \pi$ flips negative feedback into positive feedback, triggering self-excited oscillation (closed-loop instability). We reconstruct the current position by extrapolating the delayed camera coordinate $\mathbf{p}_{\text{cam}}(t - T_{\text{delay}})$ using the local high-speed velocity $\dot{\mathbf{p}}_{\text{fast}}(t)$ via first-order Taylor expansion:

$$\hat{\mathbf{p}}(t) = \mathbf{p}_{\text{cam}}(t - T_{\text{delay}}) + \dot{\mathbf{p}}_{\text{fast}}(t)\,\min(T_{\text{delay}},\; T_{\max})$$

* **Failure Conditions (Domain of Validity):** First-order extrapolation assumes constant velocity during the delay. During rapid acceleration/deceleration (when the quadratic term $\frac{1}{2}\ddot{\mathbf{p}}T_{\text{delay}}^2$ is non-negligible) or when $\dot{\mathbf{p}}_{\text{fast}}$ carries high-frequency noise or bias, the predicted value overshoots severely and destabilizes control.
* **Remedy:** Always cap the prediction horizon with $T_{\max}$, and apply proper low-pass filtering and bias correction to the high-speed velocity signal. If the actual delay greatly exceeds $T_{\max}$, cut off prediction and transition to deceleration / safe-stop mode.

---

## 5.3 "Proprioception (Minimal Disturbance Observer)" from Current and Tracking Error

* **Theory:** Rewrite the motor's rotational equation of motion $J\ddot{\theta} + D\dot{\theta} = K_t I - \tau_{\text{ext}}$ as $\tau_{\text{ext}} = K_t I - D\dot{\theta} - J\ddot{\theta}$. Taking the Laplace transform under zero initial velocity and passing both sides through a first-order low-pass filter $\frac{1}{\tau_f s + 1}$, we use the identity $\frac{s}{\tau_f s + 1} = \frac{1}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)$ to estimate external contact torque $\hat{\tau}_{\text{ext}}$ **without ever numerically differentiating angular acceleration $\ddot{\theta}$** (which blows up noise):

$$\begin{aligned} \hat{\tau}_{\text{ext}}(s) &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{Js}{\tau_f s + 1}\dot{\Theta}(s) \\ &= \frac{1}{\tau_f s + 1}\left(K_t I(s) - D\dot{\Theta}(s)\right) - \frac{J}{\tau_f}\left(1 - \frac{1}{\tau_f s + 1}\right)\dot{\Theta}(s) \end{aligned}$$

Even on low-cost servos lacking current sensors, simply substituting generated torque $K_t I$ with proportional gain times position error $K_p(\theta_{\text{cmd}} - \theta_{\text{meas}})$ turns every actuator into a tactile sensor (proprioceptor)—*keeping in mind that this approximation ignores internal D-term, back-EMF, and torque saturation*. Dividing by the yield limit $\tau_{\text{yield}}$ yields the dimensionless contact penalty $e_{\text{contact}} = \frac{\vert{}\hat{\tau}_{\text{ext}}\vert{}}{\tau_{\text{yield}}}$.

* **Failure Conditions (Domain of Validity):** A disturbance observer outputs *every* force that deviates from the model as $\hat{\tau}_{\text{ext}}$. Consequently, identification errors in inertia $J$ or damping $D$, gear stiction/backlash, and payload weight changes are all misdetected as "external contact." Moreover, making $\tau_f$ too small amplifies velocity noise, while making it too large delays collision detection.
* **Remedy:** Always introduce a deadband (the lower smoothstep edge $c_{\text{touch}}$ in Chapter 7) to absorb modeling error, and tune time constant $\tau_f$ to balance machine rigidity against required detection latency.

---

## 5.4 Dynamic Auto-Calibration of Stride and Speed via LiDAR Delta and IMU Peaks (Stride Learning)

On walking robots and wearable assist devices, actual stride length and speed drift continuously with shoe-sole slip, floor slope, and wearer fatigue. To calibrate them on-device without expensive motion capture, combine forward LiDAR distance $d(t)$ with IMU vertical acceleration $a_z(t)$ (in $[g]$).

* **Theory:** Lock the calibration window's start time $t_0$ and reference distance $d(t_0)$. Once at least window width $T_{\text{win}}$ (e.g., $1.0\,\text{s}$) has elapsed at $t_1 = t_0 + \Delta t_{\text{calib}}$ ($\Delta t_{\text{calib}} \ge T_{\text{win}}$), measure the approach delta $\Delta d = d(t_0) - d(t_1)$. Simultaneously, count the number of **rising edges (inactive $\to$ active transitions)** $N_{\text{peak}}$ where $\vert{}a_z(t) - 1.0\vert{} > a_{\text{th}}$ inside the window as the step count:

$$v_{\text{raw}} = \frac{\Delta d}{\Delta t_{\text{calib}}}, \qquad L_{\text{stride, raw}} = \frac{\Delta d}{N_{\text{peak}}} \quad (N_{\text{peak}} \ge 1)$$

After clamping extreme outliers, update smoothly via Exponential Moving Average (EMA, smoothing factor $\beta \in (0, 1)$, e.g., $\beta = 0.3$):

$$v_t = (1 - \beta)v_{t-1} + \beta\,\operatorname{clip}(v_{\text{raw}},\; 0,\; v_{\text{phys-max}})$$

$$L_{\text{stride}, t} = (1 - \beta)L_{\text{stride}, t-1} + \beta\,\operatorname{clip}(L_{\text{stride, raw}},\; L_{\min},\; L_{\max})$$

Dividing $v_t$ and $L_{\text{stride}, t}$ by nominal baselines $v_{\text{ref}}, L_{\text{ref}}$ nondimensionalizes them so they plug straight into the lateral slip width coefficients ($\hat{v}, \hat{L}$) of Section 4.2, the speed-scaled repulsion of Section 4.3, and the `max_step` cap of Section 4.4.

* **Failure Conditions (Domain of Validity):**
  1. **The Per-Packet Reference-Overwrite Trap:** Overwriting `d(t_0)` with the latest `d(t)` on every incoming packet turns the 1-second delta $\Delta d$ into a single-packet (tens of ms) delta, underestimating speed and stride by orders of magnitude (a classic bug encountered in the author's early draft code).
  2. **Double-Counting Impact Samples:** Simply counting *every packet* where $\vert{}a_z - 1.0\vert{} > a_{\text{th}}$ turns one footstep lasting 3–5 samples into 3–5 steps, shrinking estimated stride to a fraction of reality.
  3. **Assumption Breakdown from Moving Obstacles or Turning:** LiDAR delta equals self-displacement *only* when approaching a stationary frontal object straight on. Approaching pedestrians or turning decouples $\Delta d$ from actual stride.
  4. **Division by Zero ($N_{\text{peak}} = 0$):** Standing still or gliding smoothly yields zero peaks.
* **Remedy:** Lock $d(t_0)$ once at window start and never overwrite it until the window completes or resets. Restrict peak counting to rising-edge detection (with hysteresis if needed), and accept a window only if it passes the angular-rate gate $\vert{}\omega_z\vert{} < \omega_{\text{gate}}$, sanity range check (e.g., $0.05\,\text{m} < \Delta d < 1.5\,\text{m}$), and object-label filter (pause updates if `person`).

---

## 5.5 Chapter 5 Verification Code (NumPy Only)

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

print("=== 5.1-5.3 Complementary Filter, Disturbance Observer & Delay Compensation ===")
print(f"t={t[-1]:.2f}s True: {theta_true[-1]:+.4f} | Gyro-only: {theta_gyro_only[-1]:+.4f} | Comp+Median: {theta_comp[-1]:+.4f}")
print(f"t={t[300]:.2f}s True torque: {tau_ext_true[300]:.2f} Nm | DOB estimate: {tau_est[300]:.2f} Nm")

idx, delay_steps, T_max = 200, 15, 0.20
theta_cam_delayed = theta_true[idx - delay_steps]
theta_pred = theta_cam_delayed + omega_true[idx] * min(delay_steps * dt, T_max)
print(f"t={t[idx]:.2f}s True: {theta_true[idx]:+.4f} | Raw delayed: {theta_cam_delayed:+.4f} (err {abs(theta_cam_delayed - theta_true[idx]):.4f}) "
      f"| Taylor pred: {theta_pred:+.4f} (err {abs(theta_pred - theta_true[idx]):.4f})")

print("\n=== 5.4 Stride Learning (Locked Window & Edge Detect vs. Overwrite & Double Count) ===")
dt_w, n_w = 0.05, 80  # 20Hz, 4.0s
v_true = 0.60         # True speed 0.60 m/s
step_period = 13      # 13 * 0.05 = 0.65s period -> true stride 0.39 m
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
                d_ref = dk  # Bug reproduction: overwrite reference distance every packet
    return speed_est, stride_est

v_bug, l_bug = run_stride_calib(fix_window=False, edge_detect=False)
v_ok, l_ok = run_stride_calib(fix_window=True, edge_detect=True)
print(f"Ground truth       : speed={v_true:.2f} m/s, stride={true_stride:.3f} m")
print(f"[Bug reproduction] : speed={v_bug:.3f} m/s, stride={l_bug:.3f} m  <-- Severely underestimated!")
print(f"[Fixed (Rev1)]     : speed={v_ok:.3f} m/s, stride={l_ok:.3f} m  <-- Converges near true value")
```
# Chapter 6 Limits of Probability and AI (OOD: Out-of-Distribution): How to Protect a "One-Shot Reality"

In modern engineering, designs where deep learning, reinforcement learning, or large Vision-Language-Action (VLA) models directly output control commands $\mathbf{u}_{\text{AI}}$ are becoming increasingly common. In this chapter, we reveal the mathematical inevitability of probabilistic models failing in the physical world, and establish the design philosophy of a "deterministic safety cage" that binds AI 100% from the outside.

## 6.1 Why an "Average-Case Correct AI" Causes Accidents in the Field (The Trap of the Law of Large Numbers)

Machine learning models $\pi_\theta(\mathbf{s})$ are designed to minimize expected loss (expected risk) over a training distribution $P_{\text{train}}(\mathbf{s})$: $\min_\theta \mathbb{E}_{\mathbf{s} \sim P_{\text{train}}}[\mathcal{L}(\pi_\theta(\mathbf{s}))]$ (in actual training, they minimize empirical risk $\frac{1}{M}\sum_{j=1}^M \mathcal{L}(\pi_\theta(\mathbf{s}_j))$ over $M$ finite samples).

* **Theory:** Using an AI policy that achieves a $99.99\%$ success rate across millions of simulations and training samples lets the system adapt to environments far more flexibly than hand-coded rules.
* **Proof of Failure Conditions (Domain of Validity):**
  1. **Extrapolation Runaway Under Out-of-Distribution (OOD) Inputs:** Neural networks interpolate smoothly inside the support $\operatorname{supp}(P_{\text{train}})$ of their training data. However, the instant they encounter an unknown real-world input $\mathbf{s}_{\text{ood}} \notin \operatorname{supp}(P_{\text{train}})$—such as camera whiteout from backlight, an oil slick on the floor, or a sudden component fracture—an unbounded output layer can spit out groundless extreme spikes or `NaN`. Even with a bounded activation like `tanh`, the model can output a saturated maximum command in the exact wrong direction with high confidence.
  2. **Mismatch Between "One-Shot Reality" and Expected Value:** Probability theory (the Law of Large Numbers) guarantees only the "average success rate as the number of trials $N \to \infty$." Yet for the robot, medical device, or vehicle standing right in front of you, real-world operation is always an irreversible $N = 1$ trial. Even under the simple assumption that fatal errors occur independently with a per-step probability of just $p = 10^{-4}$ ($0.01\%$), running at $100\,\text{Hz}$ for $T = 36{,}000$ steps (just 6 minutes) drops the probability of finishing accident-free to:

$$(1 - 10^{-4})^{36000} \approx e^{-3.6} \approx 2.7\%$$

In other words, an accident occurs with overwhelming probability ($97.3\%$).
* **Remedy:** Rather than trying to push the AI's success rate slightly higher past $99.99\%$, place a deterministic safety cage in series outside the AI's output, as described in the next section (6.2).

## 6.2 Remedy: Don't Fix the Inside of the AI—Wrap the Outside in a "Deterministic Algebraic Cage"

No matter how much data you add to retrain the inside of a black-box AI, a deterministic zero-accident guarantee against unknown OOD inputs is impossible in principle. The right architecture therefore takes the following structure:

1. Define the AI output $\mathbf{u}_{\text{AI}}$ and conversational/chat thread (System 2) as an **Untrusted Proposal**.
2. Outside it, place in series a deterministic projection operator (the safety cage) $\mathcal{C}(\mathbf{u}_{\text{AI}}, \mathbf{e}_{\text{risk}})$ that takes the dimensionless risk penalty vector $\mathbf{e}_{\text{risk}} \in [0, 1]^n$ (contact load, proximity to joint limits, fault level, temperature) refined in Chapter 5. Furthermore, when receiving a fatal danger cue via audio or vision ("Stop!", large approaching object), forcibly kill the chat output and interrupt with a stop command.
3. Even if $\mathbf{u}_{\text{AI}}$ contains `NaN`, `Inf`, or extreme anomalous commands, the cage $\mathcal{C}$ relies exclusively on pure algebraic operations—sanitization with explicit replacement values like `np.nan_to_num(u, nan=0.0, posinf=0.0, neginf=0.0)` (*be careful: the default converts `posinf` to the largest finite float*), smoothstep masking, CCD ray-casting, and $L_2$ clipping—to guarantee deterministically that the final output $\mathbf{u}_{\text{out}}$ always lies inside the physically safe set $\mathcal{S}_{\text{safe}}$.

* **Failure Conditions (Domain of Validity):**
  1. **Stuck-at Faults in Sensors or Limit Switches:** The safety cage $\mathcal{C}$ itself is deterministic, but if the sensors or physical limit switches feeding $\mathbf{e}_{\text{risk}}$ die completely (stuck-at fault), the cage cannot perceive the danger.
  2. **Gap Between Command Safety and Physical-State Safety (Inertia and Braking Distance):** Even if the cage outputs $\mathbf{u}_{\text{out}} = \mathbf{0}$ so the command is safe, a body carrying velocity $v$ (kinetic energy $\frac{1}{2}mv^2$) continues sliding through the braking distance $d_{\text{brake}} = \frac{v^2}{2a_{\max}}$ (plus coasting distance $v T_{\text{delay}}$ during control latency) before stopping at maximum deceleration $a_{\max}$.
* **Remedy:** Always place an independent hardware emergency stop circuit (E-Stop) and mechanical stoppers outside the software cage. In addition, define safety boundaries not at "the point where stop is commanded," but as pre-deceleration/protective zones shifted forward by braking distance plus latency coasting distance.

---

# Chapter 7 Algebraic Structure of the Deterministic Safety Cage: Dual-Layer Dynamic Masking and Fault Redistribution

In this chapter, we build the concrete algebraic structure of the safety cage $\mathcal{C}$ defined in Chapter 6, completely eliminating spaghetti code driven by `if-else` branching. Furthermore, we derive dual-layer masking that lets self-defense (overheat, overcurrent, joint limits) coexist smoothly with interpersonal contact (hugging, caregiving), as well as load redistribution that lets a robot keep walking by limping on a healthy leg when one fails.

## 7.1 Proof of Failure for `if-else` Branching and Rigorous Derivation of the Smoothstep Mask

### 7.1.1 Proof of Discontinuity and Infinite Acceleration

* **Theory:** An `if-else` statement switching commands at threshold $x_{\text{th}}$ can be written using the Heaviside step function $H(x)$ as $\mathbf{u}(x) = \mathbf{u}_A + (\mathbf{u}_B - \mathbf{u}_A)H(x_{\text{th}} - x)$, switching into an alternate mode the moment the system enters the danger side.
* **Failure Conditions (Domain of Validity):** Because the left and right limits do not match at boundary $x = x_{\text{th}}$, the time derivative (acceleration/jerk) becomes a Dirac delta function $\Delta\mathbf{u}\,\delta(t - t_{\text{th}}) \to \infty$, delivering an infinite shock force to gears and motors. Furthermore, sensor noise $\eta(t)$ triggers rapid back-and-forth toggling (chattering) at every control cycle near the boundary.
* **Remedy:** Abolish discontinuous `if-else` switching and blend commands with the smooth continuous mask function (Smoothstep) derived next.

### 7.1.2 Derivation of Cubic Hermite Interpolation (Smoothstep) via Simultaneous Equations

We derive a mask function that is strictly $0$ and $1$ outside the transition interval $[a, b]$ ($a < b$) and continuous in both value and first derivative ($C^1$ class) at boundaries $x = a, b$. For the normalized variable $t = \operatorname{clip}\left(\frac{x - a}{b - a},\; 0,\; 1\right)$, solve for the cubic polynomial $f(t) = c_3 t^3 + c_2 t^2 + c_1 t + c_0$ satisfying boundary conditions $f(0) = 0, \; f(1) = 1, \; f'(0) = 0, \; f'(1) = 0$:

1. $f(0) = 0 \implies c_0 = 0$
2. $f'(t) = 3c_3 t^2 + 2c_2 t + c_1$, so $f'(0) = 0 \implies c_1 = 0$
3. $f(1) = c_3 + c_2 = 1 \implies c_2 = 1 - c_3$
4. $f'(1) = 3c_3 + 2(1 - c_3) = c_3 + 2 = 0 \implies c_3 = -2, \; c_2 = 3$

This uniquely determines a mask function whose derivative lands smoothly on zero at both boundaries:

$$S(x; a, b) = \begin{cases} 0 & (x \le a) \\ 3t^2 - 2t^3 \quad \left(t = \dfrac{x - a}{b - a}\right) & (a < x < b) \\ 1 & (x \ge b) \end{cases}$$

The maximum of the derivative $S'(x) = \frac{6t(1-t)}{b-a}$ is bounded at $\frac{3}{2(b-a)}$ (achieved at $t = \frac{1}{2}$), so securing a transition width $b - a \ge 4\sigma_{\text{noise}}$ suppresses boundary chattering substantially. *(In Part 3, Section 8.4.1, we prove purely via factoring and completing the square—without derivatives—that $\vert{}S(x_2; a, b) - S(x_1; a, b)\vert{} \le \frac{3}{2(b-a)}\vert{}x_2 - x_1\vert{}$ holds even for finite jumps crossing the boundaries, tying directly into the closed-loop Small-Gain stability condition.)*

* **Failure Conditions (Domain of Validity):**
  1. **Discontinuity of the Second Derivative ($C^1$ Limit):** Since $f''(t) = 6 - 12t$, the endpoints jump discontinuously: $f''(0^+) = +6$ (while $0$ outside) and $f''(1^-) = -6$ (while $0$ outside). Thus, while position and velocity are continuous, a step in torque rate (jerk) remains.
  2. **Collapsed Interval ($a \ge b$):** If $b - a \le 0$, division by zero or sign inversion of the slope occurs.
  3. **Re-Chattering from Noise Tails:** Under a normal distribution, $b - a \ge 4\sigma_{\text{noise}}$ covers roughly $\pm 2\sigma$ ($\approx 95.4\%$); outliers in the remaining tail or non-Gaussian disturbance spikes crossing the interval will still oscillate the mask.
* **Remedy:** For precision mechanisms requiring $C^2$ continuity, use the quintic polynomial (Smootherstep: $6t^5 - 15t^4 + 10t^3$). Always guard $b > a$ in code (e.g., `np.maximum(b - a, 1e-12)`), and place Chapter 5's median filter upstream against disturbance spikes.

---

## 7.2 Dual-Layer Continuous Dynamic Masking via Hadamard Product and Hugging Compliance

### 7.2.1 Separating Self-Defense Mask $M_{\text{injury}}$ and Contact Mask $M_{\text{contact}}$

In conventional single-mask anomaly avoidance, gentle contact during hugging or caregiving is misidentified as "collision / impending injury," causing the robot to pull its arms away. To solve this, we introduce two independent variables for each joint $j$: anomaly level $p_{j,t} \in [0, 1]$ (overheat, overcurrent, proximity to joint limits) and normalized interpersonal contact pressure $c_{j,t} \in [0, 1]$ ($c_{j,t} = \vert{}\hat{\tau}_{\text{ext}, j}\vert{} / \tau_{\text{yield}}$), controlling them with two separated continuous masks:

* **Self-Defense Mask (Outer / Top Priority):** $M_{\text{injury}}(p_{j,t}) = S(p_{j,t};\; p_{\text{warn}},\; 1.0) \in [0, 1]$ (cooperative-side notation: $m_{\text{hard}, j} = 1 - M_{\text{injury}}(p_{j,t})$). Reaches strictly $1$ at danger limit $p_{j,t} \ge 1.0$.
* **Contact Mask (Inner / Soft):** $M_{\text{contact}}(c_{j,t}) = S(c_{j,t};\; c_{\text{touch}},\; c_{\max}) \in [0, 1]$ (cooperative-side notation: $m_{\text{soft}, j} = 1 - M_{\text{contact}}(c_{j,t})$).

**1. Dual-Layer Blending in Policy Weight Space and Proof of Conservation**

Define the weight $w_{i,j}$ for joint $j$ blending multiple motion policies (normal behavior $\operatorname{Softmax}(\mathbf{e}_t)_i$, compliance/hugging $\delta_{i,\text{hug}}$, and emergency safe policy $\delta_{i,\text{safe}}$):

$$w_{i,j}(\mathbf{e}_t, p_{j,t}, c_{j,t}) = \left(1 - M_{\text{injury}}(p_{j,t})\right)\left[\operatorname{Softmax}(\mathbf{e}_t)_i\left(1 - M_{\text{contact}}(c_{j,t})\right) + \delta_{i,\text{hug}}\,M_{\text{contact}}(c_{j,t})\right] + \delta_{i,\text{safe}}\,M_{\text{injury}}(p_{j,t})$$

Because $\sum_i \operatorname{Softmax}(\mathbf{e}_t)_i = 1$, $\sum_i \delta_{i,\text{hug}} = 1$, $\sum_i \delta_{i,\text{safe}} = 1$, and $M_{\text{injury}}, M_{\text{contact}} \in [0, 1]$, the weights sum strictly to $1$ for every joint $j$:

$$\begin{aligned} \sum_i w_{i,j} &= (1 - M_{\text{injury}})\left[1\cdot(1 - M_{\text{contact}}) + 1\cdot M_{\text{contact}}\right] + 1\cdot M_{\text{injury}} \\ &= (1 - M_{\text{injury}})\cdot 1 + M_{\text{injury}} = 1 \end{aligned}$$

With every $w_{i,j} \in [0, 1]$, the final joint command $\mathbf{u}_t = \sum_i (\mathbf{w}_i \odot \pi_i(\mathbf{s}_t))$ (Hadamard product) is guaranteed component-wise to remain between the minimum and maximum of the constituent policy outputs (**$L_\infty$ boundary invariance via component-wise convex combination**). Moreover, at $p_{j,t} \ge 1.0$, $M_{\text{injury}} = 1$ forces all other weights to $0$ and transitions strictly to $w_{i,j} = \delta_{i,\text{safe}}$ (**Veto Power**).

**2. Equivalent Expression in Command Space and One-Way Guard**

When blending Layer 1 proposal $\mathbf{u}_{\text{prop}}$ and yield/compensation command $\mathbf{u}_{\text{comp}}$ directly, the exact same structure applies:

$$\mathbf{u}_{\text{layer1}} = (\mathbf{1} - \mathbf{M}_{\text{contact}}) \odot \mathbf{u}_{\text{prop}} + \mathbf{M}_{\text{contact}} \odot \mathbf{u}_{\text{comp}}$$

$$\mathbf{u}_{\text{out}} = (\mathbf{1} - \mathbf{M}_{\text{injury}}) \odot \mathbf{u}_{\text{layer1}} = \mathbf{m}_{\text{hard}} \odot \mathbf{u}_{\text{layer1}}$$

*(In implementation, for joint limits use a **one-way guard** symmetrically on both upper and lower limits: block only commands pushing toward the danger boundary, while restoring the mask to $1$ for commands retreating safely back toward the center.)*

### 7.2.2 Compliance Adjustment of Target Radius $R_{\text{target}}$ in Tanden Spherical Coordinates

Corresponding to the augmented Lyapunov function $V_{\text{hug}}$ in the Part 1 Appendix `[Reference]`, during hugging or caregiving the contact mask $M_{\text{contact}}(c_t)$ intervenes on the Tanden-origin target radius $R_{\text{mlp}}$ output by `TinyMLP`, pushing back to maintain the ideal contact pressure $c_{\text{ideal}}$ (e.g., normalized equivalent of 300g–500g):

$$R_{\text{target}} = \operatorname{clip}\left(R_{\text{mlp}} - k_{\text{soft}}\,M_{\text{contact}}(c_t)\,(c_t - c_{\text{ideal}}),\; R_{\text{inner-min}},\; R_{\max\text{-reach}}\right)$$

When the partner inhales and contact pressure $c_t$ exceeds $c_{\text{ideal}}$, the arms loosen by a few millimeters; when they exhale and $c_t$ drops, the arms gently wrap back in. Simultaneously, the lower bound $R_{\text{inner-min}}$ blocks torso self-collision, and the upper bound $R_{\max\text{-reach}} < L_1 + L_2 - \epsilon$ absolutely blocks triangle-inequality violation in the law of cosines (full-extension singularity / `NaN`).

* **Failure Conditions (Domain of Validity):**
  1. **Extension Singularity from Missing Upper Clamp on $R_{\text{target}}$:** If only the lower bound $R_{\text{inner-min}}$ is enforced, the moment the partner steps away or the pressure sensor sticks at $0$ ($c_t \ll c_{\text{ideal}}$), target radius exceeds $L_1 + L_2$ and `arccos` outputs `NaN`.
  2. **Bounce Oscillation from Excessive Compliance Gain:** If the partner's chest stiffness is $k_{\text{env}}$ and the equivalent one-step loop gain $k_{\text{soft}} k_{\text{env}} \Delta t \ge 2$ (Part 1, Section 2.2), push-back and pull-in oscillate, tapping the partner repeatedly.
  3. **Model Error in $\mathbf{u}_{\text{comp}}$ & Omitted Lower Limit:** If payload changes break gravity compensation, the arm drops/accelerates on contact. Monitoring only the upper limit leaves the lower limit $\theta_{\min}$ unguarded.
  4. **$L_2$ Norm Inflation Under Component-Wise Masking:** For independent per-joint limits this is fine, but in systems requiring a circular total thrust cap (Section 4.4), component-wise masking can expand the $L_2$ norm up to $\sqrt{n}$ times.
* **Remedy:** Always enforce a double clamp (both upper and lower) on $R_{\text{target}}$, keep $0 < k_{\text{soft}} k_{\text{env}} \Delta t < 2$ (ideally $< 1$), add viscous damping or max drop-speed clipping to $\mathbf{u}_{\text{comp}}$, and place an $L_2$ limiter at the final stage wherever total thrust/power is bounded.

---

## 7.3 Applied Proof: Walking on a Broken Leg (Load Redistribution via Health Mask $\mathbf{h}$)

For each joint $i \in \{1, \dots, n\}$, define the physical health mask $\mathbf{h} \in [0, 1]^n$ from its dimensionless tracking-error penalty $e_{\text{err}, i}$ and overheat penalty $e_{\text{temp}, i}$:

$$h_i = \left(1 - S(e_{\text{err}, i};\; 0.25,\; 1.0)\right) \cdot \left(1 - S(e_{\text{temp}, i};\; 0.75,\; 1.0)\right)$$

Multiply the baseline allocation vector $\mathbf{w}_0$ ($\sum_{i=1}^n w_{0, i} = 1$) element-wise by $\mathbf{h}$ and normalize (masked normalization) to obtain the dynamic load redistribution vector $\mathbf{w}_{\text{active}}$:

$$\mathbf{w}_{\text{active}} = \frac{\mathbf{h} \odot \mathbf{w}_0}{\mathbf{1}^T(\mathbf{h} \odot \mathbf{w}_0) + \epsilon} = \frac{\mathbf{h} \odot \mathbf{w}_0}{\sum_{j=1}^n h_j w_{0, j} + \epsilon}$$

* **Proof of Conservation:** When joint $k$ fails and $h_k \to 0$, command $u_{\text{out}, k} = w_{\text{active}, k} F_{\text{req}} \to 0$, putting the broken leg limp (dragging along the ground). Simultaneously, the sum of outputs from the surviving healthy legs $S_{\text{alive}} = \{i \mid h_i > 0\}$ is:

$$\sum_{i \in S_{\text{alive}}} u_{\text{out}, i} = F_{\text{req}} \frac{\sum_{i \in S_{\text{alive}}} h_i w_{0, i}}{\sum_{j=1}^n h_j w_{0, j} + \epsilon} \approx F_{\text{req}}$$

automatically redistributing propulsion and body-weight support to healthy legs with zero conditional branches and zero retraining.

* **Failure Conditions (Domain of Validity):**
  1. **Breakdown of Conservation Under Torque Saturation:** Once redistributed load $w_{\text{active}, i} F_{\text{req}}$ exceeds healthy-leg limit $F_{\max}$, outer clipping activates so $\sum u_{\text{out}, i} < F_{\text{req}}$; the machine slows or stops instead of burning out.
  2. **Cascading Overheat on Healthy Legs:** Concentrating load on surviving legs pushes them above nominal rating, eventually triggering thermal protection over time.
  3. **Simultaneous Total Failure ($\sum h_j w_{0, j} = 0$):** The small denominator term $\epsilon > 0$ prevents division by zero, smoothly dropping all outputs to zero (safe limp stop).
* **Remedy:** Keep temperature monitoring ($e_{\text{temp}, i}$) running in parallel on healthy legs, and gradually reduce mission demand $F_{\text{req}}$ itself under sustained overload (graceful degradation).

---

## 7.4 Chapter 7 Verification Code (Dual-Layer Mask, Conservation, `R_target` Protection, Fault Redistribution — NumPy Only)

```python
import numpy as np

def smoothstep(x, a, b):
    t = np.clip((x - a) / np.maximum(b - a, 1e-12), 0.0, 1.0)
    return t * t * (3.0 - 2.0 * t)

print("=== 7.1 & 7.2 if-else Chattering Failure vs. Dual-Layer Dynamic Masking ===")
np.random.seed(42)
def run_joint_safety(use_mask=False):
    theta = np.array([0.0, 1.35])
    u_task, u_comp = np.array([1.0, 0.8]), np.array([-0.1, 0.0])
    theta_max = np.array([2.0, 1.50])
    # Note: Upper limit only in this test; add a symmetric one-way guard on theta_min on real hardware
    tau_yield = 6.0  # Allowable contact torque limit [Nm]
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

print("[Legacy if-else]   (max_accel, steady_chatter_accel, limit_violated, final_theta):", run_joint_safety(False))
print("[Dual-layer mask]  (max_accel, steady_chatter_accel, limit_violated, final_theta):", run_joint_safety(True))

print("\n=== 7.2 Policy Weight Conservation & Double-Clamped R_target Check ===")
base_w = np.array([0.5, 0.3, 0.2])  # Simulated Softmax output (sum = 1.0)
delta_hug = np.array([0.0, 1.0, 0.0])
delta_safe = np.array([0.0, 0.0, 1.0])
for p_val, c_val in [(0.0, 0.0), (0.0, 0.6), (0.9, 0.6), (1.0, 0.6)]:
    mi = smoothstep(p_val, 0.8, 1.0)
    mc = smoothstep(c_val, 0.2, 0.8)
    w = (1.0 - mi) * (base_w * (1.0 - mc) + delta_hug * mc) + delta_safe * mi
    print(f"Anomaly p={p_val:.1f}, Contact c={c_val:.1f} -> weights={np.round(w, 3)} | sum={np.sum(w):.3f}")

L1, L2, eps = 0.35, 0.35, 0.02
R_inner_min, R_max_reach = 0.30, L1 + L2 - eps  # 0.68 m
for R_mlp, c_t in [(0.75, 0.0), (0.62, 0.9), (0.62, 2.0)]:
    mc = smoothstep(c_t, 0.2, 0.8)
    R_target = np.clip(R_mlp - 0.25 * mc * (c_t - 0.4), R_inner_min, R_max_reach)
    print(f"R_mlp={R_mlp:.2f}m, pressure c_t={c_t:.1f} -> R_target={R_target:.3f}m (safe [{R_inner_min:.2f}, {R_max_reach:.2f}])")

print("\n=== 7.3 Walking on a Broken Leg (Load Redistribution via Health Mask) ===")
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
                return f"Step {s:3d}: Left-leg motor burned out (overheat E-stop)! Distance: {pos_x:.2f}m"
            f_cmd = w0 * F_req
            f_actual = np.array([f_cmd[0] * 0.2 if s >= 40 else f_cmd[0], f_cmd[1]])
        else:
            # Note: Healthy-leg heating is omitted here; pair with temp monitoring & F_req degradation on real hardware
            e_err = tracking_err / err_max
            e_temp = motor_temp / temp_max
            h = (1.0 - smoothstep(e_err, 0.25, 1.0)) * (1.0 - smoothstep(e_temp, 0.75, 1.0))
            w_active = (h * w0) / (np.sum(h * w0) + 1e-8)
            f_cmd = np.clip(w_active * F_req, 0.0, F_max_leg)
            f_actual = np.array([0.0 if s >= 40 else f_cmd[0], f_cmd[1]])
        current_drag = 96.0 if s >= 40 else 80.0
        vel_x += ((np.sum(f_actual) - current_drag * vel_x) / 40.0) * dt
        pos_x += vel_x * dt
    return f"160 steps complete: Safely walked while dragging broken leg! Distance: {pos_x:.2f}m (Right leg: {f_actual[1]:.1f}N / req {F_req:.1f}N)"

print("[Legacy equal split]     :", simulate_limping_walk(False))
print("[Health-mask redistrib.] :", simulate_limping_walk(True))
```
---
title: "Part 3: Seeing the Whole Picture"
free: false
---

(Advanced: $\mathbf{e}$ = Policy Space / Temperament Vector)

In Part 1, we treated $\mathbf{e}$ as physical errors such as distance and angle ($[\text{m}], [\text{rad}]$), and in Part 2, we elevated it to dimensionless composite states and penalties divided by representative scales.

In Part 3, the final part, we climb to the top rung of the abstraction ladder. The variable $\mathbf{e}$ is no longer an individual position or contact torque, but ascends into a dimensionless "policy-space / temperament vector" governing the behavioral tendencies and bodily posture of the entire system. To avoid confusion, Part 3 clearly distinguishes two kinds of dimensionless temperament vectors:

* **4D Temperament Profile $\mathbf{e}_{\text{temp}} \in [0, 1]^4$:** Represents caution, curiosity, flexibility, and stubbornness, continuously modulating the gain sets for navigation and cooperation (Sections 8.1–8.2).
* **2D Movement Intent Vector $\mathbf{e}_{\text{intent}} \in \mathbb{R}^2$ ($\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2 < 1$):** Normalized from the resultant force of the Chapter 4 potential field with position scale removed (corresponding to $\mathbf{e}_t$ in the original concept repo's `README.md`), translated directly into the Tanden spherical posture $(R, \Theta, \Phi)$ (Section 8.3).

Here is one thing you must never forget: **Just as we discarded the kinematic inverse matrix $J^{-1}$ in Chapter 3, do not rely on differentiation (Jacobians or iterative inverse kinematics) in abstract space either.** Derivatives hide "steps at boundaries" and "jumps in discrete time," and the more a system leans on coupled multi-axis matrix inversion, the more brittle it becomes. In this book, we guarantee closed-loop stability in this realm—where the lifeline of physical units has been completely detached—using **sensitivity analysis of the Hadamard product (element-wise multiplication)** and the **Small-Gain Theorem based on finite differences**.

---

# Chapter 8 Continuous Modulation of Policy Space and "Temperament Vectors," Tanden Conversion, and the Small-Gain Theorem

## 8.1 The 4 Basis Elements of the Temperament Vector and Continuous Modulation Equations

Returning to human observation, even when facing the exact same road and obstacles, a person's behavior shifts continuously depending on their "temperament (caution, exploration, flexibility, stubbornness)" and "margin in the moment (fatigue or haste)." If you build this as a discrete state machine (`if-else`) with "cautious mode" and "hurry mode," gains jump in steps at mode-switching boundaries, causing sudden braking or falls.

In this book, we define the system's behavioral tendency as a dimensionless temperament vector $\mathbf{e}_{\text{temp}} \in [0, 1]^4$ inside the 4D unit hypercube, and continuously modulate the parameters of Chapters 4 and 7:

$$\mathbf{e}_{\text{temp}} = \begin{pmatrix} e_{\text{caution}} \\ e_{\text{curiosity}} \\ e_{\text{yield}} \\ e_{\text{stubborn}} \end{pmatrix} \in [0, 1]^4$$

1. **Caution $e_{\text{caution}} \in [0, 1]$ (Vigilance / Safety-Margin Orientation):**
   Higher values amplify the obstacle repulsion gain $k_r$ and suppress the maximum travel speed $v_{\max}$:

$$k_r(\mathbf{e}_{\text{temp}}) = k_{r, 0}(1 + 0.8\,e_{\text{caution}}), \qquad v_{\max}(\mathbf{e}_{\text{temp}}) = v_{\max, 0}(1 - 0.5\,e_{\text{caution}})$$

2. **Curiosity / Exploration $e_{\text{curiosity}} \in [0, 1]$ (Lateral-Slip / Detour Orientation):**
   Higher values boost the lateral slip coefficient $\alpha_{\text{slip}}$, favoring active sideways detouring over stopping in front of obstacles:

$$\alpha_{\text{slip}}(\mathbf{e}_{\text{temp}}) = \alpha_0(0.5 + 1.5\,e_{\text{curiosity}})$$

3. **Yield / Flexibility $e_{\text{yield}} \in [0, 1]$ (Soft-Mask Priority Orientation):**
   Higher values lower the dimensionless contact-tolerance threshold $c_{\text{touch}}$ of Layer 1 (the contact mask $M_{\text{contact}} = 1 - m_{\text{soft}}$), yielding and accommodating even slight external forces or approaching people quickly:

$$c_{\text{touch}}(\mathbf{e}_{\text{temp}}) = c_{\text{touch}, 0}(1.2 - 0.8\,e_{\text{yield}})$$

4. **Stubbornness / Persistence $e_{\text{stubborn}} \in [0, 1]$ (Forgetting Resistance of Tabu Memory):**
   Higher values decrease the soft-tabu decay rate $\lambda$ (retaining memories longer), keeping the robot away from previously failed dead ends. Lower values encourage retrying as the environment changes:

$$\lambda(\mathbf{e}_{\text{temp}}) = \lambda_0(1.5 - 1.3\,e_{\text{stubborn}})$$

* **Failure Conditions (Domain of Validity):**
  1. **Collapsed Transition Interval ($c_{\text{touch}} \ge 1.0$):** If the nominal baseline satisfies $c_{\text{touch}, 0} \ge \frac{1}{1.2} \approx 0.833$, then at $e_{\text{yield}} = 0$ (bold / inflexible) we get $c_{\text{touch}} \ge 1.0$, inverting and collapsing the Chapter 7 smoothstep interval $[c_{\text{touch}}, 1.0]$.
  2. **Crossing the Divergence Boundary via Stacked Modulation:** When $e_{\text{caution}} = 1.0$ ($1.8\times k_r$) and $e_{\text{curiosity}} = 1.0$ ($2.0\times \alpha_{\text{slip}}$) occur simultaneously, the effective lateral slip coefficient $\alpha_{\text{slip}}\Vert{}\mathbf{F}_{\text{rep}}\Vert{}_2$ jumps up to $1.8 \times 2.0 = 3.6\times$, risking saturation pinning or breaching Chapter 2's discretization divergence limit ($K\Delta t \ge 2$).
  3. **Lower Bound on Forgetting Rate:** Even at $e_{\text{stubborn}} = 1.0$, we still have $\lambda = 0.2\lambda_0 > 0$ (extending retention roughly $5\times$); alone, it never becomes a permanent tabu.
* **Remedy:** To secure a transition-width margin of $4\sigma_e$ against noise standard deviation $\sigma_e$, lock the design upper bound to $c_{\text{touch}, 0} < \frac{1.0 - 4\sigma_e}{1.2}$. Also pre-verify Chapter 2's discrete-time stability under the worst-case combination ($e_{\text{caution}} = e_{\text{curiosity}} = 1.0$). Leave promoting structural dead ends to permanent tabus to the "3 regenerations in the same neighborhood" rule of Chapter 4, Section 4.3.

---

## 8.2 Four-Tier Temperament Classification and Continuous Interpolation via Environmental Stress

To let designers intuitively pick a starting profile in the field while transitioning continuously during runtime, we organize the reference anchors of $\mathbf{e}_{\text{temp}}$ into four levels (Level 0 to Level 3):

| Level | Temperament Profile Name | Anchor Vector $\mathbf{e}^{(L)} = (e_{\text{caution}}, e_{\text{curiosity}}, e_{\text{yield}}, e_{\text{stubborn}})^T$ | Physical / Behavioral Traits & Use Cases |
| :--- | :--- | :--- | :--- |
| **Level 0** | Defensive / Turtle | $(1.0,\; 0.1,\; 1.0,\; 1.0)^T$ | Halves speed and maximizes safety margins. Yields immediately on contact and retains soft taboos $\sim 5\times$ longer (permanent taboos never decay once promoted). Safest fallback for faults, low battery, or dense crowds. |
| **Level 1** | Cautious / Polite | $(0.7,\; 0.4,\; 0.8,\; 0.7)^T$ | Standard setting for indoor offices, caregiving/wearable assistance, and working near humans. Performs smooth, non-startling avoidance and yielding. |
| **Level 2** | Balanced / Standard | $(0.4,\; 0.6,\; 0.5,\; 0.5)^T$ | Default baseline balancing arrival efficiency and safety. Standard profile for general autonomous mobility and agricultural transport. |
| **Level 3** | Bold / Explorer | $(0.1,\; 0.9,\; 0.2,\; 0.3)^T$ | Rough-terrain mode that actively slips through tight gaps and complex mazes while pushing past light contact like branches or tall grass. |

### Continuous Convex Blending via Environmental Stress $s_{\text{env}}$

At runtime, compute a continuous stress index $s_{\text{env}} \in [0, 1]$ from joint health $\mathbf{h} \in [0, 1]^n$ (Chapter 7, Section 7.3) and obstacle density $\rho_{\text{obs}} \in [0, 1]$, then continuously blend the baseline level $\mathbf{e}^{(L_{\text{base}})}$ and defensive level $\mathbf{e}^{(0)}$ with smoothstep weight $w_0(s_{\text{env}}) = S(s_{\text{env}};\; s_{\text{low}},\; s_{\text{high}})$ (transition width $\Delta s = s_{\text{high}} - s_{\text{low}} > 0$):

$$s_{\text{env}} = \max\left(1 - \min_i h_i,\; \rho_{\text{obs}}\right)$$

$$\mathbf{e}_{\text{temp}}(s_{\text{env}}) = \left(1 - w_0(s_{\text{env}})\right)\mathbf{e}^{(L_{\text{base}})} + w_0(s_{\text{env}})\mathbf{e}^{(0)}$$

* **Proof of Hypercube Invariance:** Since $\mathbf{e}^{(L_{\text{base}})}, \mathbf{e}^{(0)} \in [0, 1]^4$ and $0 \le w_0 \le 1$, their convex combination $\mathbf{e}_{\text{temp}}(s_{\text{env}})$ always stays strictly inside $[0, 1]^4$. Because every modulation equation in Section 8.1 remains strictly positive on $[0, 1]^4$ (given $c_{\text{touch}, 0} < \frac{1}{1.2}$), negative gains or division by zero are mathematically impossible.
* **Invariance of the Outer Hard Mask:** No matter how bold a Level 3 profile is chosen, the temperament vector can modulate only Layer 1 (soft cooperation) and navigation gains—it can never interfere with the absolute boundaries of Layer 2 (self-defense mask $M_{\text{injury}}$ / hard safety mask $\mathbf{m}_{\text{hard}}$).
* **Failure Conditions (Domain of Validity) & Remedy:**
  1. **Fault Dilution via Mean Health:** Using average health $1 - \bar{h}$ instead of $1 - \min_i h_i$ dilutes a complete single-leg failure ($h_1 = 0$) on a quadruped down to $\bar{h} = 0.75$ (stress $0.25$), leaving the shift to defensive mode incomplete. Using $\min_i h_i$ (or a danger-weighted minimum) reliably drives the robot toward Level 0 even on a single-joint fault.
  2. **Availability Drop on Stuck Sensors:** If a health or obstacle sensor fails stuck at $s_{\text{env}} = 1.0$, the machine locks into Level 0 (safest mode). Safety holds, though liveness/throughput drops.

---

## 8.3 Continuous Conversion from 2D Movement Intent $\mathbf{e}_{\text{intent}}$ to Tanden Spherical Coordinates $(R, \Theta, \Phi)$ and Defensive Convergence

Feeding the raw resultant force $\mathbf{f}_{\text{total}} \in \mathbb{R}^2$ from Part 2's potential field directly into `Softmax` or posture control causes saturation and failure simply when the goal is far away. We therefore define a **dimensionless, bounded 2D movement intent vector $\mathbf{e}_{\text{intent}}$** (corresponding to $\mathbf{e}_t$ in the original repo's `README.md`, right-handed: $+x$ forward, $+y$ left):

$$\mathbf{e}_{\text{intent}} = \begin{pmatrix} e_x \\ e_y \end{pmatrix} = \frac{\mathbf{f}_{\text{total}}}{\Vert{}\mathbf{f}_{\text{total}}\Vert{}_2 + F_0} \qquad (F_0 > 0,\; \Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2 < 1)$$

Simultaneously, prepare a **threat-alert scalar** $s_{\text{threat}} = S(\Vert{}\mathbf{f}_{\text{soft}} + \mathbf{f}_{\text{fatal}}\Vert{}_2;\; f_{\text{low}},\; f_{\text{high}}) \in [0, 1]$ ($0$ = calm, $1$ = maximum alert) by normalizing the tabu repulsion norm through a smoothstep.

### 8.3.1 Three Tanden Coordinate Conversion Rules (Smoothing & Defensive Convergence Guarantee)

Taking the relaxed upright posture as $(R_0, \Theta_0, \Phi_0) = (0.50\,\text{m},\; 0^\circ,\; 0^\circ)$, translate 2D intent directly into 3D bodily posture with the following three equations (zero matrix inverses, zero `if-else` branches):

**1. Azimuth $\Theta$ (Body Orientation / Leaning Angle)**

$$\Theta = \begin{cases} \operatorname{atan2}(e_y, e_x) & (\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2 \ge \epsilon_\Theta) \\ \Theta_{t-1} & (\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2 < \epsilon_\Theta) \end{cases}$$

Strong forward intent ($+e_x$) faces front ($0^\circ$), left avoidance ($+e_y$) turns positive, and right avoidance ($-e_y$) turns negative. Holding the previous value below threshold $\epsilon_\Theta$ (e.g., $0.05$) prevents noise jumping near the origin.

**2. Radius $R$ (Interpersonal Spacing / Reach & Defensive Convergence)**

$$R_{\text{nom}} = R_0 + k_R \Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2$$

$$R = \operatorname{clip}\left((1 - s_{\text{threat}})\,R_{\text{nom}} + s_{\text{threat}}\,R_{\min},\; R_{\min},\; R_{\max}\right)$$

Example coefficients: $k_R = 0.15\,\text{m}$, minimum radius (inner zone) $R_{\min} = 0.30\,\text{m}$, maximum radius (within physical reach) $R_{\max} = 0.70\,\text{m}$.

**3. Elevation $\Phi$ (Tanden Crouch / Knee Bend & Corner Smoothing)**

$$\Phi_{\text{nom}} = k_{\text{fwd}} e_x - k_{\text{lat}}\left(\sqrt{e_y^2 + \epsilon_\Phi^2} - \epsilon_\Phi\right)$$

$$\Phi = \operatorname{clip}\left((1 - s_{\text{threat}})\,\Phi_{\text{nom}} + s_{\text{threat}}(-30^\circ),\; -30^\circ,\; +15^\circ\right)$$

Example coefficients: $k_{\text{fwd}} = 10^\circ$, $k_{\text{lat}} = 20^\circ$, smoothing width $\epsilon_\Phi = 0.05$. Writing the lateral caution term as $-k_{\text{lat}}\vert{}e_y\vert{}$ would leave a sharp kink at $e_y = 0$; replacing it with the pseudo-norm $\sqrt{e_y^2 + \epsilon_\Phi^2} - \epsilon_\Phi$ keeps the value strictly $0$ at $e_y = 0$ while forming a smooth curve (eliminating hip jitter from tiny left-right sway).

### 8.3.2 Failure Conditions and Proof of Defensive Convergence (Resolving an Early Draft Contradiction)

* **Theoretical Proof (Convergence Under Maximum Alert):** In the limit $s_{\text{threat}} \to 1$, $(1 - s_{\text{threat}}) \to 0$, so regardless of the magnitude or direction of $\mathbf{e}_{\text{intent}}$, the posture converges unconditionally and continuously to:
  $$R \to R_{\min} = 0.30\,\text{m}, \qquad \Phi \to -30.0^\circ$$
  (pulling limbs tightly inward and dropping the center of mass into a protective crouch). When calm ($s_{\text{threat}} = 0$), higher intent $\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2$ naturally extends $R$ into a confident stride and upright posture (near $+10^\circ$).
* **Failure Conditions (Domain of Validity):**
  1. **Reverse-Convergence Bug on $R$ in Early Drafts:** Writing $R = \operatorname{clip}(R_0 + k_R \Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2,\; R_{\min},\; R_{\max})$ without threat blending forces $R \ge R_0 = 0.50\,\text{m}$ forever (since $k_R > 0$ and $\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2 \ge 0$), causing strong repulsion to **pin the arms/legs fully extended at $R_{\max} = 0.70\,\text{m}$** instead of retracting to $R_{\min} = 0.30\,\text{m}$ (a classic contradiction spotted in the author's early notes).
  2. **$\pm\pi$ Wrap-Around Discontinuity:** Turning straight back jumps $\Theta = \operatorname{atan2}(e_y, e_x)$ between $+180^\circ$ and $-180^\circ$. Always wrap differences via $\operatorname{atan2}(\sin\Delta\Theta, \cos\Delta\Theta)$ when interpolating or rate-limiting.
  3. **Toggle Jitter at $\epsilon_\Theta$:** Noise crossing $\epsilon_\Theta$ alternates between updating and holding $\Theta$.
  4. **Mismatch with Link Physical Limits:** Leaving $R_{\max} \ge L_1 + L_2$ breaks Chapter 3's triangle inequality and produces `NaN`.
* **Remedy:** Always pull toward the defensive posture via convex blending with $s_{\text{threat}} \in [0, 1]$, enforce $R_{\max} < L_1 + L_2 - \epsilon$, add small hysteresis around $\epsilon_\Theta$ (e.g., release at $0.06$ / lock at $0.04$), and always wrap $\Delta\Theta$ via $\operatorname{atan2}(\sin\Delta\Theta, \cos\Delta\Theta)$.

### 8.3.3 Numerical Sanity-Check Table (4 Night-Escort Scenarios)

| Scenario | Input $\mathbf{e}_{\text{intent}} = (e_x, e_y)$ | Threat $s_{\text{threat}}$ | $\Vert{}\mathbf{e}_{\text{intent}}\Vert{}_2$ | Azimuth $\Theta$ | Radius $R$ | Elevation $\Phi$ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **A: Straight Escort** ($F_0 \to 0$ limit) | $(1.0,\; 0.0)$ | $0.0$ | $1.000$ | $0.0^\circ$ | $0.65\,\text{m}$ | $+10.0^\circ$ |
| **B: Bike from Right, Dodge Left** | $(0.2,\; +0.8)$ | $0.6$ | $0.825$ | $+76.0^\circ$ | $0.43\,\text{m}$ | $-23.2^\circ$ |
| **C: Surrounded / Stuck Hesitation** | $(-0.05,\; +0.05)$ | $0.2$ | $0.071$ | $+135.0^\circ$ | $0.47\,\text{m}$ | $-6.7^\circ$ |
| **Extreme: Maximum Alert** | Any | $1.0$ | Any | Held / heading | **$0.30\,\text{m}$** | **$-30.0^\circ$** |

---

## 8.4 Safety Guarantees in Abstract Space Without Physical Units: Hadamard Sensitivity & the Small-Gain Theorem

The variable $\mathbf{e}_{\text{temp}}$ has lost the lifeline of physical units ($[\text{m}], [\text{rad}]$). Here we prove **purely algebraically—without derivatives or matrix inversion**—that the closed feedback loop (environmental stress $s_{\text{env}} \to$ temperament modulation $\to$ output $\mathbf{u} \to$ sensor/stress $s_{\text{env}}$) will never self-excite or hunt.

### 8.4.1 "Derivative-Free" Global Lipschitz Bound of Smoothstep & Hadamard Sensitivity Analysis

Derivatives (local slopes) lose reliability at boundary points $x = a, b$ or across discrete-step finite jumps. Instead, evaluate the change ratio of Chapter 7's smoothstep $S(t) = 3t^2 - 2t^3$ ($t \in [0, 1]$) between *any* two points $0 \le t_1 < t_2 \le 1$ using **only factoring and completing the square**:

$$\begin{aligned} S(t_2) - S(t_1) &= 3(t_2^2 - t_1^2) - 2(t_2^3 - t_1^3) \\ &= (t_2 - t_1)\left[3(t_1 + t_2) - 2(t_1^2 + t_1 t_2 + t_2^2)\right] \end{aligned}$$

Substitute midpoint $p = \frac{t_1 + t_2}{2} \in [0, 1]$ and half-width $q = \frac{t_2 - t_1}{2} > 0$ (so $t_1 = p - q,\; t_2 = p + q$) into the bracketed expression $h(t_1, t_2) = 3(t_1 + t_2) - 2(t_1^2 + t_1 t_2 + t_2^2)$. Since $t_1 + t_2 = 2p$ and $t_1^2 + t_1 t_2 + t_2^2 = (p - q)^2 + (p^2 - q^2) + (p + q)^2 = 3p^2 + q^2$, completing the square yields:

$$\begin{aligned} h(t_1, t_2) &= 6p - 2(3p^2 + q^2) = 6p - 6p^2 - 2q^2 \\ &= \frac{3}{2} - 6\left(p - \frac{1}{2}\right)^2 - 2q^2 \le \frac{3}{2} \end{aligned}$$

Moreover, on $0 \le t_1, t_2 \le 1$ we have $2t_1 + t_2 \le 3$ and $t_1 + 2t_2 \le 3$, so $h(t_1, t_2) = t_1(3 - 2t_1 - t_2) + t_2(3 - t_1 - 2t_2) \ge 0$. Thus $0 \le S(t_2) - S(t_1) \le \frac{3}{2}(t_2 - t_1)$. Since clipping $\tilde{t} = \operatorname{clip}\left(\frac{s - s_{\text{low}}}{\Delta s},\; 0,\; 1\right)$ always satisfies $\vert{}\tilde{t}_2 - \tilde{t}_1\vert{} \le \frac{\vert{}s_2 - s_1\vert{}}{\Delta s}$, the following **global Lipschitz condition holds strictly for all real numbers $s_1, s_2 \in \mathbb{R}$, including finite jumps crossing $s_{\text{low}}$ and $s_{\text{high}}$**:

$$\vert{}w_0(s_2) - w_0(s_1)\vert{} = \vert{}S(\tilde{t}_2) - S(\tilde{t}_1)\vert{} \le \frac{3}{2\Delta s}\vert{}s_2 - s_1\vert{}$$

Apply this to component-wise **Hadamard-product modulation** $\mathbf{u}(s_{\text{env}}) = \mathbf{m}(s_{\text{env}}) \odot \mathbf{u}_{\text{base}}$ (each channel transitioning via $m_i(s_{\text{env}}) = (1 - w_0(s_{\text{env}})) m_{i,\text{base}} + w_0(s_{\text{env}}) m_{i,\text{def}}$). Defining each channel's **effective output swing** as $\Delta u_i^{\text{eff}} = \vert{}m_{i,\text{def}} - m_{i,\text{base}}\vert{} \cdot \vert{}u_{\text{base}, i}\vert{}$, the components decouple cleanly with zero cross-axis mixing:

$$\vert{}u_i(s_2) - u_i(s_1)\vert{} = \vert{}m_i(s_2) - m_i(s_1)\vert{} \cdot \vert{}u_{\text{base}, i}\vert{} = \vert{}w_0(s_2) - w_0(s_1)\vert{} \cdot \Delta u_i^{\text{eff}} \le \frac{3}{2\Delta s}\Delta u_i^{\text{eff}}\,\vert{}s_2 - s_1\vert{}$$

Squaring both sides, summing over $i = 1, \dots, n$, and taking the square root yields the vector finite-difference gain bound $\gamma_{\text{ctrl}}$ **without using a single matrix**:

$$\Vert{}\mathbf{u}(s_2) - \mathbf{u}(s_1)\Vert{}_2 \le \underbrace{\frac{3}{2\Delta s}\Vert{}\Delta\mathbf{u}^{\text{eff}}\Vert{}_2}_{\gamma_{\text{ctrl}}}\,\vert{}s_2 - s_1\vert{}$$

*(If $\vert{}m_{i,\text{def}} - m_{i,\text{base}}\vert{} \le 1$ for every channel, then $\Vert{}\Delta\mathbf{u}^{\text{eff}}\Vert{}_2 \le \Vert{}\mathbf{u}_{\text{base}}\Vert{}_2 \le \sqrt{n}\Vert{}\mathbf{u}_{\text{base}}\Vert{}_\infty$; for a single channel $n = 1$, $\gamma_{\text{ctrl}} = \frac{3}{2\Delta s}\Delta u^{\text{eff}}$.)*

### 8.4.2 Closed-Loop Stability Proof via the Small-Gain Theorem

Let $\gamma_{\text{plant}} > 0$ be the gain upper bound (incremental $L_2$ gain or one-step finite-difference bound) of the robot and environment dynamics mapping output change $\Delta\mathbf{u}$ back to observed stress change $\Delta s_{\text{env}}$.

By the **Small-Gain Theorem**, if the total round-trip loop gain product is strictly less than $1$, the response to any finite perturbation or disturbance contracts and remains bounded ($L_2$-stable), guaranteeing zero infinite oscillation or hunting runaway:

$$\gamma_{\text{plant}} \cdot \gamma_{\text{ctrl}} < 1 \iff \gamma_{\text{plant}} \cdot \left(\frac{3}{2\Delta s}\Vert{}\Delta\mathbf{u}^{\text{eff}}\Vert{}_2\right) < 1$$

Solving for the minimum temperament transition width $\Delta s$ uniquely yields the anti-hunting design inequality:

$$\Delta s > \frac{3}{2}\,\gamma_{\text{plant}}\,\Vert{}\Delta\mathbf{u}^{\text{eff}}\Vert{}_2$$

For example, in Section 8.5's single-channel test, $u_{\text{base}} = 1.2$ and $e_{\text{caution}}$ moves from $0.1 \to 1.0$, shifting $m = 1 - 0.5 e_{\text{caution}}$ from $0.95 \to 0.50$ (width $0.45$), so $\Delta u^{\text{eff}} = 0.45 \times 1.2 = 0.54$. For plant gain $\gamma_{\text{plant}} = 1.5$, the stability condition is:

$$\Delta s > \frac{3}{2} \times 1.5 \times 0.54 = 1.215$$

This inequality is the engineer's new lifeline in Part 3 (policy/temperament space), where physical units no longer exist.

* **Failure Conditions (Domain of Validity):**
  1. **Discretization Overshoot & Unmodeled Resonance:** Pure time delay preserves $L_2$ gain ($1$), but forward-Euler overshoot or high-frequency frame resonance can push effective $\gamma_{\text{plant}}$ above the nominal estimate and break $\gamma_{\text{plant}}\gamma_{\text{ctrl}} < 1$.
  2. **Steepening from Nested Masks ($c_{\text{touch}}$ Modulation):** As $w_0(s_{\text{env}})$ pushes Layer 1's lower threshold $c_{\text{touch}}$ toward $1.0$, the inner transition width $1.0 - c_{\text{touch}}$ shrinks, spiking inner sensitivity $\frac{3}{2(1.0 - c_{\text{touch}})}$.
  3. **Tracking Under Persistent Disturbances:** The Small-Gain Theorem guarantees boundedness (no divergence/self-oscillation), not strict point convergence—under continuous disturbances, the system exhibits bounded tracking (ISS).
* **Remedy:** Build a safety margin into $\Delta s$ (e.g., $\ge 1.2\times$ the theoretical bound), cap $c_{\text{touch}}$ via Section 8.1's constraint to avoid nested steepening, and re-verify the inequality using $\gamma_{\text{plant}}$ measured from step-disturbance tests on real hardware.

---

## 8.5 Chapter 8 Verification Code (Temperament Modulation, Tanden Conversion, Small-Gain Theorem — NumPy Only)

```python
import numpy as np

def smoothstep(x, a, b):
    t = np.clip((x - a) / np.maximum(b - a, 1e-12), 0.0, 1.0)
    return t * t * (3.0 - 2.0 * t)

TEMPERAMENT_LEVELS = {
    0: np.array([1.0, 0.1, 1.0, 1.0]),  # Level 0: Defensive / Turtle
    1: np.array([0.7, 0.4, 0.8, 0.7]),  # Level 1: Cautious / Polite
    2: np.array([0.4, 0.6, 0.5, 0.5]),  # Level 2: Balanced / Standard
    3: np.array([0.1, 0.9, 0.2, 0.3]),  # Level 3: Bold / Explorer
}

print("=== 8.1 & 8.2 Continuous Stress Interpolation of Temperament Levels ===")
for stress in [0.0, 0.2, 0.35, 0.6]:
    w0 = smoothstep(stress, 0.1, 0.5)
    e_temp = (1.0 - w0) * TEMPERAMENT_LEVELS[3] + w0 * TEMPERAMENT_LEVELS[0]
    v_max = 1.2 * (1.0 - 0.5 * e_temp[0])
    print(f"Stress {stress:.2f} -> def_weight w0={w0:.2f} | e_temp={np.round(e_temp, 2)} | v_max={v_max:.2f} m/s")

print("\n=== 8.3 2D Intent e_intent -> Tanden Spherical (R, Theta, Phi) & Defensive Convergence ===")
def intent_to_tanden(e_intent, s_threat, last_theta=0.0):
    e_norm = float(np.linalg.norm(e_intent))
    theta = float(np.arctan2(e_intent[1], e_intent[0])) if e_norm >= 0.05 else last_theta
    R_nom = 0.50 + 0.15 * e_norm
    R = float(np.clip((1.0 - s_threat) * R_nom + s_threat * 0.30, 0.30, 0.70))
    smooth_abs_ey = np.sqrt(e_intent[1] ** 2 + 0.05 ** 2) - 0.05
    phi_nom_deg = 10.0 * e_intent[0] - 20.0 * smooth_abs_ey
    phi_deg = float(np.clip((1.0 - s_threat) * phi_nom_deg + s_threat * (-30.0), -30.0, 15.0))
    return R, np.degrees(theta), phi_deg

for name, e_vec, s_th in [
    ("A: Straight escort ", np.array([1.0, 0.0]), 0.0),
    ("B: Left bike dodge ", np.array([0.2, 0.8]), 0.6),
    ("C: Stuck hesitation", np.array([-0.05, 0.05]), 0.2),
    ("Extreme: Max alert ", np.array([1.0, 0.0]), 1.0),
]:
    R, th_deg, ph_deg = intent_to_tanden(e_vec, s_th)
    print(f"{name} | R={R:.2f} m, Theta={th_deg:+6.1f} deg, Phi={ph_deg:+5.1f} deg")

print("\n=== 8.4 Closed-Loop Oscillation Check via Small-Gain Theorem (gamma_plant * gamma_ctrl < 1) ===")
# u_base = 1.2, e_caution in [0.1, 1.0] -> m = 1 - 0.5*e_caution in [0.95, 0.50] -> du_eff = 0.45 * 1.2 = 0.54
# For gamma_plant = 1.5, stability condition is delta_s > 1.5 * 1.5 * 0.54 = 1.215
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
    status = "[STABLE] Small-gain condition met" if oscillation < 1e-3 else "[OSCILLATING!] Gain too high (hunting)"
    return (f"delta_s={delta_s:.2f} (loop_gain_bound={loop_gain:.3f}) -> "
            f"steady={history[-1]:.4f}, std={oscillation:.5f} ({status})")

print(sim_closed_loop_temperament(delta_s=0.02))  # Ultra-narrow transition (~if-else) oscillates wildly
print(sim_closed_loop_temperament(delta_s=0.60))  # Looks wide, yet < 1.215 still hunts persistently
print(sim_closed_loop_temperament(delta_s=1.50))  # Exceeds 1.215 and converges cleanly
```
# Chapter 9 Practical Case Studies and Epilogue

## 9.1 Full-Chapter Integrated Architecture (Pure NumPy Reference Implementation)

Here we present a closed-loop reference implementation in pure NumPy—without external libraries—that integrates every mathematical component derived across Chapters 1–8:

1. Per-step inverse-transform reset to the Tanden origin (right-handed egocentric coordinates) (Chapters 2 & 3)
2. Dual Tabu Potential Field + dynamic bias + dynamic lateral slip (incorporating shoulder width, speed, and stride) + $L_2$ limiting + CCD ray-casting (Chapter 4)
3. Median + complementary filter + disturbance observer for proprioception + **dynamic auto-calibration of stride and speed** (Chapter 5)
4. Deterministic safety cage wrapping AI/untrusted inputs 100% from the outside + **dual-layer masking ($M_{\text{injury}}$ / $M_{\text{contact}}$) + double-clamped hugging radius `R_target`** + limping load redistribution on leg failure (Chapters 6 & 7)
5. Continuous modulation of temperament profile $\mathbf{e}_{\text{temp}}$ and defensive-convergence conversion from movement intent $\mathbf{e}_{\text{intent}}$ to Tanden spherical coordinates $(R, \Theta, \Phi)$ (Chapter 8)

This system breaks through an environment experiencing an unknown U-shaped maze, sensor spike outliers, and a mid-run single-leg failure simultaneously—without matrix inversions, derivative-based control, or `if-else` state transitions *(while the closed-form 2-link leg transform `solve_leg_ik_cosine` from Chapter 3 is included as a standalone check, the core safety of the control loop rests on Tanden-origin resets, spherical conversion, and deterministic masking)*.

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
    0: np.array([1.0, 0.1, 1.0, 1.0]),  # Level 0: Defensive / Turtle
    1: np.array([0.7, 0.4, 0.8, 0.7]),  # Level 1: Cautious / Polite
    2: np.array([0.4, 0.6, 0.5, 0.5]),  # Level 2: Balanced / Standard
    3: np.array([0.1, 0.9, 0.2, 0.3]),  # Level 3: Bold / Explorer
}

class RealitySafeController:
    """
    Autonomous control engine integrating Chapters 1-8 without heavy compute
    (Right-handed +x: forward, +y: left / NumPy only, no matrix inverse, no if-else FSM, no retraining)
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

        # Chapter 5: Sensor filter states (initialized on first observation to avoid startup spikes)
        self.yaw_est = 0.0
        self.mag_buf = None
        self.lpf_tau = None
        self.lpf_vel = None

        # Chapter 5.4: Dynamic auto-calibration of stride and speed (locked 1s window + IMU rising edge)
        self.current_stride = 0.20
        self.current_speed = 0.0
        self.calib_d_ref = -1.0
        self.calib_t_ref = 0.0
        self.acc_peaks = 0
        self.in_acc_peak = False

        # Chapter 8.3: Held Tanden azimuth
        self.last_theta = 0.0

        # Chapter 4: Egocentric history, stuck state, dual tabu memory [rel_x, rel_y, step_idx, amp, is_perm]
        self.rel_history = []
        self.tabu_points = []
        self.is_stuck = False

    def update_perception(self, gyro_z, mag_yaw_raw, currents, wheel_vels):
        """Chapter 5: Median + complementary filter + disturbance observer (proprioception)"""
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
        """Chapter 5.4: Dynamically calibrate stride/speed while approaching a stationary frontal object"""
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
        """Chapter 8.1-8.2: Continuous modulation of e_temp via environmental stress (using min(h))"""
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
            "c_touch": 0.20 * (1.2 - 0.8 * e_temp[2]),  # Dimensionless contact threshold (c_touch_0 < 0.833)
            "tau_touch": 3.0 * (1.2 - 0.8 * e_temp[2]),
            "tabu_decay": 0.008 * (1.5 - 1.3 * e_temp[3]),
        }

    def intent_to_tanden_spherical(self, e_intent, s_threat):
        """Chapter 8.3: Map 2D movement intent e_intent & threat s_threat to Tanden spherical (R, Theta, Phi)"""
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
        """Chapters 3 & 4: Tanden-origin potential + dynamic bias + dynamic slip + dual tabu + L2/CCD"""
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

        # Dynamic bias 1: relax goal attraction while stuck to prioritize escape
        k_att = 0.3 if self.is_stuck else 1.5
        f_att = min(k_att * dist_goal, 2.0) * e_g

        # Dynamic slip width (reflecting shoulder width, speed, and calibrated stride)
        speed_factor = float(np.clip(self.current_speed / 1.0, 0.5, 1.5))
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

        # Dynamic bias 2 & 3: speed-scaled permanent tabu + accelerated decay of old soft taboos when stuck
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
            f_tabu += (amp * decay / (sigma_t ** 2)) * np.exp(-np.dot(diff_t, diff_t) / (2 * sigma_t ** 2)) * diff_t

        f_total = f_att + f_rep + f_slip + f_tabu
        e_intent = f_total / (np.linalg.norm(f_total) + 1.0)
        s_threat = float(smoothstep(np.linalg.norm(f_rep + f_tabu), 0.5, 4.0))

        # L2 limiting (preserves normal/tangent ratio and incorporates stride-based step cap)
        max_step = min(params["v_max"] * self.dt, max(self.current_stride * 0.2, 0.01))
        step_vec = limit_l2(f_total * self.dt, max_step)

        # CCD ray-casting (quadratic equation) to prevent tunneling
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
        """Chapters 6 & 7: NaN/Inf safe-stop + fault load redistribution + dual-layer mask (M_contact / M_injury)"""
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
        """Chapter 7.2.2: Double-clamped compliance adjustment of hugging target radius R_target"""
        m_contact = smoothstep(c_t, params["c_touch"], 0.80)
        R_max_reach = self.L1 + self.L2 - 0.02
        return float(np.clip(R_mlp - k_soft * m_contact * (c_t - c_ideal), 0.30, R_max_reach))

    def solve_leg_ik_cosine(self, target_xz):
        """Chapter 3 (reference/standalone): Closed-form 2-link law-of-cosines IK with triangle-inequality clip"""
        R_safe = np.clip(np.hypot(target_xz[0], target_xz[1]), abs(self.L1 - self.L2) + 0.01, self.L1 + self.L2 - 0.01)
        theta2_mag = np.arccos(np.clip((R_safe**2 - self.L1**2 - self.L2**2) / (2.0 * self.L1 * self.L2), -1.0, 1.0))
        alpha = np.arccos(np.clip((self.L1**2 + R_safe**2 - self.L2**2) / (2.0 * self.L1 * R_safe), -1.0, 1.0))
        return np.arctan2(target_xz[1], target_xz[0]) + alpha, -theta2_mag

    def shift_egocentric_memory(self, dx_local, d_yaw):
        """Chapters 2 & 3: Inverse-transform past history and taboos to keep Tanden pinned at origin"""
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

# === Closed-loop run test (U-maze + yaw spikes + stride calibration + mid-run leg fault -> Level 0 shift) ===
# Note: Heading is fixed at yaw=0 in this simplified test to verify 2D translational behavior
np.random.seed(42)
ctrl = RealitySafeController(base_temperament=3)
pos = np.array([0.0, 0.0])
goal_world = np.array([7.0, 0.0])
obs_world = [np.array([3.5, y]) for y in np.linspace(-1.5, 1.5, 11)] + \
            [np.array([x, 1.5]) for x in np.linspace(1.5, 3.5, 7)] + \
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

    # Inject sensor noise, single spikes, and walking IMU vertical acceleration pulses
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

    # Standalone leg IK sanity check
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
    print(f"Verification complete: GOAL REACHED! (step {steps_run}, final pos {np.round(pos, 2)}, "
          f"est. stride {ctrl.current_stride:.3f}m, Tanden R={R_end:.2f}m/Phi={np.degrees(ph_end):+.1f} deg, "
          f"est. yaw {yaw:+.3f} rad, {elapsed_ms/steps_run:.4f} ms/step)")
else:
    print(f"Goal not reached within {max_steps} steps "
          f"(final pos {np.round(pos, 2)}, est. stride {ctrl.current_stride:.3f}m, est. yaw {yaw:+.3f} rad)")
```

---

## 9.2 Cross-Domain Transfer to Three Real-World Applications (Parameter Mapping Table)

Without changing a single line of the underlying math, simply swapping physical scales (distance, mass, time constants) and mask thresholds adapts the exact same architecture to three completely different domains:

| Design Element | Case A: Autonomous Mobile Robot (Indoor / Night Escort) | Case B: Wearable Walking Assist (Exoskeleton / Cap-Mounted) | Case C: Agricultural Assist Machine (Orchard / Furrow Driving) |
| :--- | :--- | :--- | :--- |
| **Tanden Origin $(0,0,0)$** | Vehicle geometric center (LiDAR reference) | Wearer's pelvis center (or head reference) | Vehicle center of gravity (or hitch point) |
| **Attraction / Repulsion / Slip** | Waypoint guidance & dodging walls/people | Supporting forward-lean intent & overhead/step alerts | Tracking furrow centerline & dodging trunks/workers |
| **Dual Tabu Memory** | Remembering dead ends, human corrections, close calls | Avoiding trip-prone strides or awkward paths | Permanently flagging mud pits (slip/stuck spots) |
| **Dynamic Stride/Speed Calib.** | Adapts shoulder/slip width via LiDAR delta + IMU peaks | Adapts on-device to wearer's stride (*not a white-cane/guide-dog replacement*) | Corrects speed for wheel/crawler slip ratio changes |
| **Deterministic Cage (2-Layer)** | Interpersonal contact/hugging ($M_{\text{contact}}$) + overheat/limit cut ($M_{\text{injury}}$) | Compliant human force sharing + joint-ROM protection | Yielding to branches/leaves + slope rollover / overcurrent cut |
| **Health Mask $\mathbf{h}$** | Limp-home drive on single-wheel/leg fault | Gradual assist taper on low battery (prevents sudden drop) | Shifting torque to opposite crawler when one clogs with mud |
| **Temperament $\mathbf{e}_{\text{temp}}$ / Tanden** | Level 2 default → Level 0 + defensive ($0.30\,\text{m}, -30^\circ$) on fault/crowd | Level 1 default → Level 0 on fatigue (*keeps standing torque, lowers max speed*) | Level 2 on farm road → Level 3 entering leafy rows |

---

## 9.3 Three Golden Rules for Field Parameter Tuning

Even when the equations are right, picking gains and time constants arbitrarily in the field invites oscillation. Here are three golden rules derived from our thought experiments:

1. **Rule 1: Lock the Outer Layer (Hard Safety Cage) First, Work Inward to Task & Temperament**
   * **Step 1 (Lock Physical Limits):** Measure max actuator speed $v_{\max}$, joint limits $[\theta_{\min}, \theta_{\max}]$, control period $\Delta t$, and reach limits $[R_{\min}, R_{\max\text{-reach}}]$. Lock $M_{\text{injury}}$ and $L_2$ Kinematic Clipping ($L_{\max} = v_{\max}\Delta t$) first. Unit-test that crazy upper-level commands never break the machine.
   * **Step 2 (Set Sensor Filter Time Constants):** Measure stationary noise standard deviation $\sigma_{\text{noise}}$ to pick median window width and complementary filter time constant $\tau$ (guideline: 10–30× control period, e.g., $\tau = 0.1\text{–}0.3\,\text{s}$ for $\Delta t = 10\,\text{ms}$).
   * **Step 3 (Tune Cooperation, Navigation & Temperament):** Finally tune $k_a$, $k_r$, $\alpha_{\text{slip}}$, and baseline temperament level. When enabling stress-coupled temperament modulation, lock the minimum transition width using Section 8.4's Small-Gain bound ($\Delta s > \frac{3}{2}\gamma_{\text{plant}}\Vert{}\Delta\mathbf{u}^{\text{eff}}\Vert{}_2$).

2. **Rule 2: Keep Smoothstep Transition Width at Least $4\times$ Noise Amplitude**
   Making $S(x; a, b)$ too narrow turns it right back into `if-else` and revives boundary chattering *(covers $\approx 95.4\%$ under Gaussian noise; pair with an upstream median filter for spike outliers)*:

$$\Delta x = b - a \ge 4\,\sigma_{\text{noise}}$$

3. **Rule 3: Set Repulsion Radius $d_0$ to at Least $2\times$ Braking Distance + Latency Coasting Distance**
   A vehicle running at $v_{\max}$ with max deceleration $a_{\max}$ requires braking distance $d_{\text{brake}} = \frac{v_{\max}^2}{2 a_{\max}}$ plus coasting distance $v_{\max} T_{\text{delay}}$ during control/communication delay (Part 2, Section 6.2). Violating this means physics already prevents stopping by the time the obstacle is noticed:

$$d_0 \ge 2\,d_{\text{brake}} + v_{\max} T_{\text{delay}} + R_{\text{body}} = \frac{v_{\max}^2}{a_{\max}} + v_{\max} T_{\text{delay}} + R_{\text{body}}$$

---

## 9.4 Limits and Failure Conditions of This Architecture (When *Not* to Use It)

Every equation has a **Domain of Validity**—places where it must *not* be used. This architecture (Tanden-origin spherical coordinates, Dual Tabu Potential Field, continuous temperament modulation, dual-layer safety masking) is specialized for "low compute, safe human coexistence, and gritty survival in unknown environments," not for high-speed dynamic control or globally optimal planning.

When stepping outside the six boundaries below, do not force this method through alone—layer coordinates or pair it with another theory (MPC, global planners, etc.).

### Six Structural Limits of This Architecture

1. **Giving Up Optimality & Detours (No Global Path Planner):** Potential fields + tabu search use only local gradients and past failure memories, so shortest paths are never guaranteed. In huge mazes requiring multi-kilometer detours away from the goal, pair it with a global planner (A*, RRT).
2. **Poor Fit for Single-Tanden Redundant Multi-Link Arms (e.g., 7-DOF):** Closed-form 2-link geometry assumes geometric symmetry. Simultaneous obstacle avoidance plus full 6-DOF end-effector pose control leaves single-origin solutions underdetermined.
3. **Ignoring Dynamic Balance (ZMP & Angular Momentum):** This method links kinematics and quasi-static forces cleanly, without computing full-body ZMP or inertial balance. Sudden hard stops or permanent-tabu dodges on tall bipeds can still tip the robot unless coupled to a lower-level MPC/ZMP balance loop.
4. **Deadlock (Loss of Liveness) Under Absolute Hard Masking:** Protecting hardware unconditionally via Layer 2 can freeze motion entirely. On steep slopes without mechanical brakes, going limp for thermal safety trades burnout for rolling downhill (the fail-safe vs. fail-operational dilemma).
5. **Weak Future Prediction in Dense Dynamic Crowds:** CCD and tabu points track *current* relative position/velocity without predicting others' future trajectories, risking the "Freezing Robot Problem" when dodging stale tabu locations directly into someone else's path.
6. **Memory Bloat & "Ghosts of the Past" (Stale Permanent Taboos):** Permanent taboos never decay, so removed obstacles or one-off false positives can permanently block narrow corridors without clearing or consolidation.

### Summary Table of Mitigations and Hybrid Architectures

| Limitation (Failure Condition) | Observed Symptom | Mitigation / Hybrid Pairing |
| :--- | :--- | :--- |
| **1. No Global Optimality** (local gradient + tabu only) | Long detours in huge mazes or city blocks. | **Add a map + A*/Dijkstra global brain above:** emit coarse sub-goals every few meters and delegate local dodging/social navigation to this architecture. |
| **2. Redundant Multi-Link DOF** (single-Tanden limit) | 6–7 DOF arm pose + avoidance underdetermined. | **Nest hierarchical Tanden frames (Primary → Secondary → Terminal):** pelvis for torso, shoulder/hip for 2-link law of cosines, wrist for orientation. Keeps $O(1)$ inverse-free math with independent dual-layer masks per tier. |
| **3. No Dynamic Balance** (ignores ZMP / angular momentum) | Sudden dodge tips over a tall biped. | **Pair with a lower-level ZMP/IMU reflex loop:** or tie caution $e_{\text{caution}}$ directly to angular-velocity sway norm to automatically shrink stride and speed when wobbling. |
| **4. Hard-Mask Deadlock** (absolute safety halts motion) | Overheat limp on a steep hill causes runaway rollback. | **Separate "Limp" from "Mechanical Brake (Lock)":** go limp on flat ground / human contact; lock electromagnetic brakes whenever slope exceeds a threshold. |
| **5. No Moving-Obstacle Prediction** (present state only) | Dodging a stale tabu jumps into another pedestrian. | **Attach velocity drift to dynamic taboos:** propagate $\mathbf{p}_{\text{tabu}}(t)$ forward using estimated obstacle velocity $\hat{\mathbf{v}}_{\text{obs}}$. |
| **6. Stale Permanent Taboos** ("ghosts of the past") | Cleared cargo stays blocked forever. | **Ray-pass-through clearing:** decay even permanent tabu strength $A_{\text{tabu}}$ stepwise *only* when a live LiDAR beam passes straight through that coordinate unblocked (plus GMM merging for long-term memory). |

## 9.5 Epilogue: Passing the Baton to Future Engineers

As I wrote at the beginning of these notes, I am neither a special genius nor someone backed by a massive research budget. I simply paused before copying equations into code and kept asking stubborn, mischievous questions with paper, pencil, and thought experiments: *"What happens if this denominator hits zero?" "What if this sensor lies?" "What if one component breaks?"*

Modern engineering is blessed with astonishing compute and polished AI libraries. Anyone can invoke complex matrix decompositions, vision models, or reinforcement learning in just a few lines. That is wonderful progress.

Yet a "convenient, powerful black box" betrays reality without warning the instant its training distribution and Domain of Validity break. And in the physical real world, there is no `Ctrl + Z`. Broken gears do not grow back, fallen robots get damaged, and the trust of the people working alongside you vanishes in a heartbeat.

That is why I ask you never to let go of the power to derive principles with your own head and protect reality inside a mathematical cage:

* Before leaning on heavy matrix inverses or derivatives, place your own stance (the Tanden) at the origin and redraw the geometry.
* Before buying perfect sensors, listen to the current and tracking-error tremors of the motors you already have.
* Before blindly trusting uncertain AI proposals, design the resilience to "keep walking even when broken" using continuous masks and conservation laws.

The equations and code left here are not finished scripture. They are a modest "thinking draft (a baton)" to help you climb the unknown walls you will meet in the field.

Please take this baton, rewrite it through your own thought experiments and field wisdom, and build beautiful systems that never betray reality. From the bottom of my heart, I wish you well, future engineer.

---

# Appendix: Automated Verification and Counterexample Testing with Python (SymPy / NumPy)

To practice the "habit of sanity-checking beyond copy-paste" introduced in Chapter 0, Section 0.2, here is a sample combining offline symbolic checks (SymPy) with a 100,000-trial adversarial fuzz test of the deterministic safety cage (NumPy).

```python
import sympy as sp
import numpy as np

print("=== Appendix A: SymPy Check of Spherical Jacobian Singularities ===")
R, Theta, Phi = sp.symbols('R Theta Phi', real=True)
X = sp.Matrix([
    R * sp.cos(Phi) * sp.cos(Theta),
    R * sp.cos(Phi) * sp.sin(Theta),
    R * sp.sin(Phi)
])
J = X.jacobian(sp.Matrix([R, Theta, Phi]))
det_J = sp.simplify(J.det())
print("Symbolically derived det(J):", det_J)
# Note: Depending on SymPy version, Phi may appear as pi/2, 3*pi/2 (equiv. to ±pi/2 mod 2*pi)
print("Singularities (det(J)=0)   :", sp.solve(det_J, [R, Phi]))

print("\n=== Appendix B: SymPy Check of Smoothstep Continuity (C^1 Smooth, C^2 Step) & Max Slope ===")
t = sp.symbols('t', real=True)
S = 3 * t**2 - 2 * t**3
dS = sp.diff(S, t)
d2S = sp.diff(S, t, 2)
print(f"Boundary t=0: val={S.subs(t, 0)}, d1={dS.subs(t, 0)}, d2={d2S.subs(t, 0)} (0 outside)")
print(f"Boundary t=1: val={S.subs(t, 1)}, d1={dS.subs(t, 1)}, d2={d2S.subs(t, 1)} (0 outside)")
print(f"Max slope (t=0.5): {dS.subs(t, sp.Rational(1, 2))}  <-- Exact match with theory (3/2)")

print("\n=== Appendix C: SymPy Derivative-Free Global Lipschitz Proof & Small-Gain Bound ===")
t1, t2, p, q, du_eff, gamma_plant = sp.symbols('t1 t2 p q du_eff gamma_plant', real=True)
S_fn = lambda x: 3 * x**2 - 2 * x**3
diff_factor = sp.cancel((S_fn(t2) - S_fn(t1)) / (t2 - t1))
completed = sp.simplify(
    diff_factor.subs({t1: p - q, t2: p + q})
    - (sp.Rational(3, 2) - 6 * (p - sp.Rational(1, 2))**2 - 2 * q**2)
)
print("Factored difference quotient h(t1, t2) =", diff_factor)
print("Residual vs. completed square (0 = exact):", completed)
ds_min = (sp.Rational(3, 2) * gamma_plant * du_eff).subs(
    {gamma_plant: sp.Rational(3, 2), du_eff: sp.Rational(54, 100)}
)
print("Stability boundary from Sec. 8.5: delta_s >", ds_min, f"= {float(ds_min):.3f}")

print("\n=== Appendix D: SymPy Check of Tanden Max-Alert Convergence & Smoothed |e_y| ===")
e_y, eps_phi, R_nom, phi_nom, s_th = sp.symbols('e_y eps_phi R_nom phi_nom s_th', real=True)
R_expr = (1 - s_th) * R_nom + s_th * sp.Rational(3, 10)
phi_expr = (1 - s_th) * phi_nom + s_th * (-30)
smooth_abs = sp.sqrt(e_y**2 + eps_phi**2) - eps_phi
print(f"s_th=1.0 limit: R={R_expr.subs(s_th, 1)} m, Phi={phi_expr.subs(s_th, 1)} deg (strictly converges to defense)")
print(f"Smoothed |e_y| at e_y=0: val={smooth_abs.subs(e_y, 0).subs(eps_phi, sp.Rational(1, 20))}, "
      f"deriv={sp.diff(smooth_abs, e_y).subs(e_y, 0).subs(eps_phi, sp.Rational(1, 20))} (no kink)")

print("\n=== Appendix E: NumPy 100,000-Trial Extreme Fuzz Test of Deterministic Safety Cage ===")
def deterministic_cage(u_ai, theta_obs, theta_min=-1.5, theta_max=1.5, u_limit=2.0):
    # 1. Sanitize NaN / Inf to safe 0.0 (same as Part 2, Sec. 6.2)
    u_clean = np.nan_to_num(u_ai, nan=0.0, posinf=0.0, neginf=0.0)
    # 2. Self-defense mask (symmetric one-way guard on both upper and lower limits)
    tau_hi = np.clip((theta_obs - (theta_max - 0.1)) / 0.1, 0.0, 1.0)
    tau_lo = np.clip(((theta_min + 0.1) - theta_obs) / 0.1, 0.0, 1.0)
    m_injury_hi = tau_hi * tau_hi * (3.0 - 2.0 * tau_hi)
    m_injury_lo = tau_lo * tau_lo * (3.0 - 2.0 * tau_lo)
    m_hard = (1.0 - m_injury_hi) if u_clean > 0 else ((1.0 - m_injury_lo) if u_clean < 0 else 1.0)
    # 3. Physical max output clipping
    return np.clip(m_hard * u_clean, -u_limit, u_limit)

np.random.seed(0)
violations = 0
for _ in range(100000):
    u_crazy = np.random.choice([np.nan, np.inf, -np.inf, 1e9, -1e9, np.random.normal(0, 10)])
    theta_rand = np.random.uniform(-2.0, 2.0)
    u_safe = deterministic_cage(u_crazy, theta_rand)
    # Violation: NaN output, exceeds cap, or pushing outward at/past upper or lower joint limit
    if (np.isnan(u_safe)
            or abs(u_safe) > 2.0 + 1e-9
            or (theta_rand >= 1.5 and u_safe > 1e-9)
            or (theta_rand <= -1.5 and u_safe < -1e-9)):
        violations += 1

print(f"Safety-cage breaches across 100,000 adversarial AI & boundary attacks: {violations} (complete defense verified)")
```
"How can we design human-friendly robots without overly relying on computational resources?" — This is the central question of this book. Inspired by a mentor who taught me to design safe and lightweight systems, I spent my retirement exploring how far I could go using just an inexpensive tablet in front of me. Through brainstorming with an AI (Gemini), I organized these notes by combining control theory, optimization methods, and computer science. I am neither a researcher nor an expert, but I would greatly appreciate your peer review and hope you find these notes helpful.

The foundational idea, which is also presented as a design challenge in this book, is documented on the following GitHub repository:

[https://github.com/taigensato/-Emotion-Tabu-Edge-Biped-Autonomous-Night-Escort-Robot-Architecture-2-AI-](https://github.com/taigensato/-Emotion-Tabu-Edge-Biped-Autonomous-Night-Escort-Robot-Architecture-2-AI-)

# Chapter 0 Preface: Engineering as a Baton, and Observing Humans

## 0.1 Respect for the Wisdom of Our Predecessors and the Responsibility of Those Who Inherit It

The calculus, linear algebra, and control theory we use every day are the crystallization of centuries of blood and sweat by those who came before us. Because Newton and Leibniz created the language to describe motion, Euler and Lagrange refined it, and Lyapunov established the criteria for stability, we can now move robots and launch rockets with just a few lines of code.

The equations of our predecessors are beautiful. However, between "an equation being beautiful" and "a real machine operating safely," there flows a deep, dark river. In textbook exercises, friction is zero, sensors have no noise, computation speed is infinitely fast, and angles are cleanly continuous between $-\pi$ and $\pi$. In the real world, however, cables tangle, motors heat up, and sensors suddenly spit out anomalous values.

Passing the baton received from our predecessors to the next generation without dropping it does not mean simply memorizing formulas and applying them. It means seeing through *"What part of reality was discarded to construct this equation?"* and building a design (a safety cage) that allows the system to stop safely without hurting anyone when reality betrays the equation's assumptions.

## 0.2 The Habit of Sanity-Checking to Avoid "Copy-Paste" Engineering

Today, we live in an era where AI can generate plausible-looking equations and polished control code in seconds. Yet, if just one sign in the generated code is flipped, or if a single line guarding against division by zero is missing, real hardware turns into a weapon.

Throughout this book, every chapter pairs a **rigorous theoretical derivation (proof)** with its **failure conditions (Domain of Validity)**. Whenever you look at an equation, get into the habit of questioning the following three things first:

1. **Do the units (dimensions) match?** Are you directly adding meters ($\mathrm{m}$) and radians ($\mathrm{rad}$)? In an abstract space where units disappear, do you know the sensitivity scaling factors?
2. **What happens at the boundaries (limits and singularities)?** How does the system behave when a denominator becomes zero, when an angle wraps around $\pm\pi$, or when computation delay exceeds its limit?
3. **Do humans and the environment behave as assumed?** Users do not operate machines according to the manual. Floors are not flat, and unknown obstacles always appear.

## 0.3 Tragedies Born in the Gap Between Mathematical Models and Human Operation

Engineering accidents do not happen purely from hardware failures. Many of the most painful and instructive tragedies occur in the gap between *"the ideal human assumed by the mathematical model"* and *"the real human acting in panic or complacency."*

### 1. Tug-of-War Between "Well-Intentioned Auto-Correction" and Human Panic (Control Conflict)
* **Assumption of the model:** "Sensor values are accurate, and the system always steers to stabilize the vehicle/aircraft. The human trusts and assists the system."
* **Real-world tragedy:** Due to a faulty or iced-over angle-of-attack sensor, the system mistakenly judged that the aircraft was stalling and repeatedly triggered automatic control to pitch the nose down forcefully. Terrified of crashing into the ground, the pilot pulled the control stick back desperately, but the mathematical model treated this as a "pilot error (disturbance)" and output an even stronger nose-down force.
* **Lesson:** When a human and a system fight over the same control surface (actuator), unless the math explicitly incorporates *who holds override authority* and *when the system must step back (fail-safe)* during anomalies, the more advanced the control theory, the more effectively it drives the human toward death.

### 2. Reversing and Runaways Caused by "Mode Illusion" (Interface Disconnect)
* **Assumption of the model:** "If state variable `mode` is A, go forward; if B, go backward. Since it is displayed on the screen (UI), the operator obviously understands it."
* **Real-world tragedy:** In electronically controlled gear shifters or medical radiation therapy consoles, the operator pressed the input hard while firmly believing they were in a safe verification mode (or forward gear). In reality, the device was in a different mode and began behaving in the exact opposite way intended (sudden reversing or over-irradiation). When panicked, humans rarely suspect their own perception is wrong; they assume "the output isn't enough," push even harder, and amplify the tragedy.
* **Lesson:** State transitions that ignore human cognitive limits are lethal. Physical separation of operating feel and hard limits (a deterministic safety cage) that detect and block panic inputs are indispensable.

### 3. Boundary Breakthrough Caused by "Overconfidence in Safety Devices" (Risk Homeostasis)
* **Assumption of the model:** "As long as we stay inside the tire's friction circle (grip limit), the car turns and stops exactly according to the control law."
* **Real-world tragedy:** Because electronic stability control is so remarkably good, the driver fails to notice that the road is icy (the friction coefficient $\mu$ has dropped drastically) and enters a curve at their usual speed. The moment they cross the absolute physical limit (outside the friction circle) by even a millimeter, the electronic control that had been working flawlessly suddenly loses authority, leaving the human hurtling into a wall at an unrecoverable speed.
* **Lesson:** A mathematical model performing "flawlessly right up to the limit" does not necessarily mean it is safe. Designs that warn the human well before reaching the Domain of Validity and gradually degrade performance (graceful degradation) are what protect humans from the cliff of physical laws.

## 0.4 How to Read This Book: The "Abstraction Ladder" of Variable $\mathbf{e}$ and an Engineer's Duty

To connect undergraduate liberal arts mathematics, computer science, physics, optimization, and the limits of probability with a single thread, this book tells its story around one unified symbol: the state variable $\mathbf{e}$. While keeping the same control and optimization backbone, the meaning of $\mathbf{e}$ is progressively abstracted across the parts:

* **Part 1 (Chapters 1–3): Securing Your Footing [Beginner: $\mathbf{e}$ = Physical Variables]**
  After proving the failure conditions of calculus/linear algebra and the finite precision and time delays of computers, we first treat $\mathbf{e}$ as visible physical quantities: position and angle errors ($\mathrm{m}, \mathrm{rad}$). Holding tightly onto the lifeline of physical units, we solidify the foundations of potential fields (Lyapunov functions) and singularity avoidance via "Tanden-origin spherical coordinates."
* **Part 2 (Chapters 4–7): Coming to Terms with Reality [Intermediate: $\mathbf{e}$ = States, Errors, and Penalties]**
  We learn the "Dual Tabu Potential Field" and $L_2$ limiting to escape local minima, lifting $\mathbf{e}$ into a "dimensionless composite state and penalty space." Furthermore, we confront the limits of probability and AI—out-of-distribution (OOD) inputs and one-shot reality—and build the algebraic structure of a deterministic safety cage that binds uncertain AI inference 100% from the outside.
* **Part 3 (Chapters 8–9 & Appendix): Seeing the Whole Picture [Advanced: $\mathbf{e}$ = Policy Space & Temperament]**
  Finally, $\mathbf{e}$ ascends into a "policy-space / temperament vector" governing the blending of multiple motion policies and behavioral tendencies. Here, the lifeline of physical units is completely detached, so we verify the closed-loop stability of the entire system using Hadamard-product sensitivity analysis and the Small-Gain Theorem, leading into case studies for robots and walking-assist devices.

Creating brilliant algorithms and human-like behaviors (policies) is where an engineer shows their skill. However, no matter how clever a policy may be, ensuring through mathematics and physics that the system hurts no one in situations the designer never anticipated (out-of-design scenarios) is the non-negotiable duty of an engineer.

---

# Part 1: Securing Your Footing

> Beginner: $\mathbf{e}$ = Physical Variables ($\mathrm{m}, \mathrm{rad}$)

# Chapter 1 Why Linear Algebra and Calculus Can Describe Reality (And Where They Lie)

## 1.1 Derivation of Local Linearization (Taylor Expansion) and Proof of Failure for "Higher-Order Remainder Terms"

Every real-world physical system (robot joint torque, air resistance, friction, the restoring force of a pendulum) is nonlinear. The **Taylor expansion** is our sole weapon for reducing these nonlinearities into linear algebra (matrix operations) that we can solve by hand or on a microcontroller.

### 1.1.1 Derivation of Linear Approximation via Taylor Expansion

Let $\mathbf{e} = \mathbf{x} - \mathbf{x}_0$ (units: $\mathrm{m}, \mathrm{rad}$) be the physical error vector measured from an equilibrium point (or target state) $\mathbf{x}_0 \in \mathbb{R}^n$. Assuming a scalar function $f(\mathbf{x})$ is sufficiently smooth ($C^3$ class) in the neighborhood of $\mathbf{x}_0$, we introduce a one-dimensional parameter $s \in [0, 1]$ and define an auxiliary function $g(s)$ along the straight line connecting $\mathbf{x}_0$ to $\mathbf{x}_0 + \mathbf{e}$:

$$g(s) = f(\mathbf{x}_0 + s\mathbf{e})$$

Applying the single-variable Taylor's theorem to $g(s)$ around $s = 0$ and substituting $s = 1$ yields:

$$g(1) = g(0) + g'(0) + \frac{1}{2}g''(0) + \frac{1}{6}g'''(\xi) \quad (0 < \xi < 1)$$

Here, each component of $\mathbf{x}(s) = \mathbf{x}_0 + s\mathbf{e}$ is $x_i(s) = x_{0,i} + s e_i$, so $\frac{dx_i}{ds} = e_i$. Computing $g'(s)$ using the multivariable chain rule:

$$g'(s) = \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} \frac{dx_i}{ds} = \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} e_i = \nabla f(\mathbf{x}_0 + s\mathbf{e})^T \mathbf{e}$$

Differentiating once more with respect to $s$, we obtain the second derivative $g''(s)$:

$$\begin{aligned} g''(s) &= \frac{d}{ds} \left( \sum_{i=1}^n \frac{\partial f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i} e_i \right) \\ &= \sum_{i=1}^n \left( \sum_{j=1}^n \frac{\partial^2 f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_j \partial x_i} \frac{dx_j}{ds} \right) e_i \\ &= \sum_{i=1}^n \sum_{j=1}^n \frac{\partial^2 f(\mathbf{x}_0 + s\mathbf{e})}{\partial x_i \partial x_j} e_i e_j \\ &= \mathbf{e}^T H(\mathbf{x}_0 + s\mathbf{e}) \mathbf{e} \end{aligned}$$

Here, $H(\mathbf{x})$ is the Hessian matrix whose $(i, j)$-entry is $\frac{\partial^2 f}{\partial x_i \partial x_j}$ (by Schwarz's theorem under the $C^3$ assumption, $H$ is symmetric). Substituting $s = 0$, noting $g(1) = f(\mathbf{x}_0 + \mathbf{e})$ and $g(0) = f(\mathbf{x}_0)$, and defining the third- and higher-order remainder as $R_3(\mathbf{e}) = \frac{1}{6}g'''(\xi)$, we derive the multivariable Taylor expansion:

$$f(\mathbf{x}_0 + \mathbf{e}) = f(\mathbf{x}_0) + \nabla f(\mathbf{x}_0)^T \mathbf{e} + \frac{1}{2}\mathbf{e}^T H(\mathbf{x}_0) \mathbf{e} + R_3(\mathbf{e})$$

For a vector-valued function $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$, applying this first-order approximation to each component $f_k(\mathbf{x})$ ($k = 1, \dots, m$) and stacking them gives the linear approximation using the Jacobian matrix $J(\mathbf{x}_0) = \left.\frac{\partial \mathbf{f}}{\partial \mathbf{x}}\right\vert{}_{\mathbf{x}=\mathbf{x}_0}$:

$$\mathbf{f}(\mathbf{x}_0 + \mathbf{e}) - \mathbf{f}(\mathbf{x}_0) \approx J(\mathbf{x}_0)\mathbf{e}$$

### 1.1.2 Proof of Failure Conditions (Domain of Validity)

* **Theory:** If the target system is sufficiently smooth ($C^3$ class) and the physical error $\Vert\mathbf{e}\Vert$ is sufficiently small, the quadratic and higher-order curvature terms (the Hessian $H$) can be ignored, and the world can be described as a linear map via the matrix $J$.
* **Derivation of Failure Conditions:** First, as a case where the premise itself collapses, crossing a corner or step (a non-differentiable discontinuity) such as a contact collision surface or an `if-else` branch in code invalidates the Taylor expansion itself, causing local linearization to fail immediately (the remedy for this is covered in Part 2, Section 7.1).

  With that noted, consider a scalar function (or each component of a vector-valued function) where the function is smooth. If a multidimensional vector $\mathbf{e}$ mixes different physical units such as $\mathrm{m}$ and $\mathrm{rad}$, the Euclidean norm $\Vert\mathbf{e}\Vert$ cannot be defined directly; we therefore assume it is normalized (made dimensionless) by dividing by representative lengths or angles. We also use the spectral norm $\Vert H(\mathbf{x}_0)\Vert_2$ (for a symmetric matrix, the maximum absolute value of its eigenvalues).

  By the Cauchy–Schwarz inequality, $\vert\nabla f(\mathbf{x}_0)^T \mathbf{e}\vert \le \Vert\nabla f(\mathbf{x}_0)\Vert\Vert\mathbf{e}\Vert$, and by the definition of the spectral norm, $\left\vert\frac{1}{2}\mathbf{e}^T H(\mathbf{x}_0)\mathbf{e}\right\vert \le \frac{1}{2}\Vert H(\mathbf{x}_0)\Vert_2\Vert\mathbf{e}\Vert^2$. As a rule of thumb for when the linear approximation holds, we solve for the limiting radius $r_{\text{linear}}$ (*note: this "radius" is the norm magnitude in error space, not necessarily a physical length $\mathrm{m}$; for an angular system its unit is $\mathrm{rad}$*) where the two upper bounds become equal, assuming $\Vert H(\mathbf{x}_0)\Vert_2 > 0$:

$$\Vert\nabla f(\mathbf{x}_0)\Vert \Vert\mathbf{e}\Vert = \frac{1}{2}\Vert H(\mathbf{x}_0)\Vert_2 \Vert\mathbf{e}\Vert^2 \implies r_{\text{linear}} = \frac{2\Vert\nabla f(\mathbf{x}_0)\Vert}{\Vert H(\mathbf{x}_0)\Vert_2}$$

As a concrete example, consider the restoring force function of a simple pendulum, $f(\theta) = \sin\theta$:
1. Around $\theta_0 = 0$, the first derivative is $f'(0) = \cos 0 = 1$ and the second derivative is $f''(0) = -\sin 0 = 0$. The quadratic term vanishes, leaving the cubic term $-\frac{1}{6}\theta^3$ dominant (since the denominator of $r_{\text{linear}}$ is zero, we must compare against the cubic term instead).
2. On the other hand, around a tilted operating point $\theta_0 = \frac{\pi}{4} \approx 0.785\text{ rad}$,
   $$f'\left(\frac{\pi}{4}\right) = \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2}, \qquad f''\left(\frac{\pi}{4}\right) = -\sin\frac{\pi}{4} = -\frac{\sqrt{2}}{2}$$
   so the effective radius obtained by comparing against the quadratic term is:
   $$r_{\text{linear}} = \frac{2 \cdot \frac{\sqrt{2}}{2}}{\frac{\sqrt{2}}{2}} = 2.0\text{ rad}$$

However, there is **a trap here that a field engineer must never overlook**. Just $r_{\text{sign}} = \frac{\pi}{2} - \frac{\pi}{4} = \frac{\pi}{4} \approx 0.785\text{ rad}$ beyond $\theta_0 = \frac{\pi}{4} \approx 0.785\text{ rad}$, crossing $\theta = \frac{\pi}{2} \approx 1.571\text{ rad}$ flips the sign of the true gradient $f'(\theta) = \cos\theta$ itself from positive to negative.
For example, in an inverse problem tracking a target output $f_d$ with $f(\theta) = \sin\theta$ (using Jacobian-transpose / gradient feedback $u = -K J(\theta_0)^T (f(\theta) - f_d)$), if you overconfidently assume "half of $r_{\text{linear}} = 2.0\text{ rad}$ ($1.0\text{ rad}$) should be safe" and allow motion up to $\theta = 0.785 + 1.0 = 1.785\text{ rad}$, the positive gradient $J(\theta_0) > 0$ believed by the linear model conflicts with the true negative gradient $f'(\theta) < 0$. The control law then acts in the **opposite direction (positive feedback)** and runs away instead of returning to the target.

* **Remedy:** Treat $r_{\text{linear}}$ strictly as a "local guideline comparing against the quadratic term," and always check the distance $r_{\text{sign}}$ to the boundary (critical point) where higher-order terms flip the gradient's sign. Then, restrict the norm of the target error $\Vert\mathbf{e}\Vert$ passed to the linear controller to less than half of $\min(r_{\text{linear}}, r_{\text{sign}})$ (by inserting a reference governor that moves the target value in small steps).

### 1.1.3 Sanity-Check Code: Linearization Failure and Gradient Inversion of a Simple Pendulum (NumPy Only)

```python
import numpy as np

print("=== 1.1 Linearization Failure and Gradient Inversion of f(theta)=sin(theta) ===")
theta0 = np.pi / 4          # Reference point: 45 deg (~0.785 rad)
f0 = np.sin(theta0)
J0 = np.cos(theta0)         # Gradient believed by the linear model (+0.707)

# Compare true value, linear approximation, and true gradient as error e [rad] grows
for e in [0.1, 0.5, np.pi / 4, 1.0]:
    theta = theta0 + e
    true_val = np.sin(theta)
    linear_approx = f0 + J0 * e
    true_grad = np.cos(theta)
    if abs(true_grad) < 1e-12:
        warning = " <-- Critical point (zero gradient!)"
    elif true_grad < 0:
        warning = " <-- Gradient inversion (runaway via positive feedback!)"
    else:
        warning = ""
    print(f"Error e={e:5.3f} rad (theta={np.degrees(theta):5.1f} deg) | "
          f"True={true_val:6.3f}, Linear={linear_approx:6.3f} | "
          f"True grad={true_grad:6.3f}{warning}")
---

*Engineering Notes From A Retired Engineer To Future Ones — Mathematics That Never Betrays Reality*
Chapters 0–9 + Part 1 Appendix + Final Appendix Complete.

