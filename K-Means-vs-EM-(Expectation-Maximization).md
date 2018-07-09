### How K-means and EM algorithms are different? 

k-means is a variant of EM, with the assumptions that clusters are spherical.

K means

    Hard assign a data point to one particular cluster on convergence.
    It makes use of the L2 norm when optimizing (Min {Theta} L2 norm point and its centroid coordinates).

EM

    Soft assigns a point to clusters (so it give a probability of any point belonging to any centroid).
    It doesn't depend on the L2 norm, but is based on the Expectation, i.e., the probability of the point belonging to a particular cluster. This makes K-means biased towards spherical clusters.



