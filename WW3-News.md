***
# _**Watching Waves: Latest WW3 Code Development News**_

***

## 22 Jan 2020
### Developers Meeting at 2:30pm ET.

During this first 2020 meeting (Jan 22nd) we will have a presentation by Dr Tom Durrant from Oceanum (Ocean Numeric) focusing on advanced applications of WAVEWATCH III in the MetOcean consultancy industry. 

We will also present a summary of recent developments included in our GitHub repository. The meeting will end with an open forum where all developers can express their ideas and suggestions as well as ask any questions relevant to the development community.  

[Agenda](https://noaa-emc.github.io/WW3/files_devmeet/DevelopmentCallAgenda20200122.pdf)

[Tom Durrant Talk Slides](https://noaa-emc.github.io/WW3/files_devmeet/TomDurrantOceaNum_WW3DevMeeting_20200122.pdf)

***

## 30 Oct 2019
### Developers Meeting at 10:30am EDT.

During this meeting (Oct 30th) we will have a presentation by Dr Aron Roland entitled "Parallelization, Scalability and Memory Usage in WAVEWATCH III". We will also present a summary of recent developments included in the develop branch and updates on master branch changes. The meeting will end with an open forum where all developers can express their ideas and suggestions as well as ask any questions relevant to the development community. 

***

## 30 Sept 2019
### The develop branch was updated today with PRs [#102](https://github.com/NOAA-EMC/WW3/pull/102) and [#107](https://github.com/NOAA-EMC/WW3/pull/107). We plan on making two other major updates in the coming days by merging PRs [#86](https://github.com/NOAA-EMC/WW3/pull/86), [#103](https://github.com/NOAA-EMC/WW3/pull/103) and [#105](https://github.com/NOAA-EMC/WW3/pull/105). Please update your forks accordingly.

### Our Developer Meeting on 3 Oct 2019 is being rescheduled due to conflicts that would not allow broad participation. A new date will be announced soon.

***

## 1 August 2019
### WAVEWATCH III Developers meeting, Thursday, August 1st 2019 10:30am

Thursday, August 1st 2019 is the second bi-monthly WAVEWATCH III Developers meeting since the transition to GitHub. 
During this meeting, we will have a presentation about the unstructured grid implicit scheme implementation in WAVEWATCH III. We will also present a summary of recent developments included in the develop branch and updates on master branch changes. The meeting will end with an open forum where all developers can express their ideas and suggestions as well as ask any questions relevant to the development community. 

Presentation Title: Improving Efficiency and Accuracy of WAVEWATCH III on Unstructured Grids
By Dr. Ali Abdolali - NOAA/EMC

Link to [Abstract](https://noaa-emc.github.io/WW3/files_devmeet/AliAbdolali_Implicit_20190801.pdf)

Link to [presentation by Ali Abdolali](files/WW3DevelopmentCallAbdolalietal.pdf)

Link to [presentation by Brandon Reichl](files/WW3CodingStandards.pdf)

When: Thursday, August 1st 2019, 10:30am EDT

Join hangouts meeting:
 
https://meet.google.com/pwq-vnuq-ady

Teleconference line: 1-877-953-0315

Passcode: 1262920#


## 25 June 2019
### Latest NOAA-EMC repo activities
* Fix to ad3 has been added to develop
  +  Bug fix to ad3 where .mod files could be deleted/moved too soon when running parallel make.
* Added feature to running regtests: option to specify slurm batch queue and output compile and runtime metrics added to develop branch

## 5 June 2019
### WAVEWATCH III Developers meeting, Wed June 5th 2019 10:30am

Wednesday June 5th 02019 is out first bi-monthly WAVEWATCH III Developers meeting since the transition to GitHub. The focus of this meeting will be on the transition to GitHub itself, a description of our new authoritative and trusted repositories, new milestones for v7, and recent developments.

Highlights also include the presentation "Met Office WAVEWATCH III profiling and scale-ability activities" by Dr Andrew Saulter (UKMO), and an open forum where developers can discuss items of interest.

When: Wednesday, June 5th 2019, 10:30am EDT

Presentation material will be posted via google hangouts:

https://meet.google.com/egi-wopu-sqn

For audio, we will use the teleconference line: 1-877-953-0315

Passcode: 1262920#

Let's go modeling!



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
