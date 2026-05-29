This notebook aims to explore how autoencoders learn manifolds, and what happens when we use differnet activation functions.

I aim to make a nice visualisation

- how autoencoders learn maps to things like spheres (3d -> 2d -> 3d)
- how does this change with 
    - autoencoder depth 
    - activation functions (smooth vs not smooth)
    - loss terms (like vae)
    - the type of shape that is being learnt
        - homeomorphic / non-homeomorphic
        - smooth etc. 
- what are the limits of this learnt representation?
- Can i meaningfully traverse this representation?
    - using mathematical things like extracting jacobeans, geodesics, etc. 