---
course: MATH 501 Advanced Engineering Mathematics
lecture: 4
title: Series solutions of ODEs
tags: [math501, lecture]
slides: lectures/lecture_04/Math501 Chapter 4.pdf
full_notes: lecture_notes/lecture_04/MATH501_Lecture_04_Series_Solutions.pdf
---
# MATH 501 · Lecture 4 · Series solutions of ODEs

> [!summary] In short
> - Variable-coefficient linear ODEs rarely have elementary closed forms, so we expand $y$ as a series.
> - **Ordinary point:** plug $y=\sum a_nx^n$ in, shift every sum to $x^n$, and set coefficients to zero to get a recurrence relation.
> - **Singular point** ($P(x_0)=0$): **regular** if $(x-x_0)Q/P$ and $(x-x_0)^2R/P$ are analytic at $x_0$; otherwise **irregular**.
> - **Regular singular point:** Frobenius series $y=\sum a_nx^{n+r}$; lowest power yields the **indicial equation** $r(r-1)+c_0r+d_0=0$.
> - The root difference $r_1-r_2$ decides the second solution (plain Frobenius series vs. $\ln x$ term).

The slide numbers below are the pages of the Chapter 4 PDF (page 1 is printed page 65).

## 1. Power series, analytic functions, Maclaurin series (slide 1)

### Slide 1 · Power series, analyticity, and first Maclaurin series
![[math501_lecture_04_math501_chapter_4_p001.jpg]]
- **Why power series solve variable-coefficient ODEs:** Most variable-coefficient equations (like Airy's $y''-xy=0$ or Bessel's equation) have no elementary closed-form solution, yet their solutions are **analytic**—equal to a convergent Taylor series $\sum a_n(x-x_0)^n$ near $x_0$ that can be differentiated term by term.
- **Radius of convergence (beyond slides):** The ratio test computes $R = \lim_{n\to\infty}\lvert a_n/a_{n+1}\rvert$ whenever the limit exists; the series converges absolutely for $\lvert x-x_0\rvert < R$, diverges for $\lvert x-x_0\rvert > R$, and endpoints $x = x_0 \pm R$ must be tested separately.
- **Identity principle:** Inside its open interval of convergence, $\sum a_n(x-x_0)^n \equiv 0$ iff **every** coefficient $a_n = 0$—the exact engine that turns an ODE into coefficient recurrences.

> [!warning] Watch out
> Analytic is much stronger than continuous: $\lvert x\rvert$ is continuous at $0$ yet has no power series about $0$.

> [!question]- Check (slide 1): (a) Find the first four terms of $e^{2x}$ about $x_0=1$ via $a_n=f^{(n)}(1)/n!$. (b) Find $R$ for $\sum_{n\ge 1}\dfrac{n}{3^n}x^n$ and test $x=3$.
> - (a) Differentiate $f(x) = e^{2x}$ repeatedly: $f^{(n)}(x) = 2^n e^{2x}$, so $f^{(n)}(1) = 2^n e^2$.
>   1. Compute $a_n = \dfrac{2^n e^2}{n!}$ for $n=0,1,2,3$:
>      $$a_0 = e^2, \quad a_1 = 2e^2, \quad a_2 = \frac{4e^2}{2!} = 2e^2, \quad a_3 = \frac{8e^2}{3!} = \frac{4e^2}{3}.$$
>   2. Assemble the Taylor expansion about $x_0 = 1$:
>      $$e^{2x} = e^2 + 2e^2(x-1) + 2e^2(x-1)^2 + \frac{4e^2}{3}(x-1)^3 + \cdots$$
> - (b) Apply the ratio test to $u_n = \dfrac{n}{3^n}x^n$:
>   1. $L = \lim_{n\to\infty}\left\lvert\dfrac{u_{n+1}}{u_n}\right\rvert = \lim_{n\to\infty}\dfrac{n+1}{n}\cdot\dfrac{\lvert x\rvert}{3} = \dfrac{\lvert x\rvert}{3}$.
>   2. Convergence requires $L < 1 \iff \lvert x\rvert < 3$, so **$R = 3$**.
>   3. At the endpoint $x = 3$, the general term is $\dfrac{n}{3^n}\cdot 3^n = n \not\to 0$, so the series **diverges** by the $n$-th term test.

## 2. Ordinary points and the power series method (slides 2–3)

### Slide 2 · Remaining Maclaurin series and ordinary points
![[math501_lecture_04_math501_chapter_4_p002.jpg]]
- **Ordinary point criterion:** Rewrite a second-order linear ODE in normalized form $y'' + p(x)y' + q(x)y = f(x)$. Then $x_0$ is an **ordinary point** iff $p, q, f$ are all analytic at $x_0$, guaranteeing a power-series general solution $\sum a_n(x-x_0)^n$ with $a_0, a_1$ free.
- **Guaranteed convergence radius (beyond slides):** About an ordinary point $x_0$, the series solution converges at least for $\lvert x-x_0\rvert < \rho$, where $\rho$ is the distance in the complex plane $\mathbb{C}$ from $x_0$ to the nearest singularity of $p, q, f$ (distance from real $x_0$ to $a+bi$ is $\sqrt{(x_0-a)^2+b^2}$). That is why $f(x)=\dfrac{1}{1-x}$ (pole at $x=1$) restricts slide 2's example to $-1<x<1$.
- **Memorize the core Maclaurin expansions below** so you can expand any non-homogeneous RHS $f(x)$ immediately before matching powers of $x$.

| Function | Maclaurin series ($x_0=0$) | Valid for |
|---|---|---|
| $\dfrac{1}{1-x}$ | $\sum_{n\ge 0}x^n$ | $\lvert x\rvert<1$ |
| $e^x$ | $\sum_{n\ge 0}\dfrac{x^n}{n!}$ | all $x$ |
| $\sin x$, $\cos x$ | $\sum_{n\ge 0}\dfrac{(-1)^nx^{2n+1}}{(2n+1)!}$, $\ \sum_{n\ge 0}\dfrac{(-1)^nx^{2n}}{(2n)!}$ | all $x$ |
| $\arctan x$ | $\sum_{n\ge 0}\dfrac{(-1)^nx^{2n+1}}{2n+1}$ | $\lvert x\rvert\le 1$ |
| $\ln(1+x)$ | $\sum_{n\ge 1}\dfrac{(-1)^{n-1}x^n}{n}$ | $-1<x\le 1$ |

> [!warning] Watch out
> When shifting an index, update **both** the exponent and the starting index: $\sum_{n\ge 1}na_nx^{n-1}=\sum_{n\ge 0}(n+1)a_{n+1}x^n$.

> [!question]- Check (slide 2): Is $x_0=0$ ordinary for $(x^2+4)y''+xy'+y=0$? Give the guaranteed convergence radius about $x_0=0$ and $x_0=1$.
> 1. Divide by $x^2+4$ to put the ODE in normalized form:
>    $$y'' + \frac{x}{x^2+4}y' + \frac{1}{x^2+4}y = 0, \qquad p(x) = \frac{x}{x^2+4},\quad q(x) = \frac{1}{x^2+4}.$$
> 2. The denominator vanishes at $x^2 + 4 = 0 \implies x = \pm 2i$. Neither singularity is $0$, so $p$ and $q$ are analytic at $0$: **$x_0 = 0$ is an ordinary point**.
> 3. Guaranteed radius about $x_0 = 0$: distance to $\pm 2i$ is $\rho = \lvert 0 - (\pm 2i)\rvert = 2$ ($\lvert x\rvert < 2$).
> 4. Guaranteed radius about $x_0 = 1$: distance to $\pm 2i$ is $\rho = \sqrt{(1-0)^2 + (0\mp 2)^2} = \sqrt{1 + 4} = \sqrt{5}$ ($\lvert x-1\rvert < \sqrt{5}$).

