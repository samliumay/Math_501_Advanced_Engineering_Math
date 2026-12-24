---
course: MATH 501 Advanced Engineering Mathematics
lecture: 6
title: Eigenvalues and eigenvectors
tags: [math501, lecture]
slides: lectures/lecture_06/Math501 Chapter 6.pdf
full_notes: lecture_notes/lecture_06/MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf
---
# MATH 501 · Lecture 6 · Eigenvalues and eigenvectors

> [!summary] In short
> - $Av=\lambda v$ with $v\neq\mathbf 0$: $\lambda$ is an eigenvalue and $v$ is an eigenvector (nonzero multiples $cv$ stay eigenvectors).
> - Eigenvalues are the roots of the characteristic polynomial $p_A(\lambda)=\det(\lambda\mathcal I_n-A)$.
> - Eigenvectors for $\lambda$ are the nonzero solutions of $(\lambda\mathcal I_n-A)x=\mathbf O$.
> - Cayley-Hamilton ($p_A(A)=O$) gives $A^{-1}$ and higher powers $A^k$ without row reduction.
> - $A$ is diagonalizable iff it has $n$ linearly independent eigenvectors; then $P^{-1}AP=D$ and $A^k=PD^kP^{-1}$.

The slide numbers below are the pages of the Chapter 6 PDF (page 1 is printed page 89).

## 1. Eigenvalues and the characteristic polynomial (slides 1–3)

### Slide 1 · Eigenvalues, eigenvectors, and homogeneous form
![[math501_lecture_06_math501_chapter_6_p001.jpg]]
- Geometrically, $Av=\lambda v$ means $A$ scales (or flips) $v$ without rotating it; $v\neq\mathbf 0$ is mandatory, while $\lambda=0$ is allowed.
- Rewriting as $(\lambda\mathcal I_n-A)v=\mathbf O$ turns eigenpair search into finding when a homogeneous system has nontrivial solutions.

> [!question]- Check (slide 1): For $A$ with rows $(2,0,1),(0,3,0),(1,0,2)$, test $v=(1,0,-1)$, $w=(1,0,1)$, and $u=(1,1,0)$ as eigenvectors. Is $5v$ an eigenvector?
> $Av=(1,0,-1)=1\cdot v$ ($\lambda=1$); $Aw=(3,0,3)=3\cdot w$ ($\lambda=3$); $Au=(2,3,1)$ is not a multiple of $u$.
> Yes: $A(5v)=5(Av)=1\cdot(5v)$, so $5v$ is an eigenvector for $\lambda=1$.

### Slide 2 · Characteristic polynomial and eigenvalue checks
![[math501_lecture_06_math501_chapter_6_p002.jpg]]
- **Quick sanity checks (beyond the slides):** $\sum\lambda_i=\operatorname{tr}(A)$ (diagonal sum) and $\prod\lambda_i=\det(A)$ (counting root multiplicities); thus $A$ is invertible $\iff 0$ is not an eigenvalue.
- For $2\times 2$: $p_A(\lambda)=\lambda^2-\operatorname{tr}(A)\lambda+\det(A)$. Real matrices can have complex conjugate eigenvalues $\alpha\pm\beta i$ with complex eigenvectors.

> [!warning] Watch out
> Always form $\det(\lambda\mathcal I_n-A)$ (subtracting $A$ from $\lambda\mathcal I_n$), never $\det(A)-\lambda$.

> [!question]- Check (slide 2): Find $p_A(\lambda)$ and eigenvalues of (a) $A=\begin{pmatrix}1&2\\3&-4\end{pmatrix}$ and (b) $B=\begin{pmatrix}1&-2\\1&3\end{pmatrix}$, checking both via trace and determinant.
> (a) $p_A(\lambda)=(\lambda-1)(\lambda+4)-6=\lambda^2+3\lambda-10=(\lambda+5)(\lambda-2)\implies \lambda=2,-5$. Check: $2-5=-3=\operatorname{tr}A$, $2(-5)=-10=\det A$.
> (b) $p_B(\lambda)=\lambda^2-4\lambda+5\implies \lambda=2\pm i$. Check: $(2+i)+(2-i)=4=\operatorname{tr}B$, $(2+i)(2-i)=5=\det B$.

