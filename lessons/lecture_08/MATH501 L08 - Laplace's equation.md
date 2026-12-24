---
course: MATH 501 Advanced Engineering Mathematics
lecture: 8
title: Laplace's equation
tags: [math501, lecture]
slides: lectures/lecture_08/Math501 Chapter 8.pdf
full_notes: lecture_notes/lecture_08/MATH501_Lecture_08_Laplace_Equation.pdf
---
# MATH 501 · Lecture 8 · Laplace's equation

> [!summary] In short
> - The Laplacian is $\nabla^2u=u_{xx}+u_{yy}$ ($+u_{zz}$ in 3D); solutions of Laplace's equation $\nabla^2u=0$ are **harmonic**.
> - A **Dirichlet problem** seeks a harmonic $u$ on $D$ matching boundary data $f$ on $\partial D$.
> - Eigenvalue BVP $y''+\lambda y=0$, $y(0)=y(L)=0$ has nontrivial solutions iff $\lambda_n=\dfrac{n^2\pi^2}{L^2}$, $y_n=\sin\dfrac{n\pi x}{L}$ ($n\ge 1$).
> - Sines are orthogonal on $[0,L]$: $\int_0^L\sin\frac{m\pi x}{L}\sin\frac{n\pi x}{L}\,dx=0$ ($m\neq n$) and $\dfrac L2$ ($m=n$).
> - Rectangle with top data $u(x,K)=f(x)$ and three zero edges: $u=\sum c_n\sin\frac{n\pi x}{L}\sinh\frac{n\pi y}{L}$, $c_n=\dfrac{2}{L\sinh(n\pi K/L)}\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$.

The slide numbers below are the pages of the Chapter 8 PDF (page 1 is printed page 110).

## 1. Laplacian, Laplace's equation, and harmonic functions (slide 1)

### Slide 1 · Laplacian and harmonic functions
![[math501_lecture_08_math501_chapter_8_p001.jpg]]
- **Intuition (beyond the slides):** $u_{xx}=-u_{yy}$ forces opposite curvatures (a saddle), so a non-constant harmonic function has no interior local extrema (**maximum principle**)—physically, $u$ is a steady-state temperature with hottest/coldest points on the boundary.
- Only pure second partials ($u_{xx}, u_{yy}, u_{zz}$) enter $\nabla^2u$; mixed partials like $u_{xy}$ never appear.

> [!warning] Watch out
> - Do not confuse the Laplacian $\nabla^2$ or Laplace's PDE $\nabla^2u=0$ with Lecture 3's Laplace transform.
> - $\nabla^2u=0$ must hold at *every* point of the region; vanishing along a line is not harmonic.

> [!question]- Check (slide 1): (a) Test whether $u_1=x^3-3xy^2$ and $u_2=x^2y+xy^2$ are harmonic on $\mathbb R^2$. (b) Find all $k$ making $u=\cos(2x)\cosh(ky)$ harmonic. (c) Show $u=r^{-1}=(x^2+y^2+z^2)^{-1/2}$ is harmonic on $\mathbb R^3\setminus\{\mathbf 0\}$.
> (a) $u_1$: $u_{xx}=6x$, $u_{yy}=-6x$, sum $0$ (harmonic). $u_2$: $u_{xx}=2y$, $u_{yy}=2x$, sum $2(x+y)$ vanishes only on $y=-x$ (not harmonic).
> (b) $u_{xx}=-4u$, $u_{yy}=k^2u\implies (k^2-4)u=0\implies k=\pm 2$ (trig frequency in $x$ matches hyperbolic rate in $y$).
> (c) $u_x=-xr^{-3}$, $u_{xx}=-r^{-3}+3x^2r^{-5}$; summing symmetrically over $x,y,z$ gives $-3r^{-3}+3(x^2+y^2+z^2)r^{-5}=-3r^{-3}+3r^{-3}=0$ for $r\neq 0$.

## 2. Dirichlet problem and the eigenvalue problem (slides 2–3)