### Slide 3 · First-order recurrence and index-shifting mechanics
![[math501_lecture_04_math501_chapter_4_p003.jpg]]
- **The 6-step power-series drill:** (1) Expand $y, y', y''$ and the RHS; (2) substitute into the ODE and distribute any $x$-factors inside each sum; (3) shift every sum so the generic power is $x^n$; (4) peel off the lowest terms so every remaining sum starts at the same index; (5) set every coefficient of $x^n$ to $0$ to obtain early conditions plus the recurrence; (6) compute terms sequentially.
- **Lower-limit sanity check (bottom of slide 3):** In $-xy'' = -\sum_{n\ge 2}n(n-1)a_nx^{n-1}$, setting $k=n-1$ gives $-\sum_{k\ge 1}(k+1)ka_{k+1}x^k$—the sum starts at $k=1$ (not $0$) because the lowest power present is $x^1$.
- The §4.2 first-order power-series exercise on slide 3 is solved step by step below.

> [!question]- Exercise (slide 3): Use the power series method to find the general solution of $y' - xy = 1 - x$ as a power series about $0$.
> 1. Let $y = \sum_{n=0}^{\infty} a_n x^n$, so $y' = \sum_{n=1}^{\infty} n a_n x^{n-1}$. Substitute into $y' - xy = 1 - x$:
>    $$\sum_{n=1}^{\infty} n a_n x^{n-1} - \sum_{n=0}^{\infty} a_n x^{n+1} = 1 - x.$$
> 2. Shift both sums to $x^n$ (set $k=n-1$ in the first, $k=n+1$ in the second, then rename $k\to n$):
>    $$\sum_{n=0}^{\infty} (n+1)a_{n+1} x^n - \sum_{n=1}^{\infty} a_{n-1} x^n = 1 - x.$$
> 3. Peel off $n=0$ and $n=1$ to match the polynomial RHS $1 - x$:
>    - $x^0$ ($n=0$): $a_1 = 1$.
>    - $x^1$ ($n=1$): $2a_2 - a_0 = -1 \implies a_2 = \dfrac{a_0 - 1}{2}$.
>    - $x^n$ ($n \ge 2$): $(n+1)a_{n+1} - a_{n-1} = 0 \implies a_{n+1} = \dfrac{a_{n-1}}{n+1}$.
> 4. Generate coefficients sequentially ($a_0$ remains arbitrary):
>    - $a_1 = 1$,
>    - $a_2 = \dfrac{a_0 - 1}{2}$,
>    - $a_3 = \dfrac{a_1}{3} = \dfrac{1}{3}$,
>    - $a_4 = \dfrac{a_2}{4} = \dfrac{a_0 - 1}{8}$,
>    - $a_5 = \dfrac{a_3}{5} = \dfrac{1}{15}$,
>    - $a_6 = \dfrac{a_4}{6} = \dfrac{a_0 - 1}{48}$.
> 5. Assemble the general series solution:
>    $$y(x) = a_0 + x + \frac{a_0 - 1}{2}x^2 + \frac{1}{3}x^3 + \frac{a_0 - 1}{8}x^4 + \frac{1}{15}x^5 + \frac{a_0 - 1}{48}x^6 + \cdots$$

> [!question]- Check (slide 3): Solve $y'-2xy=0$ about $0$ up to $a_6$ and recognise the function.
> 1. Substitute $y=\sum_{n=0}^{\infty} a_n x^n$ and $y'=\sum_{n=1}^{\infty} n a_n x^{n-1}$ into $y' - 2xy = 0$:
>    $$\sum_{n=1}^{\infty} n a_n x^{n-1} - \sum_{n=0}^{\infty} 2a_n x^{n+1} = 0.$$
> 2. Shift both sums to $x^n$:
>    $$\sum_{n=0}^{\infty} (n+1)a_{n+1} x^n - \sum_{n=1}^{\infty} 2a_{n-1} x^n = 0 \implies a_1 + \sum_{n=1}^{\infty} \big[(n+1)a_{n+1} - 2a_{n-1}\big]x^n = 0.$$
> 3. Read off $a_1 = 0$ and the recurrence $a_{n+1} = \dfrac{2a_{n-1}}{n+1}$ ($n \ge 1$):
>    - Odd terms: $a_1 = 0 \implies a_3 = a_5 = 0$.
>    - Even terms: $a_2 = \dfrac{2a_0}{2} = a_0$, $a_4 = \dfrac{2a_2}{4} = \dfrac{a_0}{2}$, $a_6 = \dfrac{2a_4}{6} = \dfrac{a_0}{6}$.
> 4. Assemble and recognise the Maclaurin series of $e^{x^2}$:
>    $$y(x) = a_0\left(1 + x^2 + \frac{x^4}{2!} + \frac{x^6}{3!} + \cdots\right) = a_0 e^{x^2}.$$

## 3. Second order examples and an IVP (slides 4–6)

### Slide 4 · Second-order non-homogeneous series solution
![[math501_lecture_04_math501_chapter_4_p004.jpg]]
- **Two free parameters ($a_0, a_1$):** Because a second-order ODE requires two arbitrary constants, the recurrence leaves both $a_0$ and $a_1$ undetermined and expresses $a_2, a_3, a_4, \dots$ as linear combinations of $a_0$, $a_1$, and the forcing coefficients.
- **Handling a non-homogeneous RHS:** Before matching coefficients of $x^n$, expand the RHS into its Maclaurin series (for example, $e^x = \sum_{n=0}^\infty \frac{x^n}{n!}$ on slide 4) and move it to the LHS so every $x^n$ collects into a single bracket set equal to $0$.
- **Reading off $y = a_0 y_1 + a_1 y_2 + y_p$:** Grouping the final series by $a_0$, $a_1$, and constant-only terms automatically splits the solution into two homogeneous basis series plus a particular series $y_p$!

> [!question]- Check (slide 4): Find the series solution of $y''+y=e^x$ about $0$ up to $x^5$, and identify the $a_0$ and $a_1$ series.
> 1. Substitute $y = \sum_{n=0}^{\infty} a_n x^n$, $y'' = \sum_{n=0}^{\infty} (n+2)(n+1)a_{n+2}x^n$, and $e^x = \sum_{n=0}^{\infty} \dfrac{x^n}{n!}$:
>    $$\sum_{n=0}^{\infty} \left[(n+2)(n+1)a_{n+2} + a_n - \frac{1}{n!}\right]x^n = 0.$$
> 2. Solve for the recurrence ($n \ge 0$): $a_{n+2} = \dfrac{\frac{1}{n!} - a_n}{(n+2)(n+1)}$.
> 3. Compute $a_2$ through $a_5$ ($a_0, a_1$ stay free):
>    - $n=0$: $a_2 = \dfrac{1 - a_0}{2} = \dfrac{1}{2} - \dfrac{a_0}{2}$;
>    - $n=1$: $a_3 = \dfrac{1 - a_1}{6} = \dfrac{1}{6} - \dfrac{a_1}{6}$;
>    - $n=2$: $a_4 = \dfrac{\frac{1}{2} - (\frac{1}{2} - \frac{a_0}{2})}{12} = \dfrac{a_0}{24}$;
>    - $n=3$: $a_5 = \dfrac{\frac{1}{6} - (\frac{1}{6} - \frac{a_1}{6})}{20} = \dfrac{a_1}{120}$.
> 4. Group by $a_0$, $a_1$, and forcing terms:
>    $$y(x) = a_0\left(1 - \frac{x^2}{2} + \frac{x^4}{24} - \cdots\right) + a_1\left(x - \frac{x^3}{6} + \frac{x^5}{120} - \cdots\right) + \left(\frac{x^2}{2} + \frac{x^3}{6} + \cdots\right) = a_0\cos x + a_1\sin x + y_p.$$

