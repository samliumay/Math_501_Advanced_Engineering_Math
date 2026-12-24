---
course: MATH 501 Advanced Engineering Mathematics
lecture: 2
title: Higher order linear ODEs
tags: [math501, lecture]
slides: lectures/lecture_02/Math501 Chapter 2.pdf
full_notes: lecture_notes/lecture_02/MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf
---
# MATH 501 · Lecture 2 · Higher order linear ODEs

> [!tip] Final Exam Scope & Study Budget (Umay)
> Post-midterm final focuses on **Ch. 3–8** (Laplace, Series, Matrices, Eigenvalues, ODE Systems, PDE). Keep L01–L02 strictly as a **≤20–30 min reference** only if an ODE step needs refreshing.

> [!summary] In short
> - Functions are **linearly independent** on $J$ when only zero weights give the zero function; use the ratio for two functions, or the **Wronskian** for any $n$.
> - Second-order linear homogeneous ODE: $y=c_1y_1+c_2y_2$ for any two linearly independent solutions (a **basis**).
> - Constant coefficients: try $e^{\lambda x}\implies$ characteristic polynomial; three root cases (distinct real, repeated, complex conjugate).
> - Non-homogeneous: $y=y_h+y_p$; find $y_p$ by **variation of parameters** (general $R$) or **undetermined coefficients** (polynomials, exponentials, $\sin/\cos$).
> - Euler's ODE $x^2y''+Axy'+By=0$ ($x>0$): $x=e^t$ or $y=x^\lambda$ yields auxiliary equation $\lambda^2+(A-1)\lambda+B=0$.

The slide numbers below are the pages of the Chapter 2 PDF (page 1 is printed page 21).

## 1. Linear dependence, independence, Wronskian (slides 1–2)

### Slide 1 · Linear dependence and independence
![[math501_lecture_02_math501_chapter_2_p001.jpg]]
- **Why the interval $J$ matters:** The linear combination $c_1f_1(x)+\dots+c_nf_n(x)=0$ must hold **identically for all $x\in J$**, not just at isolated points. Plugging in convenient test values of $x\in J$ gives algebraic equations that quickly force $c_j=0$ when functions are independent.
- **Two-function shortcut:** Two functions $f_1,f_2$ are dependent on $J$ iff one is a constant multiple of the other (equivalently, their ratio is constant wherever the denominator is nonzero).
- **Three or more functions:** Pairwise non-proportionality does **not** prove independence—a third function may still be a linear combination of the first two.

> [!warning] Watch out
> The ratio shortcut works for **two** functions only: $1$, $\sin^2x$, $\cos^2x$ are dependent ($1-\sin^2x-\cos^2x=0$) even though no two are proportional.

> [!question]- Check (slide 1): Are $f_1=x+1$, $f_2=x-1$, $f_3=x$ linearly dependent or independent on $\mathbb R$?
> 1. Set up the linear combination $c_1(x+1) + c_2(x-1) + c_3 x = 0$ for all $x\in\mathbb{R}$.
> 2. Group coefficients of $x$ and the constant term:
>    $$(c_1 + c_2 + c_3)x + (c_1 - c_2) = 0.$$
> 3. Since this polynomial vanishes for all $x$, both coefficients must be $0$:
>    $$c_1 - c_2 = 0 \implies c_2 = c_1, \qquad c_1 + c_2 + c_3 = 0 \implies c_3 = -2c_1.$$
> 4. Choosing $c_1 = 1$ gives the nontrivial triple $(c_1, c_2, c_3) = (1, 1, -2) \neq \mathbf{0}$, with $(x+1) + (x-1) - 2x = 0$.
> - **Answer:** **Linearly dependent** on $\mathbb{R}$.

### Slide 2 · The Wronskian and second-order linear ODEs
![[math501_lecture_02_math501_chapter_2_p002.jpg]]
- **Why the Wronskian works:** Differentiating $c_1f_1+\dots+c_nf_n=0$ up to $n-1$ times produces an $n\times n$ homogeneous linear system for $(c_1,\dots,c_n)$ at each $x$. If its determinant $W(x_0)\neq 0$ at even **one** point $x_0\in J$, the only solution is $c_1=\dots=c_n=0$, proving independence on all of $J$.
- **One-way test in general:** For arbitrary functions, $W(x)\equiv 0$ is inconclusive (only for solutions of the same linear homogeneous ODE with continuous coefficients does $W\equiv 0$ imply dependence).
- Section 2.2 starts at the bottom of slide 2, introducing the standard form $y''+P(x)y'+Q(x)y=R(x)$. Both §2.1 exercises on slide 2 are solved below.

> [!warning] Watch out
> For arbitrary functions, the Wronskian test is **one-directional**: $W\equiv 0$ does not prove dependence (e.g. $x$ and $\lvert x\rvert$ have $W\equiv 0$ yet are independent on $\mathbb R$).

> [!question]- Exercise (slide 2): Ex. 1 — Determine whether $f_1(x)=\sin x$, $f_2(x)=\cos x$, and $f_3(x)=x$ are linearly dependent or independent on $\mathbb{R}$.
> 1. Form the $3\times 3$ Wronskian from the functions and their first two derivatives:
>    $$W(x) = \begin{vmatrix} \sin x & \cos x & x \\ \cos x & -\sin x & 1 \\ -\sin x & -\cos x & 0 \end{vmatrix}.$$
> 2. Expand along the third column (zero entry in row 3 simplifies the arithmetic):
>    $$W(x) = x\big(-\cos^2 x - \sin^2 x\big) - 1\big(-\sin x\cos x + \sin x\cos x\big) + 0 = x(-1) - 0 = -x.$$
> 3. Evaluate at any nonzero point in $\mathbb{R}$, e.g. $x_0 = 1$: $W(1) = -1 \neq 0$.
> 4. Since $W(x_0) \neq 0$ at a point of $\mathbb{R}$, $\{\sin x, \cos x, x\}$ are **linearly independent** on $\mathbb{R}$.

> [!question]- Exercise (slide 2): Ex. 2 — Determine whether $f(x)=x$ and $g(x)=\lvert x\rvert$ are linearly dependent or independent on $\mathbb{R}$.
> 1. Note why the Wronskian fails here: $\lvert x\rvert$ is not differentiable at $x=0$, and $W(x)=0$ on both $(0,\infty)$ and $(-\infty,0)$. Use the definition directly instead.
> 2. Suppose $c_1 x + c_2 \lvert x\rvert = 0$ holds for **all** $x \in \mathbb{R}$.
> 3. Evaluate at $x = 1$ and $x = -1$:
>    $$x = 1:\quad c_1 + c_2 = 0, \qquad\qquad x = -1:\quad -c_1 + c_2 = 0.$$
> 4. Add the two equations: $2c_2 = 0 \implies c_2 = 0$. Substitute back into $c_1 + c_2 = 0$: $c_1 = 0$.
> 5. Because $c_1 = c_2 = 0$ is the only solution, $x$ and $\lvert x\rvert$ are **linearly independent** on $\mathbb{R}$. *(Equivalently, $\lvert x\rvert/x = \pm 1$ is not constant on $\mathbb{R}$.)*

> [!question]- Check (slide 2): (a) Compute $W(x^2, x^2\ln x)$ on $x>0$ and conclude. (b) Classify $xy''+y'=x^2$ ($x>0$) and $y''+y\,y'=0$.
> - (a) Differentiate both functions: $(x^2)'=2x$ and $(x^2\ln x)'=2x\ln x + x$. Compute the $2\times 2$ Wronskian:
>   $$W(x) = \begin{vmatrix} x^2 & x^2\ln x \\ 2x & 2x\ln x + x \end{vmatrix} = x^2(2x\ln x + x) - (x^2\ln x)(2x) = 2x^3\ln x + x^3 - 2x^3\ln x = x^3.$$
>   Since $W(1) = 1 \neq 0$, $x^2$ and $x^2\ln x$ are **linearly independent** on $(0,\infty)$.
> - (b) For $xy'' + y' = x^2$ ($x>0$), dividing by $x$ puts it in standard linear form $y'' + \dfrac{1}{x}y' = x$ with $P=\dfrac{1}{x}$, $Q=0$, $R=x \not\equiv 0$: **order 2, linear, non-homogeneous**.
>   For $y'' + y\,y' = 0$, the product $y\,y'$ violates linearity: **order 2, nonlinear**.

