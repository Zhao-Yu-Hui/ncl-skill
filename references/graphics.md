# NCL Graphics Reference

This document provides comprehensive information about NCL graphics capabilities, including HLU objects, GSN interfaces, and common plotting patterns.

## Graphics Overview

NCL uses the NCAR Graphics High Level Utilities Library (HLU) to produce graphical output. The graphics system supports:
- X11 window output
- PostScript (PS, EPS)
- PDF output
- NCGM (NCAR Graphics Metafile)

## Creating Graphical Output

### Five Basic Steps

1. Open a workstation (output device)
2. Describe your data (create data objects)
3. Create a plot object with your data
4. Draw the plot
5. Call frame to advance to next page

### Workstation Types

| Class | Description | Usage |
|-------|-------------|-------|
| `xWorkstationClass` | X11 window | Interactive display |
| `ncgmWorkstationClass` | NCGM metafile | Portable vector graphics |
| `psWorkstationClass` | PostScript | Printable output |
| `pdfWorkstationClass` | PDF | Document embedding |
| `imageWorkstationClass` | Image files | PNG, JPEG, etc. |

---

## GSN High-Level Interface (Recommended)

### Opening Workstations

```ncl
; GSN workstation creation (recommended)
wks = gsn_open_wks("x11", "plot_name")     ; X11 window
wks = gsn_open_wks("pdf", "plot_name")     ; PDF file
wks = gsn_open_wks("ps", "plot_name")      ; PostScript
wks = gsn_open_wks("ncgm", "plot_name")    ; NCGM metafile
```

### Basic GSN Plotting Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `gsn_contour(wks, data, res)` | Simple contour plot | 2D scalar data |
| `gsn_xy(wks, x, y, res)` | XY line plot | 1D data |
| `gsn_map(wks, projection, res)` | Simple map | Map outlines |
| `gsn_vector(wks, u, v, res)` | Vector plot | Wind/flow fields |
| `gsn_streamline(wks, u, v, res)` | Streamline plot | Flow visualization |

### GSN CSM (Climate Science) Functions

| Function | Description | Usage |
|----------|-------------|-------|
| `gsn_csm_contour(wks, data, res)` | Contour with defaults | Publication-quality contour |
| `gsn_csm_contour_map(wks, data, res)` | Contour with map | Geographic contour |
| `gsn_csm_contour_map_ce(wks, data, res)` | Contour map cylindrical | Global lat-lon contour |
| `gsn_csm_vector(wks, u, v, res)` | Vector with defaults | Publication-quality vectors |
| `gsn_csm_vector_map(wks, u, v, res)` | Vector with map | Geographic vectors |
| `gsn_csm_xy(wks, x, y, res)` | XY with defaults | Time series, profiles |
| `gsn_csm_map(wks, projection, res)` | Map with defaults | Standard map |
| `gsn_csm_hov(wks, x, y, res)` | Hovmoeller diagram | Time-latitude plots |
| `gsn_csm_lat_time(wks, data, res)` | Latitude-time plot | Climate analysis |

---

## Graphics Resources

### Creating Resource Lists

```ncl
; Create resource list (must be True to activate)
res = True

; Set resources
res@cnFillOn = True
res@tiMainString = "My Plot Title"
```

### Viewport Resources (Plot Position/Size)

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `vpXF` | X position (left edge) | 0.0-1.0 | 0.1 |
| `vpYF` | Y position (top edge) | 0.0-1.0 | 0.9 |
| `vpWidthF` | Width | 0.0-1.0 | 0.8 |
| `vpHeightF` | Height | 0.0-1.0 | 0.8 |

