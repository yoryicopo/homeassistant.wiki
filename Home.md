Welcome to the homeassistant wiki!

`sudo apt-get install python3 python3-venv python3-pip libffi-dev libssl-dev`
`sudo useradd -rm homeassistant -G dialout,gpio`
`cd /srv`
`sudo mkdir homeassistant`
`sudo chown homeassistant:homeassistant homeassistant`
`sudo -u homeassistant -H -s`
`cd homeassistant`
`python3 -m venv .`
`source bin/activate`
`python3 -m pip install wheel`
`pip3 install homeassistant`
`pip3 install  PyQRCode==1.2.1`
`pip3 install mutagen==1.42.0`
`pip3 install hass-nabucasa==0.12`
`pip3 install pychromecast==3.2.1 `
`pip3 install pyps4-homeassistant==0.7.3`
`hass`