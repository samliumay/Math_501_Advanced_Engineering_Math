---
course: MATH 501 Advanced Engineering Mathematics
lecture: 5
title: Matrices and determinants
tags: [math501, lecture]
slides: lectures/lecture_05/Math501 Chapter 5.pdf
full_notes: lecture_notes/lecture_05/MATH501_Lecture_05_Matrices_Determinants.pdf
---
# MATH 501 · Lecture 5 · Matrices and determinants

> [!summary] In short
> - Add and scale matrices entry by entry. Multiply row by column: inner dimensions must match, and $AB\neq BA$ in general.
> - Transpose swaps rows and columns, reversing product order: $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$.
> - $\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc$; a square matrix is invertible iff $\det A\neq 0$.
> - Larger determinants: cofactor expansion along any row or column (pick the most zeros), or row reduction to upper triangular form.
> - Row swap flips sign; scaling one row by $k$ multiplies $\det$ by $k$ (so $\det(kA)=k^n\det A$); adding a row multiple leaves $\det$ unchanged.

The slide numbers below are the pages of the Chapter 5 PDF (page 1 is printed page 80).

## 1. Matrices and their operations (slides 1–2)

### Slide 1 · Matrix notation, size, and equality
![[math501_lecture_05_math501_chapter_5_p001.jpg]]
- An $n\times m$ matrix has $n$ rows and $m$ columns; $a_{ij}$ sits in row $i$, column $j$ (row index always comes first).
- Special shapes: a $1\times m$ matrix is a row vector, an $n\times 1$ matrix is a column vector, and an $n\times n$ matrix is square with main diagonal $a_{11}, a_{22}, \dots, a_{nn}$.
- Equality $A=B$ requires both identical dimensions and entrywise agreement $a_{ij}=b_{ij}$ for every $(i,j)$.

> [!question]- Check (slide 1): $A$ has rows $(4,-1,7)$ and $(0,3,-2)$. Give its size and $a_{12}, a_{21}, a_{23}$. Find $x,y$ so $\begin{pmatrix}x+1&2\\3&2y\end{pmatrix}=\begin{pmatrix}5&2\\3&-8\end{pmatrix}$.
> - **Size and entries:** $A$ has $2$ rows and $3$ columns, so its size is $2\times 3$.
> - Reading (row, col): $a_{12}=-1$ (row 1, col 2), $a_{21}=0$ (row 2, col 1), and $a_{23}=-2$ (row 2, col 3).
> - **Matrix equality:** Equating entries at $(1,1)$ and $(2,2)$ gives $x+1=5\implies x=4$ and $2y=-8\implies y=-4$ (the off-diagonal entries $2$ and $3$ already match).

### Slide 2 · Addition, scaling, and matrix multiplication
![[math501_lecture_05_math501_chapter_5_p002.jpg]]
- For $A$ ($n\times k$) and $B$ ($k\times m$), $AB$ is $n\times m$ with $c_{ij}=\sum_{r=1}^{k}a_{ir}b_{rj}$ (dot product of row $i$ of $A$ with column $j$ of $B$).
- Noncommutativity breaks scalar algebra shortcuts: $(A+B)^2=A^2+AB+BA+B^2$, which equals $A^2+2AB+B^2$ only when $AB=BA$.

> [!warning] Watch out
> - $AB$ exists only when columns of $A$ = rows of $B$.
> - $A^2$ means $AA$, never "square each entry".

