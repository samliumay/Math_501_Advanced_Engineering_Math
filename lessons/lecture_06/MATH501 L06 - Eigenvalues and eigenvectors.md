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
> - Compute $Av=\begin{pmatrix}2-1\\0\\1-2\end{pmatrix}=\begin{pmatrix}1\\0\\-1\end{pmatrix}=1\cdot v$, so $v$ is an eigenvector with eigenvalue $\lambda=1$.
> - Compute $Aw=\begin{pmatrix}2+1\\0\\1+2\end{pmatrix}=\begin{pmatrix}3\\0\\3\end{pmatrix}=3\cdot w$, so $w$ is an eigenvector with eigenvalue $\lambda=3$.
> - Compute $Au=\begin{pmatrix}2\\3\\1\end{pmatrix}$; the third entry is $1\neq 0=\lambda\cdot 0$, so $Au$ cannot be a scalar multiple of $u$ (not an eigenvector).
> - By linearity, $A(5v)=5(Av)=5(1\cdot v)=1\cdot(5v)$ with $5v\neq\mathbf 0$, so $5v$ is also an eigenvector for $\lambda=1$.

### Slide 2 · Characteristic polynomial and eigenvalue checks
![[math501_lecture_06_math501_chapter_6_p002.jpg]]
- **Quick sanity checks (beyond the slides):** $\sum\lambda_i=\operatorname{tr}(A)$ (diagonal sum) and $\prod\lambda_i=\det(A)$ (counting root multiplicities); thus $A$ is invertible $\iff 0$ is not an eigenvalue.
- For $2\times 2$: $p_A(\lambda)=\lambda^2-\operatorname{tr}(A)\lambda+\det(A)$. Real matrices can have complex conjugate eigenvalues $\alpha\pm\beta i$ with complex eigenvectors.

> [!warning] Watch out
> Always form $\det(\lambda\mathcal I_n-A)$ (subtracting $A$ from $\lambda\mathcal I_n$), never $\det(A)-\lambda$.

> [!question]- Check (slide 2): Find $p_A(\lambda)$ and eigenvalues of (a) $A=\begin{pmatrix}1&2\\3&-4\end{pmatrix}$ and (b) $B=\begin{pmatrix}1&-2\\1&3\end{pmatrix}$, checking both via trace and determinant.
> - **(a)** $p_A(\lambda)=\det\begin{pmatrix}\lambda-1&-2\\-3&\lambda+4\end{pmatrix}=(\lambda-1)(\lambda+4)-6=\lambda^2+3\lambda-10=(\lambda+5)(\lambda-2)=0$, giving $\lambda=2,-5$.
> - Check (a): sum $2+(-5)=-3=1+(-4)=\operatorname{tr}A$; product $2(-5)=-10=-4-6=\det A$.
> - **(b)** $p_B(\lambda)=\det\begin{pmatrix}\lambda-1&2\\-1&\lambda-3\end{pmatrix}=(\lambda-1)(\lambda-3)+2=\lambda^2-4\lambda+5=0\implies \lambda=\dfrac{4\pm\sqrt{16-20}}{2}=2\pm i$.
> - Check (b): sum $(2+i)+(2-i)=4=1+3=\operatorname{tr}B$; product $(2+i)(2-i)=4+1=5=3+2=\det B$.

### Slide 3 · Triangular shortcut and eigenvector setup
![[math501_lecture_06_math501_chapter_6_p003.jpg]]
- For any triangular $A$, $\lambda\mathcal I_n-A$ is triangular, so its determinant is the diagonal product $\prod(\lambda-a_{ii})$.
- Solving $(\lambda_i\mathcal I_n-A)x=\mathbf O$ *must* produce at least one free variable; if only $x=\mathbf O$ solves it, $\lambda_i$ was computed incorrectly.

> [!warning] Watch out
> The diagonal shortcut requires a triangular matrix—never read eigenvalues off the diagonal of a non-triangular matrix.

