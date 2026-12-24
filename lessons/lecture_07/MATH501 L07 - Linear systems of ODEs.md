---
course: MATH 501 Advanced Engineering Mathematics
lecture: 7
title: Linear systems of ODEs
tags: [math501, lecture]
slides: lectures/lecture_07/Math501 Chapter 7.pdf
full_notes: lecture_notes/lecture_07/MATH501_Lecture_07_Linear_Systems.pdf
---
# MATH 501 · Lecture 7 · Linear systems of ODEs

> [!summary] In short
> - First-order linear systems take the matrix form $X'(t)=A(t)X(t)+F(t)$ (homogeneous when $F=\mathbf 0$).
> - Continuous $A(t)$ and $F(t)$ on an open interval $J\ni t_0$ guarantee a unique IVP solution on all of $J$.
> - $n$ independent solutions of $X'=AX$ form a fundamental set; stacking them as columns gives $\Phi(t)$ with $\Phi'=A\Phi$, $\det\Phi=W\neq 0$, and $X_h=\Phi(t)C$.
> - Constant $A$ with $n$ distinct real eigenvalues: $X=\sum_{i=1}^{n} c_i w_i e^{\lambda_i t}$.
> - Nonhomogeneous: $X=X_h+X_p$, with variation of parameters $X_p(t)=\Phi(t)\int\Phi^{-1}(t)F(t)\,dt$.

The slide numbers below are the pages of the Chapter 7 PDF (page 1 is printed page 100).

## 1. Linear systems, matrix form, and IVPs (slides 1–2)

### Slide 1 · Matrix form of a linear system
![[math501_lecture_07_math501_chapter_7_p001.jpg]]
- Row $i$ of $A(t)$ holds the coefficients of $x_1,\dots,x_n$ in equation $i$ ($0$ for missing unknowns); only terms with *no* unknown go into $F(t)$.
- **Higher-order ODEs as systems (beyond the slides):** an $n$-th order scalar ODE becomes a first-order $n\times n$ system by setting $x_1=y, x_2=y',\dots,x_n=y^{(n-1)}$.

> [!question]- Check (slide 1): Write $x_1'=2x_1-tx_3+\cos t$, $x_2'=x_1+e^tx_2$, $x_3'=-x_2+4x_3-5$ as $X'=A(t)X+F(t)$. Homogeneous or nonhomogeneous?
> - Read the coefficients of $(x_1,x_2,x_3)$ in each equation (inserting $0$ for missing unknowns) to form the rows of $A(t)$:
>   - Row 1: $2x_1+0x_2-tx_3\to(2,0,-t)$, forcing $\cos t$.
>   - Row 2: $1x_1+e^tx_2+0x_3\to(1,e^t,0)$, forcing $0$.
>   - Row 3: $0x_1-1x_2+4x_3\to(0,-1,4)$, forcing $-5$.
> - Thus $A(t)=\begin{pmatrix}2&0&-t\\1&e^t&0\\0&-1&4\end{pmatrix}$ and $F(t)=\begin{pmatrix}\cos t\\0\\-5\end{pmatrix}$ (note $-tx_3$ and $e^tx_2$ multiply unknowns, so they belong in $A(t)$).
> - Because $F(t)\neq\mathbf 0$, the system is **nonhomogeneous**.

