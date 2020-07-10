## ¿What is VMND?

VMND is a hybrid algorithm for solving MIP which combines iteratively Branch and Cut with Local Search. This technique was proposed by [Larrain et al 2017](https://dl.acm.org/doi/10.1016/j.cor.2017.03.010) and has significantly outperformed benchmark solutions from Branch and Cut algorithms.

As it was said before, this metaheuristic works by alternating phases of local search and branch and cut. The first step of this algorithm consists of finding an initial feasable solution (regarding integrality), then the algorithm enters into the Local Search Phase. The local search is performed by fixing a considerable amount of strategically chosen variables of the model and solving it. In case this new solution improves the current objective function, this solution is given to the Branch and Bound tree, as a heuristic. The branch and Cut is executed until a new improved solution is found, which will be given as input to the local search phase again.

The Local Search Phase works by searching solutions in a set of neighborhoods N. This neighborhoods set can be defined as the solutions reachable by applying an operator F into a solution X. These neighborhoods are to be sorted from the smallest to the largest. Each neighborhood n, has associated to it a set of valid parameterizations 1, ..., p_{n}, which correspond to the amount of different ways it is possible to alter the original solution by means of this operator. For example, let's consider a multiperiod, multivehicle routing problem:
* One possible neighborhood can be that one associated to the different routes of this problem. A valid parameterization in this neighborhood can be (1, 2) which corresponds to the route of the first vehicle in the second period. So if we have K vhicles and H periods, this neighborhood shall contain K * H different parameterizations.
* Another possible neighborhood can be the different periods of this instance. In this case, we have as many parameterizations as periods (1, ..., K).



<div align="center">
<img src=Diagrams/Explanation.PNG >
<p>Explanation Diagram</p>
</div>

End of image new paragraph.

## Instalation

## Features

## Contact us!

### Citing us

