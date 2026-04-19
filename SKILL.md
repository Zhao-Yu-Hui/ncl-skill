---
name: use-ncl
description: Comprehensive NCL (NCAR Command Language) programming skill for scientific data analysis and visualization. Use this skill whenever the user mentions NCL, NCAR Command Language, climate data processing, atmospheric/oceanic data analysis, NetCDF file handling, GRIB data processing, scientific visualization, or any task involving geoscience data manipulation. Triggers: "ncl", "NCAR", "NetCDF", "GRIB", "climate data", "atmospheric science", "oceanographic data", "scientific plotting", "contour plots", "map projections", "HDF", "met_data", "气象数据", "气候数据", "NCL脚本".
---

# NCL (NCAR Command Language) Programming Skill

NCL is a powerful interpreted language designed specifically for scientific data analysis and visualization, particularly for atmospheric, oceanic, and climate sciences. Developed by NCAR (National Center for Atmospheric Research), NCL provides robust support for reading/writing various scientific data formats and producing high-quality scientific graphics.

> **Note**: As of 2019, NCAR has announced the "Pivot to Python" - NCL is now considered a legacy language with Python (using PyNGL/GeoCAT) recommended for new projects. However, NCL remains widely used in existing scientific workflows and legacy codebases.

## Quick Reference

### Running NCL

```bash
ncl script.ncl           # Run script file
ncl -n script.ncl        # Run without line number echoing
ncl                      # Interactive mode
ncl < script.ncl         # Pipe script to NCL
```

### NCL Keywords (Reserved - Cannot Be Used as Variable Names)

```
begin, break, byte, character, continue, create, defaultapp, do, double,
else, elseif, end, external, False, file, float, function, getvalues,
graphic, group, if, integer, int64, list, load, local, logical, long,
new, noparent, numeric, procedure, quit, record, return, setvalues,
short, string, then, True, ubyte, uint, uint64, ulong, ushort, while,
_Missing, Missing, snumeric, enumeric
```

---

## Data Types

### Numeric Types

| Type | Size | Range | Literal Suffix | Default _FillValue |
|------|------|-------|----------------|-------------------|
| double | 64-bit | ±2.225e-308 to ±8.988e+307 | d or D | 9.969209968386869e+36 |
| float | 32-bit | ±1.175e-38 to ±1.701e+38 | none | 9.96921e+36 |
| int64 | 64-bit | -9223372036854775808 to 9223372036854775807 | q | -9223372036854775806 |
| uint64 | 64-bit unsigned | 0 to 18446744073709551615 | Q | 18446744073709551614 |
| integer | 32-bit | -2147483648 to 2147483647 | i (optional) | -2147483647 |
| uint | 32-bit unsigned | 0 to 4294967295 | I | 4294967295 |
| long | 32/64-bit | varies by system | l | -2147483647 |
| ulong | 32/64-bit unsigned | varies by system | L | 4294967295 |
| short | 16-bit | -32768 to 32767 | h | -32767 |
| ushort | 16-bit unsigned | 0 to 65535 | H | 65535 |
| byte | 8-bit signed | -128 to 127 | b | -127 |
| ubyte | 8-bit unsigned | 0 to 255 | B | 255 |

### Non-Numeric Types

| Type | Description | Default _FillValue |
|------|-------------|-------------------|
| logical | True, False, or _Missing | _Missing |
| string | Sequence of characters ("text") | "missing" |
| character | 8-bit unsigned character | 0x00 |
| graphic | Reference to HLU object | -1 |
| file | Reference to open data file | -1 |
| group | Reference to HDF5 group | -1 |
| list | Container for any type objects | -1 |

### Type Keywords for Function Parameters

- `numeric` - Original numeric types (float, double, byte, short, integer, long)
- `snumeric` - All numeric types (super-numeric)
- `enumeric` - New numeric types only (ubyte, ushort, uint, ulong, int64, uint64)

### Creating Data

