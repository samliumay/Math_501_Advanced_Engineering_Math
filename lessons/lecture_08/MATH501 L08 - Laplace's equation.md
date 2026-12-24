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
> - **(a)** Compute $u_{xx}=1$ and $u_{yy}=-1$, so $\nabla^2u=1-1=0$ on the disk. On the boundary $x^2+y^2=1$ ($y^2=1-x^2$), $u=\tfrac12\bigl(1+x^2-(1-x^2)\bigr)=x^2=f(x,y)$. By contrast, $v=x^2$ matches $f$ on the boundary but is not harmonic ($\nabla^2 v=2\neq 0$).
> - **(b)** General solution $y=c_1\cos x+c_2\sin x$; $y(0)=0$ forces $c_1=0$, leaving $y=c_2\sin x$.
>   - (i) $y(\pi/2)=c_2\sin(\pi/2)=c_2=1$: unique solution $y=\sin x$.
>   - (ii) $y(\pi)=c_2\cdot 0=1$: impossible, **no solution**.
>   - (iii) $y(\pi)=c_2\cdot 0=0$: holds for every $c_2\in\mathbb R$, **infinitely many solutions** ($\lambda=1$ is an eigenvalue for $L=\pi$).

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
> - **(a) Eigenpairs ($L=3$):** $\lambda_n=\dfrac{n^2\pi^2}{9}$ and $y_n(x)=\sin\!\left(\dfrac{n\pi x}{3}\right)$ for $n=1,2,3,\dots$
> - **Test $\lambda=-4$:** $y''-4y=0\implies y=c_1\cosh(2x)+c_2\sinh(2x)$; $y(0)=c_1=0$, then $y(3)=c_2\sinh 6=0\implies c_2=0$ (since $\sinh 6\neq 0$), so $y\equiv 0$.
> - **Test $\lambda=0$:** $y''=0\implies y=c_1x+c_2$; $y(0)=c_2=0$, then $y(3)=3c_1=0\implies c_1=0$, so $y\equiv 0$.
> - **(b)** Set $\lambda_n=\dfrac{n^2\pi^2}{L^2}=9\implies \dfrac{n\pi}{L}=3\implies L=\dfrac{n\pi}{3}$ ($n=1,2,3,\dots$), i.e., $L$ must land on a positive zero of $\sin(3x)$.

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
> - **(a)** Using $\sin^2\theta=\tfrac12(1-\cos 2\theta)$:
>   $$\int_0^3\sin^2\!\left(\frac{2\pi x}{3}\right)dx=\frac12\int_0^3\left(1-\cos\frac{4\pi x}{3}\right)dx=\frac12\left[x-\frac{3}{4\pi}\sin\frac{4\pi x}{3}\right]_0^3=\frac12(3-0)=\frac32.$$
>   Matches the orthogonality rule $L/2=3/2$ (here $L=3,\ m=n=2$).
> - **(b)** Using $\sin A\sin B=\tfrac12[\cos(A-B)-\cos(A+B)]$:
>   $$\int_0^2\sin\!\left(\frac{\pi x}{2}\right)\sin\!\left(\frac{3\pi x}{2}\right)dx=\frac12\int_0^2\bigl(\cos(\pi x)-\cos(2\pi x)\bigr)\,dx=\frac12\left[\frac1\pi\sin(\pi x)-\frac{1}{2\pi}\sin(2\pi x)\right]_0^2=0.$$
>   Matches the orthogonality rule $0$ (here $L=2,\ m=1\neq n=3$).

## 4. Dirichlet problem for a rectangle: separation of variables (slides 5–7)

### Slide 5 · Separation of variables and homogeneous edges
![[math501_lecture_08_math501_chapter_8_p005.jpg]]
- Since $X''(x)/X(x)$ depends only on $x$ and $-Y''(y)/Y(y)$ depends only on $y$, both must equal one constant; call it $-\lambda$ so the variable with **two** zero edges gets the eigenvalue ODE $X''+\lambda X=0$.
- Keep the nonhomogeneous edge $u(x,K)=f(x)$ aside until the superposition step—it does not split into a condition on $Y$ alone.

