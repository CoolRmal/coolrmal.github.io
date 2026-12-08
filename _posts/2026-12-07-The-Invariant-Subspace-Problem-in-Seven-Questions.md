---
layout: post
title: "The Invariant Subspace Problem in Seven Questions"
description: "How far can a Jordan block move a vector? By taking four copies at a time, we construct a bounded operator on a separable Hilbert space with no nontrivial closed invariant subspace."
permalink: /2026/12/07/The-Invariant-Subspace-Problem-in-Seven-Questions.html
---

Let $$H$$ be a separable infinite-dimensional complex Hilbert space. The **invariant subspace problem** asks whether every $$T\in B(H)$$ has a closed invariant subspace other than $$\{0\}$$ and $$H$$. We say that $$T$$ is **transitive** if it has no such subspace. Our goal is to construct a transitive operator on $$H$$.

I have written up the proof as a single problem with seven parts. The argument differs in several respects from [Anthropic's original proof](https://github.com/anthropics/formal-math/blob/6bb031d7ecd6f25331359cd20e5d4333f389da9b/isp-hilbert-spaces/paper.pdf). I arrived at this much simpler version after several discussions with GPT.

## 1. How close do we have to get?

Prove that the following are equivalent.

**(i)** $$T$$ is transitive.

**(ii)** Every nonzero vector $$x$$ is **cyclic**, i.e., $$\{p(T)x:p\in\mathbb C[z]\}$$ is dense in $$H$$.

**(iii)** For any two unit vectors $$x,y\in H$$, there is a polynomial $$p$$ such that $$\|y-p(T)x\|<1$$.

*Proof.* Left to the reader. $$\square$$

The word “transitive” here means much the same thing as in a transitive group action. Give me any nonzero vector $$x$$. By varying the polynomial $$p$$, I can send $$x$$ arbitrarily close to any point in the space. How close do I have to get to $$y$$ to prove transitivity? By (iii), if both vectors have norm one, any distance strictly less than one will do.

## 2. What can a Jordan block do?

Let us first consider the finite-dimensional case. In dimension at least two there are no transitive operators, since we can always take an eigenvector. Let us settle for a little less and see how far we can get with a Jordan block.

Throughout this post, by a **Jordan block** on a $$d$$-dimensional space $$K$$ we mean an operator $$t$$ for which there is a basis

$$
e,te,\ldots,t^{d-1}e,\qquad t^de=0.
$$

In one respect a Jordan block already comes quite close to being transitive. Starting from $$e$$ and applying $$t$$ repeatedly, we run through the whole basis. Once we allow linear combinations, we can get anywhere in $$K$$. More generally, we have the following.

**(a)** Suppose the first nonzero coefficient of $$v\ne0$$ in this basis is that of $$t^ke$$. Prove that

$$
\{p(t)v:p(0)=0\}=\operatorname{ran}t^{k+1}.
$$

*Proof.* Write $$v=t^kh(t)e$$ with $$h(0)\ne0$$. The inclusion from left to right is clear. Since $$h(t)-h(0)I$$ is nilpotent, factoring out $$h(0)$$ and summing a finite geometric series shows that $$h(t)^{-1}$$ is a polynomial in $$t$$. Given any polynomial $$q$$, take $$p(t)=tq(t)h(t)^{-1}$$. Then

$$
p(t)v=tq(t)h(t)^{-1}t^kh(t)e=t^{k+1}q(t)e,
$$

and these vectors exhaust $$\operatorname{ran}t^{k+1}$$. $$\square$$

The trouble comes at the very end of the chain. If we start at $$t^{d-1}e$$, the first application of $$t$$ takes us to zero. How do we get around this?

**(b)** In $$K\oplus K$$, put the basis of the second copy right after that of the first. Let $$S$$ send each basis vector to the next and the last one to zero. Define an isometric embedding $$J:K\to K\oplus K$$ by $$Jx=(x,x)/\sqrt2$$. Prove that for any unit vectors $$x,y\in K$$ there is a polynomial $$p$$ with $$p(0)=0$$ such that

$$
p(S)Jx=\frac{1}{\sqrt2}(0,y).
$$

What is $$\|Jy-p(S)Jx\|^2$$?

*Proof.* Number the coordinates starting at zero. The first nonzero coordinate of $$Jx$$ has index $$k<d$$. By (a),

$$
\{p(S)Jx:p(0)=0\}=\operatorname{ran}S^{k+1}
\supseteq\operatorname{ran}S^d=0\oplus K.
$$

Taking $$(0,y)/\sqrt2$$ leaves us with an error of $$(y,0)/\sqrt2$$, whose squared norm is $$1/2$$. $$\square$$

Does this remind you of **Hilbert's hotel**? Even if we start at the last basis vector of the old space, we now have a whole copy of $$K$$ ahead of us. We have embedded $$K$$ isometrically into a larger space and found a Jordan block $$S$$ there whose polynomials can take any old unit vector $$Jx$$ within distance $$1/\sqrt2$$ of any other old unit vector $$Jy$$.

At this point it seems clear that a transitive operator should exist. We have infinitely much room in $$H$$. Starting with a finite-dimensional subspace $$K_0$$, we simply repeat the construction to get

$$
K_0\subseteq K_1\subseteq\cdots,\qquad
H=\overline{\bigcup_j K_j},
$$

and take the limit of the Jordan blocks on the $$K_n$$. (If you would rather avoid the technicalities below, this is a good place to stop.)

Of course this is no proof. There are two problems.

**First**, even if every nonzero vector in $$\bigcup_n K_n$$ is cyclic, what about the new vectors we pick up on taking the completion? Why not just use continuity? Given unit vectors $$x,y\in H$$, take unit vectors $$x_n\in K_n$$ with $$x_n\to x$$. Suppose we have found polynomials $$p_n$$ such that $$\|y-p_n(T)x_n\|<c<1$$. Then

$$
\|y-p_n(T)x\|<c+\|p_n(T)\|\,\|x_n-x\|.
$$

Although $$\|x_n-x\|\to0$$, the norms $$\|p_n(T)\|$$ may well tend to infinity. We need some control over these norms.

**Second**, each time we enlarge the space we have to build a new Jordan block. How do we keep it close to the old operator and still keep all the properties we worked so hard to obtain?

## 3. Passing to the completion

Let us deal with the first problem. Fix $$1/2<c<1$$. Given finite-dimensional subspaces $$E\subseteq F\subseteq H$$ and $$M>0$$, we say that $$T\in B(H)$$ satisfies $$\mathcal C(E,F,M)$$ if for any unit vectors $$a,b\in E$$ and any $$v\in F$$ there is a polynomial $$p$$ with $$p(0)=0$$ such that

$$
\|p(T)\|<M,\qquad
\|b-p(T)v\|^2<c+\|v-a\|^2.
$$

Take $$v=a$$ and we are almost back to 1(iii). The point of allowing $$v$$ to vary is that even if our starting vector is a little off, we can still get close to $$b$$. This is how we will deal with the extra vectors in the completion.

**(a)** Let $$K_0\subseteq K_1\subseteq\cdots$$ be finite-dimensional subspaces with $$H=\overline{\bigcup_j K_j}$$. Suppose that for every $$j$$ there is an $$M_j>0$$ such that $$T$$ satisfies $$\mathcal C(K_j,K_n,M_j)$$ for all $$n>j$$. Prove that $$T$$ is transitive.

*Proof.* Fix unit vectors $$x,y\in H$$. By 1(iii) we need only get within distance strictly less than one of $$y$$. By density we can take unit vectors $$a_j,b_j\in K_j$$ with $$a_j\to x$$ and $$b_j\to y$$, omitting any initial zero spaces. Put $$v_j=a_j$$.

Fix $$j$$. For each $$n>j$$, apply $$\mathcal C(K_j,K_n,M_j)$$ with $$a=a_j$$, $$b=b_j$$ and $$v=v_n$$. We obtain a polynomial $$p_{j,n}$$ vanishing at zero with

$$
\|p_{j,n}(T)\|<M_j,\qquad
\|b_j-p_{j,n}(T)v_n\|^2<c+\|v_n-a_j\|^2.
$$

By the triangle inequality,

$$
\begin{aligned}
\inf_{p(0)=0}\|y-p(T)x\|
&\le \|y-p_{j,n}(T)x\|\\
&\le \|y-b_j\|+\|b_j-p_{j,n}(T)v_n\|
   +\|p_{j,n}(T)(v_n-x)\|\\
&\le \|y-b_j\|+\sqrt{c+\|v_n-a_j\|^2}
   +M_j\|v_n-x\|.
\end{aligned}
$$

First let $$n\to\infty$$. Since $$j$$ is fixed, $$M_j\|v_n-x\|\to0$$, so

$$
\inf_{p(0)=0}\|y-p(T)x\|
\le \|y-b_j\|+\sqrt{c+\|x-a_j\|^2}.
$$

Now let $$j\to\infty$$ to get $$\inf_{p(0)=0}\|y-p(T)x\|\le\sqrt c<1$$. $$\square$$

**(b)** Prove that for fixed $$E,F,M$$ the operators satisfying $$\mathcal C(E,F,M)$$ form a norm-open set.

*Proof.* If $$\|v-a\|^2>1-c$$, take $$p=0$$. The remaining triples $$(a,b,v)$$ form a compact set $$K$$. Suppose $$T$$ satisfies $$\mathcal C(E,F,M)$$. For each $$z=(a,b,v)\in K$$, choose a polynomial $$p_z$$ that works. By continuity, since both inequalities are strict, there are neighborhoods $$U_z$$ of $$z$$ and $$V_z$$ of $$T$$ in the operator norm such that the same $$p_z$$ works for every $$z'\in U_z$$ and every $$S\in V_z$$. Finitely many $$U_{z_1},\ldots,U_{z_m}$$ cover $$K$$. Thus every $$S\in\bigcap_{i=1}^m V_{z_i}$$ satisfies $$\mathcal C(E,F,M)$$. $$\square$$

Why do we care about openness? Each time we enlarge the space we will perturb the operator a little. Openness tells us that if the perturbation is small enough, we keep what we have already proved.

## 4. Four copies of the same space

We now come to the second problem. Let $$t$$ be a Jordan block on a finite-dimensional space $$K$$. This time we take four copies of $$K$$ and put

$$
Jx=\frac{1}{\sqrt2}(x,0,0,x),\qquad
D(t)=\operatorname{diag}(t,0,0,t).
$$

Find a Jordan block $$S$$ on $$K^4$$ arbitrarily close to $$D(t)$$ which does the following two things simultaneously.

**(a) Add one new condition.** For the whole space $$K$$, find an $$M'>0$$ such that $$S$$ satisfies $$\mathcal C(JK,K^4,M')$$.

