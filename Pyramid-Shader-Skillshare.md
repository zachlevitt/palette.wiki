# Hillshades with Pyramid Shader
<img width="1273" alt="Screen Shot 2022-09-18 at 9 51 47 PM" src="https://user-images.githubusercontent.com/39925238/190938533-cdc9c430-f0e8-4ba7-8b5d-7f2e5dbd5d6b.png">

Pyramid Shader is a free application for visualizing elevation data developed by [Bernhard Jenny](http://berniejenny.info/), [Charles Preppernau](https://geolographer.xyz/) and [Jim Eynard](https://www.linkedin.com/in/jimeynard). 

### Download and install 

To install, first visit the website for [Pyramid Shader](http://terraincartography.com/PyramidShader/) and download the [Java JAR file](http://terraincartography.com/PyramidShader/PyramidShader1.1.1/PyramidShader.jar.zip). There is also an option for Windows exe file.

To run Pyramid Shader locally, you must first install [Java 8](https://www.java.com/en/download/).


### How to use
To open the Java application, run the following line from your terminal:

    Java -jar PyramidShader.jar

Data format: Pyramid Shader accepts ESRI ASCII files, which you can convert to in QGIS or using this GDAL command: 

    gdal_translate  -of AAIGrid INPUT_FILENAME.tif OUTPUT_FILENAME.asc


#### Scaling
1. Edit -> Scale Grid Values
2. Vertical Exaggeration for Shading

#### Generalization
1. Landforms removal - level of blurring
2. Details removal - amount of detail gone

#### Visualization
1. Exposition Color
2. Bivariate Color

