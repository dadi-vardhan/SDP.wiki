* Uncertain<T> is a generic data type that enables to capture and manipulate uncertain data as probability distributions.​
* It is developed in such a way that even non-domain experts who handle uncertain data can make use of it.​
* It makes it possible to program with uncertain data.​
* Section-3 describes about the syntax of Uncertain<T> and probabilistic semantics representation for random distributions using Bayesian networks that represents computation.

* An object of type Uncertain<T> encapsulates a random variable that has numeric type T.​
* Computations are represented by constructing a Bayesian network which are directed acyclic graphs. The Bayesian network is then evaluated.​

**Components of Bayesian Network**
> * Nodes -> Random variables​
> * Edges -> Conditional dependencies between random variables​
> * Leaf nodes -> Distributions​
> * Inner nodes -> Sequence of operations

## Questions 

* In section 3.3 (page 55) "Since we know the distributions of the leaf nodes A, B, and C, ...etc". If I understand correctly, the calculation of the conditional probability is not directly by applying Bayes theorem but rather by conditioning events. For example, In Game of Life case study, the implementation of Bayes life was not directly by calculating the conditional probability, but rather by conditioning the measurements themselves (if sense > 0.5 ..) and this way, the Bayes theorem in the paper only shows the core concept behind calculating conditional probabilities. To what extent is that correct? 