**(b) Keep all the old conditions.** If $$t$$ already satisfies $$\mathcal C(E,K,M)$$, we want $$S$$ to satisfy $$\mathcal C(JE,K^4,M)$$. Given finitely many such pairs $$(E,M)$$, the same $$S$$ must work for all of them, with each $$M$$ unchanged.

Suppose $$t$$ satisfies $$\mathcal C(E,K,M)$$. Let us first see how far we can get with $$D(t)$$ itself. Given unit vectors $$a,b\in E$$ and a vector $$v=(v_1,v_2,v_3,v_4)\in K^4$$, the natural thing to do is to apply $$\mathcal C(E,K,M)$$ twice, once to $$\sqrt2 v_1$$ and once to $$\sqrt2 v_4$$. This gives two polynomials $$p,q$$ vanishing at zero, with $$\|p(t)\|,\|q(t)\|<M$$ and

$$
\begin{aligned}
\|b-p(t)(\sqrt2 v_1)\|^2&<c+\|\sqrt2 v_1-a\|^2,\\
\|b-q(t)(\sqrt2 v_4)\|^2&<c+\|\sqrt2 v_4-a\|^2.
\end{aligned}
$$

Put $$Z=\operatorname{diag}(p(t),0,0,q(t))$$. By the definition of $$J$$,

