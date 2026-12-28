# Certified 240-Digit Lower Bound for $C_{21c}$ (de Bruijn-Newman Constant of the Davenport-Heilbronn Function)

## Main Result

Let $\chi$ be the primitive odd Dirichlet character modulo $5$ determined by $\chi(2) = i$, so $\chi(1) = 1$, $\chi(2) = i$, $\chi(3) = -i$, $\chi(4) = -1$, and $\chi(0) = 0$. Define the real algebraic constant

$$
\kappa := \frac{\sqrt{10 - 2\sqrt{5}} - 2}{\sqrt{5} - 1} \in (0, 1),
$$

the Davenport-Heilbronn Dirichlet series

$$
D(s) := \frac{1 - i\kappa}{2} L(s, \chi) + \frac{1 + i\kappa}{2} L(s, \overline{\chi}) = \sum_{n=1}^\infty a(n) n^{-s} \qquad (\Re s > 1),
$$

and its entire completion

$$
C(s) := \left(\frac{5}{\pi}\right)^{(s+1)/2} \Gamma\!\left(\frac{s+1}{2}\right) D(s).
$$

Put $s = (1 + iz)/2$ and define the heat-flow family $H_t(z) = C_t((1+iz)/2)$ where $C_t(s) = e^{(t/4)\partial_s^2} C(s)$ satisfies $\partial_t H_t = -\partial_z^2 H_t$. Let $C_{21c}$ denote the infimum of all real $t$ for which every zero of $H_t$ is real.

**Theorem.** *The de Bruijn-Newman constant $C_{21c}$ satisfies the strict 240-decimal-place rational lower bound*

$$
C_{21c} > t_0 := \frac{230607361896454609860659507485535027597918436770159633845891238585085722604652798531080245854305543741662285472855001218141782180005804588917640053950866952927465641087049782723425185885871518797481794539379430544458524062098479668147788649}{10^{240}}.
$$

This doubles the certified rational denominator precision of the prior 120-decimal-place record of [Tir2026-21c-v2] (`0.23060736...55001218`), strictly improving the lower bound by $+1.4178218\ldots \times 10^{-121}$. (As with any strict lower bound, this proves $C_{21c} > t_0$ without claiming an upper bound or matching digits of the unknown threshold itself.)

---

## 1. Exact Fourier-Theta Representation of $H_t(z)$

The Dirichlet coefficients of $D(s)$ are real and 5-periodic:

$$
a(n) = \frac{1 - i\kappa}{2}\chi(n) + \frac{1 + i\kappa}{2}\overline{\chi}(n) = \Re(\chi(n)) + \kappa \Im(\chi(n)) = \begin{cases} 1 & n \equiv 1 \pmod 5, \\ \kappa & n \equiv 2 \pmod 5, \\ -\kappa & n \equiv 3 \pmod 5, \\ -1 & n \equiv 4 \pmod 5, \\ 0 & n \equiv 0 \pmod 5. \end{cases}
$$

In particular, $|a(n)| \le 1$ for all $n \ge 1$.

Let $c_0 := \pi/5$, and define the odd-character theta series

$$
\theta_\chi(y) := \sum_{n=1}^\infty n \chi(n) e^{-c_0 n^2 y}, \qquad \theta_D(y) := \sum_{n=1}^\infty n a(n) e^{-c_0 n^2 y} \qquad (y > 0).
$$

The Gauss sum of the primitive odd character $\chi$ modulo $5$ is

$$
\tau(\chi) = \sum_{a=1}^4 \chi(a) e^{2\pi i a / 5} = -2\sin\!\left(\frac{4\pi}{5}\right) + 2i\sin\!\left(\frac{2\pi}{5}\right) = \frac{-\sqrt{10-2\sqrt{5}} + i\sqrt{10+2\sqrt{5}}}{2},
$$

with root number

$$
\varepsilon(\chi) := \frac{\tau(\chi)}{i\sqrt{5}} = \frac{\sqrt{10+2\sqrt{5}} + i\sqrt{10-2\sqrt{5}}}{2\sqrt{5}}.
$$

