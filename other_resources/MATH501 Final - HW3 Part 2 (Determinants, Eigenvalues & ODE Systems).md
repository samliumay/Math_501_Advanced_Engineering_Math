---
course: MATH 501 Advanced Engineering Mathematics
type: worked-bank
scope: Ch.5-7 (HW3 P13-P20)
tags:
  - math-501
  - final-prep
  - worked-bank
  - hw3
---

# MATH 501 Final Worked Problem Bank — HW3 Part 2 (Determinants, Eigenvalues & ODE Systems)

> [!info] Scope & Verification
> This problem bank covers **HW3 Problems 13–20** across **Chapters 5, 6, and 7** (Determinants, Eigenvalues/Eigenvectors, and Linear Systems of ODEs). Every answer is cross-checked against both WeBWorK submissions and exact rational arithmetic.

---

## 1. Chapter 5: Determinants & Structural Tricks (HW3 Problems 18–20)

### Problem 18 — $4 \times 4$ Determinant via Zero-Rich Row Expansion

**Statement.** Evaluate the $4 \times 4$ determinant using determinant properties to your advantage:
$$
D = \begin{vmatrix}
3 & 11 & 3 & 3 \\
4 & 3 & 6 & -1 \\
0 & 0 & 1 & 0 \\
10 & 2 & 5 & -9
\end{vmatrix}.
$$

> [!tip] Exam Shortcut
> Always scan for the row or column with the **most zeros** before doing any arithmetic. Row 3 is $(0, 0, 1, 0)$, which collapses a $4 \times 4$ determinant to a single $3 \times 3$ minor in one step. Then use a $\pm 1$ entry as a pivot to create two more zeros before expanding to a $2 \times 2$.

> [!success]- Step-by-Step Solution
> **Step 1: Cofactor expansion along Row 3.**
> Only the $(3,3)$ entry is nonzero (value $1$, cofactor sign $(-1)^{3+3} = +1$). Delete Row 3 and Column 3:
> $$
> D = (-1)^{3+3}(1) \begin{vmatrix}
> 3 & 11 & 3 \\
> 4 & 3 & -1 \\
> 10 & 2 & -9
> \end{vmatrix}
> = \begin{vmatrix}
> 3 & 11 & 3 \\
> 4 & 3 & -1 \\
> 10 & 2 & -9
> \end{vmatrix}.
> $$
>
> **Step 2: Use the $-1$ pivot in Column 3 to clear the rest of Column 3.**
> Row replacements preserve the determinant:
> - $R_1 \leftarrow R_1 + 3R_2$: $(3, 11, 3) + 3(4, 3, -1) = (15, 20, 0)$,
> - $R_3 \leftarrow R_3 - 9R_2$: $(10, 2, -9) - 9(4, 3, -1) = (-26, -25, 0)$.
>
> Thus:
> $$
> D = \begin{vmatrix}
> 15 & 20 & 0 \\
> 4 & 3 & -1 \\
> -26 & -25 & 0
> \end{vmatrix}.
> $$
>
> **Step 3: Cofactor expansion along Column 3.**
> Entry $(2,3)$ is $-1$ with cofactor sign $(-1)^{2+3} = -1$, so the multiplier is $(-1)(-1) = +1$:
> $$
> D = (-1)^{2+3}(-1) \begin{vmatrix}
> 15 & 20 \\
> -26 & -25
> \end{vmatrix}
> = (15)(-25) - (20)(-26).
> $$
> Computing the $2 \times 2$ determinant:
> $$
> D = -375 + 520 = 145.
> $$
>
> **Quick Verification (direct expansion of the $3 \times 3$ along Row 1):**
> $$
> 3(-27 + 2) - 11(-36 + 10) + 3(8 - 30) = -75 + 286 - 66 = 145.
> $$
>
> **Final Answer:** $145$.

---

### Problem 19 — $52 \times 52$ Structured Determinant ($A = -I - 2J$)

