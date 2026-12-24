The issue numbers and pull request number below refer to the issues/PRs in the github repository for the develop branch. Draft PRs are not listed here.

| PR Author | Pull request number | Estimated Commit Date | Status |	Description/Comments | Main EMC Code Manager for PR | 
| :------------- |  :------------- |  :------------- | :------------- | :------------- | :------------- |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1661](https://github.com/NOAA-EMC/WW3/pull/1661) | 12/10 | Merged | Fix uninitialized ST4 cutoff frequency in ww3_ounp | Jessica |
| [HendrikTolman-NOAA](https://github.com/HendrikTolman-NOAA) | [#1673](https://github.com/NOAA-EMC/WW3/pull/1673) | 12/10 | Merged | Have workflow pinned to ubuntu 24.04 | Ming |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1659](https://github.com/NOAA-EMC/WW3/pull/1659) | 12/11 | Merged | Fix WMIOPO segfault by using local pointers for unified point output | Jessica |
| [JessicaMeixner-NOAA](https://github.com/JessicaMeixner-NOAA) | [#1676](https://github.com/NOAA-EMC/WW3/pull/1676) | 12/11 | Merged | Update PR template to add transparency on Generative AI | Ming |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1677](https://github.com/NOAA-EMC/WW3/pull/1677) | 12/14 | Merged | Update WW3 to Spack-Stack 2.1.1 | Jessica |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1680](https://github.com/NOAA-EMC/WW3/pull/1680) | 12/24 | Merged | Merge dev/ufs-weather-model into develop | Jessica |
| [HendrikTolman-NOAA](https://github.com/HendrikTolman-NOAA) | [#1663](https://github.com/NOAA-EMC/WW3/pull/1663) | - | In review | W3SLN1: avoid division by zero for USTAR = 0 in the filter frequency | Ming |
| [HendrikTolman-NOAA](https://github.com/HendrikTolman-NOAA) | [#1665](https://github.com/NOAA-EMC/WW3/pull/1665) | - | In review | W3SIN2: edge values of the beta table outside its range | Ming |
| [HendrikTolman-NOAA](https://github.com/HendrikTolman-NOAA) | [#1667](https://github.com/NOAA-EMC/WW3/pull/1667) | - | In review | ST2 fix; using FPIMIN (= 0.009) instead of hardwired value of 0.008 | Ming |
| [HendrikTolman-NOAA](https://github.com/HendrikTolman-NOAA) | [#1669](https://github.com/NOAA-EMC/WW3/pull/1669) | - | In review | W3SDS2: lower limit 1 for the frequency index IKHW of the mixing scale | Ming |
| [HendrikTolman-NOAA](https://github.com/HendrikTolman-NOAA) | [#1671](https://github.com/NOAA-EMC/WW3/pull/1671) | - | In review | Fix inconsistencies of constants in Xnl library | Ming |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1688](https://github.com/NOAA-EMC/WW3/pull/1680) | - | In review | Fix OpenMP race condition in W3SWL6 causing intermittent ST6 regression test failures | Saeideh |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1690](https://github.com/NOAA-EMC/WW3/pull/1690) | - | In review | Remove unused matrix_ncep regression test script | Saeideh |
| [jcwarner-usgs](https://github.com/jcwarner-usgs) | [#1622](https://github.com/NOAA-EMC/WW3/pull/1622) | - | In review | added new vars, add vars to OARST, encode W3_CURSP for wavenumber dep | Saeideh/Ming |

The following is the commit queue for the branch dev/ufs-weather-model which follows the ufs-weather-model's [commit queue](https://github.com/ufs-community/ufs-weather-model/wiki/Commit-Queue): 
 
| PR Author | Pull request number | Estimated Commit Date | Status |	Description/Comments | Main EMC Code Manager for PR | 
| :------------- |  :------------- |  :------------- | :------------- | :------------- | :------------- |
| [gspetro-NOAA](https://github.com/gspetro-NOAA) | [#1614](https://github.com/NOAA-EMC/WW3/pull/1614) | 11/5 | merged | Upgrade UFS WM to spack-stack v2.1.x | Ming |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1642](https://github.com/NOAA-EMC/WW3/pull/1642) | 11/17 | merged | Sync WW3 develop to dev/ufs-weather-model 20261026 | Jessica |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1652](https://github.com/NOAA-EMC/WW3/pull/1652) | 11/19 | merged | [v17] Fix GitHub CI workflow failures | Jessica |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1640](https://github.com/NOAA-EMC/WW3/pull/1640) | 11/19 | merged | [v17] Fix incorrect propagation time step to solve the GFSv17 slowdown issue | Jessica |
| [JessicaMeixner-NOAA](https://github.com/JessicaMeixner-NOAA) | [#1656](https://github.com/NOAA-EMC/WW3/pull/1656) | 11/19 | merged | (production/gfsv17) Add Nimbus changes to CMake file | Ming/Jessica |
| [DeniseWorthen](https://github.com/DeniseWorthen) | [#1646](https://github.com/NOAA-EMC/WW3/pull/1646) | 12/4 | merged | PR1: Speed up source terms on PDLIB unstructured meshes | Ming |
| [DeniseWorthen](https://github.com/DeniseWorthen) | [#1647](https://github.com/NOAA-EMC/WW3/pull/1647) | 12/7 | merged | PR3: Speed up gridded-output gather and netCDF restart write | Ming |
| [DeniseWorthen](https://github.com/DeniseWorthen) | [#1648](https://github.com/NOAA-EMC/WW3/pull/1648) | 12/7 | merged | PR2: Speed up PDLIB explicit propagation; optional domain reorder | Ming |
| [DeniseWorthen](https://github.com/DeniseWorthen) | [#1649](https://github.com/NOAA-EMC/WW3/pull/1649) | 12/7 | merged | PR4: Add optional local fill of coupled import fields (import_local) | Ming |
| [danishyo](https://github.com/danishyo) | [#1402](https://github.com/NOAA-EMC/WW3/pull/1402)| - | Waiting for feedback from PR author| Fix zero boundary and orbital velocity issue in the cap| Saeideh|

