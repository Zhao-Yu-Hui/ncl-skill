# NCL File I/O Reference

This document provides detailed information about NCL's supported data formats and file handling capabilities.

## Supported Data Formats

NCL supports the following data formats based on file extensions:

### NetCDF (Network Common Data Format)

**Extensions**: `.nc`, `.cdf`, `.netcdf`

**Online Documentation**: https://www.unidata.ucar.edu/packages/netcdf/

**Features**:
- Full read/write support
- Classic, 64-bit offset, and NetCDF-4 formats supported
- Unlimited dimensions via `filedimdef`
- Compression support (NetCDF-4)
- Group support (NetCDF-4/HDF5)

```ncl
; Open existing file for reading
f = addfile("data.nc", "r")

; Create new file
f = addfile("output.nc", "c")

; Open for writing to existing file
f = addfile("data.nc", "w")

; Read variable
temp = f->temperature

; Write variable
f->new_var = my_data

; Define dimensions
filedimdef(f, "time", -1)  ; unlimited dimension
filedimdef(f, "lat", 180)

; Define variable structure
filevardef(f, "temperature", "time", "lat", "lon")

; Set file options for NetCDF-4
setfileoption("nc", "Format", "NetCDF4Classic")
setfileoption("nc", "CompressionLevel", 5)  ; 0-9

; NetCDF-4 full support (version 6.1.0+)
setfileoption("nc", "Format", "NetCDF4")
```

**NetCDF Options**:

| Option | Description | Values |
|--------|-------------|--------|
| `Format` | Output format | "Classic", "64BitOffset", "NetCDF4Classic", "NetCDF4" |
| `CompressionLevel` | Compression level | 0-9 (higher = more compression) |
| `DefineMode` | Improve write performance | True/False |
| `HeaderReverseSpace` | Reserve space for header growth | True/False |
| `PreFill` | Pre-fill variable data | True/False |
| `SuppressClose` | Keep file open across calls | True/False |
| `MissingToFillValue` | Treat `missing_value` as `_FillValue` | True/False |

---

### HDF (Hierarchical Data Format - version 4)

**Extensions**: `.hdf`, `.hd`

**Online Documentation**: https://www.hdfgroup.org/products/hdf4/

**Features**:
- Read/write SDS (Scientific Data Sets) only
- Vgroup support (read-only)
- Variable names with non-alphanumeric chars converted to underscores
- `hdf_name` attribute preserved for original name lookup

```ncl
f = addfile("data.hdf", "r")

; Variable names may be modified - check hdf_name attribute
var_name = f->var_with_underscores@hdf_name
```

---

### HDF5 (Hierarchical Data Format - version 5)

**Extensions**: `.h5`, `.hdf5`

**Online Documentation**: https://www.hdfgroup.org/HDF5/doc/

**Features**:
- Read/write support
- Group access via `=>` operator
- Unlimited dimensions
- Chunking and compression

```ncl
f = addfile("data.h5", "r")

; Access group
grp = f=>/group_name

; Access variable in group
var = grp->variable_name

; Or directly
var = f=>/group_name/var_name
```

---

### HDF-EOS (Earth Observing System)

**Extensions**: `.hdfeos`, `.he2`, `.he4`

**Features**:
- GRID and SWATH data support (read-only)
- POINT data groups ignored
- Variable names modified for NCL compatibility

```ncl
f = addfile("data.hdfeos", "r")
```

---

### HDF-EOS5 (HDF5-based EOS)

**Extensions**: `.he5`

**Features**:
- GRID, SWATH, and ZA support (read-only)
- POINT headers only
- Full group hierarchy flattened

```ncl
f = addfile("data.he5", "r")
```

---

### GRIB (Gridded Binary)

**Extensions**:
- GRIB1: `.gr`, `.gr1`, `.grb`, `.grib`, `.grb1`, `.grib1`
- GRIB2: `.gr2`, `.grb2`, `.grib2` (version 4.3.0+)

**Online Documentation**:
- GRIB1: https://www.nco.ncep.noaa.gov/pmb/docs/on388/
- GRIB2: https://www.nco.ncep.noaa.gov/pmb/docs/grib2/

**Features**:
- Read-only access
- Automatic variable naming from parameter tables
- Built-in and user-defined parameter tables
- Multiple grid types supported
- Ensemble and probability data

**GRIB Variable Naming Algorithm**:

