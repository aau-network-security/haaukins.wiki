The NTP is designed in a client-server architecture, and thereby requires no access to the actual hardware that it is running on. This also means that the client requires network access (typically through the internet) to the server on which the actual event is being run.

This guide will describe how to install the **client** on **your local machine**, in order for you to interact with the server and thereby manage events.

## 1) Download the latest version of the client
Navigate to [the releases page](https://github.com/aau-network-security/go-ntp/releases) and find the latest version of the NTP.
![How to find latest version of the NTP](https://i.imgur.com/Cjf6xU3.png)

You are presented with a lot of binaries, and you have to select the appropriate one for your operating system.

You find that by answering two questions:

What architecture does my operating system run?
- 32-bit: `ARCH = 386`
- 64-bit: `ARCH = amd64`

What is the name of my operating system?
- Mac OSX: `OS = darwin`
- Windows: `OS = windows`
- Linux: `OS = linux`

Then locate the file under the release with the name: `ntp-[OS]-[ARCH]` (e.g. `ntp-darwin-amd64` is the client for Mac OSX running 64-bit)

## 2) Install client on your system
The binary you downloaded is a statically linked binary, meaning every that it needs in order to make it run is contained inside of it. Now you have to read the individual guide for your personal operating system). The use of `$` denotes that the command is expected to be run in a shell (on Windows this is typically `Start -> Run -> cmd` or PowerShell).

### Linux and OSX
You now have to pick and choose whether you want to install the client globally on your system (the binary will be available to every user) or locally.

#### Globally
Navigate (in a terminal) to the folder in which you downloaded the client and perform: `$ mv ntp-[OS]-[ARCH] /usr/local/bin/ntp`.
After make sure you set the executable bit: `$ chmod +x /usr/local/bin/ntp`.
Now you should have the `ntp` command available, test it out by running `$ ntp`.
If that is not the case, check your environment variable `$PATH` and make sure use see `/usr/local/bin` in there, else make sure to add it in your `.bashrc` or `.bash_profile` or `.zshrc` (depending on your the shell you use).

#### Locally
Navigate to the folder in which you downloaded the client and perform: `$ mkdir -p ~/.local/bin && mv ntp-[OS]-[ARCH] ~/.local/bin/ntp`.
After make sure you set the executable bit: `$ chmod +x ~/.local/bin/ntp`
Now you should have the `ntp` command available, test it out by running `$ ntp`. If that is not the case, check your environment variable `$PATH` and make sure use see `$HOME/bin` or `~/bin` in there, else make sure to add it in your `.bashrc` or `.bash_profile` or `.zshrc` (depending on your the shell you use).
This can be done (but might not be needed) by: `$ echo 'PATH="$PATH:$HOME/.local/bin' >> ~/.profile`

#### Troubleshooting
If you are unable to move the binary, it is typically because you need super user rights, simple prepend the command with `sudo` and try again.

If you are confused about the command-line in general, please [see this guide](https://linuxjourney.com/lesson/the-shell).

### Windows

#### Globally
First navigate `C:\Program Files\` and create a new folder called `ntp`, then place the downloaded file in the newly created folder and rename it to `ntp.exe`.
You should now have the following folder structure `C:\Program Files\ntp\ntp.exe`.

#### Locally
Navigate to your home folder, e.g. `C:\Users\Emily`, create a folder called `ntp`, then place the downloaded file in the newly created folder and rename it to `ntp.exe`.
You should now have the following folder structure `C:\Users\Emily\ntp\ntp.exe`.

#### Rest of the installation (environment variables)

When this is done, the next thing is to add it to your `PATH`.
Unlike Linux/OSX, on Windows this is done best using the graphical interface.
To do this, first your need to open your `File Explorer`, and make sure you are under where all you disks are listed.

![Windows step 1](media/installation/win-step1.png)
![Windows step 2](media/installation/win-step2.png)

Now click on `Advanced system settings`.
![Windows step 3](media/installation/win-step3.png)

Now click on `Environment Variables`.
![Windows step 4](media/installation/win-step4.png)

Now you can should be presented with this screen.
![Windows step 5](media/installation/win-step5.png)

Now you can either chose to create a new `User variable` for your user, which should be done if you did the local install above, or you can chose to create a new `System variable` which should be done if you did the global install.

For the `User variable`, click `New` in the first box, then fill it with your information.
![Windows user step 1](media/installation/win-user-step1.png)
![Windows user step 2](media/installation/win-user-step2.png)

For the `System variable`, click `New` in the second box, then fill it as follows.
![Windows glob step 1](media/installation/win-glob-step1.png)
![Windows glob step 2](media/installation/win-glob-step2.png)

Now you can just open your `cmd` or `powershell`, type `ntp` and you should be all good to go!

## 3) Rounding off...
Now you have the command-line client of NTP installed and are ready to host your first event. However, in order to do that you need a user. How to become a user can be found in [this guide](https://github.com/aau-network-security/go-ntp/wiki/New-user).
