---
course: MATH 501 Advanced Engineering Mathematics
lecture: 4
title: Series solutions of ODEs
tags: [math501, lecture]
slides: lectures/lecture_04/Math501 Chapter 4.pdf
full_notes: lecture_notes/lecture_04/MATH501_Lecture_04_Series_Solutions.pdf
---
# MATH 501 · Lecture 4 · Series solutions of ODEs

> [!summary] In short
> - Variable-coefficient linear ODEs rarely have elementary closed forms, so we expand $y$ as a series.
> - **Ordinary point:** plug $y=\sum a_nx^n$ in, shift every sum to $x^n$, and set coefficients to zero to get a recurrence relation.
> - **Singular point** ($P(x_0)=0$): **regular** if $(x-x_0)Q/P$ and $(x-x_0)^2R/P$ are analytic at $x_0$; otherwise **irregular**.
> - **Regular singular point:** Frobenius series $y=\sum a_nx^{n+r}$; lowest power yields the **indicial equation** $r(r-1)+c_0r+d_0=0$.
> - The root difference $r_1-r_2$ decides the second solution (plain Frobenius series vs. $\ln x$ term).

The slide numbers below are the pages of the Chapter 4 PDF (page 1 is printed page 65).

## 1. Power series, analytic functions, Maclaurin series (slide 1)

### Slide 1 · Power series, analyticity, and first Maclaurin series
![[math501_lecture_04_math501_chapter_4_p001.jpg]]
- **Radius of convergence (beyond slides):** ratio test gives $R=\lim_{n\to\infty}\lvert a_n/a_{n+1}\rvert$ when it exists (converges for $\lvert x-x_0\rvert<R$, diverges for $>R$; test endpoints separately). Inside $(-R,R)$, differentiate term by term.

> [!warning] Watch out
> Analytic is much stronger than continuous: $\lvert x\rvert$ is continuous at $0$ yet has no power series about $0$.

> [!question]- Check (slide 1): (a) Find the first four terms of $e^{2x}$ about $x_0=1$ via $a_n=f^{(n)}(1)/n!$. (b) Find $R$ for $\sum_{n\ge 1}\dfrac{n}{3^n}x^n$ and test $x=3$.
> (a) $f^{(n)}(1)=2^ne^2\implies e^{2x}=e^2+2e^2(x-1)+2e^2(x-1)^2+\dfrac{4e^2}{3}(x-1)^3+\cdots$
> (b) $L=\lim\dfrac{n+1}{n}\dfrac{\lvert x\rvert}{3}=\dfrac{\lvert x\rvert}{3}\implies R=3$. At $x=3$, the $n$-th term is $n\not\to 0$: diverges.

## 2. Ordinary points and the power series method (slides 2–3)

