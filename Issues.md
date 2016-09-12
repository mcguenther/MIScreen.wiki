"particular issues you faced during your project"

#### Running ARToolkit with a minimum amount of documentation
We needed to rely on code samples found in other projects that use ARToolkit and hosted their source code on github.

#### Calibration
ARToolkit relies on camera calibration data which is dedependent on aspect ratio and resolution. Even though the documentation fragments state that only aspect ratio needs to be considered, resolution was an issue, too, on low-quality front cameras.

In addition, the calibration data is fetched from a server which is managed by ARToolkit. The quality of the calibration could therefore not be guaranteed. It was, however, possible to contribute by sending own calibration data for an owned device, which was possible with the use of a dedicated app. Unfortunately, this app exhibited such a slow-responding UI that it was nearly imposible to tell at which point of time a calibration image was captured and whether it was sharp.

#### Matrix libraries for Android
We assumed that this would be a solved problem. After a lot of research, Java libraries that were incompatible with android and several libraries that were in fact C libs with an Java wrapper, we settled with the native [Efficient Java Matrix Library](ejml.org).

#### Incompatible coordinate systems
The ARToolkit marker coordinate system is another one than the implicitly given transformation coordinate system which is again another one than the internally used coordinate system for manipulation of Androids ImageView class.

#### ARToolkit Accuracy

![log1](https://github.com/mcguenther/MIScreen/blob/master/analysis/plot.png)
![log2](https://github.com/mcguenther/MIScreen/blob/master/analysis/plot2.png)

Actual Z-Axis value: 45. There was no camera movement in X or Y axis while testing.

#### Computing arbitrarily orientiented bounding boxes
[...]

#### Android inter-device communication
Our first approach was to use WifiDirect to enable all devices to communicate with each other without the need of a shared wireless access point. During development we realized that Androids WifiDirect implementation is unreliable at best, but more likely unusable in scenario where devices from different hardware vendors are used. We settled for a common shared access point and using the Android Network Discovery for advertising the Hosts service in the local network.
