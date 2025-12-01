The issue numbers and pull request number below refer to the issues/PRs in the github repository for the develop branch. Draft PRs are not listed here.

| PR Author | Pull request number | Estimated Commit Date | Status |	Description/Comments | Main EMC Code Manager for PR | 
| :------------- |  :------------- |  :------------- | :------------- | :------------- | :------------- |
| [kestonsmith-noaa](https://github.com/kestonsmith-noaa) | [#1528](https://github.com/NOAA-EMC/WW3/pull/1528) | 11/13 | Merged | Make implicit time stepping scheme on unstructured meshes reproducible | Ming |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1521](https://github.com/NOAA-EMC/WW3/pull/1521) | 11/17 | Merged | Replace EXTERNAL declarations with INTERFACE and CONTAINS for safer procedure referencing in WW3 and operational workflow | Jessica |
| [kestonsmith-noaa](https://github.com/kestonsmith-noaa) | [#1524](https://github.com/NOAA-EMC/WW3/pull/1524) | 11/19 | Merged | Bit for bit reproducible implicit time stepping on unstructured mesh | Ming |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1531](https://github.com/NOAA-EMC/WW3/pull/1531) | 11/21 | Merged | Fix SCOTCH and MPI_COMM_RANK explicit-interface warnings for debug build | Jessica |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1536](https://github.com/NOAA-EMC/WW3/pull/1536) | 11/26 | Merged | Add explicit interfaces for BACIO and g2 routines to remove Intel #8889 warnings | Jessica |
| [kestonsmith-noaa](https://github.com/kestonsmith-noaa) | [#1538](https://github.com/NOAA-EMC/WW3/pull/1538) | - | In review | Bcs imp b4 b | Ming |

The following is the commit queue for the branch dev/ufs-weather-model which follows the ufs-weather-model's [commit queue](https://github.com/ufs-community/ufs-weather-model/wiki/Commit-Queue): 
 
| PR Author | Pull request number | Estimated Commit Date | Status |	Description/Comments | Main EMC Code Manager for PR | 
| :------------- |  :------------- |  :------------- | :------------- | :------------- | :------------- |
| [JessicaMeixner-NOAA](https://github.com/JessicaMeixner-NOAA) | [#1510](https://github.com/NOAA-EMC/WW3/pull/1510) | 10/27 | Merged  | Update dev/ufs-weather-model to fix warnings and add develop (including [#1423](https://github.com/NOAA-EMC/WW3/pull/1423) and [#1433](https://github.com/NOAA-EMC/WW3/pull/1433)) | Ming |
| [NickSzapiro-NOAA](https://github.com/NickSzapiro-NOAA) | [#1423](https://github.com/NOAA-EMC/WW3/pull/1423) | 10/27 | Merged with [#1510](https://github.com/NOAA-EMC/WW3/pull/1510) | Use ymd instead of uninitialized date in timeInit for (unused?) optDate in alarmInit   | Jessica  | 
| [NickSzapiro-NOAA](https://github.com/NickSzapiro-NOAA) | [#1433](https://github.com/NOAA-EMC/WW3/pull/1433) | 10/27 |Merged with [#1510](https://github.com/NOAA-EMC/WW3/pull/1510) |  Consistent character(len=80) :: stdname  | Jessica  | 
| [DusanJovic-NOAA](https://github.com/DusanJovic-NOAA) | [#1482](https://github.com/NOAA-EMC/WW3/pull/1482) | - |Approved, waiting for UFS testing/queue  |  Remove local copy of FindESMF.cmake and rename esmf target to ESMF::ESMF  | Jessica |
| [DusanJovic-NOAA](https://github.com/DusanJovic-NOAA) | [#1494](https://github.com/NOAA-EMC/WW3/pull/1494) |  | Approved, waiting for UFS testing/queue | Add tracing instrumentation to nuopc driver | Jessica |
| [NickSzapiro-NOAA](https://github.com/NickSzapiro-NOAA) | [#1211](https://github.com/NOAA-EMC/WW3/pull/1211) | - | Waiting for other PRs | meshcap pdlib IC4 | -  |
| [danishyo](https://github.com/danishyo) | [#1402](https://github.com/NOAA-EMC/WW3/pull/1402)| - | Waiting for feedback from PR author| Fix zero boundary and orbital velocity issue in the cap| Saeideh| 
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1530](https://github.com/NOAA-EMC/WW3/pull/1530) | - | Approved, waiting for UFS testing/queue | Fix MPI_WTIME interface warning in debug build using mpi_f08 | Jessica |
| [mingchen-NOAA](https://github.com/mingchen-NOAA) | [#1534](https://github.com/NOAA-EMC/WW3/pull/1534) | - | Approved, waiting for UFS testing/queue | Address compilation warnings and merge develop into dev/ufs-weather-model | Jessica |
