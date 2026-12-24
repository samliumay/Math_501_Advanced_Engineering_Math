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
- An $n\times m$ matrix has $n$ rows and $m$ columns; $a_{ij}$ is row $i$, column $j$ (row index always first).
- Equality $A=B$ requires both the same dimensions and $a_{ij}=b_{ij}$ for every entry.

> [!question]- Check (slide 1): $A$ has rows $(4,-1,7)$ and $(0,3,-2)$. Give its size and $a_{12}, a_{21}, a_{23}$. Find $x,y$ so $\begin{pmatrix}x+1&2\\3&2y\end{pmatrix}=\begin{pmatrix}5&2\\3&-8\end{pmatrix}$.
> Size is $2\times 3$; $a_{12}=-1$, $a_{21}=0$, $a_{23}=-2$. Comparing $(1,1)$ and $(2,2)$: $x+1=5\implies x=4$, $2y=-8\implies y=-4$.

### Slide 2 · Addition, scaling, and matrix multiplication
![[math501_lecture_05_math501_chapter_5_p002.jpg]]
- For $A$ ($n\times k$) and $B$ ($k\times m$), $AB$ is $n\times m$ with $c_{ij}=\sum_{r=1}^{k}a_{ir}b_{rj}$ (dot product of row $i$ of $A$ with column $j$ of $B$).
- Noncommutativity breaks scalar algebra shortcuts: $(A+B)^2=A^2+AB+BA+B^2$, which equals $A^2+2AB+B^2$ only when $AB=BA$.

> [!warning] Watch out
> - $AB$ exists only when columns of $A$ = rows of $B$.
> - $A^2$ means $AA$, never "square each entry".

> [!question]- Check (slide 2): Let $A=\begin{pmatrix}1&2\\3&-1\end{pmatrix}$ and $B=\begin{pmatrix}2&0\\1&4\end{pmatrix}$. Show $(A+B)^2\neq A^2+2AB+B^2$ and identify the mistake.
> $A+B=\begin{pmatrix}3&2\\4&3\end{pmatrix}\implies (A+B)^2=\begin{pmatrix}17&12\\24&17\end{pmatrix}$. Meanwhile $A^2=\begin{pmatrix}7&0\\0&7\end{pmatrix}$, $B^2=\begin{pmatrix}4&0\\6&16\end{pmatrix}$, $AB=\begin{pmatrix}4&8\\5&-4\end{pmatrix}$, $BA=\begin{pmatrix}2&4\\13&-2\end{pmatrix}$.
> So $A^2+2AB+B^2=\begin{pmatrix}19&16\\16&15\end{pmatrix}\neq (A+B)^2$, whereas $A^2+AB+BA+B^2=\begin{pmatrix}17&12\\24&17\end{pmatrix}$ because $AB\neq BA$.

## 2. Special matrices, transpose, and symmetry (slides 3–4)

### Slide 3 · Product dimensions and special matrices
![[math501_lecture_05_math501_chapter_5_p003.jpg]]
- For non-square $A$ ($n\times k$) and $B$ ($k\times n$), $AB$ ($n\times n$) and $BA$ ($k\times k$) are both defined yet have different sizes.
- Every diagonal matrix is both upper and lower triangular; the product of two upper triangular matrices stays upper triangular with diagonal entries multiplied.

> [!question]- Check (slide 3): For $A=\begin{pmatrix}1&0&2\\-1&3&1\end{pmatrix}$ and $B=\begin{pmatrix}2&1\\0&-1\\4&3\end{pmatrix}$, give the sizes and compute $AB$ and $BA$.
> $AB$ is $2\times 2$: $\begin{pmatrix}10&7\\2&-1\end{pmatrix}$. $BA$ is $3\times 3$: $\begin{pmatrix}1&3&5\\1&-3&-1\\1&9&11\end{pmatrix}$. Different sizes, so $AB\neq BA$.

### Slide 4 · Transpose, symmetric, and skew-symmetric matrices
![[math501_lecture_05_math501_chapter_5_p004.jpg]]
- Skew-symmetric ($A^{\mathsf T}=-A$) forces $a_{ii}=-a_{ii}\implies a_{ii}=0$ on the entire main diagonal.
- **Decomposition (beyond the slides):** every square matrix splits uniquely into symmetric + skew-symmetric parts: $A=S+K$ with $S=\tfrac12(A+A^{\mathsf T})$ and $K=\tfrac12(A-A^{\mathsf T})$.

> [!warning] Watch out
> Product order reverses under transpose: $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$, not $A^{\mathsf T}B^{\mathsf T}$.