```ncl
; Constant values
x = 3.14159           ; float (default for decimal)
x = 3.14159d          ; double
x = 100               ; integer (default for non-decimal)
x = 100h              ; short
x = 100l              ; long
x = 100q              ; int64
x = 100I              ; unsigned integer
x = 100B              ; unsigned byte

; Array constants
arr = (/ 1, 2, 3, 4, 5 /)                    ; 1D array
arr2d = (/ (/ 1, 2 /), (/ 3, 4 /) /)         ; 2D array
str_arr = (/ "one", "two", "three" /)        ; string array

; Creating arrays with new
a = new((/5, 6, 7/), float)                  ; 5x6x7 float array with default fill value
a = new((/5, 6, 7/), float, -1e12)            ; with custom fill value
a = new((/5, 6, 7/), float, "No_FillValue")   ; uninitialized (no fill value)
a = new(10, integer)                          ; 1D integer array

; Type conversion functions
x_float = tofloat(x)
x_double = todouble(x)
x_int = tointeger(x)
x_string = tostring(x)
```

---

## Variables

### Variable Properties

NCL variables can have three types of ancillary information:

1. **Attributes** - Use `@` operator
2. **Dimensions** - Use `!` operator (named dimensions)
3. **Coordinate Variables** - Use `&` operator

```ncl
; Assign attributes
temp@units = "Degrees C"
temp@long_name = "Temperature"
temp@_FillValue = -999.0

; Assign dimension names
temp!0 = "time"
temp!1 = "lat"
temp!2 = "lon"

; Assign coordinate variables
temp&time = time_values
temp&lat = lat_values
temp&lon = lon_values

; String references (for dynamic access)
dimnames = getfilevardims(f, "temp")
temp&$dimnames(0)$ = time_values
```

### Missing Values (_FillValue)

```ncl
; Set missing value
a@_FillValue = -999

; Check for missing values
if (ismissing(a(i))) then
    ; handle missing value
end if

; Missing values in expressions are propagated
; Use ismissing() to check before operations

; Get default fill value for a type
default_fill = default_fillvalue("float")
```

### Subscripting

**Standard Subscripting** (0-based indexing, inclusive ranges):

```ncl
a(0)              ; single element
a(0:4)            ; elements 0 through 4
a(0:4:2)          ; elements 0, 2, 4 (stride of 2)
a(:)              ; entire array
a(:-1)            ; entire array reversed
a(4:0)            ; elements 4 to 0 (reversed)
a(::-1)           ; reverse entire array

; Vector subscripting
indices = (/0, 2, 4/)
a(indices)        ; select elements at indices
```

**Coordinate Subscripting** (using coordinate variable values):

```ncl
; Use braces {} for coordinate subscripting
temp({20:60}, {-95:-120})     ; lat 20-60, lon -95 to -120
temp({20}, {-95})             ; specific coordinate values
temp({:20:2}, {:-95:2})       ; with stride

; Coordinate subscripting requires monotonic coordinate variables
```

**Named Subscripting** (reorder dimensions):

```ncl
; Requires named dimensions
temp(time | 0, lon | :, lat | :)   ; reorder dimensions
temp(time | :, {lon | 20:60}, {lat | -95:-120})  ; combined with coordinate
```

---

## Statements

### Comments

```ncl
; Single-line comment (semicolon)
x = 5  ; inline comment

/;
   Multi-line comment block
   (version 6.4.0+)
;/
```

### Block Structure

```ncl
begin
    ; statement list
end

; Scripts should be wrapped in begin/end blocks
; when loaded or piped to NCL
```

### If Statements

```ncl
; if-then
if (scalar_logical_expression) then
    ; statements
end if

; if-then-else
if (x .gt. 10) then
    ; statements
else
    ; statements
end if

; elseif (version 6.5.0+)
if (x .lt. 0) then
    y = -x
elseif (x .gt. 10) then
    y = x * 2
else
    y = x
end if

; IMPORTANT: Use ismissing() to check for missing values
if (ismissing(x)) then
    ; handle missing
end if

; NEVER: if (x .eq. x@_FillValue) then  ; WRONG!

; Lazy evaluation for safe checks
if (.not. ismissing(x) .and. x .gt. 0) then
    y = log10(x)
end if
```

### Loop Statements

```ncl
; do loop (increment by 1)
do i = 0, 9
    a(i) = i * 2
end do

; do loop with stride
do i = 0, 9, 2
    a(i) = i * 2
end do

; do loop backwards
do i = 10, 0, -1
    a(i) = i
end do

; while loop
do while (condition)
    ; statements
end do

; break and continue
do i = 0, 100
    if (a(i) .lt. 0) then
        continue       ; skip to next iteration
    end if
    if (a(i) .gt. 1000) then
        break          ; exit loop
    end if
end do
```