Direct algebraic simplification verifies $\frac{1 - i\kappa}{2}\varepsilon(\chi) = \frac{1 + i\kappa}{2}$ (equivalently $\varepsilon(\chi) = \frac{1 + i\kappa}{1 - i\kappa}$):
since $\kappa = \frac{\sqrt{10 - 2\sqrt{5}} - 2}{\sqrt{5} - 1}$, one computes

$$
\frac{1 - \kappa^2}{1 + \kappa^2} = \frac{\sqrt{10 + 2\sqrt{5}}}{2\sqrt{5}}, \qquad \frac{2\kappa}{1 + \kappa^2} = \frac{\sqrt{10 - 2\sqrt{5}}}{2\sqrt{5}},
$$

matching the real and imaginary parts of $\varepsilon(\chi)$ identically.

By Poisson summation for primitive odd Dirichlet characters modulo $5$,

$$
\theta_\chi(y) = \varepsilon(\chi)\, y^{-3/2}\, \theta_{\overline{\chi}}\!\left(\frac{1}{y}\right) \qquad (y > 0).
$$

Taking the linear combination $\theta_D(y) = \frac{1-i\kappa}{2}\theta_\chi(y) + \frac{1+i\kappa}{2}\theta_{\overline{\chi}}(y)$ and applying $\frac{1-i\kappa}{2}\varepsilon(\chi) = \frac{1+i\kappa}{2}$ together with its complex conjugate yields the exact self-dual theta transformation

$$
\theta_D\!\left(\frac{1}{y}\right) = y^{3/2}\,\theta_D(y) \qquad (y > 0).
$$

For $\Re s > 1$, the Gamma integral gives

$$
\int_0^\infty y^{(s+1)/2 - 1} n e^{-c_0 n^2 y}\,dy = \left(\frac{5}{\pi}\right)^{(s+1)/2} \Gamma\!\left(\frac{s+1}{2}\right) n^{-s},
$$

so summing over $n \ge 1$ with weights $a(n)$ gives $C(s) = \int_0^\infty y^{(s+1)/2 - 1} \theta_D(y)\,dy$. Splitting at $y = 1$ and substituting $y \mapsto 1/y$ on $(0, 1)$ via $\theta_D(1/y) = y^{3/2}\theta_D(y)$ yields the entire representation

$$
C(s) = \int_1^\infty \left(y^{(s-1)/2} + y^{-s/2}\right) \theta_D(y)\,dy.
$$

Substituting $s = (1 + iz)/2$ and $y = e^{4u}$ ($u \ge 0$, $dy = 4 e^{4u}\,du$), we have $y^{(s-1)/2} + y^{-s/2} = 2 e^{-u} \cos(zu)$, whence

$$
H_0(z) = C\!\left(\frac{1+iz}{2}\right) = \int_0^\infty \Phi_{\mathrm{DH}}(u) \cos(zu)\,du = \frac{1}{2} \int_{-\infty}^\infty \Phi_{\mathrm{DH}}(u) \cos(zu)\,du,
$$

where

$$
\Phi_{\mathrm{DH}}(u) := 8 e^{3u} \theta_D(e^{4u}) = 8 e^{3u} \sum_{n=1}^\infty n a(n) e^{-c_0 n^2 e^{4u}}.
$$

The self-dual theta identity gives $\Phi_{\mathrm{DH}}(-u) = 8 e^{-3u} \theta_D(e^{-4u}) = 8 e^{-3u} e^{6u} \theta_D(e^{4u}) = \Phi_{\mathrm{DH}}(u)$, so $\Phi_{\mathrm{DH}}$ is even. Moreover, $\Re(e^{4w}) = e^{4\Re w}\cos(4\Im w) > 0$ on the open horizontal strip $|\Im w| < \pi/8$, so $\Phi_{\mathrm{DH}}$ is holomorphic on $|\Im w| < \pi/8$ and decays double-exponentially as $|\Re w| \to \infty$ uniformly on every closed substrip $|\Im w| \le v_0 < \pi/8$.