> [!question]- Check (slide 2): Let $A=\begin{pmatrix}1&2\\3&-1\end{pmatrix}$ and $B=\begin{pmatrix}2&0\\1&4\end{pmatrix}$. Show $(A+B)^2\neq A^2+2AB+B^2$ and identify the mistake.
> - First compute $A+B=\begin{pmatrix}3&2\\4&3\end{pmatrix}$, so $(A+B)^2=\begin{pmatrix}3&2\\4&3\end{pmatrix}\begin{pmatrix}3&2\\4&3\end{pmatrix}=\begin{pmatrix}9+8&6+6\\12+12&8+9\end{pmatrix}=\begin{pmatrix}17&12\\24&17\end{pmatrix}$.
> - Separately, $A^2=\begin{pmatrix}7&0\\0&7\end{pmatrix}$, $B^2=\begin{pmatrix}4&0\\6&16\end{pmatrix}$, $AB=\begin{pmatrix}4&8\\5&-4\end{pmatrix}$, and $BA=\begin{pmatrix}2&4\\13&-2\end{pmatrix}$.
> - Thus $A^2+2AB+B^2=\begin{pmatrix}19&16\\16&15\end{pmatrix}\neq (A+B)^2$.
> - The mistake is assuming $AB=BA$: the true expansion is $(A+B)^2=A^2+AB+BA+B^2=\begin{pmatrix}17&12\\24&17\end{pmatrix}$.

## 2. Special matrices, transpose, and symmetry (slides 3–4)

### Slide 3 · Product dimensions and special matrices
![[math501_lecture_05_math501_chapter_5_p003.jpg]]
- For non-square $A$ ($n\times k$) and $B$ ($k\times n$), $AB$ ($n\times n$) and $BA$ ($k\times k$) are both defined yet have different sizes.
- Every diagonal matrix is both upper and lower triangular; the product of two upper triangular matrices stays upper triangular with diagonal entries multiplied.

> [!question]- Check (slide 3): For $A=\begin{pmatrix}1&0&2\\-1&3&1\end{pmatrix}$ and $B=\begin{pmatrix}2&1\\0&-1\\4&3\end{pmatrix}$, give the sizes and compute $AB$ and $BA$.
> - $A$ is $2\times 3$ and $B$ is $3\times 2$, so $AB$ is $2\times 2$ and $BA$ is $3\times 3$.
> - $AB=\begin{pmatrix}1(2)+0(0)+2(4)&1(1)+0(-1)+2(3)\\(-1)(2)+3(0)+1(4)&(-1)(1)+3(-1)+1(3)\end{pmatrix}=\begin{pmatrix}10&7\\2&-1\end{pmatrix}$.
> - $BA=\begin{pmatrix}2(1)+1(-1)&2(0)+1(3)&2(2)+1(1)\\0(1)+(-1)(-1)&0(0)+(-1)(3)&0(2)+(-1)(1)\\4(1)+3(-1)&4(0)+3(3)&4(2)+3(1)\end{pmatrix}=\begin{pmatrix}1&3&5\\1&-3&-1\\1&9&11\end{pmatrix}$.
> - Because $AB$ and $BA$ do not even share the same dimensions, $AB\neq BA$.

### Slide 4 · Transpose, symmetric, and skew-symmetric matrices
![[math501_lecture_05_math501_chapter_5_p004.jpg]]
- Transposing swaps rows and columns ($(A^{\mathsf T})_{ij}=a_{ji}$), satisfies $(A^{\mathsf T})^{\mathsf T}=A$ and $(A+B)^{\mathsf T}=A^{\mathsf T}+B^{\mathsf T}$, and makes $A^{\mathsf T}A$ symmetric for any matrix $A$.
- Skew-symmetric ($A^{\mathsf T}=-A$) forces $a_{ii}=-a_{ii}\implies a_{ii}=0$ on the entire main diagonal.
- **Decomposition (beyond the slides):** every square matrix splits uniquely into symmetric + skew-symmetric parts: $A=S+K$ with $S=\tfrac12(A+A^{\mathsf T})$ and $K=\tfrac12(A-A^{\mathsf T})$.

> [!warning] Watch out
> Product order reverses under transpose: $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$, not $A^{\mathsf T}B^{\mathsf T}$.

