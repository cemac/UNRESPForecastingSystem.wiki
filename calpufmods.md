* If using a 100m resolution, increase `mxnx` and `mxny` to `901` and `541` respectively
in params.puf
* In params.puf, change `mxnz` from `12` to `27` and `mxrec` from `10000` to `20000`.
* In calpuff.for, near the end of subroutine `comp` (e.g. just after the call
to FOGOUT), insert the following lines of code to write out the hourly
concentrations to individual file:
```fortran
do i s p e c =1, nspec
wr i t e ( i n f i l e , 1 0 0 0 0 ) i spe c , nn
10000 format ( ’ concrec ’ , I2 . 2 , I4 . 4 , ’ . dat ’ )
open (50 , f i l e=i n f i l e )
do i =1, nr e c
wr i t e ( 5 0 ,  ) c h i r e c ( i , i s p e c )
end do
end do
c l o s e (5 0)
```
* Also add `character*150 infile` to the declarations of this subroutine.