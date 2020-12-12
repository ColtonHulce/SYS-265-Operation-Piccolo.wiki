1. for Background image: store jpg image in a location accessible to computers with no login needed. Create a gpo called background in piccoloUsers. Set User Configuration> policies> Administrative Templates> Desktop> Desktop> Desktop Wallpaper. Set the Wallpaper path to the networkshare. 

https://www.youtube.com/watch?v=by_2MRJUYIU&ab_channel=ItSystem


2. For making roaming user profiles on the DFS share: Computer Configuration> Policies> Administrative templates> System> User Profiles> Set roaming profile path for all users logging onto this computer. Set the path to: \\piccolo.local\Users\%USERNAME%