> [!question]- Check (slide 4): For $A=\begin{pmatrix}1&2\\0&3\end{pmatrix}$ and $B=\begin{pmatrix}4&-1\\2&5\end{pmatrix}$, verify $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}\neq A^{\mathsf T}B^{\mathsf T}$, and split $A$ into $S+K$.
> $AB=\begin{pmatrix}8&9\\6&15\end{pmatrix}\implies (AB)^{\mathsf T}=\begin{pmatrix}8&6\\9&15\end{pmatrix}=B^{\mathsf T}A^{\mathsf T}$, whereas $A^{\mathsf T}B^{\mathsf T}=\begin{pmatrix}4&2\\5&19\end{pmatrix}=(BA)^{\mathsf T}$.
> Symmetric/skew split of $A$: $S=\tfrac12(A+A^{\mathsf T})=\begin{pmatrix}1&1\\1&3\end{pmatrix}$, $K=\tfrac12(A-A^{\mathsf T})=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$.

## 3. Determinants, inverses, minors, and cofactors (slide 5)

### Slide 5 · 2x2 determinant, inverse, minors, and cofactors
![[math501_lecture_05_math501_chapter_5_p005.jpg]]
- Cofactor sign $(-1)^{i+j}$ follows a checkerboard starting with $+$ at $(1,1)$ (flips sign only when $i+j$ is odd).
- **General $n\times n$ inverse (beyond the slides):** form the cofactor matrix $C=[C_{ij}]$, transpose it to get the **adjugate** $\operatorname{adj}(A)=C^{\mathsf T}$, then $A^{-1}=\dfrac{1}{\det A}\operatorname{adj}(A)$ whenever $\det A\neq 0$ (matches the $2\times 2$ formula).

> [!warning] Watch out
> Vertical bars around a matrix mean the determinant—a single signed number that can be negative, not an absolute value.

> [!question]- Check (slide 5): (a) Find $A^{-1}$ for $A=\begin{pmatrix}5&3\\4&2\end{pmatrix}$ and find all $t$ making $\begin{pmatrix}t&2\\8&t\end{pmatrix}$ singular. (b) For $B$ with rows $(2,-1,3),(0,4,1),(5,2,-2)$, find $M_{23}$ and its cofactor $C_{23}$.
> (a) $\det A=10-12=-2\implies A^{-1}=-\tfrac12\begin{pmatrix}2&-3\\-4&5\end{pmatrix}=\begin{pmatrix}-1&3/2\\2&-5/2\end{pmatrix}$. Singular when $t^2-16=0\implies t=\pm 4$.
> (b) Deleting row 2, col 3 leaves $\begin{pmatrix}2&-1\\5&2\end{pmatrix}$: $M_{23}=4+5=9$, so $C_{23}=(-1)^{2+3}(9)=-9$.

## 4. Cofactor expansion and triangular matrices (slides 6–7)

### Slide 6 · Cofactor expansion along any row or column
![[math501_lecture_05_math501_chapter_5_p006.jpg]]
- Every row and every column produces the exact same determinant; always choose the line with the most zeros to skip minors.
- Track the checkerboard sign $(-1)^{k+j}$ carefully—the most common error is dropping the minus on odd $k+j$.

> [!question]- Check (slide 6): For $A$ with rows $(2,-1,3),(0,4,1),(5,2,-2)$, compute $\det A$ along row 2 and confirm along column 1.
> Both include $a_{21}=0$. Row 2: $0+4\begin{vmatrix}2&3\\5&-2\end{vmatrix}-1\begin{vmatrix}2&-1\\5&2\end{vmatrix}=4(-19)-9=-85$.
> Column 1: $2\begin{vmatrix}4&1\\2&-2\end{vmatrix}-0+5\begin{vmatrix}-1&3\\4&1\end{vmatrix}=2(-10)+5(-13)=-85$.

### Slide 7 · Higher-order expansion, zero lines, and triangular matrices
![[math501_lecture_05_math501_chapter_5_p007.jpg]]
- A zero row/column forces $\det A=0$, but $\det A=0$ does not require a zero line (e.g., $\det\begin{pmatrix}1&2\\2&4\end{pmatrix}=0$).
- The diagonal-product rule holds strictly for the **main** diagonal (top-left to bottom-right); zeros above or below the anti-diagonal do not make a matrix triangular.

