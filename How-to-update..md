##### This is a small guide for myself since I seem to forget how to update correctly.
> - 0 -> Test

Test if the Soundboard is working properly

> - 1 -> Make Changes.

There needs to be at least one commit to the repo before being able to update

> - 2 -> Update the AssemblyInfo.cs

The AssemblyInfo.cs file needs to be updated to match the future version.

> - 3 -> Build the Project in Release Mode.

Build in release mode

> - 4 -> Create a Release Branch in GitFlow.

This branch will be used to merge with the master.

> - 5 -> Upload a Zip containing the Soundboard Assembly.

A zip in a new Folder for the Correct version in the /public/versions/ folder

> - 6 -> Create Release Notes.

There need to be release notes which will be in HTML format these release notes will need to be placed into the folder with the corresponding version created a step 5.

> - 7 -> Update the UpdaterInfo.xml

This file is located in the /public/versions/ folder and needs to be updated to match .zip file committed in step 5.
Also, update the Version and the release notes path.

> - 8 -> Merge with the Master Branch

End the GitFlow release branch created at step 4.

Done.