### Slide 5 · Two linearly independent solutions ($y''-xy=0$)
![[math501_lecture_04_math501_chapter_4_p005.jpg]]
- **Extracting a clean basis $\{y_1, y_2\}$:** Once you express $y(x)$ in terms of $a_0$ and $a_1$, set $(a_0, a_1) = (1, 0)$ to isolate $y_1$ and $(a_0, a_1) = (0, 1)$ to isolate $y_2$. Their Wronskian at $x=0$ is $W(0) = \det\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = 1 \neq 0$, automatically guaranteeing linear independence!
- **Predicting the recurrence step size:** The index jump equals the difference in $x$-power shifts between the terms of the ODE—in Airy's equation $y'' - xy = 0$, $y''$ lowers powers by $2$ while $xy$ raises them by $1$, creating a step of $3$ (splitting indices cleanly into $3k$, $3k+1$, and $3k+2$, with the $a_2=0$ chain vanishing identically).

> [!question]- Check (slide 5): Find the first three nonzero terms of two independent solutions of $y''+x^2y=0$ about $0$.
> 1. Substitute $y = \sum_{n=0}^{\infty} a_n x^n$ and shift both sums to $x^n$:
>    $$\sum_{n=0}^{\infty} (n+2)(n+1)a_{n+2}x^n + \sum_{n=2}^{\infty} a_{n-2}x^n = 0.$$
> 2. Peel off $n=0$ and $n=1$ so the remaining sums align at $n=2$:
>    $$2a_2 + 6a_3 x + \sum_{n=2}^{\infty} \big[(n+2)(n+1)a_{n+2} + a_{n-2}\big]x^n = 0.$$
> 3. Read off $a_2 = 0$, $a_3 = 0$, and the step-4 recurrence $a_{n+2} = -\dfrac{a_{n-2}}{(n+2)(n+1)}$ ($n \ge 2$):
>    - Chain from $a_0$ ($y_1$ with $a_0=1, a_1=0$): $a_4 = -\dfrac{1}{4\cdot 3} = -\dfrac{1}{12}$, $a_8 = -\dfrac{-1/12}{8\cdot 7} = \dfrac{1}{672}$;
>    - Chain from $a_1$ ($y_2$ with $a_0=0, a_1=1$): $a_5 = -\dfrac{1}{5\cdot 4} = -\dfrac{1}{20}$, $a_9 = -\dfrac{-1/20}{9\cdot 8} = \dfrac{1}{1440}$.
> 4. **Basis solutions:**
>    $$y_1(x) = 1 - \frac{x^4}{12} + \frac{x^8}{672} - \cdots, \qquad y_2(x) = x - \frac{x^5}{20} + \frac{x^9}{1440} - \cdots$$

### Slide 6 · Second-order IVP via power series
![[math501_lecture_04_math501_chapter_4_p006.jpg]]
- **Initial conditions plug directly into $a_0$ and $a_1$:** Because $y(0)=a_0$ and $y'(0)=a_1$ for any Maclaurin series, solving an IVP at $x_0=0$ requires **zero** extra linear algebra at the end—plug $a_0 = y(0)$ and $a_1 = y'(0)$ into the recurrence immediately to get concrete numbers.
- **Zero-padding lower indices:** Notice how sums containing $n(n-1)x^n$ (which naturally start at $n=2$) or $n x^n$ (starting at $n=1$) can be lowered to $n=0$ because the added $n=0$ and $n=1$ terms evaluate to $0$. Aligning all sums to start at $n=0$ gives a single unified recurrence without peeling off special cases.

> [!question]- Check (slide 6): Solve $(1+x^2)y''+2xy'-2y=0$, $y(0)=2$, $y'(0)=3$ about $0$ (first five nonzero terms) and recognise $y$.
> 1. Substitute $y=\sum_{n=0}^{\infty} a_n x^n$ into $y'' + x^2 y'' + 2xy' - 2y = 0$ and shift the first sum to $x^n$ (lowering $x^2 y''$ and $2xy'$ to $n=0$ since added terms are $0$):
>    $$\sum_{n=0}^{\infty} \big[(n+2)(n+1)a_{n+2} + n(n-1)a_n + 2na_n - 2a_n\big]x^n = 0.$$
> 2. Simplify the $a_n$ bracket: $n(n-1) + 2n - 2 = n^2 + n - 2 = (n+2)(n-1)$. Cancel $(n+2) \neq 0$:
>    $$(n+1)a_{n+2} + (n-1)a_n = 0 \implies a_{n+2} = -\frac{n-1}{n+1}a_n \quad (n \ge 0).$$
> 3. Insert $a_0 = y(0) = 2$ and $a_1 = y'(0) = 3$:
>    - Odd terms: $a_3 = -\dfrac{1-1}{2}a_1 = 0 \implies a_3 = a_5 = a_7 = \cdots = 0$.
>    - Even terms: $a_2 = -\dfrac{-1}{1}(2) = 2$, $a_4 = -\dfrac{1}{3}(2) = -\dfrac{2}{3}$, $a_6 = -\dfrac{3}{5}\!\left(-\dfrac{2}{3}\right) = \dfrac{2}{5}$.
> 4. Assemble the first five nonzero terms and recognise $2x\arctan x$:
>    $$y(x) = 2 + 3x + 2x^2 - \frac{2}{3}x^4 + \frac{2}{5}x^6 - \cdots = 2 + 3x + 2x\arctan x \quad (\lvert x\rvert < 1).$$

## 4. Singular points, Frobenius' theorem, indicial equation (slides 7–9)

### Slide 7 · Regular vs. irregular singular points and Frobenius' theorem
![[math501_lecture_04_math501_chapter_4_p007.jpg]]
- **Top of slide 7:** Presents the §4.2 IVP power-series exercise (solved in full right below) before transitioning to singular points.
- **Quick cancellation test for rational coefficients:** A point $x_0$ with $P(x_0)=0$ is a **regular singular point** iff $(x-x_0)Q(x)/P(x)$ and $(x-x_0)^2 R(x)/P(x)$ are analytic at $x_0$. Equivalently, after canceling common factors, $(x-x_0)$ may appear to **at most power 1** in the denominator of $Q/P$ and **at most power 2** in the denominator of $R/P$.
- **Why Frobenius' ansatz $x^{n+r}$ is necessary:** At a regular singular point (like $x_0=0$ in Euler's $2x^2y''+3xy'-y=0$), solutions like $x^{1/2}$ (non-differentiable at $0$) or $x^{-1}$ (pole at $0$) cannot be represented by $\sum a_nx^n$, so we factor out a leading exponent $x^r$ first.