> [!question]- Check (slide 5): Separate $u_{xx}+u_{yy}=0$ on $0<x<3,\ 0<y<5$ with $u(0,y)=u(3,y)=u(x,0)=0$, $u(x,5)=f(x)$ into two ODEs and boundary conditions. Which variable gets the eigenvalue problem?
> - Substitute $u(x,y)=X(x)Y(y)$ into $u_{xx}+u_{yy}=0$: $X''Y+XY''=0\implies \dfrac{X''(x)}{X(x)}=-\dfrac{Y''(y)}{Y(y)}=-\lambda$.
> - This splits into the two ODEs $X''+\lambda X=0$ and $Y''-\lambda Y=0$.
> - Homogeneous edges for a nontrivial $u$ ($X\not\equiv 0,\ Y\not\equiv 0$): $u(0,y)=X(0)Y(y)=0\implies X(0)=0$; $u(3,y)=X(3)Y(y)=0\implies X(3)=0$; $u(x,0)=X(x)Y(0)=0\implies Y(0)=0$.
> - Because $X$ carries **two** homogeneous conditions ($X(0)=X(3)=0$), $X$ gets the eigenvalue BVP (with $L=3$).

### Slide 6 · Solving X and Y, superposition, and projection
![[math501_lecture_08_math501_chapter_8_p006.jpg]]
- Solving $Y''-\lambda_n Y=0$ gives $Y(y)=k_1\cosh(n\pi y/L)+k_2\sinh(n\pi y/L)$; imposing the bottom zero edge $Y(0)=0$ kills $k_1\cosh$ (since $\cosh 0=1,\ \sinh 0=0$), leaving $Y_n(y)=\sinh(n\pi y/L)$ and fundamental modes $u_n(x,y)=\sin(n\pi x/L)\sinh(n\pi y/L)$.
- Notice both $\sin$ and $\sinh$ share the *same* frequency $n\pi/L$ from the zero-bounded side $L$, which makes $(u_n)_{xx}=-(n\pi/L)^2u_n$ cancel $(u_n)_{yy}=+(n\pi/L)^2u_n$ so every mode is harmonic.
- By linearity, superposing $u(x,y)=\sum_{n=1}^\infty c_n u_n(x,y)$ preserves Laplace's equation and all three zero edges while leaving the constants $c_n$ free to match the top data $u(x,K)=f(x)$.

> [!warning] Watch out
> $L$ (the side carrying two zero edges) appears inside *both* $\sin(n\pi x/L)$ and $\sinh(n\pi y/L)$. The other dimension $K$ enters only when evaluating $y=K$.

> [!question]- Check (slide 6): Continue $L=3$: write the fundamental solutions $u_n(x,y)$ and directly verify $\nabla^2 u_n=0$ and all three zero edges.
> - From $X''+\lambda X=0$, $X(0)=X(3)=0$: $\lambda_n=\dfrac{n^2\pi^2}{9}$ and $X_n(x)=\sin\dfrac{n\pi x}{3}$ ($n\ge 1$).
> - From $Y''-\dfrac{n^2\pi^2}{9}Y=0$ with $Y(0)=0$: $Y_n(y)=\sinh\dfrac{n\pi y}{3}$, so $u_n(x,y)=\sin\dfrac{n\pi x}{3}\sinh\dfrac{n\pi y}{3}$.
> - **Verify PDE:** Let $a=n\pi/3$. Then $(u_n)_{xx}=-a^2\sin(ax)\sinh(ay)=-a^2u_n$ and $(u_n)_{yy}=+a^2\sin(ax)\sinh(ay)=+a^2u_n$, so $\nabla^2u_n=-a^2u_n+a^2u_n=0$.
> - **Verify zero edges:** $u_n(0,y)=\sin 0\cdot\sinh(ay)=0$, $u_n(3,y)=\sin(n\pi)\cdot\sinh(ay)=0$, and $u_n(x,0)=\sin(ax)\cdot\sinh 0=0$.

### Slide 7 · Coefficient formula and Example 1 setup
![[math501_lecture_08_math501_chapter_8_p007.jpg]]
- **Fourier sine link (beyond the slides):** $c_n=b_n/\sinh(n\pi K/L)$, where $b_n=\frac2L\int_0^L f(x)\sin\frac{n\pi x}{L}\,dx$ are the Fourier sine coefficients of $f$.
- Inside the rectangle ($y<K$), $\sinh(n\pi y/L)/\sinh(n\pi K/L)\approx e^{-n\pi(K-y)/L}$ decays exponentially fast; corner mismatches ($f(0)\neq 0$ or $f(L)\neq 0$) slow convergence only right on the top edge ($O(1/n)$).
- Example 1 ($0<x<\pi, 0<y<2\pi$, top data $\sin x+\sin 3x$) starts in the lower half.

