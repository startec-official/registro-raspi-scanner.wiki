# Installing the System

This device has 2 components in order to function:
1. The QR Generator App (which the customer can access in this link: https://startec-official.github.io/registro-pwa). This requires no setup.
2. The Device Kiosk, which you'll need to get or build on your own. This component has two things that need to work together:
  * A local server
  * A local webpage

*Both of these will live inside the machine*

Installing the system means to do step number 2. Before you can get started, you'll need to gather some materials which you can find listed [here](https://hackaday.io/project/176352/components). After that, there are two sections telling you what to do next depending on your knowledge on bash or Raspberry Pi.

## Full Guide
This guide is for total beginners who know nothing about Raspberry Pi. To build the device from scratch, you can follow these [instructions](https://hackaday.io/project/176352/instructions)

## Quick Install
If you have experience with the Raspberry Pi or bash, you can skip the BS and follow these instructions on a **Raspbian Buster**:
1. As usual be sure to update the pi with `sudo apt update`
1. Install Apache2. The command is `sudo apt install apache2 -y`. Then install packages for PHP with `sudo apt install php libapache2-mod-php -y`.
2. Install mySQL. The command is `sudo apt install mariadb-server`. Be sure to secure your installation with `mysql_secure_installation`
3. Install Node.js. You can do so by first retrieving the install package via `wget https://nodejs.org/dist/v14.15.1/node-v14.15.1-linux-armv7l.tar.xz `. Extract the package with `tar -xvf node-v14.15.1-linux-armv7l.tar.xz`. Navigate into the folder and copy the content as `sudo` into `/usr/local`.
*Note:* you can test if its installed with `node -v`
3. Download the latest release from [here](https://github.com/startec-official/registro-raspi-scanner/releases) and copy the web page files as `sudo` into `/var/www/html` before restarting the apache2 service with `sudo service apache2 restart`.
4. clone this [repository](https://github.com/startec-official/registro-raspi-server.git) via `git clone https://github.com/startec-official/registro-raspi-server.git`. Navigate into the `registro-raspi-server` folder, install dependencies with `npm install`, and create an `.env` file inside the folder. It should have the following content:
```
HOST_NAME = 'localhost'
DB_USER = 'enter your mysql username'
password = 'enter your mysql here'
database = registro
PORT = 3000
APP_NAME = 'registro'
```
*Note: * Try to avoid using the `root` user whenever possible.

7. Afterwards, run `npm start` inside the `registro-raspi-server` folder to run the server. (You will have to do this every time device starts up if you don't know how to run it on startup)
8. Open the webpage at `http://localhost` with the Chromium Browser.
9. The system is now installed.

### Heads Up!
If this is the first time you're opening the device, chances are you won't have a key to use to encrypt the data you collect. This key is a MUST for otherwise the Kiosk code won't function. To learn how to get a key or generate one, refer to this [page](https://github.com/startec-official/registro-raspi-scanner/wiki/System-Implementation#if-you-are-part-of-a-system)

## Purchase Options
We're currently working on some purchase options to relieve you of the hassle. Expect to find plug-and-play SD cards for sale in the future.