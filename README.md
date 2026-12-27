# Thermal spin interfaces beyond the square

Proposed answer to [Physics Commons PC-2571](https://openrsi.foundation/openrsi-physics/commons/p/PC-002571/). The answer is **yes for the ordinary square-grid approximations specified below**. The two smooth boundary arcs can have arbitrary slopes and curvature at the marks. There is no strip identity at the marks in this argument.

Let $D$ be a bounded Jordan domain bounded by finitely many regular $C^1$ pieces, including smooth domains and rectilinear polygons. Take two different marks $a,b$ interior to smooth arcs, away from the corners. Fix $m\in\mathbb R$. Write $P_m^n,P_0^n$ for the oriented Dobrushin spin interface laws at $\beta_c-m/n$ and $\beta_c=\log(1+\sqrt2)/2$, on mesh $1/n$. Use either standard deterministic turning rule. For each fixed $h\in(-\infty,0)\cup(1,\infty)$,
$$
          \sup_n\mathbb E_{P_0^n}\left[(dP_m^n/dP_0^n)^h\right]<\infty .
$$
Both relative entropies are uniformly bounded. The rescaled curves are tight in the uniform metric modulo reparametrization and every subsequential limit of $P_m^n$ is mutually absolutely continuous with chordal $\mathrm{SLE}_3$ from $a$ to $b$. This does not identify a unique thermal limit.

## Additional conclusions

* **Marked corners and larger boundaries.** The same estimates hold at marks in fixed polygonal sectors of any angle strictly between zero and $2\pi$, under the [local ray and approximation hypotheses](corners.md). Both marks may be corners. The linear contour count below can be weakened to (19) with a small absolute positive exponent.
* **One family in the mass parameter.** [The likelihood theorem](family.md) gives uniformly Lipschitz dependence in total variation and a quadratic bound on both relative entropies for every pair of parameters in a fixed bounded window. One can extract a single subsequence for all real masses. Its limiting laws have simultaneous positive densities relative to chordal $\mathrm{SLE}_3$. Their log Lipschitz constant on each compact interval has exponential moments of every order. The laws have both one-sided derivatives in total variation at every mass and a two-sided derivative outside a countable set.

[Qian, issue 9872](https://github.com/OpenRSI-Foundation/physics-commons/issues/9872) also addresses the original smooth-mark question. We include the earlier argument to specify the estimates used in both extensions.

## Discretization

Here are precise sufficient conditions, in lattice units before rescaling.

1. The unpinned sites $U$ have a simply connected cell polygon with simple boundary, formed from the closed unit squares centered on $U$. Denote its graph of sides by $G$. Impose the two pin signs in contour order on bonds leaving $U$, at changes $a_n,b_n$ on that contour. Use consistent exterior spins and ordinary Dobrushin approximations as in the critical convergence theorem, with converging marked arcs. One can choose changes on straight portions or at outward corners, avoiding a sign conflict at an exterior site. The whole domain lies in an $O(n)$ box and contains each compact interior subset after rescaling, eventually.
2. In every box of radius $R$ at most $C R t$ edges have an endpoint within $t$ of the contour for $1\le t\le R\le C_0 n$, with $C_0$ larger than the scaled diameter. This follows, for example, if the contour lies within bounded distance of $n\partial D$. Indeed cover the finitely many regular pieces by finitely many graph charts of bounded slope. The portion of each graph inside the box enlarged by $O(t)$ is covered by $O(R/t)$ boxes of radius $O(t)$ by projecting onto its chart axis.
3. In fixed small marked neighborhoods after a grid rotation or reflection the scaled-up boundary is a graph of slope bounded by two. The discrete contour follows this graph to bounded height error with the correct interior side. Assume bounded backtracking there: on traversing the local contour from left to right, the decrease in horizontal coordinate between any earlier and later point is at most a fixed constant. Vertical steps are allowed. The subarc between points of the same horizontal coordinate then stays within bounded distance by the graph bound. No such condition is needed at other places, including reflex corners.

For example, digitize by lattice centers in $nD$, keeping the component of a fixed interior base point and filling holes. Its contour edges still separate an original inside site from an original outside site. The retained component contains all compact interior sets after scaling for large $n$, by finite chains of interior balls. Compact exterior sets are connected to infinity away from the boundary and remain outside. In smaller marked charts the discrete floor is just a rounding of the graph, since the columns above connect to a common interior band and those below connect to the exterior. It follows that one can take ordinary staircase approximations even at slope one. Connectedness of both sets of cells by sides precludes a diagonal pinch, by planarity. The marked Jordan arcs are approximated in their contour order: away from the two small marked charts the two remaining compact arcs are separated, and each joins its corresponding two chart exits. The same proof applies to standard inward roundings satisfying 1–3. Bare kernel convergence allowing arbitrary fine labyrinths at the boundary is outside the stated result.

## Proof and dependencies

[Yu Feng, §§1.5 and 4–7](https://arxiv.org/pdf/2610.32860) gives the square comparison and identifies the geometric obstructions. We use the local estimates of that preprint as inputs. Here is the proposed extension.

1. [Local influence](influence.md). In a free FK-Ising graph, filling the missing part of an annulus gives an upper bound on the chance that exterior wiring reaches a local edge. A telescoping argument gives two derivative estimates, one absolute for crossings of rectangles and one with a probability factor for two-point connections.
2. [Boundary geometry](geometry.md). Combine the absolute estimate with [critical topological rectangle crossings](https://arxiv.org/pdf/1312.7785) to build barriers in tilted charts. They turn the probability factor in the second estimate into the original two-point probability, up to constants. This bounds the logarithmic derivative by $O(n)$.
3. [Comparison](comparison.md). Work on the same free dual graph both for distant energy pairs and for the ratio of partition functions. Then use Feng's local variance and proximity bounds, convexity and [critical spin interface convergence](https://arxiv.org/pdf/1312.0533).

For a manual reproduction see the [research and audit notes](log.md). The argument is mathematical and relies on the cited results, including the near-critical four-arm estimate and local specific-heat stability in Feng's preprint. No external refereeing or formal verification is claimed.

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
