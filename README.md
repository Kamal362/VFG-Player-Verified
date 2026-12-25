VFG Player

Definition
  The Vestibular First Goggle Player (VFG Player) is a lightweight, standalone, browser-based application designed to automatically detect and connect to Vestibular First goggles, display live camera feeds, and seamlessly   record, manage, and replay video recordings within a single interface, without requiring additional software or external media players. 

Key terms
  VFG: Vestibular First Goggle 
  UI: User Interface
  OBS: Open Broadcaster Software 

Project Tech
  React 
  Vanilla JS
  C++ & Qt framework
  ML - OpenCV

Project Directories
  Goggle Drive Full Project Path: https://drive.google.com/drive/folders/1trZ2TwexxU8dfAEi9PrORdAWNPGDfghn?usp=sharing
  GitHub Repo: https://github.com/Kamal362/VFG-Player-Verified.git


Problems with OBS
  Not able to play recorded video directly 
  Different versions of goggles needs different scenes set 
  Does not automatically detect goggles (needs linking)
  Too bulky - executable file is about 1.79GB to install
  Completely depends on the vestibular first template
  Complexity to setting custom resolution ( individual frames needed to be set)
  Out source

Alternative - VFG Player
  Ability to automatically detect connected goggles irrespective of it version (Insight, Pro or Pro+)
  Can play the recorded video
  No need for camera relinking 
  Light-weight executable file 
  Apply selected resolution to all camera feeds at once.
  Simple UI, e.g easy to locate recordings, change video in any format, select different resolution 
  In house
  Compactible with different OS


Architecture 

  Goggles  -------> I/O -------> VFG Player -------> recordings

Complex Architectural Overview - Draw.io
  View the full design here: https://drive.google.com/file/d/1uGuZSzudM6_Ksj4gCXbz6_cILQEFZxYV/view?usp=sharing
  Editable Version

Security
  VFG player is offline
  Does not depend on the remote server or open any port.
  No database is incorporated 


Version 2.0  - Download here



Reviews - Dec 14, 2026
  Add a configuration file to store all the user settings - json file 
  Map the Left camera feed area to Right Eye and vice versa
  Categorize all the configurations under settings and make a drop down to list all- Left Eye, Right Eye, Resolutions, Format, save path, etc.
  Eye zoom to the bottom of the camera feed area. 
  Ability to re-center the eye
  Remove/Freeze the eye split section 
  Map 1,2,and 3 to show only right eye, left eye and 3 both cameras respectively.
  Disabled the highlighting of the file 
  Add different themes to fit different users - dark, day and system mode 
  File name prefix - e.g Dr. Ben, PTA Richard or any name set by the user 
  Full screen play mode 


Version 2.6 - Download Here


Reviews (To Do’s) - Dec 9, 2026
  David
    Video speed manipulations 
    Scenes target point functionality to help eye centering - ( + ) button in the middle of the camera feeds 
    investigate desktop scaling with respect to our player
    Separate the file saving path from settings - Patrick says no to this 

  Allie
    Add our contacts info - email and phone 
    Stop them from browser zooming 

  Patrick
    webcam and audio recording must be allowed by default after a user has already granted permissions. Hint: you can store those permission values to our json files 
    Adding labels to the bottom of the recorded - left eye, and right eye
    Scene based recording. E.g  if user is on any scene (left eye or right eye, or both) 
    Remove the term “feed” from the label “Right Eye Feed” or “Left Eye Feed” and move the labels to the bottom
    The path in the json file should be the full path of the file name 
    Save cameras setting and automatically find and apply json settings any  time user runs our application
    Show full video path and rename the “save path” to “browse…” in our “save path” setting
    In Replay, the default should not be autoplay. Allow users to click on play before playing, you can make the autoplay checkbox.
    Add  “Contact Us” near the “help” support@vestibularfirst.com, +1 (215) 667-8990 “
    Video speed manipulations - play fast, slow, skip and other speed functionalities
    Scenes target point functionality to help eye centering, make it a little + showing the target point, it should be a checkbox for that functionality in settings 

Completed 
  Almost all the list has successfully been incorporated (version 2.9)

Discovery
  Working very well with no permissions requirements after refreshing the file on Firefox.
  Chrome and MS Edge handle their permissions quite differently - wasn’t able to bypass with our current standard (no server needed)

New review with Patrick - 12/23/2026 (version 2.9)
  Add rooms views (4 - 7 camera rooms)
  Add full screen mode at the camera view section
  Accepted to host the file so that, the browser permission may be stored in the server 
  catch to prevent (refreshing and replugging repetitions)
  Good luck!

Latest version 2.9.1 Functionalities - Completed

Download Version 2.9.1 VFG Player Here

  Camera Management
    Automatic camera detection and assignment.
    Manual selection of left eye, right eye, and room cameras.
    Swap left and right eye camera assignments.
    Camera rescanning and automatic reconnection where permissions allow.
    Remembering previously selected camera devices.
  Live Camera Views
    Six camera viewing modes with keyboard shortcuts:
      1: Right Eye
      2: Left Eye
      3: Room Camera
      4: Left Eye + Room
      5: Right Eye + Room
      6: All Cameras
    Draggable room camera overlay with minimize and restore controls.
    Adjustable eye zoom and camera image positioning.
    Reset zoom and re-center eye images.
    Optional eye-centering target.
    Fullscreen live camera viewing.
  Video Recording
    Scene-based recording of the selected camera view.
    Real-time recording of zoom, positioning, and room camera overlay changes.
    Adjustable recording resolution.
    Multiple video format options, subject to browser support.
    Optional microphone audio recording.
    Custom recording filenames and save locations.
    Automatic saving to the selected folder or browser downloads.
  Video Replay
    Built-in video playback and recording library.
    Play, pause, stop, and timeline seeking.
    Adjustable playback speed from 0.25× to 2×.
    Autoplay control.
    Volume adjustment and mute functionality.
    Adjustable video display size and fullscreen playback.
    Import previously recorded videos.
    Scan selected folders for recordings.
    Thumbnail and list viewing modes.
    Download individual recordings.
  Settings Management
    Automatic saving of user preferences.
    Automatic settings restoration where browser permissions allow.
    JSON settings export and import.
    Light, dark, and system-default themes.
  General Features
    Standalone browser-based application requiring no additional software installation or backend server.
    Responsive user interface.
    Interactive first-time user tutorial.
    Camera connection and recording status notifications.
    Integrated technical support contact information.
  
  
Experimenting Restrictions Bypass version for all browsers
  Functionalities 
  Custom settings backup folder selection.
  Portable HTML export with embedded settings for cross-browser transfer.
  Download the player

My next version - 3.0 with Eye-Tracking Functionality
Add a custom eye (pupil) tracking plugin
Map pupil movement in live chart
Include functionality to track recorded and live videos
Ability to download the chart in js(browser view), and csv format



Overview 
VFG Player uses OpenCV.js 4.11.0 and a custom pupil detector called detectPupil to track pupils in infrared video. The plugin also compares iris texture across frames to estimate clockwise and counterclockwise eye rotation, all offline in the browser for live and recorded video. 

          

Timeline 
Complete the test model before next year

Completed The Test Mode - Dec 23, 2026
Download Here

Major elements track after reviewing the test app with Patrick
Involuntary eye movement
Videonystagmography (VNG) report 
Signed up for the course


Course materials 
https://education.vestibularfirst.com/



