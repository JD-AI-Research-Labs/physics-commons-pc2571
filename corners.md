# Marks at corners and a weaker boundary size assumption

The [thermal comparison](comparison.md) and its [window version](family.md) also hold with either or both marks **at polygonal corners**, including reflex corners. Moreover, away from the marks the usual linear boundary covering bound can be weakened to a power strictly greater than one.

## 1. Precise hypotheses

Retain condition 1 in the [statement](README.md), including the hypotheses for critical convergence of the marked approximations. The discrete estimates need only the geometrical and pinning assumptions. For the limiting conclusions we use the same critical convergence theorem. Keep a bounded Jordan domain and two distinct marks. Allow the following changes.

* Replace condition 2 by the bound
$$
      \#\{e\text{ in a box of radius }R:
                  \text{an endpoint is within }b\text{ of the contour}\}
              \le C R^{1+\kappa} b^{1-\kappa},
             \qquad 1\le b\le R\le C_0 n.                       \tag{19}
$$
  There exists an absolute $\kappa_0>0$ such that it suffices to have $0\le\kappa<\kappa_0$. Here and below constants in estimates may depend on all fixed shape parameters and on the window. A sufficient condition for (19) is a local covering bound of $C(R/b)^{1+\kappa}$ boxes of size $b$ for the contour inside every box of radius $R$. This allows more than $O(n)$ contour steps.
* At each mark keep either the original chart or the following sector condition. In a fixed neighbourhood in continuum units the domain is a sector with vertex at the mark and angle in $(0,2\pi)$. In lattice units the discrete mark is a bounded distance from the scaled vertex. Outside a bounded vertex neighbourhood the contour follows the two rays with bounded error and the domain agrees with the sector outside this error strip and the vertex neighbourhood. On every box centred on a ray at distance $s$ from the vertex, of radius $\epsilon s$ for some sufficiently small fixed $\epsilon>0$, require the graph accuracy and bounded backtracking of condition 3 in axes suited to that ray, for sufficiently large $s$ within a smaller neighbourhood. The slope can always be made at most one by a lattice isometry. The usual staircase along each straight side satisfies this. No angle restriction relative to lattice axes is needed.