```
<parameter_short_name>_<grid_type>_<level_type>_<processing_type>

Examples:
TMP_GDS4_ISBL          ; Temperature on isobaric level
A_PCP_192_SFC_acc      ; Accumulated precipitation
PROB_A_PCP             ; Probability of precipitation
VAR_179                ; Unknown parameter (use number)
```

**GRIB Dimensions** (left to right):
1. ensemble/probability
2. initial_time
3. forecast_time
4. level

**GRIB Options**:

```ncl
; Force single-element dimensions
setfileoption("grb", "SingleElementDimensions", "initial_time")

; Thinned grid interpolation method
setfileoption("grb", "ThinnedGridInterpolation", "cubic")  ; or "linear"

; Initial time coordinate type
setfileoption("grb", "InitialTimeCoordinateType", "numeric")  ; or "string"
```

**Supported Grid Types**:
- Latitude/Longitude (Cylindrical Equidistant)
- Mercator
- Gaussian Latitude/Longitude
- Rotated Latitude/Longitude
- Polar Stereographic
- Lambert Conformal
- Arakawa E-Grid variants (GRIB1)

---

### CCM (Community Climate Model)

**Extensions**: `.ccm`

**Features**:
- CCM1, CCM2, CCM3 history tape format
- CRAY COS blocked or IEEE format
- Variable names stored in file

```ncl
f = addfile("data.ccm", "r")
```

---

### OGR (Open Geospatial Consortium Simple Features)

**Extensions**: `.shp` (Shapefile), `.mif` (MapInfo), `.gmt` (GMT), `.rt1` (TIGER)

**Features**:
- Read-only support (version 5.1.1+)
- Shapefile, MapInfo, GMT, TIGER formats
- Geometry and attribute data

```ncl
f = addfile("data.shp", "r")
```

---

## File Variable Access

### Basic Syntax

```ncl
; Open file
f = addfile("data.nc", "r")

; Read entire variable
data = f->variable_name

; Read subset with subscripts
subset = f->temperature(0:10, {20:60}, :)

; Read coordinate variable
lat = f->lat
time = f->time

; Read attribute
units = f->temperature@units

; Get dimension name
dim0 = f->temperature!0
```

### File String References

```ncl
; Use string variable for dynamic access
varname = "temperature"
data = f->$varname$

; For attributes
attname = "units"
val = f->$varname$@$attname$

; For file variables with non-standard names
data = f->$"variable with spaces"$
```

### Multi-File Handling

```ncl
; Open multiple files
f = addfiles((/"file1.nc", "file2.nc", "file3.nc"/), "r")

; Access from list
data = f[:]->temperature  ; read from all files

; Process files individually
do i = 0, dimsizes(f)-1
    temp = f[i]->temperature
end do
```

---

## File Information Functions

### Variable Information

```ncl
; List all variable names
vars = getfilevarnames(f)

; Get dimension names of a variable
dims = getfilevardims(f, "temperature")

; Get dimension sizes
sizes = getfilevardimsizes(f, "temperature")

; Get attributes
atts = getfilevaratts(f, "temperature")

; Get variable type
type = getfilevartypeof(f, "temperature")

; Get chunking info (NetCDF4)
chunk = getfilevarchunkinfo(f, "temperature")
```

### Dimension Information

```ncl
; List dimension names
dims = getfiledimnames(f)

; Get dimension size
size = getfiledimsize(f, "time")

; Check if dimension is unlimited
is_unlim = getfileunlimdims(f)
```

### File-Level Information

```ncl
; List global attributes
atts = getfileattnames(f)

; Get attribute value
title = f@title

; List groups (HDF5)
groups = getfilegrpnames(f)

; Get number of variables
nvars = getfilevarnames(f)
print(nvars)
```

---

## Writing Data to Files

### Create New File

```ncl
; Open file for creation
fout = addfile("output.nc", "c")

; Set file options before defining structure
setfileoption("nc", "Format", "NetCDF4Classic")
setfileoption("nc", "CompressionLevel", 5)

; Define unlimited dimension
filedimdef(fout, "time", -1)

; Define fixed dimensions
filedimdef(fout, "lat", 180)
filedimdef(fout, "lon", 360)

; Pre-define variable (optional but recommended)
filevardef(fout, "temperature", "time", "lat", "lon")

; Define variable attributes before writing
filevarattdef(fout, "temperature", "units", "K")
filevarattdef(fout, "temperature", "long_name", "Temperature")

; Write data
fout->temperature = temp_data

; Write global attributes
fout@title = "My Dataset"
fout@institution = "My Organization"
fout@source = "Model output"
```

### Append to Existing File

