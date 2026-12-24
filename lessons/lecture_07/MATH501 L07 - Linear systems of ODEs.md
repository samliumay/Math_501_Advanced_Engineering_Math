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
> $A(t)=\begin{pmatrix}2&0&-t\\1&e^t&0\\0&-1&4\end{pmatrix}$, $F(t)=\begin{pmatrix}\cos t\\0\\-5\end{pmatrix}$. Nonhomogeneous since $F\neq\mathbf 0$ (note $-tx_3$ and $e^tx_2$ belong in $A(t)$).

### Slide 2 · Examples, vector solutions, and IVPs
![[math501_lecture_07_math501_chapter_7_p002.jpg]]
- A vector function solves the system only when *every* component equation holds identically on $J$; failing one component disqualifies it.
- Converting an $n$-th order IVP puts $(y(t_0),y'(t_0),\dots)^{\mathsf T}$ into $X_0$, and $\det(\lambda\mathcal I_n-A)$ matches the scalar characteristic polynomial.

> [!question]- Check (slide 2): Rewrite $y''+3y'-10y=6e^t$, $y(0)=1$, $y'(0)=2$ as an IVP $X'=AX+F(t)$, $X(0)=X_0$, and check $\det(\lambda\mathcal I_2-A)$.
> Set $x_1=y, x_2=y'$: $x_1'=x_2$ and $x_2'=10x_1-3x_2+6e^t$, so $X'=\begin{pmatrix}0&1\\10&-3\end{pmatrix}X+\begin{pmatrix}0\\6e^t\end{pmatrix}$, $X(0)=\begin{pmatrix}1\\2\end{pmatrix}$.
> Check: $\det(\lambda\mathcal I_2-A)=\lambda(\lambda+3)-10=\lambda^2+3\lambda-10$, matching $r^2+3r-10$.

## 2. Existence, superposition, Wronskian, and fundamental matrix (slides 3–4)

### Slide 3 · Uniqueness, superposition, and the Wronskian test
![[math501_lecture_07_math501_chapter_7_p003.jpg]]
- $J$ is the largest open interval containing $t_0$ where every entry of $A(t)$ and $F(t)$ is continuous; $X_0$ does not affect $J$.
- Superposition fails for nonhomogeneous systems: if $Y_1,Y_2$ solve $X'=AX+F$, then $Y_1+Y_2$ solves $X'=AX+2F$, while $Y_1-Y_2$ solves the homogeneous system $X'=AX$.
- For $n$ solutions of *one* homogeneous system, $W$ is either nonzero everywhere on $J$ or zero everywhere—testing $t=0$ is enough.

> [!warning] Watch out
> "One point is enough" (and $W=0\implies$ dependent) requires all $n$ columns to be solutions of the *same* homogeneous system $X'=A(t)X$. Counterexample: $U=(t,1)^{\mathsf T}$ and $V=(t^2,t)^{\mathsf T}$ have $\det=0$ everywhere yet are linearly independent functions (they cannot solve one homogeneous system).

> [!question]- Check (slide 3): (a) Find the largest uniqueness interval for $x_1'=\frac{1}{t-3}x_1+x_2$, $x_2'=\ln(t+1)x_1+e^t$ at $t_0=1$ and $t_0=5$. (b) Test independence of $X_1=(1,2)^{\mathsf T}e^t$ and $X_2=(1,-1)^{\mathsf T}e^{4t}$ solving one homogeneous system.
> (a) Entries are continuous for $t>-1$ and $t\neq 3$, giving $(-1,3)$ for $t_0=1$ and $(3,\infty)$ for $t_0=5$.
> (b) At $t=0$: $W(0)=\begin{vmatrix}1&1\\2&-1\end{vmatrix}=-3\neq 0$ (in general $-3e^{5t}\neq 0$), so they are linearly independent.

### Slide 4 · Fundamental matrix and general homogeneous solution
![[math501_lecture_07_math501_chapter_7_p004.jpg]]
- **Why $\Phi'=A\Phi$:** column $j$ of $\Phi'$ is $X_j'$ and column $j$ of $A\Phi$ is $AX_j$, which match for every $j$.
- **Solving an IVP with $\Phi$:** evaluating $X(t)=\Phi(t)C$ at $t_0$ gives $\Phi(t_0)C=X_0\implies C=\Phi(t_0)^{-1}X_0$ (unique since $\Phi$ is nonsingular).

> [!question]- Check (slide 4): Given $\Phi(t)=\begin{pmatrix}e^{2t}&e^{5t}\\-2e^{2t}&e^{5t}\end{pmatrix}$ for $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$, verify $\det\Phi\neq 0$ and $\Phi'=A\Phi$, then solve $X(0)=(4,1)^{\mathsf T}$.
> $\det\Phi=3e^{7t}\neq 0$; $\Phi'=\begin{pmatrix}2e^{2t}&5e^{5t}\\-4e^{2t}&5e^{5t}\end{pmatrix}=A\Phi$.
> $\Phi(0)=\begin{pmatrix}1&1\\-2&1\end{pmatrix}\implies C=\Phi(0)^{-1}\begin{pmatrix}4\\1\end{pmatrix}=\tfrac13\begin{pmatrix}1&-1\\2&1\end{pmatrix}\begin{pmatrix}4\\1\end{pmatrix}=\begin{pmatrix}1\\3\end{pmatrix}\implies x_1=e^{2t}+3e^{5t},\ x_2=-2e^{2t}+3e^{5t}$.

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
> (a) $p_A=(\lambda-3)(\lambda-5)$; $\lambda=3\to(1,1)^{\mathsf T}$, $\lambda=5\to(2,1)^{\mathsf T}\implies X=c_1\begin{pmatrix}1\\1\end{pmatrix}e^{3t}+c_2\begin{pmatrix}2\\1\end{pmatrix}e^{5t}$ (unstable node).
> (b) $p_A=\lambda^2+2\lambda+5\implies \lambda=-1\pm 2i$; $\lambda=-1+2i\to v=(2i,1)^{\mathsf T}$. Splitting $ve^{(-1+2i)t}=e^{-t}\begin{pmatrix}-2\sin 2t\\\cos 2t\end{pmatrix}+ie^{-t}\begin{pmatrix}2\cos 2t\\\sin 2t\end{pmatrix}$ and applying $X(0)=(2,3)^{\mathsf T}$ gives $c_1=3, c_2=1$: $x_1=e^{-t}(2\cos 2t-6\sin 2t)$, $x_2=e^{-t}(3\cos 2t+\sin 2t)$ (stable spiral).

### Slide 6 · Worked IVP with distinct real eigenvalues
![[math501_lecture_07_math501_chapter_7_p006.jpg]]
- At $t_0=0$, every exponential equals $1$, so the initial condition reduces directly to a constant linear system whose coefficient columns are the eigenvectors.
- Works identically for $n\ge 3$ (e.g., upper-triangular $A$ lets you read $\lambda_i$ off the diagonal before solving for eigenvectors).

> [!question]- Check (slide 6): Solve the IVP $x_1'=-2x_1+x_2$, $x_2'=4x_1-5x_2$, $X(0)=(3,-2)^{\mathsf T}$, and state the behaviour as $t\to\infty$.
> $p_A=\lambda^2+7\lambda+6=(\lambda+1)(\lambda+6)$. $\lambda=-1\to\begin{pmatrix}1\\1\end{pmatrix}$, $\lambda=-6\to\begin{pmatrix}1\\-4\end{pmatrix}$.
> At $t=0$: $c_1+c_2=3$, $c_1-4c_2=-2\implies c_2=1, c_1=2$. Solution: $x_1=2e^{-t}+e^{-6t}$, $x_2=2e^{-t}-4e^{-6t}\to\mathbf 0$ as $t\to\infty$ (stable node).

## 4. Nonhomogeneous systems and variation of parameters (slides 7–10)

### Slide 7 · IVP finish and nonhomogeneous structure ($X = X_h + X_p$)
![[math501_lecture_07_math501_chapter_7_p007.jpg]]
- Top half finishes slide 6's IVP; Section 7.3 begins with $X=X_h+X_p$ (any two particular solutions differ by a homogeneous solution).
- **Undetermined coefficients shortcut (beyond the slides):** for constant $A$ with $\det A\neq 0$, a constant $F$ admits a constant $X_p=K$ ($AK+F=\mathbf 0$), linear $F$ admits $Kt+L$, and non-resonant $e^{at}$ admits $Ke^{at}$.

> [!warning] Watch out
> For a nonhomogeneous IVP, solve for $C$ *after* forming $X=X_h+X_p$. Imposing $X_h(t_0)=X_0$ first leaves $X(t_0)=X_0+X_p(t_0)\neq X_0$.

> [!question]- Check (slide 7): Add constant forcing $F=(6,0)^{\mathsf T}$ to the slide-6 system ($X_h=c_1\begin{pmatrix}1\\1\end{pmatrix}e^{-t}+c_2\begin{pmatrix}1\\-4\end{pmatrix}e^{-6t}$) with $X(0)=(8,2)^{\mathsf T}$. Find constant $X_p=K$ and solve the IVP.
> $K'=\mathbf 0\implies -2k_1+k_2+6=0,\ 4k_1-5k_2=0\implies K=(5,4)^{\mathsf T}$.
> Apply $X(0)=X_h(0)+K=(8,2)^{\mathsf T}$: $c_1+c_2=3,\ c_1-4c_2=-2\implies c_1=2, c_2=1$.
> Answer: $x_1=2e^{-t}+e^{-6t}+5$, $x_2=2e^{-t}-4e^{-6t}+4$.

### Slide 8 · Variation of parameters formula and example setup
![[math501_lecture_07_math501_chapter_7_p008.jpg]]
- **Derivation (skipped on slide):** set $X_p=\Phi U$; then $X_p'=\Phi'U+\Phi U'=A\Phi U+\Phi U'$ must equal $A\Phi U+F$, so $\Phi U'=F\implies U=\int\Phi^{-1}F\,dt$.
- For $n=1$ ($x'=ax+f$), $\Phi=e^{at}$ and $x_p=e^{at}\int e^{-at}f\,dt$, recovering the scalar integrating-factor formula.

> [!warning] Watch out
> Matrix order matters: $\Phi^{-1}$ stands *before* $F$ inside the integral, and $\Phi$ stands *in front* of the integral. Match eigenvalue and eigenvector order in $\Phi$.

> [!question]- Check (slide 8): Apply $X_p=\Phi\int\Phi^{-1}F\,dt$ to the scalar ODE $x'=2x+e^{5t}$ ($n=1$) and verify $x_p$.
> $\Phi=e^{2t}$, $\Phi^{-1}=e^{-2t}$, $\Phi^{-1}F=e^{3t}$, integral $=\tfrac13 e^{3t}$, so $x_p=e^{2t}(\tfrac13 e^{3t})=\tfrac13 e^{5t}$. Check: $x_p'=\tfrac53 e^{5t}=2(\tfrac13 e^{5t})+e^{5t}$.

### Slide 9 · Inverting $\Phi(t)$ and integrating $\Phi^{-1}F$
![[math501_lecture_07_math501_chapter_7_p009.jpg]]
- **Exponent sanity check:** for a $2\times 2$ eigenpair matrix $\Phi$, $\det\Phi=c\,e^{(\lambda_1+\lambda_2)t}$, so row 1 of $\Phi^{-1}$ carries $e^{-\lambda_1 t}$ and row 2 carries $e^{-\lambda_2 t}$ (here $e^{2t}$ and $e^{5t}$ for $\lambda=-2,-5$).
- Integrate $\Phi^{-1}F$ componentwise (here via integration by parts on $te^{2t}$ and $te^{5t}$).

> [!question]- Check (slide 9): Compute $\det\Phi$ and $\Phi^{-1}(t)$ for $\Phi(t)=\begin{pmatrix}e^t&e^{4t}\\2e^t&-e^{4t}\end{pmatrix}$ and check the exponent pattern.
> $\det\Phi=-3e^{5t}$; $\Phi^{-1}=\dfrac{1}{-3e^{5t}}\begin{pmatrix}-e^{4t}&-e^{4t}\\-2e^t&e^t\end{pmatrix}=\begin{pmatrix}\tfrac13 e^{-t}&\tfrac13 e^{-t}\\\tfrac23 e^{-4t}&-\tfrac13 e^{-4t}\end{pmatrix}$.
> Row 1 has $e^{-t}=e^{-\lambda_1 t}$ and row 2 has $e^{-4t}=e^{-\lambda_2 t}$, and $\Phi^{-1}\Phi=\mathcal I_2$.

### Slide 10 · Assembling $X_p$ and the general solution
![[math501_lecture_07_math501_chapter_7_p010.jpg]]
- Setting $d_1=d_2=0$ loses no generality: any constant vector $D$ adds $\Phi D$, which is a homogeneous solution absorbed into $\Phi C$.
- Multiplying $\Phi$ back onto $\int\Phi^{-1}F\,dt$ cancels the homogeneous exponentials, leaving only forcing-shaped terms ($t$, constant, $e^{-t}$).

> [!question]- Check (slide 10): Solve $x_1'=2x_1+x_2+2t$, $x_2'=x_1+2x_2$, $x_1(0)=x_2(0)=0$ by variation of parameters.
> $\lambda=3\to\begin{pmatrix}1\\1\end{pmatrix}$, $\lambda=1\to\begin{pmatrix}1\\-1\end{pmatrix}\implies \Phi=\begin{pmatrix}e^{3t}&e^t\\e^{3t}&-e^t\end{pmatrix}$, $\Phi^{-1}=\tfrac12\begin{pmatrix}e^{-3t}&e^{-3t}\\e^{-t}&-e^{-t}\end{pmatrix}$, $\Phi^{-1}F=\begin{pmatrix}te^{-3t}\\te^{-t}\end{pmatrix}$.
> Integrating by parts ($d_1=d_2=0$): $\begin{pmatrix}-(\frac13 t+\frac19)e^{-3t}\\-(t+1)e^{-t}\end{pmatrix}\implies X_p=\begin{pmatrix}-\frac43 t-\frac{10}{9}\\\frac23 t+\frac89\end{pmatrix}$.
> Imposing $X(0)=\mathbf 0$: $c_1+c_2=\tfrac{10}{9},\ c_1-c_2=-\tfrac89\implies c_1=\tfrac19, c_2=1$, giving $x_1=\tfrac19 e^{3t}+e^t-\tfrac43 t-\tfrac{10}{9}$, $x_2=\tfrac19 e^{3t}-e^t+\tfrac23 t+\tfrac89$.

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
> $X'=\begin{pmatrix}3/2\\-3\end{pmatrix}e^{-3t/2}$, and $\begin{pmatrix}-1&1/4\\1&-1\end{pmatrix}\begin{pmatrix}-1\\2\end{pmatrix}e^{-3t/2}=\begin{pmatrix}3/2\\-3\end{pmatrix}e^{-3t/2}$. Equal.

> [!question]- 2. Are $X_1=\begin{pmatrix}1\\1\end{pmatrix}e^{-2t}$ and $X_2=\begin{pmatrix}1\\-2\end{pmatrix}e^{-5t}$ independent?
> $W=e^{-2t}(-2e^{-5t})-e^{-5t}e^{-2t}=-3e^{-7t}\neq 0$. Independent.

> [!question]- 3. Solve $X'=\begin{pmatrix}1&2\\3&2\end{pmatrix}X$, $X(0)=\begin{pmatrix}3\\2\end{pmatrix}$.
> $p_A=(\lambda-4)(\lambda+1)$; $\lambda=4\to\begin{pmatrix}2\\3\end{pmatrix}$, $\lambda=-1\to\begin{pmatrix}1\\-1\end{pmatrix}$. $2c_1+c_2=3,\ 3c_1-c_2=2\implies c_1=c_2=1$: $x_1=2e^{4t}+e^{-t}$, $x_2=3e^{4t}-e^{-t}$.

> [!question]- 4. Solve $x_1'=6x_1+x_2+6t$, $x_2'=4x_1+3x_2-10t+4$, $x_1(0)=x_2(0)=1$.
> $\lambda=2\to\begin{pmatrix}1\\-4\end{pmatrix}$, $\lambda=7\to\begin{pmatrix}1\\1\end{pmatrix}$, $\det\Phi=5e^{9t}$, $X_p=\begin{pmatrix}-2t-4/7\\6t+10/7\end{pmatrix}$.
> IVP gives $c_1=\tfrac25, c_2=\tfrac{41}{35}$: $x_1=\tfrac25 e^{2t}+\tfrac{41}{35}e^{7t}-2t-\tfrac47$, $x_2=-\tfrac85 e^{2t}+\tfrac{41}{35}e^{7t}+6t+\tfrac{10}{7}$.

> [!question]- 5. Verify that $X_p=\begin{pmatrix}1\\1\end{pmatrix}e^t+\begin{pmatrix}1\\-1\end{pmatrix}te^t$ solves $X'=\begin{pmatrix}2&1\\3&4\end{pmatrix}X-\begin{pmatrix}1\\7\end{pmatrix}e^t$.
> $X_p=\begin{pmatrix}(1+t)e^t\\(1-t)e^t\end{pmatrix}\implies X_p'=\begin{pmatrix}2+t\\-t\end{pmatrix}e^t$. Right side: $\begin{pmatrix}2(1+t)+(1-t)-1\\3(1+t)+4(1-t)-7\end{pmatrix}e^t=\begin{pmatrix}2+t\\-t\end{pmatrix}e^t$. Equal.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L06 - Eigenvalues and eigenvectors]]. Next: [[MATH501 L08 - Laplace's equation]]
- Related: systems solved with the Laplace transform are in [[MATH501 L03 - The Laplace transform]]
- Full step-by-step notes (PDF): [MATH501_Lecture_07_Linear_Systems.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_07/MATH501_Lecture_07_Linear_Systems.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_07/MATH501_Lecture_07_Linear_Systems.pdf`
- Original chapter notes (PDF): [Math501 Chapter 7.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_07/Math501%20Chapter%207.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_07/Math501 Chapter 7.pdf`
- Quiz: [[MATH501 L07 - Linear systems of ODEs - quiz]]

Slides not embedded: none.