### Contour Plot Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `cnFillOn` | Enable filled contours | True/False | True |
| `cnLinesOn` | Enable contour lines | True/False | True |
| `cnLineLabelsOn` | Enable line labels | True/False | True |
| `cnFillMode` | Fill mode | "AreaFill", "RasterFill", "CellFill" | "RasterFill" |
| `cnLevelSelectionMode` | Level selection | "AutomaticLevels", "ManualLevels", "ExplicitLevels", "EqualSpacedLevels" | "ManualLevels" |
| `cnMinLevelValF` | Minimum contour level | numeric | -10.0 |
| `cnMaxLevelValF` | Maximum contour level | numeric | 50.0 |
| `cnLevelSpacingF` | Level spacing | numeric | 5.0 |
| `cnLevels` | Explicit level values | array | (/0,5,10,15,20/) |
| `cnFillColors` | Fill colors for levels | array of indices | (/2,3,4,5,6/) |
| `cnLineColorColors` | Line colors | array of indices | (/1,1,1,1,1/) |
| `cnMonoLineColor` | Single line color | True/False | True |
| `cnLineColor` | Line color index | integer | 1 |
| `cnLineThicknessF` | Line thickness | 1.0+ | 2.0 |
| `cnHighLabelsOn` | High value labels | True/False | True |
| `cnLowLabelsOn` | Low value labels | True/False | True |
| `cnConstSpacingF` | Constant spacing (for labels) | numeric | 0.015 |

### XY Plot Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `xyCoordData` | Data arrays | CoordArrays object | - |
| `xyXStyle` | X-axis style | "Linear", "Log", "Irregular" | "Linear" |
| `xyYStyle` | Y-axis style | "Linear", "Log", "Irregular" | "Log" |
| `xyXIrregularPoints` | Irregular X points | array | custom_points |
| `xyYIrregularPoints` | Irregular Y points | array | custom_points |
| `xyLineColors` | Line colors | array | (/2,3,4/) |
| `xyLineThicknesses` | Line thicknesses | array | (/2.0,1.0,1.5/) |
| `xyDashPatterns` | Dash patterns | array (1-17) | (/1,2,3/) |
| `xyMarkLineModes` | Mark/line mode | "Lines", "Markers", "MarkLines" | "MarkLines" |
| `xyMarkers` | Marker indices | array | (/1,2,3/) |
| `xyMarkerSizeF` | Marker size | numeric | 0.01 |
| `xyLabelMode` | Label mode | "NoLabels", "Lettered", "Custom" | "Custom" |
| `xyExplicitLabels` | Custom labels | string array | (/"A","B","C"/) |

### Vector Plot Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `vcVectorFieldData` | Vector field data | VectorField object | - |
| `vcScalarFieldData` | Scalar field for coloring | ScalarField object | - |
| `vcUseScalarArray` | Use scalar coloring | True/False | True |
| `vcGlyphStyle` | Vector glyph style | "LineArrow", "FillArrow", "WindBarb", "CurlyVector" | "FillArrow" |
| `vcRefMagnitudeF` | Reference magnitude | numeric | 10.0 |
| `vcRefLengthF` | Reference vector length | 0.0-1.0 | 0.05 |
| `vcMinFracLengthF` | Minimum fraction length | 0.0-1.0 | 0.1 |
| `vcLevelSelectionMode` | Color level selection | same as cn | "ManualLevels" |
| `vcMinLevelValF` | Minimum color level | numeric | 0.0 |
| `vcMaxLevelValF` | Maximum color level | numeric | 20.0 |
| `vcLevelSpacingF` | Color level spacing | numeric | 5.0 |
| `vcMonoLineColor` | Single line color | True/False | True |
| `vcLineColor` | Line color | integer | 1 |
| `vcLineArrowHeadSizeF` | Arrow head size | numeric | 0.02 |

### Streamline Plot Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `stVectorFieldData` | Vector field data | VectorField object | - |
| `stArrowLengthF` | Arrow length | numeric | 0.02 |
| `stMinArrowSpacingF` | Minimum arrow spacing | numeric | 0.01 |
| `stMinLineSpacingF` | Minimum line spacing | numeric | 0.005 |
| `stLineThicknessF` | Line thickness | numeric | 1.0 |
| `stLineColor` | Line color | integer | 1 |