> [!question]- Check (slide 3): (a) Read the eigenvalues of lower-triangular $L$ with rows $(5,0,0),(2,-1,0),(7,3,5)$. (b) Why aren't the eigenvalues of $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ equal to $0,0$?
> - **(a)** Because $L$ is lower triangular, $\det(\lambda\mathcal I_3-L)=(\lambda-5)(\lambda+1)(\lambda-5)=(\lambda-5)^2(\lambda+1)$, so the eigenvalues are the main-diagonal entries $\lambda=5$ (algebraic multiplicity $2$) and $\lambda=-1$.
> - **(b)** The matrix is **not** triangular ($a_{12}=a_{21}=1\neq 0$), so the diagonal shortcut fails.
> - Expanding directly: $p_A(\lambda)=\det\begin{pmatrix}\lambda&-1\\-1&\lambda\end{pmatrix}=\lambda^2-1=(\lambda-1)(\lambda+1)=0\implies \lambda=\pm 1$.

## 2. Computing eigenvectors and multiplicities (slides 4–5)

### Slide 4 · Worked 2x2 and 3x3 eigenvector systems
![[math501_lecture_06_math501_chapter_6_p004.jpg]]
- Because $\det(\lambda\mathcal I_2-A)=0$, the two rows of a $2\times 2$ eigensystem are always proportional—use one row and pick simple integer values for the free variable.
- Verify every eigenvector quickly by multiplying $Av$ and checking it equals $\lambda v$.

> [!question]- Check (slide 4): Find eigenvectors for $A=\begin{pmatrix}1&2\\3&-4\end{pmatrix}$ ($\lambda=2,-5$) and check $Av=\lambda v$.
> - **For $\lambda=2$:** $(2\mathcal I_2-A)x=\begin{pmatrix}1&-2\\-3&6\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O$. Both rows give $x_1-2x_2=0\implies x_1=2x_2$. Choosing $x_2=1$ gives $v_1=\begin{pmatrix}2\\1\end{pmatrix}$.
> - Check: $Av_1=\begin{pmatrix}2+2\\6-4\end{pmatrix}=\begin{pmatrix}4\\2\end{pmatrix}=2v_1$.
> - **For $\lambda=-5$:** $(-5\mathcal I_2-A)x=\begin{pmatrix}-6&-2\\-3&-1\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O$. Both rows give $3x_1+x_2=0\implies x_2=-3x_1$. Choosing $x_1=1$ gives $v_2=\begin{pmatrix}1\\-3\end{pmatrix}$.
> - Check: $Av_2=\begin{pmatrix}1-6\\3+12\end{pmatrix}=\begin{pmatrix}-5\\15\end{pmatrix}=-5v_2$.

### Slide 5 · Repeated eigenvalues, multiplicities, and Cayley-Hamilton intro
![[math501_lecture_06_math501_chapter_6_p005.jpg]]
- **Multiplicities (beyond the slides):** $1\le\text{geometric multiplicity (free variables)}\le\text{algebraic multiplicity (root order)}$. Here $\lambda=2$ has both $=2$, whereas $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ has geo $1<\text{alg } 2$.
- **Real symmetric matrices ($A^{\mathsf T}=A$):** always have real eigenvalues, equal algebraic and geometric multiplicities, and orthogonal eigenvectors for distinct $\lambda$.
- Section 6.3 begins at the bottom: every square matrix satisfies its own characteristic equation $p_A(A)=O_{n\times n}$.

> [!warning] Watch out
> A repeated eigenvalue does *not* guarantee multiple independent eigenvectors—always count free variables in $(\lambda\mathcal I_n-A)x=\mathbf O$.

> [!question]- Check (slide 5): Find eigenvalues and eigenvectors of $A$ with rows $(3,1,0),(0,3,0),(0,0,5)$. Give both multiplicities of $\lambda=3$.
> - Because $A$ is upper triangular, $p_A(\lambda)=(\lambda-3)^2(\lambda-5)=0$, giving $\lambda=3$ (algebraic multiplicity $2$) and $\lambda=5$ (algebraic multiplicity $1$).
> - **For $\lambda=3$:** $(3\mathcal I_3-A)x=\begin{pmatrix}0&-1&0\\0&0&0\\0&0&-2\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix}=\mathbf O$, which gives $-x_2=0$ and $-2x_3=0$.
> - Only $x_1$ is free, so every eigenvector for $\lambda=3$ is a nonzero multiple of $v_1=(1,0,0)^{\mathsf T}$. Thus $\lambda=3$ has **algebraic multiplicity $2$** and **geometric multiplicity $1$**.
> - **For $\lambda=5$:** $(5\mathcal I_3-A)x=\begin{pmatrix}2&-1&0\\0&2&0\\0&0&0\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix}=\mathbf O$, so $2x_2=0\implies x_2=0$ and $2x_1-x_2=0\implies x_1=0$, leaving $x_3$ free and giving $v_2=(0,0,1)^{\mathsf T}$.
> - In total $A$ has only $2$ linearly independent eigenvectors (fewer than $n=3$, so $A$ is not diagonalizable).

