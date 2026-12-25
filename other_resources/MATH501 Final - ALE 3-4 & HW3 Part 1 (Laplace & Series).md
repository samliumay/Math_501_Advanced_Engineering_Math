---
course: MATH 501 Advanced Engineering Mathematics
type: worked-bank
scope: Ch.3-4 (ALE 3, ALE 4, HW3 P1-P12)
---

# MATH501 Final — ALE 3–4 & HW3 Part 1 (Laplace & Series)

Worked exam-prep problem bank covering Chapters 3–4: Active Learning Exercises 3 and 4 plus WeBWorK Homework 3 Problems 1–12.
Related vault notes: [[MATH501 L03 - The Laplace transform]], [[MATH501 L03 - The Laplace transform - quiz]], [[MATH501 L04 - Series solutions of ODEs]], [[MATH501 L04 - Series solutions of ODEs - quiz]].

---

## 1. Active Learning Exercises (ALE 3 & ALE 4)

> [!tip] Exam Pattern
> ALE 3 tests the complete Laplace pipeline for a piecewise constant forcing function with a repeated real root: unit-step rewriting, repeated-factor partial fractions, both shifting theorems, and continuity of $y$ and $y'$ across the switch point.
> ALE 4 tests a three-term power series recurrence about an ordinary point where every shifted sum must be aligned to $x^n$ and the $n = 0$ term must be peeled off separately before reading off $y_1$ ($c_0 = 1, c_1 = 0$) and $y_2$ ($c_0 = 0, c_1 = 1$).

### ALE 3 — Piecewise Step Forcing IVP

Find the solution of the initial value problem $y'' + 2y' + y = f(t)$, $y(0) = 0$, $y'(0) = 1$ using the Laplace transform, where $f(t) = 2$ if $0 < t < 1$ and $f(t) = 1$ if $t > 1$.

> [!success]- Step-by-Step Solution
> **Step 1 — Unit-step representation of $f(t)$.**
> $$f(t) = 2 - u(t-1), \qquad \mathcal{L}\{f(t)\} = \frac{2}{s} - \frac{e^{-s}}{s}.$$
>
> **Step 2 — Transform the IVP.**
> With $y(0) = 0$ and $y'(0) = 1$:
> $$\bigl(s^2 Y(s) - 1\bigr) + 2s Y(s) + Y(s) = \frac{2}{s} - \frac{e^{-s}}{s}.$$
> Collect $Y(s)$:
> $$(s+1)^2 Y(s) = 1 + \frac{2}{s} - \frac{e^{-s}}{s},$$
> so
> $$Y(s) = \frac{1}{(s+1)^2} + \frac{2}{s(s+1)^2} - \frac{e^{-s}}{s(s+1)^2}.$$
>
> **Step 3 — Partial fractions.**
> Set $\dfrac{1}{s(s+1)^2} = \dfrac{A}{s} + \dfrac{B}{s+1} + \dfrac{C}{(s+1)^2}$, so $1 = A(s+1)^2 + Bs(s+1) + Cs$:
> - $s = 0 \implies A = 1$,
> - $s = -1 \implies -C = 1 \implies C = -1$,
> - $s^2$ coefficient: $A + B = 0 \implies B = -1$.
>
> Thus
> $$\frac{1}{s(s+1)^2} = \frac{1}{s} - \frac{1}{s+1} - \frac{1}{(s+1)^2}.$$
> Substituting into $Y(s)$ gives
> $$\begin{aligned}
> Y(s) &= \frac{1}{(s+1)^2} + 2\left(\frac{1}{s} - \frac{1}{s+1} - \frac{1}{(s+1)^2}\right) \\
> &\quad - e^{-s}\left(\frac{1}{s} - \frac{1}{s+1} - \frac{1}{(s+1)^2}\right) \\
> &= \left(\frac{2}{s} - \frac{2}{s+1} - \frac{1}{(s+1)^2}\right) \\
> &\quad - e^{-s}\left(\frac{1}{s} - \frac{1}{s+1} - \frac{1}{(s+1)^2}\right).
> \end{aligned}$$
>
> **Step 4 — Inverse Laplace transform.**
> First bracket:
> $$\begin{aligned}
> \mathcal{L}^{-1}\!\left\{\frac{2}{s} - \frac{2}{s+1} - \frac{1}{(s+1)^2}\right\}
> &= 2 - 2e^{-t} - te^{-t} \\
> &= 2 - (2+t)e^{-t}.
> \end{aligned}$$
> Unshifted second bracket:
> $$\begin{aligned}
> g(t) &= \mathcal{L}^{-1}\!\left\{\frac{1}{s} - \frac{1}{s+1} - \frac{1}{(s+1)^2}\right\} \\
> &= 1 - e^{-t} - te^{-t} = 1 - (1+t)e^{-t}.
> \end{aligned}$$
> Shifting by $t \mapsto t - 1$:
> $$g(t-1) = 1 - \bigl(1 + (t-1)\bigr)e^{-(t-1)} = 1 - t e^{-(t-1)}.$$
> Combining both parts:
> $$y(t) = 2 - (2+t)e^{-t} - u(t-1)\bigl[1 - t e^{-(t-1)}\bigr].$$
>
> **Step 5 — Piecewise form and checks.**
> $$y(t) = \begin{cases} 2 - (2+t)e^{-t}, & 0 \le t < 1, \\ 1 - (2+t)e^{-t} + t e^{-(t-1)}, & t \ge 1. \end{cases}$$
> - $y(0) = 2 - 2 = 0$; $y'(t) = (1+t)e^{-t}$ on $[0,1)$, so $y'(0) = 1$.
> - At $t = 1$: $y(1^-) = 2 - 3e^{-1} = 1 - 3e^{-1} + 1 = y(1^+)$, and on $t > 1$, $y'(t) = (1+t)e^{-t} + (1-t)e^{-(t-1)}$, so $y'(1^-) = 2e^{-1} = y'(1^+)$. Both $y$ and $y'$ are continuous at $t = 1$.