> [!warning] Watch out
> Never omit $\sinh(n\pi K/L)$ from the denominator of $c_n$; without it, $u(x,K)$ is scaled by the wrong factor.

> [!question]- Check (slide 7): Solve $u_{xx}+u_{yy}=0$ on $0<x<2,\ 0<y<1$ with $u=0$ on left, right, bottom and $u(x,1)=3$. Also find $c_n$ on $0<x<1,\ 0<y<2$ with top data $u(x,2)=x$.
> - **First problem ($L=2,\ K=1,\ f(x)=3$):** Formula gives $c_n=\dfrac{2}{2\sinh(n\pi/2)}\int_0^2 3\sin\dfrac{n\pi x}{2}\,dx$.
>   Evaluate the integral:
>   $$\int_0^2 3\sin\frac{n\pi x}{2}\,dx=3\left[-\frac{2}{n\pi}\cos\frac{n\pi x}{2}\right]_0^2=\frac{6}{n\pi}(1-\cos n\pi)=\frac{6}{n\pi}\bigl(1-(-1)^n\bigr).$$
>   This equals $0$ for even $n$ and $\dfrac{12}{n\pi}$ for odd $n$, so $c_n=\dfrac{12}{n\pi\sinh(n\pi/2)}$ (odd $n$) and
>   $$u(x,y)=\sum_{n\text{ odd}}\dfrac{12}{n\pi\sinh(n\pi/2)}\sin\frac{n\pi x}{2}\sinh\frac{n\pi y}{2}.$$
> - **Second problem ($L=1,\ K=2,\ f(x)=x$):** Formula gives $c_n=\dfrac{2}{1\cdot\sinh(2n\pi)}\int_0^1 x\sin(n\pi x)\,dx$.
>   Integrate by parts with $u=x,\ dv=\sin(n\pi x)\,dx$ ($du=dx,\ v=-\dfrac{\cos(n\pi x)}{n\pi}$):
>   $$\int_0^1 x\sin(n\pi x)\,dx=\left[-\frac{x\cos(n\pi x)}{n\pi}\right]_0^1+\frac{1}{n\pi}\int_0^1\cos(n\pi x)\,dx=-\frac{(-1)^n}{n\pi}+0=\frac{(-1)^{n+1}}{n\pi}.$$
>   Multiplying by $\dfrac{2}{\sinh(2n\pi)}$ gives $c_n=\dfrac{2(-1)^{n+1}}{n\pi\sinh(2n\pi)}$.

## 5. Example: data on the top edge (slides 8–9)

### Slide 8 · Solving Example 1 (top edge, modes n = 1, 3)
![[math501_lecture_08_math501_chapter_8_p008.jpg]]
- **Skipped step:** the left-hand side equals $\pi/2$ for $m=1,3$ (and $0$ otherwise) by slide 4's orthogonality with $L=\pi$: $\int_0^\pi\sin^2(mx)\,dx=\pi/2$ while cross-terms vanish.
- **Shortcut:** since $f(x)=1\cdot\sin x+1\cdot\sin(3x)$ is already a finite eigenfunction sum, match $c_1\sinh(2\pi)=1$ and $c_3\sinh(6\pi)=1$ directly.

> [!warning] Watch out
> The denominator uses $\sinh(nK)=\sinh(2\pi n)$ ($\sinh 2\pi$ for $n=1$, $\sinh 6\pi$ for $n=3$), whereas the $y$-factor stays $\sinh(ny)$ ($\sinh y$, $\sinh 3y$).

> [!question]- Check (slide 8): (a) Why does $u=\sin x\sinh y+\sin(3x)\sinh(3y)$ fail Example 1? (b) Solve on $0<x<2,\ 0<y<3$ with three zero edges and $u(x,3)=4\sin(\pi x)-\sin(\frac{5\pi x}{2})$.
> - **(a)** It satisfies $\nabla^2u=0$ and all three zero edges ($x=0,\ x=\pi,\ y=0$), but on the top edge $y=2\pi$ it gives $\sinh(2\pi)\sin x+\sinh(6\pi)\sin(3x)\neq \sin x+\sin(3x)$ because it omitted the normalizing denominators $\sinh(2\pi)$ and $\sinh(6\pi)$.
> - **(b)** Here $L=2,\ K=3$, so $X_n=\sin\dfrac{n\pi x}{2}$ and $Y_n=\sinh\dfrac{n\pi y}{2}$.
> - Write $f(x)=4\sin\!\left(\dfrac{2\pi x}{2}\right)-1\cdot\sin\!\left(\dfrac{5\pi x}{2}\right)$, matching modes $n=2$ and $n=5$ at $y=3$: $c_2\sinh(3\pi)=4$, $c_5\sinh(15\pi/2)=-1$, all other $c_n=0$.
> - Solution: $u(x,y)=\dfrac{4}{\sinh(3\pi)}\sin(\pi x)\sinh(\pi y)-\dfrac{1}{\sinh(15\pi/2)}\sin\!\left(\dfrac{5\pi x}{2}\right)\sinh\!\left(\dfrac{5\pi y}{2}\right)$.

