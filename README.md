# Last visits on graphs with at most nine vertices

## Original statement

Let $G$ be a finite connected simple undirected graph on $n\ge 2$ vertices. Start a walk at $x$. At each step choose a neighbor of the current vertex uniformly at random. Stop as soon as every vertex has been visited. Write $p^G_{xy}$ for the probability that $y$ is the last vertex visited for the first time, and let $P_G=(p^G_{xy})$.

For a second such graph $H$ of the same order, say the matrices agree if there is a single bijection $\sigma:V(G)\to V(H)$ with $p^G_{xy}=p^H_{\sigma(x)\sigma(y)}$ for all $x,y$.

For every $2\le n\le9$, if two such nonisomorphic graphs $G,H$ have agreeing matrices, then one is the cycle $C_n$ and the other is the complete graph $K_n$.

## Source or original work

Philip Weiss reported the exhaustive comparison through nine vertices. Brendan McKay later reported checks at additional orders in a comment. The assertion here keeps Weiss’s original range.

## Definitions and assumptions

A relabeling acts on rows and columns together. Nonisomorphism rules out every adjacency-preserving bijection in both directions. A cycle has at least three vertices.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Can you reconstruct a graph from where its random walks finish?

https://api.stackexchange.com/2.3/revisions/5FC4F529-7221-404D-BFAD-27F3A49971D6?site=mathoverflow&filter=%21X%2Ae7ZtwXGmYxmriqOsSXO

Paper 6b2eab09d1b735231f1fa0b1 / 3 / root

SHA-256: 5b89c7e89a95951464dc5a9530fc3e6837455e1f395625b9273e7e522c4cafa7

Philip Weiss, MathOverflow 519774, first revision, December 17, 2026, paragraphs one through five and the paragraph after the horizontal rule, reported comparison through nine vertices.

Let $G$ be a finite connected simple graph on $n\ge 2$ vertices.
Define the matrix $P_G=(p_{xy})_{x,y\in V(G)}$, where $p_{xy}$ is the probability that a simple random walk starting at $x$ walks to $y$ last.
The cycle $C_n$ and the complete graph $K_n$ give the same matrix: $p_{xy}=\frac{1}{n-1}$ whenever $x\ne y$ (and 0 otherwise).
An excellent paper of Lovász and Winkler proved that these are the only graphs with this uniform matrix.
Question. Can any other pair of nonisomorphic graphs yield the same matrix?

I (exhaustively!) computed $P_G$ for every connected simple graph on up to nine vertices. At each size, the cycle and the complete graph were the only distinct graphs that gave the same matrix.
