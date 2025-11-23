echo "code code/add-microsoft-repo boolean true" | sudo debconf-set-selections

Run the following script to install the signing key:

Bash

sudo apt-get install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo install -D -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/microsoft.gpg
rm -f microsoft.gpg
Create a /etc/apt/sources.list.d/vscode.sources file with the following contents to add a reference to the upstream package repository:

Text

Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64,arm64,armhf
Signed-By: /usr/share/keyrings/microsoft.gpg
Lastly, update the package cache and install the package:

Bash

sudo apt install apt-transport-https
sudo apt update
sudo apt install code # or code-insiders