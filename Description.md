> high-level description of your implementation (e.g. flowchart)
> just use Markdown and put it into the Wiki of your
> Github repository; what I would like you to focus on in the docs is how
> you integrated ARToolkit and what issues you had.

## General structure
The following figure illustrates how one client computes its respective view.
![presentation slide](https://raw.githubusercontent.com/mcguenther/MIScreen/master/presentation/presentation-05.png)

Client finds Host via Android Service Discovery

Client sends the position of every display corner relative to the marker to the Host 

Host computes a unified 2D plane from all received 3D positions and 

Host computes bounding box and fits image to box

Host returns Clients position in 2D space and image position to Client

Client computes own position on the image

# ARToolkit

Owing to the nearly nonexistent documentation of ARToolkit for Android phones, it is recommended to follow the given example projects. 

In order to start ARToolkit, it is necessary to download the sources for android and build NIO headers. The documentation fragments hint to the option of dynamically linking an Android Studio Module to the Android Studio project, but we were not able to find references on how to do this successfully. 

Instead we opted for the approach that some of the given example projects used and integrated the whole ARToolkit core as an own project into our project and named it the 'base lib'. The gradle script references the base lib project as a dependency and builds it alongside the app.