**Statement.** Find the determinant of the $52 \times 52$ matrix whose diagonal entries are all $-3$ and whose off-diagonal entries are all $-2$:
$$
A = \begin{pmatrix}
-3 & -2 & -2 & \cdots & -2 \\
-2 & -3 & -2 & \cdots & -2 \\
-2 & -2 & -3 & \cdots & -2 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
-2 & -2 & -2 & \cdots & -3
\end{pmatrix} \in \mathbb{R}^{52 \times 52}.
$$

> [!tip] Exam Shortcut
> For any $n \times n$ matrix with $a$ on the diagonal and $b$ everywhere off the diagonal ($A = (a - b)I_n + bJ_n$, where $J_n = \mathbf{1}\mathbf{1}^T$ is the all-ones matrix), the determinant is:
> $$
> \det(A) = (a - b)^{n-1}\bigl(a + (n - 1)b\bigr).
> $$
> Here $a = -3$, $b = -2$, $n = 52$:
> $$
> \det(A) = (-3 - (-2))^{51}\bigl(-3 + 51(-2)\bigr) = (-1)^{51}(-105) = 105.
> $$

> [!success]- Step-by-Step Solution
> **Method 1: Row-Sum Trick + Row Reduction (Elementary Operations)**
>
> Let $n = 52$. Every row has one diagonal entry $-3$ and $51$ off-diagonal entries $-2$, so every column sum (and row sum) equals:
> $$
> -3 + 51(-2) = -3 - 102 = -105.
> $$
>
> **Step 1:** Add rows $2, 3, \dots, 52$ to Row 1 ($R_1 \leftarrow R_1 + R_2 + \dots + R_{52}$). Row replacements do not change $\det(A)$, and every entry of Row 1 becomes $-105$:
> $$
> \det(A) = \begin{vmatrix}
> -105 & -105 & -105 & \cdots & -105 \\
> -2 & -3 & -2 & \cdots & -2 \\
> -2 & -2 & -3 & \cdots & -2 \\
> \vdots & \vdots & \vdots & \ddots & \vdots \\
> -2 & -2 & -2 & \cdots & -3
> \end{vmatrix}.
> $$
>
> **Step 2:** Factor $-105$ out of Row 1:
> $$
> \det(A) = -105 \begin{vmatrix}
> 1 & 1 & 1 & \cdots & 1 \\
> -2 & -3 & -2 & \cdots & -2 \\
> -2 & -2 & -3 & \cdots & -2 \\
> \vdots & \vdots & \vdots & \ddots & \vdots \\
> -2 & -2 & -2 & \cdots & -3
> \end{vmatrix}.
> $$
>
> **Step 3:** For each $i = 2, 3, \dots, 52$, apply $R_i \leftarrow R_i + 2R_1$. Every off-diagonal entry becomes $-2 + 2 = 0$, and every diagonal entry becomes $-3 + 2 = -1$:
> $$
> \det(A) = -105 \begin{vmatrix}
> 1 & 1 & 1 & \cdots & 1 \\
> 0 & -1 & 0 & \cdots & 0 \\
> 0 & 0 & -1 & \cdots & 0 \\
> \vdots & \vdots & \vdots & \ddots & \vdots \\
> 0 & 0 & 0 & \cdots & -1
> \end{vmatrix}.
> $$
>
> **Step 4:** The matrix is now upper triangular with diagonal entries $(1, -1, -1, \dots, -1)$ (one $1$ and fifty-one $-1$'s):
> $$
> \det(A) = (-105) \cdot 1 \cdot (-1)^{51} = (-105)(-1) = 105.
> $$
>
> ---
>
> **Method 2: Matrix Determinant Lemma (Rank-1 Update)**
>
> Let $\mathbf{1} = (1, 1, \dots, 1)^T \in \mathbb{R}^{52}$ and $J = \mathbf{1}\mathbf{1}^T$. Then $A = -I_{52} - 2\mathbf{1}\mathbf{1}^T = -(I_{52} + 2\mathbf{1}\mathbf{1}^T)$.
>
> Using $\det(cB) = c^{52}\det(B)$ and the matrix determinant lemma $\det(I + uv^T) = 1 + v^T u$:
> $$
> \begin{aligned}
> \det(A) &= (-1)^{52} \det(I_{52} + 2\mathbf{1}\mathbf{1}^T) \\
> &= (+1)\bigl(1 + 2\mathbf{1}^T\mathbf{1}\bigr) = 1 + 2(52) = 105.
> \end{aligned}
> $$
>
> **Final Answer:** $\det(A) = 105$.

---

### Problem 20 — Elementary Row Operations & Determinant Rules

**Statement.** Given
$$
\det \begin{bmatrix}
a & b & c \\
d & e & f \\
g & h & i
\end{bmatrix} = -3,
$$
find the following three determinants:
1. $\det \begin{bmatrix} g & h & i \\ a & b & c \\ d & e & f \end{bmatrix}$
2. $\det \begin{bmatrix} a & b & c \\ 4d + a & 4e + b & 4f + c \\ g & h & i \end{bmatrix}$
3. $\det \begin{bmatrix} 4d + a & 4e + b & 4f + c \\ d & e & f \\ g & h & i \end{bmatrix}$

> [!tip] Exam Shortcut
> Keep the three elementary row rules sharp and watch **which row gets scaled**:
> - **Swap two rows** ($R_i \leftrightarrow R_j$): multiplies $\det$ by $-1$.
> - **Scale one row** ($R_i \leftarrow k R_i$): multiplies $\det$ by $k$.
> - **Row replacement** ($R_i \leftarrow R_i + k R_j$, $i \neq j$): leaves $\det$ **unchanged**.
>
> Trap alert: compare Part 2 ($R_2 \leftarrow 4R_2 + R_1$, scales the *target* row by $4$) against Part 3 ($R_1 \leftarrow R_1 + 4R_2$, only scales the *added* row by $4$).

> [!success]- Step-by-Step Solution
> Let $M$ be the original matrix with rows $R_1 = (a,b,c)$, $R_2 = (d,e,f)$, $R_3 = (g,h,i)$, so $\det(M) = -3$.
>
> **Part 1:** The rows are $(R_3, R_1, R_2)$, a 3-cycle of $(R_1, R_2, R_3)$, which decomposes into **two** row swaps:
> 1. Swap $R_1 \leftrightarrow R_3$ to get $(R_3, R_2, R_1)$ (factor $-1$).
> 2. Swap $R_2 \leftrightarrow R_3$ to get $(R_3, R_1, R_2)$ (factor $-1$).
>
> Therefore:
> $$
> \det \begin{bmatrix} g & h & i \\ a & b & c \\ d & e & f \end{bmatrix} = (-1)^2 \det(M) = (+1)(-3) = -3.
> $$
>
> **Part 2:** Obtain the matrix from $M$ in two steps:
> 1. Scale Row 2 by $4$: $R_2 \leftarrow 4R_2$ (multiplies $\det$ by $4$).
> 2. Add Row 1 to Row 2: $R_2 \leftarrow R_2 + R_1$ (leaves $\det$ unchanged).
>
> Alternatively, by multilinearity in Row 2:
> $$
> \det \begin{bmatrix} R_1 \\ 4R_2 + R_1 \\ R_3 \end{bmatrix}
> = 4\det \begin{bmatrix} R_1 \\ R_2 \\ R_3 \end{bmatrix}
> + \det \begin{bmatrix} R_1 \\ R_1 \\ R_3 \end{bmatrix}
> = 4(-3) + 0 = -12.
> $$
>
> **Part 3:** This matrix is obtained from $M$ by a single row replacement $R_1 \leftarrow R_1 + 4R_2$ (Row 1 itself keeps coefficient $1$, and a multiple of another row is added to it). Hence the determinant is unchanged:
> $$
> \det \begin{bmatrix} 4d + a & 4e + b & 4f + c \\ d & e & f \\ g & h & i \end{bmatrix} = \det(M) = -3.
> $$
>
> **Final Answers:** $-3$, $-12$, $-3$.

---

## 2. Chapter 6: Eigenvalues, Eigenvectors & Multiplicity (HW3 Problems 14–17)

### Problem 14 — Reading Eigenvalues Directly from Known Eigenvectors

**Statement.** Find the eigenvalues of
$$
A = \begin{bmatrix}
-1 & 3 & -2 \\
4 & -2 & 4 \\
3 & -3 & 4
\end{bmatrix},
$$
given its eigenvectors
$$
v_1 = \begin{bmatrix} 1 \\ -1 \\ -1 \end{bmatrix}, \qquad
v_2 = \begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}, \qquad
v_3 = \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}.
$$
Find the corresponding eigenvalues $\lambda_1, \lambda_2, \lambda_3$. *(Note: the WeBWorK prompt contains a harmless print typo labeling the third blank $\lambda_2$ instead of $\lambda_3$.)*