Therefore, for every real $t$, the heat-evolved entire function solving $\partial_t H_t = -\partial_z^2 H_t$ is

$$
H_t(z) = \int_0^\infty e^{t u^2} \Phi_{\mathrm{DH}}(u) \cos(zu)\,du = \frac{1}{2} \int_{-\infty}^\infty g_0(u)\,du,
$$

and its derivatives of order $m \in \{0, 1, 2\}$ are $H_t^{(m)}(z) = \frac{1}{2} \int_{-\infty}^\infty g_m(u)\,du$, where $g_m(u) := e^{t u^2} \Phi_{\mathrm{DH}}(u) \partial_z^m \cos(zu)$ is even and holomorphic on $|\Im u| < \pi/8$.

---

## 2. Explicit Analytic Error Bounds

Fix integer parameters $K \ge 10$, $N \ge 10$, rational $U \ge 2$ with step $h = U/N$, and rational strip half-width $v_0 \in (0, \pi/8)$ with $\sigma := \cos(4 v_0) > 0$. Let $\Phi_{\mathrm{DH}}^{(K)}(u)$ denote the partial sum over $1 \le n \le K$, let $g_m^{(K)}(u) := e^{t u^2} \Phi_{\mathrm{DH}}^{(K)}(u) \partial_z^m \cos(zu)$, and define the truncated trapezoidal sum

$$
T_N^{(m)}(z) := h\left(\frac{1}{2} g_m^{(K)}(0) + \sum_{j=1}^N g_m^{(K)}(jh)\right).
$$

For any $t > 0$ and any $z = x + iy$ satisfying $|x| \le X_{\max}$ and $|y| \le Y_{\max}$, the triangle inequality gives

$$
\bigl|H_t^{(m)}(z) - T_N^{(m)}(z)\bigr| \le E_{\mathrm{theta}}^{(m)} + E_{\mathrm{disc}}^{(m)} + E_{\mathrm{quad}}^{(m)},
$$

where the three error terms are bounded explicitly below.

### Lemma 1 (Theta-Series Truncation Error $E_{\mathrm{theta}}^{(m)}$)
For every real $u \ge 0$, let $X := c_0 e^{4u} \ge c_0$. Since $|a(n)| \le 1$,

$$
\bigl|\Phi_{\mathrm{DH}}(u) - \Phi_{\mathrm{DH}}^{(K)}(u)\bigr| \le 8 e^{3u} \sum_{n=K+1}^\infty n e^{-X n^2}.
$$

For $n \ge K+1$, consecutive terms satisfy $\frac{(n+1) e^{-X(n+1)^2}}{n e^{-X n^2}} \le \frac{K+2}{K+1} e^{-c_0 (2K+3)} =: \rho_K < 1$. Moreover, $\frac{d}{du}\bigl(3u - c_0(K+1)^2 e^{4u}\bigr) = 3 - 4 c_0 (K+1)^2 e^{4u} < 0$ for all $u \ge 0$ whenever $4 c_0 (K+1)^2 > 3$ (checked explicitly). Hence

$$
\sup_{u \ge 0} \bigl|\Phi_{\mathrm{DH}}(u) - \Phi_{\mathrm{DH}}^{(K)}(u)\bigr| \le \frac{8(K+1) e^{-c_0 (K+1)^2}}{1 - \rho_K} =: E_{\mathrm{theta}}^{\sup}.
$$

On $[0, U]$, the trapezoidal weights sum to $\frac{h}{2} + Nh = U + \frac{h}{2}$, while $e^{t u^2} \le e^{t U^2}$ and $|\partial_z^m \cos(zu)| \le u^m \cosh(Y_{\max} u) \le U^m \cosh(Y_{\max} U)$. Therefore,

