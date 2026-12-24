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
- Always evaluate $\int_0^\infty$ as $\lim_{R\to\infty}\int_0^R$ and state the domain of $s$ where the limit exists.
- A function supported on a finite interval $[0,T]$ needs no $R\to\infty$ limit, so its transform exists for **all** real $s$.

> [!question]- Check (slide 1): Find $\mathcal L[f]$ from the definition for $f(t)=5$ on $[0,2)$ and $0$ for $t\ge 2$. For which $s$ does it exist?
> $\int_0^2 5e^{-st}\,dt=\dfrac{5(1-e^{-2s})}{s}$ for $s\neq 0$, and $10$ for $s=0$ (matching the limit as $s\to 0$). Exists for **all** $s\in\mathbb R$ (finite support, unlike $\mathcal L[1]=1/s$ which needs $s>0$).

### Slide 2 · $\mathcal L[e^{at}]$ and setup for $\mathcal L[\sin at]$
![[math501_lecture_03_math501_chapter_3_p002.jpg]]
- Three cases in $\int_0^R e^{-(s-a)t}\,dt$: $s=a$ gives $R\to\infty$ (diverges); $s<a$ makes $-(s-a)R>0$ grow unboundedly; only $s>a$ sends $e^{-(s-a)R}\to 0$, giving $\dfrac{1}{s-a}$.
- $s$ may be negative whenever $a<0$ (the domain condition is $s>a$, not $s>0$).

> [!warning] Slide error
> Under "If $s>a$", slide 2 prints $-\dfrac1s e^{-(s-a)R}-\dfrac{1}{a-s}$. The first coefficient should be $\dfrac{1}{a-s}$ (not $-\dfrac1s$), matching the line above. The limit is unaffected: $\dfrac{1}{s-a}$.

> [!question]- Check (slide 2): Find $\mathcal L[e^{-3t}]$ from the definition and its domain. Is $s=-2$ allowed?
> $\lim_{R\to\infty}\int_0^R e^{-(s+3)t}\,dt=\lim_{R\to\infty}\left[-\dfrac{e^{-(s+3)t}}{s+3}\right]_0^R=\dfrac{1}{s+3}$ for $s>-3$ (diverges for $s\le -3$).
> Yes, $s=-2>-3$ is allowed: directly $\int_0^\infty e^{2t}e^{-3t}\,dt=\int_0^\infty e^{-t}\,dt=1$, matching $\dfrac{1}{-2+3}=1$.

### Slide 3 · $\mathcal L[\sin at]$ and piecewise exercises
![[math501_lecture_03_math501_chapter_3_p003.jpg]]
- Integrating by parts twice loops back to the original integral $I$ ($I=\tfrac1s-\tfrac{a^2}{s^2}I+\text{boundary terms}$); solve algebraically for $I$, then for $s>0$ squeeze $\lvert e^{-sR}\cos aR\rvert\le e^{-sR}\to 0$ (and $\sin aR$).

> [!question]- Check (slide 3): Solve exercise c): $f(t)=0$ on $[0,1)$, $f(t)=t$ for $t\ge 1$, from the definition.
> Start the integral at $t=1$ and integrate by parts ($u=t$, $dv=e^{-st}\,dt$, $v=-e^{-st}/s$):
> $\int_1^R te^{-st}\,dt=\left[-\dfrac{te^{-st}}{s}\right]_1^R+\dfrac1s\int_1^R e^{-st}\,dt=-\dfrac{Re^{-sR}}{s}+\dfrac{e^{-s}}{s}-\dfrac{e^{-sR}}{s^2}+\dfrac{e^{-s}}{s^2}$.
> For $s>0$, $Re^{-sR}\to 0$ and $e^{-sR}\to 0$, giving $\mathcal L[f]=e^{-s}\left(\dfrac1s+\dfrac{1}{s^2}\right)$ (diverges for $s\le 0$).

## 2. Existence, linearity, table, multiplying and dividing by $t$ (slides 4–6)