### Map Plot Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `mpProjection` | Map projection | projection name | "CylindricalEquidistant" |
| `mpDataBaseVersion` | Database version | "Ncarg4_0", "Ncarg4_1" | "Ncarg4_1" (high res) |
| `mpCenterLatF` | Center latitude | -90 to 90 | 0.0 |
| `mpCenterLonF` | Center longitude | -180 to 360 | 180.0 |
| `mpLimitMode` | Limit mode | "MaximalArea", "LatLon", "NPC", "NDC", "Corners", "Points", "Angles" | "LatLon" |
| `mpMinLatF` | Minimum latitude | -90 to 90 | -90.0 |
| `mpMaxLatF` | Maximum latitude | -90 to 90 | 90.0 |
| `mpMinLonF` | Minimum longitude | -180 to 360 | 0.0 |
| `mpMaxLonF` | Maximum longitude | -180 to 360 | 360.0 |
| `mpLeftNPCF` | Left NPC coordinate | 0.0-1.0 | 0.0 |
| `mpRightNPCF` | Right NPC coordinate | 0.0-1.0 | 1.0 |
| `mpTopNPCF` | Top NPC coordinate | 0.0-1.0 | 1.0 |
| `mpBottomNPCF` | Bottom NPC coordinate | 0.0-1.0 | 0.0 |
| `mpFillOn` | Fill map areas | True/False | True |
| `mpFillColors` | Fill colors for areas | array | (/1,2,3/) |
| `mpOutlineOn` | Draw outlines | True/False | True |
| `mpOutlineBoundarySets` | Boundary sets | "NoBoundaries", "Geophysical", "National", "USStates", "GeophysicalAndUSStates", "AllBoundaries" | "Geophysical" |
| `mpOutlineSpecifiers` | Outline specifiers | string | "Land" |
| `mpGeophysicalLineColor` | Geophysical line color | integer | 1 |
| `mpNationalLineColor` | National boundary color | integer | 2 |
| `mpUSStatesLineColor` | US state boundary color | integer | 3 |
| `mpPerimOn` | Draw perimeter | True/False | True |
| `mpPerimLineColor` | Perimeter line color | integer | 1 |
| `mpPerimLineThicknessF` | Perimeter thickness | numeric | 1.0 |
| `mpGridAndLimbOn` | Draw grid and limb | True/False | True |
| `mpGridLatSpacingF` | Grid latitude spacing | degrees | 30.0 |
| `mpGridLonSpacingF` | Grid longitude spacing | degrees | 30.0 |
| `mpGridLineColor` | Grid line color | integer | 1 |
| `mpGridLineThicknessF` | Grid line thickness | numeric | 0.5 |

### Title Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `tiMainString` | Main title | string | "Temperature Map" |
| `tiMainFontHeightF` | Main title font size | numeric | 0.02 |
| `tiMainFont` | Main title font | font index | 21 |
| `tiMainJust` | Main title justification | "CenterLeft", "CenterCenter", "CenterRight", etc. | "CenterCenter" |
| `tiMainFuncCode` | Function code character | character | "~" |
| `tiXAxisString` | X-axis title | string | "Longitude" |
| `tiXAxisFontHeightF` | X-axis title font size | numeric | 0.015 |
| `tiYAxisString` | Y-axis title | string | "Latitude" |
| `tiYAxisFontHeightF` | Y-axis title font size | numeric | 0.015 |

