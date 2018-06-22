### Singular Value Decomposition 
The Singular-Value Decomposition, or SVD for short, is a matrix decomposition method for reducing a matrix to its constituent parts in order to make certain subsequent matrix calculations simpler.

A = U . Sigma . V^T

Where A is the real m x n matrix that we wish to decompose, U is an m x m matrix, Sigma (often represented by the uppercase Greek letter Sigma) is an m x n diagonal matrix, and V^T is the  transpose of an n x n matrix where T is a superscript.

The diagonal values in the Sigma matrix are known as the singular values of the original matrix A. The columns of the U matrix are called the left-singular vectors of A, and the columns of V are called the right-singular vectors of A.




Singular value decomposition is a method of decomposing a matrix into three other matrices:

![](https://cdn-images-1.medium.com/max/1600/0*i4rDKIAE0o1ZXtBd.)

Where:

    A is an m × n matrix
    U is an m × n orthogonal matrix
    S is an n × n diagonal matrix
    V is an n × n orthogonal matrix

(orthogonal matrix hold condition AA(trans) = A(trans)A = I 