### Slide 2 · Examples, vector solutions, and IVPs
![[math501_lecture_07_math501_chapter_7_p002.jpg]]
- A vector function solves the system only when *every* component equation holds identically on $J$; failing one component disqualifies it.
- Converting an $n$-th order IVP puts $(y(t_0),y'(t_0),\dots)^{\mathsf T}$ into $X_0$, and $\det(\lambda\mathcal I_n-A)$ matches the scalar characteristic polynomial.

> [!question]- Check (slide 2): Rewrite $y''+3y'-10y=6e^t$, $y(0)=1$, $y'(0)=2$ as an IVP $X'=AX+F(t)$, $X(0)=X_0$, and check $\det(\lambda\mathcal I_2-A)$.
> - Define $x_1=y$ and $x_2=y'$, so the first equation is $x_1'=x_2$.
> - Solving the scalar ODE for $y''$ gives $x_2'=y''=10y-3y'+6e^t=10x_1-3x_2+6e^t$.
> - In matrix form: $X'=\begin{pmatrix}0&1\\10&-3\end{pmatrix}X+\begin{pmatrix}0\\6e^t\end{pmatrix}$, with initial vector $X(0)=\begin{pmatrix}y(0)\\y'(0)\end{pmatrix}=\begin{pmatrix}1\\2\end{pmatrix}$.
> - Check: $\det(\lambda\mathcal I_2-A)=\det\begin{pmatrix}\lambda&-1\\-10&\lambda+3\end{pmatrix}=\lambda(\lambda+3)-10=\lambda^2+3\lambda-10$, matching the scalar characteristic polynomial $r^2+3r-10$.

## 2. Existence, superposition, Wronskian, and fundamental matrix (slides 3–4)

### Slide 3 · Uniqueness, superposition, and the Wronskian test
![[math501_lecture_07_math501_chapter_7_p003.jpg]]
- $J$ is the largest open interval containing $t_0$ where every entry of $A(t)$ and $F(t)$ is continuous; $X_0$ does not affect $J$.
- Superposition fails for nonhomogeneous systems: if $Y_1,Y_2$ solve $X'=AX+F$, then $Y_1+Y_2$ solves $X'=AX+2F$, while $Y_1-Y_2$ solves the homogeneous system $X'=AX$.
- For $n$ solutions of *one* homogeneous system, $W$ is either nonzero everywhere on $J$ or zero everywhere—testing $t=0$ is enough.

> [!warning] Watch out
> "One point is enough" (and $W=0\implies$ dependent) requires all $n$ columns to be solutions of the *same* homogeneous system $X'=A(t)X$. Counterexample: $U=(t,1)^{\mathsf T}$ and $V=(t^2,t)^{\mathsf T}$ have $\det=0$ everywhere yet are linearly independent functions (they cannot solve one homogeneous system).

> [!question]- Check (slide 3): (a) Find the largest uniqueness interval for $x_1'=\frac{1}{t-3}x_1+x_2$, $x_2'=\ln(t+1)x_1+e^t$ at $t_0=1$ and $t_0=5$. (b) Test independence of $X_1=(1,2)^{\mathsf T}e^t$ and $X_2=(1,-1)^{\mathsf T}e^{4t}$ solving one homogeneous system.
> - **(a)** Check continuity of every entry of $A(t)$ and $F(t)$: $\tfrac{1}{t-3}$ requires $t\neq 3$, $\ln(t+1)$ requires $t>-1$, and $1, 0, e^t$ are continuous on $\mathbb R$.
> - The open intervals of joint continuity are $(-1,3)$ and $(3,\infty)$; picking the one containing $t_0$ gives $(-1,3)$ for $t_0=1$ and $(3,\infty)$ for $t_0=5$.
> - **(b)** Form $W(t)=\det\begin{pmatrix}e^t&e^{4t}\\2e^t&-e^{4t}\end{pmatrix}=-e^{5t}-2e^{5t}=-3e^{5t}$.
> - Evaluating at $t=0$ gives $W(0)=-3\neq 0$ (and $W(t)\neq 0$ for all $t$), so $X_1$ and $X_2$ are linearly independent.

### Slide 4 · Fundamental matrix and general homogeneous solution
![[math501_lecture_07_math501_chapter_7_p004.jpg]]
- **Why $\Phi'=A\Phi$:** column $j$ of $\Phi'$ is $X_j'$ and column $j$ of $A\Phi$ is $AX_j$, which match for every $j$.
- **Solving an IVP with $\Phi$:** evaluating $X(t)=\Phi(t)C$ at $t_0$ gives $\Phi(t_0)C=X_0\implies C=\Phi(t_0)^{-1}X_0$ (unique since $\Phi$ is nonsingular).

> [!question]- Check (slide 4): Given $\Phi(t)=\begin{pmatrix}e^{2t}&e^{5t}\\-2e^{2t}&e^{5t}\end{pmatrix}$ for $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$, verify $\det\Phi\neq 0$ and $\Phi'=A\Phi$, then solve $X(0)=(4,1)^{\mathsf T}$.
> - **Nonsingularity:** $\det\Phi(t)=e^{2t}e^{5t}-e^{5t}(-2e^{2t})=3e^{7t}\neq 0$ for all $t$.
> - **Verify $\Phi'=A\Phi$:** $\Phi'=\begin{pmatrix}2e^{2t}&5e^{5t}\\-4e^{2t}&5e^{5t}\end{pmatrix}$, while $A\Phi=\begin{pmatrix}4&1\\2&3\end{pmatrix}\begin{pmatrix}e^{2t}&e^{5t}\\-2e^{2t}&e^{5t}\end{pmatrix}=\begin{pmatrix}2e^{2t}&5e^{5t}\\-4e^{2t}&5e^{5t}\end{pmatrix}=\Phi'$.
> - **IVP:** $\Phi(0)=\begin{pmatrix}1&1\\-2&1\end{pmatrix}$ has $\det\Phi(0)=3$, so $\Phi(0)^{-1}=\tfrac13\begin{pmatrix}1&-1\\2&1\end{pmatrix}$.
> - Thus $C=\Phi(0)^{-1}\begin{pmatrix}4\\1\end{pmatrix}=\tfrac13\begin{pmatrix}4-1\\8+1\end{pmatrix}=\begin{pmatrix}1\\3\end{pmatrix}$, giving $x_1(t)=e^{2t}+3e^{5t}$ and $x_2(t)=-2e^{2t}+3e^{5t}$.

## 3. Homogeneous systems with a constant matrix (slides 5–6)

### Slide 5 · Eigenpair solutions and distinct real eigenvalues
![[math501_lecture_07_math501_chapter_7_p005.jpg]]
- Substituting $\phi=ve^{\lambda t}$ into $X'=AX$ yields $\lambda ve^{\lambda t}=Ave^{\lambda t}$, which holds for all $t$ iff $Av=\lambda v$.
- **Other $2\times 2$ cases (beyond the slides):**
  - *Complex $\lambda=\alpha\pm i\beta$:* take the real and imaginary parts $U,V$ of one complex solution $ve^{\alpha t}(\cos\beta t+i\sin\beta t)$, giving $X=c_1U+c_2V$.
  - *Defective repeated $\lambda$ (one eigenvector $v$):* second solution is $X_2=(vt+w)e^{\lambda t}$, where $(A-\lambda\mathcal I)w=v$ (e.g., $A=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$ has $\lambda=2$, $v=\begin{pmatrix}1\\-1\end{pmatrix}$, $w=\begin{pmatrix}1\\0\end{pmatrix}\implies X_2=\begin{pmatrix}t+1\\-t\end{pmatrix}e^{2t}$).
  - *Equilibrium $X=\mathbf 0$:* stable node/spiral when all $\operatorname{Re}(\lambda_i)<0$; unstable if any $\operatorname{Re}(\lambda_i)>0$ (saddle for opposite real signs); centre when $\alpha=0$.

> [!warning] Watch out
> The slide theorem applies *only* to $n$ distinct real eigenvalues; complex or defective repeated roots need the Euler or generalized-eigenvector forms above.

> [!question]- Check (slide 5): Solve $X'=AX$ for (a) $A=\begin{pmatrix}7&-4\\2&1\end{pmatrix}$ and (b) $A=\begin{pmatrix}-1&-4\\1&-1\end{pmatrix}$ (complex case, beyond the slides) with $X(0)=(2,3)^{\mathsf T}$.
> - **(a) Distinct real roots:** $p_A(\lambda)=(\lambda-7)(\lambda-1)+8=\lambda^2-8\lambda+15=(\lambda-3)(\lambda-5)=0$, giving $\lambda_1=3,\ \lambda_2=5$.
> - For $\lambda_1=3$: $(3\mathcal I_2-A)v=\begin{pmatrix}-4&4\\-2&2\end{pmatrix}v=\mathbf O\implies v_1=\begin{pmatrix}1\\1\end{pmatrix}$. For $\lambda_2=5$: $(5\mathcal I_2-A)v=\begin{pmatrix}-2&4\\-2&4\end{pmatrix}v=\mathbf O\implies v_2=\begin{pmatrix}2\\1\end{pmatrix}$.
> - General solution: $X(t)=c_1\begin{pmatrix}1\\1\end{pmatrix}e^{3t}+c_2\begin{pmatrix}2\\1\end{pmatrix}e^{5t}$ (both eigenvalues positive $\implies$ unstable node).
> - **(b) Complex conjugate roots:** $p_A(\lambda)=(\lambda+1)^2+4=\lambda^2+2\lambda+5=0\implies \lambda=-1\pm 2i$.
> - For $\lambda=-1+2i$: $((-1+2i)\mathcal I_2-A)v=\begin{pmatrix}2i&4\\-1&2i\end{pmatrix}v=\mathbf O\implies -v_1+2iv_2=0$, so $v=\begin{pmatrix}2i\\1\end{pmatrix}$.
> - Expand one complex solution via Euler's formula ($i^2=-1$):
>   $$ve^{(-1+2i)t}=e^{-t}\begin{pmatrix}2i\\1\end{pmatrix}(\cos 2t+i\sin 2t)=e^{-t}\begin{pmatrix}-2\sin 2t\\\cos 2t\end{pmatrix}+ie^{-t}\begin{pmatrix}2\cos 2t\\\sin 2t\end{pmatrix}=U(t)+iV(t).$$
> - Take $X(t)=c_1U(t)+c_2V(t)$ and impose $X(0)=c_1\begin{pmatrix}0\\1\end{pmatrix}+c_2\begin{pmatrix}2\\0\end{pmatrix}=\begin{pmatrix}2\\3\end{pmatrix}\implies c_1=3,\ c_2=1$.
> - Solution: $x_1(t)=e^{-t}(2\cos 2t-6\sin 2t)$, $x_2(t)=e^{-t}(3\cos 2t+\sin 2t)$ ($\operatorname{Re}\lambda=-1<0\implies$ stable spiral).

### Slide 6 · Worked IVP with distinct real eigenvalues
![[math501_lecture_07_math501_chapter_7_p006.jpg]]
- At $t_0=0$, every exponential equals $1$, so the initial condition reduces directly to a constant linear system whose coefficient columns are the eigenvectors.
- Works identically for $n\ge 3$ (e.g., upper-triangular $A$ lets you read $\lambda_i$ off the diagonal before solving for eigenvectors).

> [!question]- Check (slide 6): Solve the IVP $x_1'=-2x_1+x_2$, $x_2'=4x_1-5x_2$, $X(0)=(3,-2)^{\mathsf T}$, and state the behaviour as $t\to\infty$.
> - Here $A=\begin{pmatrix}-2&1\\4&-5\end{pmatrix}$, so $p_A(\lambda)=(\lambda+2)(\lambda+5)-4=\lambda^2+7\lambda+6=(\lambda+1)(\lambda+6)=0\implies \lambda_1=-1,\ \lambda_2=-6$.
> - **Eigenvectors:** $(-\mathcal I_2-A)=\begin{pmatrix}1&-1\\-4&4\end{pmatrix}\implies v_1=\begin{pmatrix}1\\1\end{pmatrix}$; $(-6\mathcal I_2-A)=\begin{pmatrix}-4&-1\\-4&-1\end{pmatrix}\implies v_2=\begin{pmatrix}1\\-4\end{pmatrix}$.
> - **General solution:** $X(t)=c_1\begin{pmatrix}1\\1\end{pmatrix}e^{-t}+c_2\begin{pmatrix}1\\-4\end{pmatrix}e^{-6t}$.
> - **Initial condition at $t=0$:** $c_1+c_2=3$ and $c_1-4c_2=-2$. Subtracting the second from the first gives $5c_2=5\implies c_2=1$, so $c_1=2$.
> - **Solution and asymptotics:** $x_1(t)=2e^{-t}+e^{-6t}$, $x_2(t)=2e^{-t}-4e^{-6t}$. Because both eigenvalues are negative, $X(t)\to\mathbf 0$ as $t\to\infty$ (stable node).

## 4. Nonhomogeneous systems and variation of parameters (slides 7–10)

### Slide 7 · IVP finish and nonhomogeneous structure ($X = X_h + X_p$)
![[math501_lecture_07_math501_chapter_7_p007.jpg]]
- Top half finishes slide 6's IVP; Section 7.3 begins with $X=X_h+X_p$ (any two particular solutions differ by a homogeneous solution).
- **Undetermined coefficients shortcut (beyond the slides):** for constant $A$ with $\det A\neq 0$, a constant $F$ admits a constant $X_p=K$ ($AK+F=\mathbf 0$), linear $F$ admits $Kt+L$, and non-resonant $e^{at}$ admits $Ke^{at}$.

> [!warning] Watch out
> For a nonhomogeneous IVP, solve for $C$ *after* forming $X=X_h+X_p$. Imposing $X_h(t_0)=X_0$ first leaves $X(t_0)=X_0+X_p(t_0)\neq X_0$.

> [!question]- Check (slide 7): Add constant forcing $F=(6,0)^{\mathsf T}$ to the slide-6 system ($X_h=c_1\begin{pmatrix}1\\1\end{pmatrix}e^{-t}+c_2\begin{pmatrix}1\\-4\end{pmatrix}e^{-6t}$) with $X(0)=(8,2)^{\mathsf T}$. Find constant $X_p=K$ and solve the IVP.
> - Try constant $X_p=K=(k_1,k_2)^{\mathsf T}$, so $K'=\mathbf 0$: $-2k_1+k_2+6=0$ and $4k_1-5k_2=0$.
> - From row 1, $k_2=2k_1-6$; substituting into row 2 gives $4k_1-5(2k_1-6)=-6k_1+30=0\implies k_1=5$ and $k_2=4$, so $X_p=(5,4)^{\mathsf T}$.
> - Impose $X(0)=X_h(0)+X_p(0)=(8,2)^{\mathsf T}$: $c_1+c_2+5=8\implies c_1+c_2=3$, and $c_1-4c_2+4=2\implies c_1-4c_2=-2$.
> - Subtracting gives $5c_2=5\implies c_2=1$, $c_1=2$, so $x_1(t)=2e^{-t}+e^{-6t}+5$ and $x_2(t)=2e^{-t}-4e^{-6t}+4$.

### Slide 8 · Variation of parameters formula and example setup
![[math501_lecture_07_math501_chapter_7_p008.jpg]]
- **Derivation (skipped on slide):** replace the constant vector $C$ in $X_h=\Phi C$ by a vector function $U(t)$ to set $X_p=\Phi U$; differentiating gives $X_p'=\Phi'U+\Phi U'=A\Phi U+\Phi U'$, which equals $A\Phi U+F$ iff $\Phi U'=F\implies U=\int\Phi^{-1}F\,dt$.
- Unlike undetermined coefficients, variation of parameters works for *any* continuous forcing $F(t)$ and even variable-coefficient matrices $A(t)$, provided a fundamental matrix $\Phi(t)$ is known.
- For $n=1$ ($x'=ax+f$), $\Phi=e^{at}$ and $x_p=e^{at}\int e^{-at}f\,dt$, recovering the scalar integrating-factor formula.

> [!warning] Watch out
> Matrix order matters: $\Phi^{-1}$ stands *before* $F$ inside the integral, and $\Phi$ stands *in front* of the integral. Match eigenvalue and eigenvector order in $\Phi$.

> [!question]- Check (slide 8): Apply $X_p=\Phi\int\Phi^{-1}F\,dt$ to the scalar ODE $x'=2x+e^{5t}$ ($n=1$) and verify $x_p$.
> - Homogeneous equation $x'=2x$ has $1\times 1$ fundamental matrix $\Phi(t)=e^{2t}$, so $\Phi^{-1}(t)=e^{-2t}$.
> - Compute $\Phi^{-1}(t)F(t)=e^{-2t}\cdot e^{5t}=e^{3t}$ and integrate (with constant $0$): $\int e^{3t}\,dt=\tfrac13 e^{3t}$.
> - Multiply back by $\Phi(t)$: $x_p(t)=e^{2t}\left(\tfrac13 e^{3t}\right)=\tfrac13 e^{5t}$.
> - Verify: $x_p'=\tfrac53 e^{5t}$, while $2x_p+e^{5t}=\tfrac23 e^{5t}+e^{5t}=\tfrac53 e^{5t}$. Matches identically.

### Slide 9 · Inverting $\Phi(t)$ and integrating $\Phi^{-1}F$
![[math501_lecture_07_math501_chapter_7_p009.jpg]]
- **Exponent sanity check:** for a $2\times 2$ eigenpair matrix $\Phi$, $\det\Phi=c\,e^{(\lambda_1+\lambda_2)t}$, so row 1 of $\Phi^{-1}$ carries $e^{-\lambda_1 t}$ and row 2 carries $e^{-\lambda_2 t}$ (here $e^{2t}$ and $e^{5t}$ for $\lambda=-2,-5$).
- Integrate $\Phi^{-1}F$ componentwise (here via integration by parts on $te^{2t}$ and $te^{5t}$).

> [!question]- Check (slide 9): Compute $\det\Phi$ and $\Phi^{-1}(t)$ for $\Phi(t)=\begin{pmatrix}e^t&e^{4t}\\2e^t&-e^{4t}\end{pmatrix}$ and check the exponent pattern.
> - Compute $\det\Phi(t)=e^t(-e^{4t})-e^{4t}(2e^t)=-e^{5t}-2e^{5t}=-3e^{5t}$ (matches $c\,e^{(\lambda_1+\lambda_2)t}$ with $\lambda_1=1,\ \lambda_2=4$).
> - Apply the $2\times 2$ inverse formula: $\Phi^{-1}(t)=\dfrac{1}{-3e^{5t}}\begin{pmatrix}-e^{4t}&-e^{4t}\\-2e^t&e^t\end{pmatrix}=\begin{pmatrix}\tfrac13 e^{-t}&\tfrac13 e^{-t}\\\tfrac23 e^{-4t}&-\tfrac13 e^{-4t}\end{pmatrix}$.
> - Exponent check: row $1$ carries $e^{-t}=e^{-\lambda_1 t}$ and row $2$ carries $e^{-4t}=e^{-\lambda_2 t}$.
> - Product check: $\Phi^{-1}\Phi=\begin{pmatrix}\tfrac13+\tfrac23&\tfrac13 e^{3t}-\tfrac13 e^{3t}\\\tfrac23 e^{-3t}-\tfrac23 e^{-3t}&\tfrac23+\tfrac13\end{pmatrix}=\mathcal I_2$.

### Slide 10 · Assembling $X_p$ and the general solution
![[math501_lecture_07_math501_chapter_7_p010.jpg]]
- Setting $d_1=d_2=0$ loses no generality: any constant vector $D$ adds $\Phi D$, which is a homogeneous solution absorbed into $\Phi C$.
- Multiplying $\Phi$ back onto $\int\Phi^{-1}F\,dt$ cancels the homogeneous exponentials, leaving only forcing-shaped terms ($t$, constant, $e^{-t}$).

> [!example] In-slide Exercise 1 (slide 10): Solve the IVP $x_1'=6x_1+x_2+6t$, $x_2'=4x_1+3x_2-10t+4$, $x_1(0)=1$, $x_2(0)=1$.
> - **Matrix form & eigenpairs:** $A=\begin{pmatrix}6&1\\4&3\end{pmatrix}$, $F(t)=\begin{pmatrix}6t\\-10t+4\end{pmatrix}$. Characteristic polynomial: $p_A(\lambda)=(\lambda-6)(\lambda-3)-4=\lambda^2-9\lambda+14=(\lambda-2)(\lambda-7)=0\implies \lambda_1=2,\ \lambda_2=7$.
>   - $\lambda_1=2$: $(2\mathcal I_2-A)=\begin{pmatrix}-4&-1\\-4&-1\end{pmatrix}\implies 4v_1+v_2=0\implies w_1=\begin{pmatrix}1\\-4\end{pmatrix}$.
>   - $\lambda_2=7$: $(7\mathcal I_2-A)=\begin{pmatrix}1&-1\\-4&4\end{pmatrix}\implies v_1=v_2\implies w_2=\begin{pmatrix}1\\1\end{pmatrix}$.
> - **Fundamental matrix & inverse:**
>   $$\Phi(t)=\begin{pmatrix}e^{2t}&e^{7t}\\-4e^{2t}&e^{7t}\end{pmatrix},\quad \det\Phi(t)=e^{9t}+4e^{9t}=5e^{9t},$$
>   $$\Phi^{-1}(t)=\frac{1}{5e^{9t}}\begin{pmatrix}e^{7t}&-e^{7t}\\4e^{2t}&e^{2t}\end{pmatrix}=\frac15\begin{pmatrix}e^{-2t}&-e^{-2t}\\4e^{-7t}&e^{-7t}\end{pmatrix}.$$
> - **Form $\Phi^{-1}(t)F(t)$:**
>   $$\Phi^{-1}(t)F(t)=\frac15\begin{pmatrix}e^{-2t}\bigl(6t-(-10t+4)\bigr)\\e^{-7t}\bigl(4(6t)+(-10t+4)\bigr)\end{pmatrix}=\frac15\begin{pmatrix}(16t-4)e^{-2t}\\(14t+4)e^{-7t}\end{pmatrix}.$$
> - **Integrate componentwise by parts ($d_1=d_2=0$):**
>   - $u_1(t)=\tfrac15\int(16t-4)e^{-2t}\,dt$: with $u=16t-4,\ dv=e^{-2t}\,dt$ ($du=16\,dt,\ v=-\tfrac12 e^{-2t}$),
>     $$\int(16t-4)e^{-2t}\,dt=(-8t+2)e^{-2t}+8\int e^{-2t}\,dt=(-8t-2)e^{-2t}\implies u_1(t)=\left(-\frac85 t-\frac25\right)e^{-2t}.$$
>   - $u_2(t)=\tfrac15\int(14t+4)e^{-7t}\,dt$: with $u=14t+4,\ dv=e^{-7t}\,dt$ ($du=14\,dt,\ v=-\tfrac17 e^{-7t}$),
>     $$\int(14t+4)e^{-7t}\,dt=\left(-2t-\frac47\right)e^{-7t}+2\int e^{-7t}\,dt=\left(-2t-\frac67\right)e^{-7t}\implies u_2(t)=\left(-\frac25 t-\frac{6}{35}\right)e^{-7t}.$$
> - **Multiply $X_p(t)=\Phi(t)U(t)$:**
>   $$x_{p1}(t)=\left(-\frac85 t-\frac25\right)+\left(-\frac25 t-\frac{6}{35}\right)=-2t-\frac{20}{35}=-2t-\frac47,$$
>   $$x_{p2}(t)=-4\left(-\frac85 t-\frac25\right)+\left(-\frac25 t-\frac{6}{35}\right)=6t+\frac{50}{35}=6t+\frac{10}{7}.$$
> - **General solution & IVP coefficients:** $X(t)=c_1\begin{pmatrix}1\\-4\end{pmatrix}e^{2t}+c_2\begin{pmatrix}1\\1\end{pmatrix}e^{7t}+\begin{pmatrix}-2t-\tfrac47\\6t+\tfrac{10}{7}\end{pmatrix}$.
>   Setting $t=0$ with $x_1(0)=1,\ x_2(0)=1$:
>   $$c_1+c_2-\frac47=1\implies c_1+c_2=\frac{11}{7},\qquad -4c_1+c_2+\frac{10}{7}=1\implies -4c_1+c_2=-\frac37.$$
>   Subtracting gives $5c_1=\frac{14}{7}=2\implies c_1=\tfrac25$, and $c_2=\frac{11}{7}-\frac25=\frac{41}{35}$.
> - **Final IVP solution:** $x_1(t)=\tfrac25 e^{2t}+\tfrac{41}{35}e^{7t}-2t-\tfrac47$, $x_2(t)=-\tfrac85 e^{2t}+\tfrac{41}{35}e^{7t}+6t+\tfrac{10}{7}$.

> [!example] In-slide Exercise 2 (slide 10): Show that $X(t)=\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}$ solves $x_1'=-x_1+\tfrac14 x_2$, $x_2'=x_1-x_2$.
> - **Differentiate:** $X'(t)=-\frac32\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}3/2\\-3\end{pmatrix}e^{-3t/2}$.
> - **Evaluate the right-hand side $AX(t)$:**
>   $$AX(t)=\begin{pmatrix}-1&1/4\\1&-1\end{pmatrix}\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}1+1/2\\-1-2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}3/2\\-3\end{pmatrix}e^{-3t/2}.$$
> - Since $X'(t)=AX(t)$ for all $t$, $X(t)$ is a solution (equivalently, $(-1,2)^{\mathsf T}$ is an eigenvector of $A$ for $\lambda=-3/2$).