$$
\begin{aligned}
\|Jb-Zv\|^2
&=\tfrac12\|b-p(t)(\sqrt2 v_1)\|^2
 +\tfrac12\|b-q(t)(\sqrt2 v_4)\|^2\\
&<c+\tfrac12\|\sqrt2 v_1-a\|^2+\tfrac12\|\sqrt2 v_4-a\|^2\\
&\le c+\|v-Ja\|^2.
\end{aligned}
$$

Also, $$\|Z\|=\max\{\|p(t)\|,\|q(t)\|\}<M$$. So we have both estimates we want. There is just one problem. For any polynomial $$r$$,

$$
r(D(t))=\operatorname{diag}(r(t),r(0)I,r(0)I,r(t)).
$$

The first and last blocks are always the same! If $$p(t)\ne q(t)$$, there is no way to write $$Z$$ as a polynomial in $$D(t)$$.

Fortunately both inequalities are strict. It suffices to approximate $$Z$$ well enough by a polynomial in $$S$$. **How do we get to use different polynomials on the first and last copies?** If we could find two polynomials in $$S$$, say $$L$$ and $$R$$, which single out the first and last copies respectively, we could simply take $$p(L)+q(R)$$.

We already want $$S\approx\operatorname{diag}(t,0,0,t)$$. If we could also find $$Y\approx\operatorname{diag}(t,0,0,-t)$$, we would have