### ALE 4 — Power Series About Ordinary Point $x = 0$

Find the first three nonzero terms of each of two linearly independent power series solutions of the differential equation $y'' + (2x+1)y' + xy = 0$ about $x = 0$.

> [!success]- Step-by-Step Solution
> **Step 1 — Classify $x = 0$ and substitute $y = \sum_{n=0}^{\infty} c_n x^n$.**
> Since $P(x) = 1$, $Q(x) = 2x+1$, and $R(x) = x$ are polynomials, $x = 0$ is an ordinary point. Substituting $y = \sum_{n=0}^{\infty} c_n x^n$, $y' = \sum_{n=1}^{\infty} n c_n x^{n-1}$, and $y'' = \sum_{n=2}^{\infty} n(n-1) c_n x^{n-2}$ into $y'' + 2xy' + y' + xy = 0$:
> $$\begin{aligned}
> &\sum_{n=2}^{\infty} n(n-1)c_n x^{n-2} + \sum_{n=1}^{\infty} 2n c_n x^n \\
> &\qquad + \sum_{n=1}^{\infty} n c_n x^{n-1} + \sum_{n=0}^{\infty} c_n x^{n+1} = 0.
> \end{aligned}$$
>
> **Step 2 — Re-index all four sums to $x^n$.**
> $$\begin{aligned}
> &\sum_{n=0}^{\infty} (n+2)(n+1)c_{n+2} x^n + \sum_{n=1}^{\infty} 2n c_n x^n \\
> &\qquad + \sum_{n=0}^{\infty} (n+1)c_{n+1} x^n + \sum_{n=1}^{\infty} c_{n-1} x^n = 0.
> \end{aligned}$$
> Pull out the $n = 0$ terms and merge $n \ge 1$:
> $$(2c_2 + c_1) + \sum_{n=1}^{\infty} \Bigl[(n+2)(n+1)c_{n+2} + (n+1)c_{n+1} + 2n c_n + c_{n-1}\Bigr] x^n = 0.$$
>
> **Step 3 — Recurrence relations.**
> - $n = 0$: $2c_2 + c_1 = 0 \implies c_2 = -\dfrac{1}{2} c_1$.
> - $n \ge 1$:
>   $$c_{n+2} = -\frac{(n+1)c_{n+1} + 2n c_n + c_{n-1}}{(n+2)(n+1)}.$$
>
> **Step 4 — First solution $y_1(x)$ ($c_0 = 1$, $c_1 = 0$).**
> - $c_2 = -\dfrac{1}{2}(0) = 0$.
> - $n = 1$: $c_3 = -\dfrac{2(0) + 2(0) + 1}{3 \cdot 2} = -\dfrac{1}{6}$.
> - $n = 2$: $c_4 = -\dfrac{3(-1/6) + 4(0) + 0}{4 \cdot 3} = \dfrac{1}{24}$.
>
> $$y_1(x) = 1 - \frac{1}{6}x^3 + \frac{1}{24}x^4 + \cdots$$
>
> **Step 5 — Second solution $y_2(x)$ ($c_0 = 0$, $c_1 = 1$).**
> - $c_2 = -\dfrac{1}{2}(1) = -\dfrac{1}{2}$.
> - $n = 1$: $c_3 = -\dfrac{2(-1/2) + 2(1) + 0}{3 \cdot 2} = -\dfrac{1}{6}$.
> - *(Check for next term, $n = 2$)*: $c_4 = -\dfrac{3(-1/6) + 4(-1/2) + 1}{12} = \dfrac{1}{8}$.
>
> $$y_2(x) = x - \frac{1}{2}x^2 - \frac{1}{6}x^3 + \cdots$$
>
> Because $W(y_1, y_2)(0) = y_1(0)y_2'(0) - y_1'(0)y_2(0) = 1 \cdot 1 - 0 \cdot 0 = 1 \neq 0$, $y_1$ and $y_2$ are linearly independent.

