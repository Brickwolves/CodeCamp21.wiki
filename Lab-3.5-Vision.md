![OpenCV Logo](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/opencv_logo.png)
<br></br>
So you want to learn some computer vision, huh? You've come to the right place. Meet [EasyOpenCV](https://github.com/OpenFTC/EasyOpenCV). This library is your swiss army knife into computer vision tasks. It provides you a real-time optimized Computer Vision library, tools, and hardware. (In other words, other people do the heavy lifting for us and condense all their code into a single _library_ for us to use. We have access to a whole bunch of new methods now. Okay, but before we dive head in to this, we must learn some background on how images work.
<br></br><br></br>



## The Form of an Image
Images are composed of pixels. Well what are pixels? You might know that when you zoom into an image, the image starts to get really blurry and what we call "**pixelated**". You'll notice there are thousands of little multicolored squares all squished together. These are **pixels**. In fact, an image is really just a grid of pixels.
<br></br><br></br>
![CV Image](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/pixels.gif)
<br></br>
Images can be seen as a grid of pixels. Take a look at this black and white image above. When you zoom out it looks like a map. But when you zoom in you'll see differently shaded squares, (a.k.a. pixels). Well how do we tell the computer how dark or bright we should color a pixel? Well computers don't understand 'white', 'grey,' or 'black'. Instead they understand numbers! Conventionally with black and white images, we use any number from 0 -> 255 to designate how bright something is, where 0 is pure black, and 255 is pure white. It's important to note that grids aren't coordinate planes. A grid's first element of it's first row is at index (0, 0), whereas it's last element is at (GRID_ROWS - 1, GRID_COLUMNS - 1). (See how the first element of a grid isn't (1, 1); rather, it is (0, 0). Does this remind you of arrays? It should!)
<br></br>**IMPORTANT:** While grid indexes may look like regular points on a coordinate plane, THEY ARE NOT! We are not supplying an (x, y) point. Instead we are supplying a (row, col), where rows increase downwards, and columns increase towards the right.
<br></br>
<br></br>
**For example** what is the above image's pixel value at **indexes** (0, 0)? 
<br></br> It's 170. If our color range is from 0 -> 255, where black is at 0, and white is at 255, then what kind of color will be displayed by 170?
<br></br> Well the midway point between pure black and white is 127.5 (this is 255 divided by 2). 127.5 will display pure grey. Since 170 is a bit bigger than 127.5, our pixel will be a light grey. Take a look at the pixels above, does it check out? YES!
<br></br><br></br>
What will the color be of the pixel at indexes (4, 2). In other words what color is the pixel in the 5th row and the 2nd column?
<br></br>
It is black! We know this because the pixel value is 0. If you look at the pixelated image you can see we're correct!
<br></br><br></br>
Let's hop into Android Studio now and see how OpenCV represents images.



## DataTypes
 
