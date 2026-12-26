# Analytic transfer to nonzero mass

Use [the signed estimates](screen.md) and [the critical coefficients](critical.md). We give the changes required to use [PC-14844, series §§1–3](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/22708931723bfb1c8a223903e730a9d693e0206a/series.md), abbreviated F. In particular there is a new terminal weight at a sign change. The two summability gains are different. The interior needs a positive power from subtraction at each isolated pair. Near the boundary it suffices to gain a small power in distance to the wall, paid for in part by the two marked points.

## 1. Uniform analytic bounds

At each real $|t|\le T$ write
$$
     S=a^2\sum_xY_x,\qquad
     B_0=a^4\sum_{x,y} C_{xy}\,\mathbf1_{\{\rho_{xy}\le c\min(\ell_x,\ell_y)\}},
       \qquad
     F_H(z)=E_t[H\exp(z S-z^2B_0/2)]
$$
where $E_t$ uses the two arc signs. Here $c>0$ is a small fixed number, $\rho_{xy}=|x-y|\vee a$, and $F_1$ uses the same cutoffs including the test sides. The joint weights are proportional to $\exp(h\sum\omega_x)$ on compatible spin and bond configurations. Thus $F_H/F_1$ at real $z$ equals $E_{t+z}H$, including with the deterministic plus centering and plus covariance.

The derivative of order $k$ at zero is the sum with weight $a^{2k}$ over labeled $k$-tuples of bonds, allowing repetitions, of
$$
   W=\sum_M \prod_{ij\in M}(-C_{x_ix_j})
                     E_t\!\left[H\prod_{i\,\mathrm{unmatched}}Y_{x_i}\right], \tag{7}
$$
where $M$ ranges over partial matchings using only the allowed pairs in $B_0$. This is F (9). Let $d_i$ be the distance to the nearest other label, truncated to $[a,b]$, with $d_1=b$ for $k=1$. Set
$$
    v_i=d_i\wedge m_{x_i},\qquad
    u_i=v_i^{-1}\max(1,v_i/\ell_{x_i})^{1-\gamma}.
$$
For mutual nearest pairs use the symmetric tie rule in F. A pair is interior if $\rho=\rho_{x_i x_j}<b$ and $\min(\ell_{x_i},\ell_{x_j})>K\rho$, with $K>2/c$ large. Put $D_{ij}$ equal to the minimum of these two clearances and all distances of either member to other labels outside the pair. Then for fixed $0<\alpha<\min(1/4,\nu)$,
$$
          |W|\le C^k k^{k/2}\prod_i u_i
                  \prod_{ij\ \mathrm{interior}}(\rho_{x_ix_j}/D_{ij})^\alpha.
                                                                   \tag{8}
$$

Indeed perform the grouping in F §1. For isolated interior pairs ($D_{ij}\gg\rho$) untouched by fixed matches outside the isolated-pair list, combine the matched and unmatched choices. Test $Y_{x_i}Y_{x_j}-C_{x_ix_j}$ on a hole of radius a sufficiently small fixed multiple of $D_{ij}$ and use the second line of (2). For each remaining unmatched singleton take a hole of radius a small multiple of $v_i$ and use the first line. Bounded lattice radii can be left exterior with the elementary cost. The shrinkage by mark distance only decreases the needed singleton radii. All holes have disjoint buffers as in F. An allowed fixed match costs $C/\rho_{xy}^2$, saving at least the factor $d_i/\rho_{xy}$ at its endpoint $i$ relative to $u_i\ge1/d_i$. Thus if an isolated pair is touched by a different fixed match we still gain its required power. The other interior pair factors are bounded below by a constant. There are at most $2^k k^{k/2}$ groups. This proves (8).

## 2. Integrating across the two marks

The integral of the products on the right of (8) is at most $C^k k^{k/2}$, as in F (11). Here are details accounting for the modifications. Spread each bond of a given orientation over its mesh cell and use both orientations. Let $\Sigma$ consist of $\partial D$ and all fixed tile sides. Up to constants, down to mesh cutoff, distance to the discrete contour and sides is distance to $\Sigma$, and the analogous statement holds at the marks. This uses the bounded mesh errors in the theorem. In every radius-$R$ square the area within distance $t'\le R$ of $\Sigma$ is at most $C R t'$, by covering the finitely many regular boundary and tile segments by bounded-slope graph charts.

Use $s=b/\sqrt{k}$ as length unit and extract $s^{-1}$ from each $u_i$ and $s^2$ from each area element. The rescaled host area is $O(k)$ and the same local strip bound holds. Write $w(x)$ for distance to the rescaled $\Sigma$ capped at one and $m(x)$ for distance to the two rescaled marks capped at one.