### Slide 2 · Dirichlet problem, two-point BVPs, and Case i
![[math501_lecture_08_math501_chapter_8_p002.jpg]]
- **Dirichlet vs. Neumann (beyond the slides):** Dirichlet prescribes $u=f$ (edge temperature); Neumann prescribes $\partial u/\partial n$ (heat flux; insulated edge $=0$). On bounded domains, Dirichlet solutions are unique by the maximum principle (the difference of two solutions is harmonic and $0$ on $\partial D$, hence $0$ everywhere).
- Unlike an IVP (always unique for continuous coefficients), a two-point BVP can have $0$, $1$, or infinitely many solutions.

> [!question]- Check (slide 2): (a) On the unit disk $x^2+y^2<1$ with $f(x,y)=x^2$, verify $u=\tfrac12(1+x^2-y^2)$ solves the Dirichlet problem, and explain why $u=x^2$ fails. (b) Solve $y''+y=0$ with $y(0)=0$ and (i) $y(\pi/2)=1$, (ii) $y(\pi)=1$, (iii) $y(\pi)=0$.
> (a) $u_{xx}+u_{yy}=1-1=0$, and on $x^2+y^2=1$ ($y^2=1-x^2$), $u=\tfrac12(1+x^2-(1-x^2))=x^2$. By contrast, $x^2$ has $\nabla^2(x^2)=2\neq 0$.
> (b) $y=c_2\sin x$: (i) $c_2=1$ (unique: $\sin x$); (ii) $0=1$ (no solution); (iii) any $c_2$ ($\infty$ solutions—here $\lambda=1$ is an eigenvalue for $L=\pi$).

### Slide 3 · Cases ii–iii and eigenvalue summary
![[math501_lecture_08_math501_chapter_8_p003.jpg]]
- **Skipped steps:**
  - *Why $\cosh/\sinh$ in Case ii:* $e^{\pm sx}=\cosh(sx)\pm\sinh(sx)$, and $\cosh 0=1,\ \sinh 0=0$ isolate $c_1=0$ immediately.
  - *Why $\sinh z\neq 0$ for $z>0$:* $\sinh z=0\iff e^{2z}=1\iff z=0$.
  - *Why $n\ge 1$:* $n=0$ gives $\lambda=0$ (trivial), and $-n$ only flips the sign of $\sin(n\pi x/L)$.
- **Other BCs (beyond the slides):** $y'(0)=y'(L)=0$ gives $\lambda_0=0$ ($y_0=1$) and $\lambda_n=n^2\pi^2/L^2$ ($y_n=\cos\frac{n\pi x}{L}$); $y(0)=y'(L)=0$ gives $\lambda_n=\frac{(2n-1)^2\pi^2}{4L^2}$ ($y_n=\sin\frac{(2n-1)\pi x}{2L}$).

> [!warning] Watch out
> - Eigenvalue $\lambda_n=(n\pi/L)^2$ is squared; the sine frequency $n\pi/L$ is not.
> - This summary applies *only* to $y(0)=y(L)=0$; other BCs can allow $\lambda=0$ as an eigenvalue.

> [!question]- Check (slide 3): (a) For $y''+\lambda y=0$, $y(0)=y(3)=0$, find all eigenvalues/eigenfunctions and confirm $\lambda=-4$ and $\lambda=0$ yield only $y=0$. (b) For which lengths $L>0$ is $\lambda=9$ an eigenvalue?
> (a) $L=3\implies \lambda_n=n^2\pi^2/9$, $y_n=\sin(n\pi x/3)$ ($n\ge 1$). For $\lambda=-4$: $y=c_2\sinh(2x)$ and $\sinh 6\neq 0\implies c_2=0$. For $\lambda=0$: $y=c_1x$, $3c_1=0\implies y=0$.
> (b) $n^2\pi^2/L^2=9\implies L=n\pi/3$ ($n=1,2,3,\dots$), so the interval ends at a zero of $\sin(3x)$.

## 3. Orthogonality of the sines (slide 4)