---

## 2. WeBWorK Homework 3 — Chapter 3: Laplace, Convolution & Dirac Delta (Problems 1–9)

> [!tip] Exam Pattern
> Problems 1–4 drill the **convolution theorem** $\mathcal{L}\{f * g\} = F(s)G(s)$ on Volterra integral equations and integro-differential IVPs.
> Problems 5–7 drill the **Dirac delta** $\mathcal{L}\{\delta(t-a)\} = e^{-as}$ and sifting property: notice that a $\delta(t-a)$ impulse causes a jump in $y$ for a 1st-order ODE (Problem 5) and a jump in $y'$ while keeping $y$ continuous for a 2nd-order ODE (Problem 6).
> Problems 8–9 drill the **second shifting theorem** $\mathcal{L}\{u(t-a)g(t-a)\} = e^{-as}G(s)$ by rewriting $f(t)$ in terms of $(t - a)$.

### Problem 1 (Volterra Integral Equation via Convolution)

Consider the following integral equation, defined for $t \ge 0$:
$$\int_0^t \sin\bigl(3(t - w)\bigr)\, y(w)\, dw = 6t^2.$$
1. Use convolution and Laplace transforms to find $Y(s) = \mathcal{L}\{y(t)\}$.
2. Obtain the solution $y(t)$.

> [!success]- Step-by-Step Solution
> **Part (1) — Transform using convolution.**
> Recognize the integral as the convolution $(\sin 3t) * y(t)$. Taking the Laplace transform of both sides:
> $$\mathcal{L}\{\sin(3t)\}\,Y(s) = \mathcal{L}\{6t^2\}.$$
> Since $\mathcal{L}\{\sin(3t)\} = \dfrac{3}{s^2 + 9}$ and $\mathcal{L}\{6t^2\} = 6 \cdot \dfrac{2!}{s^3} = \dfrac{12}{s^3}$:
> $$\frac{3}{s^2 + 9}\, Y(s) = \frac{12}{s^3}.$$
> Solve for $Y(s)$:
> $$Y(s) = \frac{12}{s^3}\cdot \frac{s^2 + 9}{3} = \frac{4(s^2 + 9)}{s^3} = \frac{4}{s} + \frac{36}{s^3}.$$
>
> **Part (2) — Invert term by term.**
> Using $\mathcal{L}^{-1}\{1/s\} = 1$ and $\mathcal{L}^{-1}\{2!/s^3\} = t^2$:
> $$y(t) = 4 + 36 \cdot \frac{t^2}{2!} = 4 + 18t^2.$$
>
> **Final Answer (WeBWorK):**
> - $Y(s) = \dfrac{4}{s} + \dfrac{36}{s^3}$
> - $y(t) = 4 + 18t^2$

### Problem 2 (Convolution Computed Two Ways)

For the functions $f(t) = e^t$ and $g(t) = e^{-4t}$, defined on $0 \le t < \infty$, compute $f * g$ in two different ways:
1. By directly evaluating the integral in the definition of $f * g$:
   $$(f * g)(t) = \int_0^t (\text{integrand})\, dw.$$
2. By computing $\mathcal{L}^{-1}\{F(s)G(s)\}$ where $F(s) = \mathcal{L}\{f(t)\}$ and $G(s) = \mathcal{L}\{g(t)\}$.

> [!success]- Step-by-Step Solution
> **Part (1) — Direct convolution integral.**
> By definition, $(f * g)(t) = \int_0^t f(t - w)\, g(w)\, dw$, so the integrand is $e^{t - w} e^{-4w}$:
> $$\begin{aligned}
> (f * g)(t) &= \int_0^t e^{t - w} e^{-4w}\, dw = e^t \int_0^t e^{-5w}\, dw \\
> &= e^t \left[-\frac{1}{5} e^{-5w}\right]_0^t = e^t \left(-\frac{1}{5}e^{-5t} + \frac{1}{5}\right) \\
> &= \frac{1}{5}e^t - \frac{1}{5}e^{-4t}.
> \end{aligned}$$
>
> **Part (2) — Convolution theorem.**
> Compute $F(s) = \dfrac{1}{s - 1}$ and $G(s) = \dfrac{1}{s + 4}$, so
> $$F(s)G(s) = \frac{1}{(s - 1)(s + 4)}.$$
> Partial fractions via cover-up:
> $$\frac{1}{(s - 1)(s + 4)} = \frac{1/5}{s - 1} - \frac{1/5}{s + 4}.$$
> Inverting term by term gives
> $$(f * g)(t) = \mathcal{L}^{-1}\!\left\{\frac{1}{(s - 1)(s + 4)}\right\} = \frac{1}{5}e^t - \frac{1}{5}e^{-4t}.$$
>
> **Final Answer (WeBWorK):**
> - Integrand: $e^{t-w} e^{-4w}$
> - Integral value: $\dfrac{1}{5}e^t - \dfrac{1}{5}e^{-4t}$
> - $F(s)G(s) = \dfrac{1}{(s - 1)(s + 4)}$
> - $\mathcal{L}^{-1}\{F(s)G(s)\} = \dfrac{1}{5}e^t - \dfrac{1}{5}e^{-4t}$

