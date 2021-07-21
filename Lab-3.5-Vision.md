![OpenCV Logo](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/opencv_logo.png)
<br></br>
So you want to learn some computer vision, huh? You've come to the right place. Meet [EasyOpenCV](https://github.com/OpenFTC/EasyOpenCV). This library is your swiss army knife into computer vision tasks. It provides you a real-time optimized Computer Vision library, tools, and hardware. (In other words, other people do the heavy lifting for us and condense all their code into a single _library_ for us to use. We have access to a whole bunch of new methods now. Okay, but before we dive head in to this, we must learn some background on how images work.
<br></br><br></br>
Images are composed of pixels. Well what are pixels? You might know that when you zoom into an image, the image starts to get really blurry and what we call "**pixelated**". You'll notice there are thousands of little multicolored squares all squished together. These are **pixels**. In fact, an image is really just a grid of pixels.
<br></br>
![CV Image](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/pixels.gif)
<br></br>
<br></br>
Images can be seen as a grid of pixels. Take a look at this black and white image above. When you zoom out it looks like a map. But when you zoom in you'll see differently shaded squares, (a.k.a. pixels). Well how do we tell the computer how dark or bright we should color a pixel? Well computers don't understand 'white', 'grey,' or 'black'. Instead they understand numbers! Conventionally with black and white images, we use any number from 0 -> 255 to designate how bright something is, where 0 is pure black, and 255 is pure white.
