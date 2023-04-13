In order to understand how to generate images and animations with modulartistic it is helpful (but not mandatory) to understand the underlying types of objects. The following chapters will describe them and their properties - without getting too technical or explaining how exactly they are generated. 

# 1. State
The State Object is the foundation. Most other things are based on this. 
A State Object has following properties: 

## 1.1. Mod Properties
* **Mod** - defines, by which number the result of the equation will be taken modulo. e.g. if Mod=100 and the equation is "x\*y" the result for every pixel is "(x\*y) mod 100"
* **ModLimLow** - if the result as calculated above (after applying the mod) is below ModLimLow, the pixel will be rendered "invalid" and will be colored with the "InvalidColor"
* **ModLimUp** - same as ModLimLow but as an upper bound
  * ModLimLow and ModLimUp are taken modulo "Mod" as well
  * that means usually pixels that are not within the range ModLimLow - ModLimUp will be rendered "invalid". However, if ModLimLow > ModLimUp (after being taken modulo) all pixels that _are_ within that range will be treated as "invalid"

## 1.2. Coordinate Properties
* **X0** - This is the x-coordinate that is in the center of the generated image
* **Y0** - This is the y-coordinate that is in the center of the generated image
* **XZoom** - All x-coordinates will be multiplied by this value before calculating the equation
* **YZoom** - All y-coordinates will be multiplied by this value before calculating the equation
  * zoom values >1 simulate zooming out while zoom values <1 simulate zooming in
* **Rotation** - This rotates the image around the center

Note: _X0 and Y0 are realized by adding the values to the original x and y values of the pixel. That happens **after** multiplying them by the zoom values. Therefore the Point (X0,Y0) will always be in the middle of the picture regardless of the zoom values._

Note2: _The values on the y-axis increase going down and increase going up! That can be swapped by setting YZoom=-1 (or any negative value)._

## 1.3. Color Properties
* **ColorMinimum** - This is the hue pixels with result of 0 will have
* **ColorSaturation** - This is the Saturation **all** pixels will have
* **ColorValue** - This is the Value **all** picels will have
* **ColorAlpha** - This is the Alpha (Transparency) **all** pixels will have
* **InvalidColor** - This is the Color in ARGB format that pixels rendered as "invalid" will have
* **ColorFactors** - Factors for red, green and blue in RGB format. When assigning the colors to pixels, the red, green and blue values will be multiplied with the corresponding factor. (Can be used to filter one of the primary colors for example)

## 1.4. Other
* **Parameters** - Parameters for calculating the result of the equation. Can be up to 10 Parameters. In the equation they are used as i0 through i9 (or alternatively i for i0 and j for i1)
* **Name** - This one is pretty self explanatory: it's the name of the state (and also the name of the generated image)

# GenerationArgs
# StateSequence
# StateTimeline
# StateTimelineTemplate
# GenerationData