### Slide 9 · Completing Example 1 and setting up Example 2 (right edge)
![[math501_lecture_08_math501_chapter_8_p009.jpg]]
- Top finishes Example 1; Example 2 ($0<x<\pi, 0<y<1$, zero on bottom/top/left, data on right $x=\pi$) swaps the roles of $x$ and $y$.
- Because the two zero edges are now in $y$, the slide sets the separation constant to $+\lambda$ (instead of $-\lambda$) so $Y''+\lambda Y=0$ gets the sines and $X''-\lambda X=0$ gets $\sinh$.

> [!question]- Check (slide 9): Solve $u_{xx}+u_{yy}=0$ on $0<x<2,\ 0<y<\pi$ with $u(x,0)=u(x,\pi)=u(0,y)=0$ and $u(2,y)=3\sin(4y)$.
> - The two zero edges are in $y$ ($y=0,\ y=\pi$, so $L=\pi$), giving $Y''+\lambda Y=0$, $Y(0)=Y(\pi)=0\implies \lambda_n=n^2$ and $Y_n(y)=\sin(ny)$.
> - The $x$-equation is $X''-n^2X=0$ with $X(0)=0$, which kills $\cosh$ and leaves $X_n(x)=\sinh(nx)$.
> - Superposing gives $u(x,y)=\sum_{n=1}^\infty c_n\sinh(nx)\sin(ny)$; imposing $x=2$ gives $3\sin(4y)=\sum_{n=1}^\infty c_n\sinh(2n)\sin(ny)$.
> - Matching modes: $c_4\sinh 8=3\implies c_4=\dfrac{3}{\sinh 8}$ and $c_n=0$ for $n\neq 4$, so $u(x,y)=\dfrac{3}{\sinh 8}\sinh(4x)\sin(4y)$.

## 6. Example: data on the right edge (slides 10–11)

### Slide 10 · Right-edge X-solution and orthogonality projection
![[math501_lecture_08_math501_chapter_8_p010.jpg]]
- **Why $Y$ gets $\sin$ while $X$ gets $\sinh$:** Because the rectangle $0<x<\pi,\ 0<y<1$ has its two zero edges at $y=0$ and $y=1$, separating with $+\lambda$ assigns $Y''+\lambda Y=0$ ($L=1$), giving $\lambda_n=n^2\pi^2$ and $Y_n(y)=\sin(n\pi y)$ ($n\ge 1$). The companion ODE $X''-n^2\pi^2 X=0$ then has real roots $\pm n\pi$, yielding $X(x)=\beta_1\cosh(n\pi x)+\beta_2\sinh(n\pi x)$, and $X(0)=0$ forces $\beta_1=0$ (since $\cosh 0=1,\ \sinh 0=0$), leaving $X_n(x)=\sinh(n\pi x)$.
- **Why $\sinh(n\pi^2)$ appears:** Both factors inherit the frequency $n\pi/L = n\pi/1 = n\pi$ from the zero-bounded $y$-side; evaluating the superposition $u(x,y)=\sum_{n=1}^\infty c_n\sinh(n\pi x)\sin(n\pi y)$ at the right edge $x=\pi$ plugs $x=\pi$ into $\sinh(n\pi x)$, giving $\sinh(n\pi\cdot\pi)=\sinh(n\pi^2)$.
- **Orthogonality projection on $[0,1]$:** Multiplying by $\sin(m\pi y)$ and integrating over $[0,1]$ uses $\int_0^1\sin(m\pi y)\sin(n\pi y)\,dy=\tfrac12$ ($m=n$, since $L/2=\tfrac12$) and $0$ ($m\neq n$), isolating $\tfrac12 c_1\sinh(\pi^2)=5(\tfrac12)=\tfrac52\implies c_1=\dfrac{5}{\sinh(\pi^2)}$, $\tfrac12 c_2\sinh(2\pi^2)=-\tfrac12\implies c_2=-\dfrac{1}{\sinh(2\pi^2)}$, and $c_m=0$ for $m\ge 3$.

