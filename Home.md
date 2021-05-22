# Laboratorio 4: Docker y Gtest


## Requisitos del sistema
Ubuntu versión 20.04.2 LTS  
Docker version 20.10.2, build 20.10.2-0ubuntu1~20.04.2.8   

## Requisitos de la imagen de Docker
g++ 9.3.0  
CMake 3.16.3  
CGAL 5.2.1  
QT 5.12  
Gtest 1.10.0-2


## Instalación de requisitos
```
sudo apt install docker.io  
sudo apt install libgtest-dev
cd /usr/src/gtest
sudo cmake CMakeLists.txt
sudo make
```