## 3. Cayley-Hamilton and linear independence (slides 6–7)

### Slide 6 · Matrix inverse via Cayley-Hamilton and linear independence
![[math501_lecture_06_math501_chapter_6_p006.jpg]]
- In $p_A(A)=O$, replace $\lambda^k\to A^k$ and the constant term $c_0\to c_0\mathcal I_n$; isolate $c_0\mathcal I_n$ and factor out $A$ to get $A^{-1}$ (possible iff $c_0\neq 0\iff\det A\neq 0$).
- The same identity reduces any higher power $A^m$ ($m\ge n$) to a linear combination of $\mathcal I_n, A,\dots,A^{n-1}$.
- Linear dependence/independence definitions start at the bottom of the slide.

> [!question]- Check (slide 6): For $A=\begin{pmatrix}1&2\\3&-4\end{pmatrix}$ with $p_A(\lambda)=\lambda^2+3\lambda-10$, use Cayley-Hamilton to find $A^{-1}$ and express $A^3$ as $\alpha A+\beta\mathcal I_2$.
> - **Inverse:** By Cayley-Hamilton, $A^2+3A-10\mathcal I_2=O\implies A(A+3\mathcal I_2)=10\mathcal I_2$.
> - Dividing by $10$ and multiplying by $A^{-1}$ gives $A^{-1}=\tfrac{1}{10}(A+3\mathcal I_2)=\tfrac{1}{10}\left(\begin{pmatrix}1&2\\3&-4\end{pmatrix}+\begin{pmatrix}3&0\\0&3\end{pmatrix}\right)=\tfrac{1}{10}\begin{pmatrix}4&2\\3&-1\end{pmatrix}$.
> - **Power reduction:** From $A^2=-3A+10\mathcal I_2$, multiply by $A$: $A^3=-3A^2+10A=-3(-3A+10\mathcal I_2)+10A=19A-30\mathcal I_2$.
> - Evaluating explicitly: $A^3=\begin{pmatrix}19&38\\57&-76\end{pmatrix}-\begin{pmatrix}30&0\\0&30\end{pmatrix}=\begin{pmatrix}-11&38\\57&-106\end{pmatrix}$ ($\alpha=19,\ \beta=-30$).

### Slide 7 · Testing linear independence
![[math501_lecture_06_math501_chapter_6_p007.jpg]]
- **Determinant test (beyond the slides):** for exactly $n$ vectors in $\mathbb R^n$, place them as columns of $V$: linearly independent $\iff\det V\neq 0$.
- When checking two vectors by ratios, verify *all* coordinates (matching the first two entries does not imply proportionality).

> [!question]- Exercise (slide 7): Determine whether the vectors $(4, 0, 1, -2)^T$, $(-3, 4, 0, 3)^T$, and $(-5, 12, 1, 7)^T$ are linearly dependent or linearly independent.
> 1. Set $\alpha_1\vec v_1 + \alpha_2\vec v_2 + \alpha_3\vec v_3 = \vec 0$, yielding the four scalar equations:
>    $$4\alpha_1 - 3\alpha_2 - 5\alpha_3 = 0,\quad 4\alpha_2 + 12\alpha_3 = 0,\quad \alpha_1 + \alpha_3 = 0,\quad -2\alpha_1 + 3\alpha_2 + 7\alpha_3 = 0.$$
> 2. From equation 3, $\alpha_1 = -\alpha_3$; from equation 2, $\alpha_2 = -3\alpha_3$.
> 3. Substitute into equations 1 and 4: $4(-\alpha_3) - 3(-3\alpha_3) - 5\alpha_3 = 0$ and $-2(-\alpha_3) + 3(-3\alpha_3) + 7\alpha_3 = 0$ (both hold identically for any $\alpha_3 \in \mathbb R$).
> 4. Choosing $\alpha_3 = -1$ gives $\alpha_1 = 1,\ \alpha_2 = 3 \implies \vec v_1 + 3\vec v_2 - \vec v_3 = \vec 0$ ($\vec v_3 = \vec v_1 + 3\vec v_2$). Because a nontrivial linear combination vanishes, the three vectors are **linearly dependent**.