> [!example] In-slide Exercise 3 (slide 10): Show that $X_p(t)=\begin{pmatrix}1\\1\end{pmatrix}e^t+\begin{pmatrix}1\\-1\end{pmatrix}te^t$ is a particular solution of $X'(t)=\begin{pmatrix}2&1\\3&4\end{pmatrix}X(t)-\begin{pmatrix}1\\7\end{pmatrix}e^t$.
> - **Combine components and differentiate (product rule):** $X_p(t)=\begin{pmatrix}(1+t)e^t\\(1-t)e^t\end{pmatrix}$, so
>   $$X_p'(t)=\begin{pmatrix}e^t+(1+t)e^t\\-e^t+(1-t)e^t\end{pmatrix}=\begin{pmatrix}2+t\\-t\end{pmatrix}e^t.$$
> - **Evaluate the right-hand side $AX_p(t)+F(t)$:**
>   $$\begin{pmatrix}2&1\\3&4\end{pmatrix}\begin{pmatrix}1+t\\1-t\end{pmatrix}e^t-\begin{pmatrix}1\\7\end{pmatrix}e^t=\begin{pmatrix}2(1+t)+(1-t)-1\\3(1+t)+4(1-t)-7\end{pmatrix}e^t=\begin{pmatrix}2+t\\-t\end{pmatrix}e^t.$$
> - Both sides match identically for all $t$, confirming $X_p(t)$ is a particular solution.