### Functions and Procedures

```ncl
; Function definition
function myfunc(x[*]:numeric, y[*]:numeric)
local result, i
begin
    result = new(dimsizes(x), float)
    do i = 0, dimsizes(x)-1
        result(i) = x(i) + y(i)
    end do
    return(result)
end

; Procedure definition
procedure myproc(x[*]:numeric)
begin
    x = x * 2.0   ; modifies input (pass by reference)
end

; Calling
z = myfunc(a, b)
myproc(a)   ; a will be modified!

; Type constraints for parameters:
; x[*]       - one dimension of any size
; x[10]      - one dimension of size 10
; x[*][*]    - two dimensions, any sizes
; x:float    - must be float or coercible to float
; x:numeric  - any numeric type
; x:snumeric - all numeric types including new ones
```

---

## Operators and Expressions

### Algebraic Operators (precedence from high to low)

| Operator | Description | Example |
|----------|-------------|---------|
| `-` | Negative (negation) | `-a` |
| `^` | Exponent | `a^2` |
| `*` | Multiply | `a * b` |
| `/` | Divide | `a / b` |
| `%` | Modulus (integer only) | `a % b` |
| `#` | Matrix multiply | `a # b` |
| `+` | Add / String concatenate | `a + b` or `"a" + "b"` |
| `-` | Subtract | `a - b` |
| `<` | Less than selection | `a < b` |
| `>` | Greater than selection | `a > b` |

### Logical Operators (precedence from high to low)

| Operator | Description | Example |
|----------|-------------|---------|
| `.le.` | Less than or equal | `a .le. b` |
| `.lt.` | Less than | `a .lt. b` |
| `.ge.` | Greater than or equal | `a .ge. b` |
| `.gt.` | Greater than | `a .gt. b` |
| `.ne.` | Not equal | `a .ne. b` |
| `.eq.` | Equal | `a .eq. b` |
| `.and.` | Logical AND | `a .and. b` |
| `.xor.` | Exclusive OR | `a .xor. b` |
| `.or.` | Logical OR | `a .or. b` |
| `.not.` | Logical NOT | `.not. a` |

### Array Operations

```ncl
; Array operations are element-wise
a = (/ 1, 2, 3, 4, 5 /)
b = a * 2           ; result: (/ 2, 4, 6, 8, 10 /)
c = a + b           ; result: (/ 3, 6, 9, 12, 15 /)

; Multi-dimensional arrays
arr2d = (/ (/1, 2/), (/3, 4/) /)
arr2d * 2           ; multiplies all elements by 2

; Scalar with array
a = (/ 1, 2, 3, 4, 5 /)
b = 10 + a          ; adds 10 to each element

; Selection operators
a = (/ 1, 5, 3, 8, 2 /)
b = a < 5           ; values from a where a < 5, otherwise 5
                     ; result: (/ 1, 5, 3, 5, 2 /)
```

---

## File I/O

### Opening Files

```ncl
; Open single file
f = addfile("data.nc", "r")    ; read
f = addfile("output.nc", "w")  ; write
f = addfile("data.nc", "c")    ; create new

; Open multiple files
files = addfiles((/"f1.nc", "f2.nc", "f3.nc"/), "r")

; Supported formats (based on file extension):
; .nc, .cdf, .netcdf  - NetCDF
; .hdf, .hd           - HDF4
; .h5, .hdf5          - HDF5
; .gr, .grb, .grib    - GRIB1
; .gr2, .grb2, .grib2 - GRIB2
; .he2, .he4, .hdfeos - HDF-EOS
; .he5                - HDF-EOS5
; .ccm                - CCM
; .shp, .mif          - OGR (Shapefile, MapInfo)
```

### Reading Data from Files

```ncl
; Read entire variable
temp = f->temperature

; Read subset
temp_subset = f->temperature(0:10, {20:60}, :)

; Get file information
print(f)                    ; print file contents
vars = getfilevarnames(f)   ; list variable names
atts = getfilevaratts(f, "temp")  ; get variable attributes
dims = getfilevardims(f, "temp")  ; get dimension names
```

### Writing Data to Files