> [!question]- Check (slide 7): Find all $k$ making $\vec v_1=(1,0,2)$, $\vec v_2=(2,1,0)$, $\vec v_3=(0,1,k)$ linearly dependent, and write $\vec v_3$ in terms of $\vec v_1,\vec v_2$ for that $k$.
> - Stack the vectors as columns of $V=\begin{pmatrix}1&2&0\\0&1&1\\2&0&k\end{pmatrix}$; they are linearly dependent iff $\det V=0$.
> - Expanding along row $1$: $\det V=1\begin{vmatrix}1&1\\0&k\end{vmatrix}-2\begin{vmatrix}0&1\\2&k\end{vmatrix}+0=k-2(-2)=k+4=0\implies k=-4$.
> - For $k=-4$, solve $\alpha_1\vec v_1+\alpha_2\vec v_2+\alpha_3\vec v_3=\vec 0$: row 2 gives $\alpha_2=-\alpha_3$, row 1 gives $\alpha_1=-2\alpha_2=2\alpha_3$, and row 3 checks $2(2\alpha_3)-4\alpha_3=0$.
> - Setting $\alpha_3=-1$ gives $2\vec v_1-\vec v_2+\vec v_3=\vec 0$, so $\vec v_3=-2\vec v_1+\vec v_2$ (check: $(-2+2, 0+1, -4+0)=(0,1,-4)$).

## 4. Diagonalization (slides 8–9)

### Slide 8 · Similarity and the diagonalization theorem
![[math501_lecture_06_math501_chapter_6_p008.jpg]]
- **Why $P^{-1}AP=D$ works (beyond the slides):** $AP=(A\mathbf p_1\ \cdots\ A\mathbf p_n)=(\lambda_1\mathbf p_1\ \cdots\ \lambda_n\mathbf p_n)=PD$; invertible $P$ then gives $P^{-1}AP=D$.
- Similar matrices share $p_A(\lambda)$, eigenvalues, trace, and determinant because $\det(\lambda\mathcal I-P^{-1}AP)=\det(P^{-1}(\lambda\mathcal I-A)P)=\det(\lambda\mathcal I-A)$.
- $n$ distinct eigenvalues guarantee diagonalizability; repeated eigenvalues require counting independent eigenvectors.

> [!warning] Watch out
> Eigenvalues on the diagonal of $D$ must appear in the exact same order as their eigenvector columns in $P$.

> [!question]- Check (slide 8): For $A=\begin{pmatrix}1&2\\0&3\end{pmatrix}$ and $P=\begin{pmatrix}1&1\\1&2\end{pmatrix}$, compute $B=P^{-1}AP$. Compare eigenvalues, trace, and det, and explain why $B$ is not diagonal.
> - First invert $P$: $\det P=1(2)-1(1)=1$, so $P^{-1}=\begin{pmatrix}2&-1\\-1&1\end{pmatrix}$.
> - Compute $AP=\begin{pmatrix}1&2\\0&3\end{pmatrix}\begin{pmatrix}1&1\\1&2\end{pmatrix}=\begin{pmatrix}3&5\\3&6\end{pmatrix}$, then $B=P^{-1}(AP)=\begin{pmatrix}2&-1\\-1&1\end{pmatrix}\begin{pmatrix}3&5\\3&6\end{pmatrix}=\begin{pmatrix}3&4\\0&1\end{pmatrix}$.
> - Both $A$ and $B$ are upper triangular with eigenvalues $1,3$, trace $4$, and determinant $3$ (similarity invariants).
> - $B$ is not diagonal because column $2$ of $P$, $\mathbf p_2=(1,2)^{\mathsf T}$, is not an eigenvector of $A$: $A\mathbf p_2=(5,6)^{\mathsf T}\neq\lambda(1,2)^{\mathsf T}$ (whereas column $1$, $(1,1)^{\mathsf T}$, is an eigenvector for $\lambda=3$).

