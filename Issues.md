> particular issues you faced during your project

#### Running ARToolkit with a minimum amount of documentation
We needed to rely on code samples found in other projects that use ARToolkit and hosted their source code on github. More about this issue can be found in the project description.

#### Calibration
ARToolkit relies on camera calibration data which is dedependent on aspect ratio and resolution. Even though the documentation fragments state that only aspect ratio needs to be considered, resolution was an issue, too, on low-quality front cameras.

In addition, the calibration data is fetched from a server which is managed by ARToolkit. The quality of the calibration could therefore not be guaranteed. It was, however, possible to contribute by sending own calibration data for an owned device, which was possible with the use of a dedicated app. Unfortunately, this app exhibited such a slow-responding UI that it was nearly imposible to tell at which point of time a calibration image was captured and whether it was sharp.

#### Matrix libraries for Android
We assumed that this would be a solved problem. After a lot of research, trying out Java libraries which were incompatible with android and several libraries that were in fact C libs with a Java wrapper, we settled with the native [Efficient Java Matrix Library](ejml.org)(EJML).

We used EJML for matrix multplication and simple manipulation.

#### coordinate systems confusion
The ARToolkit marker coordinate system is another one than the implicitly given transformation coordinate system which is again another one than the internally used coordinate system for manipulation of Androids ImageView class.

[Documentation pages from the early days of ARToolkit](https://www.hitl.washington.edu/artoolkit/documentation/cs.htm) describe the transformation matrix that is one result of the marker tracking as "the position of the marker in the camera coordinate system". 

However, we experienced that only the inverse of that matrix yielded results that suggested that the matrix actually describes the position of the camera in the coordinate system of the marker.

![c1](https://github.com/mcguenther/MIScreen/blob/master/presentation/coordinatesystem1.png)

transformation in between coordinate systems in 3D space

***

![c2](https://github.com/mcguenther/MIScreen/blob/master/presentation/coordinatesystem2.png)

and simplified to 2D space

***

![c3](https://github.com/mcguenther/MIScreen/blob/master/presentation/coordinatesystem3.png)

general coordinate system origins

#### ARToolkit Accuracy

The most profund problem we encountered were unreliable tracking results from ARToolkit.
Front facing camera was used, physically measured Z-Axis value: 45. There was no camera movement in X or Y axis while testing.

![log1](https://github.com/mcguenther/MIScreen/blob/master/analysis/plot.png)
![log2](https://github.com/mcguenther/MIScreen/blob/master/analysis/plot2.png)

#### Computing arbitrarily orientiented bounding boxes (AOBBs)
To test for correctness of a calculated AOBB, being being able to rely on a stable input (the position of all corners of all devices) is helpful. Since our input data was highly intable, we first had to check the input data thoroughly before we could try to validate the computed result. It still is rather cumbersome to try to imagine both the position of the input vertices and a rotated rectangle; therefore, we recommend implementing a visualization step.

#### Android inter-device communication
Our first approach was to use WifiDirect to enable all devices to communicate with each other without the need of a shared wireless access point. During development we realized that Androids WifiDirect implementation is unreliable at best, but rather unusable in scenarios where devices from different hardware vendors are used. We settled for a common shared access point and used the Android Network Discovery for advertising the Hosts service in the local network. This approach proved to work reliably.