```ncl
; Open for writing
f = addfile("output.nc", "c")

; Define dimensions (for unlimited dimension)
filedimdef(f, "time", -1)   ; unlimited dimension

; Pre-define variable
filevardef(f, "temperature", "time", "lat", "lon")

; Write data
f->temperature = temp_data

; Write attributes
f->temperature@units = "K"
f->temperature@long_name = "Temperature"

; Global file attributes
f@title = "My Dataset"
f@institution = "NCAR"
```

### File Options

```ncl
; Set file options
setfileoption("nc", "Format", "NetCDF4Classic")  ; enable compression
setfileoption("nc", "CompressionLevel", 5)       ; compression level 0-9
setfileoption("nc", "DefineMode", True)          ; improve write performance
setfileoption("grb", "SingleElementDimensions", "initial_time")  ; GRIB options
```

---

## Graphics (HLU)

### Basic Plot Creation

```ncl
; Create workstation (output device)
wks = gsn_open_wks("x11", "plot_name")   ; X11 window
wks = gsn_open_wks("pdf", "plot_name")   ; PDF file
wks = gsn_open_wks("ps", "plot_name")    ; PostScript
wks = gsn_open_wks("ncgm", "plot_name")  ; NCGM metafile

; Simple contour plot
plot = gsn_contour(wks, temp, res)

; Simple xy plot
plot = gsn_xy(wks, x_data, y_data, res)

; Simple map plot
plot = gsn_map(wks, "CylindricalEquidistant", res)

; Draw and frame
draw(plot)
frame(wks)
```

### GSN High-Level Interfaces (Recommended)

```ncl
; Contour plot with map
plot = gsn_csm_contour_map(wks, temp, res)

; Vector plot with map
plot = gsn_csm_vector_map(wks, u, v, res)

; XY plot with titles
plot = gsn_csm_xy(wks, x, y, res)

; Common resources
res = True                    ; create resource list
res@cnFillOn = True           ; filled contours
res@cnLinesOn = False         ; turn off contour lines
res@mpFillOn = True           ; fill map
res@mpProjection = "Mercator" ; map projection
res@tiMainString = "Title"    ; main title
res@gsnAddCyclic = False      ; for regional data
```

### HLU Object Creation (Advanced)

```ncl
; Create workstation
xwks = create "xwks" xWorkstationClass defaultapp
    "wkColorMap" : "temp1"
end create

; Create scalar field (data description)
sf = create "sf" scalarFieldClass defaultapp
    "sfDataArray" : data
    "sfXArray" : lon
    "sfYArray" : lat
    "sfMissingValueV" : data@_FillValue
end create

; Create contour plot
cn = create "cn" contourPlotClass xwks
    "cnScalarFieldData" : sf
    "cnFillOn" : True
    "cnLevelSelectionMode" : "ManualLevels"
    "cnMinLevelValF" : -10
    "cnMaxLevelValF" : 50
    "cnLevelSpacingF" : 5
end create

draw(cn)
frame(xwks)
```

### Common Graphics Resources

| Resource | Description | Example |
|----------|-------------|---------|
| cnFillOn | Enable filled contours | True |
| cnLinesOn | Enable contour lines | True |
| cnLineLabelsOn | Enable line labels | True |
| cnFillMode | Fill mode ("RasterFill" for speed) | "RasterFill" |
| cnLevelSelectionMode | Level selection mode | "AutomaticLevels" |
| cnFillColors | Fill colors array | (/2,3,4,5/) |
| mpProjection | Map projection type | "CylindricalEquidistant" |
| mpCenterLonF | Center longitude for projection | 180.0 |
| mpLimitMode | Map limit mode | "LatLon" |
| mpMinLatF | Minimum latitude | -90 |
| mpMaxLatF | Maximum latitude | 90 |
| mpMinLonF | Minimum longitude | 0 |
| mpMaxLonF | Maximum longitude | 360 |
| mpFillOn | Fill map areas | True |
| mpOutlineBoundarySets | Map boundaries | "Geophysical" |
| tiMainString | Main title | "My Plot" |
| tiXAxisString | X-axis title | "Longitude" |
| tiYAxisString | Y-axis title | "Latitude" |
| vpXF | Viewport X position | 0.1 |
| vpYF | Viewport Y position | 0.9 |
| vpWidthF | Viewport width | 0.8 |
| vpHeightF | Viewport height | 0.8 |

