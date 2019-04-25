@ajhenrique
***
# _**Watching Waves: Latest WW3 Code Development News**_

## 25 April 2019  
## New versions of `master` and `develop` have been pushed to the NOAA-EMC repo this week, please update your forks accordingly!
### [WAVEWATCH-III.v6.07.1](https://github.com/NOAA-EMC/WW3/releases/tag/6.07.1) becomes the [latest release tag](https://github.com/NOAA-EMC/WW3/tree/6.07.1), and includes only hotfixes:
* Bugfix in ww3_ounf.ftn: NBIPART check against NOSWLL. See #2.
* Updating link files for grib compile, change to ww3_uprstr for clean compile with OMPH OMPG flags,
* Option for writing to fixed netcdf gridded output file with NCO switch (more appropriate fix in v7, see #8).
* DB1 depth-breaking_bugfix: added proper scaling coefficients for radian freq. [radHz]. See #7.
### The [develop branch](https://github.com/NOAA-EMC/WW3/tree/develop) was also updated with Hotfixes and opened development for WAVEWATCH III<sup>&reg;</sup> v7.

## 21 March 2019

**WAVEWATCH III<sup>&reg;</sup> version (6.07)** is the new public version via **GitHub** based on the
previous official model release (version 5.16). The following are new features
added and code-structure modifications made in WAVEWATCH III 6.07 since
the previous release.
* Preparing for next model version, adding optional instrumentation
to code for profiling of memory use (model version 6.00).
*  Separates Stokes drift spectrum calculation (US3D) from OUTG and
provides new option to output surface Stokes drift partitioned into
run-time defined frequencies (USSP) (model version 6.01).
*  Adds a new module for ESMF interface (model version 6.02).
*  Adds a capability to update restart file’s total energy based on independent
significant wave height analysis (model version 6.03).
*  Adds domain decomposition for unstructured implicit schemes using
PDLIB (Parallel Domain Decomposition Library) and ParMetis
(model version 6.04).
Updates the namelist options for the following programs: ww3 ounf,
ww3 ounp, ww3 trnc, ww3 bounc, and ww3 shel (model version
6.05).
*  Adding IC5 (the extended FS model) as a sea ice source term option
(model version 6.06).
* Other additions include updates on source term parameterizations such
IC2, IS2, ST4, REF1.
***
