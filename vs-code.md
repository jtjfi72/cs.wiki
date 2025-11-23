echo "code code/add-microsoft-repo boolean true" | sudo debconf-set-selections<br/>
<br/>
Run the following script to install the signing key:<br/>
<br/>
Bash<br/>
<br/>
sudo apt-get install wget gpg <br/>
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg <br/>
sudo install -D -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/microsoft.gpg <br/>
rm -f microsoft.gpg <br/>
<br/>
Create a /etc/apt/sources.list.d/vscode.sources file with the following contents to add a reference to the upstream package repository:<br/>
<br/>
Text<br/>
<br/>
Types: deb<br/>
URIs: https://packages.microsoft.com/repos/code<br/>
Suites: stable<br/>
Components: main<br/>
Architectures: amd64,arm64,armhf<br/>
Signed-By: /usr/share/keyrings/microsoft.gpg<br/>
<br/>
Lastly, update the package cache and install the package:<br/>
<br/>
Bash<br/>
<br/>
sudo apt install apt-transport-https<br/>
sudo apt update<br/>
sudo apt install code # or code-insiders<br/>

[Lähde](https://code.visualstudio.com/docs/setup/linux)