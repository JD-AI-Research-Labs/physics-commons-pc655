# Estimates with two boundary sign changes

Use the regular approximations of the [positive theorem](README.md). Write $a$ for mesh in the proof and $A,B$ for the two limiting marked points. Use max norm unless indicated otherwise. All constants for scales below a fixed small cutoff may depend on the domain and a fixed thermal window $|t|\le T$. Work in physical units. In the Edwards–Sokal law let $p=1-e^{-2\beta}$ and $h=\log(p/(1-p))=h_c+ta$. We include all bonds incident to an unpinned site, hence also the bonds to prescribed spins. Given spins, the indicators $\omega_x$ for bonds with midpoints $x$ are independent, with parameter $p$ on agreeing bonds and zero elsewhere.

Compare to the host with **all pins plus**, denoting its expectation by $E_+$. At each real base value $t$ set
$$
      Y_x=(\omega_x-E_+\omega_x)/a,\qquad C_{xy}=E_+[Y_xY_y].
$$
These are also the centering and subtraction used for the Dobrushin law. This choice controls the response to a change in distant pins without inserting a sign change inside any hole.

We refer to [PC-14845](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/tree/47c806621f3b154caae9a94ebdf5ddcdafdd1548) as SP. Only its **interior** screening, arm and reconstruction results are needed as inputs. In particular we use the following estimates.

