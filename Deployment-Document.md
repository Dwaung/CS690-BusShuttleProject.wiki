**Deployment Document**
* This document describes how to install and run the Bus Shuttle application.

**Requirements**
* Operating System: Windows, macOS, or Linux.

* Runtime: .NET Runtime 8.0 or higher.

**Installation**
* Download the latest release zip file (e.g., BusShuttleProject.zip) from the [Releases](https://www.google.com/search?q=https://github.com/Dwaung/CS690-BusShuttleProject/releases) page.

* Extract the contents of the zip file to a folder of your choice.

* Ensure the passenger-data.txt file is present in the same folder as the executable.

**Running the Application**
* Open a terminal or command prompt.

* Navigate to the folder where you extracted the files.

* Run the application using the following command:

* `dotnet BusShuttle.dll`

**Troubleshooting**
* Missing passenger-data.txt: If the application fails to start, verify that the passenger-data.txt file was copied into the deployment folder.

* Runtime Error: Ensure you have the correct .NET Runtime installed by running `dotnet --list-runtimes` in your terminal.