> [!question]- Check (slide 10): Solve $x_1'=2x_1+x_2+2t$, $x_2'=x_1+2x_2$, $x_1(0)=x_2(0)=0$ by variation of parameters.
> - **Eigenpairs:** $p_A(\lambda)=(\lambda-2)^2-1=(\lambda-3)(\lambda-1)=0$, giving $\lambda_1=3\to\begin{pmatrix}1\\1\end{pmatrix}$ and $\lambda_2=1\to\begin{pmatrix}1\\-1\end{pmatrix}$.
> - **Fundamental matrix & inverse:** $\Phi(t)=\begin{pmatrix}e^{3t}&e^t\\e^{3t}&-e^t\end{pmatrix}$, $\det\Phi(t)=-2e^{4t}$, so $\Phi^{-1}(t)=\dfrac{1}{-2e^{4t}}\begin{pmatrix}-e^t&-e^t\\-e^{3t}&e^{3t}\end{pmatrix}=\tfrac12\begin{pmatrix}e^{-3t}&e^{-3t}\\e^{-t}&-e^{-t}\end{pmatrix}$.
> - **Multiply $\Phi^{-1}F$:** With $F(t)=\begin{pmatrix}2t\\0\end{pmatrix}$, $\Phi^{-1}F=\tfrac12\begin{pmatrix}2te^{-3t}\\2te^{-t}\end{pmatrix}=\begin{pmatrix}te^{-3t}\\te^{-t}\end{pmatrix}$.
> - **Integrate by parts ($d_1=d_2=0$):**
>   - $u_1=\int te^{-3t}\,dt=-\tfrac13 te^{-3t}+\tfrac13\int e^{-3t}\,dt=-\left(\tfrac13 t+\tfrac19\right)e^{-3t}$.
>   - $u_2=\int te^{-t}\,dt=-te^{-t}+\int e^{-t}\,dt=-(t+1)e^{-t}$.
> - **Assemble $X_p=\Phi U$:**
>   $$X_p(t)=\begin{pmatrix}e^{3t}&e^t\\e^{3t}&-e^t\end{pmatrix}\begin{pmatrix}-(\tfrac13 t+\tfrac19)e^{-3t}\\-(t+1)e^{-t}\end{pmatrix}=\begin{pmatrix}-\tfrac13 t-\tfrac19-t-1\\-\tfrac13 t-\tfrac19+t+1\end{pmatrix}=\begin{pmatrix}-\tfrac43 t-\tfrac{10}{9}\\\tfrac23 t+\tfrac89\end{pmatrix}.$$
> - **Impose $X(0)=\mathbf 0$ on $X=X_h+X_p$:** $c_1+c_2-\tfrac{10}{9}=0$ and $c_1-c_2+\tfrac89=0$, i.e. $c_1+c_2=\tfrac{10}{9}$ and $c_1-c_2=-\tfrac89$.
> - Adding gives $2c_1=\tfrac29\implies c_1=\tfrac19$; subtracting gives $2c_2=2\implies c_2=1$.
> - **Answer:** $x_1(t)=\tfrac19 e^{3t}+e^t-\tfrac43 t-\tfrac{10}{9}$, $x_2(t)=\tfrac19 e^{3t}-e^t+\tfrac23 t+\tfrac89$.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Matrix form | $X'(t)=A(t)X(t)+F(t)$ (homogeneous when $F=\mathbf 0$) |
| Wronskian | $W(X_1,\dots,X_n)=\det\Phi(t)$; nonzero at one $t_0\in J\implies$ independent on $J$ |
| Fundamental matrix | $\Phi=(X_1\ \cdots\ X_n)$, $\Phi'=A\Phi$, $\det\Phi=W\neq 0$ |
| Homogeneous general solution | $X_h(t)=\Phi(t)C$; IVP gives $C=\Phi(t_0)^{-1}X_0$ |
| Distinct real eigenvalues | $X_h=\sum_{i=1}^{n} c_i w_i e^{\lambda_i t}$ ($Aw_i=\lambda_i w_i$) |
| Nonhomogeneous solution | $X=X_h+X_p$ (apply IVP after adding $X_p$) |
| Variation of parameters | $X_p(t)=\Phi(t)\int\Phi^{-1}(t)F(t)\,dt$ (integration constants $=0$) |
| $2\times 2$ inverse | $\dfrac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ |

## Check yourself
> [!question]- 1. Show that $X=\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}$ solves $x_1'=-x_1+\tfrac14x_2$, $x_2'=x_1-x_2$.
> - Differentiate: $X'(t)=-\tfrac32\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}3/2\\-3\end{pmatrix}e^{-3t/2}$.
> - Compute $AX(t)=\begin{pmatrix}-1&1/4\\1&-1\end{pmatrix}\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}1+1/2\\-1-2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}3/2\\-3\end{pmatrix}e^{-3t/2}$.
> - Both rows match for every $t$, so $X$ solves the system.

> [!question]- 2. Are $X_1=\begin{pmatrix}1\\1\end{pmatrix}e^{-2t}$ and $X_2=\begin{pmatrix}1\\-2\end{pmatrix}e^{-5t}$ independent?
> - Form the Wronskian matrix $\Phi(t)=\begin{pmatrix}e^{-2t}&e^{-5t}\\e^{-2t}&-2e^{-5t}\end{pmatrix}$.
> - Compute $W(t)=\det\Phi(t)=e^{-2t}(-2e^{-5t})-e^{-5t}(e^{-2t})=-3e^{-7t}\neq 0$ for all $t$ (at $t=0$, $W(0)=-3\neq 0$).
> - Therefore $X_1$ and $X_2$ are **linearly independent**.

