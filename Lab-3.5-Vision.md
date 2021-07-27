![OpenCV Logo](https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/opencv_logo.png)
<br></br>
So you want to learn some computer vision, huh? You've come to the right place. Meet [EasyOpenCV](https://github.com/OpenFTC/EasyOpenCV). This library is your swiss army knife into computer vision tasks. It provides you a real-time optimized Computer Vision library, tools, and hardware. (In other words, other people do the heavy lifting for us and condense all their code into a single _library_ for us to use. We have access to a whole bunch of new methods now. Okay, but before we dive head in to this, we must learn some background on how images work.
<br></br><br></br>



## The Form of an Image
Images are composed of pixels. Well what are pixels? You might know that when you zoom into an image, the image starts to get really blurry and what we call "**pixelated**". You'll notice there are thousands of little multicolored squares all squished together. These are **pixels**. In fact, an image is really just a grid of pixels.
<br></br><br></br>
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/pixels.gif" width=600 height=500>
<img src="https://github.com/Brickwolves/CodeCamp21Wiki/blob/main/smiley_grid.PNG" width=500 height=500>

Images can be seen as a grid of pixels. Take a look at the map image above. When you zoom out it looks like a map. But when you zoom in you'll see differently shaded squares, (a.k.a. pixels). Well how do we tell the computer how dark or bright we should color a pixel? Well computers don't understand 'white', 'grey,' or 'black'. Instead they understand numbers! Conventionally with black and white images, we use any number from 0 -> 255 to designate how bright something is, where 0 is pure black, and 255 is pure white. It's important to note that grids aren't coordinate planes. A grid's first element of it's first row is at index (0, 0), whereas it's last element is at (rows - 1, columns - 1). (See how the first element of a grid isn't (1, 1); rather, it is (0, 0). Does this remind you of arrays? It should!)
<br></br>**IMPORTANT:** While grid indexes may look like regular points on a coordinate plane, THEY ARE NOT! We are not supplying an (x, y) point. Instead we are supplying a (row, col), where rows increase downwards, and columns increase towards the right.
<br></br>
<br></br>
**For example** what is the map image's pixel value at **indexes** (0, 0)? In other words what color is the pixel in the 1st row and 1st column.
<br></br> It's 170. If our color range is from 0 -> 255, where black is at 0, and white is at 255, then what kind of color will be displayed by 170?
<br></br> Well the midway point between pure black and white is 127.5 (this is 255 divided by 2). 127.5 will display pure grey. Since 170 is a bit bigger than 127.5, our pixel will be a light grey. Take a look at the pixels above, does it check out? YES!
<br></br><br></br>
What will the color be of the map image's pixel at indexes (2, 4). In other words what color is the pixel in the 2nd row and the 5th column?
<br></br>
It is black! We know this because the pixel value is 0. If you look at the pixelated image you can see we're correct!
<br></br><br></br>
Let's hop into Android Studio now and see how OpenCV implements images.



## DataTypes

When you open up Android Studio, navigate to Lab3 > Vision > DetectionPipeline.java. It should look like this to start out:

```Java
public class DetectionPipeline extends OpenCvPipeline {
    @Override
    public Mat processFrame(Mat input) {

        /*

                 Y O U R   C O D E   H E R E

                                                   */

        return null;
    }
}
```
Like any class, we define our class name, and then within the body of the class we can include methods. Our class is called "DetectionPipeline," and, interestingly, it is a child of the `OpenCVPipeline` class. _If you would like you can take a look at the OpenCVPipeline class by doing the following:_
<br></br>
Right Click where it says "OpenCVPipeline" on line 6 > Hover over "Go To" > Click "Declarations or Usages."

You're probably wondering _what is an `OpenCVPipeline`?_ Well when you create a camera, we get a stream of images. OpenCV saves each image into what's called a `Mat`. A `Mat` is short for matrix which is basically a mathematical term for a grid. Upon initialization, a camera receives `Mat`, frame by frame. We can basically **set** the camera to have an `OpenCVPipeline` for the frames to get routed through. and these get processed with our `OpenCVPipeline`. Every `OpenCVPipeline` **MUST** have a 


```Java
public class Camera {

    private OpenCvCamera webcam;

    public Camera(String id, OpenCvPipeline pipeline){

        // If we enabled display, add the cameraMonitorViewId to the creation of our webcam
        int cameraMonitorViewId = hardwareMap.appContext.getResources().getIdentifier("cameraMonitorViewId", "id", hardwareMap.appContext.getPackageName());
        webcam = OpenCvCameraFactory.getInstance().createWebcam(hardwareMap.get(WebcamName.class, id), cameraMonitorViewId);

        // Start streaming images 
        webcam.openCameraDeviceAsync(() -> webcam.startStreaming(432, 240, OpenCvCameraRotation.UPRIGHT));

        // Route our images through the pipeline
        webcam.setPipeline(pipeline);
    }
}
```