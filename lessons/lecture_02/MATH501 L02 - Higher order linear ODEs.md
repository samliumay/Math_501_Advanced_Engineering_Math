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
- Two functions are dependent iff their ratio is constant; for $n\ge 3$, pairwise non-proportionality does **not** imply independence.

> [!warning] Watch out
> The ratio shortcut works for **two** functions only: $1$, $\sin^2x$, $\cos^2x$ are dependent ($1-\sin^2x-\cos^2x=0$) even though no two are proportional.

> [!question]- Check (slide 1): Are $f_1=x+1$, $f_2=x-1$, $f_3=x$ linearly dependent or independent on $\mathbb R$?
> $c_1(x+1)+c_2(x-1)+c_3x=(c_1+c_2+c_3)x+(c_1-c_2)=0\implies c_2=c_1,\ c_3=-2c_1$.
> **Dependent:** $(x+1)+(x-1)-2x=0$ with $(c_1,c_2,c_3)=(1,1,-2)\neq\mathbf{0}$.

### Slide 2 · The Wronskian and second-order linear ODEs
![[math501_lecture_02_math501_chapter_2_p002.jpg]]
- If $W(x_0)\neq 0$ at even **one** point $x_0\in J$, then $f_1,\dots,f_n$ are linearly independent on $J$.
- Section 2.2 starts at the bottom of slide 2 (standard form $y''+P(x)y'+Q(x)y=R(x)$).

> [!warning] Watch out
> For arbitrary functions, the Wronskian test is **one-directional**: $W\equiv 0$ does not prove dependence (e.g. $x$ and $\lvert x\rvert$ have $W\equiv 0$ yet are independent on $\mathbb R$).

> [!question]- Check (slide 2): (a) Compute $W(x^2, x^2\ln x)$ on $x>0$ and conclude. (b) Classify $xy''+y'=x^2$ ($x>0$) and $y''+y\,y'=0$.
> (a) $W=x^2(2x\ln x+x)-x^2\ln x\cdot 2x=x^3$; $W(1)=1\neq 0\implies$ **linearly independent** on $(0,\infty)$.
> (b) $y''+\tfrac1x y'=x$: linear, non-homogeneous ($P=\tfrac1x$, $Q=0$, $R=x$). $y''+yy'=0$: **nonlinear** (product $yy'$).

## 2. Second order linear ODEs: superposition and basis (slide 3)

### Slide 3 · Superposition, basis, and IVP
![[math501_lecture_02_math501_chapter_2_p003.jpg]]
- A basis is **not unique** (e.g. $\{e^x,e^{-x}\}$ and $\{\cosh x,\sinh x\}$ span the exact same solution space of $y''-y=0$).
- Section 2.3 (constant coefficients) begins at the bottom of slide 3.

> [!warning] Watch out
> Superposition holds **only** for linear **homogeneous** ODEs: $\tfrac12x^2$ and $\tfrac12x^2+x$ solve $y''=1$, but their sum gives $y''=2$.

> [!question]- Check (slide 3): Show $y_1=\cosh x$, $y_2=\sinh x$ form a basis for $y''-y=0$ and solve $y(0)=2$, $y'(0)=-3$.
> Both satisfy $y''=y$, and $W=\cosh^2x-\sinh^2x=1\neq 0\implies$ basis.
> $y=c_1\cosh x+c_2\sinh x\implies c_1=y(0)=2$, $c_2=y'(0)=-3$. Answer: $y=2\cosh x-3\sinh x$.

## 3. Constant coefficients, second order (slides 4–7)

### Slide 4 · Characteristic equation and distinct real roots
![[math501_lecture_02_math501_chapter_2_p004.jpg]]
- Substituting $y=e^{\lambda x}$ factors out $e^{\lambda x}\neq 0$, reducing $y''+ay'+by=0$ to $\lambda^2+a\lambda+b=0$; $a^2-4b>0$ gives two independent exponentials $e^{\lambda_1x},e^{\lambda_2x}$.

> [!question]- Check (slide 4): Solve the IVP $y''-y'-6y=0$, $y(0)=1$, $y'(0)=8$.
> $(\lambda-3)(\lambda+2)=0\implies y=c_1e^{3x}+c_2e^{-2x}$.
> $c_1+c_2=1$, $3c_1-2c_2=8\implies c_1=2$, $c_2=-1$. Answer: $y=2e^{3x}-e^{-2x}$.

### Slide 5 · Repeated root via reduction of order
![[math501_lecture_02_math501_chapter_2_p005.jpg]]
- Why $u'$ and $u$ drop out in $y_2=u(x)e^{\lambda x}$: at a double root $\lambda=-a/2$, both the polynomial $\lambda^2+a\lambda+b$ and its derivative $2\lambda+a$ vanish, leaving $u''e^{\lambda x}=0\implies u=x$.

> [!question]- Check (slide 5): Use reduction of order from $y_1=e^{2x}$ on $y''-4y'+4y=0$ to derive $y_2$.
> $y_2=ue^{2x}\implies (u''+4u'+4u-4u'-8u+4u)e^{2x}=u''e^{2x}=0\implies u''=0$.
> Choosing $u=x$ gives $y_2=xe^{2x}$, with $W=e^{4x}\neq 0$.

### Slide 6 · Repeated-root IVP and complex roots
![[math501_lecture_02_math501_chapter_2_p006.jpg]]
- For $\lambda=\alpha\pm i\beta$ ($\alpha=-a/2$, $\beta=\tfrac12\sqrt{4b-a^2}$), Euler's formula $e^{i\beta x}=\cos\beta x+i\sin\beta x$ combines the complex solutions into the real basis $e^{\alpha x}\cos\beta x$, $e^{\alpha x}\sin\beta x$.

> [!question]- Check (slide 6): Solve the IVPs (a) $4y''+4y'+y=0$, $y(0)=2$, $y'(0)=1$; (b) $y''-4y'+13y=0$, $y(0)=1$, $y'(0)=8$.
> (a) $(2\lambda+1)^2=0\implies y=(c_1+c_2x)e^{-x/2}$; $c_1=2$, $-\tfrac12c_1+c_2=1\implies c_2=2$: $y=(2+2x)e^{-x/2}$.
> (b) $\lambda=2\pm 3i\implies y=e^{2x}(c_1\cos 3x+c_2\sin 3x)$; $c_1=1$, $2c_1+3c_2=8\implies c_2=2$: $y=e^{2x}(\cos 3x+2\sin 3x)$.

### Slide 7 · Pure imaginary roots and intro to order $n$
![[math501_lecture_02_math501_chapter_2_p007.jpg]]
- When $\alpha=0$ ($\lambda=\pm i\beta$), $e^{0x}=1$ so solutions oscillate with constant amplitude (neither grow nor decay).
- Section 2.4 (order $n$ with constant coefficients) starts at the bottom of slide 7.

> [!question]- Check (slide 7): Solve $y''+9y=0$, $y(0)=3$, $y'(0)=-6$. Does it grow, decay, or neither?
> $\lambda=\pm 3i\implies y=c_1\cos 3x+c_2\sin 3x$; $c_1=3$, $3c_2=-6\implies c_2=-2$: $y=3\cos 3x-2\sin 3x$.
> Since $\alpha=0$, it **neither grows nor decays** (constant amplitude $\sqrt{13}$).

## 4. Constant coefficients, order $n$ (slides 8–9)

### Slide 8 · Higher-order characteristic polynomials
![[math501_lecture_02_math501_chapter_2_p008.jpg]]
- Always verify you have exactly **$n$** basis functions for an order-$n$ ODE (multiplicity $k$ yields $1,x,\dots,x^{k-1}$ times the root's exponential/trig pair).
- **Factoring cubics (beyond slides):** for a monic integer cubic, test divisors of the constant term for one real root $r$, divide by $(\lambda-r)$, then solve the quadratic.

> [!question]- Check (slide 8): Solve $y'''-3y'+2y=0$, $y(0)=2$, $y'(0)=0$, $y''(0)=7$.
> $\lambda^3-3\lambda+2=(\lambda-1)^2(\lambda+2)=0\implies y=c_1e^x+c_2xe^x+c_3e^{-2x}$.
> $c_1+c_3=2$, $c_1+c_2-2c_3=0$, $c_1+2c_2+4c_3=7\implies c_1=c_2=c_3=1$. Answer: $y=e^x+xe^x+e^{-2x}$.

### Slide 9 · Repeated complex roots and non-homogeneous structure
![[math501_lecture_02_math501_chapter_2_p009.jpg]]
- Section 2.5 starts at the bottom of slide 9: every solution of $y''+Py'+Qy=R$ has the form $y=y_h+y_p$, where $y_p$ is any one particular solution.
- Apply initial conditions to the **full** $y=y_h+y_p$, never to $y_h$ alone.

> [!question]- Check (slide 9): (a) Solve $y^{(4)}+8y''+16y=0$. (b) Given $y_p=2x$ solves $y''+4y=8x$, solve the IVP $y(0)=1$, $y'(0)=0$.
> (a) $(\lambda^2+4)^2=0\implies \lambda=\pm 2i$ (mult. 2): $y=c_1\cos 2x+c_2\sin 2x+c_3x\cos 2x+c_4x\sin 2x$.
> (b) $y=c_1\cos 2x+c_2\sin 2x+2x$; $y(0)=c_1=1$, $y'(0)=2c_2+2=0\implies c_2=-1$: $y=\cos 2x-\sin 2x+2x$.

## 5. Variation of parameters (slides 10–12)

### Slide 10 · Derivation and the $2\times 2$ system
![[math501_lecture_02_math501_chapter_2_p010.jpg]]
- **Skipped algebra on slide 10:** two unknowns $(u_1,u_2)$ allow one free condition $u_1'y_1+u_2'y_2=0$ (eliminating $u_1'',u_2''$); the $u_1,u_2$ terms drop out because $y_1,y_2$ solve the homogeneous ODE, leaving $u_1'y_1'+u_2'y_2'=R$.
- Cramer's rule / elimination on the system divides by $W=y_1y_2'-y_1'y_2\neq 0$ to yield $u_1'=-y_2R/W$ and $u_2'=y_1R/W$ (take integration constants $0$).

> [!warning] Slide error
> Slide 10 says "Solving the system of equations (2.5a) and (2.5b)" — the system directly above is **(2.7a) and (2.7b)**. Also remember $u_1$ carries the **minus** sign.

> [!question]- Check (slide 10): For $y''-3y'+2y=e^{3x}$ ($y_1=e^x$, $y_2=e^{2x}$), solve the system (2.7a)–(2.7b) by elimination to find $y_p$.
> $u_1'e^x+u_2'e^{2x}=0$, $u_1'e^x+2u_2'e^{2x}=e^{3x}\implies u_2'=e^x$, $u_1'=-e^{2x}$.
> $u_1=-\tfrac12e^{2x}$, $u_2=e^x\implies y_p=-\tfrac12e^{3x}+e^{3x}=\tfrac12e^{3x}$.

### Slide 11 · Variation of parameters with non-standard forcing
![[math501_lecture_02_math501_chapter_2_p011.jpg]]
- Use variation of parameters whenever $R(x)$ is outside the undetermined-coefficients table ($\sec$, $\tan$, $1/x$, $\ln x$, etc.)—it works for any continuous $R$.

> [!question]- Check (slide 11): Find the general solution of $y''+y=\tan x$ on $(-\tfrac\pi2,\tfrac\pi2)$.
> $y_1=\cos x$, $y_2=\sin x$, $W=1$.
> $u_1=-\int\frac{\sin^2x}{\cos x}\,dx=-\ln\lvert\sec x+\tan x\rvert+\sin x$; $u_2=\int\sin x\,dx=-\cos x$.
> The $\sin x\cos x$ terms cancel: $y=c_1\cos x+c_2\sin x-\cos x\,\ln\lvert\sec x+\tan x\rvert$.

### Slide 12 · Standard form before reading $R(x)$
![[math501_lecture_02_math501_chapter_2_p012.jpg]]
- Any piece of $y_p$ proportional to $y_1$ or $y_2$ can be absorbed into $y_h$.

> [!warning] Watch out
> Divide by the leading coefficient of $y''$ **first** before identifying $R(x)$ (on slide 12: $4y''-\dots=2e^{3x/2}\implies R=\tfrac12e^{3x/2}$, not $2e^{3x/2}$).

> [!question]- Check (slide 12): Find the general solution of $2y''-4y'+2y=\dfrac{2e^x}{x}$ ($x>0$).
> Divide by 2: $y''-2y'+y=\dfrac{e^x}{x}\implies R=\dfrac{e^x}{x}$; $y_1=e^x$, $y_2=xe^x$, $W=e^{2x}$.
> $u_1=-\int 1\,dx=-x$, $u_2=\int\tfrac1x\,dx=\ln x\implies y_p=-xe^x+xe^x\ln x$ (absorb $-xe^x$ into $c_2xe^x$).
> Answer: $y=c_1e^x+c_2xe^x+xe^x\ln x$.

## 6. Undetermined coefficients (slides 13–17)

### Slide 13 · Trial table and rules
![[math501_lecture_02_math501_chapter_2_p013.jpg]]
- **Always solve $y_h$ first** so you can check the **modification rule**: if any term in your trial $y_p$ solves the homogeneous ODE, multiply the entire group by $x$ (single root) or $x^2$ (double root).

> [!warning] Watch out
> - For $\sin\beta x$ or $\cos\beta x$, always include **both** $\cos\beta x$ and $\sin\beta x$.
> - For a degree-$n$ polynomial, include all powers down to the constant term.

> [!question]- Check (slide 13): Write only the form of $y_p$. For $y''-3y'+2y=R$: (a) $R=xe^{3x}$, (b) $R=5e^{2x}$, (c) $R=x^2+\cos x$. For $y''-4y'+4y=e^{2x}$: (d).
> First ODE ($y_h=c_1e^x+c_2e^{2x}$): (a) $(A_1x+A_0)e^{3x}$; (b) $Kxe^{2x}$ ($\lambda=2$ single root); (c) $A_2x^2+A_1x+A_0+C\cos x+D\sin x$.
> (d) $\lambda=2$ is a double root ($y_h=(c_1+c_2x)e^{2x}$), so $y_p=Kx^2e^{2x}$.

### Slide 14 · Polynomial forcing example
![[math501_lecture_02_math501_chapter_2_p014.jpg]]
- Equate coefficients power-by-power from highest degree downward—the system is triangular and solves in one pass.

> [!question]- Check (slide 14): Solve $y''+2y'+5y=5x^2-x+10$, $y(0)=3$, $y'(0)=2$.
> $\lambda=-1\pm 2i\implies y_h=e^{-x}(c_1\cos 2x+c_2\sin 2x)$. Trial $y_p=Ax^2+Bx+C$ gives $5A=5$, $4A+5B=-1$, $2A+2B+5C=10\implies y_p=x^2-x+2$.
> $y(0)=c_1+2=3\implies c_1=1$; $y'(0)=-c_1+2c_2-1=2\implies c_2=2$. Answer: $y=e^{-x}(\cos 2x+2\sin 2x)+x^2-x+2$.

### Slide 15 · Why the modification rule is needed (resonance)
![[math501_lecture_02_math501_chapter_2_p015.jpg]]
- **Why naive guesses fail (beyond slides):** if $e^{3x}$ already solves $y''-2y'-3y=0$, plugging $Ae^{3x}$ yields $0\cdot A=2e^{3x}$ (impossible). Multiplying by $x$ creates non-canceling derivative terms via the product rule.
- For harmonic forcing matching the natural frequency ($\pm i\beta$), the factor $x$ causes unbounded growth (**resonance**).

> [!question]- Check (slide 15): Solve the IVP $y''+4y=8\cos 2x$, $y(0)=1$, $y'(0)=0$.
> $y_h=c_1\cos 2x+c_2\sin 2x$; $\pm 2i$ are single roots, so $y_p=x(A\cos 2x+B\sin 2x)$.
> $y_p''+4y_p=-4A\sin 2x+4B\cos 2x=8\cos 2x\implies A=0,\ B=2\implies y_p=2x\sin 2x$.
> $y(0)=c_1=1$, $y'(0)=2c_2=0\implies y=\cos 2x+2x\sin 2x$.

### Slide 16 · Zero-root overlap with polynomial forcing
![[math501_lecture_02_math501_chapter_2_p016.jpg]]
- Watch for $\lambda=0$ (no $y$ term in the ODE): since $1=e^{0x}$ is in $y_h$, any polynomial trial $A_nx^n+\dots+A_0$ overlaps $y_h$ and must be multiplied by $x$ (or $x^2$ if $y'$ is also absent).

> [!question]- Check (slide 16): Find the general solution of $y''-3y'=18x$.
> $\lambda(\lambda-3)=0\implies y_h=c_1+c_2e^{3x}$. Because $\lambda=0$ is a single root, multiply $Ax+B$ by $x$: $y_p=Ax^2+Bx$.
> $2A-3(2Ax+B)=18x\implies A=-3,\ B=-2$. Answer: $y=c_1+c_2e^{3x}-3x^2-2x$.

### Slide 17 · Superposition of forcing terms
![[math501_lecture_02_math501_chapter_2_p017.jpg]]
- For $R=f_1+\dots+f_N$, solve one $y_{p_j}$ per term (checking the modification rule separately for each term) and add them.

> [!question]- Check (slide 17): Find the general solution of $y''+3y'+2y=10\sin x+12e^x$.
> $y_h=c_1e^{-x}+c_2e^{-2x}$. For $10\sin x$: $y_{p_1}=A\cos x+B\sin x\implies A+3B=0$, $B-3A=10\implies y_{p_1}=-3\cos x+\sin x$.
> For $12e^x$: $y_{p_2}=Ke^x\implies 6K=12\implies y_{p_2}=2e^x$. Answer: $y=c_1e^{-x}+c_2e^{-2x}-3\cos x+\sin x+2e^x$.

## 7. Euler's differential equation (slides 18–22)

### Slide 18 · Section 2.5 exercises and Euler Method 1 ($x=e^t$)
![[math501_lecture_02_math501_chapter_2_p018.jpg]]
- Top of slide 18 holds §2.5 exercises (i–iv).
- **Chain rule for $t=\ln x$ ($x>0$):** $\dfrac{dt}{dx}=\dfrac1x\implies xy'=\dfrac{dz}{dt}=z'$ and $x^2y''=z''-z'$, converting $x^2y''+Axy'+By=0$ into constant-coefficient $z''+(A-1)z'+Bz=0$.

> [!question]- Check (slide 18): Solve exercise i: $y''+2y'=2x^3+\cos 4x+1$.
> $y_h=c_1+c_2e^{-2x}$ ($\lambda=0,-2$). Polynomial ($\lambda=0$ overlap): $y_{p_1}=x(Ax^3+Bx^2+Cx+D)\implies \tfrac14x^4-\tfrac12x^3+\tfrac34x^2-\tfrac14x$.
> Cosine: $y_{p_2}=E\cos 4x+F\sin 4x\implies -\tfrac{1}{20}\cos 4x+\tfrac{1}{40}\sin 4x$. Sum $y_h+y_{p_1}+y_{p_2}$.

### Slide 19 · Euler's equation via $x=e^t$ (example)
![[math501_lecture_02_math501_chapter_2_p019.jpg]]
- After solving the constant-coefficient ODE in $t$, substitute $e^{\lambda t}=x^\lambda$ and $t=\ln x$ back before applying initial conditions at $x_0>0$.

> [!question]- Check (slide 19): Solve $x^2y''-xy'-3y=0$, $y(1)=3$, $y'(1)=1$ ($x>0$) via $x=e^t$.
> $z''-2z'-3z=0\implies (\lambda-3)(\lambda+1)=0\implies z=c_1e^{3t}+c_2e^{-t}\implies y=c_1x^3+c_2x^{-1}$.
> $c_1+c_2=3$, $3c_1-c_2=1\implies c_1=1$, $c_2=2$. Answer: $y=x^3+\dfrac2x$.

### Slide 20 · Euler Method 2 ($y=x^\lambda$) and distinct real roots
![[math501_lecture_02_math501_chapter_2_p020.jpg]]
- Substituting $y=x^\lambda$ directly gives $\lambda(\lambda-1)+A\lambda+B=\lambda^2+(A-1)\lambda+B=0$ without changing variables.

> [!warning] Watch out
> - Divide first so the coefficient of $x^2y''$ is **1**.
> - The middle coefficient is **$(A-1)$**, not $A$.

> [!question]- Check (slide 20): Solve $2x^2y''+3xy'-y=0$, $y(1)=3$, $y'(1)=0$ ($x>0$) using $y=x^\lambda$.
> $2\lambda(\lambda-1)+3\lambda-1=2\lambda^2+\lambda-1=(2\lambda-1)(\lambda+1)=0\implies \lambda=\tfrac12,-1$.
> $y=c_1x^{1/2}+c_2x^{-1}$; $c_1+c_2=3$, $\tfrac12c_1-c_2=0\implies c_1=2$, $c_2=1$. Answer: $y=2\sqrt x+\dfrac1x$.

### Slide 21 · Repeated and complex roots in Euler's equation
![[math501_lecture_02_math501_chapter_2_p021.jpg]]
- **Where $\ln x$ comes from (missing on slide 21):** Method 1's $t=\ln x$ maps $te^{\gamma t}\mapsto x^\gamma\ln x$ (repeated root) and $e^{\alpha t}\cos\beta t,\,e^{\alpha t}\sin\beta t\mapsto x^\alpha\cos(\beta\ln x),\,x^\alpha\sin(\beta\ln x)$ (complex roots).

> [!warning] Watch out
> For a repeated root $\gamma$, the second solution gets **$\ln x$** ($x^\gamma\ln x$), **not** an extra factor of $x$.

> [!question]- Check (slide 21): Solve $x^2y''+5xy'+4y=0$, $y(1)=1$, $y'(1)=1$ ($x>0$).
> $\lambda^2+4\lambda+4=(\lambda+2)^2=0\implies y=c_1x^{-2}+c_2x^{-2}\ln x$.
> $y'=-2c_1x^{-3}+c_2x^{-3}(1-2\ln x)$; at $x=1$ ($\ln 1=0$): $c_1=1$, $-2c_1+c_2=1\implies c_2=3$. Answer: $y=\dfrac{1+3\ln x}{x^2}$.

### Slide 22 · Euler's equation: complex-root example
![[math501_lecture_02_math501_chapter_2_p022.jpg]]
- When differentiating $x^\alpha\cos(\beta\ln x)$ for an IVP, apply both the product rule and $\dfrac{d}{dx}(\beta\ln x)=\dfrac{\beta}{x}$ (at $x=1$, $\ln 1=0$ simplifies $\cos 0=1$, $\sin 0=0$).

> [!question]- Check (slide 22): Solve $x^2y''+3xy'+5y=0$, $y(1)=2$, $y'(1)=4$ ($x>0$).
> $\lambda^2+2\lambda+5=0\implies \lambda=-1\pm 2i\implies y=x^{-1}\big(c_1\cos(2\ln x)+c_2\sin(2\ln x)\big)$.
> $y(1)=c_1=2$; $y'(1)=-c_1+2c_2=4\implies c_2=3$. Answer: $y=\dfrac{2\cos(2\ln x)+3\sin(2\ln x)}{x}$.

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
> $W=-x$; $W(1)=-1\neq 0\implies$ independent.

> [!question]- 2. Solve $y''+6y'+9y=0$.
> $(\lambda+3)^2=0\implies y=(c_1+c_2x)e^{-3x}$.

> [!question]- 3. Find the general solution of $y'''-y''+y'-y=0$.
> $(\lambda-1)(\lambda^2+1)=0\implies y=c_1e^x+c_2\cos x+c_3\sin x$.

> [!question]- 4. Find the general solution of $y''+4y'+3y=e^{-x}$.
> $y_h=c_1e^{-x}+c_2e^{-3x}$; single-root overlap $\implies y_p=Axe^{-x}$, $2A=1\implies A=\tfrac12$. Answer: $y=c_1e^{-x}+c_2e^{-3x}+\tfrac12xe^{-x}$.

> [!question]- 5. Find the general solution of $y''+2y'+y=2e^x+3e^{-x}$.
> Double root $-1$: $y_h=(c_1+c_2x)e^{-x}$; $y_{p_1}=\tfrac12e^x$, $y_{p_2}=\tfrac32x^2e^{-x}$. Answer: $y=(c_1+c_2x)e^{-x}+\tfrac12e^x+\tfrac32x^2e^{-x}$.

> [!question]- 6. Solve $x^2y''-3xy'+4y=0$, $y(1)=1$, $y'(1)=0$ ($x>0$).
> $(\lambda-2)^2=0\implies y=c_1x^2+c_2x^2\ln x$; $c_1=1$, $2+c_2=0\implies y=x^2-2x^2\ln x$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L01 - First order differential equations]]. Next: [[MATH501 L03 - The Laplace transform]]
- Full step-by-step notes (PDF): [MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_02/MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_02/MATH501_Lecture_02_Higher_Order_Linear_ODEs.pdf`
- Original chapter notes (PDF): [Math501 Chapter 2.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_02/Math501%20Chapter%202.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_02/Math501 Chapter 2.pdf`
- Quiz: [[MATH501 L02 - Higher order linear ODEs - quiz]]

Slides not embedded: none.