### Slide 3 · Triangular shortcut and eigenvector setup
![[math501_lecture_06_math501_chapter_6_p003.jpg]]
- For any triangular $A$, $\lambda\mathcal I_n-A$ is triangular, so its determinant is the diagonal product $\prod(\lambda-a_{ii})$.
- Solving $(\lambda_i\mathcal I_n-A)x=\mathbf O$ *must* produce at least one free variable; if only $x=\mathbf O$ solves it, $\lambda_i$ was computed incorrectly.

> [!warning] Watch out
> The diagonal shortcut requires a triangular matrix—never read eigenvalues off the diagonal of a non-triangular matrix.

> [!question]- Check (slide 3): (a) Read the eigenvalues of lower-triangular $L$ with rows $(5,0,0),(2,-1,0),(7,3,5)$. (b) Why aren't the eigenvalues of $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ equal to $0,0$?
> (a) Diagonal entries: $\lambda=5$ (double) and $\lambda=-1$.
> (b) Not triangular ($a_{12}=a_{21}=1\neq 0$). Actual $p_A(\lambda)=\lambda^2-1\implies \lambda=\pm 1$.

## 2. Computing eigenvectors and multiplicities (slides 4–5)

### Slide 4 · Worked 2x2 and 3x3 eigenvector systems
![[math501_lecture_06_math501_chapter_6_p004.jpg]]
- Because $\det(\lambda\mathcal I_2-A)=0$, the two rows of a $2\times 2$ eigensystem are always proportional—use one row and pick simple integer values for the free variable.
- Verify every eigenvector quickly by multiplying $Av$ and checking it equals $\lambda v$.

> [!question]- Check (slide 4): Find eigenvectors for $A=\begin{pmatrix}1&2\\3&-4\end{pmatrix}$ ($\lambda=2,-5$) and check $Av=\lambda v$.
> $\lambda=2$: $2\mathcal I_2-A=\begin{pmatrix}1&-2\\-3&6\end{pmatrix}\implies x_1=2x_2\implies v_1=\begin{pmatrix}2\\1\end{pmatrix}$ ($Av_1=(4,2)^{\mathsf T}=2v_1$).
> $\lambda=-5$: $-5\mathcal I_2-A=\begin{pmatrix}-6&-2\\-3&-1\end{pmatrix}\implies x_2=-3x_1\implies v_2=\begin{pmatrix}1\\-3\end{pmatrix}$ ($Av_2=(-5,15)^{\mathsf T}=-5v_2$).

### Slide 5 · Repeated eigenvalues, multiplicities, and Cayley-Hamilton intro
![[math501_lecture_06_math501_chapter_6_p005.jpg]]
- **Multiplicities (beyond the slides):** $1\le\text{geometric multiplicity (free variables)}\le\text{algebraic multiplicity (root order)}$. Here $\lambda=2$ has both $=2$, whereas $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ has geo $1<\text{alg } 2$.
- **Real symmetric matrices ($A^{\mathsf T}=A$):** always have real eigenvalues, equal algebraic and geometric multiplicities, and orthogonal eigenvectors for distinct $\lambda$.
- Section 6.3 begins at the bottom: every square matrix satisfies its own characteristic equation $p_A(A)=O_{n\times n}$.

> [!warning] Watch out
> A repeated eigenvalue does *not* guarantee multiple independent eigenvectors—always count free variables in $(\lambda\mathcal I_n-A)x=\mathbf O$.

> [!question]- Check (slide 5): Find eigenvalues and eigenvectors of $A$ with rows $(3,1,0),(0,3,0),(0,0,5)$. Give both multiplicities of $\lambda=3$.
> Upper triangular: $\lambda=3$ (double), $\lambda=5$.
> $\lambda=3$: $3\mathcal I_3-A$ gives $-x_2=0, -2x_3=0$, only $x_1$ free $\implies (1,0,0)^{\mathsf T}$ (alg $2$, geo $1$).
> $\lambda=5$: $5\mathcal I_3-A$ gives $x_1=x_2=0$, $x_3$ free $\implies (0,0,1)^{\mathsf T}$. Only 2 independent eigenvectors total.