### Slide 2 · Remaining Maclaurin series and ordinary points
![[math501_lecture_04_math501_chapter_4_p002.jpg]]
- **Guaranteed convergence radius (beyond slides):** about an ordinary point $x_0$, the series solution converges at least for $\lvert x-x_0\rvert<\rho$, where $\rho$ is the distance in $\mathbb C$ from $x_0$ to the nearest singularity of $p,q,f$ (distance from real $x_0$ to $a+bi$ is $\sqrt{(x_0-a)^2+b^2}$; that is why $f(x)=\frac{1}{1-x}$ restricts the slide's example to $-1<x<1$).

| Function | Maclaurin series ($x_0=0$) | Valid for |
|---|---|---|
| $\dfrac{1}{1-x}$ | $\sum_{n\ge 0}x^n$ | $\lvert x\rvert<1$ |
| $e^x$ | $\sum_{n\ge 0}\dfrac{x^n}{n!}$ | all $x$ |
| $\sin x$, $\cos x$ | $\sum_{n\ge 0}\dfrac{(-1)^nx^{2n+1}}{(2n+1)!}$, $\ \sum_{n\ge 0}\dfrac{(-1)^nx^{2n}}{(2n)!}$ | all $x$ |
| $\arctan x$ | $\sum_{n\ge 0}\dfrac{(-1)^nx^{2n+1}}{2n+1}$ | $\lvert x\rvert\le 1$ |
| $\ln(1+x)$ | $\sum_{n\ge 1}\dfrac{(-1)^{n-1}x^n}{n}$ | $-1<x\le 1$ |

> [!warning] Watch out
> When shifting an index, update **both** the exponent and the starting index: $\sum_{n\ge 1}na_nx^{n-1}=\sum_{n\ge 0}(n+1)a_{n+1}x^n$.

> [!question]- Check (slide 2): Is $x_0=0$ ordinary for $(x^2+4)y''+xy'+y=0$? Give the guaranteed convergence radius about $x_0=0$ and $x_0=1$.
> $p=\dfrac{x}{x^2+4}$, $q=\dfrac{1}{x^2+4}$ are analytic at $0$ (ordinary); complex singularities sit at $x=\pm 2i$.
> About $0$: $\rho=\lvert 0\pm 2i\rvert=2$ ($\lvert x\rvert<2$). About $1$: $\rho=\sqrt{1^2+2^2}=\sqrt{5}$ ($\lvert x-1\rvert<\sqrt{5}$).

### Slide 3 · First-order recurrence and index-shifting mechanics
![[math501_lecture_04_math501_chapter_4_p003.jpg]]
- Standard 6-step drill: expand $y,y',y''$ and RHS $\to$ substitute $\to$ shift all sums to $x^n$ $\to$ peel off early terms so all sums share the same lower index $\to$ set every coefficient to $0$ $\to$ compute terms.
- At the bottom of slide 3, $-xy''=-\sum_{n\ge 2}n(n-1)a_nx^{n-1}$ shifts via $k=n-1$ to $-\sum_{k\ge 1}(k+1)ka_{k+1}x^k$ (starts at $1$, not $0$, because the lowest power is $x^1$).

> [!question]- Check (slide 3): Solve $y'-2xy=0$ about $0$ up to $a_6$ and recognise the function.
> $\sum_{n\ge 0}(n+1)a_{n+1}x^n-\sum_{n\ge 1}2a_{n-1}x^n=0\implies a_1=0$, $a_{n+1}=\dfrac{2a_{n-1}}{n+1}$ ($n\ge 1$).
> $a_2=a_0$, $a_3=0$, $a_4=\tfrac{a_0}{2}$, $a_5=0$, $a_6=\tfrac{a_0}{6}\implies y=a_0\left(1+x^2+\tfrac{x^4}{2}+\tfrac{x^6}{6}+\cdots\right)=a_0e^{x^2}$.

## 3. Second order examples and an IVP (slides 4–6)

### Slide 4 · Second-order non-homogeneous series solution
![[math501_lecture_04_math501_chapter_4_p004.jpg]]
- For a second-order ODE, both $a_0$ and $a_1$ stay free; expand the non-homogeneous RHS (e.g. $e^x=\sum x^n/n!$) before matching $x^n$ coefficients.

> [!question]- Check (slide 4): Find the series solution of $y''+y=e^x$ about $0$ up to $x^5$, and identify the $a_0$ and $a_1$ series.
> $a_{n+2}=\dfrac{\frac{1}{n!}-a_n}{(n+2)(n+1)}$ ($n\ge 0$): $a_2=\tfrac{1-a_0}{2}$, $a_3=\tfrac{1-a_1}{6}$, $a_4=\tfrac{a_0}{24}$, $a_5=\tfrac{a_1}{120}$.
> $y=a_0\left(1-\tfrac{x^2}{2}+\tfrac{x^4}{24}-\cdots\right)+a_1\left(x-\tfrac{x^3}{6}+\tfrac{x^5}{120}-\cdots\right)+\left(\tfrac{x^2}{2}+\tfrac{x^3}{6}+\cdots\right)=a_0\cos x+a_1\sin x+y_p$.

### Slide 5 · Two linearly independent solutions ($y''-xy=0$)
![[math501_lecture_04_math501_chapter_4_p005.jpg]]
- To extract a basis $\{y_1,y_2\}$ from the general series, set $(a_0,a_1)=(1,0)$ for $y_1$ and $(0,1)$ for $y_2$.
- Recurrence step size = power shift between terms (for $y''-xy=0$, $x^{-2}$ vs. $x^{+1}$ gives a jump of 3).

> [!question]- Check (slide 5): Find the first three nonzero terms of two independent solutions of $y''+x^2y=0$ about $0$.
> $2a_2+6a_3x+\sum_{n\ge 2}[(n+2)(n+1)a_{n+2}+a_{n-2}]x^n=0\implies a_2=a_3=0$, $a_{n+2}=-\dfrac{a_{n-2}}{(n+2)(n+1)}$ (jumps by 4).
> $y_1=1-\dfrac{x^4}{12}+\dfrac{x^8}{672}-\cdots$, $y_2=x-\dfrac{x^5}{20}+\dfrac{x^9}{1440}-\cdots$

### Slide 6 · Second-order IVP via power series
![[math501_lecture_04_math501_chapter_4_p006.jpg]]
- For an IVP at $x_0=0$, read the free coefficients straight from the data: $a_0=y(0)$ and $a_1=y'(0)$.
- Tip: sums with factors $n(n-1)$ or $n$ can be lowered to start at $n=0$ since the added terms are zero, simplifying alignment.

> [!question]- Check (slide 6): Solve $(1+x^2)y''+2xy'-2y=0$, $y(0)=2$, $y'(0)=3$ about $0$ (first five nonzero terms) and recognise $y$.
> $(n+2)(n+1)a_{n+2}+(n+2)(n-1)a_n=0\implies a_{n+2}=-\dfrac{n-1}{n+1}a_n$.
> $a_0=2$, $a_1=3\implies a_3=a_5=\dots=0$, $a_2=2$, $a_4=-\tfrac23$, $a_6=\tfrac25$: $y=2+3x+2x^2-\tfrac23x^4+\tfrac25x^6-\cdots=2+3x+2x\arctan x$ ($\lvert x\rvert<1$).

## 4. Singular points, Frobenius' theorem, indicial equation (slides 7–9)

### Slide 7 · Regular vs. irregular singular points and Frobenius' theorem
![[math501_lecture_04_math501_chapter_4_p007.jpg]]
- Top of slide 7 holds the §4.2 exercise.
- Quick cancel rule for rational coefficients: after simplifying, $(x-x_0)$ may appear to at most power **1** in the denominator of $Q/P$ and power **2** in the denominator of $R/P$ for $x_0$ to be **regular**.
- **Why $x^{n+r}$ is needed:** for $2x^2y''+3xy'-y=0$ (regular singular at $0$), the solutions are $x^{1/2}$ (not differentiable at $0$) and $x^{-1}$ (undefined at $0$); neither can be represented by an ordinary series $\sum a_nx^n$.

> [!warning] Watch out
> Frobenius' theorem guarantees **at least one** Frobenius series $y=\sum_{n\ge 0}a_n(x-x_0)^{n+r}$ ($a_0\neq 0$), not necessarily two. Non-integer $r$ and $\ln x$ require $x>x_0$.

> [!question]- Check (slide 7): Classify the singular points of $(x^2-9)^2y''+(x+3)y'+2y=0$.
> $P=(x-3)^2(x+3)^2=0\implies x=\pm 3$.
> At $3$: $(x-3)Q/P=\dfrac{1}{(x-3)(x+3)}$ is unbounded $\implies$ **irregular**.
> At $-3$: $(x+3)Q/P=\dfrac{1}{(x-3)^2}$ and $(x+3)^2R/P=\dfrac{2}{(x-3)^2}$ are analytic $\implies$ **regular**.

### Slide 8 · Indicial equation and Frobenius cases (1)–(2)
![[math501_lecture_04_math501_chapter_4_p008.jpg]]
- **Where the indicial equation comes from (beyond slides):** writing $y''+\frac{p(x)}{x}y'+\frac{q(x)}{x^2}y=0$ with $p=c_0+\dots$, $q=d_0+\dots$ and plugging $y=a_0x^r+\dots$ makes the coefficient of the lowest power $x^{r-2}$ equal $[r(r-1)+c_0r+d_0]a_0=0$; since $a_0\neq 0$, $r(r-1)+c_0r+d_0=0$.

> [!warning] Slide wording (slides 8 and 11)
> Case (2.) on slide 8 says "if $r_1-r_2$ is not a positive integer" — read it as **not an integer** (neither $0$ nor a positive integer). When $r_1-r_2=0$, both series start at $x^{r_1}$ and collapse to the same solution (that is Case (3.) on slide 9).

> [!question]- Check (slide 8): Find the indicial equation, roots, and Frobenius case at $0$ for $x^2y''+(\sin x)y'-(\cos x)y=0$.
> $c_0=\lim_{x\to 0}\dfrac{\sin x}{x}=1$, $d_0=\lim_{x\to 0}(-\cos x)=-1\implies r(r-1)+r-1=r^2-1=0\implies r_1=1,\ r_2=-1$.
> $r_1-r_2=2\in\mathbb Z^+\implies$ **Case (4.)**: $y_2=k\,y_1\ln x+\sum_{n\ge 0}a_n^*x^{n-1}$ ($k$ may be $0$).

### Slide 9 · Frobenius cases (3)–(4): repeated root and integer difference
![[math501_lecture_04_math501_chapter_4_p009.jpg]]
| $r_1-r_2$ ($r_1\ge r_2$) | Second linearly independent solution $y_2$ |
|---|---|
| not an integer | $\sum_{n\ge 0}a_n^*x^{n+r_2}$ |
| $0$ (repeated root) | $y_1\ln x+\sum_{n\ge 1}a_n^*x^{n+r_1}$ |
| positive integer $N$ | $k\,y_1\ln x+\sum_{n\ge 0}a_n^*x^{n+r_2}$ ($k$ may be $0$) |
- In Case (4.) ($r_1-r_2=N\in\mathbb Z^+$), plugging $r=r_2$ into the recurrence hits a zero denominator at $n=N$: if the RHS is $0$, $a_N^*$ is free and $k=0$ (no $\ln x$ needed); if the RHS is nonzero, it forces a contradiction and **$k\neq 0$** is required.

> [!question]- Check (slide 9): For $xy''+y=0$ ($r_1=1,r_2=0$), try $y=\sum_{n\ge 0}b_nx^n$ ($b_0\neq 0$) for $r_2=0$. What happens, and what are the first four terms of $y_1$?
> $r=0$ gives $n(n-1)b_n+b_{n-1}=0$ ($n\ge 1$); at $n=1$: $0\cdot b_1+b_0=0\implies b_0=0$ (contradiction $\implies k\neq 0$ needed).
> $r=1$ gives $a_n=-\dfrac{a_{n-1}}{n(n+1)}\implies y_1=x-\dfrac{x^2}{2}+\dfrac{x^3}{12}-\dfrac{x^4}{144}+\cdots$

## 5. Frobenius example: roots not differing by an integer (slides 10–11)

### Slide 10 · Non-integer difference: setup and indicial equation
![[math501_lecture_04_math501_chapter_4_p010.jpg]]
- Keep $r$ symbolic while deriving the recurrence once—then plug in $r=r_1$ and $r=r_2$ to generate both series without repeating the index shifts.

> [!question]- Check (slide 10): For $2xy''+(1+x)y'+y=0$ about $0$, find the indicial equation, roots, and general-$r$ recurrence.
> Regular singular ($c_0=\tfrac12,d_0=0$): $r(2r-1)=0\implies r_1=\tfrac12,\ r_2=0$ ($r_1-r_2=\tfrac12\notin\mathbb Z$).
> $(n+r)(2n+2r-1)a_n+(n+r)a_{n-1}=0\implies a_n=-\dfrac{a_{n-1}}{2n+2r-1}$ ($n\ge 1$).

### Slide 11 · Computing $y_1$ and $y_2$ from the recurrence
![[math501_lecture_04_math501_chapter_4_p011.jpg]]
- If a numerator factor vanishes at some $n_0$ (like $2n-2=0$ at $n=1$ for $r=-\tfrac12$ on slide 11), all subsequent coefficients vanish and the series terminates in a closed-form solution.

> [!warning] Slide wording
> Slide 11 repeats "$r_1-r_2$ is not a positive integer" for $r_1-r_2=\tfrac32$; as noted on slide 8, the condition for Case (2.) is that $r_1-r_2$ is **not an integer**.

> [!question]- Check (slide 11): Continuing $2xy''+(1+x)y'+y=0$, find $y_1$ ($r=\tfrac12$, recognise it) and five terms of $y_2$ ($r=0$).
> $r=\tfrac12$: $a_n=-\dfrac{a_{n-1}}{2n}\implies y_1=x^{1/2}\left(1-\tfrac x2+\tfrac{x^2}{8}-\tfrac{x^3}{48}+\cdots\right)=\sqrt x\,e^{-x/2}$.
> $r=0$: $a_n^*=-\dfrac{a_{n-1}^*}{2n-1}\implies y_2=1-x+\dfrac{x^2}{3}-\dfrac{x^3}{15}+\dfrac{x^4}{105}-\cdots$ (never terminates).

## 6. Frobenius example: repeated root (slides 12–15)

### Slide 12 · Finishing $y_2=1/\sqrt x$ and repeated-root setup
![[math501_lecture_04_math501_chapter_4_p012.jpg]]
- Top of slide 12 finishes the previous example ($y_2=x^{-1/2}$). The new example $x^2y''+5xy'+(x+4)y=0$ has $c_0=5,d_0=4\implies (r+2)^2=0$ (repeated root $r=-2$).

> [!warning] Slide error
> At the start of the repeated-root example, slide 12 prints "$y'=y=\sum\dots$". It should read $y'=\sum_{n\ge 0}(n+r)a_nx^{n+r-1}$.

> [!question]- Check (slide 12): Verify directly that $y_2=x^{-1/2}$ solves $x^2y''+\left(2x^2+\tfrac x2\right)y'+\left(x-\tfrac12\right)y=0$ ($x>0$).
> $y_2'=-\tfrac12x^{-3/2}$, $y_2''=\tfrac34x^{-5/2}\implies \tfrac34x^{-1/2}+(-x^{1/2}-\tfrac14x^{-1/2})+(x^{1/2}-\tfrac12x^{-1/2})=0$ identically.

### Slide 13 · First solution $y_1$ and logarithmic ansatz for $y_2$
![[math501_lecture_04_math501_chapter_4_p013.jpg]]
- For a repeated root $r_1$, the second series starts at **$n=1$** ($\sum_{n\ge 1}a_n^*x^{n+r_1}$) because an $n=0$ term $a_0^*x^{r_1}$ would merely add a redundant multiple of $y_1$.

> [!question]- Check (slide 13): For $xy''+y'-y=0$ about $0$, find the indicial root and the general coefficient of $y_1$.
> Regular singular ($c_0=1,d_0=0$): $r^2=0$ (double root $r=0$).
> $(n+r)^2a_n=a_{n-1}\implies a_n=\dfrac{a_{n-1}}{n^2}\implies a_n=\dfrac{1}{(n!)^2}$, so $y_1=\sum_{n\ge 0}\dfrac{x^n}{(n!)^2}=1+x+\dfrac{x^2}{4}+\dfrac{x^3}{36}+\cdots$

### Slide 14 · Canceling $\ln x$ and deriving the $a_n^*$ recurrence
![[math501_lecture_04_math501_chapter_4_p014.jpg]]
- Differentiating $y_1\ln x$ twice produces $y_1''\ln x+\dfrac{2y_1'}{x}-\dfrac{y_1}{x^2}$. In the ODE, every $\ln x$ term factors as $\ln x\cdot L[y_1]=0$ because $y_1$ already solves the ODE—a built-in sanity check on your algebra.

> [!question]- Check (slide 14): For $xy''+y'-y=0$ with $y_1=\sum\dfrac{x^n}{(n!)^2}$, substitute $y_2=y_1\ln x+\sum_{n\ge 1}b_nx^n$ to find $b_1,b_2,b_3$.
> $\ln x$ terms vanish and $-\frac{y_1}{x}+\frac{y_1}{x}=0$, leaving $2y_1'+\sum_{n\ge 1}n^2b_nx^{n-1}-\sum_{n\ge 2}b_{n-1}x^{n-1}=0$.
> $b_1=-2$, $b_n=\dfrac{1}{n^2}\left(b_{n-1}-\dfrac{2n}{(n!)^2}\right)\implies b_2=-\dfrac34$, $b_3=-\dfrac{11}{108}$.

### Slide 15 · Evaluating $a_n^*$ and assembling $y_2$
![[math501_lecture_04_math501_chapter_4_p015.jpg]]
- Notice the numerator factor $(2n)$ combines the two $y_1$ terms in the slide's recurrence: $\dfrac{4(-1)^n+2(-1)^n(n-2)}{(n!)^2}=\dfrac{2n(-1)^n}{(n!)^2}$, speeding up arithmetic.

> [!warning] Slide error
> Slide 15 prints the last term of $y_2$ as $\dfrac{137}{432000}x^2$. The power must be **$x^3$** because $a_5^*$ multiplies $x^{5-2}=x^3$.

> [!question]- Check (slide 15): Using slide 15's recurrence $a_n^*=-\dfrac{1}{n^2}\left[a_{n-1}^*+\dfrac{2n(-1)^n}{(n!)^2}\right]$ with $a_2^*=-\dfrac34$, compute $a_3^*$ and $a_4^*$.
> $n=3$: $a_3^*=-\dfrac19\left(-\dfrac34-\dfrac{6}{36}\right)=-\dfrac19\left(-\dfrac{11}{12}\right)=\dfrac{11}{108}$.
> $n=4$: $a_4^*=-\dfrac{1}{16}\left(\dfrac{11}{108}+\dfrac{8}{576}\right)=-\dfrac{1}{16}\left(\dfrac{25}{216}\right)=-\dfrac{25}{3456}$.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Analytic at $x_0$ | Equals a power series near $x_0$, $a_n=f^{(n)}(x_0)/n!$ |
| Ordinary point | $p,q,f$ analytic at $x_0$ $\implies$ power series solution ($\lvert x-x_0\rvert<\rho$) |
| Recurrence relation | Formula giving $a_{n+1}$ or $a_{n+2}$ from earlier coefficients |
| Singular point | $P(x_0)=0$ in $Py''+Qy'+Ry=0$ |
| Regular singular point | $(x-x_0)Q/P$ and $(x-x_0)^2R/P$ analytic at $x_0$ |
| Frobenius series | $y=\sum_{n\ge 0}a_nx^{n+r}$, $a_0\neq 0$ |
| Indicial equation | $r(r-1)+c_0r+d_0=0$ ($c_0=\lim xQ/P$, $d_0=\lim x^2R/P$) |
| Repeated root | $y_2=y_1\ln x+\sum_{n\ge 1}a_n^*x^{n+r_1}$ |
| Integer diff. $r_1-r_2\in\mathbb Z^+$ | $y_2=k\,y_1\ln x+\sum_{n\ge 0}a_n^*x^{n+r_2}$ ($k$ may be $0$) |

## Check yourself
> [!question]- 1. First four nonzero terms of $\dfrac{1}{1+x^2}$ for $\lvert x\rvert<1$.
> Set $u=-x^2$ in $\dfrac{1}{1-u}$: $1-x^2+x^4-x^6+\cdots$

> [!question]- 2. Solve $y'-xy=1-x$ as a power series about $0$.
> $a_1=1$, $a_2=\tfrac{a_0-1}{2}$, $a_{n+1}=\tfrac{a_{n-1}}{n+1}$ ($n\ge 2$): $y=a_0+x+\tfrac{a_0-1}{2}x^2+\tfrac13x^3+\tfrac{a_0-1}{8}x^4+\tfrac{1}{15}x^5+\cdots$

> [!question]- 3. First six nonzero terms of $y''-xy'-y=0$, $y(0)=1$, $y'(0)=0$.
> $a_{n+2}=\dfrac{a_n}{n+2}$ with $a_0=1,a_1=0\implies y=1+\tfrac12x^2+\tfrac18x^4+\tfrac{1}{48}x^6+\tfrac{1}{384}x^8+\tfrac{1}{3840}x^{10}+\cdots$

> [!question]- 4. Classify the singular points of $x(x-1)^2y''+3y'+xy=0$.
> $x=0$: $\dfrac{3}{(x-1)^2},\ \dfrac{x^2}{(x-1)^2}$ analytic $\implies$ **regular**. $x=1$: $(x-1)Q/P=\dfrac{3}{x(x-1)}$ $\implies$ **irregular**.

> [!question]- 5. Find the indicial roots of $2x^2y''-xy'+(1+x)y=0$ at $0$.
> $c_0=-\tfrac12$, $d_0=\tfrac12\implies 2r^2-3r+1=(2r-1)(r-1)=0\implies r_1=1,\ r_2=\tfrac12$ (two Frobenius series).

> [!question]- 6. Find two independent series solutions of $x^2y''+x^2y'-2y=0$ about $0$.
> $r^2-r-2=0\implies r_1=2,\ r_2=-1$. $r=2$: $a_n=-\dfrac{(n+1)a_{n-1}}{n(n+3)}\implies y_1=x^2-\tfrac12x^3+\tfrac{3}{20}x^4-\tfrac{1}{30}x^5+\cdots$
> $r=-1$: $a_1^*=-\tfrac12$, $a_2^*=0$, and $n=3$ reads $0=0$ ($k=0$): $y_2=\dfrac1x-\dfrac12$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L03 - The Laplace transform]]. Next: [[MATH501 L05 - Matrices and determinants]]
- Full step-by-step notes (PDF): [MATH501_Lecture_04_Series_Solutions.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_04/MATH501_Lecture_04_Series_Solutions.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_04/MATH501_Lecture_04_Series_Solutions.pdf`
- Original chapter notes (PDF): [Math501 Chapter 4.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_04/Math501%20Chapter%204.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_04/Math501 Chapter 4.pdf`
- Quiz: [[MATH501 L04 - Series solutions of ODEs - quiz]]

Slides not embedded: none.
