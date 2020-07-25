The current release of 2020-07-23 has preliminary implementations of automatic differentiation and of arithmetic on lists. These go together, since arithmetic on lists is very useful for gradient-based optimization, once the model one is fitting is complex enough that it is convenient to represent the parameters as a list of vectors/matrices rather than a single vector. There are some examples at https://github.com/radfordneal/pqR-ad-examples of how these facilities can be used. 

At present, some gradient computations are inefficient, and there are very likely some bugs (perhaps serious ones) in the automatic differentiation code, but the autodifferentiation language facilities are fairly well developed. There might at some point be extensions to allow computation of higher-order derivatives.

The arithmetic on lists is currently done at the R level (after dispatch to a X.list function). It could be made faster by moving this to the C level. One could easily extend this facility to other mathematical functions and to comparisons and logical operations. A more wide-ranging extension would involve using the concept of a "shape" in many other functions, such as rnorm. 

See http://www.cs.utoronto.ca/~radford/ftp/riot2019.pdf for some discussion of automatic differentiation and list arithmetic in pqR.