### Slide 4 · Orthogonality integral on [0, L]
![[math501_lecture_08_math501_chapter_8_p004.jpg]]
- Orthogonality isolates one coefficient at a time from an infinite sine series: multiply by $\sin(m\pi x/L)$ and integrate over $[0,L]$, leaving only the $n=m$ term scaled by $L/2$.
- When the data is already a finite sum of eigenfunctions $\sum b_n\sin(n\pi x/L)$, orthogonality simply matches each $b_n$ directly.

> [!warning] Slide error
> The slide writes "if $m$ is an integer" in (i) and "integers such that $m\neq n$" in (ii)—too broad. Both must be **positive** integers ($m,n\ge 1$):
> - (i) fails at $m=0$ (integrand $\sin^2 0=0$ gives $0$, not $L/2$, and the formula divides by $m$).
> - (ii) fails at $n=-m\neq 0$ (divides by $m+n=0$; e.g. $L=1, m=1, n=-1$ gives $-\tfrac12$, not $0$).
> Where used in Chapter 8, $m,n=1,2,3,\dots$, so all applications remain valid.

> [!question]- Check (slide 4): Evaluate explicitly via trig identities: (a) $\displaystyle\int_0^3\sin^2\!\left(\frac{2\pi x}{3}\right)dx$ and (b) $\displaystyle\int_0^2\sin\!\left(\frac{\pi x}{2}\right)\sin\!\left(\frac{3\pi x}{2}\right)dx$, and verify against the rule.
> (a) $\frac12\int_0^3\bigl(1-\cos\frac{4\pi x}{3}\bigr)dx=\frac12\bigl[x-\frac{3}{4\pi}\sin\frac{4\pi x}{3}\bigr]_0^3=\frac32$ (matches $L/2$ for $L=3, m=n=2$).
> (b) $\frac12\int_0^2[\cos(\pi x)-\cos(2\pi x)]\,dx=\frac12\bigl[\frac1\pi\sin(\pi x)-\frac{1}{2\pi}\sin(2\pi x)\bigr]_0^2=0$ (matches $0$ for $m=1\neq n=3$).

## 4. Dirichlet problem for a rectangle: separation of variables (slides 5–7)

### Slide 5 · Separation of variables and homogeneous edges
![[math501_lecture_08_math501_chapter_8_p005.jpg]]
- Since $X''(x)/X(x)$ depends only on $x$ and $-Y''(y)/Y(y)$ depends only on $y$, both must equal one constant; call it $-\lambda$ so the variable with **two** zero edges gets the eigenvalue ODE $X''+\lambda X=0$.
- Keep the nonhomogeneous edge $u(x,K)=f(x)$ aside until the superposition step—it does not split into a condition on $Y$ alone.

> [!question]- Check (slide 5): Separate $u_{xx}+u_{yy}=0$ on $0<x<3,\ 0<y<5$ with $u(0,y)=u(3,y)=u(x,0)=0$, $u(x,5)=f(x)$ into two ODEs and boundary conditions. Which variable gets the eigenvalue problem?
> $u=X(x)Y(y)\implies \frac{X''}{X}=-\frac{Y''}{Y}=-\lambda$, giving $X''+\lambda X=0$ and $Y''-\lambda Y=0$.
> Nontrivial $u$ forces $X(0)=0$, $X(3)=0$, and $Y(0)=0$. $X$ has two zero conditions, so $X$ gets the eigenvalue BVP ($L=3$).

### Slide 6 · Solving X and Y, superposition, and projection
![[math501_lecture_08_math501_chapter_8_p006.jpg]]
- $Y(0)=0$ kills $k_1\cosh$, leaving $Y_n(y)=\sinh(n\pi y/L)$ and fundamental modes $u_n(x,y)=\sin(n\pi x/L)\sinh(n\pi y/L)$.
- Notice both $\sin$ and $\sinh$ share the *same* frequency $n\pi/L$ from the zero-bounded side $L$, which makes $(u_n)_{xx}=-(n\pi/L)^2u_n$ cancel $(u_n)_{yy}=+(n\pi/L)^2u_n$.