### Map Projections

```ncl
res@mpProjection = "CylindricalEquidistant"   ; default
res@mpProjection = "Mercator"
res@mpProjection = "LambertConformal"
res@mpProjection = "PolarStereographic"
res@mpProjection = "Satellite"
res@mpProjection = "Orthographic"
res@mpProjection = "Robinson"
```

### Color Tables

```ncl
; Set color map
gsn_define_colormap(wks, "temp1")     ; common colormap
gsn_define_colormap(wks, "rainbow")
gsn_define_colormap(wks, "BlueRed")
gsn_define_colormap(wks, "ViBlGrOrYe")

; Custom color map
colors = (/(/0.0,0.0,1.0/), (/1.0,1.0,1.0/), (/1.0,0.0,0.0/)/)  ; RGB values
gsn_define_colormap(wks, colors)
```

---

## Common Built-in Functions

### Array/Metadata Functions

| Function | Description |
|----------|-------------|
| `dimsizes(x)` | Get dimension sizes of array |
| `sizeof(x)` | Get total size in bytes |
| `typeof(x)` | Get type name as string |
| `ismissing(x)` | Check for missing values |
| `num(x)` | Count non-missing values |
| `ind(x)` | Get indices where condition is True |
| `ind_resolve(ind, dims)` | Resolve 1D indices to multi-D |

### Statistical Functions

| Function | Description |
|----------|-------------|
| `avg(x)` | Average (all elements) |
| `dim_avg(x)` | Average along rightmost dimension |
| `dim_avg_n(x, dim)` | Average along specified dimension |
| `dim_sum(x)` | Sum along rightmost dimension |
| `dim_sum_n(x, dim)` | Sum along specified dimension |
| `dim_max(x)` | Maximum along rightmost dimension |
| `dim_min(x)` | Minimum along rightmost dimension |
| `dim_stddev(x)` | Standard deviation |
| `dim_variance(x)` | Variance |
| `max(x)` | Maximum value |
| `min(x)` | Minimum value |
| `median(x)` | Median value |

### Mathematical Functions

| Function | Description |
|----------|-------------|
| `abs(x)` | Absolute value |
| `sqrt(x)` | Square root |
| `sin(x), cos(x), tan(x)` | Trigonometric (radians) |
| `asin(x), acos(x), atan(x)` | Inverse trigonometric |
| `atan2(y, x)` | Four-quadrant arctangent |
| `exp(x)` | Exponential |
| `log(x)` | Natural logarithm |
| `log10(x)` | Base-10 logarithm |
| `ceil(x)` | Round up to integer |
| `floor(x)` | Round down to integer |
| `round(x)` | Round to nearest integer |

### Array Generation Functions

| Function | Description |
|----------|-------------|
| `ispan(start, end, stride)` | Integer sequence |
| `fspan(start, end, n)` | Float sequence (n points) |
| `new(shape, type)` | Create new array |
| `copy_VarCoords(src, dest)` | Copy coordinates/attributes |
| `conform_dims(dims, x, dims2)` | Conform array to shape |

### String Functions

| Function | Description |
|----------|-------------|
| `strlen(s)` | String length |
| `str_join(s_arr, delimiter)` | Join string array |
| `str_split(s, delimiter)` | Split string to array |
| `str_sub_str(s, old, new)` | Replace substring |
| `str_upper(s), str_lower(s)` | Case conversion |
| `sprintf(fmt, args)` | Format string |
| `sprinti(fmt, int)` | Format integer |

### Date/Time Functions

| Function | Description |
|----------|-------------|
| `cd_calendar(time, option)` | Convert CF time to calendar |
| `cd_inv_calendar(year, mon, day, hour, min, sec, units)` | Convert calendar to CF time |
| `day_of_week(mon, day, year)` | Get day of week |
| `day_of_year(mon, day, year)` | Get day of year |
| `days_in_month(mon, year)` | Days in month |
| `ut_calendar(time, option)` | Convert units time to calendar |

### Interpolation/Regridding Functions

| Function | Description |
|----------|-------------|
| `linint1(x, y, xo)` | 1D linear interpolation |
| `linint2(x, y, z, xo, yo)` | 2D linear interpolation |
| `linint2_points(x, y, z, xo, yo)` | Interpolate to points |
| `area_conserve_remap(x, y)` | Conservative remapping |
| `ESHG(x, y)` | Earth spherical harmonic |