$$
\begin{aligned}
L=\tfrac12(S+Y)&\approx\operatorname{diag}(t,0,0,0),\\
R=\tfrac12(S-Y)&\approx\operatorname{diag}(0,0,0,t).
\end{aligned}
$$

Since $$p(0)=q(0)=0$$, this gives $$p(L)+q(R)\approx Z$$.

How do we make sure that $$Y$$ is a polynomial in $$S$$? This is precisely why we ask in Lemma 1 below that $$S$$ be a single Jordan block and that $$SY=YS$$. Every operator commuting with a single Jordan block is a polynomial in it. Moreover, $$Y$$ will be nilpotent, so we can write $$Y=h(S)$$ with $$h(0)=0$$. Thus $$p(L)+q(R)$$ is itself a polynomial in $$S$$ with zero constant term.

Lemma 1 also lets us get from any vector with nonzero first component to the entire fourth copy. This will give us the new condition in (a). Taking the half-sum and half-difference as above gives Lemma 2, which will keep the old conditions in (b). Let us take the two lemmas for granted for the moment and finish Question 4. (In fact, given Lemma 1, we have just about proved Lemma 2.)

<div class="article-theorem" markdown="1">

**Lemma 1.** For every $$\varepsilon>0$$ there are a Jordan block $$S$$ on $$K^4$$ and a nilpotent operator $$Y$$ commuting with $$S$$ such that

$$
\|S-D(t)\|<\varepsilon,\qquad
\|Y-\operatorname{diag}(t,0,0,-t)\|<\varepsilon.
$$

Moreover, if $$v=(v_1,v_2,v_3,v_4)\in K^4$$ and $$v_1\ne0$$, then for every $$y\in K$$ there is a polynomial $$p$$ with $$p(0)=0$$ such that $$p(S)v=(0,0,0,y)$$.

</div>

<div class="article-theorem" markdown="1">

**Lemma 2.** Fix two polynomials $$p,q$$ with $$p(0)=q(0)=0$$ and let $$\eta>0$$. If $$\varepsilon$$ in Lemma 1 is sufficiently small, then for every pair $$S,Y$$ satisfying that lemma there is a polynomial $$r$$ with $$r(0)=0$$ such that

$$
\|r(S)-\operatorname{diag}(p(t),0,0,q(t))\|<\eta.
$$

For finitely many pairs of polynomials prescribed in advance, we can use the same $$S$$ and choose $$r$$ separately for each pair.

</div>

*Proof.* Both inequalities for $$Z$$ are strict. By the compactness argument in 3(b), for each of the finitely many old conditions it suffices to approximate finitely many such $$Z$$'s. By Lemma 2, once $$\varepsilon$$ is small enough, the same $$S$$ given by Lemma 1 satisfies all the old conditions $$\mathcal C(JE_i,K^4,M_i)$$.

Fix this $$S$$. Take unit vectors $$a,b\in K$$ and any $$v\in K^4$$. If $$v_1\ne0$$, Lemma 1 gives a polynomial $$p$$ vanishing at zero such that $$p(S)v=(0,0,0,b)/\sqrt2$$. Hence $$\|Jb-p(S)v\|^2=1/2<c$$. If $$v_1=0$$, then $$\|v-Ja\|^2\ge1/2$$, so we can take $$p=0$$. The same compactness argument now gives an $$M'>0$$ such that $$S$$ satisfies $$\mathcal C(JK,K^4,M')$$. $$\square$$