> [!warning] Watch out
> $L$ (the side carrying two zero edges) appears inside *both* $\sin(n\pi x/L)$ and $\sinh(n\pi y/L)$. The other dimension $K$ enters only when evaluating $y=K$.

> [!question]- Check (slide 6): Continue $L=3$: write the fundamental solutions $u_n(x,y)$ and directly verify $\nabla^2 u_n=0$ and all three zero edges.
> $\lambda_n=n^2\pi^2/9$, $X_n=\sin(n\pi x/3)$, $Y_n=\sinh(n\pi y/3)\implies u_n=\sin\frac{n\pi x}{3}\sinh\frac{n\pi y}{3}$.
> With $a=n\pi/3$: $(u_n)_{xx}=-a^2u_n$, $(u_n)_{yy}=a^2u_n\implies \nabla^2 u_n=0$; $\sin 0=\sin(n\pi)=\sinh 0=0$ satisfy all three zero edges.

### Slide 7 · Coefficient formula and Example 1 setup
![[math501_lecture_08_math501_chapter_8_p007.jpg]]
- **Fourier sine link (beyond the slides):** $c_n=b_n/\sinh(n\pi K/L)$, where $b_n=\frac2L\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$ are the Fourier sine coefficients of $f$.
- Inside the rectangle ($y<K$), $\sinh(n\pi y/L)/\sinh(n\pi K/L)\approx e^{-n\pi(K-y)/L}$ decays exponentially fast; corner mismatches ($f(0)\neq 0$ or $f(L)\neq 0$) slow convergence only right on the top edge ($O(1/n)$).
- Example 1 ($0<x<\pi, 0<y<2\pi$, top data $\sin x+\sin 3x$) starts in the lower half.

> [!warning] Watch out
> Never omit $\sinh(n\pi K/L)$ from the denominator of $c_n$; without it, $u(x,K)$ is scaled by the wrong factor.

> [!question]- Check (slide 7): Solve $u_{xx}+u_{yy}=0$ on $0<x<2,\ 0<y<1$ with $u=0$ on left, right, bottom and $u(x,1)=3$. Also find $c_n$ on $0<x<1,\ 0<y<2$ with top data $u(x,2)=x$.
> First ($L=2, K=1$): $\int_0^2 3\sin\frac{n\pi x}{2}\,dx=\frac{6}{n\pi}(1-(-1)^n)$ gives $0$ (even $n$) and $\frac{12}{n\pi}$ (odd $n$), so $u=\sum_{n\text{ odd}}\dfrac{12}{n\pi\sinh(n\pi/2)}\sin\frac{n\pi x}{2}\sinh\frac{n\pi y}{2}$.
> Second ($L=1, K=2$): integrating by parts gives $\int_0^1 x\sin(n\pi x)\,dx=\frac{(-1)^{n+1}}{n\pi}$, so $c_n=\dfrac{2(-1)^{n+1}}{n\pi\sinh(2n\pi)}$.

## 5. Example: data on the top edge (slides 8–9)

### Slide 8 · Solving Example 1 (top edge, modes n = 1, 3)
![[math501_lecture_08_math501_chapter_8_p008.jpg]]
- **Skipped step:** the left-hand side equals $\pi/2$ for $m=1,3$ (and $0$ otherwise) by slide 4's orthogonality with $L=\pi$: $\int_0^\pi\sin^2(mx)\,dx=\pi/2$ while cross-terms vanish.
- **Shortcut:** since $f(x)=1\cdot\sin x+1\cdot\sin(3x)$ is already a finite eigenfunction sum, match $c_1\sinh(2\pi)=1$ and $c_3\sinh(6\pi)=1$ directly.

> [!warning] Watch out
> The denominator uses $\sinh(nK)=\sinh(2\pi n)$ ($\sinh 2\pi$ for $n=1$, $\sinh 6\pi$ for $n=3$), whereas the $y$-factor stays $\sinh(ny)$ ($\sinh y$, $\sinh 3y$).

