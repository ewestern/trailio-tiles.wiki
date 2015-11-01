# Tools

### Nik2img.py
A command line utility to take a cascadenik mml or mapnik xml file as input and output an image.
[Link](https://code.google.com/p/mapnik-utils/wiki/Nik2Img)

#Tricks

### Contour zoom classes

SELECT ST_AsText(geometry), elevation_ft, CASE WHEN (elevation_ft % 1000::integer) = 0 THEN 3 WHEN (elevation_ft % 200::integer) = 0 THEN 2 ELSE 1 END AS class FROM contours