### Tick Mark Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `tmXMode` | X tick mode | "Automatic", "Manual", "Explicit" | "Automatic" |
| `tmXValues` | Explicit X tick values | array | (/0,90,180,270,360/) |
| `tmXLabels` | Explicit X tick labels | string array | (/"0E","90E","180E","270E","0E"/) |
| `tmXBOn` | Bottom X ticks | True/False | True |
| `tmXTOn` | Top X ticks | True/False | False |
| `tmYLOn` | Left Y ticks | True/False | True |
| `tmYROn` | Right Y ticks | True/False | False |
| `tmXMajorGridOn` | Major X grid | True/False | True |
| `tmYMajorGridOn` | Major Y grid | True/False | True |
| `tmXMajorThicknessF` | X major grid thickness | numeric | 1.0 |
| `tmYMajorThicknessF` | Y major grid thickness | numeric | 1.0 |

### Label Bar Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `lbOrientation` | Orientation | "Vertical", "Horizontal" | "Horizontal" |
| `lbBoxCount` | Number of boxes | integer | 10 |
| `lbLabelAlignment` | Label alignment | "BoxCenters", "BoxEdges" | "BoxCenters" |
| `lbLabelFontHeightF` | Label font size | numeric | 0.012 |
| `lbLabelStrings` | Label strings | string array | (/"0","10","20"/) |
| `lbFillColors` | Fill colors | array | (/2,3,4,5/) |
| `lbMonoFillColor` | Single fill color | True/False | False |
| `lbFillColor` | Fill color index | integer | 1 |
| `lbBoxLineColor` | Box line color | integer | 1 |
| `lbBoxLineThicknessF` | Box line thickness | numeric | 1.0 |
| `lbLabelPosition` | Label position | "Interior", "External", "Outside" | "External" |

### Legend Resources

| Resource | Description | Values | Example |
|----------|-------------|--------|---------|
| `lgOrientation` | Orientation | "Vertical", "Horizontal" | "Horizontal" |
| `lgBoxCount` | Number of boxes | integer | 3 |
| `lgLabelStrings` | Label strings | string array | (/"Line A","Line B","Line C"/) |
| `lgLineColors` | Line colors | array | (/2,3,4/) |
| `lgLineThicknesses` | Line thicknesses | array | (/2.0,1.0,1.5/) |
| `lgDashPatterns` | Dash patterns | array | (/1,2,3/) |
| `lgMarkerColors` | Marker colors | array | (/2,3,4/) |
| `lgMarkerIndexes` | Marker indices | array | (/1,2,3/) |

---

## Map Projections

### Available Projections

| Projection | Description | Key Parameters |
|------------|-------------|----------------|
| `CylindricalEquidistant` | Lat-lon grid | mpCenterLonF, mpLimitMode |
| `Mercator` | Mercator | mpCenterLonF |
| `LambertConformal` | Lambert conformal conic | mpCenterLatF, mpCenterLonF |
| `PolarStereographic` | Polar stereographic | mpCenterLatF, mpCenterLonF |
| `Satellite` | Satellite view | mpCenterLatF, mpCenterLonF |
| `Orthographic` | Orthographic globe | mpCenterLatF, mpCenterLonF |
| `Robinson` | Robinson | mpCenterLonF |
| `Mollweide` | Mollweide | mpCenterLonF |
| `Aitoff` | Aitoff | mpCenterLonF |
| `Hammer` | Hammer | mpCenterLonF |

### Projection Examples

```ncl
; Cylindrical Equidistant (default)
res@mpProjection = "CylindricalEquidistant"
res@mpCenterLonF = 180.0

; Mercator
res@mpProjection = "Mercator"
res@mpCenterLonF = 0.0

; Lambert Conformal Conic (regional)
res@mpProjection = "LambertConformal"
res@mpCenterLatF = 40.0
res@mpCenterLonF = -100.0
res@mpLimitMode = "LatLon"
res@mpMinLatF = 20.0
res@mpMaxLatF = 60.0
res@mpMinLonF = -130.0
res@mpMaxLonF = -70.0

; Polar Stereographic
res@mpProjection = "PolarStereographic"
res@mpCenterLatF = 90.0
res@mpCenterLonF = 0.0

; Orthographic (globe view)
res@mpProjection = "Orthographic"
res@mpCenterLatF = 20.0
res@mpCenterLonF = -40.0

; Satellite view
res@mpProjection = "Satellite"
res@mpCenterLatF = 0.0
res@mpCenterLonF = 180.0
```