> [!tip] Exam Shortcut
> **Never** expand a $3 \times 3$ characteristic polynomial $\det(A - \lambda I) = 0$ when eigenvectors are already handed to you! Simply multiply $Av_i$ and read off the scalar ratio $\lambda_i$ from $Av_i = \lambda_i v_i$. Finish with a 5-second trace check: $\sum \lambda_i = \operatorname{tr}(A)$.

> [!success]- Step-by-Step Solution
> Use the definition $Av_i = \lambda_i v_i$ for each eigenvector.
>
> **1. Eigenvalue $\lambda_1$ (for $v_1$):**
> $$
> \begin{aligned}
> Av_1 &= \begin{bmatrix}
> -1 & 3 & -2 \\
> 4 & -2 & 4 \\
> 3 & -3 & 4
> \end{bmatrix} \begin{bmatrix} 1 \\ -1 \\ -1 \end{bmatrix}
> = \begin{bmatrix}
> -1 - 3 + 2 \\
> 4 + 2 - 4 \\
> 3 + 3 - 4
> \end{bmatrix} \\
> &= \begin{bmatrix} -2 \\ 2 \\ 2 \end{bmatrix}
> = -2 \begin{bmatrix} 1 \\ -1 \\ -1 \end{bmatrix}.
> \end{aligned}
> $$
> Thus $\lambda_1 = -2$.
>
> **2. Eigenvalue $\lambda_2$ (for $v_2$):**
> $$
> \begin{aligned}
> Av_2 &= \begin{bmatrix}
> -1 & 3 & -2 \\
> 4 & -2 & 4 \\
> 3 & -3 & 4
> \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}
> = \begin{bmatrix}
> -1 + 0 + 2 \\
> 4 + 0 - 4 \\
> 3 + 0 - 4
> \end{bmatrix} \\
> &= \begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}
> = 1 \begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}.
> \end{aligned}
> $$
> Thus $\lambda_2 = 1$.
>
> **3. Eigenvalue $\lambda_3$ (for $v_3$):**
> $$
> \begin{aligned}
> Av_3 &= \begin{bmatrix}
> -1 & 3 & -2 \\
> 4 & -2 & 4 \\
> 3 & -3 & 4
> \end{bmatrix} \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}
> = \begin{bmatrix}
> -1 + 3 + 0 \\
> 4 - 2 + 0 \\
> 3 - 3 + 0
> \end{bmatrix} \\
> &= \begin{bmatrix} 2 \\ 2 \\ 0 \end{bmatrix}
> = 2 \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}.
> \end{aligned}
> $$
> Thus $\lambda_3 = 2$.
>
> **Sanity Checks (Trace & Determinant):**
> - $\operatorname{tr}(A) = -1 + (-2) + 4 = 1$, and $\lambda_1 + \lambda_2 + \lambda_3 = -2 + 1 + 2 = 1$.
> - $\det(A) = -4$, and $\lambda_1 \lambda_2 \lambda_3 = (-2)(1)(2) = -4$.
>
> **Final Answers:** $\lambda_1 = -2$, $\lambda_2 = 1$, $\lambda_3 = 2$.