### Slide 4 · Existence theorem and linearity
![[math501_lecture_03_math501_chapter_3_p004.jpg]]
- **Piecewise continuous** allows finitely many finite jumps, not blow-ups like $1/t$ at $0$.
- **Exponential order** ($\lvert f(t)\rvert\le Me^{kt}$ for $t\ge T$) forces $\lvert e^{-st}f(t)\rvert\le Me^{-(s-k)t}$, whose tail integral is $\le M/(s-k)<\infty$ for $s>k$.
- Why $e^{t^2}$ has no transform: for any $k,M$, $e^{t^2}/(Me^{kt})=e^{t(t-k)}/M\to\infty$, and $e^{-st}e^{t^2}=e^{t(t-s)}\ge 1$ for all $t\ge s$, so the integral diverges for every $s$.

> [!question]- Check (slide 4): (a) Why does $1/t$ have no Laplace transform? (b) Use linearity to derive $\mathcal L[\cosh 3t]$ and explain its domain.
> (a) Near $0$, $\int_\epsilon^1 \frac{e^{-st}}{t}\,dt\ge e^{-\max(s,0)}\ln(1/\epsilon)\to\infty$ as $\epsilon\to 0^+$: fails piecewise continuity at $t=0$ (even though $1/t\le 1$ for $t\ge 1$).
> (b) $\cosh 3t=\tfrac12(e^{3t}+e^{-3t})\implies \tfrac12\left(\dfrac{1}{s-3}+\dfrac{1}{s+3}\right)=\dfrac{s}{s^2-9}$. Both $s>3$ and $s>-3$ must hold simultaneously, so $s>3$.

### Slide 5 · Table 3.1 of Laplace transforms
![[math501_lecture_03_math501_chapter_3_p005.jpg]]
- Memorise the factorial $n!$ in $\mathcal L[t^n]=\dfrac{n!}{s^{n+1}}$ and the sign difference between trig ($s^2+a^2$) and hyperbolic ($s^2-a^2$).

> [!question]- Check (slide 5): Use Table 3.1 for (a) $\mathcal L[t^3e^{-2t}]$, (b) $\mathcal L[e^{4t}-e^{-t}]$, (c) $\mathcal L[t\cos 2t]$, with domains.
> (a) $\dfrac{6}{(s+2)^4}$ ($s>-2$). (b) $\dfrac{5}{(s-4)(s+1)}$ ($s>4$). (c) $\dfrac{s^2-4}{(s^2+4)^2}$ ($s>0$).

### Slide 6 · Multiplication by $t^n$ and division by $t$
![[math501_lecture_03_math501_chapter_3_p006.jpg]]
- **Why these rules work (beyond slides):** differentiating $F(s)=\int_0^\infty e^{-st}f(t)\,dt$ in $s$ brings down $-t$, giving $\mathcal L[t^nf]=(-1)^nF^{(n)}(s)$; integrating $\int_s^\infty F(u)\,du$ inserts $\int_s^\infty e^{-ut}\,du=\dfrac{e^{-st}}{t}$, giving $\mathcal L[f(t)/t]$.
- Always verify $\lim_{t\to 0}f(t)/t$ exists before applying division by $t$.

