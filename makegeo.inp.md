# Changes to makegeo

* LUDAT – Set to data/lulc1km_masaya.dat (or whatever the path
to the land-use input data file is).
* TERRDAT – Set to data/masaya.dat (or whatever the path to the
terrain input data file is).
* GEODAT – Set to e.g. geo_masaya.dat. This is the main output
file that will serve as input to CALMET for the geophysical data.
* RUNLST – Set to e.g. geo_masaya.lst
* LCFILES – Set to T to keep all filenames lowercase.
* LSNOW – Set to F (we don’t have any snow data)
* IUTMZN – Set to 16
* XREFKM – Set to 525.09417
* YREFKM – Set to 1294.23926
* NX – Set to 91 (1km res) or 901 (100m res)
* NY – Set to 55 (1km res) or 541 (100m res)
* DGRIDKM – Set to 1.0 (1km res) or 0.1 (100m res)
* Comment out (i.e. replace all occurrences of ‘ !’ with ‘*’) the entries
in subgroup 4c and 4e