---

### Problem 15 — Repeated Real Eigenvalue Condition ($\Delta = 0$)

**Statement.** For which value of $k$ does the matrix
$$
A = \begin{bmatrix}
-7 & k \\
-9 & 6
\end{bmatrix}
$$
have one real eigenvalue of multiplicity $2$?

> [!tip] Exam Shortcut
> For any $2 \times 2$ matrix $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, the characteristic polynomial is $\lambda^2 - \operatorname{tr}(A)\lambda + \det(A) = 0$, whose discriminant simplifies directly to:
> $$
> \Delta = (\operatorname{tr} A)^2 - 4\det(A) = (a - d)^2 + 4bc.
> $$
> Setting $\Delta = 0$ immediately gives $(-7 - 6)^2 + 4(k)(-9) = 169 - 36k = 0 \implies k = \frac{169}{36}$.

> [!success]- Step-by-Step Solution
> **Step 1: Compute the characteristic polynomial.**
> $$
> \operatorname{tr}(A) = -7 + 6 = -1, \qquad \det(A) = (-7)(6) - (-9)k = -42 + 9k.
> $$
> Hence:
> $$
> \begin{aligned}
> p(\lambda) &= \det(A - \lambda I) = \lambda^2 - \operatorname{tr}(A)\lambda + \det(A) \\
> &= \lambda^2 + \lambda + (9k - 42) = 0.
> \end{aligned}
> $$
>
> **Step 2: Impose a repeated real root ($\Delta = 0$).**
> A quadratic equation $p(\lambda) = 0$ has one real root of multiplicity $2$ if and only if its discriminant vanishes:
> $$
> \Delta = 1^2 - 4(1)(9k - 42) = 1 - 36k + 168 = 169 - 36k = 0.
> $$
> Solving for $k$:
> $$
> 36k = 169 \implies k = \frac{169}{36}.
> $$
>
> **Verification:** At $k = \frac{169}{36}$, $\det(A) = -42 + 9\left(\frac{169}{36}\right) = -42 + \frac{169}{4} = \frac{1}{4}$, so
> $$
> p(\lambda) = \lambda^2 + \lambda + \frac{1}{4} = \left(\lambda + \frac{1}{2}\right)^2 = 0,
> $$
> confirming the single repeated real eigenvalue $\lambda = -\frac{1}{2}$ of algebraic multiplicity $2$.
>
> **Final Answer:** $k = \dfrac{169}{36}$.

