---
course: MATH 501 Advanced Engineering Mathematics
lecture: 3
title: The Laplace transform
tags: [math501, lecture]
slides: lectures/lecture_03/Math501 Chapter 3.pdf
full_notes: lecture_notes/lecture_03/MATH501_Lecture_03_Laplace_Transform.pdf
---
# MATH 501 · Lecture 3 · The Laplace transform

> [!summary] In short
> - $F(s)=\mathcal L[f(t)]=\int_0^\infty e^{-st}f(t)\,dt$, valid for $s$ above an abscissa of convergence.
> - Derivatives become algebra: $\mathcal L[y']=sY-y(0)$, $\mathcal L[y'']=s^2Y-sy(0)-y'(0)$, turning an IVP into one algebraic equation for $Y$.
> - Invert by rewriting $F(s)$ (partial fractions / completing the square) to match table entries exactly.
> - First shifting: $e^{at}$ in $t$ shifts $s\to s-a$. Second shifting: $e^{-as}$ in $s$ delays $t$ by $a$ via $H(t-a)f(t-a)$.
> - Product $F(s)G(s)\leftrightarrow$ convolution $(f*g)(t)$; impulse $\mathcal L[\delta(t-a)]=e^{-as}$.

The slide numbers below are the pages of the Chapter 3 PDF (page 1 is printed page 43).

## 1. Definition and transforms from the definition (slides 1–3)

### Slide 1 · Definition and $\mathcal L[1]$
![[math501_lecture_03_math501_chapter_3_p001.jpg]]
- **Improper integral discipline:** The Laplace transform $F(s)=\mathcal L[f(t)]=\int_0^\infty e^{-st}f(t)\,dt$ is an improper integral, so always evaluate it as $\lim_{R\to\infty}\int_0^R e^{-st}f(t)\,dt$ and explicitly state the domain of $s$ where the limit converges.
- **Role of the damping factor $e^{-st}$:** Increasing $s$ makes $e^{-st}$ decay faster as $t\to\infty$, which forces the integral to converge for all $s$ strictly above a threshold (for $f(t)=1$, $s=0$ integrates to $R\to\infty$ and $s<0$ blows up exponentially, so $\mathcal L[1]=1/s$ requires $s>0$).
- **Finite-support shortcut:** A function that vanishes for $t\ge T$ needs no $R\to\infty$ tail limit, so its transform exists for **all** real $s$ (checking $s=0$ separately to avoid $0/0$).

> [!question]- Check (slide 1): Find $\mathcal L[f]$ from the definition for $f(t)=5$ on $[0,2)$ and $0$ for $t\ge 2$. For which $s$ does it exist?
> 1. Because $f(t)=0$ for $t\ge 2$, the improper integral truncates to a finite integral:
>    $$\mathcal L[f](s) = \int_0^2 5e^{-st}\,dt.$$
> 2. Case $s \neq 0$:
>    $$\int_0^2 5e^{-st}\,dt = \left[-\frac{5e^{-st}}{s}\right]_0^2 = \frac{5(1 - e^{-2s})}{s}.$$
> 3. Case $s = 0$: $\int_0^2 5\,dt = 10$ (which matches $\lim_{s\to 0}\dfrac{5(1-e^{-2s})}{s} = 10$ by L'Hôpital's rule).
> 4. **Domain:** Exists for **all** $s\in\mathbb{R}$ because the integral has finite upper limit (no $R\to\infty$ divergence).

### Slide 2 · $\mathcal L[e^{at}]$ and setup for $\mathcal L[\sin at]$
![[math501_lecture_03_math501_chapter_3_p002.jpg]]
- **Combine exponentials before integrating:** Writing $e^{-st}e^{at}=e^{-(s-a)t}$ immediately reveals the three convergence cases in $\int_0^R e^{-(s-a)t}\,dt$: when $s=a$ the integrand is $1$ (giving $R\to\infty$, diverges); when $s<a$ the exponent $-(s-a)R$ is positive (grows to $\infty$); only when $s>a$ does $e^{-(s-a)R}\to 0$, leaving $\dfrac{1}{s-a}$.
- **Negative $s$ is allowed when $a<0$:** The domain condition is $s>a$, **not** $s>0$. A decaying function like $e^{-3t}$ already damps the integrand, so its transform converges down to $s>-3$.
- At the bottom of slide 2, $\mathcal L[\sin at]$ sets up the two-step integration-by-parts loop finished on slide 3.

> [!warning] Slide error
> Under "If $s>a$", slide 2 prints $-\dfrac1s e^{-(s-a)R}-\dfrac{1}{a-s}$. The first coefficient should be $\dfrac{1}{a-s}$ (not $-\dfrac1s$), matching the line above. The limit is unaffected: $\dfrac{1}{s-a}$.

> [!question]- Check (slide 2): Find $\mathcal L[e^{-3t}]$ from the definition and its domain. Is $s=-2$ allowed?
> 1. Combine the exponentials inside the improper integral:
>    $$\mathcal L[e^{-3t}] = \lim_{R\to\infty}\int_0^R e^{-st}e^{-3t}\,dt = \lim_{R\to\infty}\int_0^R e^{-(s+3)t}\,dt.$$
> 2. Check the three cases for $s+3$:
>    - If $s = -3$: $\int_0^R 1\,dt = R \to \infty$ (diverges).
>    - If $s \neq -3$: $\left[-\dfrac{e^{-(s+3)t}}{s+3}\right]_0^R = \dfrac{1 - e^{-(s+3)R}}{s+3}$. This blows up when $s < -3$ (since $-(s+3)>0$) and converges to $\dfrac{1}{s+3}$ when $s > -3$.
> 3. **Domain:** $s > -3$, so **$s = -2$ is allowed**. Directly: $\int_0^\infty e^{2t}e^{-3t}\,dt = \int_0^\infty e^{-t}\,dt = 1$, matching $\dfrac{1}{-2+3}=1$.

### Slide 3 · $\mathcal L[\sin at]$ and piecewise exercises
![[math501_lecture_03_math501_chapter_3_p003.jpg]]
- **The double integration-by-parts loop:** Integrating $\int_0^R e^{-st}\sin at\,dt$ by parts twice returns a multiple of the original integral $I(R)$: $I(R)=\text{boundary terms}-\dfrac{a^2}{s^2}I(R)$. Collecting $(1+a^2/s^2)I(R)$ on the left solves for $I(R)$ algebraically before taking $R\to\infty$.
- **Squeeze theorem at the upper limit:** Because $\lvert\cos aR\rvert\le 1$ and $\lvert\sin aR\rvert\le 1$, for $s>0$ we get $\lvert e^{-sR}\cos aR\rvert\le e^{-sR}\to 0$ and $\lvert e^{-sR}\sin aR\rvert\le e^{-sR}\to 0$, killing every $R$-boundary term cleanly.
- All three definition exercises (a–c) at the bottom of slide 3 are worked out step by step below.

> [!question]- Exercise (slide 3): (a) Find $\mathcal{L}[\cos(at)]$ ($a\in\mathbb{R}$) using the definition of the Laplace transform.
> 1. Let $I(R) = \int_0^R e^{-st}\cos(at)\,dt$ (assume $s\neq 0$; for $s\le 0$ the integrand does not approach $0$, so the improper integral diverges).
> 2. First integration by parts ($u=\cos at$, $dv=e^{-st}\,dt \implies du=-a\sin at\,dt$, $v=-e^{-st}/s$):
>    $$I(R) = \left[-\frac{e^{-st}\cos at}{s}\right]_0^R - \frac{a}{s}\int_0^R e^{-st}\sin at\,dt = \frac{1 - e^{-sR}\cos aR}{s} - \frac{a}{s}\int_0^R e^{-st}\sin at\,dt.$$
> 3. Second integration by parts on $\int_0^R e^{-st}\sin at\,dt$ ($u=\sin at$, $dv=e^{-st}\,dt$):
>    $$\int_0^R e^{-st}\sin at\,dt = \left[-\frac{e^{-st}\sin at}{s}\right]_0^R + \frac{a}{s}\int_0^R e^{-st}\cos at\,dt = -\frac{e^{-sR}\sin aR}{s} + \frac{a}{s}I(R).$$
> 4. Substitute back and collect $I(R)$:
>    $$I(R) = \frac{1 - e^{-sR}\cos aR}{s} + \frac{a e^{-sR}\sin aR}{s^2} - \frac{a^2}{s^2}I(R) \implies \frac{s^2+a^2}{s^2}I(R) = \frac{s - e^{-sR}(s\cos aR - a\sin aR)}{s^2}.$$
> 5. Divide by $\dfrac{s^2+a^2}{s^2}$ and take $R\to\infty$ for $s > 0$ (where $\lvert e^{-sR}\cos aR\rvert, \lvert e^{-sR}\sin aR\rvert \le e^{-sR}\to 0$):
>    $$\mathcal{L}[\cos at] = \lim_{R\to\infty}\frac{s - e^{-sR}(s\cos aR - a\sin aR)}{s^2 + a^2} = \frac{s}{s^2 + a^2} \quad (s > 0).$$

> [!question]- Exercise (slide 3): (b) Find $\mathcal{L}[t^2]$ using the definition of the Laplace transform.
> 1. Evaluate $I(R) = \int_0^R t^2 e^{-st}\,dt$ for $s \neq 0$ (for $s\le 0$, $t^2 e^{-st}\ge t^2\to\infty$ diverges).
> 2. First integration by parts ($u=t^2$, $dv=e^{-st}\,dt$):
>    $$I(R) = \left[-\frac{t^2 e^{-st}}{s}\right]_0^R + \frac{2}{s}\int_0^R t e^{-st}\,dt = -\frac{R^2 e^{-sR}}{s} + \frac{2}{s}\int_0^R t e^{-st}\,dt.$$
> 3. Second integration by parts ($u=t$, $dv=e^{-st}\,dt$):
>    $$\int_0^R t e^{-st}\,dt = \left[-\frac{t e^{-st}}{s}\right]_0^R + \frac{1}{s}\int_0^R e^{-st}\,dt = -\frac{R e^{-sR}}{s} - \frac{e^{-sR} - 1}{s^2}.$$
> 4. Combine all terms:
>    $$I(R) = -\frac{R^2 e^{-sR}}{s} - \frac{2R e^{-sR}}{s^2} - \frac{2e^{-sR}}{s^3} + \frac{2}{s^3}.$$
> 5. For $s > 0$, repeated L'Hôpital's rule gives $R^2 e^{-sR}\to 0$, $R e^{-sR}\to 0$, and $e^{-sR}\to 0$ as $R\to\infty$:
>    $$\mathcal{L}[t^2] = \frac{2}{s^3} \quad (s > 0).$$

> [!question]- Exercise (slide 3): (c) Find $\mathcal{L}[f]$ from the definition for $f(t)=0$ on $[0,1)$ and $f(t)=t$ for $t\ge 1$.
> 1. Split the integral at $t=1$ (for $R > 1$):
>    $$\int_0^R e^{-st}f(t)\,dt = \int_0^1 0\,dt + \int_1^R t e^{-st}\,dt.$$
> 2. Integrate by parts for $s \neq 0$ ($u=t$, $dv=e^{-st}\,dt$, $v=-e^{-st}/s$):
>    $$\int_1^R t e^{-st}\,dt = \left[-\frac{t e^{-st}}{s}\right]_1^R + \frac{1}{s}\int_1^R e^{-st}\,dt = \left(-\frac{R e^{-sR}}{s} + \frac{e^{-s}}{s}\right) + \left(-\frac{e^{-sR}}{s^2} + \frac{e^{-s}}{s^2}\right).$$
> 3. Take $R\to\infty$: for $s \le 0$, $t e^{-st} \ge t$ diverges; for $s > 0$, $R e^{-sR}\to 0$ and $e^{-sR}\to 0$.
> 4. Collect the surviving $t=1$ boundary terms:
>    $$\mathcal{L}[f](s) = e^{-s}\left(\frac{1}{s} + \frac{1}{s^2}\right) = \frac{(s+1)e^{-s}}{s^2} \quad (s > 0).$$

> [!question]- Check (slide 3): Using the slide's formula for $\mathcal L[\sin at]$, explain why $\int_0^\infty e^{-st}\sin(3t)\,dt$ diverges at $s=0$ and evaluate it at $s=4$.
> 1. At $s=0$, $\int_0^R \sin(3t)\,dt = \dfrac{1 - \cos(3R)}{3}$, which oscillates permanently between $0$ and $\dfrac{2}{3}$ as $R\to\infty$ and never approaches a limit—hence divergence at $s=0$ (and similarly for $s<0$, where the oscillation amplitude grows like $e^{\lvert s\rvert R}$).
> 2. For $s > 0$, $\mathcal L[\sin 3t] = \dfrac{3}{s^2 + 3^2} = \dfrac{3}{s^2 + 9}$.
> 3. Substituting $s = 4 > 0$: $\int_0^\infty e^{-4t}\sin(3t)\,dt = \dfrac{3}{4^2 + 9} = \dfrac{3}{25}$.

## 2. Existence, linearity, table, multiplying and dividing by $t$ (slides 4–6)

### Slide 4 · Existence theorem and linearity
![[math501_lecture_03_math501_chapter_3_p004.jpg]]
- **Two sufficient conditions for existence:** (1) **Piecewise continuity** on $[0,\infty)$ allows finitely many finite jumps on any finite interval, but rules out infinite vertical blow-ups like $1/t$ at $t=0$. (2) **Exponential order** ($\lvert f(t)\rvert\le Me^{kt}$ for $t\ge T$) forces $\lvert e^{-st}f(t)\rvert\le Me^{-(s-k)t}$, bounding the tail integral by $M/(s-k)<\infty$ for all $s>k$.
- **Why $e^{t^2}$ fails:** For any constants $M,k$, $e^{t^2}/(Me^{kt}) = e^{t(t-k)}/M \to \infty$ as $t\to\infty$; in fact $e^{-st}e^{t^2} = e^{t(t-s)} \ge 1$ for all $t\ge s$, so the integral diverges for every real $s$.
- **Linearity domain rule:** $\mathcal L[c_1 f + c_2 g] = c_1 F + c_2 G$ holds only on the **intersection** of the two domains (the larger lower bound on $s$).

> [!question]- Check (slide 4): (a) Why does $1/t$ have no Laplace transform? (b) Use linearity to derive $\mathcal L[\cosh 3t]$ and explain its domain.
> - (a) Near $t = 0$, $1/t$ is not piecewise continuous (it blows up to $+\infty$). For any fixed $s\in\mathbb{R}$ and $0 < \epsilon < 1$, $e^{-st} \ge e^{-\max(s,0)}$ on $[\epsilon,1]$, so
>   $$\int_\epsilon^1 \frac{e^{-st}}{t}\,dt \ge e^{-\max(s,0)}\int_\epsilon^1 \frac{dt}{t} = e^{-\max(s,0)}\ln\!\left(\frac{1}{\epsilon}\right) \xrightarrow{\epsilon\to 0^+} +\infty.$$
>   Thus the integral diverges at $t=0$ for every $s$, even though $1/t$ is bounded for $t\ge 1$.
> - (b) Write $\cosh 3t = \dfrac{1}{2}e^{3t} + \dfrac{1}{2}e^{-3t}$ and apply linearity:
>   $$\mathcal L[\cosh 3t] = \frac{1}{2}\mathcal L[e^{3t}] + \frac{1}{2}\mathcal L[e^{-3t}] = \frac{1}{2}\left(\frac{1}{s-3} + \frac{1}{s+3}\right) = \frac{1}{2}\cdot\frac{(s+3)+(s-3)}{s^2-9} = \frac{s}{s^2 - 9}.$$
>   The first term requires $s > 3$ and the second requires $s > -3$; intersecting both gives **$s > 3$**.

### Slide 5 · Table 3.1 of Laplace transforms
![[math501_lecture_03_math501_chapter_3_p005.jpg]]
- **Pattern memory over rote memorization:** Three high-yield traps in Table 3.1: (1) $\mathcal L[t^n] = \dfrac{n!}{s^{n+1}}$ has $n!$ in the numerator and power $n+1$ in the denominator; (2) trig functions ($\sin/\cos$) carry $+a^2$ in the denominator while hyperbolic functions ($\sinh/\cosh$) carry $-a^2$ (with domain $s>\lvert a\rvert$); (3) $\cos/\cosh$ have $s$ on top while $\sin/\sinh$ have $a$ on top.
- **Built-in shortcuts:** Entries with $e^{at}$ simply replace $s$ by $s-a$ (foreshadowing the first shifting theorem), and entries with $t\sin at, t\cos at$ come directly from differentiating $\mathcal L[\sin at], \mathcal L[\cos at]$ (slide 6).

> [!question]- Check (slide 5): Use Table 3.1 for (a) $\mathcal L[t^3e^{-2t}]$, (b) $\mathcal L[e^{4t}-e^{-t}]$, (c) $\mathcal L[t\cos 2t]$, with domains.
> - (a) Match $\mathcal L[t^n e^{at}] = \dfrac{n!}{(s-a)^{n+1}}$ ($s>a$) with $n=3$ and $a=-2$:
>   $$\mathcal L[t^3 e^{-2t}] = \frac{3!}{(s - (-2))^{3+1}} = \frac{6}{(s+2)^4}, \quad s > -2.$$
> - (b) Apply linearity with $\mathcal L[e^{4t}] = \dfrac{1}{s-4}$ ($s>4$) and $\mathcal L[e^{-t}] = \dfrac{1}{s+1}$ ($s>-1$):
>   $$\mathcal L[e^{4t} - e^{-t}] = \frac{1}{s-4} - \frac{1}{s+1} = \frac{(s+1)-(s-4)}{(s-4)(s+1)} = \frac{5}{(s-4)(s+1)}, \quad s > 4.$$
> - (c) Match $\mathcal L[t\cos at] = \dfrac{s^2 - a^2}{(s^2 + a^2)^2}$ ($s>0$) with $a=2$:
>   $$\mathcal L[t\cos 2t] = \frac{s^2 - 4}{(s^2 + 4)^2}, \quad s > 0.$$

### Slide 6 · Multiplication by $t^n$ and division by $t$
![[math501_lecture_03_math501_chapter_3_p006.jpg]]
- **Why these two rules work (beyond slides):** Differentiating $F(s)=\int_0^\infty e^{-st}f(t)\,dt$ under the integral sign with respect to $s$ brings down $-t$ each time, proving $\mathcal L[t^n f(t)] = (-1)^n F^{(n)}(s)$. Integrating $\int_s^\infty F(u)\,du$ swaps the integrals and uses $\int_s^\infty e^{-ut}\,du = \dfrac{e^{-st}}{t}$, proving $\mathcal L[f(t)/t] = \int_s^\infty F(u)\,du$.
- **Precondition check for division by $t$:** Always verify that $\lim_{t\to 0^+}\dfrac{f(t)}{t}$ is finite (usually via L'Hôpital's rule) so $f(t)/t$ stays piecewise continuous at $t=0$.
- The §3.1 exercise at the bottom of slide 6 is solved in full below.

> [!question]- Exercise (slide 6): Find $\mathcal{L}[\sin(2t) + t\sinh(2t)]$.
> 1. Split by linearity: $\mathcal{L}[\sin 2t + t\sinh 2t] = \mathcal{L}[\sin 2t] + \mathcal{L}[t\sinh 2t]$.
> 2. From Table 3.1, $\mathcal{L}[\sin 2t] = \dfrac{2}{s^2 + 4}$ for $s > 0$.
> 3. For $t\sinh 2t$, set $G(s) = \mathcal{L}[\sinh 2t] = \dfrac{2}{s^2 - 4}$ ($s > 2$) and apply $\mathcal{L}[tg(t)] = -G'(s)$:
>    $$\mathcal{L}[t\sinh 2t] = -\frac{d}{ds}\!\left(\frac{2}{s^2 - 4}\right) = -\frac{0 - 2(2s)}{(s^2 - 4)^2} = \frac{4s}{(s^2 - 4)^2}, \quad s > 2.$$
> 4. Combine both transforms on the intersection of domains ($s > 0$ and $s > 2 \implies s > 2$):
>    $$\mathcal{L}[\sin(2t) + t\sinh(2t)] = \frac{2}{s^2 + 4} + \frac{4s}{(s^2 - 4)^2} \quad (s > 2).$$

> [!question]- Check (slide 6): Find (a) $\mathcal L[t^2\sin t]$ and (b) $\mathcal L\!\left[\dfrac{e^{-2t}-e^{-5t}}{t}\right]$.
> - (a) Start with $F(s) = \mathcal L[\sin t] = \dfrac{1}{s^2+1}$ ($s>0$) and differentiate twice ($\mathcal L[t^2 f] = (-1)^2 F''(s) = F''(s)$):
>   1. First derivative: $F'(s) = \dfrac{-2s}{(s^2+1)^2}$.
>   2. Second derivative (quotient rule):
>      $$F''(s) = \frac{-2(s^2+1)^2 - (-2s)\cdot 2(s^2+1)(2s)}{(s^2+1)^4} = \frac{-2(s^2+1) + 8s^2}{(s^2+1)^3} = \frac{6s^2 - 2}{(s^2+1)^3} \quad (s > 0).$$
> - (b) Check the $t\to 0^+$ limit by L'Hôpital's rule: $\lim_{t\to 0^+}\dfrac{e^{-2t}-e^{-5t}}{t} = \lim_{t\to 0^+}(-2e^{-2t}+5e^{-5t}) = 3$ (finite, so the rule applies).
>   1. $F(u) = \mathcal L[e^{-2t} - e^{-5t}] = \dfrac{1}{u+2} - \dfrac{1}{u+5}$ for $u > -2$.
>   2. Integrate from $s$ to $\infty$ (combine logs **before** taking $R\to\infty$ so $\ln\frac{R+2}{R+5}\to\ln 1 = 0$):
>      $$\int_s^\infty \left(\frac{1}{u+2} - \frac{1}{u+5}\right)du = \lim_{R\to\infty}\left[\ln\frac{u+2}{u+5}\right]_s^R = 0 - \ln\frac{s+2}{s+5} = \ln\frac{s+5}{s+2} \quad (s > -2).$$

## 3. The inverse Laplace transform (slide 7)

### Slide 7 · Inverse transform and partial fractions
![[math501_lecture_03_math501_chapter_3_p007.jpg]]
- **Top of slide 7:** Finishes the division-by-$t$ example $\mathcal L[\sin t/t] = \int_s^\infty \frac{du}{u^2+1} = \frac{\pi}{2} - \arctan s$.
- **Inversion strategy:** Because $\mathcal L^{-1}$ is linear, inverting any rational function $F(s)$ reduces to two mechanical steps: (1) decompose $F(s)$ into partial fractions matching Table 3.1 denominators ($s^k$, $(s-a)^k$, $s^2+\omega^2$), and (2) adjust multiplicative constants in the numerators (for example, $\dfrac{7}{s^4} = \dfrac{7}{6}\cdot\dfrac{3!}{s^4} \leftrightarrow \dfrac{7}{6}t^3$).
- **Heaviside cover-up shortcut:** For a distinct linear factor $(s-r)$ in the denominator, find its residue directly by covering up $(s-r)$ and evaluating the rest of $F(s)$ at $s=r$—saving huge time over solving linear systems.

> [!question]- Check (slide 7): Find (a) $\mathcal L^{-1}\!\left[\dfrac{7}{s^4}+\dfrac{3s-8}{s^2+16}\right]$ and (b) $\mathcal L^{-1}\!\left[\dfrac{s+6}{s(s+2)(s+3)}\right]$.
> - (a) Split the second fraction into $\cos 4t$ and $\sin 4t$ pieces and insert the required factorials/constants ($3!=6$, $a=4$):
>   $$\frac{7}{s^4} + \frac{3s - 8}{s^2 + 16} = \frac{7}{6}\cdot\frac{3!}{s^4} + 3\cdot\frac{s}{s^2 + 4^2} - 2\cdot\frac{4}{s^2 + 4^2}.$$
>   Invert term by term via Table 3.1:
>   $$\mathcal L^{-1}[F] = \frac{7}{6}t^3 + 3\cos 4t - 2\sin 4t.$$
> - (b) Set $\dfrac{s+6}{s(s+2)(s+3)} = \dfrac{A}{s} + \dfrac{B}{s+2} + \dfrac{C}{s+3}$ and apply cover-up at each root:
>   - $s = 0$: $A = \dfrac{0+6}{(2)(3)} = 1$;
>   - $s = -2$: $B = \dfrac{-2+6}{(-2)(1)} = -2$;
>   - $s = -3$: $C = \dfrac{-3+6}{(-3)(-1)} = 1$.
>   Invert $\dfrac{1}{s} - \dfrac{2}{s+2} + \dfrac{1}{s+3}$ term by term:
>   $$\mathcal L^{-1}[F] = 1 - 2e^{-2t} + e^{-3t}.$$

## 4. Solving initial value problems (slides 8–10)

### Slide 8 · Transforms of derivatives and first-order IVP
![[math501_lecture_03_math501_chapter_3_p008.jpg]]
- **Why derivatives become multiplication by $s$:** Integrating $\int_0^R e^{-st}f'(t)\,dt$ by parts gives $\big[e^{-st}f(t)\big]_0^R + s\int_0^R e^{-st}f(t)\,dt$. Exponential order kills $e^{-sR}f(R)\to 0$ for $s>k$, leaving $\mathcal L[f'] = sF(s) - f(0)$. Applying the same formula to $f'$ gives $\mathcal L[f''] = s(sF - f(0)) - f'(0) = s^2 F - s f(0) - f'(0)$.
- **One-shot IVP pipeline:** Unlike Chapter 2 (where you find $y_h$, find $y_p$, and solve for $c_1,c_2$ at the end), the Laplace transform folds the initial conditions $y(0), y'(0)$ into the algebra immediately—inverting $Y(s)$ yields the exact IVP solution directly with no leftover constants.

