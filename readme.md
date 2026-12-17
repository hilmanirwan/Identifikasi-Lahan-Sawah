# Mapping rice fields in Sambutan District

**Samarinda, East Kalimantan, Indonesia · 2022**

I worked as a **surveyor and cartographer** in Makroman, mapping rice field boundaries for Indonesia’s sustainable food agriculture land program (LP2B). In August and September 2022, I collected field measurements and used ArcGIS to compare them with the LP2B reference layer and 2022 GeoEye-1 imagery.

The gallery includes two maps of Makroman and a third sheet covering the neighboring urban village of Sambutan. The mapped lines show field boundaries and do not establish legal ownership.

## Mapping workflow

[Download the step-by-step ArcGIS guide and area calculation example](Methods-Samarinda.txt)

1. **Survey each field.** Assign a unique code and record boundary points in sequence around the perimeter.
2. **Import the measurements.** Set the source coordinate system, then project the points to WGS 84 / UTM zone 50S for area calculations.
3. **Build polygons.** Connect the points in order within each field, close the boundary and check the field code.
4. **Validate the boundaries.** Compare the polygons with imagery and survey notes. Check whether gaps represent roads or irrigation channels before editing them.
5. **Compare with the LP2B layer.** Use *Intersect* to measure how much of each field falls inside the reference area. The guide illustrates this step with simulated figures.
6. **Prepare the maps.** Overlay the boundaries on imagery and export a separate view for each area. Omit personal records and identifying labels.

## Makroman

**Sheet 1 · Field boundaries**

The central strip of narrow fields runs between settlements and vegetated areas. Open any map to inspect the boundaries at full resolution.

[![Rice field boundaries between settlements and vegetation in Makroman](assets/makroman-01.jpg)](assets/makroman-01.jpg)

**Sheet 2 · Fields near open water**

The fields form a corridor from the top to the bottom of the map. The water bodies on the left provide a reference for locating the southern plots.

[![Long strip of rice fields beside open water in Makroman](assets/makroman-02.jpg)](assets/makroman-02.jpg)

## Sambutan

**Sheet 3 · Fields and access roads**

Closely spaced fields occupy the left and center of the map. The roads on the right show how the fields connect to nearby settlements.

[![Rice fields and roads in Sambutan urban village](assets/sambutan.jpg)](assets/sambutan.jpg)