> [!question]- Check (slide 8): (a) Why does $u=\sin x\sinh y+\sin(3x)\sinh(3y)$ fail Example 1? (b) Solve on $0<x<2,\ 0<y<3$ with three zero edges and $u(x,3)=4\sin(\pi x)-\sin(\frac{5\pi x}{2})$.
> (a) It satisfies $\nabla^2u=0$ and all three zero edges, but at $y=2\pi$ it gives $\sinh(2\pi)\sin x+\sinh(6\pi)\sin(3x)\neq \sin x+\sin(3x)$ because it forgot to divide by $\sinh(2\pi n)$.
> (b) $L=2\implies X_n=\sin(n\pi x/2)$, $Y_n=\sinh(n\pi y/2)$. Matching modes $n=2$ ($\sin\pi x$) and $n=5$ ($\sin\frac{5\pi x}{2}$) at $y=3$: $u=\dfrac{4}{\sinh(3\pi)}\sin(\pi x)\sinh(\pi y)-\dfrac{1}{\sinh(15\pi/2)}\sin\!\left(\frac{5\pi x}{2}\right)\sinh\!\left(\frac{5\pi y}{2}\right)$.

### Slide 9 · Completing Example 1 and setting up Example 2 (right edge)
![[math501_lecture_08_math501_chapter_8_p009.jpg]]
- Top finishes Example 1; Example 2 ($0<x<\pi, 0<y<1$, zero on bottom/top/left, data on right $x=\pi$) swaps the roles of $x$ and $y$.
- Because the two zero edges are now in $y$, the slide sets the separation constant to $+\lambda$ (instead of $-\lambda$) so $Y''+\lambda Y=0$ gets the sines and $X''-\lambda X=0$ gets $\sinh$.

> [!question]- Check (slide 9): Solve $u_{xx}+u_{yy}=0$ on $0<x<2,\ 0<y<\pi$ with $u(x,0)=u(x,\pi)=u(0,y)=0$ and $u(2,y)=3\sin(4y)$.
> Two zero edges in $y$ ($L=\pi$): $Y''+\lambda Y=0\implies \lambda_n=n^2,\ Y_n=\sin(ny)$; $X''-n^2X=0$ with $X(0)=0\implies X_n=\sinh(nx)$.
> At $x=2$: $3\sin(4y)=\sum c_n\sinh(2n)\sin(ny)\implies c_4=3/\sinh 8$, others $0$: $u(x,y)=\dfrac{3}{\sinh 8}\sinh(4x)\sin(4y)$.

## 6. Example: data on the right edge (slides 10–11)

### Slide 10 · Right-edge X-solution and orthogonality projection
![[math501_lecture_08_math501_chapter_8_p010.jpg]]
- **Skipped steps:** evaluating $X_n(x)=\sinh(n\pi x)$ at $x=\pi$ gives $\sinh(n\pi\cdot\pi)=\sinh(n\pi^2)$; orthogonality on $[0,1]$ has $L/2=\tfrac12$, yielding $5(\tfrac12)=\tfrac52$ for $m=1$ and $-\tfrac12$ for $m=2$.

> [!warning] Slide error
> Top of slide 10 prints $Y_n(x)=\sin(n\pi y)$—it must be $Y_n(y)=\sin(n\pi y)$, since $Y$ is a function of $y$.

> [!question]- Check (slide 10): On $0<x<2,\ 0<y<\pi$ with $u(x,0)=u(x,\pi)=u(0,y)=0$, replace the right-edge data by $u(2,y)=y(\pi-y)$. Find $c_n$ and $u(x,y)$.
> $u=\sum c_n\sinh(nx)\sin(ny)$ with $c_n=\dfrac{2}{\pi\sinh(2n)}\int_0^\pi(\pi y-y^2)\sin(ny)\,dy$.
> Integrating by parts twice (both boundary terms vanish): $\int_0^\pi(\pi y-y^2)\sin(ny)\,dy=\dfrac{2(1-(-1)^n)}{n^3}$, which is $0$ for even $n$ and $4/n^3$ for odd $n$.
> Thus $u(x,y)=\sum_{n\text{ odd}}\dfrac{8}{\pi n^3\sinh(2n)}\sinh(nx)\sin(ny)$ (fast $O(1/n^3)$ decay because $y(\pi-y)=0$ at $y=0,\pi$).

