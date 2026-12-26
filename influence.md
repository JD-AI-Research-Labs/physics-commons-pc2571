# Local influence in a free FK-Ising graph

Use lattice units and max norm. Take a finite subgraph $G$ of the square grid, with its **free** FK-Ising law $\phi$ at $|p-p_c|\le M/n$. All radii are at most $C_0 n$, and constants may depend on $C_0,M$. We always take $n$ sufficiently large. A path uses actual open edges. Boundary vertices include all vertices of degree below four. Fix one endpoint $x=x_e$ of each edge $e$ and set $d_e=1+\mathrm{dist}(x,\partial G)$.

We adapt [Feng](https://arxiv.org/pdf/2610.32860), §§5.1–5.3 and 6.2–6.3. We use the following inputs with fixed enlargements of the scale and window constants.

* In a full square of radius $t$ the range of the central edge marginal as the rim partition varies is at most $C/t$ (Lemma 2.6(iii), Lemma 5.3).
* Given any exterior data in the presence of a full square of radius $K t$ around $x$, the probability of four alternating arms in the concentric annulus from $u$ to $t$ is at most $C (u/t)^{1+\epsilon}$ for $1\le u<t$ and some $\epsilon>0$. Here the conditioning is **outside the larger square**, with $K$ a sufficiently large absolute constant. This follows by the domain Markov property, ratio mixing (Theorem 2.C and (Mix)) and Theorem 5.1, absorbing changes to the first and last few lattice layers.
* In a full annulus of fixed dyadic shape a closed dual circuit occurs with probability bounded below even with both rims wired together (property (Ra)). One can use the middle of a thicker annulus to avoid rim conventions.

## 1. Localization without any regularity of the free boundary

Write $E_t$ for the edges of $G$ with both endpoints in the closed box of radius $t$ about $x$. Its artificial rim consists of vertices at radius $t$ in $G$. On $E_t$ allow arbitrary partitions of this rim, leaving all other vertices free. Write $J_e(t)$ for the interval between the least and greatest resulting means of $\omega_e$. This interval includes the mean given any data outside $E_t$.

Uniformly given the states outside a thick annulus of inner radius $u$ and outer radius $v\ge u$, the probability of an actual open traversal in $G$ is at most
$$
                         C(u/v)^\alpha,\qquad 0<\alpha<1.                   \tag{1}
$$
This holds also in a box with a wired artificial rim beyond the annulus. Indeed, condition outside one constituent dyadic annulus, including the inside hole. Its law is dominated by that on the **full** annulus with the two rims wired together. All connections induced by the conditioned edges occur at the rims. The latter comparison follows also by first closing the missing edges, then freeing their states and using positive association. The wired identification is used only for the law. The traversal event still requires a genuine path. A closed dual circuit in the full annulus blocks that path. Iterate over disjoint annuli with lattice buffers to get (1).

Define
$$
 w_\nu(d,t)=\frac{1}{d\wedge t}\left(1\wedge\frac d t\right)^\nu .
$$
We have
$$
                        |J_e(t)|\le C w_\alpha(d_e,t).                       \tag{2}
$$
For $t\le 16d_e$ use a full inner square of radius comparable to $t$ or the trivial bound for bounded $t$. For larger $t$, couple the free and rim-wired extremes monotonically. Explore the cluster of the artificial rim in the larger configuration from the outside, revealing the same edges in both samples with shared uniforms. Stop before revealing edges in $E_{2d_e}$ or as soon as the exploration is exhausted. In the latter case the unrevealed interior is cut off by edges closed in both samples, with identical free law. In the former case the two conditional expectations are in $J_e(2d_e)$ and the larger sample has an actual arm from the rim to radius $2d_e+1$. The successive choices of edges use only revealed information and fresh randomness, so the conditional laws after stopping are the usual laws given the respective revealed values. Now use (1). In particular no condition on the number of bonds at a corner or the orientation of a boundary segment occurs in (2).

## 2. Three event estimates

Let $r$ be an integer scale. The following bounds hold with $\nu=\alpha/2$ and $w=w_\nu$.

1. For an increasing event $B$ of the partition of the artificial rim induced **inside** $E_r$,
$$
                 |\mathrm{Cov}_\phi(\omega_e,1_B)|\le C w(d_e,r).           \tag{3}
$$
2. For $B$ the event of a connection between two boundary sets of $G$ at mutual distance at least $r$, the same estimate holds.
3. For $B$ the event of a connection between two boundary vertices both at distance at least $r$ from $x$, let $H$ be the event of this connection when all edges of $E_{\lfloor r/2\rfloor}$ are forced open. Then
$$
            |\mathrm{Cov}_\phi(\omega_e,1_B)|\le C w(d_e,r)\,\phi(H).         \tag{4}
$$
For (3) and case 2 put $H$ equal to the full space. For bounded $r$ use $B\subset H$. Otherwise put $L$ equal to the largest dyadic integer at most $r/64$. Write $B_t$ for the event tested after forcing $E_t$ closed, $B_0=B$. Decompose the indicator into $1_{B_L}$ and successive nonnegative increments $1_{B_{t/2}}-1_{B_t}$ for dyadic $1\le t\le L$, using subscript zero at the first step. The first term costs at most $|J_e(L)|\phi(H)$ in covariance, by conditioning outside $E_L$. Each increment is measurable outside $E_{t/2}$ and so costs at most
$$
            C w_\alpha(d_e,t)\,\phi(B\setminus B_t),                        \tag{5}
$$
by (2), or just the probability at $t=1$.

Put $D=d_e\wedge r$. We claim
$$
 \phi(B\setminus B_t)\le C\phi(H)
       (1\wedge(t/D))^{1+\epsilon}
       \left(\frac{t\vee D}{r}\right)^\alpha.                             \tag{6}
$$
Indeed, in case 1 at least two blocks on the rim are merged by restoring the interior. Two distinct exterior open clusters reach the small box from the rim. In the connection cases, take a simple witnessing path and its parts before the first and after the last restored edge. At least one of the resulting arms must reach radius $r/3$ since one target is at distance at least $r/2$. When $t$ is much smaller than $D$, **both** arms reach radius $D/2$, since all targets are on the boundary or the artificial rim. They are in distinct clusters after deletion since otherwise the connection would persist.

This gives a four-arm event between radii $2t+2$ and $\lfloor D/(8K)\rfloor$ when these are well separated. Two disjoint crossing clusters in that full annulus have a separating dual crossing on each side, by planar duality in the two regions between their open crossings (as in Feng, Lemma 5.6). Even in case 1 only edges inside $E_r$ matter here. The first factor follows by conditioning outside the full square of radius $\lfloor D/4\rfloor$, using the four-arm input. At larger radii from $2(t\vee D)+2$ to $r/3$ use (1) on the single necessary arm. The regions, including the buffer needed for mixing, are disjoint, and $H$ depends only on edges outside both. Successive conditioning therefore gives the product. Empty ranges of scales cost at most a constant adjustment.

For $t\le D$ summing (5) with (6) costs at most $C\phi(H)D^{-1}(D/r)^\alpha$ by the strict inequality $1+\epsilon>1$. For $t>D$ each scale costs at most the same bound, and we absorb $1+\log(r/D)$ by halving $\alpha$. This proves all three assertions.

## 3. Two consequences

For any two distinct edges at separation $s=1+|x_e-x_f|_\infty$,
$$
 0\le \mathrm{Cov}_\phi(\omega_e,\omega_f)
                  \le C w(d_e,s) w(d_f,s).                                 \tag{7}
$$
For large $s$ condition on the edges of $E_{\lfloor s/4\rfloor}$ about $e$. The conditional expectation of $\omega_f$ is increasing in the induced rim partition by the domain Markov property and comparison of wirings. Its range has length at most $C w(d_f,s)$ by (2) in the disjoint box around $f$. Integrate the covariances of its level sets using (3). Nonnegativity is FKG. Bounded $s$ is immediate.

Suppose $G$ has diameter at most $C_1 r$, and for each $1\le b\le r$ at most $C_1 r b$ edges have $d_e\le b$. For any two boundary sets separated by at least $r$, case 2 gives
$$
 0\le \frac{d}{dp}\phi(B)
   =\frac{\sum_e\mathrm{Cov}_\phi(\omega_e,1_B)}{p(1-p)}
   \le C r.                                                                \tag{8}
$$
The equality follows by differentiating the finite random-cluster weights. Sum $C r b\cdot b^{-1}(b/r)^\nu$ over dyadic depth classes, and add $O(r^2)$ deeper edges each costing $O(1/r)$. In particular, if the critical probability is bounded below, the same is true up to a sufficiently small fixed multiple of $1/r$ on either side. The estimate uses absolute error only. For the small probabilities of connecting **individual** marked vertices, (4) and the [relative estimate](geometry.md) are needed.
