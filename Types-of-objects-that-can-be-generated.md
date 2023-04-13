In order to understand how to generate images and animations with modulartistic it is helpful (but not mandatory) to understand the underlying types of objects. The following chapters will describe them and their properties - without getting too technical or explaining how exactly they are generated but some basics will be explained. 

# 1. State
The State Object is the foundation. Most other things are based on this.  
When an image with dimensions 500x500 is generated for a function, let's say "x*y", the following happens: 
* Every pixel will be treated as a point (x, y) and the equation will be calculated for each point. 
* The result is then taken modulo to bring the values in a finite range. 
* These values are then mapped to values between 0 and 360 in degrees representing the position on a color circle which decides how that pixel is colored. 

For a maybe(!) somewhat simpler explanation see [this post](http://www.mathrecreation.com/2009/06/multiplication-table-rainbows.html) and its [follow up](https://www.mathrecreation.com/2014/09/modular-tables.html) on mathrecreation.com which explores the same idea with a very similar algorithm. 

To customize this process/algorithm a State Object has some properties explained in the rest of this chapter. 
Note: _The image dimensions and equation are not properties of a State Object since they are used for other Types as well. You will learn more about that in Chapter 2. GenerationArgs._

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
* **ColorValue** - This is the Value **all** pixels will have
* **ColorAlpha** - This is the Alpha (Transparency) **all** pixels will have
* **InvalidColor** - This is the Color in ARGB format that pixels rendered as "invalid" will have
* **ColorFactors** - Factors for red, green and blue in RGB format. When assigning the colors to pixels, the red, green and blue values will be multiplied with the corresponding factor. (Can be used to filter one of the primary colors for example)

## 1.4. Other
* **Parameters** - Parameters for calculating the result of the equation. Can be up to 10 Parameters. In the equation they are used as i0 through i9 (or alternatively i for i0 and j for i1)
* **Name** - This one is pretty self explanatory: it's the name of the state (and also the name of the generated image)

# 2. GenerationArgs
Since some Data like image/animation width and height, for animations the framerate and also (and most importantly) the equations are used for multiple Objects that can be turned into images/animations, those values are collected in an extra Object called GenerationArgs (short for GenerationArguments). 

* **Size** - This is the size (in form of [width, height]) of the images/animations that are created. I recommend 500x500 if you don't have anything specific in mind
* **Framerate** - For animations this determines how many frames per second it should have. Since Animations currently take a little I recommend only using 12 for this except you have a little time...
* **Function** - This is the Function the algorithm uses for calculations. (Don't be confused by the name, I use Function and Equation interchangeably in this context even though both isn't quite correct, The official name is **_Function_** though)
  * You can use different variables, operators, constants, and functions for this. Those are defined in the Usage Page!

There is one more thing that GenerationArgs can contain. That is "AddOns". This is a bit more advanced topic and will also be explained in the Usage Page. Just roughly though: AddOns are .dll files (basically code) that modulartistic can load to use Functions that are not defined by default. 

# 3. StateSequence
# 4. StateTimeline

# 5. GenerationData
GenerationData is what is actually used to generate images. It is a collection of GenerationArgs, State, StateSequence and StateTimeline Objects. When an image is created using GenerationData it goes though that collection in order and creates an image/animation for the current Object using the last GenerationArgs. 

For example if GenerationData is a Collection of the following: GenerationArgs1, State1, StateSequence1, GenerationArgs2, State2

It will: 
* update Current GenerationArgs to GenerationArgs1
* create State1 with GenerationArgs1
* create StateSequence1 with GenerationArgs1
* update Current GenerationArgs to GenerationArgs2
* create State2 with GenerationArgs2

Note: _If the first object in the collection is not a GenerationArgs object it will use a default instead (Width=500, Height=500, Framerate=12, Function="x*y")._

GenerationData is written in a .json file. The structure is explained in the Usage Page. 

# 6. StateTimelineTemplate