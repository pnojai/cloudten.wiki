# Virtual machine and operating system
- Download and install VirtualBox.
- Download Ubuntu Desktop ISO.
- Create new VM.
- Set shared clipboard to bidirectional.
- Set drag and drop to bidirectional.
- Allocate additional processors, at least two total.
- Allocate additional video memory, 64MB total.
- Add USB device.
- Set shared folder. Store data on host only.
- Set drive to Ubuntu ISO. Run VM and install OS.
- Remove Amazon package.
- Install VirtualBox Guest Additions. When you're running the VM, this is in the VirtualBox menus. You need this in order for the following to work: shared clipboard, shared folders, desktop auto-resize.

# Tools
## Git
- `apt install git`
- `git config --global user.name "Your GitHub user name"`
- `git config --global user.email "Your GitHub email address"`
- Optional editor change: It defaults to vi, if you can deal with that for commit messages from the command line. `git config --global core.editor emacs`

## GitKraken
- [GitKraken installation page](https://support.gitkraken.com/how-to-install/). You can try multiple Debian approaches for installing on Ubuntu. There are some troubleshooting tips if you encounter gotchas.

## R
- You need to know your version of Ubuntu.
  - `cat /etc/lsb-release`
  - `lsb_release -a`
  - I had Bionic Beaver when I set it up.
- Check CRAN for Ubuntu installation
- Add entry to /etc/apt/sources.list
  - `deb https://cloud.r-project.org/bin/linux/ubuntu bionic-cran35/`
- Add entry to /etc/apt/sources.list for Ubuntu backports
  - `deb http://mirror.cc.columbia.edu/pub/linux/ubuntu/archive/ bionic-backports main restricted universe`
- Import public key
  - `apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9`
  - Updating R packages won't work with the CRAN repository until you get this key.
- Install R
  - `apt-get update`
  - `apt-get install r-base`
  - `r-base-dev`
    - (Instructions say to install this in case you have to compile packages. However, upon installing, it said I already had the latest version.)
- Install RStudio.
- R packages. The RStudio default is to create a personal library. Let it.
