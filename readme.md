<h1 align="center">🌾 Rice Field Mapping</h1>
<p align="center"><strong>Sambutan District · Samarinda, Indonesia · 2022</strong><br>Surveyor &amp; Cartographer</p>

<p align="center">
  <img alt="ArcGIS" src="https://img.shields.io/badge/ArcGIS-2C7AC3?style=for-the-badge&amp;logo=arcgis&amp;logoColor=white">
  <img alt="Field Survey" src="https://img.shields.io/badge/Field%20Survey-17745C?style=for-the-badge">
  <img alt="GeoEye–1" src="https://img.shields.io/badge/GeoEye%E2%80%931-38576B?style=for-the-badge">
</p>

<p align="center">
  <a href="Methods-Samarinda.txt"><b>📖 ArcGIS field guide</b></a>
</p>

I surveyed rice fields in Makroman in August and September 2022 to support Indonesia’s sustainable food agriculture land program (LP2B). I compared field measurements with the LP2B reference layer and GeoEye-1 imagery, then mapped the boundaries in ArcGIS.

## 📍 Field atlas

Open a map to inspect individual plots. These outlines show field boundaries and do not establish legal ownership.

| Makroman · Sheet 01 | Makroman · Sheet 02 |
|:---:|:---:|
| [![Rice field boundaries between settlements and vegetation in Makroman](assets/makroman-01.jpg)](assets/makroman-01.jpg) | [![Long strip of rice fields beside open water in Makroman](assets/makroman-02.jpg)](assets/makroman-02.jpg) |
| Narrow fields between settlements and vegetation | A strip of fields beside open water |

### Sambutan · Sheet 03

Roads along the eastern edge connect nearby settlements to the fields in the center of the map.

<p align="center">
  <a href="assets/sambutan.jpg"><img src="assets/sambutan.jpg" alt="Rice fields and access roads in Sambutan" width="620"></a>
</p>

## 🧭 Mapping workflow

1. **Survey each field.** Assign a unique code and record boundary points in sequence around the perimeter.
2. **Import the measurements.** Set the source coordinate system, then project the points to WGS 84 / UTM zone 50S for area calculations.
3. **Build polygons.** Connect the points in order within each field, close the boundary and check the field code.
4. **Validate the boundaries.** Compare the polygons with imagery and survey notes. Check whether gaps represent roads or irrigation channels before editing them.
5. **Compare with the LP2B layer.** Use *Intersect* to measure how much of each field falls inside the reference area. The guide illustrates this step with simulated figures.
6. **Prepare the maps.** Overlay the boundaries on imagery and export a separate view for each area. Omit personal records and identifying labels.

[Work through the ArcGIS example and calculate field overlap →](Methods-Samarinda.txt)

---

<p align="center">
  <a href="https://github.com/hilmanirwan"><b>🌍 GIS portfolio</b></a> &nbsp; · &nbsp; <a href="https://github.com/hilmanirwan/Perubahan-dan-Arahan-Penggunaan-Lahan">Balikpapan</a> &nbsp; · &nbsp; <a href="https://github.com/hilmanirwan/Analisis-Suhu-Permukaan">Panimbang</a>
</p>