---

## Color Maps and Tables

### Built-in Color Maps

NCL provides numerous built-in color maps:

| Color Map | Description | Usage |
|-----------|-------------|-------|
| `ncl_default` | Default NCL colormap | General use |
| `temp1` | Temperature-like | Temperature data |
| `rainbow` | Rainbow colors | Divergent data |
| `BlueRed` | Blue to Red | Positive/negative |
| `BlueRedGray` | Blue-Gray-Red | Zero-centered data |
| `ViBlGrOrYe` | Violet-Blue-Green-Orange-Yellow | Rainbow variant |
| `BlueGreenRed` | Blue-Green-Red | Standard gradient |
| `BrownBlue` | Brown to Blue | Topography |
| `GMT_contour` | GMT-style contour | Contour plots |
| `MPL_Rainbow` | Matplotlib rainbow | Python-style |
| `MPL_coolwarm` | Matplotlib coolwarm | Divergent |
| `MPL_viridis` | Matplotlib viridis | Perceptually uniform |
| `MPL_plasma` | Matplotlib plasma | Sequential |
| `MPL_inferno` | Matplotlib inferno | Sequential |
| `MPL_magma` | Matplotlib magma | Sequential |
| `helix` | Helix colormap | Circular |

### Using Color Maps

```ncl
; Set colormap using GSN
gsn_define_colormap(wks, "rainbow")

; Set colormap via resource
res@cnFillPalette = "MPL_viridis"

; Reverse colormap
gsn_reverse_colormap(wks)

; Create custom colormap (RGB array)
cmap = (/(/0.0,0.0,0.5/), (/0.0,0.5,0.5/), (/0.5,0.5,0.0/), (/1.0,0.5,0.0/)/)
gsn_define_colormap(wks, cmap)

; Read colormap from file
cmap = read_colormap_file("my_colormap.txt")
gsn_define_colormap(wks, cmap)

; Draw color palette for debugging
draw_color_palette(wks, cmap)
```

### Color Indices

| Index | Color (default) |
|-------|-----------------|
| 0 | Background (white) |
| 1 | Foreground (black) |
| 2- | Map colors |

---

## Plot Annotation and Overlay

### Adding Annotations

```ncl
; Add text annotation
gsn_text(wks, plot, "My Label", 0.5, 0.5, text_res)

; Add polyline
gsn_polyline(wks, plot, x_coords, y_coords, line_res)

; Add polymarker
gsn_polymarker(wks, plot, x_coords, y_coords, marker_res)

; Add polygon (filled)
gsn_polygon(wks, plot, x_coords, y_coords, poly_res)
```

### Overlaying Plots

```ncl
; Overlay contour on map
plot = gsn_csm_contour_map(wks, data, res)

; Overlay vectors on contour
overlay(plot, vector_plot)

; Multiple overlays
plot = gsn_csm_map(wks, "CylindricalEquidistant", map_res)
contour = gsn_csm_contour(wks, temp, contour_res)
overlay(plot, contour)
draw(plot)
frame(wks)
```

### Panel Plots

```ncl
; Create panel plot
plot = new(4, graphic)
plot(0) = gsn_csm_contour(wks, data1, res)
plot(1) = gsn_csm_contour(wks, data2, res)
plot(2) = gsn_csm_contour(wks, data3, res)
plot(3) = gsn_csm_contour(wks, data4, res)

; Draw panel
gsn_panel(wks, plot, (/2,2/), panel_res)
```

---

## HLU Object Creation (Advanced)

### Creating Workstation