In particular a fixed axis-aligned simple polygon with coordinates rounded consistently to grid lines satisfies the geometric bounds at a marked corner with a change of sign within boundedly many sites on one adjacent straight side. The bounded shift lets one avoid contradictory pins right at the corner. The arcs converge to those with the mark at the vertex. The critical input [Chelkak et al., Theorem 1](https://arxiv.org/pdf/1312.0533) accommodates marked prime ends at corners.

## 2. Summation

Use (1)–(7) of [the influence estimates](influence.md), with $\kappa_0=\nu$ in the notation there. The exponent in (1) can be taken independent of the window. Indeed apply the fixed-window annulus bound at all scales up to a sufficiently small fixed fraction of $n$ depending on the window, using the reference size $\lfloor n/(1+M)\rfloor$ for $|p-p_c|\le M/n$. The larger scales omit only a bounded number of dyadic factors, absorbed in the constant. Only this exponent, halved in passing to $w=w_\nu$, is needed in the choice of $\kappa_0$. The separate four-arm estimate just needs an exponent strictly above one.

For $s\asymp S$ the sum of the weights $w(d_e,s)$ over any box of radius $O(S)$ is still $O(S)$. Indeed the contribution of depths $d_e\asymp b$ with $b\le S$ is at most
$$
                 C S^{1+\kappa} b^{1-\kappa}\,
                             b^{-1}(b/S)^\nu
                   = C S (b/S)^{\nu-\kappa}.
$$
The deep part costs $O(S)$ and the displayed estimate sums geometrically. The depth at a degree-deficient vertex agrees up to bounded factors with the contour depth with one added, by the observation preceding (14) in [the energy calculation](comparison.md). This proves the summability used after (10) and the first shell bound in (14). For the second summation there, the global cost at depth $b\le n$ is at most
$$
           C n^{1+\kappa}b^{1-\kappa}(n/b)^{1-\nu}
                     = C n^2 (b/n)^{\nu-\kappa}.
$$
This suffices again. Equations (15)–(16) do not require a separate perimeter bound. The auxiliary crossing rectangles near a mark still have linear perimeter.

## 3. Repair near a marked corner

In [the comparison of connections](geometry.md), first consider the near-mark case $s\le\eta n$. Choose the fraction $\lambda$ in the repair scale $r=\lfloor\lambda s\rfloor$ sufficiently small in terms of the sector. If the forced box is well inside the domain, use the same annular circuit. Otherwise for large $s$ a point on one ray within $4r$ of the box centre is at distance comparable to $s$ from the vertex. A box of radius $240r$ there is inside its one-ray chart, with the other ray absent. This follows by scaling the two distinct rays to distance one from the vertex and using the bounded contour error. Thus the original single-chart barrier applies at $k=8r$. All bounded $s$ are absorbed in the constant. This proves the near case of (10) even though a graph chart at the mark itself may be unavailable.

## 4. A barrier around the vertex

For the far case $s>\eta n$ we need a positive-probability barrier **around** each marked corner, with a portion that can be joined through the interior. We give the construction since repairing around a reflex corner by a horizontal strip across the vertex need not work.

Take a Euclidean circle of radius $k=\lfloor c n\rfloor$ about the sector vertex in lattice units. Choose $c>0$ small enough that the disk of radius $3k$ is inside the sector neighbourhood, misses the forced box, and is disjoint from the other marked disk. We work in coordinates divided by $k$, so the reference circle now has radius one. Its two intersections with the rays have disjoint chart neighbourhoods. At each use an extended vertical crossing of the kind in [geometry §§1–2](geometry.md), using its own rotated or reflected axes, starting on the horizontal coordinate of the intersection. More explicitly use the right strip $[3h,4h]$ with top at $16h$ relative to that intersection, where $h>0$ is fixed small and is rounded on the lattice of mesh $1/k$. These strips, including the bounded lattice extensions, fit in arbitrarily small disjoint balls at the two intersections by taking $h$ small. The straight floor has slope at most one. Each crossing reaches the contour at a last contact on a downward ray and continues, geometrically only, into the exterior.

Request horizontal crossings of $[2h,5h]\times[12h,13h]$ in the same local coordinates. Each meets the corresponding vertical crossing. Join their interior portions by a chain of crossings along the interior arc of the unit circle, making the joins explicit as follows. A vertical crossing of $[3h,4h]\times[11h,14h]$ meets each local horizontal target in its own chart. Its top portion is in the bulk. Inside each small intersection ball one can connect this portion to the circular arc just inside the sector by a line segment in the interior half-plane of the ray. Choose endpoints on the arc at distance of order $20h$ from the intersection, inside the ball. These segments and the intervening closed subarc have positive distance from the boundary. Follow this route with a chain of overlapping squares and transverse crossings, as in [geometry §3](geometry.md), forcing a join across each end strip. Choose the cover sufficiently fine to stay within the sector and within distance $1/4$ of the unit circle. Subdivide the route into short pieces of diameter less than $1/10$ and keep the chain for each piece in its $1/10$ neighbourhood. This fixes the passage order along the circular arc. At an intermediate square on the arc one may request both transverse directions for a later connection to the rest of the domain. The finitely many crossing events have a simultaneous lower bound by the same RSW, contact extension and FKG arguments. All sizes in lattice units are small enough for these estimates upon choosing $c$ small.

The open walk thus obtained separates the mark from the outside of the disk of radius two in these coordinates. To see this, close it by a purely exterior walk. Continue down the two last-contact rays to depth $12h$ below the chart origins, join to the exterior circular arc inside each small ball and follow the intervening exterior arc. The short joins can be chosen strictly in the exterior half-planes and at positive distance from the limiting rays after the initial descents. The last-contact property and sector accuracy keep these pieces outside the discrete cell polygon except at the contacts. This closed walk has winding number of absolute value one around the vertex. Indeed, each part within an intersection ball can be deformed there to the corresponding circular piece after sliding its endpoints within that ball. Along the remaining arc the ordered short pieces lie in balls missing the vertex, and one may likewise slide the join points and deform each piece to the arc. Equivalently, choose a parametrization following those pieces and deform by straight lines to the circle with matching breakpoints, keeping pointwise distances below one. This argument allows self-intersections. The walk misses the central disk of radius $1/2$, containing the mark for fine meshes. Every path from the mark escaping the outer disk must therefore meet the open portion.

Finally join the two marks' barrier targets through a fixed compact polygonal route in the continuum interior, just as in the far case of [geometry §3](geometry.md). For an original smooth mark retain its original barrier. On the event with the forced box open the actual path segments from each mark already reach their respective barriers unless a genuine connection exists. The joined barriers repair the connection. This proves (10) and hence (9) in the remaining case. Together with §2 this gives the full comparison and the input to [the likelihood bounds](family.md).