> [!warning] Watch out
> Frobenius' theorem guarantees **at least one** Frobenius series $y=\sum_{n\ge 0}a_n(x-x_0)^{n+r}$ ($a_0\neq 0$), not necessarily two. Non-integer $r$ and $\ln x$ require $x>x_0$.

> [!question]- Exercise (slide 7): Find the first six nonzero terms of the power series solution about $0$ of the IVP $y'' - xy' - y = 0$, $y(0) = 1$, $y'(0) = 0$.
> 1. Substitute $y = \sum_{n=0}^{\infty} a_n x^n$, $y' = \sum_{n=1}^{\infty} n a_n x^{n-1}$, and $y'' = \sum_{n=2}^{\infty} n(n-1)a_n x^{n-2}$:
>    $$\sum_{n=2}^{\infty} n(n-1)a_n x^{n-2} - \sum_{n=1}^{\infty} n a_n x^n - \sum_{n=0}^{\infty} a_n x^n = 0.$$
> 2. Shift the first sum via $k=n-2$ (and extend the middle sum to $n=0$ since $0\cdot a_0=0$):
>    $$\sum_{n=0}^{\infty} \big[(n+2)(n+1)a_{n+2} - (n+1)a_n\big]x^n = 0.$$
> 3. Divide by $(n+1) \neq 0$ to obtain the recurrence:
>    $$a_{n+2} = \frac{a_n}{n+2} \quad (n = 0, 1, 2, \dots).$$
> 4. Apply initial conditions $a_0 = y(0) = 1$ and $a_1 = y'(0) = 0$:
>    - All odd coefficients vanish: $a_1 = a_3 = a_5 = \cdots = 0$.
>    - Compute the first six nonzero (even) coefficients:
>      $$a_0 = 1, \quad a_2 = \frac{1}{2}, \quad a_4 = \frac{1/2}{4} = \frac{1}{8}, \quad a_6 = \frac{1/8}{6} = \frac{1}{48}, \quad a_8 = \frac{1/48}{8} = \frac{1}{384}, \quad a_{10} = \frac{1/384}{10} = \frac{1}{3840}.$$
> 5. Write the first six nonzero terms (recognisable as $e^{x^2/2}$):
>    $$y(x) = 1 + \frac{1}{2}x^2 + \frac{1}{8}x^4 + \frac{1}{48}x^6 + \frac{1}{384}x^8 + \frac{1}{3840}x^{10} + \cdots$$

> [!question]- Check (slide 7): Classify the singular points of $(x^2-9)^2y''+(x+3)y'+2y=0$.
> 1. Find the zeros of the leading coefficient $P(x) = (x^2-9)^2 = (x-3)^2(x+3)^2$: singular points are $x = 3$ and $x = -3$.
> 2. Test $x_0 = 3$:
>    $$(x-3)\frac{Q(x)}{P(x)} = (x-3)\frac{x+3}{(x-3)^2(x+3)^2} = \frac{1}{(x-3)(x+3)}.$$
>    Because $(x-3)$ remains in the denominator, this is not analytic at $3$, so **$x = 3$ is an irregular singular point**.
> 3. Test $x_0 = -3$:
>    $$(x+3)\frac{Q(x)}{P(x)} = (x+3)\frac{x+3}{(x-3)^2(x+3)^2} = \frac{1}{(x-3)^2}, \qquad (x+3)^2\frac{R(x)}{P(x)} = \frac{2}{(x-3)^2}.$$
>    Both rational functions have nonzero denominator $(-6)^2=36$ at $x=-3$, so both are analytic at $-3$: **$x = -3$ is a regular singular point**.

### Slide 8 · Indicial equation and Frobenius cases (1)–(2)
![[math501_lecture_04_math501_chapter_4_p008.jpg]]
- **Where the indicial equation comes from (beyond slides):** At a regular singular point $x_0=0$, writing $y''+\frac{p(x)}{x}y'+\frac{q(x)}{x^2}y=0$ with $p(x)=c_0+c_1x+\dots$ and $q(x)=d_0+d_1x+\dots$ and plugging in $y=a_0x^r+\dots$ makes the coefficient of the lowest power $x^{r-2}$ equal $[r(r-1)+c_0r+d_0]a_0=0$. Since $a_0\neq 0$ by definition, $r$ must solve the **indicial equation** $r(r-1)+c_0r+d_0=0$.
- **Connection to Euler's ODE:** Notice $r(r-1)+c_0r+d_0=0$ is literally Euler's auxiliary equation for the leading near-$0$ approximation $x^2y''+c_0xy'+d_0y=0$!
- **Ordering convention:** Always label the real indicial roots so $r_1 \ge r_2$; the larger root $r_1$ **always** yields a valid Frobenius series $y_1$.

> [!warning] Slide wording (slides 8 and 11)
> Case (2.) on slide 8 says "if $r_1-r_2$ is not a positive integer" — read it as **not an integer** (neither $0$ nor a positive integer). When $r_1-r_2=0$, both series start at $x^{r_1}$ and collapse to the same solution (that is Case (3.) on slide 9).

> [!question]- Check (slide 8): Find the indicial equation, roots, and Frobenius case at $0$ for $x^2y''+(\sin x)y'-(\cos x)y=0$.
> 1. Compute $c_0$ and $d_0$ for $P=x^2$, $Q=\sin x$, $R=-\cos x$:
>    $$c_0 = \lim_{x\to 0} x\frac{\sin x}{x^2} = \lim_{x\to 0}\frac{\sin x}{x} = 1, \qquad d_0 = \lim_{x\to 0} x^2\frac{-\cos x}{x^2} = \lim_{x\to 0}(-\cos x) = -1.$$
>    (Both $xQ/P = (\sin x)/x$ and $x^2R/P = -\cos x$ are analytic at $0$, confirming $0$ is a regular singular point.)
> 2. Form and solve the indicial equation $r(r-1) + c_0 r + d_0 = 0$:
>    $$r(r-1) + r - 1 = r^2 - 1 = 0 \implies r_1 = 1,\quad r_2 = -1.$$
> 3. Compute the root difference: $r_1 - r_2 = 1 - (-1) = 2 \in \mathbb{Z}^+$, which is **Case (4.)** (positive integer difference), so
>    $$y_2(x) = k\,y_1(x)\ln x + \sum_{n=0}^{\infty} a_n^* x^{n-1} \quad (k \text{ may be } 0 \text{ or nonzero}).$$

### Slide 9 · Frobenius cases (3)–(4): repeated root and integer difference
![[math501_lecture_04_math501_chapter_4_p009.jpg]]
- **Why $r_1 - r_2 = N \in \mathbb{Z}^+$ is tricky:** In the general-$r$ recurrence, the coefficient multiplying $a_n$ is the indicial polynomial evaluated at $n+r$: $I(n+r) = (n+r-r_1)(n+r-r_2)$. For $r=r_1$ this never vanishes for $n\ge 1$, so $y_1$ always works. For $r=r_2$, however, at step $n=N=r_1-r_2$ we hit $I(r_2+N)=I(r_1)=0$, multiplying $a_N^*$ by **$0$**!
- **Two outcomes in Case (4.):** At $n=N$, if the RHS of the recurrence is also $0$ ($0\cdot a_N^* = 0$), then $a_N^*$ is free and **$k=0$** (two plain Frobenius series, no $\ln x$ needed!). If the RHS is nonzero ($0\cdot a_N^* = \text{nonzero}$), the contradiction proves **$k\neq 0$** and a logarithmic term is required.