```ncl
xwks = create "xwks" xWorkstationClass defaultapp
    "wkColorMap" : "temp1"
    "wkBackgroundColor" : (/1.0, 1.0, 1.0/)  ; white
    "wkForegroundColor" : (/0.0, 0.0, 0.0/)  ; black
end create

; Or use PDF workstation
pdfwks = create "pdfwks" pdfWorkstationClass defaultapp
    "wkColorMap" : "rainbow"
end create
```

### Creating Data Objects

```ncl
; Scalar field for contour
sf = create "sf" scalarFieldClass defaultapp
    "sfDataArray" : temperature
    "sfXArray" : lon
    "sfYArray" : lat
    "sfMissingValueV" : temperature@_FillValue
end create

; Vector field for vectors/streamlines
vf = create "vf" vectorFieldClass defaultapp
    "vfUDataArray" : u_wind
    "vfVDataArray" : v_wind
    "vfXArray" : lon
    "vfYArray" : lat
    "vfMissingUValueV" : u_wind@_FillValue
    "vfMissingVValueV" : v_wind@_FillValue
end create

; Coordinate arrays for XY plots
ca = create "ca" coordArraysClass defaultapp
    "caXArray" : time
    "caYArray" : temperature_series
end create
```

### Creating Plot Objects

```ncl
; Contour plot
cn = create "cn" contourPlotClass xwks
    "cnScalarFieldData" : sf
    "cnFillOn" : True
    "cnLevelSelectionMode" : "ManualLevels"
    "cnMinLevelValF" : -10.0
    "cnMaxLevelValF" : 50.0
    "cnLevelSpacingF" : 5.0
    "vpXF" : 0.1
    "vpYF" : 0.9
    "vpWidthF" : 0.8
    "vpHeightF" : 0.8
end create

; Map plot
mp = create "mp" mapPlotClass xwks
    "mpProjection" : "CylindricalEquidistant"
    "mpCenterLonF" : 180.0
    "mpFillOn" : True
end create

; Vector plot
vc = create "vc" vectorPlotClass xwks
    "vcVectorFieldData" : vf
    "vcGlyphStyle" : "FillArrow"
    "vcRefMagnitudeF" : 10.0
    "vcRefLengthF" : 0.05
end create
```

### Modifying Plot Objects

```ncl
; Use setvalues to modify existing object
setvalues cn
    "cnFillOn" : False
    "cnLinesOn" : True
    "cnLineLabelsOn" : True
end setvalues

; Use getvalues to retrieve values
getvalues cn
    "cnMinLevelValF" : min_level
    "cnMaxLevelValF" : max_level
end getvalues

; Modify data and redraw
setvalues sf
    "sfDataArray" : new_temperature
end setvalues
draw(cn)
frame(xwks)
```

---

## Fonts and Text

### Font Indices

| Index | Font Name |
|-------|-----------|
| 0 | Default (Helvetica) |
| 1 | Default |
| 21 | Helvetica |
| 22 | Helvetica Bold |
| 23 | Helvetica Oblique |
| 24 | Helvetica Bold Oblique |
| 25 | Times Roman |
| 26 | Times Bold |
| 27 | Times Italic |
| 28 | Times Bold Italic |
| 29 | Courier |
| 30 | Courier Bold |
| 31 | Courier Oblique |
| 32 | Courier Bold Oblique |
| 33 | Greek Math |
| 34 | Greek Symbol |

### Special Characters

```ncl
; Use function code character (~) for special formatting
; Subscripts: ~H~text~N~ (H=start subscript, N=end)
; Superscripts: ~S~text~N~ (S=start superscript, N=end)
; Greek letters: ~g~alpha~N~ (Greek letters)
; Font change: ~f21~text~N~ (switch to font 21)

res@tiMainString = "Temperature (~S~o~N~C)"
res@tiXAxisString = "Latitude (~f33~q~N~)"
res@tiYAxisString = "Height (km)"

; Change function code character
res@tiMainFuncCode = "~"  ; default is tilde
```

