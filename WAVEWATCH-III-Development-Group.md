# The WAVEWATCH III&trade; Development Group (WW3DG) 

The development of WAVEWATCH III relies on the efforts of a team of developers that have worked tirelessly to make this an effective community tool. With the expansion of physical and numerical parameterizations available, the list of contributors to this model keeps growing. The development group consists of a core group of developers that are involved in overall code development, debugging and optimization as well as a larger group that has either made or continues to make contributions to physics packages and numerics. The following is a list of contributors (both past and present) of this development group (in alphabetic order as seen in the manual):


* **Abdolali, Ali** (UCAR at NOAA/NCEP/EMC, USA) 
  Unstructured grids, Prallelization efficiency, Wave-Surge coupling, General code development support and code management for WAVEWATCH III.

* **Accensi, Mickael** (LOPS, France) 
  NetCDF for input and output (ww3\_prnc, ww3\_bounc, ww3\_ounf, ww3\_ounp, ww3\_trnc), namelist input files, OASIS coupling, installing and compiling environment, and general code development support.

* **Alves, Jose-Henrique** (SRG at NOAA/NCEP/EMC, USA) 
  Shallow water physics packages, development of space-time wave-height extremes approach, General code development support and code management for WAVEWATCH III.

* **Ardhuin, Fabrice** (LOPS, France, previously at SHOM) 
  Various parameterization packages (ST3, ST4, BS1, BT4, IG1, REF1, IS2...), interface with unstructured grid schemes, tidal analysis, and some I/O aspects (estimation of fluxes, adaptation of NetCDF). 

* **Babanin, Alexander** (University of Melbourne, Australia)
  ST6 project leader, source functions (wind input, whitecapping dissipation, swell dissipation, negative input, physical constraints); sea ice source function IC5.

* **Barbariol, Francesco** (ISMAR-CNR, Italy) 
  Development of a space-time wave-height extremes approach.

* **Benetazzo, Alvise** (ISMAR-CNR, Italy) 
  Development of a space-time wave-height extremes approach.

* **Bidlot, Jean** (ECMWF, UK) 
  Updates to physics package ST3.

* **Booij, Nico** (Delft University of Technology, The Netherlands, retired) 
  Original design of source code pre-processor **w3adc**, basic method
  of documentation and other programming habits. Spatially varying wavenumber
  grid.

* **Boutin, Guillaume** (LOPS, France) 
  Contribution to IS2 and IC2. 

* **Bunney, Chris** (Met Office, UK) 
Additional spectral partitioning schemes and netCDF outputs for SMC grid.

* **Campbell, Tim** (Naval Research Laboratory, USA) 
  Search and regrid utilities, irregular grids, regression testing shell script, ESMF interface module, 
  and overall code development support.

* **Chalikov, Dmitry V.** (Formerly UCAR at NOAA/NCEP/EMC)  Co-author of the
  TC96 input and dissipation parameterizations and source code.

* **Chawla, Arun**(NOAA/NCEP/EMC, USA) 
  Support of code development at NCEP, GRIB packing, automated grid generation
  software.

* **Cheng, Sukun** (while at Clarkson University, USA) 
  Original author of the code that was ported into WW3 (for model version 5) as the improved ``IC3'' parameterization for effect of sea ice on waves.

* **Collins, Clarence** (while an NRL/ASEE post-doc, USA) 
  Origination of IC4 (sea ice source function).

* **Filipot, Jean-Fran{\c c}ois** (France Energy Marine, formerly at SHOM then LOPS, France).
  Unification of whitecapping and breaking in ST4. 

* **Flampouris, Stylianos S.** (IMSG at NOAA/NCEP/EMC, USA) 
      Wave Data Assimilation, communication between DA systems and the model (ww3\_uprstr) 

* **Foreman, Mike**  (IOS, Canada) 
  Versatile tidal analysis package. 

* **Ginis, Isaac** (University of Rhode Island, USA) 
  Development of source code for sea-state dependent wind stress calculations (FLD1, FLD2).

* **Hara, Tetsu** (University of Rhode Island, USA) 
  Development of source code for sea-state dependent wind stress calculations (FLD1, FLD2).

* **Hesser, Tyler J.** (US Army Engineer Research and Development Center Coastal and Hydraulics Laboratory) 
 Unstrucutred grids, Shallow water physics.