### Slide 11 · Finishing Example 2 and starting Example 3 (left edge)
![[math501_lecture_08_math501_chapter_8_p011.jpg]]
- Top completes Example 2; Example 3 ($0<x<4, 0<y<2$, data $u(0,y)=\sin(\pi y)$ on the left edge) still gives $Y$ the sines ($L=2\implies Y_n=\sin(n\pi y/2)$).
- Key twist: the single zero condition of $X$ is at the *far* end $X(4)=0$ instead of $X(0)=0$, so $\cosh$ will not drop out.

> [!warning] Slide error
> Bottom of slide 11 repeats the misprint $Y_n(x)=\sin\!\left(\dfrac{n\pi y}{2}\right)$—it must be $Y_n(y)=\sin\!\left(\dfrac{n\pi y}{2}\right)$.

> [!question]- Check (slide 11): In Example 3 ($0\le y\le 2$), which eigenfunction index $n$ matches $u(0,y)=\sin(\pi y)$, and why doesn't $\beta_1$ vanish in $X(x)=\beta_1\cosh\frac{n\pi x}{2}+\beta_2\sinh\frac{n\pi x}{2}$?
> Writing $\sin(\pi y)=\sin\frac{2\pi y}{2}$ gives $n=2$. Because the zero condition is $X(4)=0$ (not $X(0)=0$), $\sinh(2n\pi)\neq 0$, so both $\beta_1\cosh(2n\pi)$ and $\beta_2\sinh(2n\pi)$ survive and relate via $\beta_1=-\beta_2\tanh(2n\pi)$.

## 7. Example: data on the left edge (slides 12–13)

### Slide 12 · Far-end zero condition X(4) = 0 and coefficient calculation
![[math501_lecture_08_math501_chapter_8_p012.jpg]]
- Solving $X(4)=0$ gives $X_n(x)=\sinh\frac{n\pi x}{2}-\tanh(2n\pi)\cosh\frac{n\pi x}{2}$; at $x=0$, $\sinh 0=0$ and $\cosh 0=1$ leave $X_n(0)=-\tanh(2n\pi)$.
- Orthogonality on $[0,2]$ has $L/2=1$, isolating $m=2$ with $-c_2\tanh(4\pi)=1\implies c_2=-\coth(4\pi)$.

> [!question]- Check (slide 12): Solve $u_{xx}+u_{yy}=0$ on $0<x<1,\ 0<y<\pi$ with $u(x,0)=u(x,\pi)=u(1,y)=0$ and $u(0,y)=2\sin(3y)$, then rewrite in one $\sinh$.
> $Y_n=\sin(ny)$ ($L=\pi$), $X(1)=0\implies X_n=\sinh(nx)-\tanh(n)\cosh(nx)$, $X_n(0)=-\tanh n$.
> Matching $n=3$: $-c_3\tanh 3=2\implies c_3=-2\coth 3$, so $u=2[\cosh(3x)-\coth(3)\sinh(3x)]\sin(3y)=\dfrac{2\sinh(3(1-x))}{\sinh 3}\sin(3y)$.