## 2. Second order linear ODEs: superposition and basis (slide 3)

### Slide 3 · Superposition, basis, and IVP
![[math501_lecture_02_math501_chapter_2_p003.jpg]]
- **Vector-space picture:** The solutions of $y''+P(x)y'+Q(x)y=0$ form a **2-dimensional vector space**. Any two linearly independent solutions $\{y_1,y_2\}$ form a **basis**, so every solution has the unique representation $y=c_1y_1+c_2y_2$.
- **Non-uniqueness of a basis:** Different pairs can span the exact same space—for example, $\{e^x, e^{-x}\}$ and $\{\cosh x, \sinh x\}$ both span the solution space of $y''-y=0$, and hyperbolic forms often simplify IVPs at $x_0=0$ because $\cosh 0=1$ and $\sinh 0=0$.
- **IVP geometry:** Specifying $y(x_0), y'(x_0)$ gives a $2\times 2$ system for $(c_1,c_2)$ whose coefficient determinant is precisely $W(x_0)\neq 0$, guaranteeing a unique solution. Section 2.3 starts at the bottom of slide 3.

> [!warning] Watch out
> Superposition holds **only** for linear **homogeneous** ODEs: $\tfrac12x^2$ and $\tfrac12x^2+x$ solve $y''=1$, but their sum gives $y''=2$.

> [!question]- Check (slide 3): Show $y_1=\cosh x$, $y_2=\sinh x$ form a basis for $y''-y=0$ and solve $y(0)=2$, $y'(0)=-3$.
> 1. Verify both solve $y'' - y = 0$:
>    $$(\cosh x)'' = (\sinh x)' = \cosh x, \qquad (\sinh x)'' = (\cosh x)' = \sinh x.$$
> 2. Check linear independence via the Wronskian:
>    $$W(x) = \begin{vmatrix} \cosh x & \sinh x \\ \sinh x & \cosh x \end{vmatrix} = \cosh^2 x - \sinh^2 x = 1 \neq 0.$$
>    Thus $\{\cosh x, \sinh x\}$ is a basis, and $y = c_1\cosh x + c_2\sinh x$ is the general solution.
> 3. Apply initial conditions using $y' = c_1\sinh x + c_2\cosh x$:
>    $$y(0) = c_1(1) + c_2(0) = 2 \implies c_1 = 2, \qquad y'(0) = c_1(0) + c_2(1) = -3 \implies c_2 = -3.$$
> - **Answer:** $y(x) = 2\cosh x - 3\sinh x$.

## 3. Constant coefficients, second order (slides 4–7)

### Slide 4 · Characteristic equation and distinct real roots
![[math501_lecture_02_math501_chapter_2_p004.jpg]]
- **Why try $y=e^{\lambda x}$:** Every derivative of $e^{\lambda x}$ reproduces $e^{\lambda x}$ scaled by a power of $\lambda$. Plugging $y=e^{\lambda x}$ into $y''+ay'+by=0$ gives $(\lambda^2+a\lambda+b)e^{\lambda x}=0$, and because $e^{\lambda x}>0$ never vanishes, the ODE collapses into the algebraic **characteristic equation** $\lambda^2+a\lambda+b=0$.
- **Distinct real roots ($a^2-4b>0$):** Two distinct roots $\lambda_1\neq\lambda_2$ produce $y_1=e^{\lambda_1 x}$ and $y_2=e^{\lambda_2 x}$. Their ratio $e^{(\lambda_1-\lambda_2)x}$ is non-constant (equivalently $W=(\lambda_2-\lambda_1)e^{(\lambda_1+\lambda_2)x}\neq 0$), so they always form a basis.

> [!question]- Check (slide 4): Solve the IVP $y''-y'-6y=0$, $y(0)=1$, $y'(0)=8$.
> 1. Form and factor the characteristic equation:
>    $$\lambda^2 - \lambda - 6 = (\lambda - 3)(\lambda + 2) = 0 \implies \lambda_1 = 3,\ \lambda_2 = -2.$$
> 2. Write the general solution and its derivative:
>    $$y = c_1 e^{3x} + c_2 e^{-2x}, \qquad y' = 3c_1 e^{3x} - 2c_2 e^{-2x}.$$
> 3. Apply $y(0)=1$ and $y'(0)=8$:
>    $$c_1 + c_2 = 1, \qquad 3c_1 - 2c_2 = 8.$$
> 4. Add $2\times$(first) to the second: $5c_1 = 10 \implies c_1 = 2$, and $c_2 = 1 - 2 = -1$.
> - **Answer:** $y(x) = 2e^{3x} - e^{-2x}$.

### Slide 5 · Repeated root via reduction of order
![[math501_lecture_02_math501_chapter_2_p005.jpg]]
- **Why reduction of order finds $y_2$:** When $a^2-4b=0$, the characteristic equation gives only one root $\lambda=-a/2$ and one exponential $y_1=e^{\lambda x}$. To find an independent partner (ratio $y_2/y_1$ non-constant), try $y_2=u(x)e^{\lambda x}$.
- **Why $u'$ and $u$ both vanish:** Substituting $y_2=ue^{\lambda x}$ yields $[u''+(2\lambda+a)u'+(\lambda^2+a\lambda+b)u]e^{\lambda x}=0$. At a double root, both the characteristic polynomial $\lambda^2+a\lambda+b$ and its derivative $2\lambda+a$ are zero, leaving $u''=0$.
- **Picking the simplest $u$:** Integrating gives $u=c_1+c_2x$; the constant term merely duplicates $y_1$, so we take $u=x$ to get $y_2=xe^{\lambda x}$ (with $W=e^{2\lambda x}\neq 0$).