| $r_1-r_2$ ($r_1\ge r_2$) | Second linearly independent solution $y_2$ |
|---|---|
| not an integer | $\sum_{n\ge 0}a_n^*x^{n+r_2}$ |
| $0$ (repeated root) | $y_1\ln x+\sum_{n\ge 1}a_n^*x^{n+r_1}$ |
| positive integer $N$ | $k\,y_1\ln x+\sum_{n\ge 0}a_n^*x^{n+r_2}$ ($k$ may be $0$) |

> [!question]- Check (slide 9): For $xy''+y=0$ ($r_1=1,r_2=0$), try $y=\sum_{n\ge 0}b_nx^n$ ($b_0\neq 0$) for $r_2=0$. What happens, and what are the first four terms of $y_1$?
> 1. Substitute $y = \sum_{n=0}^{\infty} a_n x^{n+r}$ into $xy'' + y = 0$:
>    $$\sum_{n=0}^{\infty} (n+r)(n+r-1)a_n x^{n+r-1} + \sum_{n=0}^{\infty} a_n x^{n+r} = 0.$$
> 2. Shift the second sum via $k=n+1$ and peel off $n=0$:
>    $$r(r-1)a_0 x^{r-1} + \sum_{n=1}^{\infty} \big[(n+r)(n+r-1)a_n + a_{n-1}\big]x^{n+r-1} = 0.$$
> 3. Test $r_2 = 0$ ($a_n = b_n$): the recurrence is $n(n-1)b_n + b_{n-1} = 0$ ($n\ge 1$). At $n=1$, this reads $0\cdot b_1 + b_0 = 0 \implies b_0 = 0$, contradicting $b_0 \neq 0$—proving **$k \neq 0$** (a $\ln x$ term is required for $y_2$).
> 4. For $r_1 = 1$ (take $a_0 = 1$): the recurrence is $(n+1)n\,a_n + a_{n-1} = 0 \implies a_n = -\dfrac{a_{n-1}}{n(n+1)}$:
>    - $a_1 = -\dfrac{1}{1\cdot 2} = -\dfrac{1}{2}$, $a_2 = -\dfrac{-1/2}{2\cdot 3} = \dfrac{1}{12}$, $a_3 = -\dfrac{1/12}{3\cdot 4} = -\dfrac{1}{144}$.
>    - **First four terms:** $y_1(x) = x - \dfrac{x^2}{2} + \dfrac{x^3}{12} - \dfrac{x^4}{144} + \cdots$

## 5. Frobenius example: roots not differing by an integer (slides 10–11)

### Slide 10 · Non-integer difference: setup and indicial equation
![[math501_lecture_04_math501_chapter_4_p010.jpg]]
- **Keep $r$ symbolic until you have the recurrence:** A huge time-saver in Frobenius problems is substituting $y = \sum_{n=0}^\infty a_n x^{n+r}$ with $r$ left unspecified, shifting all sums to the same power $x^{n+r}$ (or $x^{n+r-1}$), and deriving a **single** general-$r$ recurrence formula.
- **Double benefit:** The $n=0$ term automatically checks your indicial equation $I(r)a_0=0$, and once you have $a_n$ in terms of $r$, you generate **both** $y_1$ and $y_2$ simply by plugging in $r=r_1$ and $r=r_2$ without repeating a single derivative or index shift!
- **Always normalize $a_0 = 1$:** Any nonzero choice of $a_0$ just scales the basis function, so setting $a_0 = 1$ keeps fractions clean.

> [!question]- Check (slide 10): For $2xy''+(1+x)y'+y=0$ about $0$, find the indicial equation, roots, and general-$r$ recurrence.
> 1. Classify $x_0=0$: $xQ/P = \dfrac{1+x}{2}$ ($c_0 = \tfrac12$) and $x^2 R/P = \dfrac{x}{2}$ ($d_0 = 0$) are analytic at $0$, so $0$ is a regular singular point.
> 2. Substitute $y = \sum_{n=0}^{\infty} a_n x^{n+r}$ into $2xy'' + y' + xy' + y = 0$:
>    $$\sum_{n=0}^{\infty} \big[2(n+r)(n+r-1) + (n+r)\big]a_n x^{n+r-1} + \sum_{n=0}^{\infty} (n+r+1)a_n x^{n+r} = 0.$$
> 3. Simplify the first bracket to $(n+r)(2n+2r-1)$, shift the second sum via $k=n+1$ (so $n+r+1 \to n+r$), and peel off $n=0$:
>    $$r(2r-1)a_0 x^{r-1} + \sum_{n=1}^{\infty} \big[(n+r)(2n+2r-1)a_n + (n+r)a_{n-1}\big]x^{n+r-1} = 0.$$
> 4. Indicial equation ($a_0\neq 0$): $r(2r-1) = 0 \implies r_1 = \dfrac{1}{2}$, $r_2 = 0$ ($r_1 - r_2 = \tfrac12 \notin \mathbb{Z}$, Case 2).
> 5. General-$r$ recurrence ($n \ge 1$; cancel $n+r > 0$ for both $r=\tfrac12$ and $r=0$):
>    $$a_n = -\frac{a_{n-1}}{2n + 2r - 1} \quad (n \ge 1).$$

### Slide 11 · Computing $y_1$ and $y_2$ from the recurrence
![[math501_lecture_04_math501_chapter_4_p011.jpg]]
- **Spotting early termination:** Always inspect the **numerator** of the recurrence after plugging in $r=r_1$ or $r=r_2$. Whenever a numerator factor vanishes at some index $n_0$ (as $2n-2=0$ at $n=1$ for $r_2=-\tfrac12$ on slide 11), $a_{n_0}=0$ forces every subsequent coefficient $a_{n_0+1}=a_{n_0+2}=\dots=0$, collapsing the infinite series into a finite closed-form solution!
- **Watch the factorials and double factorials:** When computing $y_1$ and $y_2$ sequentially from $a_0=1$, leave denominators in factored form for one step so cancellations jump out and closed forms (like $e^{-x}$ or $e^{-x/2}$) are easy to spot.

> [!warning] Slide wording
> Slide 11 repeats "$r_1-r_2$ is not a positive integer" for $r_1-r_2=\tfrac32$; as noted on slide 8, the condition for Case (2.) is that $r_1-r_2$ is **not an integer**.

> [!question]- Check (slide 11): Continuing $2xy''+(1+x)y'+y=0$, find $y_1$ ($r=\tfrac12$, recognise it) and five terms of $y_2$ ($r=0$).
> 1. First solution ($r_1 = \tfrac12$, $a_0 = 1$): substitute $r = \tfrac12$ into $a_n = -\dfrac{a_{n-1}}{2n+2r-1}$:
>    $$a_n = -\frac{a_{n-1}}{2n} \implies a_1 = -\frac{1}{2},\quad a_2 = \frac{1}{8},\quad a_3 = -\frac{1}{48},\quad \dots,\quad a_n = \frac{(-1)^n}{2^n n!}.$$
>    Assemble and recognise $e^{-x/2}$:
>    $$y_1(x) = x^{1/2}\sum_{n=0}^{\infty} \frac{(-x/2)^n}{n!} = \sqrt{x}\,e^{-x/2}.$$
> 2. Second solution ($r_2 = 0$, $a_0^* = 1$): substitute $r = 0$ into the recurrence:
>    $$a_n^* = -\frac{a_{n-1}^*}{2n - 1} \implies a_1^* = -1,\quad a_2^* = \frac{1}{3},\quad a_3^* = -\frac{1}{15},\quad a_4^* = \frac{1}{105}.$$
> 3. First five terms of $y_2$ (denominator is $(2n-1)!!$, never terminates):
>    $$y_2(x) = 1 - x + \frac{x^2}{3} - \frac{x^3}{15} + \frac{x^4}{105} - \cdots$$