### Slide 13 · Final solution, compact $\sinh(a(L-x))$ form, and multi-edge data
![[math501_lecture_08_math501_chapter_8_p013.jpg]]
- **Compact far-end rule:** using $\sinh(a-b)=\sinh a\cosh b-\cosh a\sinh b$, a zero at $x=L$ directly yields $\sinh(a(L-x))$: here $\cosh(\pi x)-\coth(4\pi)\sinh(\pi x)=\dfrac{\sinh(\pi(4-x))}{\sinh(4\pi)}$, so $u=\dfrac{\sinh(\pi(4-x))}{\sinh(4\pi)}\sin(\pi y)$.
- **Data on multiple edges (beyond the slides):** split into one subproblem per nonzero edge (setting the other edges to $0$) and sum $u=u_A+u_B+\dots$ by linearity.

> [!warning] Slide error
> The first displayed formula on slide 13 closes its parenthesis in the wrong place: $u=-\coth(4\pi)\bigl(\sinh(\pi x)-\tanh(4\pi)\cosh(\pi x)\sin(\pi y)\bigr)$ omits $\sin(\pi y)$ from the $\sinh(\pi x)$ term (making $u$ neither harmonic nor zero at $x=4$).
> Correct: $u=-\coth(4\pi)\bigl(\sinh(\pi x)-\tanh(4\pi)\cosh(\pi x)\bigr)\sin(\pi y)$. The "or equivalently" line below it is correct.

> [!question]- Check (slide 13): (a) Show the corrected forms on slide 13 equal $\dfrac{\sinh(\pi(4-x))}{\sinh(4\pi)}\sin(\pi y)$ and check all 4 BCs. (b) Solve on $0<x<\pi,\ 0<y<\pi$ with $u(0,y)=u(x,0)=0$, $u(x,\pi)=\sin x$, $u(\pi,y)=2\sin(2y)$.
> (a) Using $\coth(4\pi)\tanh(4\pi)=1$ gives $[\cosh(\pi x)-\frac{\cosh 4\pi}{\sinh 4\pi}\sinh(\pi x)]\sin(\pi y)=\frac{\sinh(4\pi-\pi x)}{\sinh 4\pi}\sin(\pi y)$; checks: $x=0\to\sin\pi y$, $x=4\to 0$, $y=0,2\to 0$.
> (b) Split $u=u_A+u_B$: top data $u_A=\dfrac{\sin x\sinh y}{\sinh\pi}$, right data $u_B=\dfrac{2\sinh(2x)\sin(2y)}{\sinh(2\pi)}$, so $u=\dfrac{\sin x\sinh y}{\sinh\pi}+\dfrac{2\sinh(2x)\sin(2y)}{\sinh(2\pi)}$.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Laplacian & Laplace's PDE | $\nabla^2u=u_{xx}+u_{yy}$ (2D) or $+u_{zz}$ (3D); harmonic $\iff \nabla^2u=0$ |
| Dirichlet problem | $\nabla^2u=0$ on $D$, $u=f$ on $\partial D$ |
| Eigenvalue BVP (8.1) | $y''+\lambda y=0$, $y(0)=y(L)=0\implies \lambda_n=\dfrac{n^2\pi^2}{L^2}$, $y_n=\sin\dfrac{n\pi x}{L}$ ($n\ge 1$) |
| Orthogonality ($m,n\ge 1$) | $\int_0^L\sin\frac{m\pi x}{L}\sin\frac{n\pi x}{L}\,dx=0$ ($m\neq n$), $\dfrac L2$ ($m=n$) |
| Separation of variables | $u=X(x)Y(y)$, $\dfrac{X''}{X}=-\dfrac{Y''}{Y}=$ const (2-zero side gets sines) |
| Top-edge rectangle solution | $u=\sum c_n\sin\frac{n\pi x}{L}\sinh\frac{n\pi y}{L}$, $c_n=\dfrac{2}{L\sinh(n\pi K/L)}\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$ |
| Hyperbolic identities | $\cosh z=\frac{e^z+e^{-z}}{2}$, $\sinh z=\frac{e^z-e^{-z}}{2}$, $\cosh 0=1$, $\sinh 0=0$ |
| Zero at far end $x=L$ | Use $\sinh(a(L-x))$ (equivalent to $\sinh(ax)-\tanh(aL)\cosh(ax)$) |

