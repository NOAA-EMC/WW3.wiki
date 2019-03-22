<ul>        
        <li class="reg">The model is written in ANSI standard FORTRAN 90, fully
        modular and fully allocatable.</li>        
        <li class="reg">The model uses a regularly spaced longitude-latitude grid
        (longitude and latitude increment do not need to be equal) and, optionally, a
        Cartesian grid.</li>        
        <li class="reg">The model is set up for traditional one-way nesting, where
        model grids are run as separate models consecutively, starting with the models
        with the lowest spatial resolution..</li>        
        <li class="reg">With model version 3.14, a `mosaic' approach is available,
        where an arbitrary number of grids can be considered with full two-way
        interactions between all grids, effectively making the mosaic of grids operate
        as a single model with variable spatial resolution (Tolman, 2006, 2008).<span
        style="COLOR:#007f00;"> New in model version 3.14</span>. </li>        
        <li class="reg">The mosaic approach introduced in version 3.14 only considers
        static grids. Relocatable grids within the mosaic are being developed.
        Already available in model version 3.14 is an approach where (a mosaic of
        grids) moves along a user-defined path. This allows for moving grid modeling
        of hurricanes away from the coast (Tolman and Alves, 2005).<span
        style="COLOR:#007f00;"> New in model version 3.14</span> </li>        
        <li class="reg">Wave energy spectra are discretized using a constant
        directional increment (covering all directions), and a spatially varying
        wavenumber grid. The latter grid corresponds to an invariant logarithmic
        intrinsic frequency grid (Tolman and Booij 1998).</li>        
        <li class="reg">Both a first order accurate and third order accurate numerical
        scheme are available to describe wave propagation (Tolman 1995). The
        propagation scheme is selected at the compile level.</li>        
        <li class="reg">The source terms are integrated in time using a dynamically
        adjusted time stepping algorithm, which concentrates computational efforts in
        conditions with rapid spectral changes (Tolman 1992, 1997, 1999a, 2009).</li>        
        <li class="reg">The model can optionally be compiled to include shared memory
        parallelisms using OpenMP compiler directives.</li>        
        <li class="reg">The model can optionally be compiled for a distributed memory
        environment using the Message Passing Interface (MPI, see Tolman 2002a).</li>        
</ul>