> [!warning] Watch out
> Do not drop $-sy(0)-y'(0)$ in $\mathcal L[y'']$; they vanish only when $y(0)=y'(0)=0$.

> [!question]- Check (slide 8): Solve $y'+4y=8$, $y(0)=5$ using the Laplace transform.
> 1. Take the Laplace transform of both sides using $\mathcal L[y'] = sY - y(0)$ and $\mathcal L[8] = 8/s$:
>    $$(sY - 5) + 4Y = \frac{8}{s}.$$
> 2. Collect $Y(s)$ and solve algebraically:
>    $$(s + 4)Y = 5 + \frac{8}{s} = \frac{5s + 8}{s} \implies Y(s) = \frac{5s + 8}{s(s + 4)}.$$
> 3. Partial fractions $\dfrac{5s+8}{s(s+4)} = \dfrac{A}{s} + \dfrac{B}{s+4}$ via cover-up:
>    - $s = 0$: $A = \dfrac{8}{4} = 2$;
>    - $s = -4$: $B = \dfrac{5(-4)+8}{-4} = \dfrac{-12}{-4} = 3$.
> 4. Invert $Y(s) = \dfrac{2}{s} + \dfrac{3}{s+4}$:
>    $$y(t) = 2 + 3e^{-4t} \quad (t \ge 0).$$

### Slide 9 · Second-order IVPs via Laplace transform
![[math501_lecture_03_math501_chapter_3_p009.jpg]]
- **Characteristic polynomial reappears:** Transforming $y'' + ay' + by = g(t)$ always multiplies $Y(s)$ by $(s^2 + as + b)$—the exact characteristic polynomial from Chapter 2! Factoring it immediately tells you the poles of $Y(s)$ and therefore the homogeneous modes of $y(t)$.
- **Keep initial-value and forcing fractions separate when smart:** Splitting $Y(s) = \dfrac{\text{IC terms}}{s^2+as+b} + \dfrac{G(s)}{s^2+as+b}$ often cancels a common factor in the first term right away, shrinking the degree of the partial-fraction decomposition you have to solve.
- **Quick check after inverting:** Always verify $y(0)$ and $y'(0)$ against the given initial values—it takes 5 seconds and catches 90% of partial-fraction arithmetic slips.

> [!question]- Check (slide 9): Solve $y''+3y'+2y=4t$, $y(0)=1$, $y'(0)=-1$.
> 1. Transform both sides ($\mathcal L[4t] = 4/s^2$):
>    $$(s^2 Y - s(1) - (-1)) + 3(sY - 1) + 2Y = \frac{4}{s^2}.$$
> 2. Simplify and isolate $Y(s)$ (note $s^2+3s+2=(s+1)(s+2)$ cancels the initial-condition numerator $s+2$):
>    $$(s+1)(s+2)Y - s - 2 = \frac{4}{s^2} \implies Y(s) = \frac{1}{s+1} + \frac{4}{s^2(s+1)(s+2)}.$$
> 3. Decompose $\dfrac{4}{s^2(s+1)(s+2)} = \dfrac{A}{s} + \dfrac{B}{s^2} + \dfrac{C}{s+1} + \dfrac{D}{s+2}$:
>    - Cover-up at $s^2=0$: $B = \dfrac{4}{(1)(2)} = 2$; at $s=-1$: $C = \dfrac{4}{(1)(1)} = 4$; at $s=-2$: $D = \dfrac{4}{(4)(-1)} = -1$.
>    - Match $s^3$ coefficient after clearing denominators ($0 = A + C + D$): $A = -(4 - 1) = -3$.
> 4. Combine with the first $\dfrac{1}{s+1}$ term:
>    $$Y(s) = -\frac{3}{s} + \frac{2}{s^2} + \frac{5}{s+1} - \frac{1}{s+2}.$$
> 5. Invert term by term:
>    $$y(t) = -3 + 2t + 5e^{-t} - e^{-2t}.$$

### Slide 10 · Repeated-pole and quadratic-factor IVPs
![[math501_lecture_03_math501_chapter_3_p010.jpg]]
- **Partial-fraction templates that match every pole type:** A repeated linear factor $(s-a)^2$ requires **both** $\dfrac{B}{s-a}$ and $\dfrac{C}{(s-a)^2}$ (producing $e^{at}$ and $te^{at}$—exactly the resonance/repeated-root behavior from Chapter 2!). An irreducible quadratic factor $s^2+\omega^2$ requires a full linear numerator $\dfrac{Cs+D}{s^2+\omega^2}$ (producing $\cos\omega t$ and $\sin\omega t$).
- **Fastest way to find repeated-pole constants:** Find the highest-power coefficient $C$ by cover-up at $s=a$ and any distinct-root residue $A$ by cover-up, then find the remaining middle constant $B$ by matching the leading power of $s$ (or plugging $s=0$)—much faster than expanding everything.
- **Shortcut for $\dfrac{1}{s^2(s^2+\omega^2)}$:** Notice $\dfrac{1}{s^2} - \dfrac{1}{s^2+\omega^2} = \dfrac{\omega^2}{s^2(s^2+\omega^2)}$, letting you split quadratic-by-quadratic products in one line without setting up a 4-unknown system!

> [!question]- Check (slide 10): Solve (a) $y''+2y'+y=4e^t$, $y(0)=1$, $y'(0)=0$ and (b) $y''+4y=8t$, $y(0)=3$, $y'(0)=0$.
> - (a) Transform $y'' + 2y' + y = 4e^t$:
>   1. $(s^2 Y - s) + 2(sY - 1) + Y = \dfrac{4}{s-1} \implies (s+1)^2 Y = s + 2 + \dfrac{4}{s-1} = \dfrac{s^2 + s + 2}{s-1}$.
>   2. Set $Y = \dfrac{s^2+s+2}{(s-1)(s+1)^2} = \dfrac{A}{s-1} + \dfrac{B}{s+1} + \dfrac{C}{(s+1)^2}$.
>   3. Cover-up: $s=1 \implies A = \dfrac{1+1+2}{4} = 1$; $s=-1 \implies C = \dfrac{1-1+2}{-2} = -1$. Match $s^2$ coefficient: $A + B = 1 \implies B = 0$.
>   4. Invert $Y = \dfrac{1}{s-1} - \dfrac{1}{(s+1)^2}$: **$y(t) = e^t - te^{-t}$**.
> - (b) Transform $y'' + 4y = 8t$:
>   1. $(s^2 Y - 3s) + 4Y = \dfrac{8}{s^2} \implies Y(s) = \dfrac{3s}{s^2+4} + \dfrac{8}{s^2(s^2+4)}$.
>   2. Use the one-line algebraic split $\dfrac{8}{s^2(s^2+4)} = 2\cdot\dfrac{(s^2+4) - s^2}{s^2(s^2+4)} = \dfrac{2}{s^2} - \dfrac{2}{s^2+4}$:
>      $$Y(s) = 3\cdot\frac{s}{s^2+4} + \frac{2}{s^2} - \frac{2}{s^2+4}.$$
>   3. Invert term by term: **$y(t) = 3\cos 2t + 2t - \sin 2t$**.

## 5. First shifting theorem (slides 11–12)

### Slide 11 · First shifting theorem ($e^{at}f(t)$)
![[math501_lecture_03_math501_chapter_3_p011.jpg]]
- **Top of slide 11:** Finishes the $y''+16y=1+t$ IVP and presents the §3.3 Laplace IVP exercise (solved in full right below).
- **Why multiplying by $e^{at}$ shifts $s$:** Inside the definition, $\int_0^\infty e^{-st}\big[e^{at}f(t)\big]\,dt = \int_0^\infty e^{-(s-a)t}f(t)\,dt = F(s-a)$—exponential damping/growth in time is literally a horizontal translation of the frequency variable $s\mapsto s-a$ (shifting the convergence abscissa from $s>c$ to $s>c+a$).
- **Inversion habit:** When inverting $\dfrac{p(s)}{(s-a)^k}$, rewrite **every** $s$ in the numerator as $(s-a)+a$ before splitting terms, so every term becomes a clean function of $(s-a)$.

> [!question]- Exercise (slide 11): Find the solution of the initial value problem $y'' + 4y' + 3y = e^t$, $y(0) = 0$, $y'(0) = 2$ using the Laplace transform.
> 1. Take the Laplace transform of both sides ($\mathcal{L}[e^t] = \dfrac{1}{s-1}$):
>    $$\big(s^2 Y - s(0) - 2\big) + 4(sY - 0) + 3Y = \frac{1}{s-1}.$$
> 2. Collect $Y(s)$ and factor $s^2 + 4s + 3 = (s+1)(s+3)$:
>    $$(s+1)(s+3)Y = 2 + \frac{1}{s-1} = \frac{2s - 1}{s - 1} \implies Y(s) = \frac{2s - 1}{(s - 1)(s + 1)(s + 3)}.$$
> 3. Partial fractions $Y(s) = \dfrac{A}{s-1} + \dfrac{B}{s+1} + \dfrac{C}{s+3}$ using cover-up:
>    - $s = 1$: $A = \dfrac{2(1) - 1}{(2)(4)} = \dfrac{1}{8}$;
>    - $s = -1$: $B = \dfrac{2(-1) - 1}{(-2)(2)} = \dfrac{-3}{-4} = \dfrac{3}{4}$;
>    - $s = -3$: $C = \dfrac{2(-3) - 1}{(-4)(-2)} = -\dfrac{7}{8}$.
> 4. Invert term by term:
>    $$y(t) = \frac{1}{8}e^t + \frac{3}{4}e^{-t} - \frac{7}{8}e^{-3t} \quad (t \ge 0).$$
>    *(Check: $y(0) = \tfrac18 + \tfrac68 - \tfrac78 = 0$, $y'(0) = \tfrac18 - \tfrac68 + \tfrac{21}{8} = 2$.)*

> [!question]- Check (slide 11): Find (a) $\mathcal L[e^{-2t}(t^3+\cos 5t)]$ and (b) $\mathcal L^{-1}\!\left[\dfrac{2s+1}{(s-3)^3}\right]$.
> - (a) Start from $\mathcal L[t^3 + \cos 5t] = \dfrac{6}{s^4} + \dfrac{s}{s^2+25}$ ($s>0$), then shift $s \mapsto s+2$ (since $a=-2$):
>   $$\mathcal L[e^{-2t}(t^3+\cos 5t)] = \frac{6}{(s+2)^4} + \frac{s+2}{(s+2)^2 + 25}, \quad s > -2.$$
> - (b) Rewrite the numerator in powers of $(s-3)$: $2s + 1 = 2(s-3) + 7$. Split and adjust constants ($2!=2$):
>   $$\frac{2s+1}{(s-3)^3} = \frac{2}{(s-3)^2} + \frac{7}{2}\cdot\frac{2!}{(s-3)^3}.$$
>   Apply the first shifting theorem ($\mathcal L^{-1}[F(s-3)] = e^{3t}f(t)$):
>   $$\mathcal L^{-1}\!\left[\frac{2s+1}{(s-3)^3}\right] = e^{3t}\left(2t + \frac{7}{2}t^2\right).$$

### Slide 12 · Completing the square and Heaviside definition
![[math501_lecture_03_math501_chapter_3_p012.jpg]]
- **Completing the square on quadratics:** For any denominator $s^2 + ps + q$, rewrite it as $(s-a)^2 \pm b^2$ (with $a = -p/2$). A **plus** sign ($+b^2$) means complex poles and inverts to damped oscillations $e^{at}(A\cos bt + B\sin bt)$; a **minus** sign ($-b^2$) means real poles and inverts to $e^{at}(A\cosh bt + B\sinh bt)$ (or equivalently two exponentials via partial fractions).
- **Numerator alignment:** Always rewrite the linear numerator $cs+d$ as $c(s-a) + (d+ca)$ so the first piece yields $\cos/\cosh$ and the constant remainder yields $\sin/\sinh$.
- The Heaviside unit-step function $H(t-c)$ is introduced at the bottom of slide 12 to model switches turned on at $t=c$.

> [!question]- Check (slide 12): Invert $\dfrac{s-1}{s^2-4s-5}$ by completing the square, and verify it matches partial fractions.
> 1. Complete the square in the denominator: $s^2 - 4s - 5 = (s - 2)^2 - 9 = (s - 2)^2 - 3^2$.
> 2. Rewrite the numerator in terms of $(s-2)$: $s - 1 = (s - 2) + 1$:
>    $$\frac{s-1}{(s-2)^2 - 9} = \frac{s-2}{(s-2)^2 - 3^2} + \frac{1}{3}\cdot\frac{3}{(s-2)^2 - 3^2}.$$
> 3. Invert via the first shifting theorem ($a=2$, hyperbolic entries):
>    $$f(t) = e^{2t}\cosh 3t + \frac{1}{3}e^{2t}\sinh 3t.$$
> 4. Verify via partial fractions on $s^2-4s-5=(s-5)(s+1)$: cover-up gives $A=\frac{4}{6}=\frac{2}{3}$ and $B=\frac{-2}{-6}=\frac{1}{3}$, so $f(t)=\frac{2}{3}e^{5t}+\frac{1}{3}e^{-t}$. Expanding $\cosh 3t = \frac{e^{3t}+e^{-3t}}{2}$ and $\sinh 3t = \frac{e^{3t}-e^{-3t}}{2}$ gives $e^{2t}\big[(\frac{1}{2}+\frac{1}{6})e^{3t}+(\frac{1}{2}-\frac{1}{6})e^{-3t}\big] = \frac{2}{3}e^{5t}+\frac{1}{3}e^{-t}$—exact match!

## 6. Heaviside function and pulses (slide 13)

### Slide 13 · Pulses and piecewise functions
![[math501_lecture_03_math501_chapter_3_p013.jpg]]
- **Window pulse construction:** The difference $H(t-a) - H(t-b)$ ($0\le a < b$) equals $1$ on $[a,b)$ and $0$ everywhere else. Multiplying it by any formula $g(t)$ switches $g(t)$ on at $t=a$ and cleanly off at $t=b$.
- **Jump-coefficient shortcut:** Rather than expanding and collecting window pulses, write any piecewise function $f(t)$ directly as $f(t) = f_0(t)H(t) + \sum [f_{\text{new}}(t) - f_{\text{old}}(t)]H(t-t_k)$—the multiplier of $H(t-t_k)$ is simply the **jump** (new formula minus old formula) at switch time $t_k$.
- **Transform of a step:** Since $\mathcal L[H(t-c)] = \int_c^\infty e^{-st}\,dt = \dfrac{e^{-cs}}{s}$ ($s>0$), every delayed step adds an exponential factor $e^{-cs}$ in $s$.

> [!question]- Check (slide 13): Write $f(t)=2$ on $[0,3)$, $-1$ on $[3,5)$, $4$ for $t\ge 5$ using Heaviside steps and find $\mathcal L[f]$.
> 1. Compute the jump (new minus old) at each switch point:
>    - At $t=0$: turns on to $+2$;
>    - At $t=3$: jumps from $2$ to $-1$, change is $(-1) - 2 = -3$;
>    - At $t=5$: jumps from $-1$ to $4$, change is $4 - (-1) = +5$.
> 2. Assemble the Heaviside representation:
>    $$f(t) = 2H(t) - 3H(t-3) + 5H(t-5).$$
> 3. Transform term by term using $\mathcal L[H(t-c)] = \dfrac{e^{-cs}}{s}$ ($s>0$):
>    $$\mathcal L[f](s) = \frac{2}{s} - \frac{3e^{-3s}}{s} + \frac{5e^{-5s}}{s} \quad (s > 0).$$

## 7. Second shifting theorem (slides 14–15)

### Slide 14 · Time-delay shifting theorem
![[math501_lecture_03_math501_chapter_3_p014.jpg]]
- **Proof sketch (beyond slides):** Substituting $\tau = t - a$ into $\int_a^\infty e^{-st}f(t-a)\,dt$ turns $e^{-st}$ into $e^{-as}e^{-s\tau}$ and shifts the lower limit back to $0$, proving $\mathcal L[H(t-a)f(t-a)] = e^{-as}F(s)$ for $a\ge 0$.
- **Forward direction trap:** If the problem gives $H(t-a)g(t)$ (where $g$ is written in $t$, not $t-a$), you **must** rewrite $g(t) = g((t-a)+a)$ in terms of $(t-a)$ before applying the theorem (equivalently $\mathcal L[H(t-a)g(t)] = e^{-as}\mathcal L[g(t+a)]$).
- **Duality with first shifting:** First shift puts $e^{at}$ in $t$ and translates $s\to s-a$; second shift puts $e^{-as}$ in $s$ and translates $t\to t-a$ (turning on at $t=a$).

> [!warning] Watch out
> - Always shift the argument inside $f$: $\mathcal L^{-1}[e^{-as}F(s)]=H(t-a)f(t-a)$, **not** $H(t-a)f(t)$.
> - Slide 14 states "a real constant $a$", but the theorem requires **$a\ge 0$**.

> [!question]- Check (slide 14): Find (a) $\mathcal L[H(t-1)\,t^2]$ and (b) $\mathcal L^{-1}\!\left[\dfrac{6e^{-2s}}{s^2+3s+2}\right]$.
> - (a) Rewrite $t^2$ in powers of $(t-1)$ by setting $t = (t-1)+1$:
>   $$t^2 = \big((t-1) + 1\big)^2 = (t-1)^2 + 2(t-1) + 1.$$
>   Identify $f(\tau) = \tau^2 + 2\tau + 1$, whose transform is $F(s) = \dfrac{2}{s^3} + \dfrac{2}{s^2} + \dfrac{1}{s}$ ($s>0$). By the second shifting theorem ($a=1$):
>   $$\mathcal L[H(t-1)\,t^2] = e^{-s}\left(\frac{2}{s^3} + \frac{2}{s^2} + \frac{1}{s}\right) \quad (s > 0).$$
> - (b) Set aside $e^{-2s}$ and invert $F(s) = \dfrac{6}{s^2+3s+2} = \dfrac{6}{(s+1)(s+2)}$ via cover-up:
>   $$F(s) = \frac{6}{s+1} - \frac{6}{s+2} \implies f(t) = 6e^{-t} - 6e^{-2t}.$$
>   Restore $e^{-2s}$ by delaying $t \mapsto t-2$ and multiplying by $H(t-2)$:
>   $$\mathcal L^{-1}\!\left[\frac{6e^{-2s}}{s^2+3s+2}\right] = H(t-2)\big(6e^{-(t-2)} - 6e^{-2(t-2)}\big).$$

### Slide 15 · IVP with delayed step/pulse forcing
![[math501_lecture_03_math501_chapter_3_p015.jpg]]
- **Factor out exponentials first:** Never include $e^{-as}$ inside partial fractions! Pull every $e^{-as}$ outside its rational multiplier $F(s)$, decompose $F(s)$ **once**, invert it to $f(t)$, and apply the second shifting theorem to each delay $e^{-as}F(s)\leftrightarrow H(t-a)f(t-a)$.
- **Built-in physics sanity check:** For a second-order ODE with a step or finite-pulse forcing (which has finite jumps), the position $y(t)$ and velocity $y'(t)$ must remain **continuous** at every switch time $t=a$—only the acceleration $y''(t)$ jumps by the forcing jump! Checking $w(a)=0$ and $w'(a)=0$ on the delayed term verifies your inversion instantly.

> [!question]- Check (slide 15): Solve $y''+9y=18\,[H(t-2)-H(t-5)]$, $y(0)=0$, $y'(0)=3$, and check continuity at $t=2$.
> 1. Transform both sides:
>    $$(s^2 Y - 3) + 9Y = 18\,\frac{e^{-2s} - e^{-5s}}{s} \implies Y(s) = \frac{3}{s^2+9} + (e^{-2s} - e^{-5s})\frac{18}{s(s^2+9)}.$$
> 2. Invert the rational multiplier $F(s) = \dfrac{18}{s(s^2+9)}$ via partial fractions ($\dfrac{2}{s} - \dfrac{2s}{s^2+9}$):
>    $$f(t) = \mathcal L^{-1}\!\left[\frac{2}{s} - \frac{2s}{s^2+9}\right] = 2 - 2\cos 3t.$$
> 3. Invert $\dfrac{3}{s^2+9} \leftrightarrow \sin 3t$ and apply the second shifting theorem to $e^{-2s}F(s)$ and $-e^{-5s}F(s)$:
>    $$y(t) = \sin 3t + H(t-2)\big(2 - 2\cos(3t-6)\big) - H(t-5)\big(2 - 2\cos(3t-15)\big).$$
> 4. Continuity check at $t=2$: let $w(t)=2-2\cos(3t-6)$. Then $w(2)=2-2\cos 0=0$ and $w'(2)=6\sin 0=0$, while $w''(2)=18\cos 0=18$. Thus $y$ and $y'$ are continuous at $t=2$, and $y''$ jumps by $+18$, matching the forcing jump.

## 8. Convolution (slides 16–17)

### Slide 16 · Convolution definition and theorem
![[math501_lecture_03_math501_chapter_3_p016.jpg]]
- **Why convolution replaces pointwise products:** The Laplace transform of a product $f(t)g(t)$ is **not** $F(s)G(s)$. Instead, $F(s)G(s)$ is the transform of the **convolution** $(f*g)(t) = \int_0^t f(\tau)g(t-\tau)\,d\tau$, which is commutative ($f*g=g*f$) and associative.
- **Transform of an integral (beyond slides):** Setting $g\equiv 1$ gives $(f*1)(t)=\int_0^t f(\tau)\,d\tau \leftrightarrow \dfrac{F(s)}{s}$—dividing $F(s)$ by $s$ integrates $f(t)$ from $0$ to $t$, often bypassing partial fractions completely.
- **Direct check of slide 16's example:** $(u_2*\sin)(t) = \int_0^t \sin(t-\tau)H(\tau-2)\,d\tau$ is $0$ for $t<2$, and for $t\ge 2$ equals $\int_2^t \sin(t-\tau)\,d\tau = \big[\cos(t-\tau)\big]_2^t = 1 - \cos(t-2)$.

> [!warning] Watch out
> $\mathcal L[fg]\neq F\,G$: e.g. $\mathcal L[1\cdot 1]=\dfrac1s\neq \dfrac{1}{s^2}$.

> [!question]- Check (slide 16): Compute $t*e^{-t}$ directly from the integral and verify with the convolution theorem.
> 1. Direct convolution integral (putting $t-\tau$ in the polynomial so integration by parts is simple):
>    $$(t * e^{-t})(t) = \int_0^t (t-\tau)e^{-\tau}\,d\tau.$$
> 2. Integrate by parts ($u=t-\tau$, $dv=e^{-\tau}\,d\tau \implies du=-d\tau$, $v=-e^{-\tau}$):
>    $$\left[-(t-\tau)e^{-\tau}\right]_0^t - \int_0^t e^{-\tau}\,d\tau = \big(0 - (-t)\big) + \left[e^{-\tau}\right]_0^t = t + e^{-t} - 1.$$
> 3. Verify via the convolution theorem: $\mathcal L[t]\cdot\mathcal L[e^{-t}] = \dfrac{1}{s^2(s+1)} = -\dfrac{1}{s} + \dfrac{1}{s^2} + \dfrac{1}{s+1}$, whose inverse transform is $-1 + t + e^{-t}$—an exact match (and distinct from the pointwise product $te^{-t}$).

### Slide 17 · Inverse Laplace via convolution
![[math501_lecture_03_math501_chapter_3_p017.jpg]]
- **When convolution beats partial fractions:** Whenever $H(s) = F(s)G(s)$ factors into two transforms already in Table 3.1—especially repeated irreducible quadratics like $\dfrac{1}{(s^2+\omega^2)^2}$ where partial fractions cannot split the denominator further—convolution inverts $H(s)$ directly as $\int_0^t f(t-\tau)g(\tau)\,d\tau$.
- **Exploit commutativity $f*g = g*f$:** Always place the simpler function (e.g. an exponential $e^{-a(t-\tau)} = e^{-at}e^{a\tau}$ that pulls $e^{-at}$ outside the $\tau$-integral, or a polynomial $t-\tau$) into the $(t-\tau)$ slot to minimize algebra.
- **Trig-product trick:** When convolving two sines or cosines (as in the slide 17 exercise below), apply a product-to-sum identity ($\sin A\sin B = \tfrac12[\cos(A-B)-\cos(A+B)]$) before integrating with respect to $\tau$.

> [!question]- Exercise (slide 17): Use the Convolution Theorem to find $\mathcal{L}^{-1}\!\left[\dfrac{1}{(s^2+1)^2}\right]$.
> 1. Factor $\dfrac{1}{(s^2+1)^2} = F(s)G(s)$ with $F(s) = G(s) = \dfrac{1}{s^2+1}$, so $f(t) = g(t) = \sin t$.
> 2. By the Convolution Theorem:
>    $$\mathcal{L}^{-1}\!\left[\frac{1}{(s^2+1)^2}\right] = (\sin * \sin)(t) = \int_0^t \sin(t-\tau)\sin\tau\,d\tau.$$
> 3. Apply the product-to-sum identity $\sin A\sin B = \dfrac{1}{2}\big[\cos(A-B) - \cos(A+B)\big]$ with $A=t-\tau$, $B=\tau$:
>    $$\sin(t-\tau)\sin\tau = \frac{1}{2}\big[\cos(t - 2\tau) - \cos t\big].$$
> 4. Integrate with respect to $\tau$ (treating $t$ as a constant):
>    $$\frac{1}{2}\int_0^t \big[\cos(t-2\tau) - \cos t\big]\,d\tau = \frac{1}{2}\left[-\frac{1}{2}\sin(t-2\tau) - \tau\cos t\right]_{\tau=0}^{\tau=t}.$$
> 5. Evaluate at $\tau=t$ and $\tau=0$ (using $\sin(-t)=-\sin t$):
>    $$\frac{1}{2}\left[\left(\frac{1}{2}\sin t - t\cos t\right) - \left(-\frac{1}{2}\sin t\right)\right] = \frac{1}{2}(\sin t - t\cos t).$$

> [!question]- Check (slide 17): Use convolution to find $\mathcal L^{-1}\!\left[\dfrac{s}{(s+1)(s^2+1)}\right]$.
> 1. Factor as $\dfrac{1}{s+1}\cdot\dfrac{s}{s^2+1} \leftrightarrow e^{-t} * \cos t$. Put $e^{-(t-\tau)} = e^{-t}e^\tau$ in the shifted slot so $e^{-t}$ pulls out:
>    $$(e^{-t} * \cos t)(t) = \int_0^t e^{-(t-\tau)}\cos\tau\,d\tau = e^{-t}\int_0^t e^\tau\cos\tau\,d\tau.$$
> 2. Let $K = \int_0^t e^\tau\cos\tau\,d\tau$ and integrate by parts twice:
>    $$K = \big[e^\tau\cos\tau\big]_0^t + \int_0^t e^\tau\sin\tau\,d\tau = (e^t\cos t - 1) + \big[e^\tau\sin\tau\big]_0^t - K = e^t(\cos t + \sin t) - 1 - K.$$
> 3. Solve for $K$: $2K = e^t(\cos t + \sin t) - 1 \implies K = \dfrac{1}{2}\big(e^t(\cos t + \sin t) - 1\big)$.
> 4. Multiply by $e^{-t}$:
>    $$\mathcal L^{-1}\!\left[\frac{s}{(s+1)(s^2+1)}\right] = \frac{1}{2}\big(\cos t + \sin t - e^{-t}\big).$$

## 9. Dirac delta function (slides 18–20)

### Slide 18 · Convolution IVP and Dirac delta
![[math501_lecture_03_math501_chapter_3_p018.jpg]]
- **Universal forcing formula (top of slide 18):** For any zero-IC linear ODE $ay''+by'+cy=f(t)$ ($y(0)=y'(0)=0$), $Y(s) = F(s)\cdot H(s)$ where $H(s)=\dfrac{1}{as^2+bs+c}$ is the **transfer function** and $h(t)=\mathcal L^{-1}[H(s)]$ is the **impulse response**. Convolution then gives $y(t)=(f*h)(t)$ for *any* forcing $f(t)$ in one stroke.
- **Why $\mathcal L[\delta(t-a)]=e^{-as}$ (beyond slides):** Model the unit impulse at $t=a$ as the narrow unit-area pulse $\delta_\epsilon(t-a)=\tfrac{1}{\epsilon}[H(t-a)-H(t-a-\epsilon)]$. Its transform is $e^{-as}\dfrac{1-e^{-\epsilon s}}{\epsilon s}$, which approaches $e^{-as}\cdot 1 = e^{-as}$ as $\epsilon\to 0^+$ (by L'Hôpital's rule).

> [!warning] Watch out
> $\mathcal L[\delta(t)]=1$, whereas $\mathcal L[1]=\dfrac1s$.

> [!question]- Check (slide 18): Solve $y''+4y=f(t)$, $y(0)=y'(0)=0$ as a convolution, then test $f(t)=4$.
> 1. Transform with zero initial conditions:
>    $$(s^2 + 4)Y = F(s) \implies Y(s) = F(s)\cdot\frac{1}{s^2+4}.$$
> 2. Invert the transfer function: $\mathcal L^{-1}\!\left[\dfrac{1}{s^2+4}\right] = \dfrac{1}{2}\sin 2t$.
> 3. Apply the Convolution Theorem:
>    $$y(t) = \frac{1}{2}\int_0^t f(\tau)\sin\big(2(t-\tau)\big)\,d\tau.$$
> 4. Test $f(t) = 4$:
>    $$y(t) = 2\int_0^t \sin\big(2(t-\tau)\big)\,d\tau = 2\left[\frac{1}{2}\cos\big(2(t-\tau)\big)\right]_{\tau=0}^{\tau=t} = \cos 0 - \cos 2t = 1 - \cos 2t.$$
>    Check: $y(0)=0$, $y'(0)=2\sin 0=0$, and $y''+4y = 4\cos 2t + 4(1-\cos 2t) = 4$. Verified!

### Slide 19 · Filtering property and impulse response
![[math501_lecture_03_math501_chapter_3_p019.jpg]]
- **Sifting/filtering intuition:** Integrating $f(t)\delta(t-a)$ over an interval containing $a$ concentrates all unit weight at the single instant $t=a$, simply plucking out the value $f(a)$ (provided $f$ is continuous at $a$; if $a$ lies outside the integration interval, the integral is $0$).
- **Physical effect of an impulse $c\,\delta(t-a)$:** An impulse represents an instantaneous hammer blow of total momentum $c$ at $t=a$. In a 1st-order ODE ($y'+py=c\,\delta(t-a)$), $y$ itself jumps by $+c$ at $t=a$; in a 2nd-order ODE ($y''+ay'+by=c\,\delta(t-a)$), position $y$ stays continuous while velocity $y'$ jumps instantaneously by $+c$.

> [!question]- Check (slide 19): (a) Evaluate $\int_0^\infty e^{-2t}\cos t\,\delta(t-\pi)\,dt$. (b) Solve $y'+2y=5\delta(t-2)$, $y(0)=3$; what happens at $t=2$?
> - (a) Since $a = \pi \in (0,\infty)$ and $f(t)=e^{-2t}\cos t$ is continuous at $\pi$, the filtering property picks out $f(\pi)$:
>   $$\int_0^\infty e^{-2t}\cos t\,\delta(t-\pi)\,dt = e^{-2\pi}\cos\pi = -e^{-2\pi}.$$
> - (b) Transform $y' + 2y = 5\delta(t-2)$ using $\mathcal L[\delta(t-2)] = e^{-2s}$:
>   1. $(sY - 3) + 2Y = 5e^{-2s} \implies (s+2)Y = 3 + 5e^{-2s} \implies Y(s) = \dfrac{3}{s+2} + \dfrac{5e^{-2s}}{s+2}$.
>   2. Invert using Table 3.1 and the second shifting theorem:
>      $$y(t) = 3e^{-2t} + 5H(t-2)e^{-2(t-2)}.$$
>   3. At $t = 2$, $y(2^-) = 3e^{-4}$ and $y(2^+) = 3e^{-4} + 5$, so **$y(t)$ jumps upward by $+5$** while remaining smooth elsewhere.

### Slide 20 · Second-order impulse IVP (both shifts)
![[math501_lecture_03_math501_chapter_3_p020.jpg]]
- **Combining both shifting theorems cleanly:** When a term contains *both* a frequency shift $(s-a)$ and a delay exponential $e^{-bs}$ (e.g. $\dfrac{e^{-bs}}{(s-a)^2+c^2}$), always execute the two shifts in the same safe order:
  1. Set aside $e^{-bs}$ and invert the shifted rational function $F(s-a) \leftrightarrow e^{at}f(t)$ via the **first** shifting theorem.
  2. Restore $e^{-bs}$ via the **second** shifting theorem by replacing **every** $t$ (both inside $e^{at}$ and inside $f(t)$!) with $(t-b)$ and multiplying by $H(t-b)$.
- **Sanity check:** For $y''+ay'+by=c\,\delta(t-b)$, confirm the delayed piece vanishes at $t=b$ ($y$ continuous) and its derivative at $t=b^+$ equals $c$ (velocity jump $= c$).

> [!question]- Check (slide 20): Solve $y''+6y'+9y=2\delta(t-1)$, $y(0)=0$, $y'(0)=1$.
> 1. Transform both sides ($y(0)=0, y'(0)=1$, $\mathcal L[\delta(t-1)]=e^{-s}$):
>    $$(s^2 Y - 1) + 6(sY) + 9Y = 2e^{-s} \implies (s+3)^2 Y = 1 + 2e^{-s}.$$
> 2. Solve for $Y(s)$:
>    $$Y(s) = \frac{1}{(s+3)^2} + 2e^{-s}\cdot\frac{1}{(s+3)^2}.$$
> 3. First shifting theorem on $\dfrac{1}{(s+3)^2}$ ($a=-3$, since $\mathcal L[t]=1/s^2$): $f(t) = te^{-3t}$.
> 4. Apply the second shifting theorem ($b=1$) to $2e^{-s}\cdot\dfrac{1}{(s+3)^2}$, replacing every $t$ by $(t-1)$:
>    $$y(t) = te^{-3t} + 2H(t-1)(t-1)e^{-3(t-1)}.$$
>    *(Check at $t=1$: the delayed term is $0$ at $t=1$ so $y$ is continuous, and its derivative at $t=1^+$ is $+2$, matching the impulse $2\delta(t-1)$.)*

## 10. Systems of ODEs (slides 21–22)

### Slide 21 · Transforming a linear ODE system
![[math501_lecture_03_math501_chapter_3_p021.jpg]]
- **Coupled ODEs become a $2\times 2$ algebraic system:** Applying $\mathcal L$ to each equation in a constant-coefficient system replaces every $x', x'', y', y''$ by polynomials in $s$ times $X(s)=\mathcal L[x]$ and $Y(s)=\mathcal L[y]$, incorporating all initial values at $t=0$ immediately.
- **Standard workflow:** Group all $X(s)$ and $Y(s)$ terms on the left and all initial-value/forcing terms on the right, then solve the resulting $2\times 2$ linear algebraic system for $X(s)$ and $Y(s)$ via elimination or Cramer's rule—even when equations mix first and second derivatives (like slide 21's coupled $x''$ and $y'$ system).
- **Determinant check:** The $2\times 2$ system determinant $\Delta(s)$ automatically produces the exact system characteristic polynomial in the denominators of $X(s)$ and $Y(s)$.

> [!question]- Check (slide 21): Set up and solve for $X(s), Y(s)$ in $x'=x+2y$, $y'=2x+y$, $x(0)=2$, $y(0)=0$.
> 1. Transform both equations using $\mathcal L[x']=sX-2$ and $\mathcal L[y']=sY-0$:
>    $$sX - 2 = X + 2Y \implies (s-1)X - 2Y = 2,$$
>    $$sY = 2X + Y \implies -2X + (s-1)Y = 0.$$
> 2. From the second equation, $X = \dfrac{s-1}{2}Y$. Substitute into the first equation:
>    $$\frac{(s-1)^2}{2}Y - 2Y = 2 \implies \big((s-1)^2 - 4\big)Y = 4 \implies (s-3)(s+1)Y = 4.$$
> 3. Solve for $Y(s)$ and $X(s)$ and apply cover-up partial fractions:
>    $$Y(s) = \frac{4}{(s-3)(s+1)} = \frac{1}{s-3} - \frac{1}{s+1},$$
>    $$X(s) = \frac{s-1}{2}Y(s) = \frac{2(s-1)}{(s-3)(s+1)} = \frac{1}{s-3} + \frac{1}{s+1}.$$
> 4. Invert term by term:
>    $$x(t) = e^{3t} + e^{-t}, \qquad y(t) = e^{3t} - e^{-t}.$$

### Slide 22 · Partial fractions and inversion of the system
![[math501_lecture_03_math501_chapter_3_p022.jpg]]
- **Save half the algebra after finding one variable:** Once you invert the simpler transform (say $y(t)$ from $Y(s)$), check whether one of the original ODEs expresses $x(t)$ or $x'(t)$ directly in terms of $y(t)$ and $y'(t)$—that often recovers $x(t)$ in two lines instead of running a second full partial-fraction decomposition!
- **Cross-verification:** Even when you invert both $X(s)$ and $Y(s)$ independently (as on slide 22), always plug $x(t), y(t)$ into both the initial conditions and the simpler coupling ODE to catch any sign or residue slip.

> [!question]- Check (slide 22): Verify the slide's $x=-\tfrac72-3t+\tfrac16e^{-2t}+\tfrac{10}{3}e^t$, $y=-1+\tfrac13e^{-2t}+\tfrac23e^t$ in $x(0),x'(0),y(0)$ and $2y'-x'+3y=0$.
> 1. Compute $x'$ and $y'$:
>    $$x'(t) = -3 - \frac{1}{3}e^{-2t} + \frac{10}{3}e^t, \qquad y'(t) = -\frac{2}{3}e^{-2t} + \frac{2}{3}e^t.$$
> 2. Verify the three initial conditions at $t=0$:
>    - $x(0) = -\dfrac{7}{2} + \dfrac{1}{6} + \dfrac{10}{3} = \dfrac{-21 + 1 + 20}{6} = 0$;
>    - $x'(0) = -3 - \dfrac{1}{3} + \dfrac{10}{3} = -3 + 3 = 0$;
>    - $y(0) = -1 + \dfrac{1}{3} + \dfrac{2}{3} = 0$.
> 3. Substitute into $2y' - x' + 3y$ and group by basis function:
>    - Constant: $0 - (-3) + 3(-1) = 3 - 3 = 0$;
>    - $e^{-2t}$: $2\!\left(-\dfrac{2}{3}\right) - \left(-\dfrac{1}{3}\right) + 3\!\left(\dfrac{1}{3}\right) = -\dfrac{4}{3} + \dfrac{1}{3} + 1 = 0$;
>    - $e^t$: $2\!\left(\dfrac{2}{3}\right) - \dfrac{10}{3} + 3\!\left(\dfrac{2}{3}\right) = \dfrac{4 - 10 + 6}{3} = 0$.
>    All conditions hold identically—**verified**.

## Key formulas and terms
| $f(t)$ | $F(s)$ |
|---|---|
| $1$ | $\dfrac1s$, $s>0$ |
| $t^n$ | $\dfrac{n!}{s^{n+1}}$, $s>0$ |
| $e^{at}$ | $\dfrac{1}{s-a}$, $s>a$ |
| $\sin at$, $\cos at$ | $\dfrac{a}{s^2+a^2}$, $\dfrac{s}{s^2+a^2}$ |
| $\sinh at$, $\cosh at$ | $\dfrac{a}{s^2-a^2}$, $\dfrac{s}{s^2-a^2}$ |
| $e^{at}\sin bt$, $e^{at}\cos bt$ | $\dfrac{b}{(s-a)^2+b^2}$, $\dfrac{s-a}{(s-a)^2+b^2}$ |
| $t^nf(t)$ | $(-1)^nF^{(n)}(s)$ |
| $f(t)/t$ | $\int_s^\infty F(u)\,du$ |
| $f'(t)$, $f''(t)$ | $sF-f(0)$, $s^2F-sf(0)-f'(0)$ |
| $e^{at}f(t)$ | $F(s-a)$ |
| $H(t-a)f(t-a)$ | $e^{-as}F(s)$ ($a\ge 0$) |
| $H(t-c)$ | $\dfrac{e^{-cs}}{s}$ |
| $(f*g)(t)$ | $F(s)G(s)$ |
| $\delta(t-a)$ | $e^{-as}$ |

## Check yourself
> [!question]- 1. Find $\mathcal L[\sin 2t+t\sinh 2t]$.
> 1. By linearity: $\mathcal L[\sin 2t] + \mathcal L[t\sinh 2t]$.
> 2. From Table 3.1, $\mathcal L[\sin 2t] = \dfrac{2}{s^2+4}$ ($s>0$), and $\mathcal L[\sinh 2t] = \dfrac{2}{s^2-4}$ ($s>2$).
> 3. Apply $\mathcal L[tg(t)] = -G'(s)$:
>    $$\mathcal L[t\sinh 2t] = -\frac{d}{ds}\!\left(\frac{2}{s^2-4}\right) = \frac{4s}{(s^2-4)^2} \quad (s > 2).$$
> - **Answer:** $\dfrac{2}{s^2+4} + \dfrac{4s}{(s^2-4)^2}$ ($s > 2$).

> [!question]- 2. Evaluate $\mathcal L^{-1}\!\left[\dfrac{s+7}{(s+1)(s-3)}\right]$.
> 1. Set up partial fractions: $\dfrac{s+7}{(s+1)(s-3)} = \dfrac{A}{s+1} + \dfrac{B}{s-3}$.
> 2. Cover-up at $s=-1$ and $s=3$:
>    $$A = \frac{-1+7}{-1-3} = \frac{6}{-4} = -\frac{3}{2}, \qquad B = \frac{3+7}{3+1} = \frac{10}{4} = \frac{5}{2}.$$
> 3. Invert term by term:
> - **Answer:** $-\dfrac{3}{2}e^{-t} + \dfrac{5}{2}e^{3t}$.

> [!question]- 3. Solve $y''+4y'+3y=e^t$, $y(0)=0$, $y'(0)=2$.
> 1. Transform: $(s^2Y - 2) + 4sY + 3Y = \dfrac{1}{s-1} \implies (s+1)(s+3)Y = 2 + \dfrac{1}{s-1} = \dfrac{2s-1}{s-1}$.
> 2. Cover-up on $Y = \dfrac{2s-1}{(s-1)(s+1)(s+3)}$:
>    - $s=1$: $A = \dfrac{1}{(2)(4)} = \dfrac{1}{8}$;
>    - $s=-1$: $B = \dfrac{-3}{(-2)(2)} = \dfrac{3}{4}$;
>    - $s=-3$: $C = \dfrac{-7}{(-4)(-2)} = -\dfrac{7}{8}$.
> 3. Invert term by term:
> - **Answer:** $y(t) = \dfrac{1}{8}e^t + \dfrac{3}{4}e^{-t} - \dfrac{7}{8}e^{-3t}$.

> [!question]- 4. Find $\mathcal L^{-1}\!\left[\dfrac{2s+3}{s^2+4s+13}\right]$.
> 1. Complete the square: $s^2 + 4s + 13 = (s+2)^2 + 9 = (s+2)^2 + 3^2$.
> 2. Align the numerator to $(s+2)$: $2s + 3 = 2(s+2) - 1$, so
>    $$\frac{2s+3}{(s+2)^2 + 9} = 2\cdot\frac{s+2}{(s+2)^2 + 3^2} - \frac{1}{3}\cdot\frac{3}{(s+2)^2 + 3^2}.$$
> 3. Invert via the first shifting theorem ($a=-2$):
> - **Answer:** $2e^{-2t}\cos 3t - \dfrac{1}{3}e^{-2t}\sin 3t$.

> [!question]- 5. Use convolution to find $\mathcal L^{-1}\!\left[\dfrac{1}{(s^2+1)^2}\right]$.
> 1. Write $\dfrac{1}{(s^2+1)^2} = \dfrac{1}{s^2+1}\cdot\dfrac{1}{s^2+1} \leftrightarrow \sin t * \sin t = \int_0^t \sin(t-\tau)\sin\tau\,d\tau$.
> 2. Use $\sin(t-\tau)\sin\tau = \dfrac{1}{2}\big[\cos(t-2\tau) - \cos t\big]$:
>    $$\frac{1}{2}\int_0^t \big[\cos(t-2\tau) - \cos t\big]\,d\tau = \frac{1}{2}\left[-\frac{1}{2}\sin(t-2\tau) - \tau\cos t\right]_0^t.$$
> 3. Evaluate bounds: $\dfrac{1}{2}\left[\left(\tfrac12\sin t - t\cos t\right) - \left(-\tfrac12\sin t\right)\right]$.
> - **Answer:** $\dfrac{1}{2}(\sin t - t\cos t)$.

> [!question]- 6. Solve $y''+y=\delta(t-\pi)$, $y(0)=y'(0)=0$.
> 1. Transform with zero initial conditions and $\mathcal L[\delta(t-\pi)]=e^{-\pi s}$:
>    $$(s^2 + 1)Y = e^{-\pi s} \implies Y(s) = e^{-\pi s}\cdot\frac{1}{s^2+1}.$$
> 2. Since $\mathcal L^{-1}\!\left[\dfrac{1}{s^2+1}\right] = \sin t$, apply the second shifting theorem ($a=\pi$):
>    $$y(t) = H(t-\pi)\sin(t-\pi).$$
> 3. Simplify using $\sin(t-\pi) = -\sin t$:
> - **Answer:** $y(t) = -H(t-\pi)\sin t$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L02 - Higher order linear ODEs]]. Next: [[MATH501 L04 - Series solutions of ODEs]]
- Full step-by-step notes (PDF): [MATH501_Lecture_03_Laplace_Transform.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_03/MATH501_Lecture_03_Laplace_Transform.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_03/MATH501_Lecture_03_Laplace_Transform.pdf`
- Original chapter notes (PDF): [Math501 Chapter 3.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_03/Math501%20Chapter%203.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_03/Math501 Chapter 3.pdf`
- Quiz: [[MATH501 L03 - The Laplace transform - quiz]]

Slides not embedded: none.