> [!warning] Slide error
> Top of slide 10 prints $Y_n(x)=\sin(n\pi y)$—it must be $Y_n(y)=\sin(n\pi y)$, since $Y$ is a function of $y$.

> [!question]- Check (slide 10): On $0<x<2,\ 0<y<\pi$ with $u(x,0)=u(x,\pi)=u(0,y)=0$, replace the right-edge data by $u(2,y)=y(\pi-y)$. Find $c_n$ and $u(x,y)$.
> - As on slide 9 ($L=\pi$), $u(x,y)=\sum_{n=1}^\infty c_n\sinh(nx)\sin(ny)$, and projecting $u(2,y)=\pi y-y^2$ gives
>   $$c_n=\frac{2}{\pi\sinh(2n)}\int_0^\pi(\pi y-y^2)\sin(ny)\,dy.$$
> - **First integration by parts** ($u=\pi y-y^2,\ dv=\sin(ny)\,dy\implies du=(\pi-2y)\,dy,\ v=-\frac{\cos(ny)}{n}$):
>   $$\int_0^\pi(\pi y-y^2)\sin(ny)\,dy=\left[-(\pi y-y^2)\frac{\cos(ny)}{n}\right]_0^\pi+\frac1n\int_0^\pi(\pi-2y)\cos(ny)\,dy=\frac1n\int_0^\pi(\pi-2y)\cos(ny)\,dy$$
>   (the boundary term vanishes because $\pi y-y^2=0$ at both $y=0$ and $y=\pi$).
> - **Second integration by parts** ($u=\pi-2y,\ dv=\cos(ny)\,dy\implies du=-2\,dy,\ v=\frac{\sin(ny)}{n}$):
>   $$\frac1n\left[(\pi-2y)\frac{\sin(ny)}{n}\right]_0^\pi+\frac{2}{n^2}\int_0^\pi\sin(ny)\,dy=0+\frac{2}{n^2}\left[-\frac{\cos(ny)}{n}\right]_0^\pi=\frac{2\bigl(1-(-1)^n\bigr)}{n^3}.$$
> - This equals $0$ for even $n$ and $\dfrac{4}{n^3}$ for odd $n$, so $c_n=\dfrac{2}{\pi\sinh(2n)}\cdot\dfrac{4}{n^3}=\dfrac{8}{\pi n^3\sinh(2n)}$ (odd $n$).
> - **Solution:** $u(x,y)=\sum_{n\text{ odd}}\dfrac{8}{\pi n^3\sinh(2n)}\sinh(nx)\sin(ny)$ (fast $O(1/n^3)$ decay because $y(\pi-y)$ matches the zero corners at $y=0,\pi$).

### Slide 11 · Finishing Example 2 and starting Example 3 (left edge)
![[math501_lecture_08_math501_chapter_8_p011.jpg]]
- Top completes Example 2; Example 3 ($0<x<4, 0<y<2$, data $u(0,y)=\sin(\pi y)$ on the left edge) still gives $Y$ the sines ($L=2\implies Y_n=\sin(n\pi y/2)$).
- Key twist: the single zero condition of $X$ is at the *far* end $X(4)=0$ instead of $X(0)=0$, so $\cosh$ will not drop out.

> [!warning] Slide error
> Bottom of slide 11 repeats the misprint $Y_n(x)=\sin\!\left(\dfrac{n\pi y}{2}\right)$—it must be $Y_n(y)=\sin\!\left(\dfrac{n\pi y}{2}\right)$.