## 6. Frobenius example: repeated root (slides 12–15)

### Slide 12 · Finishing $y_2=1/\sqrt x$ and repeated-root setup
![[math501_lecture_04_math501_chapter_4_p012.jpg]]
- **Top of slide 12:** Finishes the non-integer difference example with the terminated closed-form solution $y_2 = x^{-1/2}$.
- **Repeated-root setup:** The new example $x^2y'' + 5xy' + (x+4)y = 0$ has $c_0 = 5$ and $d_0 = 4$, giving the indicial equation $r(r-1)+5r+4 = r^2+4r+4 = (r+2)^2 = 0$—a double root $r_1=r_2=-2$ (Case 3).
- **Two-stage strategy for Case 3:** First find $y_1 = \sum_{n=0}^\infty a_n x^{n+r_1}$ via the standard Frobenius recurrence, **then** plug $y_2 = y_1\ln x + \sum_{n=1}^\infty a_n^* x^{n+r_1}$ into the ODE to solve for $a_n^*$.

> [!warning] Slide error
> At the start of the repeated-root example, slide 12 prints "$y'=y=\sum\dots$". It should read $y'=\sum_{n\ge 0}(n+r)a_nx^{n+r-1}$.

> [!question]- Check (slide 12): Verify directly that $y_2=x^{-1/2}$ solves $x^2y''+\left(2x^2+\tfrac x2\right)y'+\left(x-\tfrac12\right)y=0$ ($x>0$).
> 1. Compute the first and second derivatives of $y_2 = x^{-1/2}$ on $x>0$:
>    $$y_2' = -\frac{1}{2}x^{-3/2}, \qquad y_2'' = \frac{3}{4}x^{-5/2}.$$
> 2. Multiply each derivative by its ODE coefficient:
>    - $x^2 y_2'' = \dfrac{3}{4}x^{-1/2}$;
>    - $\left(2x^2 + \dfrac{x}{2}\right)y_2' = -x^{1/2} - \dfrac{1}{4}x^{-1/2}$;
>    - $\left(x - \dfrac{1}{2}\right)y_2 = x^{1/2} - \dfrac{1}{2}x^{-1/2}$.
> 3. Sum all three contributions:
>    $$(-1 + 1)x^{1/2} + \left(\frac{3}{4} - \frac{1}{4} - \frac{1}{2}\right)x^{-1/2} = 0.$$
>    Verified identically on $(0,\infty)$.

### Slide 13 · First solution $y_1$ and logarithmic ansatz for $y_2$
![[math501_lecture_04_math501_chapter_4_p013.jpg]]
- **Closed-form pattern in $y_1$:** For a double root $r_1$, the factor $(n+r_1-r_1)^2 = n^2$ always appears in the recurrence denominator, typically producing $(n!)^2$ in the coefficients of $y_1$ (just like Bessel's $J_0$ or modified Bessel's $I_0$).
- **Why the $y_2$ sum starts at $n=1$ (not $n=0$):** In $y_2 = y_1\ln x + \sum_{n=1}^{\infty} a_n^* x^{n+r_1}$, omitting the $n=0$ term $a_0^* x^{r_1}$ is deliberate—adding any multiple of $x^{r_1}$ simply adds a redundant multiple of $y_1$ to $y_2$, which does not change the span $\{y_1, y_2\}$.
- **Always keep $y_1$ written in compact sigma notation** before substituting $y_2$ into the ODE so you can align powers of $x$ cleanly on slide 14.

> [!question]- Check (slide 13): For $xy''+y'-y=0$ about $0$, find the indicial root and the general coefficient of $y_1$.
> 1. Check $x_0=0$: $xQ/P = 1$ ($c_0=1$) and $x^2R/P = -x$ ($d_0=0$), regular singular. Indicial equation: $r(r-1)+r=r^2=0 \implies r_1=r_2=0$ (double root).
> 2. Substitute $y = \sum_{n=0}^{\infty} a_n x^{n+r}$ with $r=0$ into $xy'' + y' - y = 0$:
>    $$\sum_{n=1}^{\infty} \big[n(n-1) + n\big]a_n x^{n-1} - \sum_{n=0}^{\infty} a_n x^n = \sum_{n=1}^{\infty} n^2 a_n x^{n-1} - \sum_{n=1}^{\infty} a_{n-1} x^{n-1} = 0.$$
> 3. Solve the recurrence ($a_0 = 1$):
>    $$a_n = \frac{a_{n-1}}{n^2} \implies a_1 = 1,\quad a_2 = \frac{1}{(2!)^2} = \frac{1}{4},\quad a_3 = \frac{1}{(3!)^2} = \frac{1}{36},\quad \dots,\quad a_n = \frac{1}{(n!)^2}.$$
> 4. **First solution:** $y_1(x) = \displaystyle\sum_{n=0}^{\infty} \frac{x^n}{(n!)^2} = 1 + x + \frac{x^2}{4} + \frac{x^3}{36} + \cdots$