## 3. Cayley-Hamilton and linear independence (slides 6–7)

### Slide 6 · Matrix inverse via Cayley-Hamilton and linear independence
![[math501_lecture_06_math501_chapter_6_p006.jpg]]
- In $p_A(A)=O$, replace $\lambda^k\to A^k$ and the constant term $c_0\to c_0\mathcal I_n$; isolate $c_0\mathcal I_n$ and factor out $A$ to get $A^{-1}$ (possible iff $c_0\neq 0\iff\det A\neq 0$).
- The same identity reduces any higher power $A^m$ ($m\ge n$) to a linear combination of $\mathcal I_n, A,\dots,A^{n-1}$.
- Linear dependence/independence definitions start at the bottom of the slide.

> [!question]- Check (slide 6): For $A=\begin{pmatrix}1&2\\3&-4\end{pmatrix}$ with $p_A(\lambda)=\lambda^2+3\lambda-10$, use Cayley-Hamilton to find $A^{-1}$ and express $A^3$ as $\alpha A+\beta\mathcal I_2$.
> $A^2+3A-10\mathcal I_2=O\implies A(A+3\mathcal I_2)=10\mathcal I_2\implies A^{-1}=\tfrac1{10}(A+3\mathcal I_2)=\tfrac1{10}\begin{pmatrix}4&2\\3&-1\end{pmatrix}$.
> Also $A^2=-3A+10\mathcal I_2\implies A^3=-3A^2+10A=-3(-3A+10\mathcal I_2)+10A=19A-30\mathcal I_2=\begin{pmatrix}-11&38\\57&-106\end{pmatrix}$.

### Slide 7 · Testing linear independence
![[math501_lecture_06_math501_chapter_6_p007.jpg]]
- **Determinant test (beyond the slides):** for exactly $n$ vectors in $\mathbb R^n$, place them as columns of $V$: linearly independent $\iff\det V\neq 0$.
- When checking two vectors by ratios, verify *all* coordinates (matching the first two entries does not imply proportionality).

> [!question]- Check (slide 7): Find all $k$ making $\vec v_1=(1,0,2)$, $\vec v_2=(2,1,0)$, $\vec v_3=(0,1,k)$ linearly dependent, and write $\vec v_3$ in terms of $\vec v_1,\vec v_2$ for that $k$.
> Columns in $V=\begin{pmatrix}1&2&0\\0&1&1\\2&0&k\end{pmatrix}$: expanding row 1 gives $\det V=k-2(-2)=k+4=0\implies k=-4$.
> For $k=-4$: $\vec v_3=-2\vec v_1+\vec v_2$.

## 4. Diagonalization (slides 8–9)

### Slide 8 · Similarity and the diagonalization theorem
![[math501_lecture_06_math501_chapter_6_p008.jpg]]
- **Why $P^{-1}AP=D$ works (beyond the slides):** $AP=(A\mathbf p_1\ \cdots\ A\mathbf p_n)=(\lambda_1\mathbf p_1\ \cdots\ \lambda_n\mathbf p_n)=PD$; invertible $P$ then gives $P^{-1}AP=D$.
- Similar matrices share $p_A(\lambda)$, eigenvalues, trace, and determinant because $\det(\lambda\mathcal I-P^{-1}AP)=\det(P^{-1}(\lambda\mathcal I-A)P)=\det(\lambda\mathcal I-A)$.
- $n$ distinct eigenvalues guarantee diagonalizability; repeated eigenvalues require counting independent eigenvectors.

> [!warning] Watch out
> Eigenvalues on the diagonal of $D$ must appear in the exact same order as their eigenvector columns in $P$.

