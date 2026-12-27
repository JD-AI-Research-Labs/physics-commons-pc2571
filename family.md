# One likelihood process for a whole thermal window

Use the [finite hypotheses](README.md) or their [extension](corners.md), and a fixed turning convention. Write $P_t^n$ for the oriented spin-interface law at $\beta_c-t/n$. The superscript is suppressed in the calculations. All constants below may depend on the fixed compact window $I=[-A,A]$ and on the geometry.

**Result.** With $D_t=dP_t/dP_0$, the random Lipschitz constant of $t\mapsto\log D_t$ on $I$ has exponential moments of every order under $P_0$, uniformly in the mesh. In particular for every finite $p\ge1$ and all $s,t\in I$,
$$
 \|dP_t/dP_s-1\|_{L^p(P_s)}\le C_{A,p}|t-s|,\qquad
 {\rm KL}(P_t\Vert P_s)+{\rm KL}(P_s\Vert P_t)\le C_A |t-s|^2.         \tag{17}
$$

There is a common subsequence along which the laws converge for **every** $t\in\mathbb R$, locally uniformly in $t$ in the bounded Lipschitz metric on probability laws. This extraction can start from any subsequence. For every family so obtained there are simultaneous positive likelihoods relative to chordal $\mathrm{SLE}_3$, with the same log Lipschitz and moment assertions. Moreover, as a function of $t$, each such family has both one-sided derivatives in total variation everywhere and a two-sided derivative except possibly on a countable set. In fact the densities have this property in every finite $L^p(P_0)$. We make no uniqueness assertion across subsequences.

## 1. A two-sided bound on the log likelihood slope

Put $\ell_n(t)=\log(Z_{\rm D}/Z_+)(\beta_c-t/n)-\log(Z_{\rm D}/Z_+)(\beta_c)$, and
$$
          q_n(t,g)=\log D_t(g)+\ell_n(t).
$$
A path allowed at one parameter is allowed at all. On the enlarged interval $[-B,B]$ with $B=A+1$, [(9)](geometry.md) and [(12)](comparison.md) give $|\ell_n'|\le C_B$, since the dual parameter has bounded derivative in inverse temperature. By (14) and (15),
$$
       f(t)=q_n(t,g)+C_B\Pi(g)t^2/2
$$
is convex for a suitable constant. The same calculation works on any fixed window once the lattice is sufficiently fine, and any finitely many remaining meshes have finite support with smooth positive likelihoods.

We have $f(0)=0$. Write $M=|f(-B)|+|f(B)|$. Convexity bounds $f$ above by $M$ throughout the window and below by $-M$ since $f(t)+f(-t)\ge0$. Secants to the endpoints bound $|f'(t)|$ by $2M$ on $I$. Consequently
$$
      \sup_I|\partial_t\log D_t(g)|
         \le C'_B\big(1+\Pi(g)+|\log D_{-B}(g)|+|\log D_B(g)|\big)
         =:L_n(g).                                                  \tag{18}
$$
Under $P_0$, (16) controls all positive exponential moments of $\Pi$. The two endpoint comparisons give the same assertion for the absolute log likelihoods by taking positive and negative powers. Hölder gives the result for $L_n$. In particular the interface Fisher information, the mean square score under $P_t$, is bounded throughout $I$ since $D_t\le e^{A L_n}$.

For (17) use $|e^u-1|\le |u|e^{|u|}$ with $u=\log D_t-\log D_s$ and change measure using $D_s\le e^{AL_n}$. Each relative entropy is at most the corresponding squared $L^2$ distance of the density ratio from 1, by $\log x\le x-1$. These arguments also work for likelihoods on a general probability space with a bound of the form (18) on the Lipschitz constant.

## 2. Passing the whole experiment to a subsequence

Under the critical law take the joint random variables
$$
             (g,\ \Lambda_n(\cdot)=\log D_{\cdot}(g),\ \Pi(g)).