### Problem 3 (First-Order IVP with Convolution Right-Hand Side)

Consider the following initial value problem, defined for $t \ge 0$:
$$\frac{dy}{dt} = t^2 * t, \qquad y(0) = 9.$$
1. Find the Laplace transform $Y(s) = \mathcal{L}\{y(t)\}$.
2. Obtain the solution $y(t)$.

> [!success]- Step-by-Step Solution
> **Part (1) — Transform the IVP.**
> Apply the Laplace transform with $y(0) = 9$ and the convolution theorem:
> $$sY(s) - 9 = \mathcal{L}\{t^2\}\,\mathcal{L}\{t\} = \frac{2!}{s^3}\cdot\frac{1!}{s^2} = \frac{2}{s^5}.$$
> Solve for $Y(s)$:
> $$Y(s) = \frac{9}{s} + \frac{2}{s^6}.$$
>
> **Part (2) — Invert $Y(s)$.**
> Using $\mathcal{L}^{-1}\{n!/s^{n+1}\} = t^n$ with $n = 5$ ($5! = 120$):
> $$y(t) = 9 + 2 \cdot \frac{t^5}{5!} = 9 + \frac{2}{120}t^5 = 9 + \frac{1}{60}t^5.$$
>
> **Final Answer (WeBWorK):**
> - $Y(s) = \dfrac{9}{s} + \dfrac{2}{s^6}$
> - $y(t) = 9 + \dfrac{1}{60}t^5$

### Problem 4 (Integro-Differential IVP with Repeated Poles)

Consider the following initial value problem, defined for $t \ge 0$:
$$y' - 5y = \int_0^t (t - w)\, e^{5w}\, dw, \qquad y(0) = -4.$$
1. Find the Laplace transform $Y(s) = \mathcal{L}\{y(t)\}$.
2. Obtain the solution $y(t)$.

> [!success]- Step-by-Step Solution
> **Part (1) — Transform using convolution.**
> The right-hand side is $t * e^{5t}$, whose transform is $\mathcal{L}\{t\}\,\mathcal{L}\{e^{5t}\} = \dfrac{1}{s^2}\cdot\dfrac{1}{s - 5}$.
> Transforming the ODE with $y(0) = -4$:
> $$\bigl(sY(s) - (-4)\bigr) - 5Y(s) = \frac{1}{s^2(s - 5)}.$$
> Thus $(s - 5)Y(s) = -4 + \dfrac{1}{s^2(s - 5)}$, so
> $$Y(s) = \frac{-4}{s - 5} + \frac{1}{s^2(s - 5)^2}.$$
>
> **Part (2) — Partial fractions and inversion.**
> Decompose $\dfrac{1}{s^2(s - 5)^2} = \dfrac{A}{s} + \dfrac{B}{s^2} + \dfrac{C}{s - 5} + \dfrac{D}{(s - 5)^2}$:
> $$1 = As(s - 5)^2 + B(s - 5)^2 + Cs^2(s - 5) + Ds^2.$$
> - $s = 0 \implies 25B = 1 \implies B = \dfrac{1}{25}$.
> - $s = 5 \implies 25D = 1 \implies D = \dfrac{1}{25}$.
> - Coefficient of $s^3$: $A + C = 0 \implies C = -A$.
> - Coefficient of $s$: $25A - 10B = 0 \implies 25A = \dfrac{10}{25} = \dfrac{2}{5} \implies A = \dfrac{2}{125}$, hence $C = -\dfrac{2}{125}$.
>
> Combine with $\dfrac{-4}{s - 5}$ (note $-4 - \dfrac{2}{125} = -\dfrac{502}{125}$):
> $$\begin{aligned}
> Y(s) &= \frac{2}{125}\cdot\frac{1}{s} + \frac{1}{25}\cdot\frac{1}{s^2} \\
> &\quad - \frac{502}{125}\cdot\frac{1}{s - 5} + \frac{1}{25}\cdot\frac{1}{(s - 5)^2}.
> \end{aligned}$$
> Inverting term by term (with $\mathcal{L}^{-1}\{1/(s-5)^2\} = t e^{5t}$):
> $$y(t) = \frac{2}{125} + \frac{1}{25}t - \frac{502}{125}e^{5t} + \frac{1}{25}t e^{5t}.$$
> *(Quick check: $y(0) = \frac{2}{125} - \frac{502}{125} = -\frac{500}{125} = -4$.)*
>
> **Final Answer (WeBWorK):**
> - $Y(s) = \dfrac{-4}{s - 5} + \dfrac{1}{s^2(s - 5)^2}$
> - $y(t) = \dfrac{2}{125} + \dfrac{1}{25}t - \dfrac{502}{125}e^{5t} + \dfrac{1}{25}t e^{5t}$