### Slide 14 · Canceling $\ln x$ and deriving the $a_n^*$ recurrence
![[math501_lecture_04_math501_chapter_4_p014.jpg]]
- **Derivatives of $y_1\ln x$:** Differentiating $y_1\ln x$ twice via the product rule always produces the same clean pattern:
  $$(y_1\ln x)' = y_1'\ln x + \frac{y_1}{x}, \qquad (y_1\ln x)'' = y_1''\ln x + \frac{2y_1'}{x} - \frac{y_1}{x^2}.$$
- **Built-in cancellation check:** When you plug $y_2 = y_1\ln x + \sum_{n\ge 1} a_n^* x^{n+r_1}$ into $L[y]=0$, **every** $\ln x$ term must group as $\ln x\cdot L[y_1] = 0$ because $y_1$ already solves the ODE! If any $\ln x$ term survives, stop and check your product-rule signs immediately.
- **Non-homogeneous recurrence for $a_n^*$:** The leftover $y_1'$ and $y_1$ terms act as a known forcing series on the recurrence for $a_n^*$, determining $a_1^*, a_2^*, \dots$ uniquely.

> [!question]- Check (slide 14): For $xy''+y'-y=0$ with $y_1=\sum\dfrac{x^n}{(n!)^2}$, substitute $y_2=y_1\ln x+\sum_{n\ge 1}b_nx^n$ to find $b_1,b_2,b_3$.
> 1. Compute $y_2' = y_1'\ln x + \dfrac{y_1}{x} + \sum_{n=1}^{\infty} n b_n x^{n-1}$ and $y_2'' = y_1''\ln x + \dfrac{2y_1'}{x} - \dfrac{y_1}{x^2} + \sum_{n=2}^{\infty} n(n-1)b_n x^{n-2}$.
> 2. Substitute into $xy'' + y' - y = 0$: the $\ln x$ terms vanish via $\ln x(xy_1''+y_1'-y_1)=0$, and $-\dfrac{y_1}{x} + \dfrac{y_1}{x} = 0$, leaving:
>    $$2y_1' + \sum_{n=1}^{\infty} n^2 b_n x^{n-1} - \sum_{n=2}^{\infty} b_{n-1} x^{n-1} = 0.$$
> 3. Insert $2y_1' = \sum_{n=1}^{\infty} \dfrac{2n}{(n!)^2}x^{n-1}$ and match coefficients of $x^{n-1}$:
>    - $n = 1$: $2(1) + 1^2 b_1 = 0 \implies b_1 = -2$.
>    - $n \ge 2$: $n^2 b_n - b_{n-1} + \dfrac{2n}{(n!)^2} = 0 \implies b_n = \dfrac{1}{n^2}\left(b_{n-1} - \dfrac{2n}{(n!)^2}\right)$.
> 4. Compute $b_2$ and $b_3$:
>    - $n = 2$: $b_2 = \dfrac{1}{4}\left(-2 - \dfrac{4}{4}\right) = -\dfrac{3}{4}$;
>    - $n = 3$: $b_3 = \dfrac{1}{9}\left(-\dfrac{3}{4} - \dfrac{6}{36}\right) = \dfrac{1}{9}\left(-\dfrac{11}{12}\right) = -\dfrac{11}{108}$.

### Slide 15 · Evaluating $a_n^*$ and assembling $y_2$
![[math501_lecture_04_math501_chapter_4_p015.jpg]]
- **Simplifying the forcing fraction before plugging numbers in:** Combining the two $y_1$ contributions on slide 15 gives $\dfrac{4(-1)^n + 2(-1)^n(n-2)}{(n!)^2} = \dfrac{2n(-1)^n}{(n!)^2} = \dfrac{2(-1)^n}{n!\,(n-1)!}$, cutting the arithmetic for $a_2^*, a_3^*, \dots$ in half!
- **Exponent check when assembling $y_2$:** Always verify each power $x^{n+r_1}$ against its index $n$—for $r_1 = -2$, $a_n^*$ multiplies $x^{n-2}$, so $a_5^*$ multiplies $x^3$ (fixing the typo on slide 15).
- The final Frobenius exercise at the bottom of slide 15 illustrates **Case 4 with $k=0$** (an integer root difference where the second solution still has no $\ln x$ and even terminates!). It is solved in full below.

> [!warning] Slide error
> Slide 15 prints the last term of $y_2$ as $\dfrac{137}{432000}x^2$. The power must be **$x^3$** because $a_5^*$ multiplies $x^{5-2}=x^3$.

> [!question]- Exercise (slide 15): Find two linearly independent series solutions of $x^2 y'' + x^2 y' - 2y = 0$ about $0$.
> 1. Classify $x_0 = 0$: $P(x)=x^2, Q(x)=x^2, R(x)=-2$. Both $xQ/P = x$ ($c_0=0$) and $x^2R/P = -2$ ($d_0=-2$) are analytic at $0$, so $0$ is a **regular singular point**.
> 2. Substitute $y = \sum_{n=0}^{\infty} a_n x^{n+r}$ ($a_0 \neq 0$):
>    $$\sum_{n=0}^{\infty} \big[(n+r)(n+r-1) - 2\big]a_n x^{n+r} + \sum_{n=0}^{\infty} (n+r)a_n x^{n+r+1} = 0.$$
> 3. Factor $(n+r)(n+r-1) - 2 = (n+r-2)(n+r+1)$, shift the second sum via $k=n+1$, and peel off $n=0$:
>    $$(r-2)(r+1)a_0 x^r + \sum_{n=1}^{\infty} \big[(n+r-2)(n+r+1)a_n + (n+r-1)a_{n-1}\big]x^{n+r} = 0.$$
> 4. Indicial equation: $(r-2)(r+1) = 0 \implies r_1 = 2$, $r_2 = -1$ ($r_1 - r_2 = 3 \in \mathbb{Z}^+$, Case 4).
> 5. **First solution ($r_1 = 2$, set $a_0 = 1$):**
>    - Recurrence ($n \ge 1$): $n(n+3)a_n + (n+1)a_{n-1} = 0 \implies a_n = -\dfrac{n+1}{n(n+3)}a_{n-1}$.
>    - Coefficients:
>      $$a_1 = -\frac{2}{1\cdot 4} = -\frac{1}{2}, \quad a_2 = -\frac{3}{2\cdot 5}\!\left(-\frac{1}{2}\right) = \frac{3}{20}, \quad a_3 = -\frac{4}{3\cdot 6}\!\left(\frac{3}{20}\right) = -\frac{1}{30}, \quad a_4 = -\frac{5}{4\cdot 7}\!\left(-\frac{1}{30}\right) = \frac{1}{168}.$$
>    - Thus $y_1(x) = x^2 - \dfrac{1}{2}x^3 + \dfrac{3}{20}x^4 - \dfrac{1}{30}x^5 + \dfrac{1}{168}x^6 - \cdots$
> 6. **Second solution ($r_2 = -1$, set $a_0^* = 1$):**
>    - Recurrence ($n \ge 1$): $(n-3)n\,a_n^* + (n-2)a_{n-1}^* = 0$.
>    - Evaluate step by step:
>      - $n = 1$: $(-2)(1)a_1^* + (-1)(1) = 0 \implies a_1^* = -\dfrac{1}{2}$;
>      - $n = 2$: $(-1)(2)a_2^* + 0\cdot a_1^* = 0 \implies a_2^* = 0$;
>      - $n = 3$: $(0)(3)a_3^* + (1)(0) = 0 \implies 0\cdot a_3^* = 0$! No contradiction occurs, so **$k = 0$** (no $\ln x$ term is needed) and $a_3^*$ is free. Choosing $a_3^* = 0$ (avoiding a redundant multiple of $y_1$) forces $a_4^* = a_5^* = \cdots = 0$.
>    - Thus $y_2(x)$ terminates cleanly as:
>      $$y_2(x) = x^{-1} - \frac{1}{2} = \frac{1}{x} - \frac{1}{2}.$$

> [!question]- Check (slide 15): Using slide 15's recurrence $a_n^*=-\dfrac{1}{n^2}\left[a_{n-1}^*+\dfrac{2n(-1)^n}{(n!)^2}\right]$ with $a_2^*=-\dfrac34$, compute $a_3^*$ and $a_4^*$.
> 1. For $n = 3$ ($3! = 6$, $(3!)^2 = 36$, $(-1)^3 = -1$):
>    $$a_3^* = -\frac{1}{9}\left(-\frac{3}{4} + \frac{6(-1)}{36}\right) = -\frac{1}{9}\left(-\frac{3}{4} - \frac{1}{6}\right) = -\frac{1}{9}\left(-\frac{11}{12}\right) = \frac{11}{108}.$$
> 2. For $n = 4$ ($4! = 24$, $(4!)^2 = 576$, $(-1)^4 = +1$):
>    $$a_4^* = -\frac{1}{16}\left(\frac{11}{108} + \frac{8}{576}\right) = -\frac{1}{16}\left(\frac{11}{108} + \frac{1}{72}\right) = -\frac{1}{16}\left(\frac{22 + 3}{216}\right) = -\frac{25}{3456}.$$

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Analytic at $x_0$ | Equals a power series near $x_0$, $a_n=f^{(n)}(x_0)/n!$ |
| Ordinary point | $p,q,f$ analytic at $x_0$ $\implies$ power series solution ($\lvert x-x_0\rvert<\rho$) |
| Recurrence relation | Formula giving $a_{n+1}$ or $a_{n+2}$ from earlier coefficients |
| Singular point | $P(x_0)=0$ in $Py''+Qy'+Ry=0$ |
| Regular singular point | $(x-x_0)Q/P$ and $(x-x_0)^2R/P$ analytic at $x_0$ |
| Frobenius series | $y=\sum_{n\ge 0}a_nx^{n+r}$, $a_0\neq 0$ |
| Indicial equation | $r(r-1)+c_0r+d_0=0$ ($c_0=\lim xQ/P$, $d_0=\lim x^2R/P$) |
| Repeated root | $y_2=y_1\ln x+\sum_{n\ge 1}a_n^*x^{n+r_1}$ |
| Integer diff. $r_1-r_2\in\mathbb Z^+$ | $y_2=k\,y_1\ln x+\sum_{n\ge 0}a_n^*x^{n+r_2}$ ($k$ may be $0$) |

## Check yourself
> [!question]- 1. First four nonzero terms of $\dfrac{1}{1+x^2}$ for $\lvert x\rvert<1$.
> 1. Start from the geometric series $\dfrac{1}{1-u} = 1 + u + u^2 + u^3 + \cdots$ ($\lvert u\rvert < 1$).
> 2. Substitute $u = -x^2$ (valid for $\lvert -x^2\rvert < 1 \iff \lvert x\rvert < 1$):
>    $$\frac{1}{1+x^2} = 1 + (-x^2) + (-x^2)^2 + (-x^2)^3 + \cdots$$
> - **Answer:** $1 - x^2 + x^4 - x^6 + \cdots$

> [!question]- 2. Solve $y'-xy=1-x$ as a power series about $0$.
> 1. Substitute $y = \sum_{n=0}^\infty a_n x^n$ and shift to $x^n$: $\sum_{n=0}^\infty (n+1)a_{n+1}x^n - \sum_{n=1}^\infty a_{n-1}x^n = 1 - x$.
> 2. Match powers: $a_1 = 1$, $2a_2 - a_0 = -1 \implies a_2 = \dfrac{a_0-1}{2}$, and $a_{n+1} = \dfrac{a_{n-1}}{n+1}$ ($n \ge 2$).
> 3. Compute $a_3 = \tfrac{1}{3}$, $a_4 = \tfrac{a_0-1}{8}$, $a_5 = \tfrac{1}{15}$, $a_6 = \tfrac{a_0-1}{48}$.
> - **Answer:** $y(x) = a_0 + x + \dfrac{a_0-1}{2}x^2 + \dfrac{1}{3}x^3 + \dfrac{a_0-1}{8}x^4 + \dfrac{1}{15}x^5 + \cdots$

> [!question]- 3. First six nonzero terms of $y''-xy'-y=0$, $y(0)=1$, $y'(0)=0$.
> 1. Shifting sums to $x^n$ gives $(n+2)(n+1)a_{n+2} - (n+1)a_n = 0 \implies a_{n+2} = \dfrac{a_n}{n+2}$ ($n \ge 0$).
> 2. With $a_0 = 1$ and $a_1 = 0$, all odd terms vanish and even terms give $a_2 = \tfrac12$, $a_4 = \tfrac18$, $a_6 = \tfrac{1}{48}$, $a_8 = \tfrac{1}{384}$, $a_{10} = \tfrac{1}{3840}$.
> - **Answer:** $y(x) = 1 + \dfrac{1}{2}x^2 + \dfrac{1}{8}x^4 + \dfrac{1}{48}x^6 + \dfrac{1}{384}x^8 + \dfrac{1}{3840}x^{10} + \cdots$

> [!question]- 4. Classify the singular points of $x(x-1)^2y''+3y'+xy=0$.
> 1. Zeros of $P(x)=x(x-1)^2$: singular points are $x=0$ and $x=1$.
> 2. At $x=0$: $x\dfrac{Q}{P} = \dfrac{3}{(x-1)^2}$ and $x^2\dfrac{R}{P} = \dfrac{x^2}{(x-1)^2}$ are both analytic at $0$ $\implies$ **$x=0$ is regular**.
> 3. At $x=1$: $(x-1)\dfrac{Q}{P} = \dfrac{3}{x(x-1)}$ blows up at $x=1$ $\implies$ **$x=1$ is irregular**.

> [!question]- 5. Find the indicial roots of $2x^2y''-xy'+(1+x)y=0$ at $0$.
> 1. Compute $c_0 = \lim_{x\to 0} x\dfrac{-x}{2x^2} = -\dfrac{1}{2}$ and $d_0 = \lim_{x\to 0} x^2\dfrac{1+x}{2x^2} = \dfrac{1}{2}$ ($0$ is regular singular).
> 2. Indicial equation: $r(r-1) - \dfrac{1}{2}r + \dfrac{1}{2} = 0 \implies 2r^2 - 3r + 1 = (2r-1)(r-1) = 0$.
> 3. Roots: $r_1 = 1$, $r_2 = \dfrac{1}{2}$; since $r_1 - r_2 = \dfrac{1}{2} \notin \mathbb{Z}$, both give independent Frobenius series.

> [!question]- 6. Find two independent series solutions of $x^2y''+x^2y'-2y=0$ about $0$.
> 1. Indicial equation $r^2 - r - 2 = (r-2)(r+1) = 0 \implies r_1 = 2,\ r_2 = -1$ (Case 4, $r_1 - r_2 = 3$).
> 2. General-$r$ recurrence ($n \ge 1$): $(n+r-2)(n+r+1)a_n + (n+r-1)a_{n-1} = 0$.
> 3. For $r_1 = 2$ ($a_0=1$): $a_n = -\dfrac{n+1}{n(n+3)}a_{n-1} \implies y_1 = x^2 - \dfrac{1}{2}x^3 + \dfrac{3}{20}x^4 - \dfrac{1}{30}x^5 + \cdots$
> 4. For $r_2 = -1$ ($a_0^*=1$): $(n-3)n\,a_n^* + (n-2)a_{n-1}^* = 0 \implies a_1^* = -\dfrac{1}{2}$, $a_2^* = 0$, and $n=3$ reads $0\cdot a_3^* = 0$ ($k=0$, set $a_3^*=0$):
> - **Answer:** $y_1(x) = x^2 - \dfrac{1}{2}x^3 + \dfrac{3}{20}x^4 - \dfrac{1}{30}x^5 + \cdots$ and $y_2(x) = \dfrac{1}{x} - \dfrac{1}{2}$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L03 - The Laplace transform]]. Next: [[MATH501 L05 - Matrices and determinants]]
- Full step-by-step notes (PDF): [MATH501_Lecture_04_Series_Solutions.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_04/MATH501_Lecture_04_Series_Solutions.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_04/MATH501_Lecture_04_Series_Solutions.pdf`
- Original chapter notes (PDF): [Math501 Chapter 4.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_04/Math501%20Chapter%204.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_04/Math501 Chapter 4.pdf`
- Quiz: [[MATH501 L04 - Series solutions of ODEs - quiz]]

Slides not embedded: none.