As in F, encode the remaining factors by at most one outgoing edge per vertex or a terminal. In the following comparisons the original cutoffs and decisions are taken at the lattice sites before spreading. A label with rescaled $d_i\ge1$ **or** with $d_i\ge m_{x_i}$ is terminal, with weight bounded by
$$
                         C w(x)^{-1+\gamma}m(x)^{-\gamma}.        \tag{9}
$$
Indeed when the mark is closer we used $\ell_{x_i}\le m_{x_i}$. No interior mutual pair with rescaled distance below one uses such a label. The bound also covers the coarse case $s<a$. The terminal integral is $O(k)$. Off the unit squares at the marks this is the usual strip integral. On dyadic shells of radii $r\le1$ at a mark the integral of $w^{-1+\gamma}$ is at most $C r^{1+\gamma}$ by the local strip bound. Multiplication by $r^{-\gamma}$ leaves a summable cost.

All remaining labels have exactly the weights of F §2. To specify the summability argument, an ordinary directed edge has degree one in distance to the target, or degree $\gamma$ with an extra $w^{-1+\gamma}$ at its source if $\ell_{x_i}\le(K+2)d_i$. For an interior mutual pair below length one use a degree $2-\alpha$ edge followed by degree $\alpha$ to a third vertex or a terminal of weight $C w^{-\alpha}$. This follows from the minimum in $D_{ij}$ and comparability of both members' distances to the third vertex or to the wall. All edge ranges are bounded by a fixed constant after spreading. The cycle and leaf integration in F uses only
$$
        \int_{|x-y|\le r} w(x)^{-1+\gamma}\,dx \le C r^{1+\gamma}
                \quad (0<r\le 1)
$$
for the boundary estimates. In particular a boundary source integrated against powers of total degree below $1+\gamma$ has bounded cost on the allowed range. A heavy edge followed by a light edge compresses to at most a logarithmic kernel, bounded by degree $\alpha$. No self-loop results. An all-regular two-cycle is excluded since a mutual pair would be interior or have a boundary edge. Thus each tree integration costs a constant per edge plus $Ck$ at its terminal, and each cycle costs at most $k$ times a constant to the power of its length. The extra singularity in (9) is used only at a terminal after the incoming trees have been integrated.

For $l$ edges and $j$ cycles this gives $C^k k^{k-l+j}$. The permutation count in F (12) bounds the sum of $k^j$ by $C^k k^l$ at fixed sources. Restoring $s^k$ gives the stated integral. For fixed $k$ the same finite sum of integrable majorants independent of mesh dominates the spread integrands. This includes cells touching the boundary or a forbidden diagonal and uses the limiting contour, tile sides and two limiting marks for the singularities.

It follows that
$$
                       |F_H^{(k)}(0)|\le C^k k!                    \tag{10}
$$
uniformly on the real base interval, and likewise for $F_1$.

## 3. Uniqueness

At criticality (3) and the plus covariance limits give convergence of (7) for separated limiting labels off sides. Take $c$ generically to avoid cutoff ties on positive measure sets, by Fubini. The integrability just proved gives convergence of every derivative at that base point for generic tiles. The estimate (10) supplies a common radius about **each** real base point on which $|F_H|\le 2$ and $|F_1-1|\le1/2$. Quotients agree on overlaps by agreement on the real axis. Hence the locally bounded analytic family has a unique limit on the connected neighborhood of $[-T,T]$, by normal families and the germ at zero. In particular $E_{t_a} H$ has a common limit for every sequence $t_a\to t$. For $\beta=\beta_c+ma$ the limiting $t$ is $2m/p_c$.

By the [interface comparison](https://github.com/JD-AI-Research-Labs/physics-commons-pc2571/tree/5495e5cbde6b59207687fe04fe3659beff8d54ba), the thermal family is tight in the original curve space and all its limits are equivalent to chordal $\mathrm{SLE}_3$. Thus the generic path words are continuity tests for all subsequential limits, as at criticality. In fact one only needs the hit bits. Choose a countable base of generic closed interior squares with arbitrarily small diameters around every interior point, whose interiors form a base. Joint hit laws for disjoint separated tiles follow from the words. For general tuples one can instead use fine grids shrunk into disjoint closed tiles, retaining only cells inside $D$. For any finite list of the open interiors to be tested, count a hit when one of the retained tiles lying inside it is hit. Take grids with mesh tending to zero, choosing offsets so no nonconstant portion of the random path lies on the grid lines. At each fixed mesh take the shrinkage down to zero through generic values. Every visit to an open interior gives a nonconstant subarc there and hence, for small mesh, a visit off grid lines in a cell contained in it. Thus the joint hit laws for the base agree. These determine the trace as a compact set since its portion in $D$ is dense in it. A simple arc from $A$ to $B$ has a unique oriented order once its trace and starting point are given. The inverse from traces is measurable by Borel injectivity on simple arcs modulo parametrization, or by following the unique order and approximating by successive small grid visits. This proves the claimed full-sequence convergence.
