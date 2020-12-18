this page contains everything you need to know to implement a REGISTRO system!

# First things First

Make sure you have the following ready:
1. **A device Kiosk with installed software.** If you don't have one yet, you can see our a [section in our main page](https://github.com/startec-official/registro-raspi-scanner/wiki#where-can-i-get-it) about how to get one.
2. **A Smartphone** with decent internet connection. The connection is for updating your browser or downloading a recommended one just in case.
3. **A Working Updated Browser.** We recommend using Chrome or Samsung Internet since it's already widely available. Unfortunately, Opera, Brave, and other light browsers don't support some of the features of our app.

# Getting Started

## What is RSA
Our system uses the RSA encryption scheme to encrypt your data. What is RSA you might ask?

In a very basic (and over-simplified) way of putting it, RSA is an encryption scheme requiring two keys: 
* the **public key**, is released to the devices and is used to encrypt the data
* the **private key** is used to decrypt the data.

If you want to learn more about RSA, there's a great video you can check out [here](https://www.youtube.com/watch?v=wXB-V_Keiu8).

## Key Designations
Since the keys come in pairs, you can only decrypt data with the private key that corresponds to the public key used to encrypt the data.

Think of it as many padlocks with one shiny key. Anyone with a padlock can lock a gate, but only people with the key can unlock them. Likewise, Kiosks encrypt the data using the public key (the padlock in this case), but only users with access to the private key (the shiny key) can decrypt the data and retrieve it in its usable form.

## A Typical Registro System

In a typical Registro system, the administrator (or system implementer) generates a key pair. He/she keeps the private key while all the devices that will save the data will keep the public key. A 'System' involves many devices with one public key that encrypts and saves data generated from customer QR codes, and an administrator with the private key to decrypt all of the saved data when needed.

That's basically it. Note that a device can only belong to one system because it can only hold one public key.

## If you are part of a System
If you are part of a system, let's say for example that your LGU implements this system, ask for a copy of the public key. The public key is a file named `public.pem`*. In your device (or all of your devices), copy-paste it inside the `keys` folder of the folder containing your server files. This is typically in `~/server/registro-raspi-server`. Once its there, you can now run your server and start using the device!

**Note: ** If they gave you a key with a different filename, simply rename this file to `public` so the file inside your `keys` folder is `public.pem`. The file is in PEM format. If it has a different file extension, it's most likely the wrong file!

### Generating a Key Pair
To generate a key pair, go to the admin page on your device by clicking on the `Admin` link in the home screen. Once there, scroll down and press the button that says generate key and wait until the loading is over. you can find the new keys inside the `keys` folder  (`new_keys` is for the second time someone generates a key. Use the one inside `keys`) inside the server folder. For a typical installation, the server folder is `~/server/registro-raspi-server`.

## Testing your New Device

To test your device, open a terminal (the black and blue icon on the taskbar above), and type and enter each line of the following:
```bash
cd ~/server/registro-raspi-server
npm install
npm start
```
**NOTE:** if you have the server in a different location, replace the first line with `cd ~/<your-server-location>`

Afterwards, open your browser and go `http://localhost`. Connect your scanner to any USB port on the device.

Go to your phone and visit this website: http://startec-official.github.io/registro-pwa. Continue from there to generate your QR code.

Make sure the box is highlighted on your device. If not, click/tap on it.

Aim the scanner and press the button. You should see the box filling up with letters.

On the next screen, verify the info and press `Correct`. If it shows you can proceed, you're device is now running!!

## Caring for your Keys
To maximize the security of your system we recommend you do the following:
1. move the private key (`private.pem` file) to a secure location IMMEDIATELY. Delete the copy you have in your device.
2. Be sure to make back-ups of the private key. Once you lose it, **YOU CAN NO LONGER DECRYPT YOUR DATA**.
3. Use Secure Passwords. Both the public key and private key are files that can be accessed by anyone who can open your computer. Make sure to use secure passwords everywhere. Different passwords for different things (e.g. mySQL, PHPMYADMIN, Raspberry Pi Login) is *strongly encouraged*. Do not store passwords with a refrigerator magnet or on a sticky note, if you know what I mean.
4. **DO NOT FORWARD YOUR PORTS!!!** As tempting as it is for remote access, you are putting your customer's data at **EXTREME RISK** in doing so.
5. If using a USB flash-drive to retrieve your data, make sure it doesn't have *ANY viruses or malware*. Make sure your computer doesn't have one too.