> [!question]- Check (slide 4): For $A=\begin{pmatrix}1&2\\0&3\end{pmatrix}$ and $B=\begin{pmatrix}4&-1\\2&5\end{pmatrix}$, verify $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}\neq A^{\mathsf T}B^{\mathsf T}$, and split $A$ into $S+K$.
> - First multiply $AB=\begin{pmatrix}4+4&-1+10\\0+6&0+15\end{pmatrix}=\begin{pmatrix}8&9\\6&15\end{pmatrix}$, so $(AB)^{\mathsf T}=\begin{pmatrix}8&6\\9&15\end{pmatrix}$.
> - With $A^{\mathsf T}=\begin{pmatrix}1&0\\2&3\end{pmatrix}$ and $B^{\mathsf T}=\begin{pmatrix}4&2\\-1&5\end{pmatrix}$, we get $B^{\mathsf T}A^{\mathsf T}=\begin{pmatrix}8&6\\9&15\end{pmatrix}=(AB)^{\mathsf T}$, whereas $A^{\mathsf T}B^{\mathsf T}=\begin{pmatrix}4&2\\5&19\end{pmatrix}=(BA)^{\mathsf T}\neq (AB)^{\mathsf T}$.
> - Symmetric/skew-symmetric split of $A$: $S=\tfrac12(A+A^{\mathsf T})=\tfrac12\begin{pmatrix}2&2\\2&6\end{pmatrix}=\begin{pmatrix}1&1\\1&3\end{pmatrix}$ ($S^{\mathsf T}=S$) and $K=\tfrac12(A-A^{\mathsf T})=\tfrac12\begin{pmatrix}0&2\\-2&0\end{pmatrix}=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ ($K^{\mathsf T}=-K$), with $S+K=A$.

## 3. Determinants, inverses, minors, and cofactors (slide 5)

### Slide 5 · 2x2 determinant, inverse, minors, and cofactors
![[math501_lecture_05_math501_chapter_5_p005.jpg]]
- Cofactor sign $(-1)^{i+j}$ follows a checkerboard starting with $+$ at $(1,1)$ (flips sign only when $i+j$ is odd).
- **General $n\times n$ inverse (beyond the slides):** form the cofactor matrix $C=[C_{ij}]$, transpose it to get the **adjugate** $\operatorname{adj}(A)=C^{\mathsf T}$, then $A^{-1}=\dfrac{1}{\det A}\operatorname{adj}(A)$ whenever $\det A\neq 0$ (matches the $2\times 2$ formula).

> [!warning] Watch out
> Vertical bars around a matrix mean the determinant—a single signed number that can be negative, not an absolute value.

> [!question]- Check (slide 5): (a) Find $A^{-1}$ for $A=\begin{pmatrix}5&3\\4&2\end{pmatrix}$ and find all $t$ making $\begin{pmatrix}t&2\\8&t\end{pmatrix}$ singular. (b) For $B$ with rows $(2,-1,3),(0,4,1),(5,2,-2)$, find $M_{23}$ and its cofactor $C_{23}$.
> - **(a) Inverse:** $\det A=5(2)-3(4)=10-12=-2\neq 0$, so $A^{-1}=\dfrac{1}{-2}\begin{pmatrix}2&-3\\-4&5\end{pmatrix}=\begin{pmatrix}-1&3/2\\2&-5/2\end{pmatrix}$ (check: $AA^{-1}=\mathcal I_2$).
> - **(a) Singularity:** $\det\begin{pmatrix}t&2\\8&t\end{pmatrix}=t^2-16=0\implies t=\pm 4$.
> - **(b) Minor and cofactor:** Deleting row $2$ and column $3$ of $B$ leaves $\begin{pmatrix}2&-1\\5&2\end{pmatrix}$, so $M_{23}=2(2)-(-1)(5)=4+5=9$.
> - Applying the checkerboard sign $(-1)^{2+3}=(-1)^5=-1$ gives $C_{23}=-M_{23}=-9$.

## 4. Cofactor expansion and triangular matrices (slides 6–7)

### Slide 6 · Cofactor expansion along any row or column
![[math501_lecture_05_math501_chapter_5_p006.jpg]]
- Every row and every column produces the exact same determinant; always choose the line with the most zeros to skip minors.
- Track the checkerboard sign $(-1)^{k+j}$ carefully—the most common error is dropping the minus on odd $k+j$.