---

## Common Patterns and Examples

### Reading and Plotting NetCDF Data

```ncl
begin
    ; Open NetCDF file
    f = addfile("data.nc", "r")
    
    ; Read variables
    temp = f->temperature
    lon = f->lon
    lat = f->lat
    
    ; Set up graphics
    wks = gsn_open_wks("pdf", "temp_plot")
    res = True
    res@cnFillOn = True
    res@cnLinesOn = False
    res@tiMainString = "Temperature"
    res@mpProjection = "CylindricalEquidistant"
    
    ; Create plot
    plot = gsn_csm_contour_map(wks, temp(0,:,:), res)
    
    ; Close workstation
    frame(wks)
end
```

### Processing Multiple Files

```ncl
begin
    ; Get list of files
    files = systemfunc("ls data_*.nc")
    nf = dimsizes(files)
    
    ; Process each file
    do i = 0, nf-1
        f = addfile(files(i), "r")
        data = f->temperature
        
        ; Calculate average
        avg_data = dim_avg_n(data, 0)
        
        ; Write to output
        if (i .eq. 0) then
            fout = addfile("output.nc", "c")
            filedimdef(fout, "time", -1)
        end if
        fout->temperature(i) = avg_data
    end do
end
```

### Handling Missing Values

```ncl
begin
    ; Read data with missing values
    f = addfile("data.nc", "r")
    x = f->variable
    
    ; Set fill value if not defined
    if (.not. isatt(x, "_FillValue")) then
        x@_FillValue = default_fillvalue(typeof(x))
    end if
    
    ; Calculate mean ignoring missing values
    x_mean = avg(x)  ; automatically ignores missing values
    
    ; Count valid values
    n_valid = num(.not. ismissing(x))
    
    ; Replace missing values
    x_no_missing = where(ismissing(x), 0, x)
end
```

### Time Series Analysis

```ncl
begin
    f = addfile("timeseries.nc", "r")
    time = f->time
    data = f->data
    
    ; Convert time to calendar dates
    date_info = cd_calendar(time, 0)
    years = date_info(:,0)
    months = date_info(:,1)
    days = date_info(:,2)
    
    ; Calculate monthly means
    unique_months = unique(months)
    n_months = dimsizes(unique_months)
    
    monthly_means = new(n_months, typeof(data))
    do m = 0, n_months-1
        indices = ind(months .eq. unique_months(m))
        monthly_means(m) = avg(data(indices))
    end do
end
```

---

## Debugging Tips

### Common Errors

```ncl
; Type mismatch - check types before operations
if (typeof(a) .ne. typeof(b)) then
    b = tofloat(b)  ; convert types
end if

; Array dimension mismatch
dims_a = dimsizes(a)
dims_b = dimsizes(b)
if (dims_a(0) .ne. dims_b(0)) then
    print("Dimension mismatch")
end if

; Check for missing values before if statements
; WRONG: if (x .eq. x@_FillValue) then  ; causes error!
; RIGHT: if (ismissing(x)) then

; Check array bounds
do i = 0, dimsizes(arr)-1  ; correct bounds (0 to n-1)
    arr(i) = i
end do
```

### Useful Debugging Functions

```ncl
print(x)           ; Print variable info and values
printVarSummary(x) ; Print variable summary only
printFileVarSummary(f, "varname")  ; Print file variable info
dimsizes(x)        ; Check array dimensions
typeof(x)          ; Check variable type
ismissing(x)       ; Check for missing values
isatt(x, "units")  ; Check if attribute exists
iscoord(x, "time") ; Check if coordinate exists
```

---

## Additional Resources

For detailed reference information, see the bundled reference files:
- `references/builtin-functions.md` - Complete built-in function reference by category
- `references/file-io.md` - Detailed file format support information
- `references/graphics.md` - Graphics resources and HLU documentation

Official NCL documentation: https://www.ncl.ucar.edu/Document/Manuals/Ref_Manual/

NCL Pivot to Python guide: https://www.ncl.ucar.edu/Document/Pivot_to_Python/

NCL Examples Gallery: https://www.ncl.ucar.edu/Applications/