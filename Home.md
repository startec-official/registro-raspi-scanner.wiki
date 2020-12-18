# Welcome to the STARTEC REGISTRO WIKI

<insert logo here>

## What is STARTEC REGISTRO

Startec REGISTRO is an easy-access open-source system for COVID-19 contact tracing for small and medium-sized establishments and organizations.

## Table of Contents
<insert links later when page created>

* The STARTEC REGISTRO System
  * [How does it work?](#)
  * [How do we use it?](#)
  * [What makes it different?](#)
* [Installation](#)
  * [Full Guide](https://hackaday.io/project/176352/instructions)
  * [Quick Install](#)
* Components and Development
  * [Server Development](https://github.com/startec-official/registro-raspi-server#development)
  * [Scanner Development](https://github.com/startec-official/registro-raspi-scanner#development)
  * [PWA Development](https://github.com/startec-official/registro-pwa#development)
* Social Links and Updates

## How does it Work?

The system works by requiring customers of these establishments to generate a QR code containing their contact information through a lightweight cross-platform downloadable mobile application (a.k.a Progressive Web App). They are then asked to present QR code to be scanned at a kiosk for storage in a database before being allowed to enter.

## How do we use it?
### If you're a customer
1. Use/Download the [REGISTRO Web App](https://startec-official.github.io/registro-pwa) to generate your QR (you will be automatically brought to your QR code after registration)
2. If you're already registered, click `Continue` and open the app and click on your name in the users page. After that, tap `Use`
3. Go to the Kiosk operator to have your data scanned
4. You will then be asked to verify the info in the screen
5. If correct, the kiosk operator will confirm and you can now enter

### If you're the Kiosk Operator
Be sure to have a functional Device Kiosk. If you don't have one yet, you can [create your own](https://hackaday.io/project/176352/instructions). 

A device needs a key before you can use it. Check [this page](#) for all the info and an explanation about the keys.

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
Refer to the [License Distribution Page](#) for all the information
<Create License Distribution Page>
## What makes it different?
### Qr Code Generation

* QR codes generated through the app are stored locally on the app to prevent repetitive form sign-ups.
* Allows for easy navigation to the code app. All QR Codes generated are unique.
* Customer information is encrypted first to prevent unsuspecting data leaks (i.e. unsolicited photos of the code)

### Customer Data Protection

* Customer data is encrypted in the database and can only be retrieved through authentication by a governing body or authority.
* Ensures data is only accessible for the exclusive use of contact tracing.

## Social Links and Updates

Check our [Hackaday Project Page](https://hackaday.io/project/176352-startec-registro) for more info about the STARTEC REGISTRO

Be sure to follow us on [Hackaday](https://hackaday.io/StartecInnovations) and [Facebook](https://www.facebook.com/startec.ideators) for important updates and more information.
