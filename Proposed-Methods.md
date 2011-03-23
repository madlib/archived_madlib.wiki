[[Daisy Wang|http://www.cs.berkeley.edu/~daisyw/]] has been doing information extraction (text labeling) stuff using Conditional Random Fields in Postgres that Joe would like to port to MADlib.

* Monte Carlo inference methods.
  * [[Gibbs Sampling|http://en.wikipedia.org/wiki/Gibbs_sampling]]
  * [[Metropolis-Hastings|http://en.wikipedia.org/wiki/Metropolis-Hastings_algorithm]]

* [[Viterbi|http://en.wikipedia.org/wiki/Viterbi_algorithm]] algorithm for for HMMs and CRFs.

Inference and learning methods for graphical models (Bayes Nets):

* [[Belief Propagation|http://en.wikipedia.org/wiki/Belief_propagation]] and [[Junction Tree|http://en.wikipedia.org/wiki/Junction_tree_algorithm]].  We have [[overlog implementations of these|http://www.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-39.pdf]] that could be translated pretty directly to SQL.

* Parameter Learning (e.g. [[EM|http://en.wikipedia.org/wiki/Expectation-maximization_algorithm]]) and [[Structure Learning|http://en.wikipedia.org/wiki/Bayesian_network#Structure_learning]]

One-pass approximate quantiles: We should either invent an extension to the countmin approach for discrete domains, or look into one of these algorithms:

* [[Manku's algorithm|http://portal.acm.org/citation.cfm?id=276304.276342]], which is also used in Mahout
* [[Greenwald/Khanna|http://portal.acm.org/citation.cfm?id=375670]]
* [[Hsiao's FM-sketch trick|http://www.eecs.berkeley.edu/Pubs/TechRpts/2009/EECS-2009-48.pdf]].  This is tempting given that we already have FM-sketch implemented.

Graph algorithms (e.g. for social network analysis)

* cluster coefficients (Joe has a naive SQL implementation, but one can do much better)
* PageRank (we have a Greenplum MapReduce implementation)
* [[centrality metrics|http://en.wikipedia.org/wiki/Centrality]]

Sampling methods.

# Sets of primitives necessary for algorithm development:
* vector operations: assume _v_ and _w_ to be vectors, _M_ to be matrix and _a_ to be scalar. We need
hash(v), element wise operations - v*w, v+w, v/w, v-w, v*a, v-a, dot(v,v), v^a, versions of same where null=0, sum(v), ditance(v,w) with some options, covariance(v,w)
* expose functionality of Lapack to SQL, including: matrix transforms, decompositions, inversions and so on.
* Sets of statistical functions. For each distribution (Uniform, Gaussian, Poisson, Chi Sq, Exp, Binomial, Multinomial, T) provide number generator, PDF, CDF, inverse CDF (if applicable).   