> [!question]- Check (slide 6): For $A$ with rows $(2,-1,3),(0,4,1),(5,2,-2)$, compute $\det A$ along row 2 and confirm along column 1.
> - Both row $2$ and column $1$ contain the zero $a_{21}=0$, leaving only two minors to evaluate.
> - **Along row 2** (signs $-,+,-$): $\det A=-0+4\begin{vmatrix}2&3\\5&-2\end{vmatrix}-1\begin{vmatrix}2&-1\\5&2\end{vmatrix}=4(-4-15)-1(4+5)=4(-19)-9=-76-9=-85$.
> - **Along column 1** (signs $+,-,+$): $\det A=2\begin{vmatrix}4&1\\2&-2\end{vmatrix}-0+5\begin{vmatrix}-1&3\\4&1\end{vmatrix}=2(-8-2)+5(-1-12)=2(-10)+5(-13)=-20-65=-85$. Both agree.

### Slide 7 · Higher-order expansion, zero lines, and triangular matrices
![[math501_lecture_05_math501_chapter_5_p007.jpg]]
- A zero row/column forces $\det A=0$, but $\det A=0$ does not require a zero line (e.g., $\det\begin{pmatrix}1&2\\2&4\end{pmatrix}=0$).
- The diagonal-product rule holds strictly for the **main** diagonal (top-left to bottom-right); zeros above or below the anti-diagonal do not make a matrix triangular.

