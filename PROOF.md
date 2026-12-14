# Complete Group Observables in General Relativity

**Research proof draft — 2026-12-15**

## Abstract

We study complete classification of smooth Lorentzian spacetimes up to global isometry using group-valued observables, as proposed in Problem 6 of Panagiotopoulos, Sparling and Christodoulou, Phys. Rev. Lett. 131, 171402 (2023). We connect a coordinate-independent set of idealized free-fall data to complete orbit observables. For a connected framed spacetime, the validity and endpoint coincidence of finite sequences of geodesic segments, chosen from four fixed linearly independent timelike directions, determine the full metric. Four directions are minimal for this particular protocol. Changes of initial event and frame have explicit transformations on the data. For smooth Lorentzian metrics on a fixed connected four-manifold, a Borel encoding of these data yields a complete orbit observable for any Polish group containing a closed discrete copy of the free group on two generators, including the proper orthochronous Lorentz and Poincare groups. On the full class on R^4 (also its vacuum subclass with zero cosmological constant), the allowable almost-connected locally compact Polish groups are precisely the nonamenable ones. Technical descriptive-set-theoretic arguments support these statements; they are not additional physical claims. The group action on the final encoding is distinguished from an actual change of local reference frame. This draft is for independent proof and novelty review, not a claim of peer-reviewed acceptance or an algorithm guaranteed to terminate.

## 1. Setting and main statements

Let M be a fixed connected, Hausdorff, second-countable smooth four-manifold without boundary admitting Lorentzian metrics. Let X(M) denote all smooth metrics of signature (-,+,+,+), with the compact-open smooth Borel structure. Write g ~ h if there is a global diffeomorphism F:M -> M satisfying F* h = g. A spacetime here is the entire manifold with its metric, not merely a local germ; no geodesic completeness, global hyperbolicity, field equation, or maximality is assumed. We use the full orthonormal-frame bundle when no orientations are stipulated. The sign convention is c=1. The metric space X(M) is standard Borel: the signature condition can be tested on a countable compact exhaustion using uniform nondegeneracy and signature on each compact set.

A complete G-observable is a Borel map B:X(M) -> Y for a Borel action of a Polish group G on a Polish space Y, such that

$$g_1\sim g_2\iff \exists L\in G:\ B(g_2)=L\cdot B(g_1).$$

It need not assign identical codes to all isometric metrics. This is an orbit invariant, not a real-valued complete invariant and not a finite list of conserved charges.

**Theorem A (physical data).** For a connected framed four-dimensional Lorentzian manifold, validity and endpoint coincidence of finite signed proper-time geodesic sequences in four fixed independent timelike directions determine the framed metric up to isometry. In this fixed-direction protocol, fewer than four directions are insufficient on the unrestricted metric class. Using arbitrary unit timelike directions, rebasing and Lorentz frame changes give an explicit necessary and sufficient criterion for unframed global isometry. The data can be encoded in countably many bits in a Borel fashion.

**Theorem B (complete group observables).** If G contains a closed discrete subgroup isomorphic to F_2, there is a complete G-observable on X(M) that factors through the countable physical data of Theorem A. In particular, SO^+(1,3) and ISO^+(1,3) are admissible target groups. The action on the final closed-set code is an abstract encoding action, not asserted to equal a physical Lorentz transformation on the original unbased measurements.

**Theorem C (which groups work).** On X(R^4), and on its full zero-cosmological-constant vacuum subclass, an almost-connected locally compact Polish group admits a complete Borel group observable if and only if it is nonamenable. For arbitrary fixed M, the sufficient direction of Theorem B holds; the necessity statement requires the complexity lower bound established here on R^4 (or another class in which that lower bound has been proved). Almost connected means G/G^0 is compact, with G^0 the identity component. No claim is made that every nonamenable Polish or countable group is sufficient.

## 2. The free-fall data and reconstruction

Fix p in M and an orthonormal frame e:R^{1,3}->T_p M. Choose the four unit timelike vectors

$$v_0=(1,0,0,0),\quad v_1=(\sqrt 2,1,0,0),\quad v_2=(\sqrt 2,0,1,0),\quad v_3=(\sqrt 2,0,0,1).$$

