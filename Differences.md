"differences between your implementation and the original paper"

The original paper uses a series of simplifications to hide calculations and problems from the user: the image is not fitted to fill the whole screen, instead the user is required to move and zoom the image to his needs. In addition, just two different devices are used with fixed pixel densities (Apples @1x resolution).

## Replacement of gestures by automated image fitting
We wanted to reduce the workload in order to finish within the given time. For that reason, we omitted the user interaction for moving and zooming. Instead, we compute the best fit to the fragmented display to display the image as large as possible on the current spatial configuration of devices. 

To do so, we decided to employ an arbitrarily orientiented bounding box (AOBB). 
Preceded by thoroughly research on how to compute AOBBs from a given set of points, we chose the so called roatitng calippers aproach. It was first described by Toussaint in 1983 and requires a prior computation of the convex hull of the polygon that is spanned by all given points.

To solve the construction of a convex hull, we followed Andrew's algorithm aka Monotone Chain which was published by A. M. Andrew in 1979. 

## Continuous poisition tracking
In contrast to the original paper, our implementation allows for position tracking of all devices even after the first tracking was finished successfully. This is certainly necessary, because the user can't reajust as in the paper, but instead relies on the automated fitting, which depends on up-to-date position data.

## Front facing camera (FFC) resolution
Initially, we were confident that we could use a higher resolution than in the orininal paper, which was roughly 3 years old by the time we started developing. However, it turned out that some of the available test devices only supported 480p video on their FFC. Since the devices used in the original paper also offered 480p video on their FFC, it turned out that we used identical resolutions.