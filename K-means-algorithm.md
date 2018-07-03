### K-means algorithms 

k-means has lots of variations to optimize for certain types of data.

At a high level, they all do something like this:

    k-means picks points in multi-dimensional space to represent each of the k clusters. These are called centroids.
    Every patient will be closest to 1 of these k centroids. They hopefully won’t all be closest to the same one, so they’ll form a cluster around their nearest centroid.
    What we have are k clusters, and each patient is now a member of a cluster.
    k-means then finds the center for each of the k clusters based on its cluster members (yep, using the patient vectors!).
    This center becomes the new centroid for the cluster.
    Since the centroid is in a different place now, patients might now be closer to other centroids. In other words, they may change cluster membership.
    Steps 2-6 are repeated until the centroids no longer change, and the cluster memberships stabilize. This is called convergence.