> [!question]- Check (slide 6): Find (a) $\mathcal L[t^2\sin t]$ and (b) $\mathcal L\!\left[\dfrac{e^{-2t}-e^{-5t}}{t}\right]$.
> (a) $F(s)=\dfrac{1}{s^2+1}$, $F'=\dfrac{-2s}{(s^2+1)^2}$, $F''=\dfrac{6s^2-2}{(s^2+1)^3}\implies (-1)^2F''=\dfrac{6s^2-2}{(s^2+1)^3}$ ($s>0$).
> (b) Limit at $0$ is $3$ (L'Hôpital). $\int_s^\infty\left(\dfrac{1}{u+2}-\dfrac{1}{u+5}\right)du=\left[\ln\dfrac{u+2}{u+5}\right]_s^\infty=\ln\dfrac{s+5}{s+2}$ ($s>-2$).

## 3. The inverse Laplace transform (slide 7)

### Slide 7 · Inverse transform and partial fractions
![[math501_lecture_03_math501_chapter_3_p007.jpg]]
- Top of slide 7 finishes $\mathcal L[\sin t/t]=\tfrac\pi2-\arctan s$.
- Invert by splitting into simple fractions and matching numerator constants to Table 3.1 (e.g. $7/s^4=\tfrac76\cdot 6/s^4$). For distinct linear factors, cover-up gives each residue directly by evaluating the remaining fraction at the root.

> [!question]- Check (slide 7): Find (a) $\mathcal L^{-1}\!\left[\dfrac{7}{s^4}+\dfrac{3s-8}{s^2+16}\right]$ and (b) $\mathcal L^{-1}\!\left[\dfrac{s+6}{s(s+2)(s+3)}\right]$.
> (a) Adjust constants to Table 3.1: $\tfrac76\cdot\dfrac{6}{s^4}+3\cdot\dfrac{s}{s^2+4^2}-2\cdot\dfrac{4}{s^2+4^2}\implies \dfrac76 t^3+3\cos 4t-2\sin 4t$.
> (b) Cover-up at $s=0,-2,-3$ gives $A=\dfrac{6}{6}=1$, $B=\dfrac{4}{-2}=-2$, $C=\dfrac{3}{3}=1$: $\dfrac{1}{s}-\dfrac{2}{s+2}+\dfrac{1}{s+3}\implies 1-2e^{-2t}+e^{-3t}$.

## 4. Solving initial value problems (slides 8–10)

### Slide 8 · Transforms of derivatives and first-order IVP
![[math501_lecture_03_math501_chapter_3_p008.jpg]]
- **Derivation by parts:** $\int_0^R e^{-st}f'(t)\,dt=\big[e^{-st}f(t)\big]_0^R+s\int_0^R e^{-st}f(t)\,dt$; exponential order kills $e^{-sR}f(R)\to 0$ for $s>k$, leaving $\mathcal L[f']=sF-f(0)$. Applying it twice gives $\mathcal L[f'']=s(sF-f(0))-f'(0)=s^2F-sf(0)-f'(0)$.
- Initial conditions enter immediately—no arbitrary constants remain at the end.

> [!warning] Watch out
> Do not drop $-sy(0)-y'(0)$ in $\mathcal L[y'']$; they vanish only when $y(0)=y'(0)=0$.

> [!question]- Check (slide 8): Solve $y'+4y=8$, $y(0)=5$ using the Laplace transform.
> Transform: $(sY-5)+4Y=\dfrac8s\implies (s+4)Y=\dfrac{5s+8}{s}\implies Y=\dfrac{5s+8}{s(s+4)}$.
> Partial fractions ($s=0\implies A=2$; $s=-4\implies B=3$): $Y=\dfrac2s+\dfrac{3}{s+4}\implies y=2+3e^{-4t}$ ($t\ge 0$).

### Slide 9 · Second-order IVPs via Laplace transform
![[math501_lecture_03_math501_chapter_3_p009.jpg]]
- Keep the initial-value fraction separate from the forcing fraction whenever it cancels a factor right away—this shrinks the partial-fraction system.

> [!question]- Check (slide 9): Solve $y''+3y'+2y=4t$, $y(0)=1$, $y'(0)=-1$.
> $(s^2Y-s+1)+3(sY-1)+2Y=\dfrac{4}{s^2}\implies (s+1)(s+2)Y=s+2+\dfrac{4}{s^2}\implies Y=\dfrac{1}{s+1}+\dfrac{4}{s^2(s+1)(s+2)}$.
> Decompose $\dfrac{4}{s^2(s+1)(s+2)}=\dfrac As+\dfrac{B}{s^2}+\dfrac{C}{s+1}+\dfrac{D}{s+2}$: $B=2$, $C=4$, $D=-1$, and $A+C+D=0\implies A=-3$.
> Combine: $Y=-\dfrac3s+\dfrac{2}{s^2}+\dfrac{5}{s+1}-\dfrac{1}{s+2}\implies y=-3+2t+5e^{-t}-e^{-2t}$.

### Slide 10 · Repeated-pole and quadratic-factor IVPs
![[math501_lecture_03_math501_chapter_3_p010.jpg]]
- A repeated factor $(s-a)^2$ needs **both** $\dfrac{B}{s-a}$ and $\dfrac{C}{(s-a)^2}$; an irreducible quadratic $s^2+\omega^2$ needs a linear numerator $\dfrac{Cs+D}{s^2+\omega^2}$.