## Check yourself
> [!question]- 1. Is $u=\ln(x^2+y^2)$ harmonic for $(x,y)\neq(0,0)$?
> $u_x=\dfrac{2x}{x^2+y^2}\implies u_{xx}=\dfrac{2y^2-2x^2}{(x^2+y^2)^2}$. By symmetry $u_{yy}=\dfrac{2x^2-2y^2}{(x^2+y^2)^2}$. Sum $=0$: harmonic on $\mathbb R^2\setminus\{(0,0)\}$.

> [!question]- 2. Find eigenvalues and eigenfunctions of $y''+\lambda y=0$, $y(0)=y(4)=0$, and test $n=3$.
> $L=4$: $\lambda_n=n^2\pi^2/16$, $y_n=\sin(n\pi x/4)$ ($n\ge 1$). For $n=3$: $\lambda_3=9\pi^2/16$, $y_3=\sin(3\pi x/4)$, $y_3''=-\lambda_3 y_3$, $y_3(0)=y_3(4)=0$.

> [!question]- 3. Evaluate $\displaystyle\int_0^4\sin\frac{\pi x}{2}\sin\frac{3\pi x}{4}\,dx$ and $\displaystyle\int_0^4\sin^2\frac{3\pi x}{4}\,dx$ by orthogonality.
> With $L=4$, $\sin\frac{\pi x}{2}=\sin\frac{2\pi x}{4}$ ($m=2$) and $n=3$. First integral $=0$ ($m\neq n$); second $=L/2=2$ ($m=n=3$).

> [!question]- 4. Solve $u_{xx}+u_{yy}=0$ on $0<x<1,\ 0<y<1$ with $u=0$ on left, right, bottom and $u(x,1)=\sin(2\pi x)$.
> $L=K=1$: matching mode $n=2$ gives $c_2\sinh(2\pi)=1$, others $0\implies u=\dfrac{\sin(2\pi x)\sinh(2\pi y)}{\sinh(2\pi)}$.

> [!question]- 5. Solve $u_{xx}+u_{yy}=0$ on $0<x<\pi,\ 0<y<1$ with $u(0,y)=u(\pi,y)=u(x,1)=0$ and bottom data $u(x,0)=\sin x$.
> $X_n=\sin(nx)$; zero at far end $y=1$ gives $Y_n=\sinh(n(1-y))$. At $y=0$: $c_1\sinh 1=1$, others $0\implies u=\dfrac{\sin x\sinh(1-y)}{\sinh 1}$.

> [!question]- 6. On $0<x<5,\ 0<y<3$ with $u(0,y)=u(x,0)=u(x,3)=0$ and $u(5,y)=y$, which variable gets sines? Compute $c_n$.
> $Y$ has two zero edges ($L=3$), so $Y_n=\sin(n\pi y/3)$, $X_n=\sinh(n\pi x/3)$, and $u=\sum c_n\sinh\frac{n\pi x}{3}\sin\frac{n\pi y}{3}$.
> Integrating by parts: $\int_0^3 y\sin\frac{n\pi y}{3}\,dy=\dfrac{9(-1)^{n+1}}{n\pi}\implies c_n=\dfrac{2}{3\sinh(5n\pi/3)}\cdot\dfrac{9(-1)^{n+1}}{n\pi}=\dfrac{6(-1)^{n+1}}{n\pi\sinh(5n\pi/3)}$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L07 - Linear systems of ODEs]]
- Related: the characteristic equation and the three root cases are in [[MATH501 L02 - Higher order linear ODEs]]
- Quiz: [[MATH501 L08 - Laplace's equation - quiz]]
- Full step-by-step notes (PDF): [MATH501_Lecture_08_Laplace_Equation.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_08/MATH501_Lecture_08_Laplace_Equation.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_08/MATH501_Lecture_08_Laplace_Equation.pdf`
- Original chapter notes (PDF): [Math501 Chapter 8.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_08/Math501%20Chapter%208.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_08/Math501 Chapter 8.pdf`

Slides not embedded: none.