### Problem 5 (First-Order IVP with Dirac Delta Impulse)

Consider the initial value problem:
$$y' + y = 5 + \delta(t - 2), \qquad y(0) = 0.$$
1. Find the Laplace transform $Y(s) = \mathcal{L}\{y(t)\}$.
2. Obtain the solution $y(t)$.
3. Express $y(t)$ as a piecewise-defined function on $0 \le t < 2$ and $2 \le t \le \infty$, and note what happens to the graph at $t = 2$.

> [!success]- Step-by-Step Solution
> **Part (1) — Transform the IVP.**
> Since $y(0) = 0$ and $\mathcal{L}\{\delta(t - 2)\} = e^{-2s}$:
> $$(s + 1)Y(s) = \frac{5}{s} + e^{-2s} \implies Y(s) = \frac{5}{s(s + 1)} + \frac{e^{-2s}}{s + 1}.$$
>
> **Part (2) — Invert $Y(s)$.**
> Partial fractions on the first term:
> $$\frac{5}{s(s + 1)} = \frac{5}{s} - \frac{5}{s + 1} \xrightarrow{\mathcal{L}^{-1}} 5 - 5e^{-t}.$$
> Second shifting theorem on the impulse term (with $\mathcal{L}^{-1}\{1/(s+1)\} = e^{-t}$):
> $$\mathcal{L}^{-1}\!\left\{\frac{e^{-2s}}{s + 1}\right\} = u(t - 2)\, e^{-(t - 2)}.$$
> Therefore,
> $$y(t) = 5 - 5e^{-t} + u(t - 2)\, e^{-(t - 2)}.$$
>
> **Part (3) — Piecewise form and behavior at $t = 2$.**
> $$y(t) = \begin{cases} 5 - 5e^{-t}, & 0 \le t < 2, \\ 5 - 5e^{-t} + e^{-(t - 2)}, & 2 \le t \le \infty. \end{cases}$$
> Because this is a **first-order** ODE, the unit impulse $\delta(t - 2)$ produces a **jump discontinuity of height $+1$** in $y(t)$ itself at $t = 2$: $y(2^+) - y(2^-) = e^0 = 1$.
>
> **Final Answer (WeBWorK):**
> - $Y(s) = \dfrac{5}{s(s + 1)} + \dfrac{e^{-2s}}{s + 1}$
> - $y(t) = 5 - 5e^{-t} + \operatorname{step}(t - 2)\, e^{-(t - 2)}$
> - For $0 \le t < 2$: $5 - 5e^{-t}$
> - For $2 \le t \le \infty$: $5 - 5e^{-t} + e^{-(t - 2)}$

### Problem 6 (Second-Order IVP with Dirac Delta Impulse)

Consider the initial value problem:
$$y'' - 2y' = \delta(t - 1), \qquad y(0) = 7, \quad y'(0) = 0.$$
1. Find the Laplace transform $Y(s) = \mathcal{L}\{y(t)\}$.
2. Obtain the solution $y(t)$.
3. Express $y(t)$ as a piecewise-defined function on $0 \le t < 1$ and $1 \le t \le \infty$, and note what happens to the graph at $t = 1$.

