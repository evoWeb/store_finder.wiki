To finde the id of every city use the link https://www.openstreetmap.org/relation/62644

Use the returned id on http://polygons.openstreetmap.fr/?id=62644 for the geoJSON bounding the city.

NPoints show the detail level of the outline.

```
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
    <Document>
        <Placemark>
            <name>Nordrhein-Westfalen</name>
            <visibility>1</visibility>
            <description><![CDATA[NRW]]></description>
            <styleUrl>#colors</styleUrl>
            <Style id="colors">
                 <LineStyle>
                    <color>ffA1CAA7</color>
                    <width>4</width>
                </LineStyle>
                <PolyStyle>
                    <color>ddAED1B3</color>
                </PolyStyle>
            </Style>
            <MultiGeometry>
                <Polygon>
                    <outerBoundaryIs><LinearRing><coordinates>180,85 180,0 180,-85 90,-85 0,-85 -90,-85 -180,-85 -180,0 -180,85 -90,85 0,85 90,85 180,85</coordinates></LinearRing></outerBoundaryIs>
                    <innerBoundaryIs>
                        <LinearRing>
                            <tessellate>1</tessellate>
                            <coordinates>
Coordinates from geoJSON
                            </coordinates>
                        </LinearRing>
                    </innerBoundaryIs>
                </Polygon>
            </MultiGeometry>
        </Placemark>
    </Document>
</kml>
```
