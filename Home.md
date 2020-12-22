# Welcome to the STARTEC REGISTRO WIKI

<insert logo here>

## What is STARTEC REGISTRO

Startec REGISTRO is an easy-access open-source system for COVID-19 contact tracing for small and medium-sized establishments and organizations. Our system is dedicated to collecting data for contact tracers.

## Table of Contents
<insert links later when page created>

* The STARTEC REGISTRO System
  * [How does it work?](https://github.com/startec-official/registro-raspi-scanner/wiki#how-does-it-work)
  * [Where can I get it?](https://github.com/startec-official/registro-raspi-scanner/wiki#where-can-i-get-it)
  * [How do we use it?](https://github.com/startec-official/registro-raspi-scanner/wiki#how-do-we-use-it)
  * [Can I run it on my phone?](https://github.com/startec-official/registro-raspi-scanner/wiki#can-i-run-it-on-my-phone)
  * [How do we get the data?](https://github.com/startec-official/registro-raspi-scanner/wiki#how-do-we-get-the-data)
  * [What makes REGISTRO different?](https://github.com/startec-official/registro-raspi-scanner/wiki#what-makes-it-different)
* [Installation](https://github.com/startec-official/registro-raspi-scanner/wiki/Installation#installing-the-system)
  * [Full Guide](https://hackaday.io/project/176352/instructions)
  * [Quick Install](https://github.com/startec-official/registro-raspi-scanner/wiki/Installation#quick-install)
* [System Implementation](https://github.com/startec-official/registro-raspi-scanner/wiki/System-Implementation)
* Development
  * [Server Development](https://github.com/startec-official/registro-raspi-server#development)
  * [Scanner Development](https://github.com/startec-official/registro-raspi-scanner#development)
  * [PWA Development](https://github.com/startec-official/registro-pwa#development)
* [Social Links and Updates](https://github.com/startec-official/registro-raspi-scanner/wiki#social-links-and-updates)

## How does it Work?

The system works by requiring customers of these establishments to generate a QR code containing their contact information through a lightweight cross-platform downloadable mobile application (a.k.a Progressive Web App). They are then asked to present QR code to be scanned at a kiosk for storage in a database before being allowed to enter.
Customers who do not own a phone can be asked to borrow a mobile device for registration and have their ID instantly printed.

In effect, there are two components to this device:
1. The **[QR Code Generator Web App](https://startec-official.github.io/registro-pwa)** for customers to generate the QR Code
2. The **Device Kiosk**, for scanning and storing the information. This one also contains some useful tools for handling data.
3. A **Printer** (*optional*) for automatically printing an QR ID from the QR code. You can learn about this feature [here](*).

## Where can I get it?
### Make your Own Device
Our system is completely Open Source!! You can make your own right now. Please see our project page on [Hackaday](https://hackaday.io/project/176352/instructions) for the details.

### Purchase Options
We are currently working on a plug-and-play SD card for the device. This SD card will include the Raspberry Pi image (basically all of the software) ready for use once you put it in your Raspberry Pi.

This image will be available for download in the near future.

We are also thinking of provisioning kits for buyers who want the same parts we use. Stay tuned for when that can become available!

## How do we use it?
### If you're a customer
1. Use/Download the [REGISTRO Web App](https://startec-official.github.io/registro-pwa) on your smartphone to generate your QR (you will be automatically brought to your QR code after registration). *Note:* Some features may need you to update your browser to be able to use it. So far we recommend using the following browsers:
  * Google Chrome
  * Samsung Internet
2. If you're already registered, click `Continue` and open the app and click on your name in the users page. After that, tap `Use`
3. Go to the Kiosk operator to have your data scanned
4. You will then be asked to verify the info in the screen
5. If correct, the kiosk operator will confirm and you can now enter

### If you're the Kiosk Operator
Be sure to have a functional Device Kiosk. If you don't have one yet, you can [create your own](https://hackaday.io/project/176352/instructions). 

A device needs a key before you can use it. Check [this page](https://github.com/startec-official/registro-raspi-scanner/wiki/System-Implementation#if-you-are-part-of-a-system) for all the info and an explanation about the keys.

When you're ready to go, be guided by the following:

1. Ask customers to wait in a queue. Be sure to implement [social distancing](https://www.who.int/emergencies/diseases/novel-coronavirus-2019/advice-for-public) if possible.
2. Ask your customers to present a QR code. This can be from an app or printed. Please Note that screenshots and photos of the code may also work.
3. Check the screen to see if the system says its ready for the next customer. Check if the center box is highlighted. If it is not, what you can do depends on your type of device:
  * if using a no-touch display with [custom buttons](#), press the focus button
  * if using a no-touch display without button, you can connect a mouse and click on it
  * if you are using a touch display, tap on the box.
4. Scan the customer's code with the QR Code scanner. Target on the QR code and click. If successful, you should see text filling up the box. Wait for this to finish.
5. Once scan is finished, you will be changed to a verify info page. Ask the customer to verify his/her info, and check if the info could be accurate and precise (as opposed to possible gag inputs or practical jokes).
6. If ready to proceed, click on the green button. It should then show a screen to allow the customer to enter. Press the golden button to get ready for the next customer.

Having problems? Check the [Common Issues](#) page for a possible solution.
<Create Common Issues Page>
### If you're System Administrator
Refer to the [Key Distribution Page](https://github.com/startec-official/registro-raspi-scanner/wiki/System-Implementation#first-things-first) for all the information

## Can I run it on my phone?

Yes! The QR generator app was designed cross-platform mobile first! Our app is something called a PWA. Its a fast lightweight cross-platform web application.

Despite its amazing promise however, it's relatively new and will require relatively new browsers on mobile devices. To make use of all features, please ensure you update your browser to the latest version. After updating though, you won't need to worry about storage. You'll even be able to install the app so you it can work without internet (and yes, in full offline mode).

The following browsers are known to have almost full support for our app:
* Google Chrome
* Samsung Internet
* Safari

This app makes use of the following additional features:
* IndexedDB
* PWA A2HS

To check if your browser meets all the requirements, you can use this [tool](caniuse.com) and type in the above two items.

**TIP:** You get a person's version of the app when they send you an app. *wink*

## How do we get the data?
You will need a [private key](https://github.com/startec-official/registro-raspi-scanner/wiki/System-Implementation#key-designations) that corresponds to your [system implementation](https://github.com/startec-official/registro-raspi-scanner/wiki/System-Implementation#if-you-are-part-of-a-system). Once you have the key you will need to personally go the facility hosting the device. 

Once you're there, you can do two things:

### Copy from the Device itself
1. Plug in a flash drive with the key, a keyboard and a mouse will also be needed. Open the the STARTEC REGISTRO web page by typing `localhost` in the browser URL header. Click on the `Admin` link.
2. Under the `Download Data Section` click on the switch to download the decrypted data. You will see a button to upload the key.
3. After setting the key file location in the dialog, you can click on set key which will enable the download button.
4. You can click on this button to start decryption. Choose to save the file when the dialog appears.
5. Copy the file from the `Downloads` folder into your USB flash-drive and eject.

### Copy from a remote computer
1. Connect on the same network as your device
2. Go to `Admin` with the link and tap the 'Get IP Address' button under the Remote Access Section.
3. Enter that IP address on your browser URL header. You will be navigated to a similiar page on what you'd see on your device. Click on the `Admin` link.
4. You can then do the steps 2-4 from the previous section and retrieve your file.

## What makes it different?
### Qr Code Generation

* QR codes generated through the app are stored locally on the app to prevent repetitive form sign-ups.
* Allows for easy navigation to the code app. All QR Codes generated are unique.
* Customer information is encrypted first to prevent unsuspecting data leaks (i.e. unsolicited photos of the code)

### Customer Data Protection

* Customer data is encrypted in the database and can only be retrieved through authentication by a governing body or authority.
* Ensures data is only accessible for the exclusive use of contact tracing.

### An all-new Print Feature!
* Users will be able to connect their device to a printer and automatically print a QR ID with their details by a simple click of the scan button. This is for the benefit of those who don't have access to the Registro PWA.
* They will be asked to input their information either through an encoder or through a borrowed phone for their QR to be generated for printing. 

## Contributions
### Pull Requests
To better integrate contributors to our design process, we'd like to meet you first. Please feel free to drop us an email and we can set up a chat. Contact Us through [startec.innovations@gmail.com](mailto:startec.innovations@gmail.com)

### Forking the Repository
Since this project is under the BSD License, please feel free to fork the repository for your own development purposes. For full information, see the `LICENSE` file in any of our repos for Registro.

## Social Links and Updates

Check our [Hackaday Project Page](https://hackaday.io/project/176352-startec-registro) for more info about the STARTEC REGISTRO

Be sure to follow us on [Hackaday](https://hackaday.io/StartecInnovations) and [Facebook](https://www.facebook.com/startec.ideators) for important updates and more information.