> [!question]- 3. Solve $X'=\begin{pmatrix}1&2\\3&2\end{pmatrix}X$, $X(0)=\begin{pmatrix}3\\2\end{pmatrix}$.
> - Characteristic polynomial: $p_A(\lambda)=(\lambda-1)(\lambda-2)-6=\lambda^2-3\lambda-4=(\lambda-4)(\lambda+1)=0\implies \lambda_1=4,\ \lambda_2=-1$.
> - Eigenvectors: $(4\mathcal I_2-A)=\begin{pmatrix}3&-2\\-3&2\end{pmatrix}\implies w_1=\begin{pmatrix}2\\3\end{pmatrix}$; $(-\mathcal I_2-A)=\begin{pmatrix}-2&-2\\-3&-3\end{pmatrix}\implies w_2=\begin{pmatrix}1\\-1\end{pmatrix}$.
> - General solution: $X(t)=c_1\begin{pmatrix}2\\3\end{pmatrix}e^{4t}+c_2\begin{pmatrix}1\\-1\end{pmatrix}e^{-t}$.
> - At $t=0$: $2c_1+c_2=3$ and $3c_1-c_2=2$. Adding gives $5c_1=5\implies c_1=1$, then $c_2=1$, so $x_1(t)=2e^{4t}+e^{-t}$ and $x_2(t)=3e^{4t}-e^{-t}$.