---

### Problem 16 — Eigenvalues of an Upper-Triangular Matrix

**Statement.** Find the three distinct real eigenvalues of the matrix
$$
B = \begin{bmatrix}
-2 & -8 & 8 \\
0 & 5 & 9 \\
0 & 0 & 6
\end{bmatrix}.
$$

> [!tip] Exam Shortcut
> The eigenvalues of any **upper-triangular, lower-triangular, or diagonal** matrix are simply its **main diagonal entries**. Read them straight off without doing any algebra!

> [!success]- Step-by-Step Solution
> Since $B$ is upper triangular, $B - \lambda I$ is also upper triangular:
> $$
> B - \lambda I = \begin{bmatrix}
> -2 - \lambda & -8 & 8 \\
> 0 & 5 - \lambda & 9 \\
> 0 & 0 & 6 - \lambda
> \end{bmatrix}.
> $$
> The determinant of a triangular matrix is the product of its diagonal entries:
> $$
> \det(B - \lambda I) = (-2 - \lambda)(5 - \lambda)(6 - \lambda) = 0.
> $$
> Setting each factor to zero gives $\lambda = -2$, $\lambda = 5$, and $\lambda = 6$.
>
> **Final Answer:** $-2, 5, 6$.

---

### Problem 17 — Two Distinct Real Eigenvalues Condition ($\Delta > 0$)

**Statement.** The matrix
$$
A = \begin{bmatrix}
1 & k \\
7 & -5
\end{bmatrix}
$$
has two distinct real eigenvalues if and only if $k > \underline{\phantom{00}}$.