## 5. Putting all the operators on one space

Let $$K_0=\mathbb C$$ and $$K_{n+1}=K_n^4$$. At each step identify $$K_n$$ with a subspace of $$K_{n+1}$$ via $$J$$. Denote the completion of $$\bigcup_n K_n$$ by $$H$$. It is isometrically isomorphic to $$\ell^2$$. Fix $$n\ge0$$ and let $$A\in B(K_n)$$. Prove that there is a unique $$\widehat A\in B(H)$$ such that

$$
\widehat A|_{K_m}=D^{m-n}(A)\quad(m\ge n),
\qquad \|\widehat A\|=\|A\|.
$$

Prove also that $$p(\widehat A)=\widehat{p(A)}$$ whenever $$p(0)=0$$.

*Proof.* If a vector belongs to two different spaces, do we get the same answer whichever space we use to compute its image? Yes, since $$D(A)Jx=JAx$$. Thus the formula defines an operator on the union. Since $$\|D(A)\|=\|A\|$$, it extends uniquely by continuity to $$H$$ with the same norm.

Here is where the condition $$p(0)=0$$ comes in. We have

$$
p(D(A))=\operatorname{diag}(p(A),0,0,p(A))=D(p(A)).
$$

Iterating this identity gives $$p(\widehat A)=\widehat{p(A)}$$. $$\square$$

## 6. Taking the limit

Starting with $$t_0=0$$, use Question 4 to construct Jordan blocks $$t_n$$ on $$K_n$$ inductively. Construct nested closed balls in $$B(H)$$, centered at $$\widehat t_n$$ and with radii tending to zero, whose common point satisfies the hypotheses of 3(a).

*Proof.* Start with $$t_0=0$$ and let $$B_0$$ be the closed unit ball in $$B(H)$$. At each step we want every operator in the closed ball $$B_n$$ centered at $$\widehat t_n$$ to satisfy $$\mathcal C(K_j,K_n,M_j)$$ for every $$j<n$$. There is nothing to check for $$n=0$$. Suppose we have reached step $$n$$. Restricting the center to $$K_n$$, we see that $$t_n$$ satisfies all these conditions. By Question 4 we can choose a Jordan block $$t_{n+1}$$ arbitrarily close to $$D(t_n)$$ satisfying $$\mathcal C(K_j,K_{n+1},M_j)$$ for all $$j\le n$$, with the old bounds unchanged and one new bound $$M_n$$.

By Question 5 the same conditions hold for $$\widehat t_{n+1}$$, and since

$$
\|\widehat t_{n+1}-\widehat t_n\|=\|t_{n+1}-D(t_n)\|,
$$

we can arrange that the new center lies in the interior of $$B_n$$. By 3(b) these finitely many conditions are open, so they hold throughout some closed ball $$B_{n+1}$$ of positive radius about the new center, contained in $$B_n$$. We may take its radius at most half that of $$B_n$$. By completeness the balls have a common point $$T$$. Since $$T\in B_n$$ for every $$n$$, it satisfies $$\mathcal C(K_j,K_n,M_j)$$ whenever $$j<n$$. Hence $$T$$ is transitive by 3(a). $$\square$$

## 7. Proof of Lemma 1

It remains to prove Lemma 1. Let $$d=\dim K$$ and take a Jordan basis $$x_1,\ldots,x_d$$ for $$t$$, so that $$tx_i=x_{i+1}$$ for $$i<d$$ and $$tx_d=0$$. For this proof, denote the four copies of $$K$$ by $$K_1,\ldots,K_4$$. For each $$1\le i\le d$$, label the four copies of $$x_i$$ as follows.

$$
\begin{array}{c|c|c|c}
\quad K_1\quad&\quad K_2\quad&\quad K_3\quad&\quad K_4\quad\\ \hline
\rule{0pt}{1.3em}e_i&e_{d+i}&u_i&u_{d+i}
\end{array}
$$

