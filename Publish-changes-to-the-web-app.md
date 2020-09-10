

1. Test Changes In release mode.
	- Visual Studio Change Solution Configuration to Release
	- Make sure to clean cache on the browser

2. Publish
	- Build > Publish
	- Select Folder (Set a location)
	- Publish
	- Go to the publish directory
	
3. Firebase
	- Download the Console
	- Put credentials from firebase project
	- Type "cd" to know your current directory
	- Type "cd (put here path to folder where firebase will go)"
	- Type "firebase init"
	- Type "Yes"
	- Move down with the arrows to "Hosting" and hit spacebar
	- Press enter
	- Select "Use an existing project"
	- Select the target project
	- Give a name to your public directory
	- Type "Yes" when prompted configure as a single-app
	- Copy content in wwwroot from the published project to the firebase folder created
	-In the console Type "firebase deploy"