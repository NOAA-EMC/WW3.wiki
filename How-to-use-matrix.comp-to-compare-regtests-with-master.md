#  How to use matrix.comp to compare regtests with develop/master

## 1. Have a "base" and "comp"  directories of WW3 

First, you will want two different directories your "base" which is likely whatever branch you are working on and then a copy of the current master for your "comp".  For example this might be:

<pre>
 git clone https://github.com/fork/WW3  ww3_develop 
 cd ww3_develop 
 sh model/bin/ww3_from_ftp.sh     # to get the binary regtest files needed 
 cd ../
 cp -r ww3_develop ww3_branch 
 cd ww3_branch
 git checkout --track origin/branch   #where "branch" is the branch you are working on 
</pre> 

## 2. Run desired regression tests
 
Then you will want to run the desired regression tests in both the "base" and "comp" directories.  This might be running the whole matrix of regression tests via a wrapper around matrix.base such as from the regtests directory using the bin/matrix_ncep or the bin/matrix_datarmor wrappers for matrix.base for a particular machine.  

## 3. Run matrix.comp script 

Then, you are ready to run the script, so from the ww3_branch/regtests directory: 
<pre>
./bin/matrix.comp all basedir compdir
</pre>
to compare all of the regression tests, or to just compare one regression test
<pre>
./bin/matrix.comp ww3_tp1.1 
</pre>

## 4. Look at results

The output will be two files "matrixCompFull.out" and "matrixCompSummary.out" which will list the tests that are identical or not and which files differ.  As of May 30, 2018 not all of WW3 is bit-identical, meaning we expect some tests to come out with differences. VLab issue #45652 is open to address this issue.  For now (as of 11/05/2018 commit cfbc9ac2), the known list of not bit-identical tests from matrix.base are: 
<pre>
mww3_test_03/./work_PR2_UQ_MPI_d2                     (8 files differ)
mww3_test_03/./work_PR2_UNO_MPI_d2                     (8 files differ)
mww3_test_03/./work_PR3_UQ_MPI_d2_c                     (8 files differ)
mww3_test_03/./work_PR3_UQ_MPI_d2                     (8 files differ)
mww3_test_03/./work_PR3_UNO_MPI_d2_c                     (9 files differ)
mww3_test_03/./work_PR1_MPI_d2                     (9 files differ)
mww3_test_03/./work_PR3_UNO_MPI_d2                     (9 files differ)
mww3_test_07/./work_PR3_UQ                     (3 files differ) on NOAA HPC with intel
ww3_tp2.10/./work_MPI_OMPH                     (7 files differ) on NOAA HPC with intel
ww3_tp2.15/./work_5km                     (1 files differ) wind.ww3 on NOAA HPC with intel
ww3_tp2.15/./work_MPI_5km                     (1 files differ) wind.ww3 on NOAA HPC with intel
</pre>
Note, there are currently a few more regtests that should be added to this list see issues. 

(See VLab issue #56247 for updates on reducing the list above.) 