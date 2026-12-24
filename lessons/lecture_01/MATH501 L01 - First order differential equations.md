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
- A power on a derivative does not raise the order: $(y')^4$ is still first order.
- An equation with no unknown function (true for all $x$) is an identity, not a differential equation.

> [!question]- Check (slide 2): Classify as ODE, PDE, or neither, and give the order: (a) $\dfrac{d^2\theta}{dt^2}+\dfrac gL\sin\theta=0$, (b) $\dfrac{\partial u}{\partial t}=k\,\dfrac{\partial^2u}{\partial x^2}$, (c) $(y''')^2+x\,(y')^5=e^x$, (d) $\dfrac{d}{dx}\sin x=\cos x$.
> (a) ODE, order 2 ($t$ only). (b) PDE, order 2 ($x$ and $t$). (c) ODE, order 3 (powers 2 and 5 do not raise order). (d) Neither—an identity with no unknown function.

### Slide 3 · Linearity, homogeneity, and verifying a solution
![[math501_lecture_01_math501_chapter_1_p003.jpg]]
- Linear means $a_n(x)y^{(n)}+\dots+a_1(x)y'+a_0(x)y=b(x)$: no powers/products of $y,y',\dots$ and no $y$ inside nonlinear functions; **homogeneous** means $b(x)\equiv 0$.
- Verifying $\phi(x)=x^{-3/2}$ in $4x^2y''+12xy'+3y=0$ ($x>0$): $\phi'=-\tfrac32x^{-5/2}$, $\phi''=\tfrac{15}{4}x^{-7/2}\implies (15-18+3)x^{-3/2}=0$.

> [!warning] Watch out
> - Row 6 on slide 3: $y^{(5)}+\sin^4(2x)\,y^{(9)}+3\cos x=0$ has **order 9** (not 5) and $b(x)=-3\cos x$, so it is **non-homogeneous**.
> - Here "homogeneous" applies only to linear ODEs; section 5 uses the word with a different meaning.

> [!question]- Check (slide 3): Give order, linearity, and (if linear) homogeneity: (a) $x^3y'''-(\cos x)y'+y=0$, (b) $y\,y'+x=0$, (c) $y''+e^y=x$, (d) $(1+x^2)y''+\dfrac yx=\ln x$. Also verify $\phi(x)=x^2\ln x$ solves $x^2y''-3xy'+4y=0$ ($x>0$).
> (a) Order 3, linear, homogeneous ($b\equiv 0$). (b) Order 1, nonlinear ($y\,y'$). (c) Order 2, nonlinear ($e^y$). (d) Order 2, linear, non-homogeneous ($b=\ln x$).
> Verification: $\phi'=2x\ln x+x$, $\phi''=2\ln x+3\implies x^2(2\ln x+3)-3x(2x\ln x+x)+4x^2\ln x=(2-6+4)x^2\ln x+(3-3)x^2=0$.

## 2. General solution, IVP, existence and uniqueness (slides 4–5)

### Slide 4 · General solution, particular solution, and IVP
![[math501_lecture_01_math501_chapter_1_p004.jpg]]
- An $n$-th order IVP prescribes $n$ conditions all at the same point $x_0$: find the general solution ($n$ constants), plug in the conditions, and solve for the constants.
- Direct-integration example: $y''=e^{2x}+1$, $y(1)=0$, $y'(1)=2\implies y=\tfrac14e^{2x}+\tfrac{x^2}{2}+c_1x+c_2$ with $c_1=1-\tfrac12e^2$, $c_2=\tfrac14e^2-\tfrac32$.

> [!question]- Check (slide 4): Find the general solution of $y''=12x^2-4\sin 2x$ and solve the IVP $y(0)=1$, $y'(0)=3$.
> Integrate twice: $y'=4x^3+2\cos 2x+c_1$, $y=x^4+\sin 2x+c_1x+c_2$.
> $y'(0)=2+c_1=3\implies c_1=1$; $y(0)=c_2=1$. Answer: $y=x^4+\sin 2x+x+1$.

### Slide 5 · Existence and uniqueness theorem (and start of separable ODEs)
![[math501_lecture_01_math501_chapter_1_p005.jpg]]
- Workflow: compute $\partial f/\partial y$, locate discontinuities of $f$ or $\partial f/\partial y$, and pick a rectangle $R\ni(x_0,y_0)$ avoiding them (on slide: $f=x^2+x/y$, $\partial f/\partial y=-x/y^2$ fail only on $y=0$, so $R=(0,2)\times(2,4)$ works at $(1,3)$).
- Section 1.2 (separable ODEs) begins at the bottom of slide 5.

> [!warning] Watch out
> The theorem is **local** (on some $(x_0-h,x_0+h)$) and **one-directional**: if hypotheses fail, there may be one, many, or no solutions—e.g. $y'=3y^{2/3}$, $y(0)=0$ has both $y\equiv 0$ and $y=x^3$.

> [!question]- Check (slide 5): For $y'=x\,y^{1/3}$, does existence and uniqueness apply at (a) $y(2)=1$, (b) $y(0)=0$? Also solve $y'=\dfrac{e^x}{2y}$, $y(0)=-3$ explicitly.
> $f=xy^{1/3}$ is continuous everywhere, but $\partial f/\partial y=\dfrac{x}{3y^{2/3}}$ fails on $y=0$.
> (a) Yes: $R=(1,3)\times(\tfrac12,2)$ avoids $y=0$, giving a unique local solution. (b) No: every rectangle around $(0,0)$ hits $y=0$; in fact $y\equiv 0$ and $y=\pm\dfrac{\lvert x\rvert^3}{3\sqrt3}$ all solve it.
> Separable IVP: $2y\,dy=e^x\,dx\implies y^2=e^x+c$; $y(0)=-3\implies c=8$ and minus root: $y=-\sqrt{e^x+8}$.

## 3. Separable equations (slide 6)

### Slide 6 · Separable ODEs and excluded constant solutions
![[math501_lecture_01_math501_chapter_1_p006.jpg]]
- Separate $\dfrac{dy}{g(y)}=f(x)\,dx$, integrate both sides, and add **one** constant $c$ on one side only.
- An answer solved for $y$ is **explicit**; a relation in $x,y$ is **implicit**.

> [!warning] Watch out
> Dividing by $g(y)$ assumes $g(y)\neq 0$. Every root $y_0$ of $g(y_0)=0$ gives a constant solution $y\equiv y_0$ that may be missing from the $c$-family (e.g. $y\equiv 0$ in $y'=y^2e^{-x}$).

> [!question]- Check (slide 6): Find all solutions of $y'=2x(y-1)^2$, then give the solutions for $y(0)=2$ and $y(0)=1$.
> For $y\neq 1$: $(y-1)^{-2}dy=2x\,dx\implies -\dfrac{1}{y-1}=x^2+c\implies y=1-\dfrac{1}{x^2+c}$. Excluded zero $g(y)=0$ gives $y\equiv 1$ (no $c$ produces it).
> $y(0)=2\implies c=-1\implies y=1+\dfrac{1}{1-x^2}$ on $(-1,1)$. $y(0)=1\implies y\equiv 1$.

## 4. First order linear equations (slides 7–8)

### Slide 7 · Standard form and integrating factor
![[math501_lecture_01_math501_chapter_1_p007.jpg]]
- Top of slide 7 has §1.2 exercises. For linear ODEs, multiply standard form $y'+p(x)y=q(x)$ by $\mu(x)=e^{\int p(x)\,dx}$ so the LHS collapses to $(\mu y)'=\mu q$.
- Any nonzero constant multiple of $\mu$ cancels out and gives the same family, so omit $+c$ inside $\int p\,dx$.

> [!warning] Watch out
> Always divide by the coefficient of $y'$ to reach standard form **before** computing $\mu$. Add the integration constant $c$ only after integrating $\mu q$.

> [!question]- Check (slide 7): Solve $xy'+3y=x^2$ ($x>0$) via an integrating factor. What changes if you use $5\mu$?
> Standard form: $y'+\dfrac3x y=x\implies \mu=e^{3\ln x}=x^3$. Then $(x^3y)'=x^4\implies x^3y=\dfrac{x^5}{5}+c\implies y=\dfrac{x^2}{5}+\dfrac{c}{x^3}$.
> Using $5\mu=5x^3$ multiplies every line by $5$, yielding the exact same family with $c=c_1/5$.

### Slide 8 · Linear ODE examples and IVPs
![[math501_lecture_01_math501_chapter_1_p008.jpg]]
- Keep the integrating factor inside $y=\mu^{-1}\left(\int \mu q\,dx + c\right)$: the constant $c$ gets multiplied by $\mu(x)^{-1}$, not left bare.

> [!question]- Check (slide 8): Solve the IVP $y'-\dfrac{y}{x}=x\,e^x$, $y(1)=0$ ($x>0$).
> $\mu=e^{-\ln x}=\dfrac1x\implies \left(\dfrac yx\right)'=e^x\implies \dfrac yx=e^x+c\implies y=xe^x+cx$.
> $y(1)=e+c=0\implies c=-e$, so $y=x(e^x-e)$.

## 5. Homogeneous equations (slides 9–12)

### Slide 9 · Homogeneous functions of degree $n$
![[math501_lecture_01_math501_chapter_1_p009.jpg]]
- Test $f(\alpha x,\alpha y)=\alpha^n f(x,y)$ for all $\alpha\neq 0$: every term must scale by the exact same power of $\alpha$ (a nonzero constant $+1$ breaks homogeneity unless all other terms have degree $0$).

> [!question]- Check (slide 9): Which are homogeneous, and of what degree? (a) $\dfrac{\sqrt{x^4+y^4}}{x+y}$, (b) $\dfrac{x^3+xy^2}{x-y}$, (c) $xy+1$.
> (a) $\alpha^2/\alpha=\alpha^1\implies$ homogeneous, degree 1. (b) $\alpha^3/\alpha=\alpha^2\implies$ homogeneous, degree 2. (c) $\alpha^2xy+1\neq \alpha^n(xy+1)\implies$ not homogeneous.

### Slide 10 · Homogeneous first-order ODEs
![[math501_lecture_01_math501_chapter_1_p010.jpg]]
- $y'=f(x,y)$ is a homogeneous ODE iff $f$ is homogeneous of **degree 0**, equivalently $y'=g(y/x)$ (shortcut: divide numerator and denominator by the highest power of $x$).

> [!warning] Watch out
> This "homogeneous" ($y'=g(y/x)$) is **not** the "homogeneous linear" ($b\equiv 0$) of section 1.

> [!question]- Check (slide 10): Which ODEs are homogeneous? Write $g(t)$ where $y'=g(y/x)$: (a) $y'=\dfrac{x^2+y^2}{xy}$, (b) $y'=\dfrac{x^2+y}{x}$, (c) $y'=\dfrac{y-\sqrt{x^2+y^2}}{x}$ ($x>0$).
> (a) Degree 0: $g(t)=\dfrac1t+t$. (b) Not homogeneous ($f(\alpha x,\alpha y)=\alpha x+y/x$; it is linear). (c) For $x>0$, $\sqrt{x^2+y^2}=x\sqrt{1+(y/x)^2}\implies g(t)=t-\sqrt{1+t^2}$.

### Slide 11 · Substitution $v=y/x$
![[math501_lecture_01_math501_chapter_1_p011.jpg]]
- Setting $y=vx$ gives $y'=v+xv'$, turning $y'=g(y/x)$ into the separable ODE $xv'=g(v)-v$, i.e. $\displaystyle\int\frac{dv}{g(v)-v}=\ln\lvert x\rvert+c$.

> [!question]- Check (slide 11): Solve the IVP $y'=\dfrac{x^2+y^2}{xy}$, $y(1)=2$.
> $y=vx\implies v+xv'=\dfrac1v+v\implies xv'=\dfrac1v\implies v\,dv=\dfrac{dx}{x}\implies v^2=2\ln\lvert x\rvert+C\implies y^2=x^2(2\ln\lvert x\rvert+C)$.
> $y(1)=2\implies C=4$; positive root near $x=1$: $y=x\sqrt{2\ln x+4}$ for $x>e^{-2}$.

### Slide 12 · Homogeneous IVPs and lost straight-line solutions
![[math501_lecture_01_math501_chapter_1_p012.jpg]]
- Dividing by $g(v)-v$ can drop straight-line solutions $y=v_0x$ where $g(v_0)=v_0$.
- In slide 12's second example ($y(1)=2$), the IVP solution $y=-x\ln(e^{-2}-\ln\lvert x\rvert)$ lives on the single interval containing $x_0=1$: $0<x<e^{e^{-2}}\approx 1.145$.

> [!warning] Watch out
> Always check $g(v_0)=v_0$: in the third example ($y'=y^2/x^2-y/x+1$), $y=x$ ($v_0=1$) is a solution omitted by $y=x-\dfrac{x}{\ln\lvert x\rvert+c}$.

> [!question]- Check (slide 12): Solve $xy'=y+x\cos^2\!\left(\dfrac yx\right)$ ($x>0$), $y(1)=\dfrac\pi4$, and list all lost straight-line solutions.
> $y=vx\implies xv'=\cos^2v\implies \sec^2v\,dv=\dfrac{dx}{x}\implies \tan(y/x)=\ln x+c$.
> $y(1)=\tfrac\pi4\implies c=1\implies y=x\arctan(\ln x+1)$.
> Lost lines ($\cos v_0=0$): $y=\left(\dfrac\pi2+k\pi\right)x$, $k\in\mathbb Z$.

## 6. Equations of the form $y'=F(Ax+By+C)$ (slides 13–14)

### Slide 13 · Linear-argument substitution $u=Ax+By+C$
![[math501_lecture_01_math501_chapter_1_p013.jpg]]
- Differentiating $u=Ax+By+C$ gives $u'=A+BF(u)$, which is autonomous and separable: $\displaystyle\int\frac{du}{BF(u)+A}=x+c$.

> [!warning] Watch out
> The slide's first IVP solution $y=4x+\sqrt3\tan(\sqrt3 x)$ blows up at $x=\pm\dfrac{\pi}{2\sqrt3}\approx\pm 0.907$ even though $f(x,y)$ is smooth everywhere—confirming existence is only local.

> [!question]- Check (slide 13): Solve the IVP $y'=(2x+y)^2+7$, $y(0)=3$ explicitly.
> $u=2x+y\implies u'=2+u^2+7=u^2+9\implies \dfrac13\arctan\!\left(\dfrac u3\right)=x+c$.
> $u(0)=3\implies c=\dfrac{\pi}{12}\implies y=3\tan\!\left(3x+\dfrac\pi4\right)-2x$ on $\left(-\dfrac\pi4,\dfrac\pi{12}\right)$.

## 7. Exact equations (slides 14–16)

### Slide 14 · Finishing $y'=\sin(2x+2y+1)$ and exact equations test
![[math501_lecture_01_math501_chapter_1_p014.jpg]]
- **Top of slide 14 (skipped integral trick):** $\dfrac{1}{\sin u+1}=\dfrac{\sin u-1}{-\cos^2u}=\sec^2u-\sec u\tan u$, which integrates to $\tan u-\sec u$. Excluded zeros $\sin u=-1$ give lost lines $y=-x-\tfrac12-\tfrac\pi4+k\pi$.
- **Exactness (§1.5):** $M\,dx+N\,dy=0$ is exact iff $\dfrac{\partial M}{\partial y}=\dfrac{\partial N}{\partial x}$ (on a simply connected region), because both equal the mixed partial $u_{xy}=u_{yx}$ of a potential $u(x,y)$ with $du=0$.
- **When $M_y\neq N_x$ (beyond slides):** if $\dfrac{M_y-N_x}{N}=h(x)$ depends on $x$ alone, $\mu(x)=e^{\int h(x)\,dx}$ makes the ODE exact (symmetrically $\dfrac{N_x-M_y}{M}=k(y)\implies \mu(y)=e^{\int k(y)\,dy}$).

> [!warning] Watch out
> Keep minus signs inside $M$ and $N$: in $(\dots)\,dx-(4y-x)\,dy=0$, $N=-(4y-x)=x-4y$.

> [!question]- Check (slide 14): (a) Solve $y'=\cos(x+y)$ and list lost lines. (b) From potential $u(x,y)=x^3y^2+e^xy$, write its exact ODE and the solution through $(0,2)$.
> (a) $u=x+y\implies u'=1+\cos u=2\cos^2(u/2)\implies \tan\dfrac{x+y}{2}=x+c$; lost lines ($1+\cos u=0$): $y=-x+\pi+2k\pi$.
> (b) $M=u_x=3x^2y^2+e^xy$, $N=u_y=2x^3y+e^x$ ($M_y=N_x=6x^2y+e^x$); through $(0,2)$: $x^3y^2+e^xy=2$.

### Slide 15 · Finding the potential function $u(x,y)$
![[math501_lecture_01_math501_chapter_1_p015.jpg]]
- You may start from either $u_x=M$ (add $\phi(y)$) or $u_y=N$ (add $\psi(x)$)—pick whichever integral is simpler.
- When matching the other partial derivative, all cross-variable terms must cancel; if an $x$ remains in $\phi'(y)$, recheck exactness or algebra.

> [!warning] Watch out
> Write the general solution as the level curve **$u(x,y)=c$**, not just the function $u(x,y)$ alone.

> [!question]- Check (slide 15): Verify exactness and solve $(y\cos x+2xe^y)\,dx+(\sin x+x^2e^y-1)\,dy=0$ starting from $u_y=N$.
> $M_y=\cos x+2xe^y=N_x$ (exact). Integrating $N$ in $y$: $u=y\sin x+x^2e^y-y+\psi(x)$.
> $u_x=y\cos x+2xe^y+\psi'(x)=M\implies \psi'(x)=0$. Answer: $y\sin x+x^2e^y-y=c$.

### Slide 16 · Exact equations IVP
![[math501_lecture_01_math501_chapter_1_p016.jpg]]
- For an exact IVP, find $u(x,y)=c$ on a simply connected domain containing $(x_0,y_0)$ (e.g. $y>0$ for $\ln y$), then plug in $(x_0,y_0)$ to fix $c$.

> [!question]- Check (slide 16): Solve the IVP $\dfrac{2x}{y}\,dx+\left(3y^2-\dfrac{x^2}{y^2}\right)dy=0$, $y(1)=1$.
> $M_y=-\dfrac{2x}{y^2}=N_x$ on $y>0$. $u=\int\dfrac{2x}{y}\,dx=\dfrac{x^2}{y}+\phi(y)$; $u_y=-\dfrac{x^2}{y^2}+\phi'(y)=N\implies \phi'(y)=3y^2\implies \phi=y^3$.
> At $(1,1)$: $c=1+1=2$. Answer: $\dfrac{x^2}{y}+y^3=2$.

## 8. Bernoulli equation (slides 17–18)

### Slide 17 · Bernoulli linearization $v=y^{1-\alpha}$
![[math501_lecture_01_math501_chapter_1_p017.jpg]]
- Dividing $y'+p(x)y=q(x)y^\alpha$ ($\alpha\neq 0,1$) by $y^\alpha$ and setting $v=y^{1-\alpha}$ (so $v'=(1-\alpha)y^{-\alpha}y'$) yields the linear ODE $v'+(1-\alpha)p(x)v=(1-\alpha)q(x)$.

> [!warning] Watch out
> If $\alpha>0$, dividing by $y^\alpha$ drops the constant solution **$y\equiv 0$**. Also, slide 17 writes only the $+$ root for $y=(2/(5x)+cx^4)^{-1/2}$; the full general solution keeps $\pm$.

> [!question]- Check (slide 17): Find all solutions of $y'+\dfrac yx=xy^2$ for $x>0$.
> Bernoulli ($\alpha=2$), $v=y^{-1}\implies v'-\dfrac vx=-x$. Integrating factor $\mu=\dfrac1x\implies \left(\dfrac vx\right)'=-1\implies v=cx-x^2$.
> Answer: $y=\dfrac{1}{cx-x^2}$ together with the lost solution $y\equiv 0$.

### Slide 18 · Bernoulli IVP example
![[math501_lecture_01_math501_chapter_1_p018.jpg]]
- When $\alpha<0$, $y\equiv 0$ is not a solution (division by zero in the ODE). Always check the sign of $y(x_0)$ when taking an even root back from $v=y^{1-\alpha}$.

> [!question]- Check (slide 18): Solve the IVP $y'+y=\dfrac xy$, $y(0)=1$.
> Bernoulli ($\alpha=-1$), $v=y^2\implies v'+2v=2x$. With $\mu=e^{2x}$, $(e^{2x}v)'=2xe^{2x}\implies v=x-\tfrac12+ce^{-2x}$.
> $v(0)=1\implies c=\tfrac32$; positive root since $y(0)=1>0$: $y=\sqrt{x-\tfrac12+\tfrac32e^{-2x}}$ (valid for all $x$ since $\min v=\tfrac12\ln 3>0$).

## 9. Riccati equation (slides 19–20)

### Slide 19 · Riccati equation and $y=\phi+1/u$
![[math501_lecture_01_math501_chapter_1_p019.jpg]]
- Always verify the given particular solution $\phi(x)$ first; $y=\phi+z$ gives Bernoulli ($\alpha=2$), whereas $y=\phi+\dfrac1u$ goes straight to linear.
- **General linear ODE for $u$ (beyond slides):** substituting $y=\phi+\dfrac1u$ into $y'+py=qy^2+r$ cancels $\phi'+p\phi=q\phi^2+r$ and multiplies by $-u^2$ to give $u'+(2q\phi-p)u=-q$ (useful sanity check).

> [!warning] Watch out
> The known solution $y=\phi$ is never recovered by $y=\phi+\dfrac1u$ for any finite $c$—always list $y=\phi$ alongside the general family.

> [!question]- Check (slide 19): Verify $\phi(x)=\dfrac1x$ solves $y'=y^2-\dfrac yx-\dfrac{1}{x^2}$ ($x>0$) and find all solutions via $y=\phi+\dfrac1u$.
> Verify: $\phi'=-\dfrac{1}{x^2}=\dfrac{1}{x^2}-\dfrac{1}{x^2}-\dfrac{1}{x^2}$.
> Set $y=\dfrac1x+\dfrac1u$: $-\dfrac{u'}{u^2}=\dfrac{1}{xu}+\dfrac{1}{u^2}\implies u'+\dfrac ux=-1\implies (xu)'=-x\implies u=\dfrac{C-x^2}{2x}$.
> All solutions: $y=\dfrac1x+\dfrac{2x}{C-x^2}$ and $y=\dfrac1x$.

### Slide 20 · Completing the Riccati example
![[math501_lecture_01_math501_chapter_1_p020.jpg]]
- Clearing fractions in $\dfrac{1}{-\tfrac13+c/x^3}=\dfrac{3x^3}{3c-x^3}$ makes pole locations (and maximal existence intervals) immediately visible.

> [!question]- Check (slide 20): Using $y=1+\dfrac{3x^3}{3c-x^3}$ for $y'=\dfrac{y^2+y-2}{x}$, find the IVP solutions for (a) $y(1)=2$ and (b) $y(1)=1$.
> (a) $2=1+\dfrac{3}{3c-1}\implies 3c=4\implies y=1+\dfrac{3x^3}{4-x^3}$ on $(0,4^{1/3})$.
> (b) $\dfrac{3}{3c-1}=0$ has no solution; the IVP solution is the singular/known solution $y\equiv 1$.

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
> Integrate three times: $y=-e^{-x}+k_1x^2+k_2x+k_3$.

> [!question]- 2. Solve the IVP $y'=\dfrac{3x^2}{3y^2-4}$, $y(1)=0$.
> Separable: $y^3-4y=x^3+c$; $y(1)=0\implies c=-1$. Implicit answer: $y^3-4y=x^3-1$.

> [!question]- 3. Solve $y'+\dfrac{2y}{x}=\dfrac{\cos x}{x^2}$, $y(\pi)=0$.
> Linear: $\mu=x^2\implies (x^2y)'=\cos x\implies x^2y=\sin x+C$; $y(\pi)=0\implies C=0$. Answer: $y=\dfrac{\sin x}{x^2}$ on $(0,\infty)$.

> [!question]- 4. Find the general solution of $\dfrac{dy}{dx}=\dfrac{x^2-3y^2}{2xy}$.
> Homogeneous: $xv'=\dfrac{1-5v^2}{2v}\implies -\tfrac15\ln\lvert 1-5v^2\rvert=\ln\lvert x\rvert+c\implies x^5-5x^3y^2=C$.

> [!question]- 5. Is $(9x^2+y-1)\,dx-(4y-x)\,dy=0$ exact? If yes, solve it.
> $M=9x^2+y-1$, $N=x-4y$: $M_y=1=N_x$ (exact). $u=3x^3+xy-x-2y^2=c$.

> [!question]- 6. Solve $y'+4xy=2e^{-x^2}\sqrt y$.
> Bernoulli ($\alpha=\tfrac12$), $v=\sqrt y$: $v'+2xv=e^{-x^2}\implies (e^{x^2}v)'=1\implies v=(x+c)e^{-x^2}$.
> Answer: $y=(x+c)^2e^{-2x^2}$ ($x\ge -c$) and $y\equiv 0$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Next lecture: [[MATH501 L02 - Higher order linear ODEs]]
- Full step-by-step notes (PDF): [MATH501_Lecture_01_First_Order_ODEs.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_01/MATH501_Lecture_01_First_Order_ODEs.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_01/MATH501_Lecture_01_First_Order_ODEs.pdf`
- Original chapter notes (PDF): [Math501 Chapter 1.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_01/Math501%20Chapter%201.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_01/Math501 Chapter 1.pdf`
- Quiz: [[MATH501 L01 - First order differential equations - quiz]]

Slides not embedded: 1 (title page).