> [!question]- Check (slide 8): For $A=\begin{pmatrix}1&2\\0&3\end{pmatrix}$ and $P=\begin{pmatrix}1&1\\1&2\end{pmatrix}$, compute $B=P^{-1}AP$. Compare eigenvalues, trace, and det, and explain why $B$ is not diagonal.
> $P^{-1}=\begin{pmatrix}2&-1\\-1&1\end{pmatrix}$, $AP=\begin{pmatrix}3&5\\3&6\end{pmatrix}\implies B=\begin{pmatrix}3&4\\0&1\end{pmatrix}$.
> Both are upper triangular with eigenvalues $1,3$, trace $4$, det $3$. $B$ is not diagonal because column 2 of $P$, $(1,2)^{\mathsf T}$, is not an eigenvector of $A$.

### Slide 9 · Completing the diagonalization example
![[math501_lecture_06_math501_chapter_6_p009.jpg]]
- You can verify a diagonalization using $AP=PD$ without ever computing $P^{-1}$.
- Swapping two columns of $P$ simply swaps the corresponding diagonal entries of $D$.

> [!question]- Check (slide 9): Diagonalize $A=\begin{pmatrix}5&-2\\4&-1\end{pmatrix}$ into $P$ and $D$, verify $AP=PD$, and state what happens if you swap columns of $P$.
> $p_A(\lambda)=\lambda^2-4\lambda+3=(\lambda-1)(\lambda-3)$. $\lambda=1\to\begin{pmatrix}1\\2\end{pmatrix}$, $\lambda=3\to\begin{pmatrix}1\\1\end{pmatrix}$.
> $P=\begin{pmatrix}1&1\\2&1\end{pmatrix}$, $D=\operatorname{diag}(1,3)$, $AP=\begin{pmatrix}1&3\\2&3\end{pmatrix}=PD$. Swapping columns of $P$ gives $D=\operatorname{diag}(3,1)$.

## 5. Powers of a diagonalizable matrix (slides 10–11)

### Slide 10 · Matrix powers and eigenvalues of $A^k$
![[math501_lecture_06_math501_chapter_6_p010.jpg]]
- **Why $D^k=P^{-1}A^kP$:** inner $PP^{-1}=\mathcal I_n$ pairs cancel in $(P^{-1}AP)(P^{-1}AP)\cdots(P^{-1}AP)$, leaving $P^{-1}A^kP=D^k\implies A^k=PD^kP^{-1}$.
- Repeatedly applying $Av=\lambda v$ yields $A^kv=\lambda^kv$: same eigenvector, eigenvalue raised to the $k$-th power.

> [!warning] Watch out
> $A^k=PD^kP^{-1}$, not $P^{-1}D^kP$—always sanity-check with $k=1$ ($A=PDP^{-1}$).

> [!question]- Check (slide 10): (a) Compute $D^4$ for $D=\operatorname{diag}(2,-1,\tfrac12)$. (b) If $Av=-2v$, find $A^5v$.
> (a) $D^4=\operatorname{diag}(16,1,\tfrac{1}{16})$. (b) $A^5v=(-2)^5v=-32v$ (eigenvalue $-32$, same eigenvector $v$).

### Slide 11 · Computing high powers ($A^{10}$)
![[math501_lecture_06_math501_chapter_6_p011.jpg]]
- Invert $P$ once, raise only diagonal entries to $k$, then compute $PD^kP^{-1}$ (giving a closed formula for all $k$ at the same effort).
- Quick check: $\operatorname{tr}(A^k)$ must equal $\sum\lambda_i^k$ and $k=1$ must recover $A$.