> [!question]- Check (slide 7): Compute $\det A$ for (a) $A$ with rows $(2,0,1,0),(1,3,-1,2),(0,0,4,0),(3,0,2,1)$ and (b) $B$ with rows $(0,0,3),(0,2,1),(4,5,6)$ (why isn't $\det B=0$?).
> - **(a)** Row $3$ has three zeros and only $a_{33}=4$ with sign $(-1)^{3+3}=+1$: $\det A=4\begin{vmatrix}2&0&0\\1&3&2\\3&0&1\end{vmatrix}$.
> - Expanding the $3\times 3$ along its first row (two zeros) gives $\det A=4\cdot 2\begin{vmatrix}3&2\\0&1\end{vmatrix}=8(3\cdot 1-2\cdot 0)=24$.
> - **(b)** $B$ is **not** triangular because nonzero entries sit on both sides of the main diagonal ($a_{13}=3$ above, $a_{31}=4$ below), so the main-diagonal product rule does not apply.
> - Expanding along row $1$ (signs $+,-,+$) gives $\det B=3\begin{vmatrix}0&2\\4&5\end{vmatrix}=3(0-8)=-24\neq 0$.

## 5. Transpose and row operations (slides 8–9)

### Slide 8 · Transpose and elementary row/column operations
![[math501_lecture_05_math501_chapter_5_p008.jpg]]
- Because $\det(A^{\mathsf T})=\det A$, every row rule applies identically to columns.
- Scaling *every* entry of an $n\times n$ matrix multiplies all $n$ rows by $k$, giving $\det(kA)=k^n\det A$.
- **Product and inverse (beyond the slides):** $\det(AB)=\det A\det B$ (no sum rule: $\det(A+B)\neq\det A+\det B$ in general), hence $\det(A^{-1})=1/\det A$.

> [!warning] Watch out
> Scaling one row by $k$ multiplies $\det$ by $k$; scaling the whole $n\times n$ matrix gives $\det(kA)=k^n\det(A)$.

> [!question]- Check (slide 8): If $A$ is $3\times 3$ with $\det A=5$, find $\det$ after: (a) swapping rows 1 and 3, (b) multiplying row 2 by $4$, (c) $R_3\leftarrow R_3+7R_1$, (d) $2A$, (e) $A^{-1}$. Also find $t$ making rows $(1,2,-1),(3,t,-3),(0,1,4)$ singular without expanding.
> - **(a)** Row swap flips sign: $\det=-5$.
> - **(b)** Scaling a single row by $4$ multiplies $\det$ by $4$: $\det=4\cdot 5=20$.
> - **(c)** Adding a multiple of one row to another leaves $\det$ unchanged: $\det=5$.
> - **(d)** Scaling all $n=3$ rows by $2$ gives $\det(2A)=2^3\det A=8\cdot 5=40$.
> - **(e)** Inverse rule: $\det(A^{-1})=1/\det A=1/5$.
> - **Singularity:** Comparing rows $1$ and $2$, $(3,t,-3)=3(1,2,-1)$ holds when $t=6$; proportional rows force $\det=0$ without expanding.

### Slide 9 · Determinants by row reduction
![[math501_lecture_05_math501_chapter_5_p009.jpg]]
- Reduce to upper triangular form using $R_i\leftarrow R_i+cR_j$ (no effect on $\det$), multiplying an outside running factor by $-1$ for each swap and by $k$ for each factor pulled out of a row, then multiply the final diagonal entries.
- Far faster than cofactor expansion for $n\ge 4$ ($O(n^3)$ vs. $O(n!)$).

> [!question]- Check (slide 9): Compute $\det A$ for $A$ with rows $(0,2,-4),(2,4,6),(3,1,5)$ by row reduction, tracking every factor.
> - Swap $R_1\leftrightarrow R_2$ (outside factor $-1$): rows $(2,4,6),(0,2,-4),(3,1,5)$.
> - Factor $2$ out of $R_1$ (outside factor $-1\cdot 2=-2$): rows $(1,2,3),(0,2,-4),(3,1,5)$.
> - Eliminate column 1 via $R_3\leftarrow R_3-3R_1$ (no det change): rows $(1,2,3),(0,2,-4),(0,-5,-4)$.
> - Factor $2$ out of $R_2$ (outside factor $-2\cdot 2=-4$): rows $(1,2,3),(0,1,-2),(0,-5,-4)$.
> - Eliminate column 2 via $R_3\leftarrow R_3+5R_2$ (no det change): rows $(1,2,3),(0,1,-2),(0,0,-14)$.
> - Multiply the outside factor by the upper-triangular diagonal product: $\det A=(-4)(1\cdot 1\cdot(-14))=56$.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Product $AB$ | $c_{ij}=\sum_r a_{ir}b_{rj}$, needs columns of $A$ = rows of $B$ |
| Transpose | $A^{\mathsf T}=[a_{ji}]$, $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$ |
| Symmetric / skew-symmetric | $A^{\mathsf T}=A$ / $A^{\mathsf T}=-A$ (zero diagonal) |
| $2\times 2$ determinant & inverse | $\det A=ad-bc$; $A^{-1}=\dfrac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ |
| Minor & cofactor | $M_{ij}$ = submatrix det after deleting row $i$, col $j$; $C_{ij}=(-1)^{i+j}M_{ij}$ |
| Cofactor expansion | $\det A=\sum_j(-1)^{k+j}a_{kj}M_{kj}$ along any row $k$ (or column) |
| Triangular determinant | $\det A=a_{11}a_{22}\cdots a_{nn}$ |
| Row ops & scaling | Swap: $\times(-1)$; scale 1 row by $k$: $\times k$; row add: unchanged; $\det(kA)=k^n\det A$ |
| Product & inverse det | $\det(AB)=\det A\det B$; $\det(A^{-1})=1/\det A$ |

## Check yourself
> [!question]- 1. $A$ has rows $(1,2),(0,1)$ and $B$ has rows $(0,1),(1,0)$. Is $AB=BA$?
> - Compute $AB=\begin{pmatrix}1&2\\0&1\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix}=\begin{pmatrix}0+2&1+0\\0+1&0+0\end{pmatrix}=\begin{pmatrix}2&1\\1&0\end{pmatrix}$.
> - Compute $BA=\begin{pmatrix}0&1\\1&0\end{pmatrix}\begin{pmatrix}1&2\\0&1\end{pmatrix}=\begin{pmatrix}0+0&0+1\\1+0&2+0\end{pmatrix}=\begin{pmatrix}0&1\\1&2\end{pmatrix}$.
> - Since $(1,1)$ entries differ ($2\neq 0$), $AB\neq BA$.