### Slide 9 · Completing the diagonalization example
![[math501_lecture_06_math501_chapter_6_p009.jpg]]
- **Diagonalization recipe:** find the eigenvalues from $p_A(\lambda)=0$, solve $(\lambda_i\mathcal I_n-A)x=\mathbf O$ for $n$ linearly independent eigenvectors, place them as columns of $P$, and list the matching $\lambda_i$ along the diagonal of $D$.
- You can verify a diagonalization using $AP=PD$ without ever computing $P^{-1}$ (confirming $\det P\neq 0$ ensures $P$ is invertible).
- Neither $P$ nor $D$ is unique: scaling any eigenvector column of $P$ leaves $D$ unchanged, while swapping two columns of $P$ swaps the corresponding diagonal entries of $D$.

> [!question]- Check (slide 9): Diagonalize $A=\begin{pmatrix}5&-2\\4&-1\end{pmatrix}$ into $P$ and $D$, verify $AP=PD$, and state what happens if you swap columns of $P$.
> - **Characteristic polynomial:** $p_A(\lambda)=(\lambda-5)(\lambda+1)+8=\lambda^2-4\lambda+3=(\lambda-1)(\lambda-3)=0$, so $\lambda_1=1$ and $\lambda_2=3$.
> - **Eigenvector for $\lambda_1=1$:** $(\mathcal I_2-A)x=\begin{pmatrix}-4&2\\-4&2\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O\implies x_2=2x_1$, giving $v_1=\begin{pmatrix}1\\2\end{pmatrix}$.
> - **Eigenvector for $\lambda_2=3$:** $(3\mathcal I_2-A)x=\begin{pmatrix}-2&2\\-4&4\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O\implies x_1=x_2$, giving $v_2=\begin{pmatrix}1\\1\end{pmatrix}$.
> - **Assemble and verify:** $P=\begin{pmatrix}1&1\\2&1\end{pmatrix}$ ($\det P=-1\neq 0$) and $D=\operatorname{diag}(1,3)$. Then $AP=\begin{pmatrix}5-4&5-2\\4-2&4-1\end{pmatrix}=\begin{pmatrix}1&3\\2&3\end{pmatrix}$ and $PD=\begin{pmatrix}1&1\\2&1\end{pmatrix}\begin{pmatrix}1&0\\0&3\end{pmatrix}=\begin{pmatrix}1&3\\2&3\end{pmatrix}=AP$.
> - Swapping the columns of $P$ to $P_{\text{new}}=\begin{pmatrix}1&1\\1&2\end{pmatrix}$ swaps the diagonal order to $D_{\text{new}}=\operatorname{diag}(3,1)$.

## 5. Powers of a diagonalizable matrix (slides 10–11)

### Slide 10 · Matrix powers and eigenvalues of $A^k$
![[math501_lecture_06_math501_chapter_6_p010.jpg]]
- **Why $D^k=P^{-1}A^kP$:** inner $PP^{-1}=\mathcal I_n$ pairs cancel in $(P^{-1}AP)(P^{-1}AP)\cdots(P^{-1}AP)$, leaving $P^{-1}A^kP=D^k\implies A^k=PD^kP^{-1}$.
- Raising a diagonal matrix to the $k$-th power simply raises each diagonal entry to the $k$-th power ($D^k=\operatorname{diag}(\lambda_1^k,\dots,\lambda_n^k)$), turning $k-1$ matrix multiplications into two matrix products plus $n$ scalar powers (and giving $A^{-k}=PD^{-k}P^{-1}$ whenever all $\lambda_i\neq 0$).
- Repeatedly applying $Av=\lambda v$ yields $A^kv=\lambda^kv$: every eigenpair $(\lambda,v)$ of $A$ becomes $(\lambda^k,v)$ of $A^k$ (same eigenvector, eigenvalue raised to the $k$-th power).

> [!warning] Watch out
> $A^k=PD^kP^{-1}$, not $P^{-1}D^kP$—always sanity-check with $k=1$ ($A=PDP^{-1}$).

