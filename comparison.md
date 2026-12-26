# From free connections to spin interfaces

Use the [hypotheses and notation of the statement](README.md), in lattice units. We track the domain-dependent steps in [Yu Feng's comparison proof](https://arxiv.org/pdf/2610.32860), referring to its four inputs as E1 through E4. Put $E$ equal to the bonds with at least one endpoint in the unpinned set $U$, $\varepsilon_e=\sigma_x\sigma_y$ for $e=xy$ and $H=\sum_{e\in E}\varepsilon_e$. Edges between pins contribute only deterministic constants and are omitted. Write $Z_{\rm D},Z_+$ for the partition sums with opposite arc signs and with both signs plus. Use a fixed window $|\beta-\beta_c|\le M/n$ and enlarge its constant as needed.

## 1. Two uses of the same free graph

The cell-side graph $G$ is planar dual to the graph on $U$ with **all** exterior sites contracted to one pin, retaining parallel edges. Indeed each bounded face of $G$ is a cell, and every contour side abuts its unique outer face. Each side $e^*$ corresponds to exactly one bond $e$ of $E$. Repetition of the same exterior site among pins has no effect on this correspondence.

Write $p=1-e^{-2\beta}$ and $p^*=2(1-p)/(2-p)$. Standard planar random-cluster duality for $q=2$ sends the edge complement of the wired primal law to the free law on $G$ with parameter $p^*$. This follows also from Euler's formula for the spanning open subgraph, counting isolated vertices and treating the pin as one ordinary vertex (fixing its cluster's color only changes the normalization). Thus, for distinct bonds, Edwards–Sokal gives
$$
 \mathrm{Cov}_+(\varepsilon_e,\varepsilon_f)
       =4p^{-2}\mathrm{Cov}_{G,p^*}(\omega_{e^*},\omega_{f^*}).             \tag{11}
$$
Indeed, conditionally on spins, bonds open independently with probabilities $p(1+\varepsilon_e)/2$. The dual parameter fixes the critical point and stays in a window of width $C/n$.

For the other identity give a side weight $u=e^{-2\beta}$ when its spins disagree. The set of such sides has even incidence at all vertices of $G$ except at the two changes of sign, where incidence is odd. Conversely the parity condition determines a unique spin configuration for every such set. For all plus, even subgraphs of $G$ are precisely the mod-two boundaries of subsets of its bounded faces (a cycle basis). For the two arc signs take symmetric difference with the negative pinned arc on the contour to reduce to the even case. Hence
$$
   \frac{Z_{\rm D}(\beta)}{Z_+(\beta)}
       =\frac{\sum_{\partial A=\{a_n,b_n\}}u^{|A|}}
                    {\sum_{\partial A=\varnothing}u^{|A|}}
       =\phi_{G,p^*}(a_n\leftrightarrow b_n).                               \tag{12}
$$
The second equality is the free high-temperature expansion with $\tanh\beta^*=u$, followed by Edwards–Sokal, since $1-e^{-2\beta^*}=p^*$. The common prefactor $e^{\beta|E|}$ cancels. Equation (9) in [the boundary comparison](geometry.md) now gives E4,
$$
  |\ell(\beta)-\ell(\beta_c)|\le C,\qquad
                   \ell=\log(Z_{\rm D}/Z_+).                                \tag{13}
$$

## 2. Unslit energy variance (E3)

Let $D_e$ be the Euclidean distance of the midpoint of $e$ to the nearest exterior lattice site, $r_e=1\vee (D_e/3)$. Let $\chi_\beta(e;r)$ be the sum of infinite-volume spin energy covariances against all bonds whose midpoints lie within Euclidean distance $r$ of that of $e$. Put $X_\beta=\sum_e\chi_\beta(e;r_e)$. We claim
$$
                      \mathrm{Var}_+(H)\le X_\beta+C n^2.                    \tag{14}
$$

First sum near pairs up to $r_e$ for each $e$. For $D_e\ge 3$, every site within $2r_e$ belongs to $U$ and Feng's Theorem 5.11 bounds the error from $\chi_\beta$ by a constant. For smaller $D_e$ count boundedly many terms. Here and below we may place the entire discrete domain inside a square of side $\lceil C n\rceil$, enlarging the window constant correspondingly in Feng's results.

For the remaining pairs apply (11) and [estimate (7)](influence.md). The depth $d=d_{e^*}$ there is comparable to $1+D_e$: every contour edge borders an exterior cell, and a degree-four reflex vertex on the contour is within bounded distance of a degree-deficient vertex. For the latter observation, along a straight portion a contour vertex has at most three incident edges, and consecutive concave right-angle turns without a straight or convex vertex have bounded run length by simplicity of the polygon. Distances from bond midpoints to the contour and from side endpoints to the contour differ by at most one. Far pairs therefore have $s=1+|x_{e^*}-x_{f^*}|_\infty\ge c d$. In a dyadic class $s\asymp S$ the sum of $w(d_{f^*},s)$ is $O(S)$ by the local boundary count as after (8). This costs at most
$$
            C S w(d,S)\le C\big[1+(S/d)^{1-\nu}\big]
$$
for that shell. Sum the geometric bound from $S\ge c d$ to $O(n)$, obtaining $C[1+(n/d)^{1-\nu}]$. The global depth count is at most $C n b$ for depths at most $b$. Thus summing over dyadic $d$ and then all edges costs only $O(n^2)$, proving (14).

## 3. Slit energy variance and proximity (E2, E1)

