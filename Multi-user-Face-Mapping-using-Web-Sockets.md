# Multi-user Face Mapping using Web Sockets
Web sockets technology allows for multi-user interaction. For this project, I used zimSockets via my professor, Dan Zen’s server. The face and sound assets library is placed on the terminal / projector browser side so that on the other side, the remote control, contains just the buttons that trigger the face changes. The only thing submitted over the sockets connection is the name of the photo selected, hence the shifting of the faces with matching sound clip happens fast in real-time.

![face mapping with web sockets](http://heynick.ca/source/facemap-websockets.jpg)

Below is a **concept diagram** of how it works. (refer to my actual code posted in this git)

![face mapping with web sockets](http://heynick.ca/source/pmapping-diagram-02.jpg)