Define $$A$$ on $$K_1\oplus K_2$$ and $$B$$ on $$K_3\oplus K_4$$ by the two chains below, where $$x\xrightarrow{a}y$$ means that the operator sends $$x$$ to $$ay$$.

$$
\begin{aligned}
A\colon\quad
&e_1\xrightarrow{1}\cdots\xrightarrow{1}e_d
 \xrightarrow{h}e_{d+1}\xrightarrow{h}\cdots\xrightarrow{h}e_{2d}\longrightarrow0,\\[6pt]
B\colon\quad
&u_1\xrightarrow{h}\cdots\xrightarrow{h}u_d
 \xrightarrow{h}u_{d+1}\xrightarrow{-1}\cdots\xrightarrow{-1}u_{2d}\longrightarrow0.
\end{aligned}
$$

For $$h>0$$ sufficiently small,

$$
\|A-(t\oplus0)\|<\varepsilon/2,\qquad
\|B-(0\oplus(-t))\|<\varepsilon/2,
$$

since each difference is $$h$$ times a fixed matrix. Rescale the $$e_i$$ and $$u_i$$ to obtain $$f_i$$ and $$g_i$$, respectively, so that $$Af_i=f_{i+1}$$ and $$Bg_i=g_{i+1}$$ for $$1\le i\le2d$$, with $$f_{2d+1}=g_{2d+1}=0$$.

Put

$$
Y=\operatorname{diag}(A,B),\qquad S_0=\operatorname{diag}(A,-B).
$$

These operators already commute, and $$Y$$ is nilpotent. **How can we join the two chains by a small perturbation that still commutes with $$Y$$?** Interlace the two bases and let $$R$$ move one step along the following chain.

$$
g_1\longrightarrow f_1\longrightarrow\cdots\longrightarrow
g_d\longrightarrow f_d\longrightarrow
g_{d+1}\longrightarrow f_{d+1}\longrightarrow\cdots\longrightarrow
g_{2d}\longrightarrow f_{2d}\longrightarrow0.
$$

Two steps along this chain amount to one step along each of the original Jordan chains. In other words, **$$R^2=Y$$**. Take $$0<\delta<\varepsilon/(2\|R\|)$$ and set $$S=S_0+\delta R$$. Then $$SY=YS$$ and $$\|S-D(t)\|<\varepsilon$$, while $$Y$$ is already within $$\varepsilon/2$$ of $$\operatorname{diag}(t,0,0,-t)$$.

In the interlaced basis, $$S_0$$ moves two places at a time with alternating coefficients $$-1,1$$, and $$\delta R$$ fills the first subdiagonal with $$\delta$$. Thus

$$
S=\left(\begin{array}{ccccc}
0&&&&\\
\delta&0&&&\\
-1&\delta&0&&\\
&1&\delta&0&\\
&&\ddots&\ddots&\ddots
\end{array}\right)_{4d\times4d}.
$$

We can now see **why we took four copies** of $$K$$. The operator $$S$$ can only move forward in the interlaced basis. If we interlaced just the input and target copies in this order, the last input vector $$f_d$$ would be at the very end of the chain, so $$Sf_d=0$$. By appending $$K_2$$ to the first chain and putting $$K_3$$ at the beginning of the second, we have arranged for the last vector $$f_d$$ of $$K_1$$ to come just before the first vector $$g_{d+1}$$ of $$K_4$$.

Since $$S$$ is strictly lower triangular with every entry on the first subdiagonal nonzero, it is a single Jordan block, and $$\operatorname{ran}S^{2d}$$ is spanned by the second half of the interlaced basis. If $$v_1\ne0$$, then $$v\notin\operatorname{ran}S^{2d}$$. Hence by 2(a),

$$
\{p(S)v:p(0)=0\}\supseteq\operatorname{ran}S^{2d}
=0\oplus K\oplus0\oplus K.
$$

In particular, starting from $$v$$ we can get anywhere in the fourth copy of $$K$$. $$\square$$

Well, my friend, if you have had the patience to read this far, you have just solved the invariant subspace problem!

<div class="article-note" markdown="1">

This post is an English translation of [my answer on Zhihu](https://www.zhihu.com/question/2111662690397599741/answer/2113568399926338192).

</div>
