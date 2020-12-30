## Building LibVLC for UWP
This page will documentate the process of building your own LibVLC.UWP nuget package for Windows.

### Getting the Docker image up and running
First, make sure you have a PC or VM running Linux with about 10-20 GB free disk space.

Install [docker](https://docs.docker.com/engine/install/) for your distro using the instructions.
Next, pull the (at the time of writing) latest Debian image from Videolan, which includes the LLVM compiler:

`sudo docker image pull registry.videolan.org/vlc-debian-llvm-uwp:20201201150955`

This will take a while.
Now, create a new directory, note it's location and change ownership to the videolan docker user:

```
cd ~/
mkdir vlc-uwp-volume
sudo chown -R 499:499 vlc-uwp-volume
```
Start the container, bind the volume and exec into it:
```
sudo docker run -it -v /home/johannes/vlc-uwp-volume:/home/videolan/vlc-uwp-volume registry.videolan.org/vlc-debian-llvm-uwp:20201201150955 bash
```
Now you should be in the container at `/build` as the `videolan` user.

### Building LibVLC
Switch to home and checkout the vlc 3.0 maintenance repo:
```
cd ~/
git clone https://code.videolan.org/videolan/vlc-3.0.git
cd vlc-3.0
```
//TODO: build instructions, nuget packaging