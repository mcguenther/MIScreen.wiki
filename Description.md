"high-level description of your implementation (e.g. flowchart)

just use Markdown and put it into the Wiki of your
Github repository; what I would like you to focus on in the docs is how
you integrated ARToolkit and what issues you had."

![presentation slide](https://raw.githubusercontent.com/mcguenther/MIScreen/master/presentation/presentation-05.png)

Client finds Host via Android Service Discovery

Client sends the position of every display corner relative to the marker to the Host 

Host computes a unified 2D plane from all received 3D positions and 

Host computes bounding box and fits image to box

Host returns Clients position in 2D space and image position to Client

Client computes own position on the image