> [!success]- Step-by-Step Solution
> **Part (1) — Transform the IVP.**
> Using $y(0) = 7$, $y'(0) = 0$, and $\mathcal{L}\{\delta(t - 1)\} = e^{-s}$:
> $$\bigl(s^2 Y(s) - 7s - 0\bigr) - 2\bigl(s Y(s) - 7\bigr) = e^{-s}.$$
> Simplify:
> $$s(s - 2)Y(s) - 7(s - 2) = e^{-s} \implies Y(s) = \frac{7}{s} + \frac{e^{-s}}{s(s - 2)}.$$
>
> **Part (2) — Partial fractions and inversion.**
> Decompose $\dfrac{1}{s(s - 2)} = \dfrac{A}{s} + \dfrac{B}{s - 2}$:
> - $s = 0 \implies A = -\dfrac{1}{2}$,
> - $s = 2 \implies B = \dfrac{1}{2}$.
>
> Hence $\mathcal{L}^{-1}\!\left\{\dfrac{1}{s(s - 2)}\right\} = \dfrac{1}{2}e^{2t} - \dfrac{1}{2}$. Applying the second shifting theorem:
> $$y(t) = 7 + u(t - 1)\left(\frac{1}{2}e^{2(t - 1)} - \frac{1}{2}\right).$$
>
> **Part (3) — Piecewise form and behavior at $t = 1$.**
> For $t \ge 1$, $7 - \dfrac{1}{2} + \dfrac{1}{2}e^{2(t - 1)} = \dfrac{13}{2} + \dfrac{1}{2}e^{2(t - 1)}$, so
> $$y(t) = \begin{cases} 7, & 0 \le t < 1, \\ \dfrac{13}{2} + \dfrac{1}{2}e^{2(t - 1)}, & 1 \le t \le \infty. \end{cases}$$
> Because this is a **second-order** ODE, $y(t)$ remains **continuous** at $t = 1$ ($y(1^-) = 7 = y(1^+)$), while its slope has a **corner (jump of $+1$ in $y'$)** at $t = 1$ ($y'(1^-) = 0$, $y'(1^+) = 1$).
>
> **Final Answer (WeBWorK):**
> - $Y(s) = \dfrac{7}{s} + \dfrac{e^{-s}}{s(s - 2)}$
> - $y(t) = 7 + \operatorname{step}(t - 1)\!\left(\dfrac{1}{2}e^{2(t - 1)} - \dfrac{1}{2}\right)$
> - For $0 \le t < 1$: $7$
> - For $1 \le t \le \infty$: $\dfrac{13}{2} + \dfrac{1}{2}e^{2(t - 1)}$

### Problem 7 (Sifting Property of the Dirac Delta)

Evaluate the following integrals:
1. $\displaystyle\int_{-1}^{6} (3 + e^{-3t})\,\delta(t - 2)\, dt$
2. $\displaystyle\int_{-1}^{6} (3 + e^{-3t})\,\delta(t - 7)\, dt$
3. $\displaystyle\int_{-1}^{6} (3 + e^{-3t})\,\delta(t)\, dt$

> [!success]- Step-by-Step Solution
> Recall the sifting property: for continuous $f(t)$,
> $$\int_a^b f(t)\,\delta(t - c)\, dt = \begin{cases} f(c), & a < c < b, \\ 0, & c \notin [a, b]. \end{cases}$$
> Here $f(t) = 3 + e^{-3t}$ and the interval is $[-1, 6]$:
> 1. $c = 2 \in (-1, 6)$: value is $f(2) = 3 + e^{-3(2)} = 3 + e^{-6}$.
> 2. $c = 7 \notin [-1, 6]$: the impulse lies outside the integration interval, so the integral is $0$.
> 3. $c = 0 \in (-1, 6)$: value is $f(0) = 3 + e^{0} = 3 + 1 = 4$.
>
> **Final Answer (WeBWorK):**
> 1. $3 + e^{-6}$
> 2. $0$
> 3. $4$

### Problem 8 (Laplace Transform of a Shifted Piecewise Polynomial)

Find the Laplace transform $F(s)$ of
$$f(t) = \begin{cases} 0, & t < 2, \\ t^2 - 4t + 11, & t \ge 2. \end{cases}$$

> [!success]- Step-by-Step Solution
> Write $f(t) = u(t - 2)\,(t^2 - 4t + 11)$ and express the polynomial in powers of $(t - 2)$ by completing the square:
> $$t^2 - 4t + 11 = (t - 2)^2 - 4 + 11 = (t - 2)^2 + 7.$$
> Thus $f(t) = u(t - 2)\, g(t - 2)$ with $g(t) = t^2 + 7$.
> By the second shifting theorem, $\mathcal{L}\{u(t - 2)\, g(t - 2)\} = e^{-2s} \mathcal{L}\{g(t)\}$:
> $$\begin{aligned}
> F(s) &= e^{-2s}\,\mathcal{L}\{t^2 + 7\} \\
> &= e^{-2s}\left(\frac{2!}{s^3} + \frac{7}{s}\right) = e^{-2s}\left(\frac{2}{s^3} + \frac{7}{s}\right).
> \end{aligned}$$
>
> **Final Answer (WeBWorK):**
> - $F(s) = e^{-2s}\!\left(\dfrac{2}{s^3} + \dfrac{7}{s}\right)$

### Problem 9 (Laplace Transform of a Shifted Exponential)

Find the Laplace transform $F(s) = \mathcal{L}\{f(t)\}$ of the function $f(t) = e^{4t - 12}\, h(t - 3)$, defined on $t \ge 0$ (where $h(t - 3) = u(t - 3)$ is the Heaviside unit step function).

> [!success]- Step-by-Step Solution
> Factor the exponent around $t - 3$:
> $$4t - 12 = 4(t - 3) \implies f(t) = e^{4(t - 3)}\, h(t - 3).$$
> Identify $g(t) = e^{4t}$ so $f(t) = g(t - 3)\, h(t - 3)$. By the second shifting theorem:
> $$F(s) = e^{-3s}\,\mathcal{L}\{e^{4t}\} = \frac{e^{-3s}}{s - 4}.$$
>
> **Final Answer (WeBWorK):**
> - $F(s) = \dfrac{e^{-3s}}{s - 4}$

---

## 3. WeBWorK Homework 3 — Chapter 4: Power Series Solutions (Problems 10–12)

> [!tip] Exam Pattern
> Always align every sum to $x^n$ before combining coefficients.
> - **2-step recurrences** (Problem 10: $y'' + 2xy' + 2y = 0$) split cleanly into even and odd powers and often collapse to a recognizable elementary function ($e^{-x^2}$).
> - **General 3-term recurrences** (Problem 11, ALE 4) link $c_{n+2}$ to both $c_{n+1}$ and $c_n$ (or $c_{n-1}$); watch cancellations like $(n+1)$ in the numerator and denominator!
> - **Airy-type equations** (Problem 12: $y'' + 3xy = 0$) have a **3-step** recurrence ($c_{n+2}$ in terms of $c_{n-1}$), forcing $c_2 = c_5 = c_8 = \cdots = 0$.

### Problem 10 (Closed-Form Power Series IVP)

Use power series to solve the initial-value problem
$$y'' + 2xy' + 2y = 0, \qquad y(0) = 1, \quad y'(0) = 0,$$
writing the answer in the form
$$y = \sum_{n=0}^{\infty} a_n x^{2n} + \sum_{n=0}^{\infty} b_n x^{2n+1}.$$

> [!success]- Step-by-Step Solution
> **Step 1 — Substitute $y = \sum_{k=0}^{\infty} c_k x^k$.**
> $$\sum_{k=2}^{\infty} k(k - 1)c_k x^{k - 2} + 2\sum_{k=1}^{\infty} k c_k x^k + 2\sum_{k=0}^{\infty} c_k x^k = 0.$$
> Re-index the first sum ($n = k - 2$) and note that $2k c_k x^k = 0$ at $k = 0$, so all sums start at $n = 0$:
> $$\sum_{n=0}^{\infty} \Bigl[(n + 2)(n + 1)c_{n + 2} + (2n + 2)c_n\Bigr] x^n = 0.$$
>
> **Step 2 — Simplify the recurrence.**
> Factor $2n + 2 = 2(n + 1)$ and cancel $(n + 1) > 0$:
> $$(n + 2)(n + 1)c_{n + 2} = -2(n + 1)c_n \implies c_{n + 2} = -\frac{2}{n + 2}\, c_n \qquad (n \ge 0).$$
>
> **Step 3 — Apply initial conditions.**
> - From $y'(0) = c_1 = 0$, the recurrence immediately gives all odd coefficients $c_{2n + 1} = 0$, so $b_n = 0$.
> - From $y(0) = c_0 = 1$, compute the even coefficients $c_{2n}$ using $c_{2k} = -\dfrac{2}{2k} c_{2k - 2} = -\dfrac{1}{k} c_{2k - 2}$:
>   $$c_0 = 1, \quad c_2 = -1, \quad c_4 = \frac{1}{2!}, \quad c_6 = -\frac{1}{3!},$$
>   so in general $c_{2n} = \dfrac{(-1)^n}{n!}$.
>
> *(Sanity check: $\sum_{n=0}^{\infty} \frac{(-1)^n}{n!} x^{2n} = e^{-x^2}$, and indeed $(e^{-x^2})'' + 2x(e^{-x^2})' + 2e^{-x^2} = (4x^2 - 2 - 4x^2 + 2)e^{-x^2} = 0$.)*
>
> **Final Answer (WeBWorK):**
> - Coefficient of $x^{2n}$: $\dfrac{(-1)^n}{n!}$
> - Coefficient of $x^{2n+1}$: $0$

### Problem 11 (Three-Term Recurrence Relation)

If $y = \sum_{n=0}^{\infty} c_n x^n$ is a solution of the differential equation
$$y'' + (2x - 3)y' - 2y = 0,$$
find the coefficients in the recurrence relation
$$c_{n+2} = (\text{coeff}_1)\, c_{n+1} + (\text{coeff}_2)\, c_n.$$

> [!success]- Step-by-Step Solution
> **Step 1 — Expand and substitute $y = \sum_{n=0}^{\infty} c_n x^n$.**
> Rewrite the ODE as $y'' + 2xy' - 3y' - 2y = 0$:
> $$\begin{aligned}
> &\sum_{n=2}^{\infty} n(n - 1)c_n x^{n - 2} + 2\sum_{n=1}^{\infty} n c_n x^n \\
> &\qquad - 3\sum_{n=1}^{\infty} n c_n x^{n - 1} - 2\sum_{n=0}^{\infty} c_n x^n = 0.
> \end{aligned}$$
>
> **Step 2 — Shift indices to $x^n$.**
> - First sum ($k = n - 2 \to n$): $\sum_{n=0}^{\infty} (n + 2)(n + 1)c_{n + 2} x^n$.
> - Second sum (include $n = 0$ since $2\cdot 0\cdot c_0 = 0$): $\sum_{n=0}^{\infty} 2n c_n x^n$.
> - Third sum ($k = n - 1 \to n$): $-\sum_{n=0}^{\infty} 3(n + 1)c_{n + 1} x^n$.
> - Fourth sum: $-\sum_{n=0}^{\infty} 2c_n x^n$.
>
> Combine into a single sum starting at $n = 0$:
> $$\sum_{n=0}^{\infty} \Bigl[(n + 2)(n + 1)c_{n + 2} - 3(n + 1)c_{n + 1} + (2n - 2)c_n\Bigr] x^n = 0.$$
>
> **Step 3 — Solve for $c_{n+2}$.**
> $$(n + 2)(n + 1)c_{n + 2} = 3(n + 1)c_{n + 1} + (2 - 2n)c_n.$$
> Divide by $(n + 2)(n + 1)$ and cancel $(n + 1)$ in the first term:
> $$c_{n + 2} = \frac{3}{n + 2}\, c_{n + 1} + \frac{2 - 2n}{(n + 2)(n + 1)}\, c_n.$$
>
> **Final Answer (WeBWorK):**
> - Coefficient of $c_{n+1}$: $\dfrac{3}{n + 2}$
> - Coefficient of $c_n$: $\dfrac{2 - 2n}{(n + 2)(n + 1)}$

### Problem 12 (Airy-Type Equation $y'' + 3xy = 0$)

Find two linearly independent solutions of $y'' + 3xy = 0$ of the form
$$y_1 = 1 + a_3 x^3 + a_6 x^6 + \cdots, \qquad y_2 = x + b_4 x^4 + b_7 x^7 + \cdots$$
Enter the first few coefficients $a_3, a_6, b_4, b_7$.

> [!success]- Step-by-Step Solution
> **Step 1 — Substitute $y = \sum_{n=0}^{\infty} c_n x^n$ and align powers.**
> $$\sum_{n=2}^{\infty} n(n - 1)c_n x^{n - 2} + 3\sum_{n=0}^{\infty} c_n x^{n + 1} = 0.$$
> Re-index both sums to $x^n$:
> $$\sum_{n=0}^{\infty} (n + 2)(n + 1)c_{n + 2} x^n + \sum_{n=1}^{\infty} 3c_{n - 1} x^n = 0.$$
> Separate $n = 0$ from $n \ge 1$:
> $$2c_2 + \sum_{n=1}^{\infty} \Bigl[(n + 2)(n + 1)c_{n + 2} + 3c_{n - 1}\Bigr] x^n = 0.$$
>
> **Step 2 — Recurrence relation.**
> - $n = 0$: $2c_2 = 0 \implies c_2 = 0$.
> - $n \ge 1$:
>   $$c_{n + 2} = -\frac{3}{(n + 2)(n + 1)}\, c_{n - 1}.$$
> Notice the index jump of $3$ (so $c_2 = c_5 = c_8 = \cdots = 0$).
>
> **Step 3 — Compute $y_1$ ($c_0 = 1$, $c_1 = 0$).**
> - $n = 1$: $a_3 = c_3 = -\dfrac{3}{3 \cdot 2}\, c_0 = -\dfrac{3}{6}(1) = -\dfrac{1}{2}$.
> - $n = 4$: $a_6 = c_6 = -\dfrac{3}{6 \cdot 5}\, c_3 = -\dfrac{3}{30}\left(-\dfrac{1}{2}\right) = \dfrac{1}{20}$.
>
> **Step 4 — Compute $y_2$ ($c_0 = 0$, $c_1 = 1$).**
> - $n = 2$: $b_4 = c_4 = -\dfrac{3}{4 \cdot 3}\, c_1 = -\dfrac{3}{12}(1) = -\dfrac{1}{4}$.
> - $n = 5$: $b_7 = c_7 = -\dfrac{3}{7 \cdot 6}\, c_4 = -\dfrac{3}{42}\left(-\dfrac{1}{4}\right) = \dfrac{1}{56}$.
>
> **Final Answer (WeBWorK):**
> - $a_3 = -\dfrac{1}{2}$
> - $a_6 = \dfrac{1}{20}$
> - $b_4 = -\dfrac{1}{4}$
> - $b_7 = \dfrac{1}{56}$
