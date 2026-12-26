# Marked conformal convergence can miss a forced excursion

Here we use the explicit approximation hypotheses in the [public PC-655 card](https://openrsi.foundation/openrsi-physics/#commons/p/PC-655). They require locally uniform convergence of the normalized inverse maps, convergence of the two marks in the plane and convergence of their images on the unit circle. Use the specified uniform curve metric in the original plane. We give **one sequence whose laws are not tight**. The example is independent of the value of the thermal parameter, even of the spin probabilities.

## 1. Square and channel

Let $D=(-1,1)^2$, $z_0=0$, $a=(0,1)$, $b=(0,-1)$, and $\delta=1/n$. Use integer lattice coordinates before scaling. Take the closed unit cells centered at sites of $[-n,n]^2$. The top of this base square has height $n+1/2$. Add a single narrow channel of cells above it, as follows. Put $J=\lfloor\sqrt n\rfloor$ and take $n$ sufficiently large.

* Use $2J$ vertical columns centered at horizontal coordinates $4j$, $0\le j<2J$. Each consists of cells centered at the indicated coordinate and all integer heights from $n+4$ to $2n$. Extend column zero down to $n+1$.
* For every $0\le j<2J-1$, connect columns $j$ and $j+1$ with a row of cells centered at horizontal coordinates $4j+1,4j+2,4j+3$. Use height $2n$ if $j$ is even and $n+4$ if $j$ is odd.

Scale the resulting union by $1/n$ to get $D_\delta$. The marks in physical coordinates are
$$
      a_\delta=\delta(4(2J-1)+1/2,\ n+7/2),\qquad
      b_\delta=\delta(1/2,-n-1/2).
$$
The first is a lower corner of the free end of the last column. Take the second on the bottom side of the base. Both are dual vertices and converge to the indicated marks. Both sign changes admit the usual interpretation even without different copies of a pin at a common exterior site. We use the bond-by-bond convention on the card.

The cells in the channel form a strip attached along just the bottom side of its initial cell. Nonconsecutive runs have a gap, with the three-cell corners of consecutive runs causing ordinary concave corners of the polygon. For instance, adding the cells in path order always attaches along one full side, with any additional corner touches already on that side. The same holds at the base. Thus each scaled polygon is a closed Jordan domain with no holes or point pinches. Its diameter is bounded by an absolute constant.

## 2. Checking both kinds of convergence

Every compact subset of $D$ is eventually in the base. Outside the closed square the channel accumulates only on a vertical segment above $a$, which has empty interior. Consequently the kernel with respect to zero is exactly $D$, also along every subsequence. By the Carathéodory kernel theorem the normalized inverse maps converge locally uniformly in the disc, and the forward maps $\phi_\delta$ converge on compact subsets of $D$ to $\phi$.

We justify the boundary image condition separately. On any compact subinterval of an open side of the limiting square avoiding $a$, the boundary maps on the corresponding parallel base sides converge to the limiting boundary map. Indeed, after translation by the side offset, extend by reflection across the straight segment, using reciprocal conjugation in the image. In a sufficiently small chart the maps on the inner half are uniformly bounded away from zero since a fixed small disc about zero has inverse image in a compact neighborhood of $z_0$ by the convergence already proved. Thus the reflected maps form a bounded normal family locally and the interior convergence identifies the extension. This also proves $\phi_\delta(b_\delta)\to\phi(b)$.

Fix any small $s>0$. On the upper polygonal arc between the two base points of horizontal coordinates $-s,s$ lies the entire channel for large $n$. In particular $a_\delta$ is on it. The images of the two bracketing points tend to $\phi((-s,1))$ and $\phi((s,1))$. By boundary homeomorphism $\phi_\delta(a_\delta)$ lies on the intervening arc of the circle **excluding** $\phi_\delta(b_\delta)$. Let $s\downarrow0$. This forces $\phi_\delta(a_\delta)\to\phi(a)$. Thus both the location and the specified prime-end image of each mark converge.

## 3. Failure of tightness

Every continuous path in the polygon from $a_\delta$ to $b_\delta$ must traverse the strip back to the base. More explicitly take transverse cross sections in each column at heights $5n/4$ and $7n/4$ before scaling. Each is a cut separating the two marks and the cuts are linearly ordered along the strip. One may also take the cross sections in the gaps **between** successive columns, along the connecting rows. To see the ordering directly, cut a connecting row at horizontal coordinate $4j+2$. Its two sides lie in the prefix and suffix of the chain of runs. No other contact of the two parts exists. Thus the successive hitting times of these cuts along a path from the last column have to occur in reverse row-index order, even for paths allowed on the polygon boundary. Consecutive rows are at alternating heights. There must be at least $2J-2$ disjoint successive traversals of diameter at least $1/2$ in physical coordinates, with shared endpoints allowed.

Any compact subset of the uniform curve space modulo increasing homeomorphisms has a common finite bound on the number of such traversals. Cover it by a finite net of radius $1/16$. For each representative net curve uniform continuity gives a positive minimum time for a displacement of $1/4$. A match within $1/10$ carries every ordered traversal of diameter at least $1/2$ to one of diameter at least $1/4$, with the same disjointness of time interiors. The finite net therefore suffices. The argument also covers curves identified at zero pseudodistance.

The spin interface lies on the sides of the cells, including the boundary sides, with the auxiliary resolution perturbing the drawing by $O(\delta)$ in the uniform metric. One may just collapse the short resolving arcs to their vertices. The ordered traversals thus persist at any fixed slightly smaller diameter threshold. For every compact set, every possible interface misses it at sufficiently fine mesh. In particular there is no weakly convergent subsequence in the usual Polish unparametrized curve space. Alternatively, without any compactness theorem, the sets of curves admitting a uniform match within $1/16$ to one of the first $N$ members of a countable dense list are open and exhaust the space. Each has probability zero eventually. Portmanteau rules out a weak limit.

## 4. A stronger approximation convention

The source [AIM problem 535](https://raw.githubusercontent.com/MColbrook/AIM/main/problems/535-the-thermal-near-critical-ising-spin-interface-limit.md) explicitly adds a crosscut accessibility condition. See also [Papon, §2.1](https://arxiv.org/pdf/2411.16452#page=5). For each small fixed circle about $a$, the mark must be connected in its neighborhood within the polygon to the specified last circular crosscut point in the bulk. In the example the final column must first be followed to the high connector, so this extra requirement fails. It is not a consequence of the two convergences in §2. The word “close” should therefore be interpreted carefully. The example answers the displayed map and mark conditions only, and uses no conformal transportation of the curves before measuring uniform distance.