> [!question]- Check (slide 11): In Example 3 ($0\le y\le 2$), which eigenfunction index $n$ matches $u(0,y)=\sin(\pi y)$, and why doesn't $\beta_1$ vanish in $X(x)=\beta_1\cosh\frac{n\pi x}{2}+\beta_2\sinh\frac{n\pi x}{2}$?
> - **Eigenfunction index:** With $L=2$, $Y_n(y)=\sin\dfrac{n\pi y}{2}$. Setting $\dfrac{n\pi y}{2}=\pi y$ gives $n=2$.
> - **Why $\beta_1\neq 0$:** Imposing the far-end zero condition $X(4)=0$ gives $\beta_1\cosh(2n\pi)+\beta_2\sinh(2n\pi)=0$.
> - Unlike $x=0$ (where $\sinh 0=0$ kills $\beta_2$'s term and leaves $\beta_1\cdot 1=0$), at $x=4$ we have $\sinh(2n\pi)>0$ for all $n\ge 1$, so both terms survive and couple via $\beta_1=-\beta_2\tanh(2n\pi)$.

## 7. Example: data on the left edge (slides 12–13)

### Slide 12 · Far-end zero condition X(4) = 0 and coefficient calculation
![[math501_lecture_08_math501_chapter_8_p012.jpg]]
- Substituting $\beta_1=-\beta_2\tanh(2n\pi)$ from $X(4)=0$ into $X(x)=\beta_1\cosh\frac{n\pi x}{2}+\beta_2\sinh\frac{n\pi x}{2}$ and factoring out $\beta_2$ yields $X_n(x)=\sinh\frac{n\pi x}{2}-\tanh(2n\pi)\cosh\frac{n\pi x}{2}$.
- Evaluating $X_n(x)$ at the data edge $x=0$ drops the $\sinh$ term ($\sinh 0=0$) and keeps $\cosh 0=1$, simplifying cleanly to $X_n(0)=-\tanh(2n\pi)$.
- Projecting $u(0,y)=\sin(\pi y)=\sin\frac{2\pi y}{2}$ via orthogonality on $[0,2]$ ($L/2=1$) leaves only $m=2$ with $-c_2\tanh(4\pi)=1\implies c_2=-\coth(4\pi)$ (and $c_m=0$ for $m\neq 2$).

> [!question]- Check (slide 12): Solve $u_{xx}+u_{yy}=0$ on $0<x<1,\ 0<y<\pi$ with $u(x,0)=u(x,\pi)=u(1,y)=0$ and $u(0,y)=2\sin(3y)$, then rewrite in one $\sinh$.
> - Zero edges in $y$ ($L=\pi$) give $Y_n(y)=\sin(ny)$, and $X''-n^2X=0$ with $X(1)=0$ gives $X_n(x)=\sinh(nx)-\tanh(n)\cosh(nx)$.
> - Evaluating at $x=0$: $X_n(0)=0-\tanh(n)\cdot 1=-\tanh(n)$.
> - Matching $u(0,y)=2\sin(3y)$ isolates $n=3$: $-c_3\tanh 3=2\implies c_3=-2\coth 3$, all other $c_n=0$.
> - Thus $u(x,y)=-2\coth(3)\bigl[\sinh(3x)-\tanh(3)\cosh(3x)\bigr]\sin(3y)=2\bigl[\cosh(3x)-\coth(3)\sinh(3x)\bigr]\sin(3y)$.
> - Putting over $\sinh 3$ and applying $\sinh(a-b)=\sinh a\cosh b-\cosh a\sinh b$: $u(x,y)=\dfrac{2\bigl(\sinh 3\cosh(3x)-\cosh 3\sinh(3x)\bigr)}{\sinh 3}\sin(3y)=\dfrac{2\sinh\bigl(3(1-x)\bigr)}{\sinh 3}\sin(3y)$.

### Slide 13 · Final solution, compact $\sinh(a(L-x))$ form, and multi-edge data
![[math501_lecture_08_math501_chapter_8_p013.jpg]]
- **Compact far-end rule:** using $\sinh(a-b)=\sinh a\cosh b-\cosh a\sinh b$, a zero at $x=L$ directly yields $\sinh(a(L-x))$: here $\cosh(\pi x)-\coth(4\pi)\sinh(\pi x)=\dfrac{\sinh(\pi(4-x))}{\sinh(4\pi)}$, so $u=\dfrac{\sinh(\pi(4-x))}{\sinh(4\pi)}\sin(\pi y)$.
- **Data on multiple edges (beyond the slides):** split into one subproblem per nonzero edge (setting the other edges to $0$) and sum $u=u_A+u_B+\dots$ by linearity.

> [!warning] Slide error
> The first displayed formula on slide 13 closes its parenthesis in the wrong place: $u=-\coth(4\pi)\bigl(\sinh(\pi x)-\tanh(4\pi)\cosh(\pi x)\sin(\pi y)\bigr)$ omits $\sin(\pi y)$ from the $\sinh(\pi x)$ term (making $u$ neither harmonic nor zero at $x=4$).
> Correct: $u=-\coth(4\pi)\bigl(\sinh(\pi x)-\tanh(4\pi)\cosh(\pi x)\bigr)\sin(\pi y)$. The "or equivalently" line below it is correct.

> [!question]- Check (slide 13): (a) Show the corrected forms on slide 13 equal $\dfrac{\sinh(\pi(4-x))}{\sinh(4\pi)}\sin(\pi y)$ and check all 4 BCs. (b) Solve on $0<x<\pi,\ 0<y<\pi$ with $u(0,y)=u(x,0)=0$, $u(x,\pi)=\sin x$, $u(\pi,y)=2\sin(2y)$.
> - **(a)** Distribute $-\coth(4\pi)$ using $\coth(4\pi)\tanh(4\pi)=1$:
>   $$-\coth(4\pi)\bigl(\sinh(\pi x)-\tanh(4\pi)\cosh(\pi x)\bigr)\sin(\pi y)=\left(\cosh(\pi x)-\frac{\cosh(4\pi)}{\sinh(4\pi)}\sinh(\pi x)\right)\sin(\pi y)=\frac{\sinh(4\pi-\pi x)}{\sinh(4\pi)}\sin(\pi y).$$
>   Boundary checks: $x=0\to\frac{\sinh 4\pi}{\sinh 4\pi}\sin(\pi y)=\sin(\pi y)$; $x=4\to\frac{\sinh 0}{\sinh 4\pi}\sin(\pi y)=0$; $y=0$ and $y=2$ give $\sin 0=\sin(2\pi)=0$.
> - **(b)** Split by superposition into $u=u_A+u_B$:
>   - Subproblem A (top data $u_A(x,\pi)=\sin x$, other three edges $0$): $u_A(x,y)=\dfrac{\sin x\sinh y}{\sinh\pi}$.
>   - Subproblem B (right data $u_B(\pi,y)=2\sin(2y)$, other three edges $0$): $u_B(x,y)=\dfrac{2\sinh(2x)\sin(2y)}{\sinh(2\pi)}$.
> - Sum: $u(x,y)=\dfrac{\sin x\sinh y}{\sinh\pi}+\dfrac{2\sinh(2x)\sin(2y)}{\sinh(2\pi)}$.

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
> - First partial: $u_x=\dfrac{2x}{x^2+y^2}$.
> - Second partial (quotient rule): $u_{xx}=\dfrac{2(x^2+y^2)-2x(2x)}{(x^2+y^2)^2}=\dfrac{2y^2-2x^2}{(x^2+y^2)^2}$.
> - By symmetry in $x$ and $y$, $u_{yy}=\dfrac{2x^2-2y^2}{(x^2+y^2)^2}$.
> - Adding gives $\nabla^2u=u_{xx}+u_{yy}=0$, so $u$ is **harmonic** on $\mathbb R^2\setminus\{(0,0)\}$.

> [!question]- 2. Find eigenvalues and eigenfunctions of $y''+\lambda y=0$, $y(0)=y(4)=0$, and test $n=3$.
> - With $L=4$, the Dirichlet eigenvalue BVP gives $\lambda_n=\dfrac{n^2\pi^2}{16}$ and $y_n(x)=\sin\!\left(\dfrac{n\pi x}{4}\right)$ for $n=1,2,3,\dots$
> - **Test $n=3$:** $\lambda_3=\dfrac{9\pi^2}{16}$ and $y_3(x)=\sin\!\left(\dfrac{3\pi x}{4}\right)$.
> - Differentiating twice gives $y_3''(x)=-\dfrac{9\pi^2}{16}\sin\!\left(\dfrac{3\pi x}{4}\right)=-\lambda_3 y_3(x)$, so $y_3''+\lambda_3 y_3=0$, and $y_3(0)=\sin 0=0$, $y_3(4)=\sin(3\pi)=0$.

> [!question]- 3. Evaluate $\displaystyle\int_0^4\sin\frac{\pi x}{2}\sin\frac{3\pi x}{4}\,dx$ and $\displaystyle\int_0^4\sin^2\frac{3\pi x}{4}\,dx$ by orthogonality.
> - Set $L=4$, so the orthogonal basis is $\sin\dfrac{n\pi x}{4}$. Rewrite $\sin\dfrac{\pi x}{2}=\sin\dfrac{2\pi x}{4}$ ($m=2$), while $\sin\dfrac{3\pi x}{4}$ has $n=3$.
> - **First integral:** $m=2\neq n=3$, so orthogonality immediately gives $0$.
> - **Second integral:** $m=n=3$, so orthogonality gives $\dfrac{L}{2}=\dfrac{4}{2}=2$.

> [!question]- 4. Solve $u_{xx}+u_{yy}=0$ on $0<x<1,\ 0<y<1$ with $u=0$ on left, right, bottom and $u(x,1)=\sin(2\pi x)$.
> - Here $L=1$ and $K=1$ with top data, so $u(x,y)=\sum_{n=1}^\infty c_n\sin(n\pi x)\sinh(n\pi y)$.
> - Imposing $y=1$: $\sum_{n=1}^\infty c_n\sinh(n\pi)\sin(n\pi x)=\sin(2\pi x)$.
> - Matching eigenfunctions gives $c_2\sinh(2\pi)=1\implies c_2=\dfrac{1}{\sinh(2\pi)}$ and $c_n=0$ for $n\neq 2$, so $u(x,y)=\dfrac{\sin(2\pi x)\sinh(2\pi y)}{\sinh(2\pi)}$.

> [!question]- 5. Solve $u_{xx}+u_{yy}=0$ on $0<x<\pi,\ 0<y<1$ with $u(0,y)=u(\pi,y)=u(x,1)=0$ and bottom data $u(x,0)=\sin x$.
> - The two zero edges are in $x$ ($L=\pi$), giving $X_n(x)=\sin(nx)$ ($n\ge 1$).
> - The $y$-equation $Y''-n^2Y=0$ has its single zero at the far end $y=1$, so $Y_n(y)=\sinh\bigl(n(1-y)\bigr)$.
> - Superposing gives $u(x,y)=\sum_{n=1}^\infty c_n\sin(nx)\sinh\bigl(n(1-y)\bigr)$; setting $y=0$ yields $\sum_{n=1}^\infty c_n\sinh(n)\sin(nx)=\sin x$.
> - Matching $n=1$ gives $c_1=\dfrac{1}{\sinh 1}$ (all other $c_n=0$), so $u(x,y)=\dfrac{\sin x\sinh(1-y)}{\sinh 1}$.

> [!question]- 6. On $0<x<5,\ 0<y<3$ with $u(0,y)=u(x,0)=u(x,3)=0$ and $u(5,y)=y$, which variable gets sines? Compute $c_n$.
> - **Which variable gets sines:** $y$ has the two zero edges ($y=0$ and $y=3$, so $L=3$), giving $Y_n(y)=\sin\dfrac{n\pi y}{3}$ and $\lambda_n=\dfrac{n^2\pi^2}{9}$.
> - **Companion $X$-solution:** $X''-\dfrac{n^2\pi^2}{9}X=0$ with $X(0)=0$ gives $X_n(x)=\sinh\dfrac{n\pi x}{3}$, so $u(x,y)=\sum_{n=1}^\infty c_n\sinh\dfrac{n\pi x}{3}\sin\dfrac{n\pi y}{3}$.
> - **Coefficient formula at $x=5$:** $c_n=\dfrac{2}{3\sinh(5n\pi/3)}\int_0^3 y\sin\dfrac{n\pi y}{3}\,dy$.
> - **Integration by parts** ($u=y,\ dv=\sin\frac{n\pi y}{3}\,dy\implies du=dy,\ v=-\frac{3}{n\pi}\cos\frac{n\pi y}{3}$):
>   $$\int_0^3 y\sin\frac{n\pi y}{3}\,dy=\left[-\frac{3y}{n\pi}\cos\frac{n\pi y}{3}\right]_0^3+\frac{3}{n\pi}\int_0^3\cos\frac{n\pi y}{3}\,dy=-\frac{9(-1)^n}{n\pi}+\frac{9}{n^2\pi^2}\left[\sin\frac{n\pi y}{3}\right]_0^3=\frac{9(-1)^{n+1}}{n\pi}.$$
> - **Final $c_n$:** $c_n=\dfrac{2}{3\sinh(5n\pi/3)}\cdot\dfrac{9(-1)^{n+1}}{n\pi}=\dfrac{6(-1)^{n+1}}{n\pi\sinh(5n\pi/3)}$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L07 - Linear systems of ODEs]]
- Related: the characteristic equation and the three root cases are in [[MATH501 L02 - Higher order linear ODEs]]
- Quiz: [[MATH501 L08 - Laplace's equation - quiz]]
- Full step-by-step notes (PDF): [MATH501_Lecture_08_Laplace_Equation.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_08/MATH501_Lecture_08_Laplace_Equation.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_08/MATH501_Lecture_08_Laplace_Equation.pdf`
- Original chapter notes (PDF): [Math501 Chapter 8.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_08/Math501%20Chapter%208.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_08/Math501 Chapter 8.pdf`

Slides not embedded: none.
