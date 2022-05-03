## Description

This will check and install the following packages if not already installed:

* [jq](https://stedolan.github.io/jq/download/) - jq is a lightweight and flexible command-line JSON processor.
* [git](https://git-scm.com/) - Git is a free and open source distributed version control system
* [curl](https://curl.se/download.html) - A client-side URL transfer library
* [wget](https://www.gnu.org/software/wget/) - A free software package for retrieving files using HTTP, HTTPS and FTP
* [zip](https://linux.die.net/man/1/zip) - Zip is a compression and file packaging utility
* [7zip](https://7zip.info/linux/) - With the specialized 7z archive format, the 7-Zip archives high speed and high compression rate for even the big files.
* [rar](https://pkgs.org/download/rar) - Another compression utility
* [gzip](https://pkgs.org/download/gzip) - Another great compression utility

as well as the EB3 system. The installation location will default to the ~/.local/bin/

## To install
```shell
git clone https://github.com/girls-whocode/eb3.git
cd eb3
./install.sh # sudo will be required to install the dependancy files and update the package list
# close and reopen terminal
```