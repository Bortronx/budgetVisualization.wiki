1.Download and Install .NET Core 3.1 Runtime x64
https://dotnet.microsoft.com/download

2.Download Visual Studio 2019 Community
https://visualstudio.microsoft.com/vs/community/

3.In the installer select the following:
- ASP.NET web development
- .NET Core crossplatform development

4. Make sure to have a github account
Using git clone the project template from here:
https://github.com/Bortronx/budgetVisualization

5.Make Changes

6. Test Changes In release mode.
	- Visual Studio Change Solution Configuration to Release
	- Make sure to clean cache on the browser

7. Publish
	- Build > Publish
	- Select Folder (Set a location)
	- Publish
	- Go to the publish directory
	
8. Firebase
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