> [!tip] Exam Shortcut
> Using the $2 \times 2$ discriminant shortcut $\Delta = (a - d)^2 + 4bc > 0$:
> $$
> (1 - (-5))^2 + 4(k)(7) = 36 + 28k > 0 \implies k > -\frac{36}{28} = -\frac{9}{7}.
> $$
> Remember the three regimes for a $2 \times 2$ real matrix: $\Delta > 0$ (two distinct real eigenvalues), $\Delta = 0$ (one repeated real eigenvalue), $\Delta < 0$ (complex conjugate pair).

> [!success]- Step-by-Step Solution
> **Step 1: Write the characteristic polynomial.**
> $$
> \operatorname{tr}(A) = 1 + (-5) = -4, \qquad \det(A) = (1)(-5) - 7k = -5 - 7k.
> $$
> Thus:
> $$
> \begin{aligned}
> p(\lambda) &= \lambda^2 - \operatorname{tr}(A)\lambda + \det(A) \\
> &= \lambda^2 + 4\lambda + (-5 - 7k) = 0.
> \end{aligned}
> $$
>
> **Step 2: Impose two distinct real roots ($\Delta > 0$).**
> $$
> \Delta = 4^2 - 4(1)(-5 - 7k) = 16 + 20 + 28k = 36 + 28k > 0.
> $$
>
> **Step 3: Solve the inequality for $k$.**
> $$
> 28k > -36 \implies k > -\frac{36}{28} = -\frac{9}{7}.
> $$
>
> **Final Answer:** $k > -\dfrac{9}{7}$.

---

## 3. Chapter 7: Linear Systems of ODEs (HW3 Problem 13)

### Problem 13 — $2 \times 2$ Triangular Linear ODE System (IVP)

**Statement.** Let $x(t) = \begin{bmatrix} x_1(t) \\ x_2(t) \end{bmatrix}$ be the solution to the linear system
$$
\begin{aligned}
x_1'(t) &= -4x_1(t) - x_2(t), \\
x_2'(t) &= -5x_2(t),
\end{aligned}
\qquad x(0) = \begin{bmatrix} 1 \\ -3 \end{bmatrix}.
$$
Find $x(t)$, writing the exponential terms with eigenvalues in ascending order.

> [!tip] Exam Shortcut
> Whenever a $2 \times 2$ system is **triangular**, you have a built-in double check:
> 1. **Eigenvalue method:** eigenvalues sit directly on the diagonal ($-5$ and $-4$), and $(A - \lambda I)v = 0$ solves in one line.
> 2. **Decoupling check:** solve the standalone equation $x_2' = -5x_2$ immediately ($x_2(t) = -3e^{-5t}$), then plug it into $x_1' + 4x_1 = -x_2(t)$ and solve the 1st-order linear ODE! Both methods must agree term-by-term.

