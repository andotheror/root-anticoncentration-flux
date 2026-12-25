# Sharp Root Anti-Concentration for Online Algorithm Configuration

How likely is a random polynomial to have a root in a short interval, and what does this imply for tuning algorithms online?

[Full text](https://andotheror.github.io/p/sharp-root-anti-concentration-for-online-algorithm-configuration.pdf) | [Paper page](https://andotheror.github.io/p/sharp-root-anti-concentration-for-online-algorithm-configuration.html) | [DOI](https://doi.org/10.5281/zenodo.22061074)

## Abstract

Online algorithm configuration needs a local guarantee that a random transition boundary does not cross a short parameter interval. Existing polynomial bounds assume a bounded joint coefficient density and are quadratic in the degree. Recent work asks for natural necessary and sufficient coefficient conditions, polynomial guarantees under independent bounded marginals, and a normalization for Pfaffian boundaries. We address these questions through coefficient flux. For an affine boundary $a(t)+\langle X,u(t)\rangle=0$ with $\\|u(t)\\|_2=1$, we identify two Radon quantities, a slice density and a tangential first moment. Their maximum is exactly the best root-hitting constant uniform over all normalized affine boundaries. If the coefficient law is dominated by an isotropic log-concave law, both quantities are universally bounded. This gives a dimension-free bound controlled only by the total variation of $a$ and the spherical length of $u$. For monic degree-$d$ polynomials, the resulting joint-density bound is linear rather than quadratic in $d$. For independent coefficients with marginal densities at most $\kappa$ and support radius $R$, a Rogozin–Ball argument gives $O(\kappa R d^{3/2})$, and we construct product laws attaining this rate. Consequently, online losses with random monic transitions have sharp dispersion coefficient $\Theta(\kappa R d^{3/2})$ and $\widetilde O(\sqrt T)$ regret. Marginal density without independence can force a deterministic root. Finally, the normalized feature curve $F/\\|F\\|_2$ supplies a sufficient Pfaffian normalization and yields general dispersion and regret bounds. For exponential-kernel graph learning, the previously hidden conditioning is exactly controlled by the exponent range.

## Main results

**Theorem.** For every coefficient density $f$ and normalized absolutely continuous boundary $(a,u)$, 

$$
 \mathbb{P}\\{X\in\mathcal{A}_I(a,u)\\} \leq \mathcal{R}_0(f)\mathrm{TV}_I(a)+\mathcal{R}_1(f)\mathrm{Len}_I(u). 
$$

 Moreover, define the universal root constant 

$$
 C_{\mathrm{univ}}(f)= \sup_{I,a,u}\frac{\mathbb{P}\\{X\in\mathcal{A}_I(a,u)\\}} {\mathrm{TV}_I(a)+\mathrm{Len}_I(u)}, 
$$

 where zero denominators are omitted. Then 

$$
C_{\mathrm{univ}}(f)=\max\\{\mathcal{R}_0(f),\mathcal{R}_1(f)\\}.
$$

**Corollary.** If $X\sim\mathcal N(0,I_N)$, then every normalized affine boundary satisfies 

$$
 \mathbb{P}\\{X\in\mathcal{A}_I(a,u)\\} \leq\frac{\mathrm{TV}_I(a)}{\sqrt{2\pi}}+ \frac{\mathrm{Len}_I(u)}{\pi}. 
$$

 Both coefficients are sharp, and $C_{\mathrm{univ}}=1/\sqrt{2\pi}$. For homogeneous boundaries, the sharp constant is $1/\pi$.

**Theorem.** Let $\nu$ be log-concave with mean $m$ and positive covariance $\Sigma$. Suppose the coefficient law $\mu$ is $A$-dominated by $\nu$. For absolutely continuous $\psi:I\to\mathbb R$ and $F:I\to\mathbb R^N$ with $F(t)\neq0$, let 

$$
 \phi_\alpha(t)=\psi(t)+\langle\alpha,F(t)\rangle, 
$$

 define 

$$
\begin{aligned}
q(t)&=\\|\Sigma^{1/2}F(t)\\|_2, & u(t)&=\frac{\Sigma^{1/2}F(t)}{q(t)}.
\end{aligned}
$$

with the shifted offset $a(t)$ and the induced normalized boundary defined in the paper.

**Corollary.** Let $F=(F_1,\ldots,F_N)$ be a nonvanishing Pfaffian feature vector on an interval $J$. Under the cube law above, if $F/\\|F\\|_2$ is $L_F$-Lipschitz, then 

$$
 \mathbb{P}\\{\exists t\in I:\langle\alpha,F(t)\rangle=0\\} \leq CA L_F|I| 
$$

 for every $I\subseteq J$.

## Keywords

anti-concentration, online algorithm configuration, Radon transform, root-hitting probability, polynomial roots, Pfaffian boundaries, coefficient flux

## Files

- `main_old_2026-07-30.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-07-30.pdf.ots`.
- `main.pdf`, the current version.
- `supplement_old_2026-07-30.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_old_2026-07-30.pdf.ots`.
- source: `aistats2027.sty`, `main.tex`, `references.bib`, `supplement.tex`.
- also: `main.bbl`, `supplement.bbl`.