> [!question]- Check (slide 10): Solve (a) $y''+2y'+y=4e^t$, $y(0)=1$, $y'(0)=0$ and (b) $y''+4y=8t$, $y(0)=3$, $y'(0)=0$.
> (a) $(s+1)^2Y=s+2+\dfrac{4}{s-1}=\dfrac{s^2+s+2}{s-1}\implies Y=\dfrac{A}{s-1}+\dfrac{B}{s+1}+\dfrac{C}{(s+1)^2}$ gives $A=1,B=0,C=-1\implies y=e^t-te^{-t}$.
> (b) $Y=\dfrac{3s}{s^2+4}+\dfrac{8}{s^2(s^2+4)}=\dfrac{3s}{s^2+4}+\dfrac{2}{s^2}-\dfrac{2}{s^2+4}\implies y=3\cos 2t+2t-\sin 2t$.

## 5. First shifting theorem (slides 11–12)

### Slide 11 · First shifting theorem ($e^{at}f(t)$)
![[math501_lecture_03_math501_chapter_3_p011.jpg]]
- Top of slide 11 finishes the $y''+16y=1+t$ IVP.
- Shift **every** $s$ in $F(s)$ (including in the numerator) to $s-a$, and shift the domain from $s>c$ to $s>c+a$.

> [!question]- Check (slide 11): Find (a) $\mathcal L[e^{-2t}(t^3+\cos 5t)]$ and (b) $\mathcal L^{-1}\!\left[\dfrac{2s+1}{(s-3)^3}\right]$.
> (a) $\dfrac{6}{(s+2)^4}+\dfrac{s+2}{(s+2)^2+25}$ ($s>-2$).
> (b) $2s+1=2(s-3)+7\implies \dfrac{2}{(s-3)^2}+\dfrac{7}{(s-3)^3}\implies e^{3t}\left(2t+\dfrac72 t^2\right)$.

### Slide 12 · Completing the square and Heaviside definition
![[math501_lecture_03_math501_chapter_3_p012.jpg]]
- After completing the square $(s-a)^2\pm b^2$, a **plus** sign gives $e^{at}(\cos/\sin)$ and a **minus** sign gives $e^{at}(\cosh/\sinh)$ (or real roots via partial fractions).
- The Heaviside step $H(t-c)$ starts at the bottom of slide 12.

> [!question]- Check (slide 12): Invert $\dfrac{s-1}{s^2-4s-5}$ by completing the square, and verify it matches partial fractions.
> $(s-2)^2-9$, $s-1=(s-2)+1\implies e^{2t}\cosh 3t+\tfrac13e^{2t}\sinh 3t$.
> Partial fractions on $(s-5)(s+1)$ give $\tfrac23e^{5t}+\tfrac13e^{-t}$, which equals the hyperbolic form.

## 6. Heaviside function and pulses (slide 13)

### Slide 13 · Pulses and piecewise functions
![[math501_lecture_03_math501_chapter_3_p013.jpg]]
- Quick check when writing piecewise functions as $\sum c_k H(t-t_k)$: each coefficient $c_k$ is simply the **jump** (new value minus old value) at $t=t_k$.

> [!question]- Check (slide 13): Write $f(t)=2$ on $[0,3)$, $-1$ on $[3,5)$, $4$ for $t\ge 5$ using Heaviside steps and find $\mathcal L[f]$.
> Jumps: $+2$ at $0$, $-3$ at $3$, $+5$ at $5\implies f=2H(t)-3H(t-3)+5H(t-5)$.
> $\mathcal L[f]=\dfrac2s-\dfrac{3e^{-3s}}{s}+\dfrac{5e^{-5s}}{s}$ ($s>0$).

## 7. Second shifting theorem (slides 14–15)

### Slide 14 · Time-delay shifting theorem
![[math501_lecture_03_math501_chapter_3_p014.jpg]]
- **Proof sketch (beyond slides):** substituting $\tau=t-a$ into $\int_a^\infty e^{-st}f(t-a)\,dt$ pulls out $e^{-as}$ and resets the lower limit to $0$.
- Forward direction: if given $H(t-a)g(t)$, rewrite $g(t)=g((t-a)+a)$ in powers of $(t-a)$ before transforming.

> [!warning] Watch out
> - Always shift the argument inside $f$: $\mathcal L^{-1}[e^{-as}F(s)]=H(t-a)f(t-a)$, **not** $H(t-a)f(t)$.
> - Slide 14 states "a real constant $a$", but the theorem requires **$a\ge 0$**.