> [!question]- 4. Solve $x_1'=6x_1+x_2+6t$, $x_2'=4x_1+3x_2-10t+4$, $x_1(0)=x_2(0)=1$.
> - **Eigenpairs:** $p_A(\lambda)=(\lambda-6)(\lambda-3)-4=(\lambda-2)(\lambda-7)=0$, giving $\lambda_1=2\to\begin{pmatrix}1\\-4\end{pmatrix}$ and $\lambda_2=7\to\begin{pmatrix}1\\1\end{pmatrix}$.
> - **$\Phi$ and $\Phi^{-1}$:** $\Phi(t)=\begin{pmatrix}e^{2t}&e^{7t}\\-4e^{2t}&e^{7t}\end{pmatrix}$, $\det\Phi=5e^{9t}$, so $\Phi^{-1}(t)=\tfrac15\begin{pmatrix}e^{-2t}&-e^{-2t}\\4e^{-7t}&e^{-7t}\end{pmatrix}$ and $\Phi^{-1}F=\tfrac15\begin{pmatrix}(16t-4)e^{-2t}\\(14t+4)e^{-7t}\end{pmatrix}$.
> - **Integrate by parts ($d_1=d_2=0$):** $u_1(t)=\left(-\tfrac85 t-\tfrac25\right)e^{-2t}$ and $u_2(t)=\left(-\tfrac25 t-\tfrac{6}{35}\right)e^{-7t}$.
> - **Particular solution:** $X_p=\Phi U=\begin{pmatrix}(-\tfrac85-\tfrac25)t+(-\tfrac25-\tfrac{6}{35})\\(\tfrac{32}{5}-\tfrac25)t+(\tfrac85-\tfrac{6}{35})\end{pmatrix}=\begin{pmatrix}-2t-\tfrac47\\6t+\tfrac{10}{7}\end{pmatrix}$.
> - **IVP at $t=0$:** $c_1+c_2-\tfrac47=1\implies c_1+c_2=\tfrac{11}{7}$ and $-4c_1+c_2+\tfrac{10}{7}=1\implies -4c_1+c_2=-\tfrac37$. Subtracting gives $5c_1=2\implies c_1=\tfrac25$, and $c_2=\tfrac{41}{35}$.
> - **Answer:** $x_1(t)=\tfrac25 e^{2t}+\tfrac{41}{35}e^{7t}-2t-\tfrac47$, $x_2(t)=-\tfrac85 e^{2t}+\tfrac{41}{35}e^{7t}+6t+\tfrac{10}{7}$.

