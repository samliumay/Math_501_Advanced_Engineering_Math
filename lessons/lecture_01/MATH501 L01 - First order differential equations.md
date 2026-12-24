---
course: MATH 501 Advanced Engineering Mathematics
lecture: 1
title: First order differential equations
tags: [math501, lecture]
slides: lectures/lecture_01/Math501 Chapter 1.pdf
full_notes: lecture_notes/lecture_01/MATH501_Lecture_01_First_Order_ODEs.pdf
---
# MATH 501 · Lecture 1 · First order differential equations

> [!tip] Final Exam Scope & Study Budget (Umay)
> Post-midterm final focuses on **Ch. 3–8** (Laplace, Series, Matrices, Eigenvalues, ODE Systems, PDE). Keep L01–L02 strictly as a **≤20–30 min reference** only if an ODE step needs refreshing.

> [!summary] In short
> - An ODE has one independent variable; its **order** is the highest derivative; it is **linear** when $y, y', \dots$ appear only to power 1 with coefficients in $x$.
> - A general solution of an $n$-th order ODE has $n$ arbitrary constants; $n$ initial conditions at one point $x_0$ fix them.
> - Six solvable first-order types: separable, linear, homogeneous ($y'=g(y/x)$), $y'=F(Ax+By+C)$, exact, Bernoulli, plus Riccati when one solution $\phi$ is known.
> - Every substitution reduces the equation to either a separable or a linear ODE.
> - Whenever you divide by an expression in $y$, test the excluded zero/constant solutions separately.

## 1. What is a differential equation? (slides 2–3)

### Slide 2 · ODEs, PDEs, and order
![[math501_lecture_01_math501_chapter_1_p002.jpg]]
- **ODE vs. PDE:** Count the independent variables. A single independent variable (such as $x$ or $t$) produces ordinary derivatives and an **ODE**; two or more independent variables (such as $x$ and $t$) produce partial derivatives and a **PDE**.
- **Order vs. degree:** The **order** is the highest derivative present, never an exponent applied to a derivative—so $(y')^4$ is still first order, while $y'''$ is third order.
- **Unknown function required:** A true differential equation constrains an unknown function $y(x)$. An identity like $\dfrac{d}{dx}(\sin x)=\cos x$ contains no unknown function to solve for and is not a differential equation.

> [!question]- Check (slide 2): Classify as ODE, PDE, or neither, and give the order: (a) $\dfrac{d^2\theta}{dt^2}+\dfrac gL\sin\theta=0$, (b) $\dfrac{\partial u}{\partial t}=k\,\dfrac{\partial^2u}{\partial x^2}$, (c) $(y''')^2+x\,(y')^5=e^x$, (d) $\dfrac{d}{dx}\sin x=\cos x$.
> - (a) The unknown is $\theta(t)$ with one independent variable $t$, and the highest derivative is $\theta''$: **ODE, order 2**.
> - (b) The unknown is $u(x,t)$ with two independent variables $x,t$, and the highest derivative is $\partial^2 u/\partial x^2$: **PDE, order 2**.
> - (c) The unknown is $y(x)$ with one independent variable $x$; exponents $2$ and $5$ raise degree, not order, so the highest derivative is $y'''$: **ODE, order 3**.
> - (d) There is no unknown function—this holds identically for all $x$: **neither** (an identity).

### Slide 3 · Linearity, homogeneity, and verifying a solution
![[math501_lecture_01_math501_chapter_1_p003.jpg]]
- **Linearity test:** Rewrite the ODE in the form $a_n(x)y^{(n)}+\dots+a_1(x)y'+a_0(x)y=b(x)$. Every derivative of $y$ (including $y$ itself) must appear only to power $1$ with coefficients depending solely on $x$; products like $yy'$ or nonlinear compositions like $e^y$ or $\sin y$ immediately make it nonlinear.
- **Homogeneity (for linear ODEs):** Collect all terms containing $y,y',\dots,y^{(n)}$ on the left and pure-$x$ terms on the right; the linear ODE is **homogeneous** iff $b(x)\equiv 0$.
- **Verifying a solution:** Compute the needed derivatives of the candidate $\phi(x)$ on its stated interval $I$, substitute into the LHS, and simplify to verify it equals the RHS identically—e.g. for $\phi(x)=x^{-3/2}$ in $4x^2y''+12xy'+3y=0$ ($x>0$), $\phi'=-\tfrac32x^{-5/2}$ and $\phi''=\tfrac{15}{4}x^{-7/2}$ give $(15-18+3)x^{-3/2}=0$.

> [!warning] Watch out
> - Row 6 on slide 3: $y^{(5)}+\sin^4(2x)\,y^{(9)}+3\cos x=0$ has **order 9** (not 5) and $b(x)=-3\cos x$, so it is **non-homogeneous**.
> - Here "homogeneous" applies only to linear ODEs; section 5 uses the word with a different meaning.

> [!question]- Check (slide 3): Give order, linearity, and (if linear) homogeneity: (a) $x^3y'''-(\cos x)y'+y=0$, (b) $y\,y'+x=0$, (c) $y''+e^y=x$, (d) $(1+x^2)y''+\dfrac yx=\ln x$. Also verify $\phi(x)=x^2\ln x$ solves $x^2y''-3xy'+4y=0$ ($x>0$).
> - (a) Highest derivative $y'''$; coefficients $x^3, -\cos x, 1$ depend only on $x$, and $b(x)\equiv 0$: **order 3, linear, homogeneous**.
> - (b) Contains the product $y\,y'$ of the unknown and its derivative: **order 1, nonlinear**.
> - (c) Contains $y$ inside the nonlinear exponential $e^y$: **order 2, nonlinear**.
> - (d) Highest derivative $y''$; coefficients $1+x^2$ and $1/x$ depend only on $x$, while $b(x)=\ln x\not\equiv 0$: **order 2, linear, non-homogeneous**.
> - Verification of $\phi(x)=x^2\ln x$ on $x>0$:
>   1. First derivative: $\phi'(x) = 2x\ln x + x^2\cdot\dfrac{1}{x} = 2x\ln x + x$.
>   2. Second derivative: $\phi''(x) = 2\ln x + 2x\cdot\dfrac{1}{x} + 1 = 2\ln x + 3$.
>   3. Substitute into the LHS:
>      $$x^2(2\ln x + 3) - 3x(2x\ln x + x) + 4(x^2\ln x) = (2 - 6 + 4)x^2\ln x + (3 - 3)x^2 = 0.$$
>   Hence $\phi(x)=x^2\ln x$ solves the ODE on $(0,\infty)$.

## 2. General solution, IVP, existence and uniqueness (slides 4–5)

### Slide 4 · General solution, particular solution, and IVP
![[math501_lecture_01_math501_chapter_1_p004.jpg]]
- **Why $n$ constants appear:** Roughly speaking, solving an $n$-th order ODE undoes $n$ differentiations, introducing $n$ independent arbitrary constants $c_1,\dots,c_n$ in the **general solution**. Fixing those constants picks a single **particular solution**.
- **Initial value problem (IVP):** Prescribing $y(x_0), y'(x_0), \dots, y^{(n-1)}(x_0)$ all at the same base point $x_0$ gives $n$ algebraic equations for $c_1,\dots,c_n$.
- **Direct-integration workflow:** When $y^{(n)}=f(x)$ depends only on $x$, integrate $n$ times in sequence (adding a new constant after each integration), then plug in the initial conditions from highest derivative down—e.g. $y''=e^{2x}+1$ with $y(1)=0, y'(1)=2$ integrates to $y'=\tfrac12e^{2x}+x+c_1$ and $y=\tfrac14e^{2x}+\tfrac{x^2}{2}+c_1x+c_2$, giving $c_1=1-\tfrac12e^2$ and $c_2=\tfrac14e^2-\tfrac32$.

> [!question]- Exercise (slide 4): Find the general solution of the differential equation $\dfrac{d^3y}{dx^3} = e^{-x}$.
> Integrate both sides three times with respect to $x$, introducing one arbitrary constant at each step:
> 1. First integration:
>    $$y'' = \int e^{-x}\,dx = -e^{-x} + c_1.$$
> 2. Second integration:
>    $$y' = \int \left(-e^{-x} + c_1\right)dx = e^{-x} + c_1 x + c_2.$$
> 3. Third integration:
>    $$y = \int \left(e^{-x} + c_1 x + c_2\right)dx = -e^{-x} + \frac{c_1}{2}x^2 + c_2 x + c_3.$$
> 4. Relabel the three independent constants $k_1 = c_1/2$, $k_2 = c_2$, $k_3 = c_3$:
>    $$y(x) = -e^{-x} + k_1 x^2 + k_2 x + k_3 \quad (k_1, k_2, k_3 \in \mathbb{R}).$$

> [!question]- Check (slide 4): Find the general solution of $y''=12x^2-4\sin 2x$ and solve the IVP $y(0)=1$, $y'(0)=3$.
> 1. Integrate once to obtain $y'$:
>    $$y'(x) = \int (12x^2 - 4\sin 2x)\,dx = 4x^3 + 2\cos 2x + c_1.$$
> 2. Integrate a second time to obtain the general solution:
>    $$y(x) = \int (4x^3 + 2\cos 2x + c_1)\,dx = x^4 + \sin 2x + c_1 x + c_2.$$
> 3. Apply $y'(0) = 3$: $4(0)^3 + 2\cos 0 + c_1 = 2 + c_1 = 3 \implies c_1 = 1$.
> 4. Apply $y(0) = 1$: $0^4 + \sin 0 + 1(0) + c_2 = c_2 = 1$.
> - **Answer:** $y(x) = x^4 + \sin 2x + x + 1$.

### Slide 5 · Existence and uniqueness theorem (and start of separable ODEs)
![[math501_lecture_01_math501_chapter_1_p005.jpg]]
- **Practical checklist for $y'=f(x,y)$, $y(x_0)=y_0$:** First compute $\partial f/\partial y$, then list every point where either $f$ or $\partial f/\partial y$ fails to be continuous (such as division by zero, negative roots, or $\ln(\le 0)$). If $(x_0,y_0)$ stays strictly away from those bad curves, you can draw an open rectangle $R=(a,b)\times(c,d)\ni(x_0,y_0)$ avoiding them and guarantee a unique local solution.
- **Intuition:** Continuity of $f$ ensures at least one curve matches the slope field (existence), while continuity of $\partial f/\partial y$ keeps nearby slopes from separating infinitely fast so two solution curves cannot branch from the same point (uniqueness).
- On slide 5, $f=x^2+x/y$ and $\partial f/\partial y=-x/y^2$ break only on $y=0$, so $R=(0,2)\times(2,4)$ works around $(1,3)$. Section 1.2 (separable ODEs) begins at the bottom of the slide.

> [!warning] Watch out
> The theorem is **local** (on some $(x_0-h,x_0+h)$) and **one-directional**: if hypotheses fail, there may be one, many, or no solutions—e.g. $y'=3y^{2/3}$, $y(0)=0$ has both $y\equiv 0$ and $y=x^3$.

> [!question]- Check (slide 5): For $y'=x\,y^{1/3}$, does existence and uniqueness apply at (a) $y(2)=1$, (b) $y(0)=0$? Also solve $y'=\dfrac{e^x}{2y}$, $y(0)=-3$ explicitly.
> 1. Compute $f$ and $\partial f/\partial y$: $f(x,y)=xy^{1/3}$ is continuous on all of $\mathbb{R}^2$, whereas $\dfrac{\partial f}{\partial y}=\dfrac{x}{3y^{2/3}}$ is undefined on the line $y=0$.
> 2. (a) At $(2,1)$: choose $R=(1,3)\times(\tfrac12,2)$, which contains $(2,1)$ and stays strictly above $y=0$. Both $f$ and $\partial f/\partial y$ are continuous on $R$, so **yes**, a unique local solution exists.
> 3. (b) At $(0,0)$: every open rectangle containing $(0,0)$ intersects the line $y=0$, so the theorem **does not apply**. Indeed, both $y\equiv 0$ and $y=\pm\dfrac{\lvert x\rvert^3}{3\sqrt3}$ satisfy the IVP.
> 4. Separable IVP $y'=\dfrac{e^x}{2y}$, $y(0)=-3$:
>    - Separate and integrate: $2y\,dy = e^x\,dx \implies y^2 = e^x + c$.
>    - Plug in $y(0)=-3$: $(-3)^2 = e^0 + c \implies 9 = 1 + c \implies c = 8$.
>    - Since $y(0)=-3<0$, pick the negative square root: $y(x) = -\sqrt{e^x + 8}$.

## 3. Separable equations (slide 6)

### Slide 6 · Separable ODEs and excluded constant solutions
![[math501_lecture_01_math501_chapter_1_p006.jpg]]
- **Why separation works:** Writing $\dfrac{1}{g(y)}\dfrac{dy}{dx}=f(x)$ lets you integrate both sides with respect to $x$; by the chain rule, $\int \dfrac{1}{g(y)}\dfrac{dy}{dx}\,dx = \int \dfrac{dy}{g(y)}$, so the differential notation $\dfrac{dy}{g(y)}=f(x)\,dx$ is exact shorthand for substitution.
- **One constant only:** Adding $+c_1$ on the left and $+c_2$ on the right collapses into a single constant $c=c_2-c_1$, so place $+c$ on one side only.
- **Explicit vs. implicit:** Solve algebraically for $y(x)$ whenever possible (explicit); when $y$ is trapped inside polynomials or transcendental terms, leave the integrated relation $G(y)=F(x)+c$ (implicit).

> [!warning] Watch out
> Dividing by $g(y)$ assumes $g(y)\neq 0$. Every root $y_0$ of $g(y_0)=0$ gives a constant solution $y\equiv y_0$ that may be missing from the $c$-family (e.g. $y\equiv 0$ in $y'=y^2e^{-x}$).

> [!question]- Check (slide 6): Find all solutions of $y'=2x(y-1)^2$, then give the solutions for $y(0)=2$ and $y(0)=1$.
> 1. Check the excluded zero of $g(y)=(y-1)^2$: $y \equiv 1$ satisfies $0 = 2x(0)^2$, so $y\equiv 1$ is a constant solution.
> 2. For $y \neq 1$, separate variables and integrate:
>    $$\frac{dy}{(y-1)^2} = 2x\,dx \implies -\frac{1}{y-1} = x^2 + c \implies y - 1 = -\frac{1}{x^2+c} \implies y = 1 - \frac{1}{x^2+c}.$$
>    Notice no finite $c$ yields $y\equiv 1$, so all solutions are $y = 1 - \dfrac{1}{x^2+c}$ together with $y\equiv 1$.
> 3. IVP $y(0)=2$: $2 = 1 - \dfrac{1}{0+c} \implies c = -1$, giving $y(x) = 1 + \dfrac{1}{1-x^2}$ on $(-1,1)$ (the maximal interval containing $x_0=0$).
> 4. IVP $y(0)=1$: matches the constant solution directly, so $y(x) \equiv 1$ for all $x\in\mathbb{R}$.

## 4. First order linear equations (slides 7–8)

### Slide 7 · Standard form and integrating factor
![[math501_lecture_01_math501_chapter_1_p007.jpg]]
- **Why the integrating factor works:** Multiplying standard form $y'+p(x)y=q(x)$ by $\mu(x)$ turns the LHS into $\mu y' + \mu p y$. We want this to equal the product-rule derivative $(\mu y)' = \mu y' + \mu' y$, which requires $\mu' = p\mu$—a separable ODE solved by $\mu(x)=e^{\int p(x)\,dx}$.
- **Omitting $+c$ in $\mu$:** Adding a constant inside $\int p\,dx$ merely multiplies $\mu(x)$ by a nonzero factor $e^k$, which multiplies both sides of $(\mu y)'=\mu q$ and cancels out when you divide by $\mu$.
- The top of slide 7 contains the two §1.2 separable exercises solved below before introducing first-order linear ODEs.

> [!warning] Watch out
> Always divide by the coefficient of $y'$ to reach standard form **before** computing $\mu$. Add the integration constant $c$ only after integrating $\mu q$.

> [!question]- Exercise (slide 7): Ex. 1 — Find the solution of the initial value problem $y' = \dfrac{3x^2}{3y^2-4}$, $y(1) = 0$.
> 1. Separate variables by multiplying by $(3y^2-4)\,dx$:
>    $$(3y^2 - 4)\,dy = 3x^2\,dx.$$
> 2. Integrate both sides:
>    $$\int (3y^2 - 4)\,dy = \int 3x^2\,dx \implies y^3 - 4y = x^3 + c.$$
> 3. Apply the initial condition $y(1) = 0$:
>    $$0^3 - 4(0) = 1^3 + c \implies 0 = 1 + c \implies c = -1.$$
> 4. Substitute $c = -1$ to get the implicit IVP solution (since $3y^2-4 = -4 \neq 0$ at $y=0$, this defines a unique smooth curve near $(1,0)$):
>    $$y^3 - 4y = x^3 - 1.$$

> [!question]- Exercise (slide 7): Ex. 2 — Find the general solution of the differential equation $\dfrac{dy}{dx} = \dfrac{-y}{x-3}$.
> 1. Test the excluded zero of $g(y)=-y$: $y \equiv 0$ satisfies $0 = 0$, so $y\equiv 0$ is a valid constant solution.
> 2. For $y \neq 0$ and $x \neq 3$, separate variables:
>    $$\frac{dy}{y} = -\frac{dx}{x-3}.$$
> 3. Integrate both sides:
>    $$\ln\lvert y\rvert = -\ln\lvert x-3\rvert + c_1 = \ln\left\lvert\frac{1}{x-3}\right\rvert + c_1.$$
> 4. Exponentiate and drop absolute values by letting $C = \pm e^{c_1} \neq 0$:
>    $$\lvert y\rvert = \frac{e^{c_1}}{\lvert x-3\rvert} \implies y = \frac{C}{x-3}.$$
> 5. Allowing $C = 0$ absorbs the constant solution $y\equiv 0$, so the complete general solution on $x \neq 3$ is:
>    $$y(x) = \frac{C}{x-3} \quad (C \in \mathbb{R}).$$

> [!question]- Check (slide 7): Solve $xy'+3y=x^2$ ($x>0$) via an integrating factor. What changes if you use $5\mu$?
> 1. Divide by $x$ ($x>0$) to reach standard form: $y' + \dfrac{3}{x}y = x$, so $p(x)=\dfrac{3}{x}$ and $q(x)=x$.
> 2. Compute the integrating factor: $\mu(x) = e^{\int \frac{3}{x}\,dx} = e^{3\ln x} = x^3$.
> 3. Multiply through and collapse the LHS as a product derivative:
>    $$(x^3 y)' = x^3 \cdot x = x^4.$$
> 4. Integrate and divide by $x^3$:
>    $$x^3 y = \frac{x^5}{5} + c \implies y(x) = \frac{x^2}{5} + \frac{c}{x^3}.$$
> 5. Using $5\mu = 5x^3$ gives $(5x^3y)' = 5x^4 \implies 5x^3 y = x^5 + c_1 \implies y = \dfrac{x^2}{5} + \dfrac{c_1/5}{x^3}$, which is the exact same family with $c = c_1/5$.

### Slide 8 · Linear ODE examples and IVPs
![[math501_lecture_01_math501_chapter_1_p008.jpg]]
- **Never pull $c$ outside $\mu^{-1}$:** After integrating $(\mu y)'=\mu q$ to $\mu(x)y = \int \mu(x)q(x)\,dx + c$, dividing by $\mu(x)$ yields $y = \mu(x)^{-1}\int \mu q\,dx + c\,\mu(x)^{-1}$. The arbitrary constant always multiplies the homogeneous solution $\mu(x)^{-1}$.
- **Fixing $c$ early:** For an IVP, it is often cleaner to plug $(x_0,y_0)$ directly into $\mu(x)y = \int \mu q\,dx + c$ before dividing by $\mu(x)$, avoiding messy fractions.
- **Domain of validity:** If standard form divides by $x$ or $t$, restrict the IVP solution to the connected interval ($x>0$ or $x<0$) containing $x_0$, and solve the three §1.3 exercises at the bottom of the slide.

> [!question]- Exercise (slide 8): Ex. 1 — Find the general solution of the differential equation $y' - 2y = 3e^x$.
> 1. Already in standard linear form with $p(x) = -2$ and $q(x) = 3e^x$.
> 2. Compute the integrating factor:
>    $$\mu(x) = e^{\int (-2)\,dx} = e^{-2x}.$$
> 3. Multiply both sides by $e^{-2x}$ so the LHS becomes a derivative:
>    $$(e^{-2x}y)' = 3e^x \cdot e^{-2x} = 3e^{-x}.$$
> 4. Integrate with respect to $x$:
>    $$e^{-2x}y = \int 3e^{-x}\,dx = -3e^{-x} + c.$$
> 5. Multiply by $e^{2x}$ to isolate $y$:
>    $$y(x) = -3e^x + c e^{2x} \quad (c \in \mathbb{R}).$$

> [!question]- Exercise (slide 8): Ex. 2 — Find the solution of the initial value problem $y' + \dfrac{2y}{x} = \dfrac{\cos x}{x^2}$, $y(\pi) = 0$.
> 1. Work on $x > 0$ (the interval containing $x_0 = \pi$). Standard linear form gives $p(x) = \dfrac{2}{x}$ and $q(x) = \dfrac{\cos x}{x^2}$.
> 2. Compute the integrating factor:
>    $$\mu(x) = e^{\int \frac{2}{x}\,dx} = e^{2\ln x} = x^2.$$
> 3. Multiply through and collapse the LHS:
>    $$(x^2 y)' = x^2 \cdot \frac{\cos x}{x^2} = \cos x.$$
> 4. Integrate both sides:
>    $$x^2 y = \int \cos x\,dx = \sin x + c.$$
> 5. Apply $y(\pi) = 0$: $\pi^2(0) = \sin\pi + c \implies 0 = 0 + c \implies c = 0$.
> 6. Divide by $x^2$:
>    $$y(x) = \frac{\sin x}{x^2} \quad (x > 0).$$

> [!question]- Exercise (slide 8): Ex. 3 — Solve the IVP $ty' + (t+1)y = 2te^{-t}$, $y(1) = a$, where $a$ is a fixed real number.
> 1. Work on $t > 0$ (containing $t_0 = 1$) and divide by $t$ to reach standard form:
>    $$y' + \left(1 + \frac{1}{t}\right)y = 2e^{-t}.$$
> 2. Compute the integrating factor:
>    $$\mu(t) = e^{\int \left(1 + \frac{1}{t}\right)dt} = e^{t + \ln t} = t e^t.$$
> 3. Multiply through and collapse the LHS:
>    $$(t e^t y)' = t e^t \cdot 2e^{-t} = 2t.$$
> 4. Integrate both sides:
>    $$t e^t y = \int 2t\,dt = t^2 + c.$$
> 5. Apply $y(1) = a$: $1\cdot e^1 \cdot a = 1^2 + c \implies c = ae - 1$.
> 6. Divide by $te^t$:
>    $$y(t) = \left(t + \frac{ae - 1}{t}\right)e^{-t} \quad (t > 0).$$

> [!question]- Check (slide 8): Solve the IVP $y'-\dfrac{y}{x}=x\,e^x$, $y(1)=0$ ($x>0$).
> 1. Standard form gives $p(x) = -\dfrac{1}{x}$ and $q(x) = xe^x$ on $x>0$.
> 2. Integrating factor: $\mu(x) = e^{-\int \frac{1}{x}\,dx} = e^{-\ln x} = \dfrac{1}{x}$.
> 3. Multiply through and collapse the LHS:
>    $$\left(\frac{y}{x}\right)' = \frac{1}{x}\cdot xe^x = e^x.$$
> 4. Integrate: $\dfrac{y}{x} = e^x + c \implies y(x) = xe^x + cx$.
> 5. Apply $y(1)=0$: $1\cdot e^1 + c(1) = 0 \implies c = -e$.
> - **Answer:** $y(x) = x(e^x - e)$ on $(0,\infty)$.

## 5. Homogeneous equations (slides 9–12)

### Slide 9 · Homogeneous functions of degree $n$
![[math501_lecture_01_math501_chapter_1_p009.jpg]]
- **Scaling test:** Replace $(x,y)$ by $(\alpha x, \alpha y)$ for arbitrary $\alpha \neq 0$ (or $\alpha > 0$ when even roots appear) and factor out $\alpha^n$. A function is homogeneous of degree $n$ iff $f(\alpha x, \alpha y)=\alpha^n f(x,y)$ cleanly with no leftover $\alpha$ inside.
- **Quick visual rule:** In a sum or polynomial, every additive term must have the exact same total degree in $x$ and $y$. Adding a nonzero constant $+1$ (degree $0$) destroys homogeneity unless every other term also has degree $0$.
- **Ratios and roots:** A quotient of a degree-$p$ homogeneous function over a degree-$q$ homogeneous function has degree $p-q$; a $k$-th root divides the degree by $k$.

> [!question]- Check (slide 9): Which are homogeneous, and of what degree? (a) $\dfrac{\sqrt{x^4+y^4}}{x+y}$, (b) $\dfrac{x^3+xy^2}{x-y}$, (c) $xy+1$.
> - (a) Scale $(x,y)\mapsto(\alpha x,\alpha y)$ with $\alpha>0$:
>   $$\frac{\sqrt{\alpha^4 x^4 + \alpha^4 y^4}}{\alpha x + \alpha y} = \frac{\alpha^2\sqrt{x^4+y^4}}{\alpha(x+y)} = \alpha^1 \frac{\sqrt{x^4+y^4}}{x+y}.$$
>   **Homogeneous of degree 1** (for $\alpha>0$; for arbitrary $\alpha\neq 0$, $\sqrt{\alpha^4}=\alpha^2$ still holds, so degree 1 for all $\alpha\neq 0$).
> - (b) Scale $(x,y)\mapsto(\alpha x,\alpha y)$:
>   $$\frac{\alpha^3 x^3 + \alpha^3 xy^2}{\alpha x - \alpha y} = \frac{\alpha^3(x^3+xy^2)}{\alpha(x-y)} = \alpha^2 \frac{x^3+xy^2}{x-y}.$$
>   **Homogeneous of degree 2**.
> - (c) Scale $(x,y)\mapsto(\alpha x,\alpha y)$: $\alpha^2 xy + 1$ cannot be written as $\alpha^n(xy+1)$ because the two terms scale by $\alpha^2$ and $\alpha^0$. **Not homogeneous**.

### Slide 10 · Homogeneous first-order ODEs
![[math501_lecture_01_math501_chapter_1_p010.jpg]]
- **Degree-0 characterization:** $y'=f(x,y)$ is a homogeneous ODE iff $f$ is homogeneous of **degree $0$**. Setting $\alpha = 1/x$ in $f(\alpha x, \alpha y) = \alpha^0 f(x,y)$ immediately proves $f(x,y) = f(1, y/x) = g(y/x)$—meaning the slope depends only on the ray angle $y/x$.
- **Fast algebra shortcut:** Divide numerator and denominator of $f(x,y)$ by the highest power of $x$ (watch signs when pulling $x$ inside an even root: $\sqrt{x^2}=|x|$, which equals $x$ for $x>0$ and $-x$ for $x<0$).
- **Differential form test:** $M(x,y)\,dx + N(x,y)\,dy = 0$ is homogeneous iff $M$ and $N$ are both homogeneous of the **same** degree $n$, so their ratio $-M/N$ has degree $0$.

> [!warning] Watch out
> This "homogeneous" ($y'=g(y/x)$) is **not** the "homogeneous linear" ($b\equiv 0$) of section 1.

> [!question]- Check (slide 10): Which ODEs are homogeneous? Write $g(t)$ where $y'=g(y/x)$: (a) $y'=\dfrac{x^2+y^2}{xy}$, (b) $y'=\dfrac{x^2+y}{x}$, (c) $y'=\dfrac{y-\sqrt{x^2+y^2}}{x}$ ($x>0$).
> - (a) Divide numerator and denominator by $x^2$:
>   $$y' = \frac{1 + (y/x)^2}{y/x} = \frac{1}{y/x} + \frac{y}{x} \implies \textbf{homogeneous}, \quad g(t) = \frac{1}{t} + t.$$
> - (b) Scale $(x,y)\mapsto(\alpha x,\alpha y)$: $f(\alpha x,\alpha y) = \dfrac{\alpha^2 x^2 + \alpha y}{\alpha x} = \alpha x + \dfrac{y}{x} \neq f(x,y)$. **Not homogeneous** (it is first-order linear: $y'-\frac{y}{x}=x$).
> - (c) Since $x>0$, $\sqrt{x^2}=x$, so dividing numerator and denominator by $x$ gives:
>   $$y' = \frac{y}{x} - \sqrt{1 + \left(\frac{y}{x}\right)^2} \implies \textbf{homogeneous}, \quad g(t) = t - \sqrt{1+t^2}.$$

### Slide 11 · Substitution $v=y/x$
![[math501_lecture_01_math501_chapter_1_p011.jpg]]
- **Why $v=y/x$ always separates the ODE:** Because $y'=g(y/x)$ has constant slopes along every line $y=vx$ through the origin, switching to the ray-slope coordinate $v=y/x$ eliminates all $x$-dependence from the RHS.
- **Product-rule substitution:** Rewrite $y=vx$ before differentiating so you never drop a term: $y' = v + xv'$. Plugging into $y'=g(v)$ yields $xv' = g(v) - v$, which separates cleanly into $\dfrac{dv}{g(v)-v} = \dfrac{dx}{x}$.
- **Alternative orientation ($u=x/y$):** When the ODE naturally contains $x/y$ (such as $\cos(t/y)$ or $e^{x/y}$), invert and set $x=uy$ instead—the exact same mechanics apply with $x$ and $y$ swapped.

> [!question]- Check (slide 11): Solve the IVP $y'=\dfrac{x^2+y^2}{xy}$, $y(1)=2$.
> 1. Rewrite in terms of $v = y/x$ ($y = vx$, $y' = v + xv'$):
>    $$v + xv' = \frac{1 + v^2}{v} = \frac{1}{v} + v \implies xv' = \frac{1}{v}.$$
> 2. Separate variables and integrate:
>    $$v\,dv = \frac{dx}{x} \implies \frac{v^2}{2} = \ln\lvert x\rvert + c_1 \implies v^2 = 2\ln\lvert x\rvert + C.$$
> 3. Substitute $v = y/x$ back:
>    $$\frac{y^2}{x^2} = 2\ln\lvert x\rvert + C \implies y^2 = x^2(2\ln\lvert x\rvert + C).$$
> 4. Apply $y(1)=2$: $4 = 1^2(2\ln 1 + C) \implies C = 4$. Since $y(1)=2>0$ near $x=1>0$, take the positive root:
>    $$y(x) = x\sqrt{2\ln x + 4} \quad (x > e^{-2}).$$

### Slide 12 · Homogeneous IVPs and lost straight-line solutions
![[math501_lecture_01_math501_chapter_1_p012.jpg]]
- **Geometric meaning of lost solutions:** Dividing $xv'=g(v)-v$ by $g(v)-v$ excludes every root $v_0$ of $g(v_0)=v_0$. Geometrically, $y=v_0 x$ is a ray whose slope $v_0$ matches the slope field $g(v_0)$ at every point, so it is a genuine straight-line solution that may disappear from the $c$-family.
- **Maximal IVP interval:** In slide 12's second example ($y(1)=2$), the solution $y=-x\ln(e^{-2}-\ln\lvert x\rvert)$ requires both $x>0$ (connected component of $x_0=1$) and $e^{-2}-\ln x>0$, confining it to $0<x<e^{e^{-2}}\approx 1.145$.
- The bottom of slide 12 lists five §1.4 homogeneous exercises covering both $y=vx$ and the reversed $x=uy$ substitution—all five are solved step by step below.

> [!warning] Watch out
> Always check $g(v_0)=v_0$: in the third example ($y'=y^2/x^2-y/x+1$), $y=x$ ($v_0=1$) is a solution omitted by $y=x-\dfrac{x}{\ln\lvert x\rvert+c}$.

> [!question]- Exercise (slide 12): Ex. 1 — Find the general solution of $\dfrac{dy}{dx} = \dfrac{x^2 - 3y^2}{2xy}$.
> 1. Divide numerator and denominator by $x^2$ to confirm homogeneity of degree $0$:
>    $$y' = \frac{1 - 3(y/x)^2}{2(y/x)}.$$
> 2. Set $y = vx$ ($y' = v + xv'$):
>    $$v + xv' = \frac{1 - 3v^2}{2v} \implies xv' = \frac{1 - 3v^2 - 2v^2}{2v} = \frac{1 - 5v^2}{2v}.$$
> 3. Excluded zeros $1 - 5v^2 = 0$ give the straight-line solutions $y = \pm\dfrac{x}{\sqrt{5}}$.
> 4. For $1 - 5v^2 \neq 0$, separate variables and integrate using $w = 1 - 5v^2$ ($dw = -10v\,dv$):
>    $$\frac{2v}{1 - 5v^2}\,dv = \frac{dx}{x} \implies -\frac{1}{5}\ln\lvert 1 - 5v^2\rvert = \ln\lvert x\rvert + c_1.$$
> 5. Multiply by $-5$, combine logs, and exponentiate ($C = \pm e^{-5c_1}$):
>    $$\ln\lvert x^5(1 - 5v^2)\rvert = -5c_1 \implies x^5\left(1 - 5\frac{y^2}{x^2}\right) = C \implies x^5 - 5x^3y^2 = C.$$
>    Setting $C = 0$ absorbs the straight-line solutions $y = \pm x/\sqrt{5}$ (for $x \neq 0$).

> [!question]- Exercise (slide 12): Ex. 2 — Find the general solution of $(x - \sqrt{xy})\,\dfrac{dy}{dx} = y$.
> 1. Check the constant solution $y \equiv 0$: $(x - 0)\cdot 0 = 0$, so $y \equiv 0$ solves the ODE.
> 2. Restrict to $x > 0, y > 0$ (where $\sqrt{xy} = x\sqrt{y/x}$). Dividing by $x - \sqrt{xy}$ gives $y' = \dfrac{y/x}{1 - \sqrt{y/x}}$, homogeneous of degree $0$.
> 3. Set $y = vx$ ($v > 0$, $y' = v + xv'$):
>    $$v + xv' = \frac{v}{1 - \sqrt{v}} \implies xv' = \frac{v - v(1 - \sqrt{v})}{1 - \sqrt{v}} = \frac{v^{3/2}}{1 - \sqrt{v}}.$$
> 4. Separate variables and split the fraction:
>    $$\frac{1 - \sqrt{v}}{v^{3/2}}\,dv = \frac{dx}{x} \implies \left(v^{-3/2} - v^{-1}\right)dv = \frac{dx}{x}.$$
> 5. Integrate both sides:
>    $$-2v^{-1/2} - \ln v = \ln x + c \implies \ln(vx) + \frac{2}{\sqrt{v}} = C \quad (C = -c).$$
> 6. Substitute $v = y/x$ (so $vx = y$):
>    $$\ln y + 2\sqrt{\frac{x}{y}} = C \quad (x>0,\ y>0), \qquad \text{plus } y \equiv 0.$$
>    *(On the third quadrant $x<0, y<0$, $\sqrt{xy} = -x\sqrt{v}$, which flips the sign to $\ln\lvert y\rvert - 2\sqrt{x/y} = C$.)*

> [!question]- Exercise (slide 12): Ex. 3 — Find the general solution of $\dfrac{dy}{dt} = \dfrac{y+t}{y-t}$.
> 1. Divide numerator and denominator by $t$ to see homogeneity of degree $0$: $\dfrac{dy}{dt} = \dfrac{(y/t) + 1}{(y/t) - 1}$.
> 2. Set $y = vt$ ($\dfrac{dy}{dt} = v + t\dfrac{dv}{dt}$):
>    $$v + t\frac{dv}{dt} = \frac{v+1}{v-1} \implies t\frac{dv}{dt} = \frac{v + 1 - v(v-1)}{v-1} = \frac{1 + 2v - v^2}{v-1} = -\frac{v^2 - 2v - 1}{v-1}.$$
> 3. Excluded zeros $v^2 - 2v - 1 = 0$ give the straight-line solutions $y = (1 \pm \sqrt{2})\,t$.
> 4. Separate variables and integrate using $w = v^2 - 2v - 1$ ($dw = 2(v-1)\,dv$):
>    $$\frac{v-1}{v^2 - 2v - 1}\,dv = -\frac{dt}{t} \implies \frac{1}{2}\ln\lvert v^2 - 2v - 1\rvert = -\ln\lvert t\rvert + c_1.$$
> 5. Multiply by $2$, combine logs, and exponentiate ($C = \pm e^{2c_1}$):
>    $$\ln\lvert t^2(v^2 - 2v - 1)\rvert = 2c_1 \implies t^2\left(\frac{y^2}{t^2} - \frac{2y}{t} - 1\right) = C \implies y^2 - 2ty - t^2 = C.$$
>    Allowing $C = 0$ absorbs the straight-line solutions $y = (1 \pm \sqrt{2})\,t$.

> [!question]- Exercise (slide 12): Ex. 4 — Find the general solution of $\dfrac{dy}{dt} = \dfrac{y}{t - y\cos(t/y)}$.
> 1. Because $\cos(t/y)$ depends on $t/y$, invert the derivative to treat $t$ as a function of $y$:
>    $$\frac{dt}{dy} = \frac{t - y\cos(t/y)}{y} = \frac{t}{y} - \cos\!\left(\frac{t}{y}\right).$$
> 2. Substitute $t = uy$ ($\dfrac{dt}{dy} = u + y\dfrac{du}{dy}$):
>    $$u + y\frac{du}{dy} = u - \cos u \implies y\frac{du}{dy} = -\cos u.$$
> 3. Check excluded zeros $\cos u = 0$: $u = \dfrac{\pi}{2} + k\pi$ ($k\in\mathbb{Z}$) give the straight-line solutions $t = \left(\dfrac{\pi}{2} + k\pi\right)y$.
> 4. For $\cos u \neq 0$, separate variables and integrate ($\int \sec u\,du = \ln\lvert \sec u + \tan u\rvert$):
>    $$\sec u\,du = -\frac{dy}{y} \implies \ln\lvert \sec u + \tan u\rvert = -\ln\lvert y\rvert + c_1.$$
> 5. Combine logs, exponentiate ($C = \pm e^{c_1} \neq 0$), and substitute $u = t/y$:
>    $$y\left[\sec\!\left(\frac{t}{y}\right) + \tan\!\left(\frac{t}{y}\right)\right] = C \quad (C \neq 0), \qquad \text{plus } t = \left(\frac{\pi}{2} + k\pi\right)y\ (k\in\mathbb{Z}).$$

> [!question]- Exercise (slide 12): Ex. 5 — Find the general solution of $(1 + 2e^{x/y})\,dx + 2e^{x/y}\left(1 - \dfrac{x}{y}\right)dy = 0$.
> 1. Because the exponent is $x/y$, substitute $x = uy$, so $dx = u\,dy + y\,du$, directly into the differential form:
>    $$(1 + 2e^u)(u\,dy + y\,du) + 2e^u(1 - u)\,dy = 0.$$
> 2. Collect the $dy$ and $du$ terms—notice $2ue^u$ cancels cleanly:
>    $$\big(u + 2ue^u + 2e^u - 2ue^u\big)\,dy + y(1 + 2e^u)\,du = 0 \implies (u + 2e^u)\,dy + y(1 + 2e^u)\,du = 0.$$
> 3. Separate variables (note the numerator $1+2e^u$ is the exact derivative of the denominator $u+2e^u$):
>    $$\frac{1 + 2e^u}{u + 2e^u}\,du = -\frac{dy}{y}.$$
> 4. Integrate both sides:
>    $$\ln\lvert u + 2e^u\rvert = -\ln\lvert y\rvert + c_1 \implies \ln\lvert y(u + 2e^u)\rvert = c_1 \implies y(u + 2e^u) = C.$$
> 5. Substitute $u = x/y$ back (letting $C=0$ also absorbs the line $u+2e^u=0$):
>    $$x + 2y e^{x/y} = C \quad (C \in \mathbb{R}).$$
>    *(Bonus check: the original ODE is also directly exact with potential $u(x,y) = x + 2ye^{x/y}$.)*

> [!question]- Check (slide 12): Solve $xy'=y+x\cos^2\!\left(\dfrac yx\right)$ ($x>0$), $y(1)=\dfrac\pi4$, and list all lost straight-line solutions.
> 1. Divide by $x>0$: $y' = \dfrac{y}{x} + \cos^2\!\left(\dfrac{y}{x}\right)$, homogeneous of degree $0$.
> 2. Set $y = vx$ ($y' = v + xv'$):
>    $$v + xv' = v + \cos^2 v \implies xv' = \cos^2 v.$$
> 3. Excluded zeros $\cos v = 0$ give the lost straight-line solutions $v_0 = \dfrac{\pi}{2} + k\pi$, i.e. $y = \left(\dfrac{\pi}{2} + k\pi\right)x$ for $k\in\mathbb{Z}$.
> 4. For $\cos v \neq 0$, separate and integrate:
>    $$\sec^2 v\,dv = \frac{dx}{x} \implies \tan v = \ln x + c \implies \tan\!\left(\frac{y}{x}\right) = \ln x + c.$$
> 5. Apply $y(1) = \dfrac{\pi}{4}$: $\tan\!\left(\dfrac{\pi}{4}\right) = \ln 1 + c \implies 1 = c$.
> 6. Invert $\tan$ on the branch containing $\pi/4$:
>    $$y(x) = x\arctan(\ln x + 1) \quad (x > 0).$$

## 6. Equations of the form $y'=F(Ax+By+C)$ (slides 13–14)

### Slide 13 · Linear-argument substitution $u=Ax+By+C$
![[math501_lecture_01_math501_chapter_1_p013.jpg]]
- **Why this substitution works:** Whenever $x$ and $y$ appear *only* inside the same linear combination $Ax+By+C$, collapsing that entire combination into a single variable $u=Ax+By+C$ kills all explicit $x$-dependence from the RHS.
- **Derivation of the reduced ODE:** Differentiating $u=Ax+By+C$ gives $u' = A + By' = A + BF(u)$, which is autonomous and immediately separable: $\displaystyle\int\frac{du}{BF(u)+A}=x+c$.
- **Don't forget excluded lines:** Every root $u_0$ of $BF(u_0)+A=0$ corresponds to a constant-$u$ straight-line solution $Ax+By+C=u_0$ that dividing by $BF(u)+A$ can drop.

> [!warning] Watch out
> The slide's first IVP solution $y=4x+\sqrt3\tan(\sqrt3 x)$ blows up at $x=\pm\dfrac{\pi}{2\sqrt3}\approx\pm 0.907$ even though $f(x,y)$ is smooth everywhere—confirming existence is only local.

> [!question]- Check (slide 13): Solve the IVP $y'=(2x+y)^2+7$, $y(0)=3$ explicitly.
> 1. Set $u = 2x + y$, so $u' = 2 + y'$. Substitute $y' = u^2 + 7$:
>    $$u' = 2 + (u^2 + 7) = u^2 + 9.$$
> 2. Since $u^2 + 9 > 0$ everywhere, there are no lost solutions. Separate and integrate:
>    $$\frac{du}{u^2 + 9} = dx \implies \frac{1}{3}\arctan\!\left(\frac{u}{3}\right) = x + c \implies \arctan\!\left(\frac{u}{3}\right) = 3x + 3c.$$
> 3. Apply $y(0) = 3$, which means $u(0) = 2(0) + 3 = 3$:
>    $$\arctan(1) = 3c \implies 3c = \frac{\pi}{4}.$$
> 4. Solve for $u$, then substitute $y = u - 2x$:
>    $$u = 3\tan\!\left(3x + \frac{\pi}{4}\right) \implies y(x) = 3\tan\!\left(3x + \frac{\pi}{4}\right) - 2x.$$
> 5. Maximal interval containing $x_0 = 0$ (requiring $-\frac{\pi}{2} < 3x + \frac{\pi}{4} < \frac{\pi}{2}$): $\left(-\dfrac{\pi}{4},\, \dfrac{\pi}{12}\right)$.

## 7. Exact equations (slides 14–16)

### Slide 14 · Finishing $y'=\sin(2x+2y+1)$ and exact equations test
![[math501_lecture_01_math501_chapter_1_p014.jpg]]
- **Top of slide 14 (skipped integral trick):** To integrate $\dfrac{1}{\sin u+1}$, multiply top and bottom by the conjugate $(\sin u-1)$: $\dfrac{\sin u-1}{\sin^2u-1}=\dfrac{\sin u-1}{-\cos^2u}=\sec^2u-\sec u\tan u$, which integrates cleanly to $\tan u-\sec u$. Excluded zeros $\sin u=-1$ give lost lines $y=-x-\tfrac12-\tfrac\pi4+k\pi$.
- **Exactness (§1.5):** $M\,dx+N\,dy=0$ is exact iff it is the total differential $du = u_x\,dx + u_y\,dy = 0$ of some potential $u(x,y)$. By Clairaut's theorem ($u_{xy}=u_{yx}$), on a simply connected region this happens iff $\dfrac{\partial M}{\partial y}=\dfrac{\partial N}{\partial x}$.
- **When $M_y\neq N_x$ (beyond slides):** If $\dfrac{M_y-N_x}{N}=h(x)$ depends on $x$ alone, $\mu(x)=e^{\int h(x)\,dx}$ makes the ODE exact; symmetrically, if $\dfrac{N_x-M_y}{M}=k(y)$, then $\mu(y)=e^{\int k(y)\,dy}$ works.

> [!warning] Watch out
> Keep minus signs inside $M$ and $N$: in $(\dots)\,dx-(4y-x)\,dy=0$, $N=-(4y-x)=x-4y$.

> [!question]- Check (slide 14): (a) Solve $y'=\cos(x+y)$ and list lost lines. (b) From potential $u(x,y)=x^3y^2+e^xy$, write its exact ODE and the solution through $(0,2)$.
> - (a) Set $u = x + y$, so $u' = 1 + y' = 1 + \cos u = 2\cos^2(u/2)$:
>   1. Excluded zeros $1 + \cos u = 0 \implies u = \pi + 2k\pi$ give lost lines $y = -x + \pi + 2k\pi$ ($k\in\mathbb{Z}$).
>   2. For $\cos(u/2) \neq 0$, separate and integrate:
>      $$\frac{du}{2\cos^2(u/2)} = dx \implies \frac{1}{2}\sec^2\!\left(\frac{u}{2}\right)du = dx \implies \tan\!\left(\frac{u}{2}\right) = x + c.$$
>   3. Substitute $u = x + y$: $\tan\!\left(\dfrac{x+y}{2}\right) = x + c$, plus the lost lines $y = -x + \pi + 2k\pi$.
> - (b) Compute partial derivatives of $u(x,y) = x^3 y^2 + e^x y$:
>   1. $M = u_x = 3x^2y^2 + e^xy$ and $N = u_y = 2x^3y + e^x$ (check: $M_y = 6x^2y + e^x = N_x$).
>   2. Exact ODE: $(3x^2y^2 + e^xy)\,dx + (2x^3y + e^x)\,dy = 0$.
>   3. Level curve through $(0,2)$: $c = u(0,2) = 0^3(2^2) + e^0(2) = 2$, giving $x^3y^2 + e^xy = 2$.

### Slide 15 · Finding the potential function $u(x,y)$
![[math501_lecture_01_math501_chapter_1_p015.jpg]]
- **Pick the easier integral first:** You may integrate either $u_x = M$ with respect to $x$ (adding an unknown "constant of integration" $\phi(y)$ that depends on $y$) or $u_y = N$ with respect to $y$ (adding $\psi(x)$).
- **Built-in error detector:** When you differentiate your partial potential with respect to the other variable and equate it to $N$ (or $M$), **every** cross-variable term must cancel identically. If any $x$ survives inside $\phi'(y)$, stop immediately—either the ODE is not exact or an integration/sign error occurred.
- **No extra $+C$ in $\phi(y)$:** Keep $\phi(y)$ without an additive constant, because the single constant $c$ appears in the final level curve $u(x,y)=c$.

> [!warning] Watch out
> Write the general solution as the level curve **$u(x,y)=c$**, not just the function $u(x,y)$ alone.

> [!question]- Check (slide 15): Verify exactness and solve $(y\cos x+2xe^y)\,dx+(\sin x+x^2e^y-1)\,dy=0$ starting from $u_y=N$.
> 1. Identify $M = y\cos x + 2xe^y$ and $N = \sin x + x^2e^y - 1$, then test exactness:
>    $$M_y = \cos x + 2xe^y, \qquad N_x = \cos x + 2xe^y \implies M_y = N_x \text{ (exact)}.$$
> 2. Integrate $u_y = N$ with respect to $y$ (holding $x$ fixed):
>    $$u(x,y) = \int (\sin x + x^2e^y - 1)\,dy = y\sin x + x^2e^y - y + \psi(x).$$
> 3. Differentiate with respect to $x$ and match $M$:
>    $$u_x = y\cos x + 2xe^y + \psi'(x) = y\cos x + 2xe^y \implies \psi'(x) = 0 \implies \psi(x) = 0.$$
> 4. Write the level-curve general solution:
>    $$y\sin x + x^2e^y - y = c.$$

### Slide 16 · Exact equations IVP
![[math501_lecture_01_math501_chapter_1_p016.jpg]]
- **Domain matters for exactness:** The test $M_y = N_x$ guarantees a single-valued potential $u(x,y)$ on any **simply connected** domain (no holes) where $M,N$ are continuously differentiable—for instance, restricting to $y>0$ when $\ln y$ appears so $(x_0,y_0)$ sits inside a clean open half-plane.
- **IVP shortcut:** Once you construct $u(x,y)=c$, plug in $(x_0,y_0)$ directly to evaluate $c = u(x_0,y_0)$ without needing to solve explicitly for $y$ first.
- The bottom of slide 16 gives three §1.5 exactness exercises (a–c)—note how part (a) fails the exactness test while (b) and (c) succeed.

> [!question]- Exercise (slide 16): (a) Determine whether $x^2 y^3 + x(1 + y^2)y' = 0$ is exact; if exact, find the general solution.
> 1. Write in differential form $M\,dx + N\,dy = 0$ with $M(x,y) = x^2 y^3$ and $N(x,y) = x(1 + y^2) = x + xy^2$.
> 2. Compute the cross-partials:
>    $$\frac{\partial M}{\partial y} = 3x^2 y^2, \qquad \frac{\partial N}{\partial x} = 1 + y^2.$$
> 3. Since $3x^2 y^2 \neq 1 + y^2$, the equation is **not exact** (so no potential $u(x,y)$ exists directly without an integrating factor—note it can instead be solved by separating variables after dividing by $xy^3$).

> [!question]- Exercise (slide 16): (b) Determine whether $(2xy^2 + 2y) + (2x^2y + 2x)y' = 0$ is exact; if exact, find the general solution.
> 1. Identify $M(x,y) = 2xy^2 + 2y$ and $N(x,y) = 2x^2y + 2x$.
> 2. Compute the cross-partials:
>    $$\frac{\partial M}{\partial y} = 4xy + 2, \qquad \frac{\partial N}{\partial x} = 4xy + 2.$$
>    Since $M_y = N_x$ on all of $\mathbb{R}^2$, the equation is **exact**.
> 3. Integrate $u_x = M$ with respect to $x$:
>    $$u(x,y) = \int (2xy^2 + 2y)\,dx = x^2y^2 + 2xy + \phi(y).$$
> 4. Match $u_y = N$:
>    $$u_y = 2x^2y + 2x + \phi'(y) = 2x^2y + 2x \implies \phi'(y) = 0 \implies \phi(y) = 0.$$
> 5. General solution:
>    $$x^2y^2 + 2xy = c.$$

> [!question]- Exercise (slide 16): (c) Determine whether $(9x^2 + y - 1)\,dx - (4y - x)\,dy = 0$ is exact; if exact, find the general solution.
> 1. Keep the minus sign inside $N$: $M(x,y) = 9x^2 + y - 1$ and $N(x,y) = -(4y - x) = x - 4y$.
> 2. Compute the cross-partials:
>    $$\frac{\partial M}{\partial y} = 1, \qquad \frac{\partial N}{\partial x} = 1.$$
>    Since $M_y = N_x$ on $\mathbb{R}^2$, the equation is **exact**.
> 3. Integrate $u_x = M$ with respect to $x$:
>    $$u(x,y) = \int (9x^2 + y - 1)\,dx = 3x^3 + xy - x + \phi(y).$$
> 4. Match $u_y = N$:
>    $$u_y = x + \phi'(y) = x - 4y \implies \phi'(y) = -4y \implies \phi(y) = -2y^2.$$
> 5. General solution:
>    $$3x^3 + xy - x - 2y^2 = c.$$

> [!question]- Check (slide 16): Solve the IVP $\dfrac{2x}{y}\,dx+\left(3y^2-\dfrac{x^2}{y^2}\right)dy=0$, $y(1)=1$.
> 1. Work on the simply connected upper half-plane $y>0$ containing $(1,1)$, with $M=\dfrac{2x}{y}$ and $N=3y^2-\dfrac{x^2}{y^2}$.
> 2. Verify exactness: $M_y = -\dfrac{2x}{y^2}$ and $N_x = -\dfrac{2x}{y^2}$, so $M_y = N_x$ (**exact**).
> 3. Integrate $u_x = M$ in $x$: $u(x,y) = \displaystyle\int \dfrac{2x}{y}\,dx = \dfrac{x^2}{y} + \phi(y)$.
> 4. Differentiate in $y$ and match $N$: $-\dfrac{x^2}{y^2} + \phi'(y) = 3y^2 - \dfrac{x^2}{y^2} \implies \phi'(y) = 3y^2 \implies \phi(y) = y^3$.
> 5. Apply $(1,1)$ to $u(x,y)=c$: $c = \dfrac{1^2}{1} + 1^3 = 2$.
> - **Answer:** $\dfrac{x^2}{y} + y^3 = 2$ (on $y>0$).

## 8. Bernoulli equation (slides 17–18)

### Slide 17 · Bernoulli linearization $v=y^{1-\alpha}$
![[math501_lecture_01_math501_chapter_1_p017.jpg]]
- **Recognizing Bernoulli:** Look for a first-order equation that is almost linear except for a single power $y^\alpha$ on the RHS: $y'+p(x)y=q(x)y^\alpha$ ($\alpha\neq 0,1$; $\alpha=0$ is already linear and $\alpha=1$ is separable).
- **Why $v=y^{1-\alpha}$ linearizes it:** First divide by $y^\alpha$ to move all $y$-powers to the left: $y^{-\alpha}y' + p(x)y^{1-\alpha} = q(x)$. The middle term is $y^{1-\alpha}$, and its derivative is $(1-\alpha)y^{-\alpha}y'$—an exact constant multiple of the first term!
- **Resulting linear ODE:** Substituting $v=y^{1-\alpha}$ and $y^{-\alpha}y'=\dfrac{v'}{1-\alpha}$ yields the linear ODE $v' + (1-\alpha)p(x)v = (1-\alpha)q(x)$, which you solve with an integrating factor before inverting back to $y$.

> [!warning] Watch out
> If $\alpha>0$, dividing by $y^\alpha$ drops the constant solution **$y\equiv 0$**. Also, slide 17 writes only the $+$ root for $y=(2/(5x)+cx^4)^{-1/2}$; the full general solution keeps $\pm$.

> [!question]- Check (slide 17): Find all solutions of $y'+\dfrac yx=xy^2$ for $x>0$.
> 1. Recognize Bernoulli with $p(x)=\dfrac{1}{x}$, $q(x)=x$, and $\alpha=2>0$. First note that $y \equiv 0$ is a constant solution.
> 2. For $y \neq 0$, divide by $y^2$: $y^{-2}y' + \dfrac{1}{x}y^{-1} = x$.
> 3. Set $v = y^{1-2} = y^{-1}$, so $v' = -y^{-2}y'$:
>    $$-v' + \frac{1}{x}v = x \implies v' - \frac{1}{x}v = -x.$$
> 4. Integrating factor on $x>0$: $\mu(x) = e^{-\ln x} = \dfrac{1}{x}$. Multiply through:
>    $$\left(\frac{v}{x}\right)' = -1 \implies \frac{v}{x} = -x + c \implies v = cx - x^2.$$
> 5. Invert $y = 1/v$ and include the excluded zero solution:
>    $$y(x) = \frac{1}{cx - x^2} \quad \text{and} \quad y \equiv 0.$$

### Slide 18 · Bernoulli IVP example
![[math501_lecture_01_math501_chapter_1_p018.jpg]]
- **Negative exponents ($\alpha < 0$):** When $\alpha < 0$, $y^\alpha$ puts $y$ in the denominator, so $y \equiv 0$ is **not** a solution (division by zero) and multiplying by $y^{-\alpha}$ loses nothing.
- **Branch selection in IVPs:** If $1-\alpha$ is an even integer (e.g. $v=y^2$ when $\alpha=-1$), inverting gives $y=\pm\sqrt{v}$; always choose the sign that matches $y(x_0)$, and ensure $v(x)>0$ on the interval around $x_0$.
- **Fractional powers ($\alpha = 1/2$):** In the §1.6 exercise below, $v=\sqrt{y}$ is inherently non-negative, so $y=v^2$ holds only on the interval where $v(x)\ge 0$.

> [!question]- Exercise (slide 18): Solve the differential equation $y' + 4xy = 2e^{-x^2}\sqrt{y}$.
> 1. Recognize a Bernoulli equation with $p(x)=4x$, $q(x)=2e^{-x^2}$, and $\alpha=\tfrac12 > 0$ (domain $y \ge 0$). Note first that $y \equiv 0$ is a constant solution.
> 2. For $y > 0$, divide both sides by $\sqrt{y}$:
>    $$y^{-1/2}y' + 4x\,y^{1/2} = 2e^{-x^2}.$$
> 3. Set $v = y^{1 - 1/2} = \sqrt{y} > 0$, so $v' = \dfrac{1}{2}y^{-1/2}y' \implies y^{-1/2}y' = 2v'$:
>    $$2v' + 4xv = 2e^{-x^2} \implies v' + 2xv = e^{-x^2}.$$
> 4. Solve this linear ODE with integrating factor $\mu(x) = e^{\int 2x\,dx} = e^{x^2}$:
>    $$(e^{x^2}v)' = e^{x^2}\cdot e^{-x^2} = 1 \implies e^{x^2}v = x + c \implies v(x) = (x + c)e^{-x^2}.$$
> 5. Since $v = \sqrt{y} \ge 0$, we require $x + c \ge 0$ (i.e. $x \ge -c$), yielding $y = v^2$:
>    $$y(x) = (x + c)^2 e^{-2x^2} \quad (x \ge -c), \qquad \text{together with } y \equiv 0.$$

> [!question]- Check (slide 18): Solve the IVP $y'+y=\dfrac xy$, $y(0)=1$.
> 1. Recognize Bernoulli with $p(x)=1$, $q(x)=x$, and $\alpha=-1<0$ ($y\equiv 0$ is not a solution). Multiply by $y$: $yy' + y^2 = x$.
> 2. Set $v = y^2$ ($v' = 2yy' \implies yy' = \tfrac12 v'$):
>    $$\frac{1}{2}v' + v = x \implies v' + 2v = 2x.$$
> 3. Integrating factor $\mu(x) = e^{2x}$: $(e^{2x}v)' = 2xe^{2x}$. Integrate by parts ($u=2x$, $dv=e^{2x}dx$):
>    $$e^{2x}v = xe^{2x} - \frac{1}{2}e^{2x} + c \implies v(x) = x - \frac{1}{2} + ce^{-2x}.$$
> 4. Apply $v(0) = y(0)^2 = 1$: $-\dfrac{1}{2} + c = 1 \implies c = \dfrac{3}{2}$.
> 5. Since $y(0) = 1 > 0$, take the positive square root:
>    $$y(x) = \sqrt{x - \frac{1}{2} + \frac{3}{2}e^{-2x}}$$
>    (valid for all $x\in\mathbb{R}$, since $v'(x)=1-3e^{-2x}=0$ gives a global minimum $v(\tfrac12\ln 3) = \tfrac12\ln 3 > 0$).

## 9. Riccati equation (slides 19–20)

### Slide 19 · Riccati equation and $y=\phi+1/u$
![[math501_lecture_01_math501_chapter_1_p019.jpg]]
- **Why one known solution $\phi(x)$ unlocks the ODE:** A general Riccati equation $y' + p(x)y = q(x)y^2 + r(x)$ has a pure-$x$ forcing term $r(x)$ that prevents Bernoulli linearization. Shifting by a known solution ($y = \phi + z$) cancels $r(x)$ via $\phi'+p\phi=q\phi^2+r$, leaving a Bernoulli ($\alpha=2$) equation for $z$.
- **Direct shortcut $y=\phi+\dfrac{1}{u}$:** Combining $y=\phi+z$ and $u=z^{-1}$ in one step goes straight to a linear ODE. Always verify that $\phi(x)$ actually solves the ODE first—if it does not, the non-$u$ terms will fail to cancel.
- **Sanity-check formula (beyond slides):** Substituting $y=\phi+\dfrac{1}{u}$ into $y'+py=qy^2+r$ and multiplying by $-u^2$ always produces $u' + (2q\phi - p)u = -q$.

> [!warning] Watch out
> The known solution $y=\phi$ is never recovered by $y=\phi+\dfrac{1}{u}$ for any finite $c$—always list $y=\phi$ alongside the general family.

> [!question]- Check (slide 19): Verify $\phi(x)=\dfrac1x$ solves $y'=y^2-\dfrac yx-\dfrac{1}{x^2}$ ($x>0$) and find all solutions via $y=\phi+\dfrac1u$.
> 1. Verify $\phi(x)=\dfrac{1}{x}$: LHS is $\phi' = -\dfrac{1}{x^2}$; RHS is $\dfrac{1}{x^2} - \dfrac{1}{x^2} - \dfrac{1}{x^2} = -\dfrac{1}{x^2}$. Verified.
> 2. Substitute $y = \dfrac{1}{x} + \dfrac{1}{u}$ ($y' = -\dfrac{1}{x^2} - \dfrac{u'}{u^2}$):
>    $$-\frac{1}{x^2} - \frac{u'}{u^2} = \left(\frac{1}{x^2} + \frac{2}{xu} + \frac{1}{u^2}\right) - \left(\frac{1}{x^2} + \frac{1}{xu}\right) - \frac{1}{x^2} = -\frac{1}{x^2} + \frac{1}{xu} + \frac{1}{u^2}.$$
> 3. Cancel $-\dfrac{1}{x^2}$ and multiply by $-u^2$:
>    $$u' = -\frac{u}{x} - 1 \implies u' + \frac{1}{x}u = -1.$$
> 4. Integrating factor $\mu(x) = x$:
>    $$(xu)' = -x \implies xu = -\frac{x^2}{2} + c \implies u = \frac{C - x^2}{2x} \quad (C = 2c).$$
> 5. Substitute $u$ back and include the excluded solution $y = \phi$:
>    $$y(x) = \frac{1}{x} + \frac{2x}{C - x^2} \quad \text{and} \quad y(x) = \frac{1}{x}.$$

### Slide 20 · Completing the Riccati example
![[math501_lecture_01_math501_chapter_1_p020.jpg]]
- **Simplify complex fractions before finishing:** Clearing fractions in $y = 1 + \dfrac{1}{-\tfrac13 + c/x^3} = 1 + \dfrac{3x^3}{3c - x^3}$ exposes exact vertical asymptotes (here $x = (3c)^{1/3}$) so you can read off the maximal existence interval for any IVP at a glance.
- **Singular IVP values:** If an initial condition $(x_0, y_0)$ lies on the known solution ($y_0 = \phi(x_0)$), plugging it into $y = \phi + 1/u$ gives $1/u(x_0) = 0$ (no finite constant $c$), signaling that the IVP solution is simply $y = \phi(x)$.
- The bottom of slide 20 has the §1.7 Riccati exercise with $\phi(x) = x$, solved in full below.

> [!question]- Exercise (slide 20): Find the general solution of $y' - 2(x-1)y = -y^2 - x^2 + 2x + 1$ given that $\phi(x) = x$ is a solution.
> 1. Verify $\phi(x) = x$:
>    - LHS: $1 - 2(x-1)x = 1 - 2x^2 + 2x$.
>    - RHS: $-x^2 - x^2 + 2x + 1 = 1 - 2x^2 + 2x$. Verified.
> 2. Substitute $y = x + \dfrac{1}{u}$ and $y' = 1 - \dfrac{u'}{u^2}$:
>    - LHS: $1 - \dfrac{u'}{u^2} - 2(x-1)\left(x + \dfrac{1}{u}\right) = (1 - 2x^2 + 2x) - \dfrac{u'}{u^2} - \dfrac{2x - 2}{u}$.
>    - RHS: $-\left(x^2 + \dfrac{2x}{u} + \dfrac{1}{u^2}\right) - x^2 + 2x + 1 = (1 - 2x^2 + 2x) - \dfrac{2x}{u} - \dfrac{1}{u^2}$.
> 3. Cancel $1 - 2x^2 + 2x$ from both sides and multiply by $-u^2$:
>    $$u' + (2x - 2)u = 2xu + 1 \implies u' - 2u = 1.$$
> 4. Solve the linear ODE $u' - 2u = 1$ using $\mu(x) = e^{-2x}$:
>    $$(e^{-2x}u)' = e^{-2x} \implies e^{-2x}u = -\frac{1}{2}e^{-2x} + c \implies u = c e^{2x} - \frac{1}{2} = \frac{C e^{2x} - 1}{2} \quad (C = 2c).$$
> 5. Substitute $u$ back into $y = x + 1/u$ and include the known particular solution $y = x$:
>    $$y(x) = x + \frac{2}{C e^{2x} - 1} \quad (C \in \mathbb{R}), \qquad \text{together with } y(x) = x.$$

> [!question]- Check (slide 20): Using $y=1+\dfrac{3x^3}{3c-x^3}$ for $y'=\dfrac{y^2+y-2}{x}$, find the IVP solutions for (a) $y(1)=2$ and (b) $y(1)=1$.
> - (a) Plug $x=1, y=2$ into the family:
>   $$2 = 1 + \frac{3(1)^3}{3c - 1} \implies 1 = \frac{3}{3c - 1} \implies 3c - 1 = 3 \implies 3c = 4.$$
>   Thus $y(x) = 1 + \dfrac{3x^3}{4 - x^3}$. The denominator vanishes at $x = 4^{1/3}$ and the ODE is singular at $x = 0$, so the maximal interval containing $x_0=1$ is $(0,\, 4^{1/3})$.
> - (b) Plugging $x=1, y=1$ into the family requires $\dfrac{3}{3c - 1} = 0$, which has no finite solution for $c$. Instead, $(1,1)$ lies on the excluded known solution, so the unique IVP solution is $y(x) \equiv 1$ on $(0,\infty)$.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Order | Highest derivative in the equation |
| Linear ODE | $a_n(x)y^{(n)}+\dots+a_0(x)y=b(x)$; homogeneous if $b\equiv 0$ |
| IVP | Order-$n$ ODE plus $n$ conditions at one point $x_0$ |
| Existence and uniqueness | $f$, $\partial f/\partial y$ continuous near $(x_0,y_0)$ $\implies$ unique local solution |
| Separable | $y'=f(x)g(y)$: $\int\frac{dy}{g(y)}=\int f(x)\,dx$ (check $g(y_0)=0$) |
| Linear, first order | $y'+py=q$: $\mu=e^{\int p\,dx}$, $(\mu y)'=\mu q$ |
| Homogeneous ODE | $y'=g(y/x)$: $y=vx$, $xv'=g(v)-v$ (check $g(v_0)=v_0$) |
| $y'=F(Ax+By+C)$ | $u=Ax+By+C$, $u'=A+BF(u)$ |
| Exact | $M\,dx+N\,dy=0$, $M_y=N_x$: $u(x,y)=c$ with $u_x=M$, $u_y=N$ |
| Bernoulli | $y'+py=qy^{\alpha}$: $v=y^{1-\alpha}$, $v'+(1-\alpha)pv=(1-\alpha)q$ |
| Riccati | $y'+py=qy^2+r$, known $\phi$: $y=\phi+1/u\implies u'+(2q\phi-p)u=-q$ |

## Check yourself
> [!question]- 1. Find the general solution of $y'''=e^{-x}$.
> 1. Integrate once: $y'' = \int e^{-x}\,dx = -e^{-x} + c_1$.
> 2. Integrate twice: $y' = e^{-x} + c_1x + c_2$.
> 3. Integrate a third time: $y = -e^{-x} + \dfrac{c_1}{2}x^2 + c_2x + c_3$.
> 4. Relabel $k_1 = c_1/2, k_2 = c_2, k_3 = c_3$:
>    $$y(x) = -e^{-x} + k_1x^2 + k_2x + k_3.$$

> [!question]- 2. Solve the IVP $y'=\dfrac{3x^2}{3y^2-4}$, $y(1)=0$.
> 1. Separate variables: $(3y^2 - 4)\,dy = 3x^2\,dx$.
> 2. Integrate both sides: $y^3 - 4y = x^3 + c$.
> 3. Plug in $y(1) = 0$: $0 - 0 = 1 + c \implies c = -1$.
> - **Implicit answer:** $y^3 - 4y = x^3 - 1$.

> [!question]- 3. Solve $y'+\dfrac{2y}{x}=\dfrac{\cos x}{x^2}$, $y(\pi)=0$.
> 1. Linear standard form on $x>0$ (containing $x_0=\pi$) with $p(x)=2/x$: $\mu(x)=e^{\int (2/x)\,dx}=x^2$.
> 2. Multiply through: $(x^2y)' = \cos x \implies x^2y = \sin x + C$.
> 3. Apply $y(\pi) = 0$: $0 = \sin\pi + C \implies C = 0$.
> - **Answer:** $y(x) = \dfrac{\sin x}{x^2}$ on $(0,\infty)$.

> [!question]- 4. Find the general solution of $\dfrac{dy}{dx}=\dfrac{x^2-3y^2}{2xy}$.
> 1. Homogeneous of degree $0$; set $y=vx$ ($y'=v+xv'$):
>    $$v + xv' = \frac{1-3v^2}{2v} \implies xv' = \frac{1-5v^2}{2v}.$$
> 2. Separate and integrate: $\dfrac{2v}{1-5v^2}\,dv = \dfrac{dx}{x} \implies -\dfrac{1}{5}\ln\lvert 1-5v^2\rvert = \ln\lvert x\rvert + c$.
> 3. Exponentiate and substitute $v=y/x$: $x^5(1 - 5y^2/x^2) = C$.
> - **Answer:** $x^5 - 5x^3y^2 = C$ (with $C=0$ absorbing the lines $y=\pm x/\sqrt{5}$).

> [!question]- 5. Is $(9x^2+y-1)\,dx-(4y-x)\,dy=0$ exact? If yes, solve it.
> 1. Set $M = 9x^2 + y - 1$ and $N = -(4y - x) = x - 4y$; then $M_y = 1$ and $N_x = 1$, so it is **exact**.
> 2. Integrate $u_x = M$: $u(x,y) = 3x^3 + xy - x + \phi(y)$.
> 3. Match $u_y = N$: $x + \phi'(y) = x - 4y \implies \phi'(y) = -4y \implies \phi(y) = -2y^2$.
> - **Answer:** $3x^3 + xy - x - 2y^2 = c$.

> [!question]- 6. Solve $y'+4xy=2e^{-x^2}\sqrt y$.
> 1. Bernoulli ($\alpha=\tfrac12 > 0$): note $y \equiv 0$ is a solution. For $y>0$, set $v = \sqrt{y}$ ($y^{-1/2}y' = 2v'$):
>    $$2v' + 4xv = 2e^{-x^2} \implies v' + 2xv = e^{-x^2}.$$
> 2. Integrating factor $\mu = e^{x^2}$ gives $(e^{x^2}v)' = 1 \implies e^{x^2}v = x + c \implies v = (x+c)e^{-x^2}$.
> 3. Since $v=\sqrt{y}\ge 0$, require $x \ge -c$ and square $v$:
> - **Answer:** $y(x) = (x+c)^2e^{-2x^2}$ ($x \ge -c$) and $y \equiv 0$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Next lecture: [[MATH501 L02 - Higher order linear ODEs]]
- Full step-by-step notes (PDF): [MATH501_Lecture_01_First_Order_ODEs.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_01/MATH501_Lecture_01_First_Order_ODEs.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_01/MATH501_Lecture_01_First_Order_ODEs.pdf`
- Original chapter notes (PDF): [Math501 Chapter 1.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_01/Math501%20Chapter%201.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_01/Math501 Chapter 1.pdf`
- Quiz: [[MATH501 L01 - First order differential equations - quiz]]

Slides not embedded: 1 (title page).