* **Janssen, Peter** (ECMWF, United Kingdom) 
  Original version of WAM-Cycle 4 package (ST3), canonical transform for the second order wave spectrum.

* **Leckler, Fabien** (LOPS, France) 
  Breaking parameters from source terms and contributions to ST4.

* **Li, Jian-Guo** (UK MetOffice, United Kingdom) 
  SMC grid, second order UNO schemes and rotated grids.

* **Lind, Kevin**  (DoD PETTT, USA) 
  Improvements to performance of some multi-grid functions.
 
* **Liu, Qingxiang** (University of Melbourne, Australia)
  Sea ice source function IC5; updates to source term package ST6.

* **Meixner, Jessica** (NOAA/NCEP/EMC, USA) 
  Coupled modeling development, general code development support and code management for WAVEWATCH III.
 
* **Mentaschi, Lorenzo**  (European Commission, Joint Research Centre, JRC,
  formerly at the University of Genova, Italy) 
  Development of the Unresolved Obstacles Source Term (UOST).
 
* **Orzech, Mark**  (Naval Research Laboratory, USA) 
  Source terms for effects of mud (BT8, BT9).

* **Padilla--Hernandez, Roberto**  (IMSG at NOAA/NCEP/EMC, USA) 
  Support of code development at NCEP, editing.

* **Perrie, William** (Bedford Institute of Oceanography, Canada)
 Two-Scale Approximations for non-linear interactions (NL4).

* **Rawat, Arshad** (MIO, Mauritius and LOPS, France) 
  Contribution to second order spectrum and free infragravity wave sources (IG1).    

* **Reichl, Brandon** (NOAA/GFDL and Princeton University; Formerly at University of Rhode Island, USA) 
  Development and coding of source code for sea-state dependent wind stress calculations (FLD1, FLD2).

* **Rogers, W. Erick**  (Naval Research Laboratory, USA) 
  Irregular grids, effects of sea ice (e.g. IC1, IC2, IC3, IC4, IC5) and mud (BT8, BT9), ST6 package (source material and advice), adaptation/interfacing of conservative remapping software, tripole grid, regression tests.

* **Roland, Aron** (T. U. Darmstadt, Germany) 
  Advection on unstructured (triangle-based) grids and meshing tools, Prallelization efficiency, Implementation of Implicit Solver.

* **Sevigny, Caroline** (UQAR, Canada) 
  Contribution to ice scattering including ice break-up.

* **Shen, Hayley** (Clarkson Univ.) 
  Supervised contributions by Zhao and Cheng on the ``IC3'' parameterization for effect of sea ice on waves.

* **Saulter, Andy** (Met Office, UK)
Testing and support for code development at the Met Office.

* **Sikiric, Mathieu Dutour** (IRB, Croatia) 
  Multi-grid computations with unstructured (triangle-based) grids, Prallelization efficiency, Implementation of Implicit Solver.

* **Szyszka, Mark** (RPS Group, Australia) 
  Identifying several bugs in the code development process and providing fixes for Openmp issues.

* **Smith, Jane M.** (US Army Engineer Research and Development Center Coastal and Hydraulics Laboratory) 
 Unstrucutred grids, Shallow water physics.

* **Tolman, Hendrik L.** (DOC/NOAA/NWS/OSTI, USA). 
  General code architecture, original WAVEWATCH-I, II and III models. Ongoing model
  development.

* **Toulany, Bash** (Bedford Institute of Oceanography, Canada)
 Two-Scale Approximations for non-linear interactions (NL4).

* **Tracy, Barbara** (US Army Corps of Engineers, ERDC-CHL, USA, retired) 
  Spectral partitioning.

* **Van Vledder, Gerbrant Ph.** (Delft University of Technology, NL) 
  Webb-Resio-Tracy exact nonlinear interaction routines, as well as some of
  the original service routines.

* **Van Der Westhuysen, Andre**(IMSG at NOAA/NCEP/EMC, USA) 
  Support of code development at NCEP, wave system tracking, addition of triad interactions.

* **Young, Ian** (University of Melbourne, Australia)
  ST6 source functions (wind input, whitecapping dissipation).

* **Zhao, Xin** (while at Clarkson University, USA) 
  Original author of the code that was ported into WW3 (model version 4) as the ``IC3'' parameterization for effect of sea ice on waves.

* **Zieger, Stefan** (Bureau of Meteorology, Australia) 
  ST6 source term package, code and testing.
