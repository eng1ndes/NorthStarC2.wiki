NorthStar Stager is a .NET application that connects to the NorthStar C2 server through HTTP / HTTPS requests.
<br>
It receives commands from the server through XOR encrypted connection and sends the output of the commands to the server via HTTP POST request. See [list of commands](https://github.com/EnginDemirbilek/NorthStarC2/wiki/NorthStar-Stager-%7C-Commands#available-commands).
<br>
<br>
NorthStar Stager can be found [here](https://github.com/EnginDemirbilek/NorthStarC2/tree/master/NorthstarStager)
<br>
<br>
To get started, simply edit the "mainuri" variable from the **Program.cs** main function to your NorthStar C2 server so the stager initiates the connection once executed.
<br>
<br>
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/programcs.PNG">
<br>
<br>
Please make sure to specify full path, like **http://192.168.0.10/**. Dont forget to add "/" at the end of the uri!
<br>
<br>
Compile the code with MSBuild.exe, which can be found at C:\Windows\Microsoft.NET\Framework64\v4.0.30319>MSBuild.exe
<br>
<br>
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/compile1.png">
<br>
<br>
Once compiled, the executable file will be created under /bin/debug/ directory.
<br>
<br>
<img src="https://github.com/EnginDemirbilek/NorthStarC2/blob/master/wwiki/compile2.png">
<br>
<br>
After being executed,the stager will have a process name of **System Health Check**






# Available Commands
| Command | Description          | Value|
| ------------- |-------------| -----------|
| enablecmd      | Gives you a good old cmd.exe| n/a |
| disablecmd     | Exits cmd.exe and returns to stager session|   n/a |
| dir - ls | Lists directory |    n/a |
| cd | Changes directory |    n/a |
| cat - type | Reads the contents of a file |    n/a |
| del - delete | Deletes a file |    n/a |
| ip | Shows network interfaces and configurations on the host|    n/a |
| ps | Shows running processes |    n/a |
| upload | Uploads a file to the victim machine |    n/a |
| download | Downloads a file from the victim machine |    n/a |
| uac | Attempts to privilege escalation by uac bypassing |    n/a |
| sam | Tries to dump SAM via reg save command|    n/a |
| wait | Sets a wait time before executing commands (seconds) |  1 - 5 |
| screenshot | Takes a screenshot | n/a |
| pers - persistence | Persistence via start-up folder | n/a |
| die | Terminates the process and deletes the stager .exe| n/a |