> [!question]- Check (slide 5): Use reduction of order from $y_1=e^{2x}$ on $y''-4y'+4y=0$ to derive $y_2$.
> 1. Set $y_2 = u(x)e^{2x}$ and differentiate twice via the product rule:
>    $$y_2' = (u' + 2u)e^{2x}, \qquad y_2'' = (u'' + 4u' + 4u)e^{2x}.$$
> 2. Substitute into $y'' - 4y' + 4y = 0$:
>    $$\big[(u'' + 4u' + 4u) - 4(u' + 2u) + 4u\big]e^{2x} = u'' e^{2x} = 0.$$
> 3. Since $e^{2x} \neq 0$, we obtain $u'' = 0 \implies u(x) = k_1 x + k_2$.
> 4. Take $k_1 = 1, k_2 = 0$ (since $k_2 e^{2x}$ duplicates $y_1$) to obtain $y_2 = xe^{2x}$. Check $W(e^{2x}, xe^{2x}) = e^{2x}(e^{2x}+2xe^{2x}) - xe^{2x}(2e^{2x}) = e^{4x} \neq 0$, confirming a basis.

### Slide 6 · Repeated-root IVP and complex roots
![[math501_lecture_02_math501_chapter_2_p006.jpg]]
- **From complex exponentials to a real basis:** When $a^2-4b<0$, the roots are complex conjugates $\lambda=\alpha\pm i\beta$ ($\alpha=-a/2$, $\beta=\tfrac12\sqrt{4b-a^2}>0$). By Euler's formula $e^{(\alpha\pm i\beta)x}=e^{\alpha x}(\cos\beta x\pm i\sin\beta x)$, taking the linear combinations $\frac12(z_1+z_2)$ and $\frac{1}{2i}(z_1-z_2)$ extracts the real basis $\{e^{\alpha x}\cos\beta x,\, e^{\alpha x}\sin\beta x\}$.
- **Long-term behavior at a glance:** The real part $\alpha$ controls the amplitude envelope ($e^{\alpha x}$ decays if $\alpha<0$, grows if $\alpha>0$), while the imaginary part $\beta$ sets the oscillation frequency.
- **IVP tip:** Differentiating $e^{\alpha x}(c_1\cos\beta x+c_2\sin\beta x)$ at $x=0$ always yields $y(0)=c_1$ and $y'(0)=\alpha c_1+\beta c_2$—a fast sanity check!

> [!question]- Check (slide 6): Solve the IVPs (a) $4y''+4y'+y=0$, $y(0)=2$, $y'(0)=1$; (b) $y''-4y'+13y=0$, $y(0)=1$, $y'(0)=8$.
> - (a) Characteristic equation $4\lambda^2 + 4\lambda + 1 = (2\lambda+1)^2 = 0 \implies \lambda = -\tfrac12$ (double root):
>   1. General solution: $y = (c_1 + c_2 x)e^{-x/2}$, with $y' = \left(c_2 - \tfrac12 c_1 - \tfrac12 c_2 x\right)e^{-x/2}$.
>   2. Apply $y(0)=2$: $c_1 = 2$.
>   3. Apply $y'(0)=1$: $c_2 - \tfrac12(2) = 1 \implies c_2 = 2$.
>   4. **Answer:** $y(x) = (2 + 2x)e^{-x/2}$.
> - (b) Characteristic equation $\lambda^2 - 4\lambda + 13 = (\lambda-2)^2 + 9 = 0 \implies \lambda = 2 \pm 3i$ ($\alpha=2,\ \beta=3$):
>   1. General solution: $y = e^{2x}(c_1\cos 3x + c_2\sin 3x)$.
>   2. Derivative: $y' = e^{2x}\big[(2c_1 + 3c_2)\cos 3x + (2c_2 - 3c_1)\sin 3x\big]$.
>   3. Apply $y(0)=1$: $c_1 = 1$. Apply $y'(0)=8$: $2(1) + 3c_2 = 8 \implies c_2 = 2$.
>   4. **Answer:** $y(x) = e^{2x}(\cos 3x + 2\sin 3x)$.

### Slide 7 · Pure imaginary roots and intro to order $n$
![[math501_lecture_02_math501_chapter_2_p007.jpg]]
- **Undamped harmonic motion ($\alpha=0$):** When the $y'$ (damping) term is absent, $y''+\beta^2 y=0$ has purely imaginary roots $\lambda=\pm i\beta$. Because $e^{0x}=1$, the solution $c_1\cos\beta x + c_2\sin\beta x$ oscillates forever with constant amplitude $\sqrt{c_1^2+c_2^2}$—neither growing nor decaying.
- **Scaling up to order $n$:** Section 2.4 begins at the bottom of slide 7. The same ansatz $y=e^{\lambda x}$ converts an order-$n$ constant-coefficient homogeneous ODE into a degree-$n$ characteristic polynomial with $n$ roots counted with multiplicity, producing an $n$-element basis.

> [!question]- Check (slide 7): Solve $y''+9y=0$, $y(0)=3$, $y'(0)=-6$. Does it grow, decay, or neither?
> 1. Characteristic equation: $\lambda^2 + 9 = 0 \implies \lambda = \pm 3i$ ($\alpha = 0,\ \beta = 3$).
> 2. General solution and derivative: $y = c_1\cos 3x + c_2\sin 3x$, $y' = -3c_1\sin 3x + 3c_2\cos 3x$.
> 3. Apply $y(0)=3$: $c_1 = 3$. Apply $y'(0)=-6$: $3c_2 = -6 \implies c_2 = -2$.
> 4. **Answer:** $y(x) = 3\cos 3x - 2\sin 3x$. Because $\alpha = 0$, the solution **neither grows nor decays**—it oscillates with constant amplitude $\sqrt{3^2+(-2)^2}=\sqrt{13}$.

## 4. Constant coefficients, order $n$ (slides 8–9)

### Slide 8 · Higher-order characteristic polynomials
![[math501_lecture_02_math501_chapter_2_p008.jpg]]
- **Counting basis functions:** An order-$n$ homogeneous ODE must produce **exactly $n$** linearly independent basis functions. A real root $r$ of multiplicity $k$ contributes $k$ functions $\{e^{rx}, xe^{rx}, \dots, x^{k-1}e^{rx}\}$; a complex conjugate pair $\alpha\pm i\beta$ of multiplicity $k$ contributes $2k$ functions $\{e^{\alpha x}\cos\beta x, e^{\alpha x}\sin\beta x, \dots, x^{k-1}e^{\alpha x}\cos\beta x, x^{k-1}e^{\alpha x}\sin\beta x\}$.
- **Factoring cubics and quartics (beyond slides):** For a monic integer polynomial, test divisors of the constant term (Rational Root Theorem) to locate a root $r$, factor out $(\lambda-r)$ by polynomial/synthetic division, and solve the remaining quadratic.

> [!question]- Check (slide 8): Solve $y'''-3y'+2y=0$, $y(0)=2$, $y'(0)=0$, $y''(0)=7$.
> 1. Test divisors of $2$ in $\lambda^3 - 3\lambda + 2 = 0$: $\lambda=1$ gives $1 - 3 + 2 = 0$. Divide by $(\lambda-1)$:
>    $$\lambda^3 - 3\lambda + 2 = (\lambda - 1)(\lambda^2 + \lambda - 2) = (\lambda - 1)^2(\lambda + 2) = 0.$$
> 2. Roots are $\lambda = 1$ (multiplicity 2) and $\lambda = -2$ (multiplicity 1), giving the general solution:
>    $$y = c_1 e^x + c_2 x e^x + c_3 e^{-2x}.$$
> 3. Compute $y'$ and $y''$ and evaluate at $x=0$:
>    - $y(0) = c_1 + c_3 = 2$,
>    - $y'(x) = (c_1+c_2)e^x + c_2 xe^x - 2c_3 e^{-2x} \implies y'(0) = c_1 + c_2 - 2c_3 = 0$,
>    - $y''(x) = (c_1+2c_2)e^x + c_2 xe^x + 4c_3 e^{-2x} \implies y''(0) = c_1 + 2c_2 + 4c_3 = 7$.
> 4. Subtract $(1)$ from $(2)$: $c_2 - 3c_3 = -2 \implies c_2 = 3c_3 - 2$. Subtract $(1)$ from $(3)$: $2c_2 + 3c_3 = 5$. Substitute $c_2$: $6c_3 - 4 + 3c_3 = 5 \implies 9c_3 = 9 \implies c_3 = 1$, hence $c_2 = 1$ and $c_1 = 1$.
> - **Answer:** $y(x) = e^x + xe^x + e^{-2x}$.

### Slide 9 · Repeated complex roots and non-homogeneous structure
![[math501_lecture_02_math501_chapter_2_p009.jpg]]
- **Repeated complex roots:** Just as a repeated real root multiplies $e^{rx}$ by powers of $x$, a repeated complex pair $\alpha\pm i\beta$ multiplies **both** $e^{\alpha x}\cos\beta x$ and $e^{\alpha x}\sin\beta x$ by $1, x, \dots, x^{k-1}$.
- **Structure of non-homogeneous solutions (§2.5):** If $y_p$ is *any* particular solution of $L[y]=R$ and $y$ is any other solution, then linearity gives $L[y-y_p] = R - R = 0$, so $y-y_p = y_h$ must solve the homogeneous equation. Thus $y = y_h + y_p$.
- **IVP order of operations:** Always add $y_p$ to $y_h$ **first**, and then apply the initial conditions to the complete $y = y_h + y_p$—never apply initial conditions to $y_h$ alone.

> [!question]- Check (slide 9): (a) Solve $y^{(4)}+8y''+16y=0$. (b) Given $y_p=2x$ solves $y''+4y=8x$, solve the IVP $y(0)=1$, $y'(0)=0$.
> - (a) Factor the characteristic polynomial as a perfect square:
>   $$\lambda^4 + 8\lambda^2 + 16 = (\lambda^2 + 4)^2 = 0 \implies \lambda = \pm 2i \text{ (multiplicity 2)}.$$
>   Attach $1$ and $x$ to the trig pair:
>   $$y(x) = c_1\cos 2x + c_2\sin 2x + c_3 x\cos 2x + c_4 x\sin 2x.$$
> - (b) Homogeneous equation $y'' + 4y = 0$ gives $\lambda = \pm 2i$, so $y_h = c_1\cos 2x + c_2\sin 2x$.
>   1. Full general solution: $y = c_1\cos 2x + c_2\sin 2x + 2x$, with $y' = -2c_1\sin 2x + 2c_2\cos 2x + 2$.
>   2. Apply $y(0) = 1$: $c_1 + 0 + 0 = 1 \implies c_1 = 1$.
>   3. Apply $y'(0) = 0$: $0 + 2c_2 + 2 = 0 \implies c_2 = -1$.
>   4. **Answer:** $y(x) = \cos 2x - \sin 2x + 2x$.

## 5. Variation of parameters (slides 10–12)

### Slide 10 · Derivation and the $2\times 2$ system
![[math501_lecture_02_math501_chapter_2_p010.jpg]]
- **Core idea:** Replace the constants $c_1,c_2$ in $y_h=c_1y_1+c_2y_2$ by unknown functions $u_1(x),u_2(x)$ so $y_p=u_1y_1+u_2y_2$ can adapt to any forcing $R(x)$.
- **Skipped algebra on slide 10:** Because we introduced two unknowns $(u_1,u_2)$ for one equation, we are free to impose $u_1'y_1+u_2'y_2=0$—this eliminates $u_1'',u_2''$ from $y_p''$. Substituting $y_p,y_p',y_p''$ into $y''+Py'+Qy=R$ makes the $u_1,u_2$ terms drop out (since $y_1,y_2$ solve the homogeneous ODE), leaving $u_1'y_1'+u_2'y_2'=R$.
- **Solving the $2\times 2$ system:** By Cramer's rule (dividing by the Wronskian $W=y_1y_2'-y_1'y_2\neq 0$), $u_1'=-y_2R/W$ and $u_2'=y_1R/W$. Set integration constants to $0$ because any constant shifts in $u_1,u_2$ only add redundant copies of $y_h$.

> [!warning] Slide error
> Slide 10 says "Solving the system of equations (2.5a) and (2.5b)" — the system directly above is **(2.7a) and (2.7b)**. Also remember $u_1$ carries the **minus** sign.

> [!question]- Check (slide 10): For $y''-3y'+2y=e^{3x}$ ($y_1=e^x$, $y_2=e^{2x}$), solve the system (2.7a)–(2.7b) by elimination to find $y_p$.
> 1. Write the system (2.7a)–(2.7b) with $y_1=e^x, y_1'=e^x, y_2=e^{2x}, y_2'=2e^{2x}, R=e^{3x}$:
>    $$u_1' e^x + u_2' e^{2x} = 0, \qquad u_1' e^x + 2u_2' e^{2x} = e^{3x}.$$
> 2. Subtract the first equation from the second to eliminate $u_1'$:
>    $$u_2' e^{2x} = e^{3x} \implies u_2' = e^x \implies u_2 = \int e^x\,dx = e^x.$$
> 3. Substitute $u_2'=e^x$ back into the first equation:
>    $$u_1' e^x + e^{3x} = 0 \implies u_1' = -e^{2x} \implies u_1 = -\int e^{2x}\,dx = -\frac{1}{2}e^{2x}.$$
> 4. Assemble $y_p = u_1 y_1 + u_2 y_2$:
>    $$y_p = -\frac{1}{2}e^{2x}\cdot e^x + e^x\cdot e^{2x} = \frac{1}{2}e^{3x}.$$

### Slide 11 · Variation of parameters with non-standard forcing
![[math501_lecture_02_math501_chapter_2_p011.jpg]]
- **When to choose variation of parameters:** Reach for variation of parameters whenever $R(x)$ falls outside the undetermined-coefficients menu (e.g., $\sec x$, $\tan x$, $1/x$, $\ln x$, or $e^x/x$) or when the ODE has variable coefficients (like Euler's equation) whose homogeneous basis is already known.
- **Trig-integral cleanup:** Notice how $\dfrac{\sin^2x}{\cos x}=\dfrac{1-\cos^2x}{\cos x}=\sec x-\cos x$ turns a messy ratio into two elementary integrals, and watch for algebraic cancellations between $u_1y_1$ and $u_2y_2$ when assembling $y_p$.

> [!question]- Check (slide 11): Find the general solution of $y''+y=\tan x$ on $(-\tfrac\pi2,\tfrac\pi2)$.
> 1. Homogeneous basis: $\lambda^2 + 1 = 0 \implies y_1 = \cos x$, $y_2 = \sin x$, with $W = \cos^2 x + \sin^2 x = 1$.
> 2. Compute $u_1$ using $\sin^2 x = 1 - \cos^2 x$:
>    $$u_1 = -\int \frac{\sin x\tan x}{1}\,dx = -\int \frac{1-\cos^2 x}{\cos x}\,dx = -\int (\sec x - \cos x)\,dx = -\ln\lvert\sec x + \tan x\rvert + \sin x.$$
> 3. Compute $u_2$:
>    $$u_2 = \int \frac{\cos x\tan x}{1}\,dx = \int \sin x\,dx = -\cos x.$$
> 4. Assemble $y_p = u_1 y_1 + u_2 y_2$ (the $\sin x\cos x$ terms cancel):
>    $$y_p = \big(-\ln\lvert\sec x+\tan x\rvert + \sin x\big)\cos x + (-\cos x)\sin x = -\cos x\,\ln\lvert\sec x + \tan x\rvert.$$
> - **Answer:** $y(x) = c_1\cos x + c_2\sin x - \cos x\,\ln\lvert\sec x + \tan x\rvert$.

### Slide 12 · Standard form before reading $R(x)$
![[math501_lecture_02_math501_chapter_2_p012.jpg]]
- **Normalize the leading coefficient first:** Variation of parameters derives $u_1'=-y_2R/W$ and $u_2'=y_1R/W$ assuming the coefficient of $y''$ is **1**. If the ODE starts with $a_2(x)y''+\dots=g(x)$, you **must** divide the entire equation by $a_2(x)$ so $R(x)=g(x)/a_2(x)$ before integrating.
- **Absorbing homogeneous pieces:** After forming $y_p=u_1y_1+u_2y_2$, any additive term proportional to $y_1$ or $y_2$ can be folded into $c_1y_1+c_2y_2$ to keep the final general solution clean.

> [!warning] Watch out
> Divide by the leading coefficient of $y''$ **first** before identifying $R(x)$ (on slide 12: $4y''-\dots=2e^{3x/2}\implies R=\tfrac12e^{3x/2}$, not $2e^{3x/2}$).

> [!question]- Check (slide 12): Find the general solution of $2y''-4y'+2y=\dfrac{2e^x}{x}$ ($x>0$).
> 1. Divide by $2$ to reach standard form: $y'' - 2y' + y = \dfrac{e^x}{x}$, so $R(x) = \dfrac{e^x}{x}$.
> 2. Homogeneous basis from $(\lambda-1)^2 = 0$: $y_1 = e^x$, $y_2 = xe^x$. Compute $W$:
>    $$W = e^x(e^x + xe^x) - xe^x(e^x) = e^{2x}.$$
> 3. Compute $u_1$ and $u_2$:
>    $$u_1 = -\int \frac{xe^x \cdot (e^x/x)}{e^{2x}}\,dx = -\int 1\,dx = -x, \qquad u_2 = \int \frac{e^x \cdot (e^x/x)}{e^{2x}}\,dx = \int \frac{1}{x}\,dx = \ln x.$$
> 4. Assemble $y_p = -xe^x + xe^x\ln x$. Since $-xe^x$ is a multiple of $y_2 = xe^x$, absorb it into $c_2 xe^x$.
> - **Answer:** $y(x) = c_1 e^x + c_2 x e^x + x e^x \ln x$ ($x > 0$).

## 6. Undetermined coefficients (slides 13–17)

### Slide 13 · Trial table and rules
![[math501_lecture_02_math501_chapter_2_p013.jpg]]
- **Why the method works:** Constant-coefficient differential operators map polynomials, exponentials, $\sin/\cos$, and their products back into the exact same finite-dimensional family of functions. Guessing a linear combination of the forcing term and all its derivatives reduces finding $y_p$ to linear algebra—no integration required!
- **Workflow discipline:** **Always solve $y_h$ first.** Before computing a single derivative of $y_p$, check the **modification rule**: if *any* term in your trial group appears in $y_h$, multiply the entire group by $x^s$, where $s$ is the multiplicity of the matching characteristic root ($s=1$ for a simple root, $s=2$ for a double root).

> [!warning] Watch out
> - For $\sin\beta x$ or $\cos\beta x$, always include **both** $\cos\beta x$ and $\sin\beta x$.
> - For a degree-$n$ polynomial, include all powers down to the constant term.

> [!question]- Check (slide 13): Write only the form of $y_p$. For $y''-3y'+2y=R$: (a) $R=xe^{3x}$, (b) $R=5e^{2x}$, (c) $R=x^2+\cos x$. For $y''-4y'+4y=e^{2x}$: (d).
> 1. For $y'' - 3y' + 2y = R$, the characteristic roots are $\lambda = 1, 2$, so $y_h = c_1 e^x + c_2 e^{2x}$:
>    - (a) $\lambda = 3$ is not a root (no overlap), and $x$ is degree 1: $y_p = (A_1 x + A_0)e^{3x}$.
>    - (b) $\lambda = 2$ is a **single** root ($e^{2x}\in y_h$), so multiply $Ke^{2x}$ by $x$: $y_p = Kxe^{2x}$.
>    - (c) Neither $\lambda=0$ nor $\lambda=\pm i$ is a root, so use full quadratic + sine/cosine pair: $y_p = A_2x^2 + A_1x + A_0 + C\cos x + D\sin x$.
> 2. For $y'' - 4y' + 4y = e^{2x}$, $(\lambda-2)^2 = 0$ gives $\lambda = 2$ as a **double** root ($y_h = (c_1+c_2x)e^{2x}$), so multiply by $x^2$:
>    - (d) $y_p = K x^2 e^{2x}$.

### Slide 14 · Polynomial forcing example
![[math501_lecture_02_math501_chapter_2_p014.jpg]]
- **Triangular back-substitution:** When $R(x)$ is a polynomial of degree $n$ and the ODE has a nonzero $y$-term ($b\neq 0$), plugging $y_p = A_n x^n + \dots + A_0$ into $y''+ay'+by=R$ yields a triangular system: the leading $x^n$ equation involves only $A_n$, the $x^{n-1}$ equation involves only $A_n, A_{n-1}$, and so on down to $A_0$.
- **Work top-down:** Matching coefficients from highest power to lowest solves every unknown in one clean pass without inverting a matrix.

> [!question]- Check (slide 14): Solve $y''+2y'+5y=5x^2-x+10$, $y(0)=3$, $y'(0)=2$.
> 1. Homogeneous ODE: $\lambda^2 + 2\lambda + 5 = (\lambda+1)^2 + 4 = 0 \implies \lambda = -1 \pm 2i$, so $y_h = e^{-x}(c_1\cos 2x + c_2\sin 2x)$.
> 2. Since $\lambda = 0$ is not a root, try $y_p = Ax^2 + Bx + C$ ($y_p'=2Ax+B$, $y_p''=2A$):
>    $$5Ax^2 + (4A + 5B)x + (2A + 2B + 5C) = 5x^2 - x + 10.$$
> 3. Match coefficients from highest power down:
>    - $x^2$: $5A = 5 \implies A = 1$.
>    - $x^1$: $4(1) + 5B = -1 \implies 5B = -5 \implies B = -1$.
>    - $x^0$: $2(1) + 2(-1) + 5C = 10 \implies 5C = 10 \implies C = 2$.
>    Thus $y_p = x^2 - x + 2$ and $y = e^{-x}(c_1\cos 2x + c_2\sin 2x) + x^2 - x + 2$.
> 4. Apply initial conditions using $y' = e^{-x}[(-c_1+2c_2)\cos 2x + (-2c_1-c_2)\sin 2x] + 2x - 1$:
>    - $y(0) = c_1 + 2 = 3 \implies c_1 = 1$.
>    - $y'(0) = -c_1 + 2c_2 - 1 = 2 \implies -2 + 2c_2 = 2 \implies c_2 = 2$.
> - **Answer:** $y(x) = e^{-x}(\cos 2x + 2\sin 2x) + x^2 - x + 2$.

### Slide 15 · Why the modification rule is needed (resonance)
![[math501_lecture_02_math501_chapter_2_p015.jpg]]
- **Why naive guesses fail (beyond slides):** If $e^{3x}$ already solves $y''-2y'-3y=0$, substituting $Ae^{3x}$ collapses the entire LHS to $0\cdot A = 2e^{3x}$—a contradiction. Multiplying by $x$ creates lower-order product-rule terms that do not cancel, giving a nonzero coefficient for $A$.
- **Physical resonance:** When an undamped oscillator $y''+\omega^2 y = F_0\cos\omega x$ is forced at its natural frequency $\omega$, $\pm i\omega$ are simple roots, so the modification rule inserts a factor of $x$—producing oscillations $x\sin\omega x$ whose amplitude grows without bound.

> [!question]- Check (slide 15): Solve the IVP $y''+4y=8\cos 2x$, $y(0)=1$, $y'(0)=0$.
> 1. Homogeneous ODE: $\lambda^2 + 4 = 0 \implies \lambda = \pm 2i$, so $y_h = c_1\cos 2x + c_2\sin 2x$.
> 2. Since $\pm 2i$ are single roots, modify the trig trial by multiplying by $x$:
>    $$y_p = x(A\cos 2x + B\sin 2x).$$
> 3. Differentiate twice:
>    $$y_p' = (A + 2Bx)\cos 2x + (B - 2Ax)\sin 2x,$$
>    $$y_p'' = (4B - 4Ax)\cos 2x + (-4A - 4Bx)\sin 2x.$$
> 4. Substitute into $y'' + 4y = 8\cos 2x$ (all $x\cos 2x$ and $x\sin 2x$ terms cancel):
>    $$4B\cos 2x - 4A\sin 2x = 8\cos 2x \implies A = 0,\quad B = 2 \implies y_p = 2x\sin 2x.$$
> 5. Apply initial conditions to $y = c_1\cos 2x + c_2\sin 2x + 2x\sin 2x$ (with $y' = -2c_1\sin 2x + 2c_2\cos 2x + 2\sin 2x + 4x\cos 2x$):
>    $$y(0) = c_1 = 1, \qquad y'(0) = 2c_2 = 0 \implies c_2 = 0.$$
> - **Answer:** $y(x) = \cos 2x + 2x\sin 2x$.

### Slide 16 · Zero-root overlap with polynomial forcing
![[math501_lecture_02_math501_chapter_2_p016.jpg]]
- **Spotting the hidden overlap:** A polynomial $P(x)$ is secretly $P(x)e^{0x}$, corresponding to exponent $\lambda = 0$. Whenever the ODE is missing the $y$ term (e.g. $y'' + ay' = P(x)$), $\lambda = 0$ is a characteristic root and $1 = e^{0x}$ already lives in $y_h$.
- **How many factors of $x$ to add:** Multiply the full degree-$n$ polynomial trial by $x$ when $y$ is absent (single root $\lambda=0$), or by $x^2$ when both $y$ and $y'$ are absent (double root $\lambda=0$). Notice that multiplying shifts the constant term up to $x$, so you drop the bare constant term from $y_p$.

> [!question]- Check (slide 16): Find the general solution of $y''-3y'=18x$.
> 1. Homogeneous ODE: $\lambda^2 - 3\lambda = \lambda(\lambda - 3) = 0 \implies \lambda = 0, 3$, so $y_h = c_1 + c_2 e^{3x}$.
> 2. Because $\lambda = 0$ is a single root, multiply the linear trial $Ax + B$ by $x$:
>    $$y_p = Ax^2 + Bx, \qquad y_p' = 2Ax + B, \qquad y_p'' = 2A.$$
> 3. Substitute into $y'' - 3y' = 18x$:
>    $$2A - 3(2Ax + B) = -6Ax + (2A - 3B) = 18x.$$
> 4. Equate coefficients: $-6A = 18 \implies A = -3$, and $2(-3) - 3B = 0 \implies B = -2$. Thus $y_p = -3x^2 - 2x$.
> - **Answer:** $y(x) = c_1 + c_2 e^{3x} - 3x^2 - 2x$.

### Slide 17 · Superposition of forcing terms
![[math501_lecture_02_math501_chapter_2_p017.jpg]]
- **Divide and conquer:** Because $L$ is linear, solving $L[y] = f_1(x) + \dots + f_N(x)$ breaks into $N$ smaller, independent problems $L[y_{p_j}] = f_j(x)$ whose solutions simply add: $y_p = y_{p_1} + \dots + y_{p_N}$.
- **Apply the modification rule per group:** Overlap with $y_h$ is checked **separately** for each forcing group $f_j$. For instance, if $R = 2e^x + 3e^{-x}$ and $-1$ is a root while $+1$ is not, only the $e^{-x}$ trial gets multiplied by $x$ (or $x^2$), while the $e^x$ trial stays unmodified.

> [!question]- Check (slide 17): Find the general solution of $y''+3y'+2y=10\sin x+12e^x$.
> 1. Homogeneous ODE: $\lambda^2 + 3\lambda + 2 = (\lambda+1)(\lambda+2) = 0 \implies y_h = c_1 e^{-x} + c_2 e^{-2x}$.
> 2. Solve for $f_1 = 10\sin x$ (no overlap): try $y_{p_1} = A\cos x + B\sin x$ ($y_{p_1}' = -A\sin x + B\cos x$, $y_{p_1}'' = -A\cos x - B\sin x$):
>    $$(A + 3B)\cos x + (-3A + B)\sin x = 10\sin x \implies A + 3B = 0,\ -3A + B = 10.$$
>    Substituting $A = -3B$ gives $10B = 10 \implies B = 1$, $A = -3$, so $y_{p_1} = -3\cos x + \sin x$.
> 3. Solve for $f_2 = 12e^x$ ($\lambda=1$ is not a root): try $y_{p_2} = Ke^x$:
>    $$(1 + 3 + 2)Ke^x = 6Ke^x = 12e^x \implies K = 2 \implies y_{p_2} = 2e^x.$$
> - **Answer:** $y(x) = c_1 e^{-x} + c_2 e^{-2x} - 3\cos x + \sin x + 2e^x$.

## 7. Euler's differential equation (slides 18–22)

### Slide 18 · Section 2.5 exercises and Euler Method 1 ($x=e^t$)
![[math501_lecture_02_math501_chapter_2_p018.jpg]]
- **Why $x=e^t$ turns Euler's ODE into constant coefficients:** In $x^2y''+Axy'+By=0$ ($x>0$), each derivative carries an equal power of $x$. Because $x\dfrac{d}{dx} = \dfrac{d}{dt}$ under $t=\ln x$, the scale-invariant operator $x\dfrac{d}{dx}$ becomes a plain constant-coefficient derivative in $t$.
- **Chain-rule derivation:** Setting $z(t)=y(e^t)$ gives $\dfrac{dy}{dx} = \dfrac{1}{x}z'$ and $\dfrac{d^2y}{dx^2} = \dfrac{1}{x^2}(z'' - z')$. Multiplying by $x^2$ and $x$ cancels every $x$ and yields $z'' + (A-1)z' + Bz = 0$.
- The top half of slide 18 lists four §2.5 undetermined-coefficients exercises (i–iv), all solved in full step-by-step detail right below.

> [!question]- Exercise (slide 18): (i) Find the general solution of $y'' + 2y' = 2x^3 + \cos(4x) + 1$.
> 1. Homogeneous ODE: $\lambda^2 + 2\lambda = \lambda(\lambda+2) = 0 \implies \lambda = 0, -2$, so $y_h = c_1 + c_2 e^{-2x}$.
> 2. Split the forcing by superposition into $R_1 = 2x^3 + 1$ and $R_2 = \cos 4x$.
> 3. For $R_1 = 2x^3 + 1$: because $\lambda = 0$ is a single root ($1\in y_h$), multiply the cubic trial by $x$:
>    $$y_{p_1} = Ax^4 + Bx^3 + Cx^2 + Dx, \qquad y_{p_1}' = 4Ax^3 + 3Bx^2 + 2Cx + D, \qquad y_{p_1}'' = 12Ax^2 + 6Bx + 2C.$$
>    Substitute into $y'' + 2y' = 2x^3 + 1$:
>    $$8Ax^3 + (12A + 6B)x^2 + (6B + 4C)x + (2C + 2D) = 2x^3 + 1.$$
>    Solve top-down:
>    - $x^3$: $8A = 2 \implies A = \dfrac{1}{4}$;
>    - $x^2$: $12\!\left(\dfrac{1}{4}\right) + 6B = 0 \implies B = -\dfrac{1}{2}$;
>    - $x^1$: $6\!\left(-\dfrac{1}{2}\right) + 4C = 0 \implies C = \dfrac{3}{4}$;
>    - $x^0$: $2\!\left(\dfrac{3}{4}\right) + 2D = 1 \implies D = -\dfrac{1}{4}$.
>    Thus $y_{p_1} = \dfrac{1}{4}x^4 - \dfrac{1}{2}x^3 + \dfrac{3}{4}x^2 - \dfrac{1}{4}x$.
> 4. For $R_2 = \cos 4x$ ($\pm 4i$ not roots): try $y_{p_2} = E\cos 4x + F\sin 4x$ ($y_{p_2}' = -4E\sin 4x + 4F\cos 4x$, $y_{p_2}'' = -16E\cos 4x - 16F\sin 4x$):
>    $$(-16E + 8F)\cos 4x + (-8E - 16F)\sin 4x = \cos 4x.$$
>    From $-8E - 16F = 0$, $E = -2F$; then $-16(-2F) + 8F = 40F = 1 \implies F = \dfrac{1}{40}$, $E = -\dfrac{1}{20}$.
>    Thus $y_{p_2} = -\dfrac{1}{20}\cos 4x + \dfrac{1}{40}\sin 4x$.
> 5. Combine $y = y_h + y_{p_1} + y_{p_2}$:
>    $$y(x) = c_1 + c_2 e^{-2x} + \frac{1}{4}x^4 - \frac{1}{2}x^3 + \frac{3}{4}x^2 - \frac{1}{4}x - \frac{1}{20}\cos 4x + \frac{1}{40}\sin 4x.$$

> [!question]- Exercise (slide 18): (ii) Find the general solution of $y'' + 4y' + 3y = e^{-x}$.
> 1. Homogeneous ODE: $\lambda^2 + 4\lambda + 3 = (\lambda+1)(\lambda+3) = 0 \implies \lambda = -1, -3$, so $y_h = c_1 e^{-x} + c_2 e^{-3x}$.
> 2. Because $\lambda = -1$ is a **single** root, multiply $Ae^{-x}$ by $x$:
>    $$y_p = Axe^{-x}, \qquad y_p' = A(1-x)e^{-x}, \qquad y_p'' = A(x-2)e^{-x}.$$
> 3. Substitute into $y'' + 4y' + 3y = e^{-x}$:
>    $$A\big[(x - 2) + 4(1 - x) + 3x\big]e^{-x} = 2Ae^{-x} = e^{-x} \implies A = \frac{1}{2}.$$
> 4. General solution:
>    $$y(x) = c_1 e^{-x} + c_2 e^{-3x} + \frac{1}{2}x e^{-x}.$$

> [!question]- Exercise (slide 18): (iii) Find the general solution of $y'' + y = x\sin x$.
> 1. Homogeneous ODE: $\lambda^2 + 1 = 0 \implies \lambda = \pm i$, so $y_h = c_1\cos x + c_2\sin x$.
> 2. The naive trial $(Ax+B)\cos x + (Cx+D)\sin x$ overlaps $y_h$ ($\pm i$ are single roots). Multiply the entire group by $x$:
>    $$y_p = (Ax^2 + Bx)\cos x + (Cx^2 + Dx)\sin x.$$
> 3. Compute $y_p'$ and $y_p''$:
>    $$y_p' = \big[Cx^2 + (2A+D)x + B\big]\cos x + \big[-Ax^2 + (2C-B)x + D\big]\sin x,$$
>    $$y_p'' = \big[-Ax^2 + (4C-B)x + (2A+2D)\big]\cos x + \big[-Cx^2 + (-4A-D)x + (2C-2B)\big]\sin x.$$
> 4. Add $y_p'' + y_p$ (all $x^2$ and original $x$ terms in $y_p$ cancel):
>    $$(4Cx + 2A + 2D)\cos x + (-4Ax + 2C - 2B)\sin x = x\sin x.$$
> 5. Equate coefficients:
>    - $x\cos x$: $4C = 0 \implies C = 0$;
>    - $x\sin x$: $-4A = 1 \implies A = -\dfrac{1}{4}$;
>    - $\cos x$: $2A + 2D = 0 \implies D = -A = \dfrac{1}{4}$;
>    - $\sin x$: $2C - 2B = 0 \implies B = 0$.
> 6. General solution:
>    $$y(x) = c_1\cos x + c_2\sin x - \frac{1}{4}x^2\cos x + \frac{1}{4}x\sin x.$$

> [!question]- Exercise (slide 18): (iv) Find the general solution of $y'' + 2y' + y = 2e^x + 3e^{-x}$.
> 1. Homogeneous ODE: $\lambda^2 + 2\lambda + 1 = (\lambda+1)^2 = 0 \implies \lambda = -1$ (double root), so $y_h = (c_1 + c_2 x)e^{-x}$.
> 2. For $2e^x$ ($\lambda=1$ is not a root): try $y_{p_1} = Ae^x$:
>    $$(1 + 2 + 1)Ae^x = 4Ae^x = 2e^x \implies A = \frac{1}{2} \implies y_{p_1} = \frac{1}{2}e^x.$$
> 3. For $3e^{-x}$ ($\lambda=-1$ is a **double** root): multiply by $x^2$, so $y_{p_2} = Bx^2 e^{-x}$:
>    $$y_{p_2}' = B(2x - x^2)e^{-x}, \qquad y_{p_2}'' = B(2 - 4x + x^2)e^{-x}.$$
>    Substitute into $y'' + 2y' + y = 3e^{-x}$:
>    $$B\big[(2 - 4x + x^2) + 2(2x - x^2) + x^2\big]e^{-x} = 2Be^{-x} = 3e^{-x} \implies B = \frac{3}{2}.$$
> 4. General solution:
>    $$y(x) = (c_1 + c_2 x)e^{-x} + \frac{1}{2}e^x + \frac{3}{2}x^2 e^{-x}.$$

> [!question]- Check (slide 18): Convert the Euler ODE $x^2y'' + 3xy' + 2y = 0$ ($x>0$) into a constant-coefficient ODE in $z(t) = y(e^t)$ and find its characteristic roots.
> 1. Substitute $xy' = z'$ and $x^2y'' = z'' - z'$ into $x^2y'' + 3xy' + 2y = 0$:
>    $$(z'' - z') + 3z' + 2z = 0 \implies z'' + 2z' + 2z = 0.$$
> 2. Form the characteristic equation: $\lambda^2 + 2\lambda + 2 = (\lambda+1)^2 + 1 = 0$.
> 3. Solve for the roots: $\lambda = -1 \pm i$, giving $z(t) = e^{-t}(c_1\cos t + c_2\sin t) \implies y(x) = x^{-1}\big(c_1\cos(\ln x) + c_2\sin(\ln x)\big)$.

### Slide 19 · Euler's equation via $x=e^t$ (example)
![[math501_lecture_02_math501_chapter_2_p019.jpg]]
- **Back-substitution dictionary:** Once you solve $z''+(A-1)z'+Bz=0$ in $t$, convert back using $t=\ln x$ and $e^{\lambda t}=(e^t)^\lambda = x^\lambda$ **before** applying initial conditions given at $x_0>0$ (or equivalently convert $y(x_0), y'(x_0)$ via $z(t_0)=y(x_0)$ and $z'(t_0)=x_0y'(x_0)$ at $t_0=\ln x_0$).
- **Why Method 1 is worth knowing:** Even if you prefer the shortcut $y=x^\lambda$ on exams, Method 1 explains *why* repeated roots gain $\ln x$ and complex roots gain $\cos(\beta\ln x)$—and it also handles non-homogeneous Euler equations via undetermined coefficients in $t$!

> [!question]- Check (slide 19): Solve $x^2y''-xy'-3y=0$, $y(1)=3$, $y'(1)=1$ ($x>0$) via $x=e^t$.
> 1. Here $A=-1, B=-3$; substituting $x=e^t$ ($x^2y''=z''-z'$, $xy'=z'$) gives:
>    $$z'' + (-1 - 1)z' - 3z = 0 \implies z'' - 2z' - 3z = 0.$$
> 2. Characteristic equation: $\lambda^2 - 2\lambda - 3 = (\lambda-3)(\lambda+1) = 0 \implies \lambda = 3, -1$.
> 3. Solve in $t$ and map back via $e^{\lambda t} = x^\lambda$:
>    $$z(t) = c_1 e^{3t} + c_2 e^{-t} \implies y(x) = c_1 x^3 + c_2 x^{-1}, \qquad y'(x) = 3c_1 x^2 - c_2 x^{-2}.$$
> 4. Apply $y(1)=3$ and $y'(1)=1$:
>    $$c_1 + c_2 = 3, \qquad 3c_1 - c_2 = 1.$$
>    Adding gives $4c_1 = 4 \implies c_1 = 1$, so $c_2 = 2$.
> - **Answer:** $y(x) = x^3 + \dfrac{2}{x}$ ($x > 0$).

### Slide 20 · Euler Method 2 ($y=x^\lambda$) and distinct real roots
![[math501_lecture_02_math501_chapter_2_p020.jpg]]
- **Why $y=x^\lambda$ works directly:** Differentiating $x^\lambda$ drops the exponent by $1$ each time, and multiplying by $x$ and $x^2$ restores $x^\lambda$ in every term: $x^2y'' = \lambda(\lambda-1)x^\lambda$ and $xy' = \lambda x^\lambda$.
- **Factoring out $x^\lambda > 0$:** Dividing by $x^\lambda$ leaves the auxiliary quadratic $\lambda(\lambda-1) + A\lambda + B = \lambda^2 + (A-1)\lambda + B = 0$ immediately—no change of variables needed.
- **Distinct real roots:** Two distinct roots $\lambda_1 \neq \lambda_2$ directly yield the basis $\{x^{\lambda_1}, x^{\lambda_2}\}$ on $x>0$.

> [!warning] Watch out
> - Divide first so the coefficient of $x^2y''$ is **1**.
> - The middle coefficient is **$(A-1)$**, not $A$.

> [!question]- Check (slide 20): Solve $2x^2y''+3xy'-y=0$, $y(1)=3$, $y'(1)=0$ ($x>0$) using $y=x^\lambda$.
> 1. Substitute $y = x^\lambda$ directly (or divide by $2$ first so $A=\tfrac32, B=-\tfrac12$):
>    $$2\lambda(\lambda - 1) + 3\lambda - 1 = 2\lambda^2 + \lambda - 1 = (2\lambda - 1)(\lambda + 1) = 0 \implies \lambda_1 = \frac{1}{2},\ \lambda_2 = -1.$$
> 2. Write the general solution and derivative on $x>0$:
>    $$y = c_1 x^{1/2} + c_2 x^{-1}, \qquad y' = \frac{1}{2}c_1 x^{-1/2} - c_2 x^{-2}.$$
> 3. Apply $y(1)=3$ and $y'(1)=0$:
>    $$c_1 + c_2 = 3, \qquad \frac{1}{2}c_1 - c_2 = 0.$$
> 4. Add the two equations: $\dfrac{3}{2}c_1 = 3 \implies c_1 = 2$, hence $c_2 = 1$.
> - **Answer:** $y(x) = 2\sqrt{x} + \dfrac{1}{x}$ ($x > 0$).

### Slide 21 · Repeated and complex roots in Euler's equation
![[math501_lecture_02_math501_chapter_2_p021.jpg]]
- **Where $\ln x$ comes from (missing on slide 21):** Method 1's substitution $t=\ln x$ translates every constant-coefficient solution automatically: a repeated root's $te^{\gamma t}$ becomes $x^\gamma \ln x$, and a complex pair's $e^{\alpha t}\cos\beta t, e^{\alpha t}\sin\beta t$ become $x^\alpha\cos(\beta\ln x), x^\alpha\sin(\beta\ln x)$.
- **Differentiation care for IVPs:** When computing $y'$ for a repeated root, apply the product rule to $x^\gamma\ln x$: $(x^\gamma\ln x)' = \gamma x^{\gamma-1}\ln x + x^{\gamma-1} = x^{\gamma-1}(1+\gamma\ln x)$. Evaluating at $x=1$ kills every $\ln 1 = 0$ term cleanly.

> [!warning] Watch out
> For a repeated root $\gamma$, the second solution gets **$\ln x$** ($x^\gamma\ln x$), **not** an extra factor of $x$.

> [!question]- Check (slide 21): Solve $x^2y''+5xy'+4y=0$, $y(1)=1$, $y'(1)=1$ ($x>0$).
> 1. Auxiliary equation ($A=5, B=4$):
>    $$\lambda^2 + (5-1)\lambda + 4 = \lambda^2 + 4\lambda + 4 = (\lambda + 2)^2 = 0 \implies \lambda = -2 \text{ (repeated)}.$$
> 2. Write the general solution and differentiate using the product rule:
>    $$y = c_1 x^{-2} + c_2 x^{-2}\ln x, \qquad y' = -2c_1 x^{-3} + c_2 x^{-3}(1 - 2\ln x).$$
> 3. Apply initial conditions at $x = 1$ (where $\ln 1 = 0$):
>    $$y(1) = c_1 = 1, \qquad y'(1) = -2c_1 + c_2 = 1 \implies -2 + c_2 = 1 \implies c_2 = 3.$$
> - **Answer:** $y(x) = \dfrac{1 + 3\ln x}{x^2}$ ($x > 0$).

### Slide 22 · Euler's equation: complex-root example
![[math501_lecture_02_math501_chapter_2_p022.jpg]]
- **Differentiating $\cos(\beta\ln x)$ and $\sin(\beta\ln x)$:** Combine the product rule with the chain rule $\dfrac{d}{dx}(\beta\ln x)=\dfrac{\beta}{x}$:
  $$\big[x^\alpha\cos(\beta\ln x)\big]' = x^{\alpha-1}\big[\alpha\cos(\beta\ln x)-\beta\sin(\beta\ln x)\big].$$
- **Clean evaluation at $x=1$:** Because $\ln 1 = 0$ gives $\cos 0 = 1$ and $\sin 0 = 0$, the initial conditions at $x=1$ always simplify to $y(1)=c_1$ and $y'(1)=\alpha c_1+\beta c_2$—identical in form to constant-coefficient IVPs at $x=0$!

> [!question]- Check (slide 22): Solve $x^2y''+3xy'+5y=0$, $y(1)=2$, $y'(1)=4$ ($x>0$).
> 1. Auxiliary equation ($A=3, B=5$):
>    $$\lambda^2 + (3-1)\lambda + 5 = \lambda^2 + 2\lambda + 5 = (\lambda+1)^2 + 4 = 0 \implies \lambda = -1 \pm 2i \quad (\alpha=-1,\ \beta=2).$$
> 2. Write the general solution on $x>0$:
>    $$y(x) = x^{-1}\big(c_1\cos(2\ln x) + c_2\sin(2\ln x)\big).$$
> 3. Differentiate via the product and chain rules:
>    $$y'(x) = x^{-2}\big[(-c_1 + 2c_2)\cos(2\ln x) + (-2c_1 - c_2)\sin(2\ln x)\big].$$
> 4. Evaluate at $x=1$ ($\ln 1 = 0$, $\cos 0 = 1$, $\sin 0 = 0$):
>    $$y(1) = c_1 = 2, \qquad y'(1) = -c_1 + 2c_2 = 4 \implies -2 + 2c_2 = 4 \implies c_2 = 3.$$
> - **Answer:** $y(x) = \dfrac{2\cos(2\ln x) + 3\sin(2\ln x)}{x}$ ($x > 0$).

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Linear independence | $\sum c_jf_j=0$ on $J\implies$ all $c_j=0$ |
| Wronskian | $\det[f_j^{(i)}]$; $W(x_0)\neq 0$ at one point $\implies$ independent |
| Basis | Two independent solutions of homogeneous 2nd-order ODE |
| Characteristic equation | $\lambda^2+a\lambda+b=0$ for $y''+ay'+by=0$ |
| Repeated root $\lambda$ | $y=c_1e^{\lambda x}+c_2xe^{\lambda x}$ |
| Complex roots $\alpha\pm i\beta$ | $y=e^{\alpha x}(c_1\cos\beta x+c_2\sin\beta x)$ |
| Non-homogeneous | $y=y_h+y_p$ |
| Variation of parameters | $u_1=-\int\frac{y_2R}{W}\,dx$, $u_2=\int\frac{y_1R}{W}\,dx$, $y_p=u_1y_1+u_2y_2$ |
| Modification rule | Multiply trial $y_p$ by $x$ (single root) or $x^2$ (double root) |
| Euler's equation | $x^2y''+Axy'+By=0\implies \lambda^2+(A-1)\lambda+B=0$ ($x>0$) |

## Check yourself
> [!question]- 1. Are $\sin x$, $\cos x$, $x$ linearly independent on $\mathbb R$?
> 1. Form the Wronskian:
>    $$W(x) = \begin{vmatrix} \sin x & \cos x & x \\ \cos x & -\sin x & 1 \\ -\sin x & -\cos x & 0 \end{vmatrix}.$$
> 2. Expand along column 3: $W(x) = x(-\cos^2x - \sin^2x) - 1(-\sin x\cos x + \sin x\cos x) = -x$.
> 3. At $x_0 = 1$, $W(1) = -1 \neq 0$, so the three functions are **linearly independent** on $\mathbb{R}$.

> [!question]- 2. Solve $y''+6y'+9y=0$.
> 1. Characteristic equation: $\lambda^2 + 6\lambda + 9 = (\lambda + 3)^2 = 0$.
> 2. Repeated real root $\lambda = -3$ (multiplicity 2) gives the basis $\{e^{-3x}, xe^{-3x}\}$.
> - **Answer:** $y(x) = (c_1 + c_2 x)e^{-3x}$.

> [!question]- 3. Find the general solution of $y'''-y''+y'-y=0$.
> 1. Factor the characteristic polynomial by grouping:
>    $$\lambda^3 - \lambda^2 + \lambda - 1 = \lambda^2(\lambda - 1) + (\lambda - 1) = (\lambda - 1)(\lambda^2 + 1) = 0.$$
> 2. Roots are $\lambda = 1$ and $\lambda = \pm i$, yielding the three basis functions $\{e^x, \cos x, \sin x\}$.
> - **Answer:** $y(x) = c_1 e^x + c_2\cos x + c_3\sin x$.

> [!question]- 4. Find the general solution of $y''+4y'+3y=e^{-x}$.
> 1. Homogeneous ODE: $(\lambda+1)(\lambda+3) = 0 \implies y_h = c_1 e^{-x} + c_2 e^{-3x}$.
> 2. Because $\lambda = -1$ is a simple root, modify the trial to $y_p = Axe^{-x}$ ($y_p' = A(1-x)e^{-x}$, $y_p'' = A(x-2)e^{-x}$).
> 3. Substitute: $A[(x-2) + 4(1-x) + 3x]e^{-x} = 2Ae^{-x} = e^{-x} \implies A = \tfrac12$.
> - **Answer:** $y(x) = c_1 e^{-x} + c_2 e^{-3x} + \dfrac{1}{2}xe^{-x}$.

> [!question]- 5. Find the general solution of $y''+2y'+y=2e^x+3e^{-x}$.
> 1. Homogeneous ODE: $(\lambda+1)^2 = 0 \implies y_h = (c_1 + c_2 x)e^{-x}$ (double root $\lambda = -1$).
> 2. For $2e^x$: $y_{p_1} = Ae^x \implies 4Ae^x = 2e^x \implies A = \tfrac12$, so $y_{p_1} = \tfrac12 e^x$.
> 3. For $3e^{-x}$ (double-root overlap): $y_{p_2} = Bx^2 e^{-x} \implies y_{p_2}'' + 2y_{p_2}' + y_{p_2} = 2Be^{-x} = 3e^{-x} \implies B = \tfrac32$, so $y_{p_2} = \tfrac32 x^2 e^{-x}$.
> - **Answer:** $y(x) = (c_1 + c_2 x)e^{-x} + \dfrac{1}{2}e^x + \dfrac{3}{2}x^2 e^{-x}$.

> [!question]- 6. Solve $x^2y''-3xy'+4y=0$, $y(1)=1$, $y'(1)=0$ ($x>0$).
> 1. Auxiliary equation ($A=-3, B=4$): $\lambda^2 + (-3-1)\lambda + 4 = \lambda^2 - 4\lambda + 4 = (\lambda - 2)^2 = 0$ (double root $\lambda = 2$).
> 2. General solution and derivative: $y = c_1 x^2 + c_2 x^2\ln x$, $y' = 2c_1 x + c_2 x(1 + 2\ln x)$.
> 3. Apply $y(1)=1$ and $y'(1)=0$: $c_1 = 1$, and $2(1) + c_2 = 0 \implies c_2 = -2$.
> - **Answer:** $y(x) = x^2 - 2x^2\ln x$ ($x > 0$).

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L01 - First order differential equations]]. Next: [[MATH501 L03 - The Laplace transform]]
- Full step-by-step notes (PDF): [MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_02/MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_02/MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf`
- Original chapter notes (PDF): [Math501 Chapter 2.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_02/Math501%20Chapter%202.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_02/Math501 Chapter 2.pdf`
- Quiz: [[MATH501 L02 - Higher order linear ODEs - quiz]]

Slides not embedded: none.