> [!success]- Step-by-Step Solution
> **Method 1: Eigenvalues and Eigenvectors**
>
> **Step 1: Write in matrix form and read eigenvalues.**
> $$
> x'(t) = Ax(t), \qquad A = \begin{bmatrix} -4 & -1 \\ 0 & -5 \end{bmatrix}.
> $$
> Since $A$ is upper triangular, its eigenvalues are its diagonal entries. In ascending order:
> $$
> \lambda_1 = -5, \qquad \lambda_2 = -4.
> $$
>
> **Step 2: Find eigenvectors for each eigenvalue.**
>
> *For $\lambda_1 = -5$:*
> $$
> \begin{aligned}
> (A + 5I)v_1 &= \begin{bmatrix} 1 & -1 \\ 0 & 0 \end{bmatrix} \begin{bmatrix} u_1 \\ u_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \\
> &\implies u_1 = u_2 \implies v_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}.
> \end{aligned}
> $$
>
> *For $\lambda_2 = -4$:*
> $$
> \begin{aligned}
> (A + 4I)v_2 &= \begin{bmatrix} 0 & -1 \\ 0 & -1 \end{bmatrix} \begin{bmatrix} u_1 \\ u_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \\
> &\implies u_2 = 0 \implies v_2 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}.
> \end{aligned}
> $$
>
> **Step 3: Form the general solution and apply $x(0)$.**
> $$
> x(t) = c_1 e^{-5t} \begin{bmatrix} 1 \\ 1 \end{bmatrix} + c_2 e^{-4t} \begin{bmatrix} 1 \\ 0 \end{bmatrix}.
> $$
> Evaluating at $t = 0$:
> $$
> \begin{bmatrix} c_1 + c_2 \\ c_1 \end{bmatrix} = \begin{bmatrix} 1 \\ -3 \end{bmatrix}
> \implies c_1 = -3, \qquad c_2 = 1 - (-3) = 4.
> $$
> Therefore, writing eigenvalues in ascending order ($-5 < -4$):
> $$
> \begin{aligned}
> x_1(t) &= -3e^{-5t} + 4e^{-4t}, \\
> x_2(t) &= -3e^{-5t} + 0e^{-4t} = -3e^{-5t}.
> \end{aligned}
> $$
>
> ---
>
> **Method 2: Decoupling & Integrating Factor (Cross-Check)**
>
> **Step 1:** The second equation is completely decoupled:
> $$
> x_2'(t) = -5x_2(t), \quad x_2(0) = -3 \implies x_2(t) = -3e^{-5t}.
> $$
>
> **Step 2:** Substitute $x_2(t)$ into the first equation:
> $$
> x_1'(t) + 4x_1(t) = -x_2(t) = 3e^{-5t}.
> $$
> Multiply by the integrating factor $\mu(t) = e^{4t}$:
> $$
> \frac{d}{dt}\bigl(e^{4t} x_1(t)\bigr) = 3e^{-t} \implies e^{4t} x_1(t) = -3e^{-t} + C.
> $$
> Divide by $e^{4t}$:
> $$
> x_1(t) = -3e^{-5t} + C e^{-4t}.
> $$
> Apply $x_1(0) = 1$: $-3 + C = 1 \implies C = 4$, so $x_1(t) = -3e^{-5t} + 4e^{-4t}$.
>
> **Direct ODE & IC Verification:**
> - $x_1'(t) = 15e^{-5t} - 16e^{-4t}$ and $-4x_1(t) - x_2(t) = 12e^{-5t} - 16e^{-4t} + 3e^{-5t} = 15e^{-5t} - 16e^{-4t}$.
> - $x_2'(t) = 15e^{-5t} = -5(-3e^{-5t}) = -5x_2(t)$.
> - $x_1(0) = -3 + 4 = 1$, $x_2(0) = -3$.
>
> **Final Answer:**
> $$
> x_1(t) = -3e^{-5t} + 4e^{-4t}, \qquad x_2(t) = -3e^{-5t} \quad (= -3e^{-5t} + 0e^{-4t}).
> $$

---

## 4. Quick Answer Key & Pattern Summary (HW3 P13–P20)

| Problem | Chapter | Core Technique | Verified Answer |
| :--- | :--- | :--- | :--- |
| **P18** | Ch. 5 | Cofactor along zero-rich Row 3 + Column 3 pivot reduction | $145$ |
| **P19** | Ch. 5 | Row-sum reduction / rank-1 lemma ($\det(-I - 2J)$) | $105$ |
| **P20** | Ch. 5 | Two row swaps, row scaling + replacement, single row replacement | $-3,\ -12,\ -3$ |
| **P14** | Ch. 6 | Direct $Av_i = \lambda_i v_i$ + trace/determinant sanity check | $\lambda_1 = -2,\ \lambda_2 = 1,\ \lambda_3 = 2$ |
| **P15** | Ch. 6 | Characteristic quadratic discriminant $\Delta = (a - d)^2 + 4bc = 0$ | $k = \dfrac{169}{36}$ |
| **P16** | Ch. 6 | Upper-triangular matrix $\implies$ eigenvalues on main diagonal | $-2,\ 5,\ 6$ |
| **P17** | Ch. 6 | Characteristic quadratic discriminant $\Delta = (a - d)^2 + 4bc > 0$ | $k > -\dfrac{9}{7}$ |
| **P13** | Ch. 7 | Triangular ODE system via eigenpairs + decoupling cross-check | $x_1 = -3e^{-5t} + 4e^{-4t},\ x_2 = -3e^{-5t}$ |