$$
The path coordinate is tight by critical convergence. On each integer window the second coordinate is tight in the uniform topology by (18), Arzelà–Ascoli and $\Lambda_n(0)=0$. Use a diagonal subsequence, with local uniform convergence in distribution for the function coordinate and simultaneous deterministic local uniform convergence of $\ell_n$ to a locally Lipschitz function $\ell$. Denote the joint limit by $(g,\Lambda,V)$. In particular $g$ has the critical law $\mu$. One can equivalently take joint limits on the increasing windows and use their consistent laws.

For each $I$ the random variable $L=\operatorname{Lip}_I\Lambda$ and $V$ have all exponential moments by lower semicontinuity. For bounded continuous curve tests $u$, uniform integrability at each $t$ gives
$$
          \lim_n\int u\,dP_t^n=E[u(g)e^{\Lambda(t)}].
$$
The right hand side defines a probability law. Convergence holds along the same subsequence for every $t$. It is locally uniform in the bounded Lipschitz metric by (17), a finite net in the parameter and the fact this metric metrizes weak convergence on the curve space.

There can be extra randomness in $\Lambda$ given the continuum curve. Disintegrate the joint law and set
$$
                         D_t(g)=E[e^{\Lambda(t)}\mid g].
$$
These are simultaneous positive versions of the limiting densities. For almost every curve all the needed conditional exponential moments are finite, by first considering integer windows and integer orders. On such a curve the densities on $I$ are bounded above by $E[e^{AL}\mid g]$ and below by $1/E[e^{AL}\mid g]$ by Cauchy–Schwarz. They are Lipschitz on $I$, by integrating the bound $Le^{AL}$. For their log Lipschitz constant $\mathcal L$ one has, for any $b>0$,
$$
             \exp(b\mathcal L)\le
                 E[e^{(A+b)L}\mid g]\, E[e^{AL}\mid g].
$$
Indeed the absolute derivative of the logarithm is bounded almost everywhere by the conditional mean of $L$ tilted by $e^{\Lambda(t)}$. This follows by absolute continuity, Fubini and differentiation of the exponential along each sample. Apply Jensen under that tilt and the lower bound on $D_t$. The estimate is independent of $t$, so it holds for the essential supremum of the derivative. Its right hand side is integrable by Cauchy–Schwarz. This proves the claimed transfer including (17).

## 3. Response of the limiting laws

Fix an integer $A>0$. By closedness of convexity in the uniform topology, almost surely
$$
            t\mapsto \Lambda(t)+\ell(t)+C_B Vt^2/2
$$
is convex on $I$. The finite convexity constant in §1 is common for sufficiently fine meshes. Hence the function $R(t)=\exp(\Lambda(t)+\ell(t))$ is semiconvex there with random constant
$$
                        J=C_B V\exp(AL+\sup_I|\ell|).
$$
In detail, at each interior $t$ take a supporting slope for the convex function above and subtract $C_B Vt$ from it to get a slope $v$. The logarithm of $R$ has a quadratic lower support of slope $v$ and curvature $-C_B V$. The tangent bound for the exponential gives a quadratic lower support for $R$ of slope $R(t)v$ and curvature $-J$. After adding $Jt^2/2$ these supports are affine, proving convexity by taking their supremum and using continuity at the endpoints.

Put $G_t(g)=E[R(t)\mid g]=e^{\ell(t)}D_t(g)$. Then
$$
                   G_t(g)+E[J\mid g]t^2/2
$$
is convex for almost every curve, with Lipschitz constant in every finite $L^p(\mu)$ by the preceding bounds. Its one-sided derivatives therefore exist everywhere in the interior, pointwise and in every finite $L^p(\mu)$ by dominated convergence. The right derivative minus the left is nonnegative. It vanishes almost surely wherever the integral of this convex function has a derivative. The latter fails at most at countably many parameters, by monotonicity of the one-sided slopes. Thus the same one-sided and two-sided conclusions hold for $G_t$ after subtracting the quadratic term. Dividing by the positive scalar $\int G_t\,d\mu=e^{\ell(t)}$ preserves them for $D_t$ by the quotient rule. Take the union of the exceptions over integer windows. The $L^1$ conclusion gives the assertion for the laws.
