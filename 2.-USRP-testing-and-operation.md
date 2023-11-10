First, it is necessary to install the different libraries and dependencies that are required for the proper functioning of the network. 
```
sudo su  # Entrar en modo superusuario.         
apt-get install build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev git
```
On the other hand, we have the installation of the front-end drivers for RF, which are necessary when connecting the Universal Software Radio Peripheral (USRP). 
[Install UHD](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki/USRP-testing-and-operation#install-uhd)

Firstly, it is necessary to install UHD (USRP Hardware Driver), which is an open-source software that enables applications to seamlessly transition to other USRP (Software-Defined Radio) SDR platforms.
```
sudo su # Entrar en modo superusuario.
cd      # Ir a la carpeta raíz. 
apt-get install autoconf automake build-essential ccache cmake cpufrequtils doxygen ethtool g++ git inetutils-tools libboost-all-dev libncurses5 libncurses5-dev libusb-1.0-0 libusb-1.0-0-dev libusb-dev python3-dev python3-mako python3-numpy python3-requests python3-scipy python3-setuptools python3-ruamel.yaml 
```

Subsequently, it is necessary to download UHD, for which the git command is used as it allows cloning files from GitLab, GitHub, etc.
```
git clone https://github.com/EttusResearch/uhd.git  # Clonar UHD de github.
```
Once the UHD file is cloned, it is necessary to compile the driver using the cmake command.
```
cd uhd/host # Acceder a uhd/host.
mkdir build # Crear carpeta build.
cd build    # Acceder a la carpeta build.
cmake ..    # Compilar controlador.

make           # Compilación de archivos.
make test      # Realizar test
make install   # Inicio de instalación de uhd.
ldconfig       # Crea los vínculos y caché necesarios para las bibliotecas.
sudo /usr/local/lib/uhd/utils/uhd_images_downloader.py  # Instala las imágenes de UHD. 
sudo uhd_usrp_probe  # Prueba la conexión con la USRP.
```

***
|←|⌂|→|
| :---:         |     :---:      |          :---: |
| [→PREVIOUS PAGE←](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki)   | [→BACK TO HOME←](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki)     | [→NEXT PAGE←](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki)    |
***