> [!question]- 2. Classify: (a) rows $(0,2),(-2,0)$; (b) rows $(1,4),(4,0)$; (c) rows $(1,2),(3,1)$.
> - **(a)** $A^{\mathsf T}=\begin{pmatrix}0&-2\\2&0\end{pmatrix}=-A$: **skew-symmetric** (note the zero main diagonal and $a_{21}=-a_{12}$).
> - **(b)** $B^{\mathsf T}=\begin{pmatrix}1&4\\4&0\end{pmatrix}=B$: **symmetric**.
> - **(c)** $C^{\mathsf T}=\begin{pmatrix}1&3\\2&1\end{pmatrix}$, which equals neither $C$ nor $-C$: **neither**.

> [!question]- 3. Invert $\begin{pmatrix}3&1\\5&2\end{pmatrix}$. Is $\begin{pmatrix}2&4\\1&2\end{pmatrix}$ invertible?
> - **First matrix:** $\det=3(2)-1(5)=6-5=1\neq 0$, so it is invertible with inverse $\dfrac{1}{1}\begin{pmatrix}2&-1\\-5&3\end{pmatrix}=\begin{pmatrix}2&-1\\-5&3\end{pmatrix}$ (check: $\begin{pmatrix}3&1\\5&2\end{pmatrix}\begin{pmatrix}2&-1\\-5&3\end{pmatrix}=\mathcal I_2$).
> - **Second matrix:** $\det=2(2)-4(1)=4-4=0$, so it is singular (**not invertible**).

> [!question]- 4. Compute $\det$ of rows $(2,0,1),(1,3,0),(0,1,4)$ along row 1.
> - Expanding along row $1$ with checkerboard signs $(+,-,+)$:
>   $$\det=2\begin{vmatrix}3&0\\1&4\end{vmatrix}-0\begin{vmatrix}1&0\\0&4\end{vmatrix}+1\begin{vmatrix}1&3\\0&1\end{vmatrix}.$$
> - Evaluating the $2\times 2$ minors: $2(12-0)-0+1(1-0)=24+1=25$.

> [!question]- 5. Why is $\det$ of rows $(1,2,3),(4,5,6),(2,4,6)$ zero?
> - Row $3$ is an exact scalar multiple of row $1$: $R_3=2R_1$.
> - Performing the determinant-preserving operation $R_3\leftarrow R_3-2R_1$ produces a zero row $(0,0,0)$, which forces $\det=0$.

> [!question]- 6. Compute $\det$ of rows $(1,2,3),(2,5,7),(1,3,5)$ by row reduction.
> - Eliminate column $1$ using $R_2\leftarrow R_2-2R_1$ and $R_3\leftarrow R_3-R_1$ (no change to $\det$): rows become $(1,2,3),(0,1,1),(0,1,2)$.
> - Eliminate column $2$ using $R_3\leftarrow R_3-R_2$ (no change to $\det$): rows become $(1,2,3),(0,1,1),(0,0,1)$.
> - Since no swaps or row scalings were used, $\det$ is the product of the upper-triangular diagonal entries: $1\cdot 1\cdot 1=1$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L04 - Series solutions of ODEs]]. Next: [[MATH501 L06 - Eigenvalues and eigenvectors]]
- Full step-by-step notes (PDF): [MATH501_Lecture_05_Matrices_Determinants.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_05/MATH501_Lecture_05_Matrices_Determinants.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_05/MATH501_Lecture_05_Matrices_Determinants.pdf`
- Original chapter notes (PDF): [Math501 Chapter 5.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_05/Math501%20Chapter%205.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_05/Math501 Chapter 5.pdf`
- Quiz: [[MATH501 L05 - Matrices and determinants - quiz]]

Slides not embedded: none.