> [!question]- Check (slide 10): (a) Compute $D^4$ for $D=\operatorname{diag}(2,-1,\tfrac12)$. (b) If $Av=-2v$, find $A^5v$.
> - **(a)** Raise each diagonal entry to the $4$-th power: $2^4=16$, $(-1)^4=1$, and $(\tfrac12)^4=\tfrac{1}{16}$, so $D^4=\operatorname{diag}(16,1,\tfrac{1}{16})$.
> - **(b)** Applying $A$ repeatedly gives $A^2v=A(-2v)=-2(Av)=(-2)^2v$, and inductively $A^5v=(-2)^5v=-32v$.
> - Thus $v$ remains an eigenvector of $A^5$, with new eigenvalue $\lambda^5=-32$.

### Slide 11 · Computing high powers ($A^{10}$)
![[math501_lecture_06_math501_chapter_6_p011.jpg]]
- Invert $P$ once, raise only diagonal entries to $k$, then compute $PD^kP^{-1}$ (giving a closed formula for all $k$ at the same effort).
- Quick check: $\operatorname{tr}(A^k)$ must equal $\sum\lambda_i^k$, $\det(A^k)$ must equal $\prod\lambda_i^k$, and $k=1$ must recover $A$.

> [!question]- Check (slide 11): Using $P=\begin{pmatrix}1&1\\2&1\end{pmatrix}$, $P^{-1}=\begin{pmatrix}-1&1\\2&-1\end{pmatrix}$, $D=\operatorname{diag}(1,3)$ for $A=\begin{pmatrix}5&-2\\4&-1\end{pmatrix}$, find $A^k$ and $A^5$, and verify $\operatorname{tr}(A^5)$.
> - First multiply $PD^k=\begin{pmatrix}1&1\\2&1\end{pmatrix}\begin{pmatrix}1&0\\0&3^k\end{pmatrix}=\begin{pmatrix}1&3^k\\2&3^k\end{pmatrix}$.
> - Multiply on the right by $P^{-1}$: $A^k=\begin{pmatrix}1&3^k\\2&3^k\end{pmatrix}\begin{pmatrix}-1&1\\2&-1\end{pmatrix}=\begin{pmatrix}2\cdot 3^k-1&1-3^k\\2\cdot 3^k-2&2-3^k\end{pmatrix}$ (check $k=1$: $\begin{pmatrix}5&-2\\4&-1\end{pmatrix}=A$).
> - Setting $k=5$ ($3^5=243$) gives $A^5=\begin{pmatrix}486-1&1-243\\486-2&2-243\end{pmatrix}=\begin{pmatrix}485&-242\\484&-241\end{pmatrix}$.
> - Trace check: $\operatorname{tr}(A^5)=485-241=244$, matching $\lambda_1^5+\lambda_2^5=1^5+3^5=1+243=244$.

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
> - Form $p_B(\lambda)=\det(\lambda\mathcal I_2-B)=\det\begin{pmatrix}\lambda-1&-4\\-1&\lambda-1\end{pmatrix}=(\lambda-1)^2-4=\lambda^2-2\lambda-3$.
> - Factor: $(\lambda-3)(\lambda+1)=0\implies \lambda_1=3,\ \lambda_2=-1$.
> - Sanity check: $3+(-1)=2=\operatorname{tr}B$ and $3(-1)=-3=\det B$.

> [!question]- 2. Find the eigenvalues and eigenvectors of $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$.
> - **Characteristic polynomial:** $p_A(\lambda)=\det\begin{pmatrix}\lambda-4&-1\\-2&\lambda-3\end{pmatrix}=(\lambda-4)(\lambda-3)-2=\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)=0$, so $\lambda_1=5$ and $\lambda_2=2$.
> - **For $\lambda_1=5$:** $(5\mathcal I_2-A)x=\begin{pmatrix}1&-1\\-2&2\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O\implies x_1=x_2$, giving $v_1=\begin{pmatrix}1\\1\end{pmatrix}$ (check: $Av_1=(5,5)^{\mathsf T}=5v_1$).
> - **For $\lambda_2=2$:** $(2\mathcal I_2-A)x=\begin{pmatrix}-2&-1\\-2&-1\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O\implies x_2=-2x_1$, giving $v_2=\begin{pmatrix}1\\-2\end{pmatrix}$ (check: $Av_2=(2,-4)^{\mathsf T}=2v_2$).