> [!question]- Check (slide 7): Compute $\det A$ for (a) $A$ with rows $(2,0,1,0),(1,3,-1,2),(0,0,4,0),(3,0,2,1)$ and (b) $B$ with rows $(0,0,3),(0,2,1),(4,5,6)$ (why isn't $\det B=0$?).
> (a) Expand along row 3: $\det A=4\begin{vmatrix}2&0&0\\1&3&2\\3&0&1\end{vmatrix}=4\cdot 2\begin{vmatrix}3&2\\0&1\end{vmatrix}=24$.
> (b) $B$ is not triangular ($a_{31}=4\neq 0, a_{13}=3\neq 0$); expanding along row 1 gives $3\begin{vmatrix}0&2\\4&5\end{vmatrix}=-24$.

## 5. Transpose and row operations (slides 8–9)

### Slide 8 · Transpose and elementary row/column operations
![[math501_lecture_05_math501_chapter_5_p008.jpg]]
- Because $\det(A^{\mathsf T})=\det A$, every row rule applies identically to columns.
- Scaling *every* entry of an $n\times n$ matrix multiplies all $n$ rows by $k$, giving $\det(kA)=k^n\det A$.
- **Product and inverse (beyond the slides):** $\det(AB)=\det A\det B$ (no sum rule: $\det(A+B)\neq\det A+\det B$ in general), hence $\det(A^{-1})=1/\det A$.

> [!warning] Watch out
> Scaling one row by $k$ multiplies $\det$ by $k$; scaling the whole $n\times n$ matrix gives $\det(kA)=k^n\det(A)$.

> [!question]- Check (slide 8): If $A$ is $3\times 3$ with $\det A=5$, find $\det$ after: (a) swapping rows 1 and 3, (b) multiplying row 2 by $4$, (c) $R_3\leftarrow R_3+7R_1$, (d) $2A$, (e) $A^{-1}$. Also find $t$ making rows $(1,2,-1),(3,t,-3),(0,1,4)$ singular without expanding.
> (a) $-5$; (b) $20$; (c) $5$; (d) $2^3\cdot 5=40$; (e) $1/5$. For $t=6$, row 2 $=3\times$ row 1 (proportional rows $\implies \det=0$).

### Slide 9 · Determinants by row reduction
![[math501_lecture_05_math501_chapter_5_p009.jpg]]
- Reduce to upper triangular form using $R_i\leftarrow R_i+cR_j$ (no effect on $\det$), multiplying an outside running factor by $-1$ for each swap and by $k$ for each factor pulled out of a row, then multiply the final diagonal entries.
- Far faster than cofactor expansion for $n\ge 4$ ($O(n^3)$ vs. $O(n!)$).

> [!question]- Check (slide 9): Compute $\det A$ for $A$ with rows $(0,2,-4),(2,4,6),(3,1,5)$ by row reduction, tracking every factor.
> Swap $R_1\leftrightarrow R_2$ ($\times -1$), pull $2$ from $R_1$ ($\times 2$), $R_3-3R_1\to(0,-5,-4)$, pull $2$ from $R_2$ ($\times 2$), $R_3+5R_2\to(0,0,-14)$.
> Upper triangular diagonal is $(1,1,-14)$, so $\det A=(-1)(2)(2)(1\cdot 1\cdot(-14))=56$.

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
> $AB=\begin{pmatrix}2&1\\1&0\end{pmatrix}$, $BA=\begin{pmatrix}0&1\\1&2\end{pmatrix}$. Not equal.

> [!question]- 2. Classify: (a) rows $(0,2),(-2,0)$; (b) rows $(1,4),(4,0)$; (c) rows $(1,2),(3,1)$.
> (a) Skew-symmetric ($a_{21}=-a_{12}$, zero diagonal). (b) Symmetric. (c) Neither.

> [!question]- 3. Invert $\begin{pmatrix}3&1\\5&2\end{pmatrix}$. Is $\begin{pmatrix}2&4\\1&2\end{pmatrix}$ invertible?
> First: $\det=6-5=1$, inverse $\begin{pmatrix}2&-1\\-5&3\end{pmatrix}$. Second: $\det=4-4=0$, not invertible.

> [!question]- 4. Compute $\det$ of rows $(2,0,1),(1,3,0),(0,1,4)$ along row 1.
> $2(12-0)-0+1(1-0)=25$.

> [!question]- 5. Why is $\det$ of rows $(1,2,3),(4,5,6),(2,4,6)$ zero?
> Row 3 $=2\times$ row 1 (proportional rows $\implies \det=0$).

> [!question]- 6. Compute $\det$ of rows $(1,2,3),(2,5,7),(1,3,5)$ by row reduction.
> $R_2-2R_1=(0,1,1)$, $R_3-R_1=(0,1,2)$, then $R_3-R_2=(0,0,1)$. No swaps or scaling: $\det=1\cdot 1\cdot 1=1$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L04 - Series solutions of ODEs]]. Next: [[MATH501 L06 - Eigenvalues and eigenvectors]]
- Full step-by-step notes (PDF): [MATH501_Lecture_05_Matrices_Determinants.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_05/MATH501_Lecture_05_Matrices_Determinants.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_05/MATH501_Lecture_05_Matrices_Determinants.pdf`
- Original chapter notes (PDF): [Math501 Chapter 5.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_05/Math501%20Chapter%205.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_05/Math501 Chapter 5.pdf`
- Quiz: [[MATH501 L05 - Matrices and determinants - quiz]]

Slides not embedded: none.