> [!question]- Check (slide 11): Using $P=\begin{pmatrix}1&1\\2&1\end{pmatrix}$, $P^{-1}=\begin{pmatrix}-1&1\\2&-1\end{pmatrix}$, $D=\operatorname{diag}(1,3)$ for $A=\begin{pmatrix}5&-2\\4&-1\end{pmatrix}$, find $A^k$ and $A^5$, and verify $\operatorname{tr}(A^5)$.
> $A^k=\begin{pmatrix}1&3^k\\2&3^k\end{pmatrix}\begin{pmatrix}-1&1\\2&-1\end{pmatrix}=\begin{pmatrix}2\cdot 3^k-1&1-3^k\\2\cdot 3^k-2&2-3^k\end{pmatrix}$.
> For $k=5$ ($3^5=243$): $A^5=\begin{pmatrix}485&-242\\484&-241\end{pmatrix}$. Trace check: $485-241=244=1^5+3^5$.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Eigenvalue, eigenvector | $Av=\lambda v$, $v\neq\mathbf 0$ |
| Characteristic polynomial | $p_A(\lambda)=\det(\lambda\mathcal I_n-A)$; $\sum\lambda_i=\operatorname{tr}A$, $\prod\lambda_i=\det A$ |
| Eigenvectors for $\lambda$ | Nonzero solutions of $(\lambda\mathcal I_n-A)x=\mathbf O$ |
| Triangular matrix | Eigenvalues are the main-diagonal entries |
| Cayley-Hamilton | $p_A(A)=O_{n\times n}$ (gives $A^{-1}$ and power reductions) |
| Linearly independent | $\sum\alpha_i\vec v_i=\vec 0\implies\text{all }\alpha_i=0$ ($n$ vectors in $\mathbb R^n$: $\det V\neq 0$) |
| Similar / diagonalizable | $B=P^{-1}AP$; diagonalizable iff $n$ independent eigenvectors ($P^{-1}AP=D$) |
| Powers | $A^k=PD^kP^{-1}$; eigenvalues of $A^k$ are $\lambda_i^k$ |

## Check yourself
> [!question]- 1. Find the eigenvalues of $B=\begin{pmatrix}1&4\\1&1\end{pmatrix}$.
> $p_B=(\lambda-1)^2-4=\lambda^2-2\lambda-3=(\lambda-3)(\lambda+1)\implies \lambda=3,-1$.

> [!question]- 2. Find the eigenvalues and eigenvectors of $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$.
> $p_A=\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)$. $\lambda=5$: $\begin{pmatrix}1\\1\end{pmatrix}$. $\lambda=2$: $\begin{pmatrix}1\\-2\end{pmatrix}$.

> [!question]- 3. Use Cayley-Hamilton to invert $A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$.
> $p_A=\lambda^2-3\lambda+1\implies A^2-3A+\mathcal I_2=O\implies A^{-1}=3\mathcal I_2-A=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$.

> [!question]- 4. Are $(4,0,1,-2)$, $(-3,4,0,3)$, $(-5,12,1,7)$ linearly independent?
> Dependent: row reduction gives $\alpha_1+\alpha_3=0$, $\alpha_2+3\alpha_3=0$, so $v_3=v_1+3v_2$.

> [!question]- 5. Is $A=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ diagonalizable?
> No: $\lambda=1$ (double), but $\mathcal I_2-A=\begin{pmatrix}0&-1\\0&0\end{pmatrix}$ forces $x_2=0$, giving only one independent eigenvector $\begin{pmatrix}1\\0\end{pmatrix}$.

> [!question]- 6. For $A=\begin{pmatrix}2&-1\\-2&3\end{pmatrix}$ with $P=\begin{pmatrix}1&-1\\1&2\end{pmatrix}$ and $D=\operatorname{diag}(1,4)$, find $A^3$ and its eigenvalues.
> $P^{-1}=\tfrac13\begin{pmatrix}2&1\\-1&1\end{pmatrix}$, $D^3=\operatorname{diag}(1,64)\implies A^3=PD^3P^{-1}=\begin{pmatrix}22&-21\\-42&43\end{pmatrix}$; eigenvalues $1$ and $64$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L05 - Matrices and determinants]]. Next: [[MATH501 L07 - Linear systems of ODEs]]
- Full step-by-step notes (PDF): [MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_06/MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_06/MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf`
- Original chapter notes (PDF): [Math501 Chapter 6.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_06/Math501%20Chapter%206.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_06/Math501 Chapter 6.pdf`
- Quiz: [[MATH501 L06 - Eigenvalues and eigenvectors - quiz]]

Slides not embedded: none.
