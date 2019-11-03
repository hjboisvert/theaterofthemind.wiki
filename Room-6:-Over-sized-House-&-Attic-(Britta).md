## Set Up

// Hardware

Stitcher Computer
1.	Connect (Power Cable) to Stitcher PC and to outlet
2.	Connect (Power Cable) to actual/secondary monitor and to outlet
3.	Connect secondary monitor to the Stitcher PC (via HDMI or DVI / Display)
4.	Connect keyboard and mouse to Stitcher PC (USB)

Black Magic HDMI to SDI converter
1.	Connect (12volt AC adapter/power) from the converter to outlet
2.	Connect (HDMI cable) from the convert to the Stitcher PC
3.	Connect (SDI cable) from converter output  to the Black Magic SDI Splitter 4K input

Black Magic Splitter 4K
1.	Connect (12volt AC adapter/power) from splitter to battery pack 
2.	Take (SDI cable) input from the HDMI to SDI converter to Black Magic SDI
3.	Connect the outputs to however many towers you want via (SDI cable) 

Kodak PixPro SP360 4K cameras + Fans (Hardware Setup)
1.	Take the battery pack labeled (Camera Battery) and connect both the cameras to it with a (USB) and then put the battery pack into an outlet
2.	Output (micro USB) from cameras to HDMI input to Stitcher PC
3.	Apply the cooling fans behind the cameras for cooling when the fans overheat.
4.      When you power on the computers; the PC should notify you that the cameras are connected by beeping twice 
        to notify you that it’s ready to use. Then the cameras will ask for date and time set up which you can 
        skip by just pressing the record button. 
5.      After that click the wifi button 2 times to switch it to "record mode."



//Software

Step 1: Stitcher
1.	Turn on computer
2.	Launch the Stitcher program (VR_Stitcher.exe) on the desktop (this is the only program that should be 
        running).
3.	Go to the Display settings on the computer
4.	Make sure a second display is attached since the HDMI to SDI converter comes up as a second display
5.      The program will be running, but the screen should still be black. This indicates that the feed is going 
        through the SDI cable. (NB* if you see the view of the cameras on the screen then there is something wrong 
        through the data transferring (i.e. black magic box converter isn't powered on or working correctly).
6.      On the bottom where the taskbar is, you should see one icon activated, when you hover your mouse over it 
        the "main window," you should be able to see the stitched stereo perspective, one on top of the other.
 
Step 2: Connection
1.	Look for Black Magic Design in Windows search bar
2.	Open Black Magic Desktop Video Setup
3.	Make sure SDI connection is working (SDI box has framerate 29.97)
4.	Deck Link Mini Recorder 4k (little dot and SDI)
        a. Resolution - 2160p
        b. Frame rate - 29.97
5.	Open Black Magic Media Express
6.	Click on the Capture tab on the right hand side (You should see a live feed coming in)
7.	Once the two connections are working, open the Oculus app on the desktop [this is tower]
8.	Click on Library, and open the Doll file
9.	Verify that the headset is receiving the same input

Step 3: Tower Computers
1.	Look for Black Magic Design in Windows
2.	Black Magic Desktop Video Setup
3.	Make sure SDI connection is happening
        a. SDI box with framerate 29.97
        b. Deck Link Mini Recorder 4k (little dot and SDI)
        c. Resolution – 2160p
        d. Frame rate – 29.97
4.	Black Magic Media Express
        a. Video editing layout
        b. Capture tab on the right hand side
        c. You will see a live feed coming in
5.	Once those two things are go, open up Oculus
        a. Click on Library
        b. Open Doll, which launches the Unity file
6.	Make sure what’s on screen is coming through the headset


## How it works:

** Real-Time Stitcher & Custom Unity Player - Proprietary & Compiled >> no source code available.**

Stitcher, OpenGL, takes input from two black magic capture cards, and flattens them, so it comes out as a stereo rectangular.

The flattened image (functions like a texture) which can then be mapped onto a sphere via Unity Player on the receiving end.

The 4K SDI feed maps the flattened, stitched image onto a sphere, which then integrates with the VR headset, so that everyone is in the middle of the sphere.

Everything is uncompressed, just goes through a series of conversions. Only gets degraded from fisheye stretching towards to the center feed of the camera.

Each camera ends up becoming half 4K, bc the resolution is split.

Only way to up the resolution is with new cameras, and new signals = 8K camera, transport 8K signals.

Instead of merging to 2 - 4K rectangular images, we could double the signal capture card to double the vertical resolution.

Alt, we could put the camera feeds on two different video paths - separate eyes, instead of one stitcher with right & left eye. However, signals in parallel might go off synch, the make the 3D really uncomfortable.

Challenges: Not going to find 8K cameras that are small enough. Nothing new that compares to what we currently have.

However, if we found a video card that outputs 8K, we could put signal processing in it. Have both images coming from same side, then re-split back to two sides. Need video splitters which is quite expensive.

## Schematic

From Tech Camp (done by my student, missing 2nd monitor hooked up to the stitcher computer):

[[https://drive.google.com/drive/u/0/folders/1SHKCgqC3rP7R8pVMOU5ntnun_T1e7t6J]]