---

## Common Plotting Patterns

### Contour Plot with Map

```ncl
begin
    ; Open file and read data
    f = addfile("data.nc", "r")
    temp = f->temperature
    
    ; Open workstation
    wks = gsn_open_wks("pdf", "temp_contour")
    
    ; Set resources
    res = True
    res@cnFillOn = True
    res@cnLinesOn = False
    res@cnFillPalette = "MPL_viridis"
    res@mpProjection = "CylindricalEquidistant"
    res@mpCenterLonF = 180.0
    res@mpFillOn = False
    res@mpGridAndLimbOn = True
    res@tiMainString = "Temperature Distribution"
    
    ; Create plot
    plot = gsn_csm_contour_map(wks, temp(0,:,:), res)
    
    ; Draw and frame
    frame(wks)
end
```

### Time Series Plot

```ncl
begin
    f = addfile("timeseries.nc", "r")
    time = f->time
    data = f->data
    
    wks = gsn_open_wks("x11", "timeseries")
    
    res = True
    res@xyLineColors = (/2/)
    res@xyLineThicknessF = 2.0
    res@tiMainString = "Time Series"
    res@tiXAxisString = "Time"
    res@tiYAxisString = "Value"
    res@tmXBMode = "Explicit"
    res@tmXBValues = time(0::12)
    res@tmXBLabels = sprinti("%04d", time(0::12))
    
    plot = gsn_csm_xy(wks, time, data, res)
    frame(wks)
end
```

### Vector Plot

```ncl
begin
    f = addfile("wind.nc", "r")
    u = f->U
    v = f->V
    
    wks = gsn_open_wks("pdf", "wind_vectors")
    
    res = True
    res@vcGlyphStyle = "FillArrow"
    res@vcRefMagnitudeF = 10.0
    res@vcRefLengthF = 0.03
    res@vcMinFracLengthF = 0.1
    res@mpProjection = "CylindricalEquidistant"
    res@mpFillOn = False
    res@tiMainString = "Wind Vectors"
    
    plot = gsn_csm_vector_map(wks, u(0,:,:), v(0,:,:), res)
    frame(wks)
end
```

### Panel Plot

```ncl
begin
    f = addfile("data.nc", "r")
    
    wks = gsn_open_wks("pdf", "panel")
    
    res = True
    res@cnFillOn = True
    res@cnLinesOn = False
    res@cnFillPalette = "rainbow"
    res@gsnFrame = False    ; don't advance frame after each plot
    res@gsnDraw = False     ; don't draw immediately
    
    ; Create 4 plots
    plots = new(4, graphic)
    do i = 0, 3
        plots(i) = gsn_csm_contour(wks, f->temperature(i,:,:), res)
    end do
    
    ; Panel configuration
    pnl_res = True
    pnl_res@gsnPanelRowSpec = True
    pnl_res@gsnPanelLabelStrings = (/"Jan","Feb","Mar","Apr"/)
    pnl_res@lbLabelFontHeightF = 0.012
    
    ; Draw panel
    gsn_panel(wks, plots, (/2,2/), pnl_res)
    frame(wks)
end
```

---

## Output Formats

### PDF Output

```ncl
wks = gsn_open_wks("pdf", "output")
; High-quality, vector graphics
; Suitable for publication
```

### PostScript Output

```ncl
wks = gsn_open_wks("ps", "output")
; Vector graphics
; Can be converted to EPS
```

### NCGM Output

```ncl
wks = gsn_open_wks("ncgm", "output")
; NCAR Graphics Metafile
; Can be viewed with ctrans
; Can be animated with idt
```

### Image Output

```ncl
; For PNG, JPEG output use ImageWorkstation
iwks = create "iwks" imageWorkstationClass defaultapp
    "wkFileName" : "output.png"
    "wkFormat" : "png"
end create
```