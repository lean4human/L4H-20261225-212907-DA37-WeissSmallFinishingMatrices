# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Last visits on graphs with at most nine vertices

## Original statement

    Let $G$ be a finite connected simple undirected graph on $n\ge 2$ vertices. Start a walk at $x$. At each step choose a neighbor of the current vertex uniformly at random. Stop as soon as every vertex has been visited. Write $p^G_{xy}$ for the probability that $y$ is the last vertex visited for the first time, and let $P_G=(p^G_{xy})$.
    
    For a second such graph $H$ of the same order, say the matrices agree if there is a single bijection $\sigma:V(G)\to V(H)$ with $p^G_{xy}=p^H_{\sigma(x)\sigma(y)}$ for all $x,y$.
    
    For every $2\le n\le9$, if two such nonisomorphic graphs $G,H$ have agreeing matrices, then one is the cycle $C_n$ and the other is the complete graph $K_n$.

## Source or original work

    Philip Weiss reported the exhaustive comparison through nine vertices. Brendan McKay later reported checks at additional orders in a comment. The assertion here keeps Weiss’s original range.

## Definitions and assumptions

    A relabeling acts on rows and columns together. Nonisomorphism rules out every adjacency-preserving bijection in both directions. A cycle has at least three vertices.
