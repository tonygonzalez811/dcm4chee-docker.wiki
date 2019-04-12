
It's a step-by-step guide to install the Ohif viewer

# Install requirements
* apt-get install nodejs-legacy
* apt-get install nodejs
* apt-get install mongodb
* apt-get install npm
* curl https://install.meteor.com/ | sh

# Download/Clone the OHIFViewer repo
* cd ~
* git clone https://github.com/tonygonzalez811/Viewers
* cd Viewers

# Prepare the MongoDB
* cd /
* mkdir /data
* cd data/
* mkdir db
* mongod &

# Install the OHIFViewer application
* cd /home/autana/Viewers/OHIFViewer/
* npm install --production
* export METEOR_PACKAGE_DIRS="/home/autana/Viewers/Packages/"
* export METEOR_SETTINGS=$(cat /home/autana/Viewers/config/dcm4cheeDIMSE.json)

# Run the OHIF Viewer or Lesion Tracker using the dcm4cheeDIMSE.json configuration file

````bash
cd OHIFViewer
PACKAGE_DIRS="../Packages" meteor --settings ../config/dcm4cheeDIMSE.json
````

# Web Service URLs from DCM4CHEE:
Original source here: https://github.com/dcm4che/dcm4chee-arc-light/wiki/Running-on-Docker#web-service-urls

> - Archive UI: <http://localhost:8080/dcm4chee-arc/ui2> - if secured, login with

>     Username | Password | Role
>     --- | --- | ---
>     `user` | `user` | `user`
>     `admin` | `admin` | `user` + `admin`
> - Keycloak Administration Console: <http://localhost:8080/auth>, login with Username: `admin`, Password: `admin`.
> - Wildfly Administration Console: <http://localhost:9990>, login with Username: `admin`, Password: `admin`.
> - Kibana UI: <http://localhost:5601>
> - DICOM QIDO-RS Base URL: <http://localhost:8080/dcm4chee-arc/aets/AUTANA/rs>
> - DICOM STOW-RS Base URL: <http://localhost:8080/dcm4chee-arc/aets/AUTANA/rs>
> - DICOM WADO-RS Base URL: <http://localhost:8080/dcm4chee-arc/aets/AUTANA/rs>
> - DICOM WADO-URI: <http://localhost:8080/dcm4chee-arc/aets/AUTANA/wado>