* In a full interior square of radius $v$ with arbitrary prescribed spins, the absolute mean of $Y_x$ at its center is at most $C/v$. For $\rho=|x-y|\vee a\ll v$, the absolute mean of $Y_x Y_y-C_{xy}$ is at most $C\rho^{-2}(\rho/v)^\eta$ for some $\eta>0$. Also $|C_{xy}|\le C/\rho^2$ for such bulk pairs, including repetitions. These are [SP, (S1)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/screen.md#2-conditional-means-of-the-marks) and the bulk bound there. The host can have arbitrary shape outside the square. In detail the proof uses the bounded marginal density on an inner square depending only on the ordinary connection partition. The all-plus centering law on this square is a mixture of ordinary FK wirings. Equivalently first use a larger plus square as reference. The shift of each mean is $O(1/v)$ by averaging the single estimate over the host exterior, and the change in pair subtraction satisfies the pair estimate by the same averaging, with $\eta<1$. The cross terms involve the single estimate.
* Four contour traversals between radii $u$ and $v$ with a fixed **interior** buffer have probability at most $C(u/v)^{q_0}$ for some $q_0>2$, including arbitrary spin pins outside the buffer, by [SP, (A1)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/arms.md). One may resolve the contours by a fixed local rule with plus to the left, taking the priority on the distinguished path in the question. Traversals count the actual disjoint strand portions of that drawing, with separated passages through the same lattice vertex.

## 1. A monochromatic wall of any shape

A hole of radius $v$ is a square clipped at the physical boundary. Condition on the exterior, including the spins on the separating vertex layer. Denote the prescribed artificial spins by $\tau$. Allow bounded mesh shifts of the layer, leaving the central bonds inside. Suppose the physical pins in the hole are all plus or all minus. Write $\lambda$ for the distance of $x$ to the physical contour, truncated below at $a$.

We use a circuit estimate. In a full square of radius $v$ with arbitrary external spins, an eight-neighbor chain of minus spins from $O(u)$ to $c v$ costs at most $C(u/v)^\eta$ for $a\le u<v$ and fixed $c>0$ small. Indeed, each buffered square annulus of a fixed shape in between has conditional probability bounded below of a **nearest-neighbor** plus spin circuit. For the latter comparison put all surrounding spins minus on both rims. Use FK crossings, first isolating the middle by two dual circuits, then finding an open primal circuit there. One can explore the first dual barriers from the respective rims and use crossings in the untouched middle. The three buffered annular tests have uniformly positive probabilities by the thermal RSW bounds used in [SP, screening §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/screen.md#1-local-domination). The open circuit cluster then has fair sign. Spin monotonicity gives the same lower bound for arbitrary exterior signs. Iterate on disjoint annuli. A diagonal step cannot cross a nearest-neighbor circuit without visiting a vertex of it. With arbitrary extra plus pins, the minus-chain upper bound persists by monotonicity, also if one intersects the box with an arbitrary domain with plus physical pins. Indeed put minus on the artificial outside, then fix all missing sites plus, which can only lower the probability.

Consequently any contour traversal from $O(u)$ to $cv$ in the hole costs at most $C(u/v)^\eta$ under arbitrary artificial pins. Flip both signs if the wall is minus. Along the minus bank there is an eight-neighbor path inside, because the exterior physical sites are plus. This includes motion on the wall itself.

The conditional mark bound is
$$
     |E_v^\tau Y_x|\le C v^{-1}\max(1,v/\lambda)^{1-\eta}.       \tag{1}
$$
In the bulk use the first input in a smaller square. For $v\gg\lambda$, again make the physical pins plus. Compare any two artificial conditions, one of which may be drawn from the all-plus host. Couple both, and the law with all artificial pins minus, by revealing the latter's minus cluster from the artificial boundary and its incident neighbors. Use common sequential uniforms and the same adaptive order for all samples. The third law stays below both by spin monotonicity. Stop on reaching distance $C_1\lambda$ of $x$, choosing $C_1$ sufficiently large. On a miss, the inner edge of the exploration consists only of spins plus in all three laws. The unexplored interior laws thus coincide, and so do the conditional expectations of the mark. On a hit, the probability costs $C(\lambda/v)^\eta$ by the minus-chain bound. The remaining conditional means are each bounded by $C/\lambda$ by the interior bound at a small fraction of $\lambda$, or the elementary bound $1/a$ right at the wall. The exploration uses only revealed values, leaving the usual Gibbs laws on all unqueried spins. Averaging proves (1), since the comparison host has centered mean zero and the mark is invariant under spin reversal.

## 2. Signed estimates for the marked path

Take finitely many closed interior square tiles at positive separation. Record in order the ones visited by the path from $A_a$ to $B_a$, contracting consecutive equal symbols. Include the empty and one-letter words. Take any function $H$ of that word, of magnitude at most one. Choose a fixed small scale $b$ below the preceding cutoffs so no hole of radius at most $b$ can meet two tiles.

Put $\ell_x$ equal to the distance to the physical contour and tile sides and $m_x$ the distance to $\{A_a,B_a\}$, both truncated to $[a,b]$. Thus $\ell_x\le m_x$. A square of radius $\epsilon m_x$ at $x$ for sufficiently small fixed $\epsilon$ has only one physical pin sign if it meets the wall. This follows from the marked chart and arc separation conditions. Use pointwise bounds if $m_x/a$ is bounded. In any smaller hole record all oriented pairings of strand ends at the artificial cut, tagging each connection with whether it visits the one possible tile. Call this $J_v$ for a hole of radius $v$. There are no physical endpoints inside. One can cut between consecutive faces of the spin lattice across bonds in the fixed separating layer, keeping also the physical pins in each clipped face. Exterior connections and these records in any disjoint holes determine the distinguished word by following the strand from its prescribed start.

For some $\gamma\in(0,1/4)$ and $\nu>0$, uniformly in exterior pinning,
$$
\begin{aligned}
 \|E_v^\tau[Y_x\,\mathbf1_{\{J_v\in\cdot\}}]\|_{\rm TV}
     &\le C v^{-1}\max(1,v/\ell_x)^{1-\gamma},\\
 \|E_v^\tau[(Y_xY_y-C_{xy})\,\mathbf1_{\{J_v\in\cdot\}}]\|_{\rm TV}
     &\le C\rho^{-2}(\rho/v)^\nu
       \quad(\rho\ll v,\quad \ell_x\ge 10v).
\end{aligned}                                                    \tag{2}
$$
The norm tests bounded functions of magnitude at most one. Here $v\le\epsilon m_x$ in the first estimate. The second just needs an interior hole in a region of constant tile status with the displayed clearance.

For clarity, telescope the record against successive deterministic fillings centered at $x$, from mesh size up to a small fraction of $v$, as in [SP, (A3)–(A4)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/arms.md#2-a-local-change-of-the-drawing). For radii $w,2w$ replace the inside spins by plus, keeping the boundary layer, so each difference is exterior to the smaller hole. Write $L=\ell_x\wedge v$. A change requires at least one traversal from $O(w)$ out to order $v$. When $w\ll L$, it also requires four traversals up to a small fraction of $L$, since zero or two ends of the unchanged strands there force the outer pairing, and the intervening square has constant tile status. Thus the probability costs at most
$$
          C(w/L)^{q_0}(L/v)^\eta\quad(w\le L),
      \qquad C(w/v)^\eta\quad(w>L).
$$
Leave constant factor gaps and condition on the outer traversal before applying the bulk estimate. The initial comparison to the actual drawing obeys the same rule. Multiply by (1) at $w$, using $1/a$ initially. The sum through $L$ costs $C L^{-1}(L/v)^\eta$ and the remaining scales at most that times $C(1+\log(v/L))$, including the final filled term. Decrease $\gamma$ to absorb the logarithm.

For the pair start at radius $C_2\rho$ with $C_2$ large. In the first comparison a change needs four traversals out to order $v$ in the unchanged annulus outside $C_2\rho$. Given the exterior of two disjoint holes of small radius proportional to $\rho$, the first bound of (2) costs at most $C/\rho$ per mark against their pairing records. The deterministic replacement omits both holes entirely. The four-traversal indicator is exterior and the subtraction itself costs $C/\rho^2$. Thus the first comparison costs at most $C\rho^{-2}(\rho/v)^{q_0}$, using elementary bounds for bounded $\rho/a$. Later comparisons cost $C\rho^{-2}(\rho/w)^\eta(w/v)^{q_0}$ by the bulk conditional input. Including the final filled term gives the second line. For several disjoint holes the bounds multiply by conditional independence, even for joint tests of their records.
