# Frequently Asked Questions

This page is a collection of frequently asked questions from WW3 users and developers.

## How to cite WAVEWATCH III<sup>&reg;</sup>

The WAVEWATCH III<sup>&reg;</sup> Development Group (WW3DG), 2019: User manual and system documentation of  WAVEWATCH III<sup>&reg;</sup> version 6.07. Tech. Note 333, NOAA/NWS/NCEP/MMAB, College Park, MD, USA, 326 pp. + Appendices. 

## How to debug error messages: 

A common question is: _I got the following error_
<pre>
forrtl: severe (174): SIGSEGV, segmentation fault occurred
Image              PC                Routine            Line        Source           
 
ww3_shel           00000000006C1E45  Unknown               Unknown  Unknown
ww3_shel           00000000006BFC07  Unknown               Unknown  Unknown
ww3_shel           0000000000661A64  Unknown               Unknown  Unknown
ww3_shel           0000000000661876  Unknown               Unknown  Unknown
ww3_shel           00000000005F1976  Unknown               Unknown  Unknown
ww3_shel           00000000005F7440  Unknown               Unknown  Unknown
libpthread.so.0    00002AAAABC71850  Unknown               Unknown  Unknown
ww3_shel           00000000004F042D  Unknown               Unknown  Unknown
ww3_shel           00000000004E91D3  Unknown               Unknown  Unknown
ww3_shel           00000000004936C3  Unknown               Unknown  Unknown
ww3_shel           0000000000415929  Unknown               Unknown  Unknown
ww3_shel           0000000000404E5E  Unknown               Unknown  Unknown
libc.so.6          00002AAAAC117C36  Unknown               Unknown  Unknown
ww3_shel           0000000000404D69  Unknown               Unknown  Unknown
</pre>
_what do I do?_

First, add traceback flags in the comp. (This will either be comp.<compiler> or in cmplr.env depending on which you are using).    Then you should get a line number of the program so that you can then traceback the error to. 

### Linking error when compiling (most likely this is more of a development group FAQ than users group): 

Here gx_outp was not compiling and giving the following error:  


<pre>
The error was: 
ad3 : processing w3triamd 
ad3 : processing w3iopomd 
ad3 : processing w3flx2md 
ad3 : processing wmmdatmd 
ad3 : processing w3sic3md 
ad3 : processing gx_outp 
      Linking gx_outp
      *** error in linking ***
 
 
gx_outp.o: In function `gxoutp_IP_gxexpo_':
gx_outp.F90:(.text+0x390a): undefined reference to `w3flx2md_mp_w3flx2_'
</pre>

If you look in the makefile for the line of what all in linked and is set as a dependency, look at: 
<pre>
$(aPe)/gx_outp : $(aPo)/w3odatmd.o
$(aPe)/gx_outp : $(aPo)/wmmdatmd.o
$(aPe)/gx_outp : $(aPo)/w3parall.o
$(aPe)/gx_outp : $(aPo)/w3triamd.o
$(aPe)/gx_outp : $(aPo)/w3flx2md.o
$(aPe)/gx_outp : $(aPo)/w3sic3md.o
$(aPe)/gx_outp : $(aPo)/w3iogrmd.o
$(aPe)/gx_outp : $(aPo)/w3iopomd.o
$(aPe)/gx_outp : $(aPo)/gx_outp.o
        @$(aPb)/link gx_outp  w3gdatmd w3wdatmd w3adatmd w3idatmd w3odatmd        wmmdatmd w3parall w3triamd  w3flx2md        w3sic3md w3iogrmd w3iopomd constants w3servmd w3timemd w3arrymd w3dispmd w3gsrumd
</pre>

in the original makefile the w3flx2md was not included, but needed to be there.  

To fix this, go into make_makefile and search for w3flx2md  you will find: 
<pre>
   FLX2) str_st1='OK' ; str_st2='OK' ; str_st3='no' ; str_st6='OK'
         flx='w3flx2md'
         flxx=$NULL ;;
</pre>

So you need to add the variable flx into the make_makefile for the appropriate program: 
<pre>
      gx_outp) IDstring='GrADS input file generation for point output'
               core=
               data="$memcode w3gdatmd w3wdatmd w3adatmd w3idatmd w3odatmd"
               prop=
             source="$pdlibcode $pdlibyow $db $bt $setupcode wmmdatmd w3parall w3triamd $ln $flx $stx $nlx $btx $tr $bs $xx $is $ic"
                 IO='w3iogrmd w3iopomd'
                aux='constants w3servmd w3timemd w3arrymd w3dispmd w3gsrumd' ;;
</pre>