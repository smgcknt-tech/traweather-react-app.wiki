# What is linux
* descendant of unix, born back in 70s
* gives user faster and more functionality than GUI
* Linux itself is kernel. It is typically referred to as distribution

# File system
| directory |role|
|----|----|
|/bin|Contains binaries or executables essential to the entire OS. you can run these binaries from command line |
|/sbin|Contains system binaries that should only be executed by the root user |
|/lib|Contains libraries shared by binaries |
|/usr|Contains non-essential binaries that is intended for end-user|
|/local|Contains any binaries that you compile manually to provide a safe place that won't conflict with any software installed by a system package manager|
|/etc|Contains editable text configuration to customize behevior of the software on your system|
|/home|Contains folder named after each user registered on the system. You need to be logged in as that user or root user to modify it|
|/boot|Contains files needed to boot the system like the linux kernel|
|/dev|You can interface with hardware or drivers and creates disk partition|
|/op|You can interact with optional or add-on software|
|/var|Contains variable files that will change as OS is being used eg. log and cache files|
|/temp|Contains temporary files that won't be persisted between reboots|
|/proc|Contains illusionary file system that doesn't exist on the disk but is created in memory by linux kernel to keep track of running processes|


* All binaries get mapped together with the path environment variable



# Jargon
| Jargon |meaning|
|----|----|
|Karnel|The part of an os that facilitates better hardware and software|
|Distiribution|Linux karnel bundled with other packages to form an operating system|
|Shell|Computer interface to OS. shell expose os's services to human user or programs. shell takes those commands and give them to OS to perform|
|terminal|A program hat runs a shell|
|bash|the most famous shell. |
|root directory|the starting point for the file system|
|home directory|/home contains a folder for each user|

# Commands
| command ||
|----|----|
|whoami|Print the user name associated with the current effective user ID. |
|man|the system's manual pager.|
|clear|clears  your  screen if this is possible.|
|pwd|Print the full filename of the current working directory.|
|ls|List information about the FILEs |
|mkdir|Create the DIRECTORY(ies), if they do not already exist.|
|touch|Creates file|
|rmdir|Remove the DIRECTORY(ies), if they are empty.|