> [!question]- Check (slide 14): Find (a) $\mathcal L[H(t-1)\,t^2]$ and (b) $\mathcal L^{-1}\!\left[\dfrac{6e^{-2s}}{s^2+3s+2}\right]$.
> (a) $t^2=(t-1)^2+2(t-1)+1\implies e^{-s}\left(\dfrac{2}{s^3}+\dfrac{2}{s^2}+\dfrac1s\right)$ ($s>0$).
> (b) $\dfrac{6}{(s+1)(s+2)}=\dfrac{6}{s+1}-\dfrac{6}{s+2}\implies H(t-2)\big(6e^{-(t-2)}-6e^{-2(t-2)}\big)$.

### Slide 15 · IVP with delayed step/pulse forcing
![[math501_lecture_03_math501_chapter_3_p015.jpg]]
- Factor out every $e^{-as}$ **before** doing partial fractions on the rational multiplier; then invert once and shift by each delay $a$.
- Smoothness check: for a second-order ODE with step/pulse forcing, $y$ and $y'$ remain continuous at the switch times—only $y''$ jumps.

> [!question]- Check (slide 15): Solve $y''+9y=18\,[H(t-2)-H(t-5)]$, $y(0)=0$, $y'(0)=3$, and check continuity at $t=2$.
> $Y=\dfrac{3}{s^2+9}+(e^{-2s}-e^{-5s})\dfrac{18}{s(s^2+9)}$; $\dfrac{18}{s(s^2+9)}=\dfrac2s-\dfrac{2s}{s^2+9}\leftrightarrow 2-2\cos 3t$.
> Answer: $y=\sin 3t+H(t-2)\big(2-2\cos(3t-6)\big)-H(t-5)\big(2-2\cos(3t-15)\big)$.
> At $t=2$, $w(t)=2-2\cos(3t-6)$ satisfies $w(2)=0$ and $w'(2)=6\sin 0=0$, so $y$ and $y'$ are continuous while $y''$ jumps by $+18$.

## 8. Convolution (slides 16–17)

### Slide 16 · Convolution definition and theorem
![[math501_lecture_03_math501_chapter_3_p016.jpg]]
- **Transform of an integral (beyond slides):** taking $g\equiv 1$ gives $(f*1)(t)=\int_0^tf(\tau)\,d\tau\leftrightarrow \dfrac{F(s)}{s}$—division by $s$ integrates in $t$ (often bypassing partial fractions).
- Direct verification of slide 16's example: $(u_2*\sin)(t)=\int_0^t\sin(t-\tau)H(\tau-2)\,d\tau$ is $0$ for $t<2$ and $\int_2^t\sin(t-\tau)\,d\tau=\big[\cos(t-\tau)\big]_2^t=1-\cos(t-2)$ for $t\ge 2$.

> [!warning] Watch out
> $\mathcal L[fg]\neq F\,G$: e.g. $\mathcal L[1\cdot 1]=\dfrac1s\neq \dfrac{1}{s^2}$.

> [!question]- Check (slide 16): Compute $t*e^{-t}$ directly from the integral and verify with the convolution theorem.
> Direct: $\int_0^t(t-\tau)e^{-\tau}\,d\tau=\big[-(t-\tau)e^{-\tau}\big]_0^t-\int_0^te^{-\tau}\,d\tau=t-(1-e^{-t})=t-1+e^{-t}$.
> Transform: $\dfrac{1}{s^2(s+1)}=-\dfrac1s+\dfrac{1}{s^2}+\dfrac{1}{s+1}\implies -1+t+e^{-t}$ (distinct from the pointwise product $te^{-t}$).

### Slide 17 · Inverse Laplace via convolution
![[math501_lecture_03_math501_chapter_3_p017.jpg]]
- Use commutativity $f*g=g*f$ to put the simpler function inside $(t-\tau)$ when evaluating $\int_0^t f(t-\tau)g(\tau)\,d\tau$.

> [!question]- Check (slide 17): Use convolution to find $\mathcal L^{-1}\!\left[\dfrac{s}{(s+1)(s^2+1)}\right]$.
> $e^{-t}*\cos t=e^{-t}\int_0^t e^\tau\cos\tau\,d\tau$. Call the integral $K$: integrating by parts twice gives $K=e^t\cos t-1+e^t\sin t-K\implies K=\tfrac12\big(e^t(\cos t+\sin t)-1\big)$.
> Multiply by $e^{-t}$: $\tfrac12(\cos t+\sin t-e^{-t})$ (matches partial fractions $-\tfrac12/(s+1)+\tfrac12(s+1)/(s^2+1)$).

