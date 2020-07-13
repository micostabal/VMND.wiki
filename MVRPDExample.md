## Description of the Problem

The VRPD (Multi-Period Vehicle Routing Problem with Due Dates) is a problem in which the VMND has achieved excellent results, it has outperformed other heuristics as well, specially in instances with huge networks (100 customers).This problem can be succintly described with the following parameters and characteristics:
* A directed graph G(V, E), in which the set V = {0, 1, ..., n} consists of a depot (the 0 vertex) and the customers or retailers (1, ..., n), denoted as V'. A non-negative cost c_{ij} or a distance is provided for each pair of vertices.
* An amount of periods H.
* A maximum amount of vehicles m that can be used in every period.
* A demand q_{i} for every customer in V'.
* A capacity Q for every vehicle.
* A set of optional customers C, a subset of V'. The demand for the other customers must be met within the periods 1, ..., H.
* Every mandatory customer has asociated to it a release date r_{i} and a due date d_{i}. These are the periods when the products of the i'th customer arrive to the depot and are available to be dispatched and the last period in which his products can be delivered respectively.
* In case the optional customers are not visited, we incur in a penalty of p_{i} in the objective function.
* There is a cost of storing inventory on the depot for every period after the release date of the products of h_{i} for customer i.

As these parameters are considered, MVRPD minimizes the sum of the routing cost, the holding costs in the depot and finally the penalty costs. The optimal solution will be the routes and quantities of each vehicle in each period. Among other type of variables, the formulation of [Larrain et al 2019](https://www.researchgate.net/publication/333450328_Exact_solution_methods_for_the_multi-period_vehicle_routing_problem_with_due_dates) defines the binary variables x_i_j_t for the decision of traversing the arc (i, j) by some vehicle in the period t and all neighborhoods are built upon them.

In this article two neighborhoods are implemented, namely the period neighborhood and the K-Vicinities Neighborhood. As it can be seen in the illustration down below, the example portrays the period neighborhood for the parameterization t = 2.

<div align="center">
<img src=Diagrams/MVRPDNeighborhoods.PNG >
<p>Neighborhood definition for the implemented VMND algorithm for the MVRPD.</p>
</div>

Also, the K-Vicinities can be seen for k = 3, which freezes the x variables which have at least one vertex inside the three nearest neighbors of i_{p} (V_{3}(i_{p}) with light blue). Let's recall that according to this implementation the parameterizations of the second neighborhood are asociated to each of the vertices, for which the set V_{k}(i_{p}) is calculated.

## Boilerplate code, Imports and the creation of the file

To start with, we will asume we are located inside the Instances foolder (the file __MVRPDExample__ will be contain all this code as well), otherwise, the paths of the imports shall
be modified relatively.


## Creation of the MPS File

As we can read in the user's guide, the first step to solve an instance is to have the model in a mps format. To do this we have already entered the module .

## Creation on the Neighborhoods

## Executing the VMND Heuristic