> [!question]- 3. Use Cayley-Hamilton to invert $A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$.
> - Characteristic polynomial: $p_A(\lambda)=(\lambda-2)(\lambda-1)-1=\lambda^2-3\lambda+1$.
> - By Cayley-Hamilton, $A^2-3A+\mathcal I_2=O\implies \mathcal I_2=3A-A^2=A(3\mathcal I_2-A)$.
> - Therefore $A^{-1}=3\mathcal I_2-A=\begin{pmatrix}3&0\\0&3\end{pmatrix}-\begin{pmatrix}2&1\\1&1\end{pmatrix}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$ (check: $AA^{-1}=\mathcal I_2$).

> [!question]- 4. Are $(4,0,1,-2)$, $(-3,4,0,3)$, $(-5,12,1,7)$ linearly independent?
> - Set $\alpha_1\vec v_1+\alpha_2\vec v_2+\alpha_3\vec v_3=\vec 0$, yielding the four component equations:
>   $$4\alpha_1-3\alpha_2-5\alpha_3=0,\quad 4\alpha_2+12\alpha_3=0,\quad \alpha_1+\alpha_3=0,\quad -2\alpha_1+3\alpha_2+7\alpha_3=0.$$
> - Equation 3 gives $\alpha_1=-\alpha_3$, and equation 2 gives $\alpha_2=-3\alpha_3$.
> - Substituting into equations 1 and 4 gives $-4\alpha_3+9\alpha_3-5\alpha_3=0$ and $2\alpha_3-9\alpha_3+7\alpha_3=0$ (both identically satisfied), so $\alpha_3$ is free.
> - Choosing $\alpha_3=-1$ gives $\alpha_1=1,\ \alpha_2=3$, i.e., $\vec v_1+3\vec v_2-\vec v_3=\vec 0\implies \vec v_3=\vec v_1+3\vec v_2$. Thus the vectors are **linearly dependent**.

> [!question]- 5. Is $A=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ diagonalizable?
> - $A$ is upper triangular, so $p_A(\lambda)=(\lambda-1)^2$ gives $\lambda=1$ with algebraic multiplicity $2$.
> - Solving $(\mathcal I_2-A)x=\begin{pmatrix}0&-1\\0&0\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\mathbf O$ forces $x_2=0$, leaving only $x_1$ free and a single independent eigenvector $\begin{pmatrix}1\\0\end{pmatrix}$ (geometric multiplicity $1$).
> - Because $A$ lacks $n=2$ linearly independent eigenvectors, it is **not diagonalizable**.

> [!question]- 6. For $A=\begin{pmatrix}2&-1\\-2&3\end{pmatrix}$ with $P=\begin{pmatrix}1&-1\\1&2\end{pmatrix}$ and $D=\operatorname{diag}(1,4)$, find $A^3$ and its eigenvalues.
> - Invert $P$: $\det P=1(2)-(-1)(1)=3$, so $P^{-1}=\tfrac13\begin{pmatrix}2&1\\-1&1\end{pmatrix}$.
> - Cube the diagonal matrix: $D^3=\operatorname{diag}(1^3,4^3)=\operatorname{diag}(1,64)$.
> - Multiply $PD^3=\begin{pmatrix}1&-1\\1&2\end{pmatrix}\begin{pmatrix}1&0\\0&64\end{pmatrix}=\begin{pmatrix}1&-64\\1&128\end{pmatrix}$, then $A^3=(PD^3)P^{-1}=\tfrac13\begin{pmatrix}2+64&1-64\\2-128&1+128\end{pmatrix}=\tfrac13\begin{pmatrix}66&-63\\-126&129\end{pmatrix}=\begin{pmatrix}22&-21\\-42&43\end{pmatrix}$.
> - The eigenvalues of $A^3$ are $\lambda_1^3=1$ and $\lambda_2^3=64$ (trace check: $22+43=65=1+64$).

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L05 - Matrices and determinants]]. Next: [[MATH501 L07 - Linear systems of ODEs]]
- Full step-by-step notes (PDF): [MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_06/MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_06/MATH501_Lecture_06_Eigenvalues_Eigenvectors.pdf`
- Original chapter notes (PDF): [Math501 Chapter 6.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_06/Math501%20Chapter%206.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_06/Math501 Chapter 6.pdf`
- Quiz: [[MATH501 L06 - Eigenvalues and eigenvectors - quiz]]

Slides not embedded: none.