> [!question]- 5. Verify that $X_p=\begin{pmatrix}1\\1\end{pmatrix}e^t+\begin{pmatrix}1\\-1\end{pmatrix}te^t$ solves $X'=\begin{pmatrix}2&1\\3&4\end{pmatrix}X-\begin{pmatrix}1\\7\end{pmatrix}e^t$.
> - Combine into one vector: $X_p(t)=\begin{pmatrix}(1+t)e^t\\(1-t)e^t\end{pmatrix}$, and differentiate via the product rule: $X_p'(t)=\begin{pmatrix}e^t+(1+t)e^t\\-e^t+(1-t)e^t\end{pmatrix}=\begin{pmatrix}2+t\\-t\end{pmatrix}e^t$.
> - Evaluate the right-hand side: $\begin{pmatrix}2&1\\3&4\end{pmatrix}\begin{pmatrix}1+t\\1-t\end{pmatrix}e^t-\begin{pmatrix}1\\7\end{pmatrix}e^t=\begin{pmatrix}2(1+t)+(1-t)-1\\3(1+t)+4(1-t)-7\end{pmatrix}e^t=\begin{pmatrix}2+t\\-t\end{pmatrix}e^t$.
> - Left and right sides agree identically for all $t$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L06 - Eigenvalues and eigenvectors]]. Next: [[MATH501 L08 - Laplace's equation]]
- Related: systems solved with the Laplace transform are in [[MATH501 L03 - The Laplace transform]]
- Full step-by-step notes (PDF): [MATH501_Lecture_07_Linear_Systems.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_07/MATH501_Lecture_07_Linear_Systems.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_07/MATH501_Lecture_07_Linear_Systems.pdf`
- Original chapter notes (PDF): [Math501 Chapter 7.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_07/Math501%20Chapter%207.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_07/Math501 Chapter 7.pdf`
- Quiz: [[MATH501 L07 - Linear systems of ODEs - quiz]]

Slides not embedded: none.
