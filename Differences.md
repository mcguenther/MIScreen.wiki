"differences between your implementation and the original paper"

The original paper uses a series of simplifications to shed off calculations and problems to the user. The image is not fitted to fill the whole screen, instead the user should move and zoom the image to his needs. Also just two different devices are used with fixed pixel densities (Apples @1x resolution).

We wanted to reduce the workload and focus on the interesting parts by omitting the user interaction for moving and zooming. Instead we compute the best fit to the fragmented display to display the image as large as possible on the current spatial configuration of devices. For this we used an arbitrarily oriented bounding box, spanning the convex hull of all phone displays corner points.
This would allow us to rotate devices at arbitrary angles, which seemed not to be possible using the approach of the original paper.
A major problem in implementing the arbitrarily oriented bounding box is coping with rotation information in three different coordinate systems (marker-to-camera, device-to-device, display). [...]

However, we underestimated the amount of work and settled in the end for a more minimalist approach to the bounding box problem, limiting the bounding box to an axis parallel space of solutions. This allows us to place devices freely as long as they keep an 90° angle to each other.
Reasons for that are primarly to limit the workload to stay within sane levels of invested time.