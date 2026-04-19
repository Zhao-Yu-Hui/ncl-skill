# NCL Built-in Functions Reference (By Category)

This document provides a comprehensive reference of NCL built-in functions organized by category.

## Table of Contents

1. [Array Operations](#array-operations)
2. [Statistical Functions](#statistical-functions)
3. [Mathematical Functions](#mathematical-functions)
4. [String Functions](#string-functions)
5. [Date/Time Functions](#datetime-functions)
6. [File I/O Functions](#file-io-functions)
7. [Interpolation Functions](#interpolation-functions)
8. [Regridding Functions](#regridding-functions)
9. [Climate/Weather Specific Functions](#climateweather-functions)
10. [Graphics Functions](#graphics-functions)
11. [Type Conversion Functions](#type-conversion-functions)
12. [Metadata/Attribute Functions](#metadata-functions)

---

## Array Operations

| Function | Description | Usage |
|----------|-------------|-------|
| `dimsizes(x)` | Returns array of dimension sizes | `dims = dimsizes(data)` |
| `sizeof(x)` | Returns total size in bytes | `size = sizeof(data)` |
| `typeof(x)` | Returns type name as string | `type = typeof(data)` |
| `ismissing(x)` | Returns logical array of missing value locations | `miss = ismissing(data)` |
| `num(x)` | Counts non-missing values | `n = num(.not. ismissing(data))` |
| `ind(x)` | Returns 1D indices where logical expression is True | `idx = ind(x .gt. 10)` |
| `ind_resolve(ind, dims)` | Resolves 1D indices to multi-dimensional indices | `resolved = ind_resolve(idx, dimsizes(data))` |
| `max(x)` | Returns maximum value | `mx = max(data)` |
| `min(x)` | Returns minimum value | `mn = min(data)` |
| `maxind(x)` | Returns index of maximum value | `idx = maxind(data)` |
| `minind(x)` | Returns index of minimum value | `idx = minind(data)` |
| `new(shape, type)` | Creates new array with specified shape and type | `arr = new((/10,20/), float)` |
| `copy_VarCoords(src, dest)` | Copies coordinates from source to destination | `copy_VarCoords(src, dest)` |
| `copy_VarAtts(src, dest)` | Copies attributes from source to destination | `copy_VarAtts(src, dest)` |
| `conform_dims(dims, x, dims2)` | Expands array to conform to specified dimensions | `expanded = conform_dims((/10,20/), scalar, 0)` |
| `conform(x, y, dims)` | Expands y to conform to x's shape | `expanded = conform(data, scalar, 0)` |

---

## Statistical Functions

### Basic Statistics

| Function | Description | Usage |
|----------|-------------|-------|
| `avg(x)` | Average of all elements | `mean = avg(data)` |
| `dim_avg(x)` | Average along rightmost dimension | `mean = dim_avg(data)` |
| `dim_avg_n(x, dim)` | Average along specified dimension(s) | `mean = dim_avg_n(data, 0)` |
| `dim_avg_wgt(x, wgt)` | Weighted average along rightmost dimension | `mean = dim_avg_wgt(data, weights)` |
| `dim_avg_wgt_n(x, wgt, dim)` | Weighted average along specified dimension | `mean = dim_avg_wgt_n(data, weights, 0)` |
| `dim_sum(x)` | Sum along rightmost dimension | `sum = dim_sum(data)` |
| `dim_sum_n(x, dim)` | Sum along specified dimension(s) | `sum = dim_sum_n(data, 0)` |
| `dim_sum_wgt(x, wgt)` | Weighted sum along rightmost dimension | `sum = dim_sum_wgt(data, weights)` |
| `dim_sum_wgt_n(x, wgt, dim)` | Weighted sum along specified dimension | `sum = dim_sum_wgt_n(data, weights, 0)` |
| `dim_max(x)` | Maximum along rightmost dimension | `mx = dim_max(data)` |
| `dim_max_n(x, dim)` | Maximum along specified dimension(s) | `mx = dim_max_n(data, 0)` |
| `dim_min(x)` | Minimum along rightmost dimension | `mn = dim_min(data)` |
| `dim_min_n(x, dim)` | Minimum along specified dimension(s) | `mn = dim_min_n(data, 0)` |
| `dim_product(x)` | Product along rightmost dimension | `prod = dim_product(data)` |
| `dim_product_n(x, dim)` | Product along specified dimension(s) | `prod = dim_product_n(data, 0)` |
| `dim_num(x)` | Count True values along rightmost dimension | `count = dim_num(mask)` |
| `dim_num_n(x, dim)` | Count True values along specified dimension | `count = dim_num_n(mask, 0)` |

### Advanced Statistics

| Function | Description | Usage |
|----------|-------------|-------|
| `dim_stddev(x)` | Standard deviation along rightmost dimension | `sd = dim_stddev(data)` |
| `dim_stddev_n(x, dim)` | Standard deviation along specified dimension | `sd = dim_stddev_n(data, 0)` |
| `dim_variance(x)` | Variance along rightmost dimension | `var = dim_variance(data)` |
| `dim_variance_n(x, dim)` | Variance along specified dimension | `var = dim_variance_n(data, 0)` |
| `dim_median(x)` | Median along rightmost dimension | `med = dim_median(data)` |
| `dim_median_n(x, dim)` | Median along specified dimension | `med = dim_median_n(data, 0)` |
| `dim_rmsd(x, y)` | Root mean square difference | `rmsd = dim_rmsd(x, y)` |
| `dim_rmsd_n(x, y, dim)` | RMSD along specified dimension | `rmsd = dim_rmsd_n(x, y, 0)` |
| `dim_stat4(x)` | First four moments (mean, var, skew, kurtosis) | `stats = dim_stat4(data)` |
| `dim_stat4_n(x, dim)` | Four moments along specified dimension | `stats = dim_stat4_n(data, 0)` |
| `median(x)` | Median of array | `med = median(data)` |
| `covcorm(x)` | Covariance or correlation matrix | `cov = covcorm(data)` |
| `covcorm_xy(x, y)` | Covariance/correlation between two arrays | `cor = covcorm_xy(x, y)` |

### Cumulative Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `cumsum(x)` | Cumulative sum | `cum = cumsum(data)` |
| `dim_cumsum(x)` | Cumulative sum along rightmost dimension | `cum = dim_cumsum(data)` |
| `dim_cumsum_n(x, dim)` | Cumulative sum along specified dimension | `cum = dim_cumsum_n(data, 0)` |

### Sorting

| Function | Description | Usage |
|----------|-------------|-------|
| `dim_pqsort(x, kflag)` | Partial quick sort | `sorted = dim_pqsort(data, 2)` |
| `dim_pqsort_n(x, kflag, dim)` | Partial quick sort along dimension | `sorted = dim_pqsort_n(data, 2, 0)` |

---

## Mathematical Functions

### Trigonometric

| Function | Description | Usage |
|----------|-------------|-------|
| `sin(x)` | Sine (input in radians) | `y = sin(x)` |
| `cos(x)` | Cosine (input in radians) | `y = cos(x)` |
| `tan(x)` | Tangent (input in radians) | `y = tan(x)` |
| `asin(x)` | Arc sine (output in radians) | `y = asin(x)` |
| `acos(x)` | Arc cosine (output in radians) | `y = acos(x)` |
| `atan(x)` | Arc tangent (output in radians) | `y = atan(x)` |
| `atan2(y, x)` | Four-quadrant arc tangent | `angle = atan2(y, x)` |
| `sinh(x)` | Hyperbolic sine | `y = sinh(x)` |
| `cosh(x)` | Hyperbolic cosine | `y = cosh(x)` |
| `tanh(x)` | Hyperbolic tangent | `y = tanh(x)` |

### Exponential/Logarithmic

| Function | Description | Usage |
|----------|-------------|-------|
| `exp(x)` | Exponential (e^x) | `y = exp(x)` |
| `log(x)` | Natural logarithm | `y = log(x)` |
| `log10(x)` | Base-10 logarithm | `y = log10(x)` |
| `sqrt(x)` | Square root | `y = sqrt(x)` |
| `pow(x, y)` | x raised to power y | `y = pow(x, 2)` |

### Rounding/Absolute

| Function | Description | Usage |
|----------|-------------|-------|
| `abs(x)` | Absolute value | `y = abs(x)` |
| `ceil(x)` | Round up to nearest integer | `y = ceil(x)` |
| `floor(x)` | Round down to nearest integer | `y = floor(x)` |
| `round(x)` | Round to nearest integer | `y = round(x)` |
| `sign(x)` | Sign of value (-1, 0, or 1) | `s = sign(x)` |

### Matrix Operations

| Function | Description | Usage |
|----------|-------------|-------|
| `# (matrix multiply)` | Matrix multiplication operator | `c = a # b` |
| `determinant(x)` | Determinant of square matrix | `det = determinant(mat)` |
| `dgeevx_lapack(x)` | Eigenvalues/vectors via LAPACK | `eig = dgeevx_lapack(mat)` |

### Special Mathematical

| Function | Description | Usage |
|----------|-------------|-------|
| `betainc(x, a, b)` | Incomplete beta function | `y = betainc(x, a, b)` |
| `gamma(x)` | Gamma function | `y = gamma(x)` |
| `bessel_i1(x)` | Modified Bessel function | `y = bessel_i1(x)` |
| `bessel_j0(x)` | Bessel function of first kind | `y = bessel_j0(x)` |

---

## String Functions

### Basic Operations

| Function | Description | Usage |
|----------|-------------|-------|
| `strlen(s)` | Length of string | `len = strlen(str)` |
| `str_join(arr, delim)` | Join string array with delimiter | `s = str_join(arr, ",")` |
| `str_split(s, delim)` | Split string into array | `arr = str_split(s, ",")` |
| `str_sub_str(s, old, new)` | Replace substring | `s = str_sub_str(s, "old", "new")` |
| `str_upper(s)` | Convert to uppercase | `s = str_upper(s)` |
| `str_lower(s)` | Convert to lowercase | `s = str_lower(s)` |
| `str_capitalize(s)` | Capitalize first letter | `s = str_capitalize(s)` |
| `str_trim(s)` | Remove leading/trailing whitespace | `s = str_trim(s)` |
| `str_left_strip(s)` | Remove leading whitespace | `s = str_left_strip(s)` |
| `str_right_strip(s)` | Remove trailing whitespace | `s = str_right_strip(s)` |

### String Formatting

| Function | Description | Usage |
|----------|-------------|-------|
| `sprintf(fmt, args)` | Format string (float/double) | `s = sprintf("%8.3f", value)` |
| `sprinti(fmt, int)` | Format integer | `s = sprinti("%8d", value)` |
| `sptfmt(x, fmt)` | Format scalar | `s = sptfmt(x, "%8.3f")` |

### String Matching

| Function | Description | Usage |
|----------|-------------|-------|
| `str_match(s, pattern)` | Match regex pattern, return matches | `matches = str_match(s, "[0-9]+")` |
| `str_match_bool(s, pattern)` | Return True/False for match | `found = str_match_bool(s, "pattern")` |
| `str_match_ic(s, pattern)` | Case-insensitive match | `matches = str_match_ic(s, "pattern")` |
| `str_index(s, substr)` | Index of substring | `idx = str_index(s, "substr")` |
| `str_indexes(s, substr)` | All indexes of substring | `indexes = str_indexes(s, "substr")` |

### Unique/Sort

| Function | Description | Usage |
|----------|-------------|-------|
| `str_unique(arr)` | Return unique strings | `uniq = str_unique(arr)` |
| `str_sort(arr)` | Sort string array | `sorted = str_sort(arr)` |

---

## Date/Time Functions

### Calendar Conversion

| Function | Description | Usage |
|----------|-------------|-------|
| `cd_calendar(time, option)` | Convert CF time to calendar date | `date = cd_calendar(time, 0)` |
| `cd_inv_calendar(y,m,d,h,min,sec,units)` | Convert calendar to CF time | `time = cd_inv_calendar(2020,1,1,0,0,0,"hours since 1800-1-1")` |
| `ut_calendar(time, option)` | Convert units time to calendar | `date = ut_calendar(time, 0)` |
| `ut_inv_calendar(y,m,d,h,min,sec,units)` | Convert calendar to units time | `time = ut_inv_calendar(2020,1,1,0,0,0,"hours")` |

### Date Calculations

| Function | Description | Usage |
|----------|-------------|-------|
| `day_of_week(mon, day, year)` | Day of week (0=Sunday) | `dow = day_of_week(1, 15, 2020)` |
| `day_of_year(mon, day, year)` | Day of year (1-365/366) | `doy = day_of_year(1, 15, 2020)` |
| `days_in_month(mon, year)` | Number of days in month | `ndays = days_in_month(2, 2020)` |
| `monthday(year)` | Array of days in each month | `days = monthday(2020)` |
| `leap_year(year)` | True if leap year | `is_leap = leap_year(2020)` |

### Time Processing

| Function | Description | Usage |
|----------|-------------|-------|
| `hours_since1800(y,m,d,h)` | Hours since Jan 1, 1800 | `hrs = hours_since1800(2020,1,1,0)` |
| `yyyymmddhh_to_time(y,m,d,h)` | Convert to time variable | `time = yyyymmddhh_to_time(y,m,d,h)` |

---

## File I/O Functions

### Opening/Closing Files

| Function | Description | Usage |
|----------|-------------|-------|
| `addfile(path, status)` | Open single file | `f = addfile("data.nc", "r")` |
| `addfiles(paths, status)` | Open multiple files | `f = addfiles((/"f1.nc","f2.nc"/), "r")` |
| `close_file(f)` | Close file | `close_file(f)` |

### File Information

| Function | Description | Usage |
|----------|-------------|-------|
| `getfilevarnames(f)` | Get variable names in file | `vars = getfilevarnames(f)` |
| `getfilevardims(f, var)` | Get dimensions of variable | `dims = getfilevardims(f, "temp")` |
| `getfilevaratts(f, var)` | Get attributes of variable | `atts = getfilevaratts(f, "temp")` |
| `getfilevardimsizes(f, var)` | Get dimension sizes of variable | `sizes = getfilevardimsizes(f, "temp")` |
| `getfiledimnames(f)` | Get dimension names in file | `dims = getfiledimnames(f)` |
| `getfiledimsize(f, dim)` | Get size of dimension | `size = getfiledimsize(f, "time")` |
| `getfilegrpnames(f)` | Get group names (HDF5) | `groups = getfilegrpnames(f)` |
| `getfileattnames(f)` | Get global attribute names | `atts = getfileattnames(f)` |
| `getfilevarchunkinfo(f, var)` | Get chunking info (NetCDF4) | `info = getfilevarchunkinfo(f, "var")` |

### Writing Files

| Function | Description | Usage |
|----------|-------------|-------|
| `filedimdef(f, name, size)` | Define dimension | `filedimdef(f, "time", -1)` |
| `filevardef(f, name, dims)` | Define variable structure | `filevardef(f, "temp", "time", "lat")` |
| `filevarattdef(f, var, atts)` | Copy attributes to file variable | `filevarattdef(f, "temp", temp_atts)` |
| `setfileoption(format, opt, val)` | Set file format options | `setfileoption("nc", "Format", "NetCDF4")` |

### Reading/Writing Binary Files

| Function | Description | Usage |
|----------|-------------|-------|
| `asciiread(path, dims, type)` | Read ASCII file | `data = asciiread("file.txt", (/10,20/), "float")` |
| `asciiwrite(path, data)` | Write ASCII file | `asciiwrite("out.txt", data)` |
| `cbinread(path, dims, type)` | Read C binary file | `data = cbinread("file.bin", (/10/), "float")` |
| `cbinwrite(path, data)` | Write C binary file | `cbinwrite("out.bin", data)` |
| `fbinrecread(path, rec, dims, type)` | Read Fortran binary record | `data = fbinrecread("file.bin", 0, (/10/), "float")` |
| `fbinrecwrite(path, rec, data)` | Write Fortran binary record | `fbinrecwrite("out.bin", 0, data)` |

---

## Interpolation Functions

### 1D Interpolation

| Function | Description | Usage |
|----------|-------------|-------|
| `linint1(x, y, xo)` | Linear interpolation | `yo = linint1(x, y, xo)` |
| `linint1_points(x, y, xo)` | Interpolate at specific points | `yo = linint1_points(x, y, xo)` |
| `nint(x)` | Nearest integer | `n = nint(x)` |

### 2D Interpolation

| Function | Description | Usage |
|----------|-------------|-------|
| `linint2(x, y, z, xo, yo)` | 2D linear interpolation | `zo = linint2(x, y, z, xo, yo)` |
| `linint2_points(x, y, z, xo, yo)` | 2D interpolation at points | `zo = linint2_points(x, y, z, xo, yo)` |
| `natgrid(x, y, z, xo, yo)` | Natural neighbor interpolation | `zo = natgrid(x, y, z, xo, yo)` |
| `dsgrid2(x, y, z, xo, yo)` | Inverse distance weighted | `zo = dsgrid2(x, y, z, xo, yo)` |

### Spline Interpolation

| Function | Description | Usage |
|----------|-------------|-------|
| `csa1(x, y, xo)` | Cubic spline approximation 1D | `yo = csa1(x, y, xo)` |
| `csa2(x, y, z, xo, yo)` | Cubic spline approximation 2D | `zo = csa2(x, y, z, xo, yo)` |
| `csa3(x, y, z, w, xo, yo, zo)` | Cubic spline approximation 3D | `wo = csa3(x, y, z, w, xo, yo, zo)` |

---

## Regridding Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `area_conserve_remap(src, dest)` | Conservative area remapping | `remapped = area_conserve_remap(src_grid, dest_grid)` |
| `area_hi2lores(data)` | High to low resolution averaging | `lo = area_hi2lores(hi_data)` |
| `linint2_Wrap(x, y, z, xo, yo)` | 2D interpolation with metadata | `zo = linint2_Wrap(x, y, z, xo, yo)` |

---

## Climate/Weather Functions

### Atmospheric Calculations

| Function | Description | Usage |
|----------|-------------|-------|
| `pres_hybrid_ccm(ps, hyam, hybm)` | Pressure at hybrid levels | `p = pres_hybrid_ccm(ps, hyam, hybm)` |
| `pres_sigma_ccm(ps, sigma)` | Pressure at sigma levels | `p = pres_sigma_ccm(ps, sigma)` |
| `dpres_hybrid_ccm(ps, hyam, hybm)` | Pressure thickness (hybrid) | `dp = dpres_hybrid_ccm(ps, hyam, hybm)` |
| `dpres_plevel(p)` | Pressure thickness (plevel) | `dp = dpres_plevel(p)` |
| `cz2ccm(ps, phi)` | Geopotential height | `z = cz2ccm(ps, phi)` |
| `dz_height(z)` | Height layer thickness | `dz = dz_height(z)` |
| `depth_to_pres(depth)` | Ocean depth to pressure | `p = depth_to_pres(depth)` |
| `dewtemp_trh(t, rh)` | Dewpoint from temp and RH | `td = dewtemp_trh(t, rh)` |
| `relhum(t, w)` | Relative humidity | `rh = relhum(t, w)` |
| `mixhum_ptrh(p, t, rh)` | Mixing ratio | `w = mixhum_ptrh(p, t, rh)` |

### Wind Calculations

| Function | Description | Usage |
|----------|-------------|-------|
| `uv2dvF(u, v)` | Divergent wind (fixed grid) | `dv = uv2dvF(u, v)` |
| `uv2dvG(u, v)` | Divergent wind (Gaussian grid) | `dv = uv2dvG(u, v)` |
| `dv2uvF(dv)` | Divergent wind components | `uv = dv2uvF(dv)` |
| `dv2uvG(dv)` | Divergent wind components (Gaussian) | `uv = dv2uvG(dv)` |
| `uv2vrF(u, v)` | Rotational wind (fixed grid) | `vr = uv2vrF(u, v)` |
| `uv2vrG(u, v)` | Rotational wind (Gaussian grid) | `vr = uv2vrG(u, v)` |
| `wind_speed(u, v)` | Wind speed | `spd = wind_speed(u, v)` |
| `wind_direction(u, v)` | Wind direction | `dir = wind_direction(u, v)` |

### Spherical Harmonics

| Function | Description | Usage |
|----------|-------------|-------|
| `SHG(u, v)` | Spherical harmonic expansion | `sh = SHG(u, v)` |
| `SHG_Wrap(u, v)` | Spherical harmonic with metadata | `sh = SHG_Wrap(u, v)` |
| `vg2sgF(vg)` | Gaussian to fixed grid | `vf = vg2sgF(vg)` |
| `sg2vgF(vf)` | Fixed to Gaussian grid | `vg = sg2vgF(vf)` |

### Angular Momentum

| Function | Description | Usage |
|----------|-------------|-------|
| `angmom_atm(u, v, p)` | Atmospheric angular momentum | `am = angmom_atm(u, v, p)` |

---

## Graphics Functions

### GSN High-Level Interface

| Function | Description | Usage |
|----------|-------------|-------|
| `gsn_open_wks(type, name)` | Open workstation | `wks = gsn_open_wks("pdf", "plot")` |
| `gsn_contour(wks, data, res)` | Simple contour plot | `plot = gsn_contour(wks, data, res)` |
| `gsn_xy(wks, x, y, res)` | Simple XY plot | `plot = gsn_xy(wks, x, y, res)` |
| `gsn_map(wks, proj, res)` | Simple map | `plot = gsn_map(wks, "Mercator", res)` |
| `gsn_vector(wks, u, v, res)` | Vector plot | `plot = gsn_vector(wks, u, v, res)` |
| `gsn_streamline(wks, u, v, res)` | Streamline plot | `plot = gsn_streamline(wks, u, v, res)` |

### GSN CSM (Climate Science)

| Function | Description | Usage |
|----------|-------------|-------|
| `gsn_csm_contour(wks, data, res)` | Contour with standard settings | `plot = gsn_csm_contour(wks, data, res)` |
| `gsn_csm_contour_map(wks, data, res)` | Contour with map | `plot = gsn_csm_contour_map(wks, data, res)` |
| `gsn_csm_contour_map_ce(wks, data, res)` | Contour map (cylindrical equidistant) | `plot = gsn_csm_contour_map_ce(wks, data, res)` |
| `gsn_csm_vector(wks, u, v, res)` | Vector with standard settings | `plot = gsn_csm_vector(wks, u, v, res)` |
| `gsn_csm_vector_map(wks, u, v, res)` | Vector with map | `plot = gsn_csm_vector_map(wks, u, v, res)` |
| `gsn_csm_xy(wks, x, y, res)` | XY with standard settings | `plot = gsn_csm_xy(wks, x, y, res)` |
| `gsn_csm_map(wks, proj, res)` | Map with standard settings | `plot = gsn_csm_map(wks, proj, res)` |
| `gsn_csm_hov(wks, x, y, res)` | Hovmoeller diagram | `plot = gsn_csm_hov(wks, x, y, res)` |
| `gsn_csm_lat_time(wks, data, res)` | Latitude-time plot | `plot = gsn_csm_lat_time(wks, data, res)` |

### Drawing Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `draw(objects)` | Draw graphical objects | `draw(plot)` |
| `frame(wks)` | Advance frame | `frame(wks)` |
| `gsn_frame(wks)` | GSN frame with pause control | `gsn_frame(wks)` |

### Annotation

| Function | Description | Usage |
|----------|-------------|-------|
| `gsn_text(wks, plot, text, x, y, res)` | Add text annotation | `gsn_text(wks, plot, "text", 0.5, 0.5, res)` |
| `gsn_add_annotation(plot, ann, res)` | Add annotation to plot | `gsn_add_annotation(plot, ann, res)` |
| `gsn_create_labelbar(wks, nboxes, labels)` | Create labelbar | `lb = gsn_create_labelbar(wks, 5, labels)` |
| `gsn_create_legend(wks, nitems, labels)` | Create legend | `lg = gsn_create_legend(wks, 3, labels)` |

### Color Maps

| Function | Description | Usage |
|----------|-------------|-------|
| `gsn_define_colormap(wks, cmap)` | Define color map | `gsn_define_colormap(wks, "rainbow")` |
| `gsn_reverse_colormap(wks)` | Reverse current colormap | `gsn_reverse_colormap(wks)` |
| `read_colormap_file(file)` | Read colormap file | `cmap = read_colormap_file("colors.txt")` |

### Overlay

| Function | Description | Usage |
|----------|-------------|-------|
| `overlay(base, overlay)` | Overlay plots | `overlay(map_plot, contour_plot)` |
| `gsn_overlay(wks, plots)` | Overlay multiple plots | `plot = gsn_overlay(wks, (/p1,p2/))` |

---

## Type Conversion Functions

### Modern "to" Functions (Recommended)

| Function | Description | Usage |
|----------|-------------|-------|
| `tofloat(x)` | Convert to float | `f = tofloat(x)` |
| `todouble(x)` | Convert to double | `d = todouble(x)` |
| `tointeger(x)` | Convert to integer | `i = tointeger(x)` |
| `tolong(x)` | Convert to long | `l = tolong(x)` |
| `toint64(x)` | Convert to int64 | `i64 = toint64(x)` |
| `toshort(x)` | Convert to short | `s = toshort(x)` |
| `tobyte(x)` | Convert to byte | `b = tobyte(x)` |
| `tostring(x)` | Convert to string | `s = tostring(x)` |
| `tochar(x)` | Convert to character | `c = tochar(x)` |
| `tounsigned(x)` | Convert to unsigned type | `u = tounsigned(x)` |
| `tosigned(x)` | Convert to signed type | `s = tosigned(x)` |

### Deprecated Functions (Still Supported)

| Function | Description | Usage |
|----------|-------------|-------|
| `stringtofloat(s)` | String to float | `f = stringtofloat(s)` |
| `stringtointeger(s)` | String to integer | `i = stringtointeger(s)` |
| `floattointeger(f)` | Float to integer | `i = floattointeger(f)` |
| `doubletofloat(d)` | Double to float | `f = doubletofloat(d)` |
| `integertofloat(i)` | Integer to float | `f = integertofloat(i)` |

---

## Metadata/Attribute Functions

### Attribute Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `isatt(x, name)` | Check if attribute exists | `exists = isatt(data, "units")` |
| `getatts(x)` | Get attribute names | `atts = getatts(data)` |
| `attsetvalues(x, atts)` | Set multiple attributes | `attsetvalues(data, atts)` |
| `delete(x)` | Delete variable/attribute/coordinate | `delete(data@units)` |

### Coordinate Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `iscoord(x, name)` | Check if coordinate exists | `exists = iscoord(data, "time")` |
| `getcoords(x)` | Get coordinate names | `coords = getcoords(data)` |
| `copy_VarCoords(src, dest)` | Copy coordinates | `copy_VarCoords(src, dest)` |

### Dimension Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `getdims(x)` | Get dimension names | `dims = getdims(data)` |
| `getdimnames(x)` | Get dimension names | `names = getdimnames(data)` |
| `rename_dim(x, old, new)` | Rename dimension | `rename_dim(data, "dim0", "time")` |

### Variable Information

| Function | Description | Usage |
|----------|-------------|-------|
| `printVarSummary(x)` | Print variable summary | `printVarSummary(data)` |
| `printFileVarSummary(f, var)` | Print file variable summary | `printFileVarSummary(f, "temp")` |
| `info(x)` | Get variable info string | `str = info(data)` |

---

## Utility Functions

### System/Control

| Function | Description | Usage |
|----------|-------------|-------|
| `system(cmd)` | Execute shell command | `system("ls")` |
| `systemfunc(cmd)` | Execute command and return output | `files = systemfunc("ls *.nc")` |
| `getenv(name)` | Get environment variable | `path = getenv("HOME")` |
| `sleep(seconds)` | Pause execution | `sleep(1)` |
| `exit()` | Exit script | `exit()` |
| `status_exit(status)` | Exit with status code | `status_exit(1)` |
| `quit` | Quit interactive NCL | `quit` |

### Data Generation

| Function | Description | Usage |
|----------|-------------|-------|
| `ispan(start, end, stride)` | Integer sequence | `seq = ispan(0, 10, 1)` |
| `fspan(start, end, n)` | Float sequence | `seq = fspan(0.0, 10.0, 11)` |
| `random_uniform(n)` | Random uniform distribution | `r = random_uniform(100)` |
| `random_normal(n, mean, std)` | Random normal distribution | `r = random_normal(100, 0, 1)` |
| `random_integer(n, low, high)` | Random integers | `r = random_integer(100, 0, 10)` |

### Unique Values

| Function | Description | Usage |
|----------|-------------|-------|
| `unique(x)` | Return unique values | `u = unique(data)` |
| `count_unique_values(x)` | Count unique values | `n = count_unique_values(data)` |
| `count_unique_values_n(x, dim)` | Count unique along dimension | `n = count_unique_values_n(data, 0)` |

### Conditional Operations

| Function | Description | Usage |
|----------|-------------|-------|
| `where(condition, true_val, false_val)` | Conditional assignment | `y = where(x .gt. 0, x, 0)` |
| `if(condition) then else endif` | Conditional execution | N/A |
| `all(x)` | True if all elements True | `is_all = all(mask)` |
| `any(x)` | True if any element True | `is_any = any(mask)` |

### Array Manipulation

| Function | Description | Usage |
|----------|-------------|-------|
| `ndtooned(x)` | Multi-dimensional to 1D | `flat = ndtooned(data)` |
| `onedtond(x, dims)` | 1D to multi-dimensional | `md = onedtond(flat, (/10,20/))` |
| `reshape(x, newdims)` | Reshape array | `reshaped = reshape(data, (/5,10/))` |

### Coordinate Transformations

| Function | Description | Usage |
|----------|-------------|-------|
| `csc2s(x, y, z)` | Cartesian to spherical | `latlon = csc2s(x, y, z)` |
| `css2c(lat, lon)` | Spherical to Cartesian | `xyz = css2c(lat, lon)` |
| `datatondc(x, y)` | Data to NDC coordinates | `ndc = datatondc(data)` |
| `ndctodata(x, y)` | NDC to data coordinates | `data = ndctodata(ndc)` |

### Grid Utilities

| Function | Description | Usage |
|----------|-------------|-------|
| `area_poly_sphere(lat, lon)` | Area of polygon on sphere | `area = area_poly_sphere(lat, lon)` |
| `gaus(int)` | Gaussian latitudes and weights | `gaus = gaus(64)` |
| `gengaus(int, min, max)` | Gaussian within range | `g = gengaus(32, -90, 90)` |