$$
E_{\mathrm{theta}}^{(m)} := E_{\mathrm{theta}}^{\sup} \cdot \left(U + \frac{h}{2}\right) U^m e^{t U^2} \cosh(Y_{\max} U).
$$

### Lemma 2 (Discrete Trapezoidal Tail $E_{\mathrm{disc}}^{(m)}$)
For real $u \ge U$, $X = c_0 e^{4u} \ge c_0 e^{4U}$. Since $n^2 \ge 1 + 3(n-1)$ for all $n \ge 1$ and $(n+1)/n \le 2$, if $2 e^{-3 c_0 e^{4U}} < 1$ then

$$
|\Phi_{\mathrm{DH}}(u)| \le 8 e^{3u} \sum_{n=1}^\infty n e^{-X n^2} \le C_{\mathrm{tail}} e^{3u - c_0 e^{4u}}, \qquad C_{\mathrm{tail}} := \frac{8}{1 - 2 e^{-3 c_0 e^{4U}}}.
$$

Define $f_m(u) := C_{\mathrm{tail}} u^m \cosh(Y_{\max} u) \exp(t u^2 + 3u - c_0 e^{4u})$. Its negative logarithmic derivative for $u \ge U$ satisfies

$$
-\frac{f_m'(u)}{f_m(u)} = 4 c_0 e^{4u} - 2tu - 3 - Y_{\max}\tanh(Y_{\max} u) - \frac{m}{u} \ge 4 c_0 e^{4u} - 2tu - 3 - Y_{\max} - \frac{m}{u}.
$$

Whenever $16 c_0 e^{4U} > 2t$, the function $u \mapsto 4 c_0 e^{4u} - 2tu$ is strictly increasing on $[U, \infty)$, so $-\frac{f_m'(u)}{f_m(u)} \ge \alpha_m := 4 c_0 e^{4U} - 2tU - 3 - Y_{\max} - m/U$ for all $u \ge U$. Provided $\alpha_m > 0$, we obtain $f_m(u) \le f_m(U) e^{-\alpha_m (u - U)}$ for all $u \ge U$, and hence

$$
h \sum_{j=N+1}^\infty |g_m(jh)| \le h f_m(U) \sum_{k=1}^\infty e^{-\alpha_m k h} = \frac{h f_m(U) e^{-\alpha_m h}}{1 - e^{-\alpha_m h}} =: E_{\mathrm{disc}}^{(m)}.
$$

### Lemma 3 (Poisson-Summation Quadrature Error $E_{\mathrm{quad}}^{(m)}$)
Let $T_\infty^{(m)}(z) := h\left(\frac{1}{2} g_m(0) + \sum_{j=1}^\infty g_m(jh)\right) = \frac{h}{2} \sum_{j=-\infty}^\infty g_m(jh)$. Since $g_m$ is even, holomorphic on $|\Im w| < \pi/8$, and decays double-exponentially as $|\Re w| \to \infty$ on $|\Im w| \le v_0$, the Poisson summation formula and contour shifts to $\Im w = \mp v_0$ give

$$
\bigl|H_t^{(m)}(z) - T_\infty^{(m)}(z)\bigr| = \frac{1}{2}\left|\sum_{k \ne 0} \hat{g}_m(k/h)\right| \le \frac{1}{2}\sum_{k=1}^\infty e^{-2\pi k v_0 / h} \int_{-\infty}^\infty \bigl(|g_m(u - i v_0)| + |g_m(u + i v_0)|\bigr)\,du.
$$

For $w = u \pm i v_0$ with $u \ge 0$, we have $\Re(e^{4w}) = \sigma e^{4u}$ where $\sigma = \cos(4v_0) > 0$, $|e^{t w^2}| = e^{t(u^2 - v_0^2)}$, $|w|^m = (u^2 + v_0^2)^{m/2}$, and $|\cos(zw)| \le \cosh(X_{\max} v_0 + Y_{\max} u) \le e^{X_{\max} v_0 + Y_{\max} u}$ (and identically for $\sin(zw)$). Since $g_m(-w) = g_m(w)$, both $|g_m(u + iv_0)|$ and $|g_m(u - iv_0)|$ are bounded for all $u \in \mathbb{R}$ by the even majorant $M_m(|u|)$, where for $u \ge 0$:

$$
M_m(u) := 8 (u^2 + v_0^2)^{m/2} \exp\!\bigl(t(u^2 - v_0^2) + 3u + X_{\max} v_0 + Y_{\max} u\bigr) \sum_{n=1}^\infty n e^{-A_0 n^2 e^{4u}}, \qquad A_0 := \sigma c_0 > 0.
$$

Using $n^2 \ge \frac{1}{2} + \frac{1}{2} n^2$ for all $n \ge 1$ and $e^{4u} \ge 1$ for $u \ge 0$,

$$
\sum_{n=1}^\infty n e^{-A_0 n^2 e^{4u}} \le e^{-\frac{1}{2} A_0 e^{4u}} \sum_{n=1}^\infty n e^{-\frac{1}{2} A_0 n^2}.
$$

Since $q(x) := x e^{-\frac{1}{2} A_0 x^2}$ on $[0, \infty)$ is unimodal with unique maximum $q(1/\sqrt{A_0}) = 1/\sqrt{A_0 e}$ and integral $\int_0^\infty q(x)\,dx = 1/A_0$, comparing the sum to the integral on either side of the peak yields $\sum_{n=1}^\infty q(n) \le \frac{2}{\sqrt{A_0 e}} + \frac{1}{A_0} =: S_{\mathrm{strip}}$.

Splitting $\int_0^\infty (u^2 + v_0^2)^{m/2} \exp\bigl(t u^2 + (3 + Y_{\max})u - \frac{1}{2} A_0 e^{4u}\bigr)\,du$ at $u_1 = 2$:
- On $[0, u_1]$, the integrand is bounded above by $(u_1^2 + v_0^2)^{m/2} \exp(t u_1^2 + (3 + Y_{\max})u_1 - \frac{1}{2} A_0)$, giving contribution $I_{m,1}$.
- On $[u_1, \infty)$, provided $8 A_0 e^{4 u_1} > 2t$ and $\beta_m := 2 A_0 e^{4 u_1} - 2t u_1 - (3 + Y_{\max}) - m/u_1 > 0$, the integrand decays at least at exponential rate $\beta_m$, giving contribution $I_{m,2} := \mathrm{val}_m(u_1) / \beta_m$.

Collecting the factor of $2$ from $\int_{-\infty}^\infty M_m(|u|)\,du = 2\int_0^\infty M_m(u)\,du$ and the factor of $8$ in $M_m(u)$ yields

$$
E_{\mathrm{quad}}^{(m)} := \frac{16 S_{\mathrm{strip}} e^{X_{\max} v_0 - t v_0^2}}{e^{2\pi v_0 / h} - 1} (I_{m,1} + I_{m,2}).
$$

---

## 3. Rouche Certification of a Nonreal Zero

Let $z_0 = x_0 + i y_0$ and $r > 0$ be exact rational numbers from `cert_c21c_240d.json` with $y_0 > r$, so the closed disk $\overline{D(z_0, r)}$ lies strictly inside the open upper half-plane $\{\Im z > 0\}$. Let $Z_{\mathrm{box}} := [x_0 - r, x_0 + r] + i[y_0 - r, y_0 + r] \supset \overline{D(z_0, r)}$.

Using two completely separate rigorous interval-arithmetic verifiers (`verify_c21c_arb.py` using `python-flint` Arb/Acb ball arithmetic at 480 dps, and `verify_c21c_intiv.py` using zero-dependency pure Python 3 stdlib 1660-bit outward-rounded fixed-point integer intervals) with quadrature parameters $U = 2$, $N = 1050$, $K = 40$, $v_0 = 1/3$, both verifiers compute provably directed enclosures:

- $E_{\mathrm{tot}}^{(0)} \le 3.31261 \times 10^{-403}$, $E_{\mathrm{tot}}^{(1)} \le 6.71660 \times 10^{-403}$, $E_{\mathrm{tot}}^{(2)} \le 1.36185 \times 10^{-402}$,
- $|H_{t_0}(z_0)| \le |T_N^{(0)}(z_0)| + E_{\mathrm{tot}}^{(0)} \le 6.39296 \times 10^{-337}$,
- $|H'_{t_0}(z_0)| \ge |T_N^{(1)}(z_0)| - E_{\mathrm{tot}}^{(1)} \ge 5.54735 \times 10^{-201}$,
- $M_2 := \sup_{z \in \overline{D(z_0, r)}} |H''_{t_0}(z)| \le |T_N^{(2)}(Z_{\mathrm{box}})| + E_{\mathrm{tot}}^{(2)} \le 4.54585 \times 10^{-81}$.

By Taylor's theorem with integral remainder, for every $z \in \partial D(z_0, r)$,

$$
\bigl|H_{t_0}(z) - H'_{t_0}(z_0)(z - z_0)\bigr| \le |H_{t_0}(z_0)| + \frac{1}{2} M_2 r^2 \le 2.27293 \times 10^{-329} < 5.54735 \times 10^{-325} \le |H'_{t_0}(z_0)|\,r = \bigl|H'_{t_0}(z_0)(z - z_0)\bigr|,
$$

a verified Rouche safety margin exceeding **$24{,}406.2\times$**.

By Rouche's theorem, $H_{t_0}(z)$ has a unique simple zero in $D(z_0, r) \subset \{\Im z > 0\}$. For $\Re s \ge 2$, $|D(s) - 1| \le \sum_{n=2}^\infty n^{-2} = \zeta(2) - 1 < 1$, so $C(s)$ has no zeros in $\Re s \ge 2$ and hence by the functional equation $C(1-s) = C(s)$ none in $\Re s \le -1$; thus all zeros of $H_0(z)$ lie in the strip $|\Im z| \le 3$. Because $\Phi_{\mathrm{DH}}$ is real, even, integrable, and decays double-exponentially (in particular faster than $e^{-|u|^\gamma}$ for every $\gamma > 2$), de Bruijn's theorem (as stated in Newman [N1976, Theorem 1]) implies both that $H_t$ has only real zeros for sufficiently large $t$ (so the all-real-zero set is nonempty) and that if $H_{t_1}$ has only real zeros then $H_t$ has only real zeros for every $t \ge t_1$. Thus the set $\{t \in \mathbb{R} : \text{every zero of } H_t \text{ is real}\}$ is a nonempty ray with finite infimum $C_{21c}$. Suppose for contradiction that $t_0 \ge C_{21c}$. If $t_0 > C_{21c}$, then all zeros of $H_{t_0}$ are real, contradicting the zero in $D(z_0, r)$. If $t_0 = C_{21c}$, choose $t_k \downarrow t_0$ such that every zero of $H_{t_k}$ is real; by dominated convergence on the integral representation, $H_{t_k} \to H_{t_0}$ uniformly on compact subsets of $\mathbb{C}$, and $H_{t_0} \not\equiv 0$ (certified by $|H'_{t_0}(z_0)| > 0$), so Hurwitz's theorem forces every zero of $H_{t_0}$ to be real, again a contradiction. Therefore,

$$
C_{21c} > t_0. \qquad \square
$$

Note on candidate generation vs. certification: `generate_c21c_cert.py` uses numerical Newton iteration solely to propose candidate rational parameters `(t0, x0, y0, r)`. The proof of $C_{21c} > t_0$ depends strictly on the certified verification of those exact rationals by `verify_c21c_arb.py` and `verify_c21c_intiv.py`.

## Original reference

- D. J. Raymond, *The exact de Bruijn–Newman constant of the Davenport–Heilbronn function* (2026). [DOI: 10.5281/zenodo.24765246](https://doi.org/10.5281/zenodo.24765246). Original two-sided enclosure in the heat normalisation used here.