For an explored curve $g$ let $D_g(e)$ be the distance to it from the midpoint of $e$ and set
$$
 \Pi(g)=1+n^{-2}\sum_{e\in E}
              \log^+\!\left(\frac{D_e}{1\vee D_g(e)}\right).
$$
We record why Feng's §§2.3, 4 and 5.5 apply.

* Use the usual resolution of the contour at a four-sector vertex of the cell complex. Exterior sectors along the boundary are fixed, including the incoming and outgoing sign changes. The left-priority exploration checks the forward left spin first. It turns left if this is negative and otherwise checks the forward right spin, going straight for negative and right for positive. The reflected spin-reversed prescription gives the opposite priority. Thus a particular path determines the queried spins, all within bounded distance of the path, and their prescribed values force this path. These assertions also hold with priority fixed locally in advance. The resolution splits a repeated vertex into separate passages without a crossing. Each query lies on the side of its sign, as is checked in the three turn cases. Every crossed bond has both endpoints queried or pinned. Consequently an unqueried component cannot cross the path and all its queried or pinned neighbors have the same sign. Equivalently, insert a thin collar of the fixed arc signs outside the cell polygon and use the simple resolved path from one sign change to the other. The spins conditional on $g$ are independent between components, with monochromatic boundary on each. Either sign gives the plus energy law after a global flip within that component.
* The conditional variance is the sum of the component variances. All energy covariances within a component are nonnegative by GKS, including those with pinned endpoints. Let $L_e$ be the distance to a queried or pinned site. For $L_e\ge90$ keep only the pairs about $e$ out to $\lfloor L_e/3\rfloor$. Feng's Theorem 5.11 in the component gives a lower bound of $\chi_\beta$ at that radius minus a constant. The bulk shell estimate (28) of Feng bounds the loss up to $r_e$ by $C(1+\log^+(D_e/L_e))$. Now $L_e$ is the minimum of $D_e$ and the distance to the queried sites, the latter at least $D_g(e)-O(1)$. For $L_e<90$ discard all pairs for that $e$ and use $\chi_\beta(e;r_e)\le C(1+\log r_e)$ with either $D_e$ or $D_g(e)$ bounded. In both cases the loss is bounded by the summand defining $\Pi$ times a constant plus a constant. Hence
$$
                \mathrm{Var}_{\rm D}(H\mid g)\ge X_\beta-C n^2\Pi(g).         \tag{15}
$$
* For every fixed $t>0$ the proof of Feng's Proposition 4.1 gives
$$
                            \mathbb E_{\rm D}e^{t\Pi}\le C_t.                \tag{16}
$$
In detail, Lemma 4.2 uses monochromatic circuits only in full annuli lying strictly inside $U$, out to a fixed fraction of the smaller of the pin distance and nearest other test edge distance. A circuit of like spins excludes the interface from its interior. Their conditional probability bound is the same under arbitrary exterior spins. For Lemma 4.3 the counting uses only $|E|\le C n^2$, $D_e\le Cn$ and the full lattice bounds on sums of $|e-f|^{-\epsilon}$ and $|e-f|^{-2\epsilon}$ for small $\epsilon>0$. This gives the same binomial moment bound $(C n^2 2^{-k\epsilon})^j$ for the count of $1\vee D_g(e)\le 2^{1-k}D_e$. Summing the exponential series at each sufficiently large $k$ with weights growing as $2^{k\epsilon/2}$, then applying Jensen with normalized weights proportional to $2^{-k\epsilon/2}$, works exactly as in that proposition. The first fixed number of scales cost a constant in $\Pi$, and only $k\le\log_2 n+O(1)$ contribute. Changes of bounded size in drawing a path change $\Pi$ by a bounded amount.

## 4. Completing the comparison

Parameterize by $z$ with $\beta(z)=\beta_c-zm/n$. For an admissible path let $Q_g(z)$ be the logarithm of the ratio of its restricted Dobrushin partition sum to the plus partition sum, i.e. $\log P_z(g)+\ell(\beta(z))$, where $P_z$ is the path law at $\beta(z)$. Equations (14) and (15) give
$$
 Q_g''(z)= (m/n)^2\,[\mathrm{Var}_{\rm D}(H\mid g)-\mathrm{Var}_+(H)]
                       \ge -C\Pi(g).
$$
Fix $h>1$ or $h<0$, choosing $M$ to contain the entire interval of temperatures for $z$ between $\min(0,h)$ and $\max(1,h)$. Convexity after adding $C z^2\Pi(g)/2$ gives
$$
        h Q_g(1)+(1-h)Q_g(0)\le Q_g(h)+C h(h-1)\Pi(g)/2 .
$$
Use (13), exponentiate and sum over admissible paths. By (16) under $P_h$ this gives
$$
             \mathbb E_{P_0}\left[(dP_1/dP_0)^h\right]\le C_{h,m,D}.
$$
Any finitely many coarser meshes contribute finite separate constants. Independent randomization of priorities is allowed by conditioning first and applying Jensen when forgetting the auxiliary randomness. In particular $h=2,-1$ bound both relative entropies by the log second moments of the two reciprocal densities under their respective reference laws.

Finally critical curves converge to chordal $\mathrm{SLE}_3$ by [Chelkak et al., Theorem 1](https://arxiv.org/pdf/1312.0533) for the stated Dobrushin approximations. The second moment bound transfers tightness by Cauchy–Schwarz. On a convergent subsequence both inequalities $\int f\,dP_i\le C(\int f^2\,dP_{1-i})^{1/2}$ for bounded continuous nonnegative $f$ pass to the limits. By regularity on the curve space they imply absolute continuity in both directions. No uniqueness of the perturbed limit is required.