```ncl
; Open for writing
fout = addfile("output.nc", "w")

; Write new data to existing variable
fout->temperature(10:20) = new_data

; Add new variable
fout->new_var = my_data

; Add attributes
fout->new_var@units = "m/s"
```

### Scalar Variables

```ncl
; NetCDF requires dimension for scalars
; Use predefined "ncl_scalar" dimension

scalar_var = 5.0
scalar_var!0 = "ncl_scalar"
fout->scalar = scalar_var
```

---

## Binary File Handling

### ASCII Files

```ncl
; Read ASCII file
data = asciiread("data.txt", (/10, 20/), "float")

; Write ASCII file
asciiwrite("output.txt", data)

; Read with specific format
data = asciiread("data.txt", -1, "string")  ; read all lines as strings
```

### C Binary Files

```ncl
; Read C binary (unformatted)
data = cbinread("data.bin", (/10, 20/), "float")

; Write C binary
cbinwrite("output.bin", data)
```

### Fortran Binary Files

```ncl
; Read Fortran sequential access
data = fbinrecread("data.bin", 0, (/10/), "float")  ; record 0

; Write Fortran sequential access
fbinrecwrite("output.bin", 0, data)

; Read Cray COS blocked binary
nrec = craybinnumrec("data.bin")
data = craybinrecread("data.bin", 0, (/10/), "float")
```

---

## Performance Tips

### Efficient Reading

```ncl
; Read only what you need
subset = f->temperature(0:10, :)

; Avoid repeated addfile calls
f = addfile("data.nc", "r")  ; do this once at start

; Use ListVariables to find what's in file first
print(f)  ; or
vars = getfilevarnames(f)
```

### Efficient Writing

```ncl
; Pre-define file structure
setfileoption("nc", "DefineMode", True)
filedimdef(fout, "time", -1)
filevardef(fout, "var", "time", "lat", "lon")
setfileoption("nc", "DefineMode", False)

; Write in large chunks, not element-by-element
fout->temperature = all_data  ; instead of loop

; Use SuppressClose for multiple writes
setfileoption("nc", "SuppressClose", True)
; ... multiple writes ...
setfileoption("nc", "SuppressClose", False)

; Use compression for large files
setfileoption("nc", "CompressionLevel", 5)
```

---

## Common File I/O Patterns

### Read-Process-Write Pipeline

```ncl
begin
    ; Open input file
    fin = addfile("input.nc", "r")
    
    ; Read data
    temp = fin->temperature
    time = fin->time
    lat = fin->lat
    lon = fin->lon
    
    ; Process data
    temp_avg = dim_avg_n(temp, 0)  ; time average
    
    ; Create output file
    fout = addfile("output.nc", "c")
    
    ; Define structure
    filedimdef(fout, "lat", dimsizes(lat))
    filedimdef(fout, "lon", dimsizes(lon))
    filevardef(fout, "temp_avg", "lat", "lon")
    
    ; Write data
    fout->temp_avg = temp_avg
    fout->temp_avg@units = temp@units
    fout->temp_avg@long_name = "Time-averaged Temperature"
    
    ; Write coordinate variables
    fout->lat = lat
    fout->lon = lon
end
```

### Multi-File Concatenation

```ncl
begin
    ; Get file list
    files = systemfunc("ls data_*.nc")
    nf = dimsizes(files)
    
    ; Read first file to get structure
    f0 = addfile(files(0), "r")
    temp0 = f0->temperature
    dims = dimsizes(temp0)
    
    ; Create output file
    fout = addfile("combined.nc", "c")
    filedimdef(fout, "time", nf)  ; or -1 for unlimited
    filedimdef(fout, "lat", dims(1))
    filedimdef(fout, "lon", dims(2))
    
    ; Loop over files
    do i = 0, nf-1
        f = addfile(files(i), "r")
        fout->temperature(i) = f->temperature
    end do
end
```

### Handling Large Files

```ncl
begin
    ; Set options for large file support
    setfileoption("nc", "Format", "NetCDF4")
    setfileoption("nc", "CompressionLevel", 6)
    
    ; Open file
    f = addfile("large_data.nc", "r")
    
    ; Get dimensions without reading data
    ndims = getfilevardimsizes(f, "temperature")
    ntime = ndims(0)
    
    ; Process in chunks
    chunk_size = 100
    do t = 0, ntime-1, chunk_size
        t_end = min((/t + chunk_size - 1, ntime - 1/))
        temp_chunk = f->temperature(t:t_end)
        ; ... process chunk ...
    end do
end
```