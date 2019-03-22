<ul>        
        <li class="reg">The governing equations of WAVEWATCH III<sup>&reg;</sup> include
        refraction and straining of the wave field due to temporal and spatial
        variations of the mean water depth and of the mean current (tides, surges
        etc.), when applicable.</li>        
        <li class="reg"> Parameterizations of physical processes (source terms)
        include wave growth and decay due to the actions of wind, nonlinear resonant
        interactions, dissipation (`whitecapping'), bottom friction, surf-breaking
        (i.e., depth-induced breaking) and scattering due to wave-bottom
        interactions. The model is prepared for triad interactions and is prepared for
        other, as of yet undefined source terms, but the latter have not been
        implemented yet. <span style="COLOR:#007f00;"> WAM cycle 4, bottom scattering,
        surf zone physics and wetting/drying new in model version 3.14</span>.</li>        
        <li class="reg">Wave propagation is considered to be linear. Relevant
        nonlinear effects such as resonant interactions are, therefore, included in
        the source terms (physics).</li>        
        <li class="reg">The model includes several alleviation methods for the Garden
        Sprinkler Effect (Booij and Holthuijsen, 1987, Tolman, 2002c).</li>        
        <li class="reg">The model includes sub-grid representation of unresolved
        islands (Tolman 2002e). A software package based on Matlab<sup><small>&reg
        </sup> </small> has been developed to automate generation of grids including
        obstructions due to unresolved islands (Chawla and Tolman, 2007, 2008).  <span
        style="COLOR:#007f00;"> Grid generation package first distributed with model
        version 3.14 through model distribution web page (see below).</span> </li>        
        <li class="reg">The model includes options for choosing various term packages,
        some intended for operations, others for research. The source term packages
        are selected at the compile level.</li>        
        <li class="reg">The model includes dynamically updated ice coverage.</li>        
        <li class="reg">The model is prepared for data assimilation, but no data
        assimilation package is provided with the present distribution of the source
        code.</li>        
        <li class="reg">Spectral partitioning is now available for post-processing of
        point output, or for the entire wave model grid using the Vincent and Soille
        (1991) algorithm (Hanson and Jenssen, 2004; Hanson <I> et al </I>, 2006,
        2009).  <span style="COLOR:#007f00;"> New in model version 3.14</span> </li>
</ul>