A word w=((a_1,t_1),...,(a_n,t_n)) instructs the observer to follow the geodesic with initial velocity e v_{a_1} for signed proper time t_1, parallel-transport the entire frame along the segment, and repeat from the resulting event and frame. Negative parameters allow reverse traversal. Include the empty word. Let W be the disjoint union of the Euclidean parameter spaces of all finite direction strings. Let V_g be the valid words, and P_g(w), e_w the endpoint and transported frame for valid words. Define

$$K_g(w,w')=\mathbf 1\{w,w'\in V_g,\ P_g(w)=P_g(w')\}.$$

In particular, K_g(w,w)=1 detects validity. By smooth ODE dependence on initial conditions, V_g is open in W, and P_g and e_w are smooth on each component of V_g. The collision relation is closed relative to V_g x V_g.

### 2.1 Coverage

Reachability is symmetric: reverse the segment order and negate the signed times, using the frame transported to the endpoint. It is transitive under concatenation when the second word is executed in that frame. From any reachable event x with transported frame e_w, the map

$$\Phi_w(s)=P_g\big(w(0,s_0)(1,s_1)(2,s_2)(3,s_3)\big)$$

is smooth near s=0, with derivative whose columns are e_w v_a. The derivative is invertible. Thus reachable events form an open subset of M. To see its complement is open, use the inverse function theorem at any x in the complement with an arbitrary frame f: if a nearby point y in this local coordinate neighborhood were reachable with a frame different from the transported f, reversal with the latter frame would not necessarily be among the four allowed directions. Instead use the following control argument, which avoids this hidden frame issue.

On the orthonormal-frame bundle, the four allowed horizontal vector fields H_{v_a} span the horizontal distribution. Their finite local flows define an orbit in the sense of the Stefan-Sussmann orbit theorem. The orbit tangent contains the four horizontal vector fields at every point of the orbit. It is invariant under flows of their smooth linear combinations (the orbit theorem). Any piecewise smooth base path starting at p has a horizontal lift with velocity a time-dependent linear combination of these four fields, because v_a span R^4. Equivalently, an integral curve of the time-dependent combination stays in the same orbit, by uniqueness in local orbit charts; this is the standard reachability consequence of the orbit theorem. Every event in the connected manifold can be joined to p by a piecewise smooth path. Its horizontal lift exists on each compact path segment by the linear parallel-transport equation. Therefore the projection of the orbit is all M, and every event is the endpoint of a finite word in the four fields. This proof does not require a globally complete geodesic flow.

### 2.2 Reconstruction and the global isometry criterion

Suppose two framed manifolds have identical K. The validity domains agree and the map

$$F(P_1(w))=P_2(w)$$

is well-defined and bijective by coverage and coincidence. In the charts Phi_w, it is Phi_{2,w} composed with the inverse of Phi_{1,w}; it and its inverse are smooth. At the endpoint of each word,

$$dF(e_{1,w}v_a)=e_{2,w}v_a.$$

Since the four vectors are a basis and both transported frames are orthonormal, F preserves their common Gram matrix eta(v_a,v_b). Thus F* g_2=g_1 everywhere, and the derivative at the empty word sends e_1 to e_2. Conversely, a framed isometry preserves geodesics, signed proper time, parallel transport, existence of segments, and their coincidences, so K agrees.

For a local coordinate system x and event q=P_g(w), the inverse chart of Phi_w defines four signed times s_a(q,q') for nearby q'. The metric is recovered by

$$g_{ij}(q)=\left.\sum_{a,b}\eta(v_a,v_b)\,\frac{\partial s_a(q,q')}{\partial x'^i}\frac{\partial s_b(q,q')}{\partial x'^j}\right|_{q'=q}.$$

### 2.3 Minimality in this measurement protocol

With k<4 fixed directions in Minkowski space from the origin, every word lies in the proper linear span S of those directions and parallel transport leaves the starting frame unchanged. Choose a smooth compactly supported real function sigma supported in an open ball disjoint from S so that the conformally modified metric exp(2 sigma) eta has nonzero curvature somewhere. It is identical to eta near S, so each of the same finite words exists with exactly the same trajectory and transported frame. All coincidence data agree, although the metrics cannot be isometric (one is flat and the other is not). Hence four directions are necessary on the unrestricted metric class, for this particular fixed-direction protocol. The counterexample does not prove minimality within the vacuum-only subclass, under other measurement protocols, or when additional independent frame rotations are allowed.

### 2.4 Removing the initial observer

Enlarge W to allow arbitrary unit timelike directions, including both time orientations, or equivalently signed times and a future-directed direction in a chosen frame. Call the resulting data K-hat. If u is valid, then the rebased, reframed data obey

$$\widehat K_{q,e_u L}(w,w')=\widehat K_{p,e}(u(Lw),u(Lw')),$$

where q=P_g(u), L is in O(1,3), and Lw acts on each direction (with the corresponding time-sign change if needed). For consistently space- and time-oriented frames and orientation-preserving isometries use SO^+(1,3). The four-direction data already suffice for reconstruction; the enlarged set makes this covariance formula direct. Consequently, two unframed connected spacetimes are isometric iff there are a valid u and a frame transformation L such that the rebased data agree. Necessity follows by choosing a word reaching the image of the other initial point; sufficiency follows from the framed reconstruction. A frame transformation alone cannot, in general, change the base event.

### 2.5 Countable Borel encoding

For each component of the word parameter space choose a countable family of compact boxes with interiors forming a base, including the singleton empty word. For the enlarged word space use compact coordinate boxes in countably many charts of the timelike direction hyperboloids. Enumerate these as C_i. Record

$$A_i=\mathbf1\{C_i\subset V_g\},$$

$$B_{ij}=\mathbf1\{A_i=A_j=1,\ \exists(w,w')\in C_i\times C_j:\ P_g(w)=P_g(w')\}.$$

The A_i recover the open domain V_g as the union of interiors of valid boxes. For valid words, coincidence is recovered by checking whether every pair of valid boxes containing the words in their interiors intersects the collision relation. Noncoincident endpoints admit a product neighborhood disjoint from that relation. Thus the sequence k=(A_i,B_ij) recovers K exactly.

Fix an initial point in M and select an orthonormal frame Borelly in g: enumerate rational coordinate vectors to find a timelike vector, normalize it, then perform Gram-Schmidt in its positive-definite orthogonal complement using a rational spanning list. On each choice stratum the frame depends continuously on the metric; hence the resulting selection is Borel. For independently variable initial frames the validity domain is jointly open in (g,e,w) on the appropriate frame parameter space. The property that a compact box is valid is open there. On this open set the minimum over two compact boxes of an auxiliary metric distance between their endpoints is continuous. Therefore B_ij, which tests whether this minimum is zero, is Borel, and so is k:X(M)->2^N. The arbitrary auxiliary distance used to test equality does not enter the value of k. No claim of finite-precision experimental recoverability is made.

## 3. From physical data to a complete group observable

Appendix A constructs a Borel reduction r:X(M)->2^{F_2} of global isometry to the F_2 Bernoulli-shift orbit relation E_infty. We require the final map to factor through k, not merely to be defined using an original coordinate representative g.

### 3.1 A Borel factorization lemma

Let X,Y,Z be standard Borel spaces, let k:X->Y and r:X->Z be Borel, and let E be a countable Borel equivalence relation on Z. Assume k(x)=k(x') implies r(x) E r(x'). Then a Borel map b:Y->Z (when Z is nonempty) exists with b(k(x)) E r(x) for every x.

Proof. Define the analytic relation R(y,z) iff there exists x with k(x)=y and z E r(x). Each nonempty section R_y is exactly a single E-class, hence countable. It is NOT enough to apply Lusin-Novikov directly to R, since R need not be Borel. Define the coanalytic superset

$$C=\{(y,z):\ \forall z'\ (R(y,z')\Rightarrow z E z')\}.$$

It contains R. By the reflection theorem for analytic sets with countable sections (Srivastava, A Course on Borel Sets, Theorem 5.10.2), there is a Borel H with R subset H subset C and countable sections. For y in k(X), H_y=R_y: membership in C forces every element of H_y to lie in the one genuine E-class. Lusin-Novikov uniformization applied to H supplies countably many partial Borel maps enumerating its sections. Choose the first defined value, and use a fixed default in Z when H_y is empty. This defines Borel b and proves the assertion. No Borel transversal of E is constructed.

Apply the lemma with E=E_infty. Equality of k implies framed isometry by Section 2, so b(k(g)) is a valid orbit representative of r(g). In particular,

$$g_1\sim g_2\iff b(k(g_1))\ E_\infty\ b(k(g_2)).$$

### 3.2 An explicit target G-action

Fix a closed discrete subgroup Gamma<=G isomorphic to F_2, with a fixed isomorphism. Use the Effros Borel space of closed subsets of G (with a standard Polish realization) in two factors. For alpha in 2^Gamma set

$$J(\alpha)=\big(\Gamma,\{\gamma\in\Gamma:\alpha(\gamma)=1\}\big).$$

The second set is closed because Gamma is closed and discrete. J is Borel: hitting an open set amounts to the existence of a member of a countable specified subset of Gamma. G acts by simultaneous left translation. If h J(alpha)=J(beta), then h Gamma=Gamma, hence h belongs to Gamma, and the second coordinate asserts exactly beta=h alpha in the shift convention (h alpha)(gamma)=alpha(h^{-1}gamma). The converse is immediate. Define

$$\boxed{\mathcal B_G(k)=J(b(k)),\qquad g_1\sim g_2\iff\mathcal B_G(k(g_2))\in G\cdot\mathcal B_G(k(g_1)).}$$

This proves the connection between the free-fall reconstruction and the abstract group classification, conditional only on the standard classification theorem and the detailed reduction in Appendix A. The Effros space is standard Borel and the left action Borel; a compatible Polish realization for this Borel action can be used if a continuous Polish G-space is required. For locally compact G use the compact metrizable Fell hyperspace of closed subsets, including the empty set; left translation is continuous in that topology.

SO^+(1,3) contains SO^+(1,2), isomorphic to PSL(2,R). The two unipotent matrices [[1,2],[0,1]] and [[1,0],[2,1]] generate a discrete free subgroup in PSL(2,R): the ping-pong domains on the real projective line are |x|>1 and |x|<1, with nonzero powers of the first and second matrices sending the opposite domain into their own. Discreteness follows from integer entries. This subgroup is closed (a discrete subgroup of a Hausdorff topological group is closed). The same subgroup embeds in ISO^+(1,3) via its Lorentz factor.

## 4. Which groups admit complete classification?

For the unrestricted class on R^4 and the full vacuum subclass, Appendices A and B give E_GR ~_B E_vac ~_B E_infty. We need both bounds for the following necessary-and-sufficient statement, not merely nonsmoothness.

If G is almost-connected, locally compact, Polish and nonamenable, Rickert's theorem provides a discrete F_2 subgroup; Section 3 proves sufficiency. Conversely, for a locally compact amenable Polish group, each Borel orbit relation is essentially amenable (Kechris, *Countable Borel Equivalence Relations*, Proposition 9.6 in the online course notes). Amenability of countable Borel equivalence relations is preserved under Borel reduction; E_infty is not amenable, as witnessed by the Bernoulli action of F_2 on its conull free part with invariant probability. Thus E_infty cannot reduce to an orbit relation of an amenable locally compact group. This proves Theorem C for the specified classes. No general amenability-implies-hyperfiniteness assertion is used.

| Target symmetry group | Complete classification on the stated class |
|---|---|
| SO^+(1,3), ISO^+(1,3), SL(2,R), SL(2,C), SO_0(2,4) | Yes |
| SO(3), U(n), Euclidean group, Galilei group, locally compact abelian groups | No |
| General Polish group containing a closed discrete F_2 | Yes |
| Arbitrary nonamenable groups without the above assumptions | Not classified by this theorem |

The result concerns the classification capability of group actions on encoded observables, not the dynamical origin of relativistic symmetries.

## Appendix A. Essential countability: an upper bound for all metrics on a fixed M

This technical section is required for Theorem B, not a separate physical conclusion.

Let P=Fr(M) be the full linear frame bundle. It is fixed independently of g and has at most two connected components. Let theta be its solder form and omega_g the Levi-Civita connection form. On P define the positive-definite Riemannian metric

$$h_g=\sum_a\theta^a\otimes\theta^a+\sum_{a,b}(\omega_g)^a{}_b\otimes(\omega_g)^a{}_b.$$

Indeed theta is an isomorphism on horizontal directions and omega_g on vertical directions. An isometry of g lifts naturally to a map preserving both forms. Keep, in addition, the graphs of right translations R_A for the countable dense group GL(4,Q), and all functions m_ab(u)=g(u_a,u_b). These supplementary relations are needed; the Riemannian metric alone is not claimed to encode the Lorentzian metric.

### A.1 Intrinsic completion without adding points

Within each connected component, let d_g be the Riemannian length distance. Define r_g(u)=sup_K d_g(u,P_component minus K), over compact K in that component; set rho_g=min(1,r_g). The value can be infinity before truncation. r_g is intrinsic, positive and 1-Lipschitz when finite, and rho_g is positive and 1-Lipschitz. An increasing compact exhaustion with interiors covering the component gives the same supremum. Define D_g by the length element ds_h/rho_g. This metric induces the original topology. Along any rectifiable path, |log rho_g(u)-log rho_g(v)| is bounded by its D_g length. Thus for a D_g-Cauchy sequence, rho_g is bounded below by a positive number; the sequence is also d_g-Cauchy. Choose a sufficiently late point and a compact set whose complement is at positive d_g distance larger than the tail's d_g diameter. The tail lies in this compact set, so has a limit in P; the common local topology gives convergence in D_g. Hence D_g is complete. It is a locally compact length metric, hence proper by the length-space Hopf-Rinow theorem. Set delta_g=D_g/(1+D_g) within each component and delta_g=1 between components. This is a complete bounded metric. Each ball of radius less than 1 has compact closure; each component is a pseudo-component in the sense of Hallback-Malicki-Tsankov.

### A.2 A fixed countable metric language and Borel coding

Use delta_g as the main metric. Encode the following closed relations by their distances in the max product metric (distance to the empty set is 1):

* the closure of {(u,v) in the same component : d_g(u,v)<q} for each positive rational q;
* graph(R_A) for each A in GL(4,Q);
* closure of {u:m_ab(u)<q} for every rational q and indices a,b.

These distance predicates are uniformly 1-Lipschitz, so one fixed countable continuous relational language suffices. Their zero sets determine d_g on each component, the right action, and m_ab exactly (use all rational thresholds).

Choose one fixed countable dense subset of P. Both d_g and D_g evaluated at its points are Borel in g: they are infima of lengths of countably many fixed piecewise smooth paths built from a countable atlas and rational polygonal approximations, with the given endpoints. The path family approximates arbitrary piecewise smooth paths in length for each continuous positive length integrand, by chart subdivision on compact images. For rho_g use a fixed compact exhaustion and compute distances to its open complements by infima over the fixed dense set in the complements. These formulas also give joint Borel dependence on evaluation points (or use local continuity and dense approximation). Path integrals are Borel by Riemann sums. For the distance predicates of closures of open sets, use infima over dense points satisfying the strict open condition; for the graph of R_A use the dense points u and their images R_A u, which are dense in the graph. Thus all atomic distances and predicates at the fixed dense tuples are Borel, and they code the separable complete structures S_g.

The class of bounded complete metric structures in this language whose closed balls of radius <1 are compact and which have at most two components for finite chains of steps of size <1 is invariant and Borel. To check compactness, it suffices that for each dense center and rational radius <1, the dense points of the open ball are totally bounded (countable finite-net tests). To check the chain condition, use the graph of dense indices with edges at distance <1 and require that every triple has two indices connected by a finite edge chain. Density and the strict step inequality identify these chain components with those in the completion. Compactness of subunit closed balls makes each such chain stay in a pseudo-component; hence every structure in the class has finitely many pseudo-components. The continuous Lopez-Escobar theorem makes this invariant Borel class axiomatizable in countable infinitary continuous logic. Corollary 7.5 and Remark 7.6 of Hallback, Malicki and Tsankov then imply essential countability of isomorphism on this class. In particular it applies to the Borel family S_g. This avoids assuming that the image of a Borel map is automatically Borel.

### A.3 Faithfulness of the structure

An isometry of Lorentzian metrics lifts to an isomorphism of S_g by naturality. Conversely, an isomorphism Psi:S_g->S_g' preserves components and their original d_g distances, since all the threshold relations are retained. By the smooth Riemannian isometry theorem it is smooth on each component and preserves h_g. Graph predicates imply Psi(uA)=Psi(u)A first for rational A and then for every real invertible A by continuity. Hence Psi descends to a smooth diffeomorphism phi of M and maps vertical directions onto vertical directions; h-orthogonality implies it maps the horizontal spaces onto horizontal spaces. Put Q(u)=Psi(u)^{-1} Dphi u. The horizontal metric is precisely the Euclidean norm of theta, so Q(u) is orthogonal. Equivariance gives Q(uA)=A^{-1}Q(u)A, also orthogonal for every invertible A. Therefore Q(u) commutes with every positive-definite matrix (from the orthogonality identities), and is a scalar orthogonal matrix, i.e. +I or -I. Finally preservation of m_ab yields g'(Dphi u_a,Dphi u_b)=g(u_a,u_b), so phi is an isometry. Thus g~g' iff S_g and S_g' are isomorphic.

Essential countability and universality of E_infty now give the asserted Borel reduction r to the F_2 shift on 2^{F_2} (Dougherty-Jackson-Kechris).

## Appendix B. Lower bound for Theorem C on R^4

This appendix is solely a technical necessity proof for the group criterion. It does not assert that the constructed regions are maximal physical spacetimes.

Use the closed discrete Gamma<=SO^+(1,3) from Section 3 acting freely and properly on the unit future hyperboloid H^3. Fix v_0; the orbit Gamma v_0 is discrete with trivial stabilizers. Pick a smooth nonnegative bump b on H^3 supported in a sufficiently small ball about v_0 such that its translated supports are disjoint. Choose b with its only strict local maximum at v_0, distinct Hessian eigenvalues at that point, and nonzero third covariant derivatives along each Hessian eigenline. Such a bump is obtained by starting with a strictly decreasing smooth ellipsoidal radial bump near its maximum and adding sufficiently small cubic perturbations in a smaller ball where the Hessian is negative definite, preserving monotonicity in the annulus. These jets force any hyperbolic isometry fixing the maximum and preserving b up to positive rescaling to fix its full tangent frame: normalization by the peak first fixes the rescaling, the Hessian fixes the three eigenlines, and the odd derivatives fix their signs.

For alpha in 2^Gamma define the smooth positive function

$$f_\alpha(v)=2+\epsilon\sum_{\gamma\in\Gamma}(1+\alpha(\gamma))b(\gamma^{-1}v),$$

and the open Minkowski domain D_alpha={tau v : v in H^3, 0<tau<f_alpha(v)}. The locally finite sum is smooth; f>=2. Via (s,v)->[f_alpha(v)/(1+e^{-s})]v it is diffeomorphic to R x H^3, hence R^4. Pull back the Minkowski metric to a fixed R^4; the assignment is continuous in the compact-open C^infinity topology because only finitely many translated bump supports meet compact v-sets. All these metrics are flat, so they are vacuum solutions for Lambda=0.

Any isometry between connected Minkowski open domains is the restriction of a single affine Lorentz transformation, by preservation of the flat Levi-Civita connection (the coordinate second derivatives of the isometry vanish). The boundary of D_alpha is the future null cone, including its vertex, together with the smooth outer graph tau=f_alpha(v). At every finite nonzero null boundary point the bound f>=2 separates the outer graph locally from the null cone; the outer graph has no finite accumulation on the null cone. The vertex is the unique nonsmooth boundary point, as the null cone is smooth away from it. Thus an affine Lorentz transformation identifying domains fixes the origin, and maps the future cone to itself. It induces a hyperbolic isometry L and f_beta(Lv)=f_alpha(v). The strict maxima of f are exactly Gamma v_0. Mapping gamma v_0 to delta v_0 forces delta^{-1}L gamma to preserve the normalized bump jets at v_0, hence to be identity. Therefore L belongs to Gamma. Matching the peak heights then implies beta=L alpha under the Bernoulli shift. Conversely every such shift induces an isometry of the corresponding domains. Consequently E_infty <=_B E_flat <=_B E_vac <=_B E_GR. Appendix A gives the reverse upper bound on R^4. No lower bound is claimed for geodesically complete, maximally extended or asymptotically flat vacuum subclasses by this construction.

## References and audit notes

1. A. Panagiotopoulos, G. Sparling, M. Christodoulou, *Incompleteness Theorems for Observables in General Relativity*, PRL 131, 171402 (2023), [DOI](https://doi.org/10.1103/PhysRevLett.131.171402), [arXiv:2305.04818](https://arxiv.org/abs/2305.04818). Problem 6 motivates the present question; the ordinary-observable no-go theorem is not contradicted.
2. R. Gambini and J. Pullin, *Gravitation in terms of observables*, CQG 35 (2018), [DOI](https://doi.org/10.1088/1361-6382/aae449); R. Gambini, S. Rastgoo and J. Pullin, sequel, CQG 37 (2020), [DOI](https://doi.org/10.1088/1361-6382/ab8eb8). Intrinsic-path descriptions and path-endpoint identification are relevant precedents. A detailed novelty comparison remains necessary.
3. A. Hallback, M. Malicki, T. Tsankov, *Continuous logic and Borel equivalence relations*, [arXiv:2109.08559](https://arxiv.org/abs/2109.08559), Corollary 7.5 and Remark 7.6.
4. I. Ben Yaacov, A. Nies, T. Tsankov, *A Lopez-Escobar theorem for continuous logic*; see also I. Ben Yaacov, M. Doucha, A. Nies, T. Tsankov, *Metric Scott analysis*, [arXiv:1407.7102](https://arxiv.org/abs/1407.7102).
5. S. M. Srivastava, *A Course on Borel Sets*, Springer, 1998, Theorem 5.10.2 (reflection) and Lusin-Novikov uniformization, [DOI](https://doi.org/10.1007/978-3-642-85473-6).
6. R. Dougherty, S. Jackson, A. S. Kechris, *The structure of hyperfinite Borel equivalence relations*, Trans. Amer. Math. Soc. 341 (1994), 193-225 (universality of the free-group shift).
7. A. S. Kechris, *Countable sections for locally compact group actions*, Ergodic Theory Dynam. Systems 12 (1992), 283-295, [DOI](https://doi.org/10.1017/S0143385700006751); *Countable Borel Equivalence Relations*, [online notes](https://pma.caltech.edu/documents/5921/CBER.pdf), Proposition 9.6; *The Theory of Countable Borel Equivalence Relations*, Cambridge University Press (2024).
8. N. W. Rickert, *Amenable groups and groups with the fixed point property*, Trans. Amer. Math. Soc. 127 (1967), 221-232, Theorem 5.5. See also P. de la Harpe and A. Valette and the literature on the von Neumann problem for locally compact groups for the almost-connected criterion.
9. H. J. Sussmann, *Orbits of families of vector fields and integrability of distributions*, Trans. Amer. Math. Soc. 180 (1973), 171-188 (orbit theorem); P. Stefan, *Accessible sets, orbits, and foliations with singularities*, Proc. London Math. Soc. 29 (1974), 699-713.

### Status and limits

This is a human-readable proof draft, not a formal Lean verification or a completed originality audit. In particular, review the use of the orbit theorem in Section 2.1, the continuous-logic model coding in Appendix A, and the lower-bound domain construction in Appendix B before journal submission. The countable-data factorization uses a reflection step to repair the earlier unjustified direct uniformization of an analytic relation. The result is not a finite-parameter black-hole uniqueness theorem, an algorithm for deciding every isometry instance, a claim that abstract G-actions are measured local boosts, or a quantum-gravity construction. No data about nonisometric maximal vacuum developments are inferred from Appendix B.