## 9. Dirac delta function (slides 18–20)

### Slide 18 · Convolution IVP and Dirac delta
![[math501_lecture_03_math501_chapter_3_p018.jpg]]
- Top of slide 18 solves $y''-5y'+6y=f(t)$ ($y(0)=y'(0)=0$) as a convolution integral for general forcing $f$.
- **Why $\mathcal L[\delta(t-a)]=e^{-as}$ (beyond slides):** for the unit-area pulse $\delta_\epsilon(t-a)=\tfrac1\epsilon[H(t-a)-H(t-a-\epsilon)]$, $\mathcal L[\delta_\epsilon(t-a)]=e^{-as}\dfrac{1-e^{-\epsilon s}}{\epsilon s}\xrightarrow{\epsilon\to 0^+} e^{-as}$ (at $a=0,s=2$: $\epsilon=0.1\to 0.9063$, $\epsilon=0.01\to 0.9901\to 1$).

> [!warning] Watch out
> $\mathcal L[\delta(t)]=1$, whereas $\mathcal L[1]=\dfrac1s$.

> [!question]- Check (slide 18): Solve $y''+4y=f(t)$, $y(0)=y'(0)=0$ as a convolution, then test $f(t)=4$.
> $Y=F(s)\cdot\dfrac{1}{s^2+4}$ and $\mathcal L^{-1}\!\left[\dfrac{1}{s^2+4}\right]=\tfrac12\sin 2t\implies y(t)=\dfrac12\int_0^t f(\tau)\sin\big(2(t-\tau)\big)\,d\tau$.
> For $f=4$: $y=2\left[\tfrac12\cos(2(t-\tau))\right]_0^t=1-\cos 2t$ (checks: $y(0)=y'(0)=0$ and $y''+4y=4$).

### Slide 19 · Filtering property and impulse response
![[math501_lecture_03_math501_chapter_3_p019.jpg]]
- Physical meaning of $c\,\delta(t-a)$: in a 1st-order ODE, $y$ jumps by $c$ at $t=a$; in a 2nd-order ODE, $y$ stays continuous and $y'$ jumps by $c$.

> [!question]- Check (slide 19): (a) Evaluate $\int_0^\infty e^{-2t}\cos t\,\delta(t-\pi)\,dt$. (b) Solve $y'+2y=5\delta(t-2)$, $y(0)=3$; what happens at $t=2$?
> (a) Filtering picks $f(\pi)=e^{-2\pi}\cos\pi=-e^{-2\pi}$.
> (b) $Y=\dfrac{3+5e^{-2s}}{s+2}\implies y=3e^{-2t}+5H(t-2)e^{-2(t-2)}$. At $t=2$, $y$ jumps up by $+5$.

### Slide 20 · Second-order impulse IVP (both shifts)
![[math501_lecture_03_math501_chapter_3_p020.jpg]]
- Combining both shifts: invert the shifted rational piece $F(s-a)\leftrightarrow e^{at}f(t)$ first, then apply $e^{-bs}$ by replacing every $t$ with $(t-b)$ and multiplying by $H(t-b)$.

> [!question]- Check (slide 20): Solve $y''+6y'+9y=2\delta(t-1)$, $y(0)=0$, $y'(0)=1$.
> $(s+3)^2Y=1+2e^{-s}\implies Y=\dfrac{1}{(s+3)^2}+\dfrac{2e^{-s}}{(s+3)^2}$.
> First + second shift: $y=te^{-3t}+2H(t-1)(t-1)e^{-3(t-1)}$ ($y$ continuous at $1$; $y'$ jumps by $+2$).

## 10. Systems of ODEs (slides 21–22)

### Slide 21 · Transforming a linear ODE system
![[math501_lecture_03_math501_chapter_3_p021.jpg]]
- Transform each equation with $X=\mathcal L[x]$, $Y=\mathcal L[y]$, collect terms in $X$ and $Y$, and solve the resulting $2\times 2$ linear algebraic system (by elimination or Cramer's rule).

> [!question]- Check (slide 21): Set up and solve for $X(s), Y(s)$ in $x'=x+2y$, $y'=2x+y$, $x(0)=2$, $y(0)=0$.
> $(s-1)X-2Y=2$, $-2X+(s-1)Y=0\implies X=\dfrac{s-1}{2}Y\implies \big((s-1)^2-4\big)Y=4$.
> $Y=\dfrac{4}{(s-3)(s+1)}=\dfrac{1}{s-3}-\dfrac{1}{s+1}$, $X=\dfrac{2(s-1)}{(s-3)(s+1)}=\dfrac{1}{s-3}+\dfrac{1}{s+1}\implies x=e^{3t}+e^{-t}$, $y=e^{3t}-e^{-t}$.

### Slide 22 · Partial fractions and inversion of the system
![[math501_lecture_03_math501_chapter_3_p022.jpg]]
- Once you find $y(t)$ (or $Y(s)$), check if the simpler ODE in the system lets you recover $x(t)$ directly or verify both answers without extra partial fractions.

> [!question]- Check (slide 22): Verify the slide's $x=-\tfrac72-3t+\tfrac16e^{-2t}+\tfrac{10}{3}e^t$, $y=-1+\tfrac13e^{-2t}+\tfrac23e^t$ in $x(0),x'(0),y(0)$ and $2y'-x'+3y=0$.
> $x(0)=\tfrac{-21+1+20}{6}=0$, $y(0)=0$; $x'=-3-\tfrac13e^{-2t}+\tfrac{10}{3}e^t\implies x'(0)=0$.
> In $2y'-x'+3y$: constants $0-(-3)-3=0$; $e^{-2t}$: $-\tfrac43+\tfrac13+1=0$; $e^t$: $\tfrac43-\tfrac{10}{3}+2=0$. Verified.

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
> $\dfrac{2}{s^2+4}-\dfrac{d}{ds}\dfrac{2}{s^2-4}=\dfrac{2}{s^2+4}+\dfrac{4s}{(s^2-4)^2}$ ($s>2$).

> [!question]- 2. Evaluate $\mathcal L^{-1}\!\left[\dfrac{s+7}{(s+1)(s-3)}\right]$.
> Cover-up: $A=-\tfrac32$, $B=\tfrac52\implies -\tfrac32e^{-t}+\tfrac52e^{3t}$.

> [!question]- 3. Solve $y''+4y'+3y=e^t$, $y(0)=0$, $y'(0)=2$.
> $Y=\dfrac{2s-1}{(s-1)(s+1)(s+3)}=\dfrac{1/8}{s-1}+\dfrac{3/4}{s+1}-\dfrac{7/8}{s+3}\implies y=\tfrac18e^t+\tfrac34e^{-t}-\tfrac78e^{-3t}$.

> [!question]- 4. Find $\mathcal L^{-1}\!\left[\dfrac{2s+3}{s^2+4s+13}\right]$.
> $(s+2)^2+3^2$ and $2s+3=2(s+2)-1\implies 2e^{-2t}\cos 3t-\tfrac13e^{-2t}\sin 3t$.

> [!question]- 5. Use convolution to find $\mathcal L^{-1}\!\left[\dfrac{1}{(s^2+1)^2}\right]$.
> $\sin t*\sin t=\int_0^t\sin(t-\tau)\sin\tau\,d\tau=\tfrac12(\sin t-t\cos t)$.

> [!question]- 6. Solve $y''+y=\delta(t-\pi)$, $y(0)=y'(0)=0$.
> $Y=\dfrac{e^{-\pi s}}{s^2+1}\implies y=H(t-\pi)\sin(t-\pi)=-H(t-\pi)\sin t$.

## Links
- Course index, quizzes and labs: [[README|MATH501 Home]]
- Previous: [[MATH501 L02 - Higher order linear ODEs]]. Next: [[MATH501 L04 - Series solutions of ODEs]]
- Full step-by-step notes (PDF): [MATH501_Lecture_03_Laplace_Transform.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_03/MATH501_Lecture_03_Laplace_Transform.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lecture_notes/lecture_03/MATH501_Lecture_03_Laplace_Transform.pdf`
- Original chapter notes (PDF): [Math501 Chapter 3.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_03/Math501%20Chapter%203.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/math_501/lectures/lecture_03/Math501 Chapter 3.pdf`
- Quiz: [[MATH501 L03 - The Laplace transform - quiz]]

Slides not embedded: none.
