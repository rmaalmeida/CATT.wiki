Welcome to the CATT wiki!
This software tool was developed to help collect and analyse movement data from video recordings of an in situ simulation, in collaboration with St. Michael's Hospital and UHN in Toronto, Ontario, Canada. The tool was created by Professor Rodrigo Almeida (Federal University of Itajubá). 
Below, you will find instructions that will guide you on how to use the tool. A[visual step-by-step tutorial](https://github.com/rmaalmeida/CATT/blob/master/Step-by-Step_Tutorial.pdf) is also available in PDF.

1 - Download VideoTrackerExecutables_v3.zip. This is the latest version as of November 2017.

2 - Extract all files from archive.

3 - Open videoTracker.exe

4 - Load the video you wish to track (click on the “load new video” button or press 'z')

5 – Creating or Loading Tracks: You will need to create a track for each tracing you want to record. Animated playback of a tracing, heat maps, and distance calculations are based off of a single track. However, multiple tracks can be created with the same video. For example, if there are two individuals you would like to track within a video, a common use case would be to dedicate one track to tracing the movements of person 1, and then restarting the video, creating a second track, and tracing person 2. 

You have two options regarding tracks. You may:

a) Create a new track with the 's' key, or

b) Load a pre-existing track using the “load tracks from file” button

6 – Naming and Colouring your Track: Double click on the track to change its name and color. Note this will open two windows in sequence, the first will allow you to change the color, and when this is closed, a second window will appear allowing you to change the name of the track.

7 – Begin Tracing. Position the mouse where you want the track to start. Press 'x' to play the video and 'd' to start tracking. You can adjust the start time of the video before start tracking.
When your tracking is over just press 'f' to stop the tracking file, and ‘c’ to pause the video, or ‘v’ to stop the video. 
*Note, we recommend that the video and tracking be started, a single complete tracing be made and stopped together. Starting and stopping the video or tracking streams separate from each other can cause anomalies and artifacts in the collected data. 

8 – Save your Track(s): Press 'save tracks to file' to save your data. An XML file will be saved on the same directory as the video, and automatically be named with the same name as your video. 

9 – Generating a Heatmap of your Tracking Data: Visualize the heatmap through the 'draw heatmap' button. A heatmap can only be generated for one track at a time.

10 – Generating an Animated Tracing of your Tracking Data: You can watch an animation of a single track (press the “Draw track” button to see just one track), or all existing tracks together by pressing the “animate all tracks”. You can adjust the speed of the tracking animation through the slider bar.

11 – Plotting the data: You can create a spreadsheet with all the track data through the 'calculate distance' button. This will generate a CSV spreadsheet that can be used to create various graphs comparing time, position, and distance travelled. The file will be saved on the same directory as the video.

Video tracking tool main screen with two tracks mapped:

![](https://raw.githubusercontent.com/rmaalmeida/CATT/master/MainScreen.PNG)