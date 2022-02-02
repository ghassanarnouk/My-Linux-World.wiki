〽️ My Argon One M.2 Raspberry Pi Case related notes - written in markdown.

## Table of Contents

Section 1: [Installing Argon One Script](https://github.com/ghassanarnouk/My-Linux-World/wiki/Argon-One-M.2#section-1-installing-argon-one-scripts)\
Section 2: [Uninstall Argon One Script](https://github.com/ghassanarnouk/My-Linux-World/wiki/Argon-One-M.2#section-1-uninstall-argon-one-script)\
Section 3: [Customize Fan Settings](https://github.com/ghassanarnouk/My-Linux-World/wiki/Argon-One-M.2#section-2-customize-fan-settings)

## Section 1: Installing Argon One Scripts

If you wish to install the Argon One Scripts, perform the following command:

`curl https://download.argon40.com/argon1.sh | bash `

## Section 2: Uninstall Argon One Script

If you wish to change cases in the future, you’ll want to uninstall the Argon One Scripts before doing so.
If you installed the Argon One to Pi OS (32/64-bit), then you can simply double-click the icon on your Desktop.
Otherwise, you can issue the following command from a Terminal/PuTTY SSH Connection:

`argonone-uninstall`

## Section 3: Customize Fan Settings

If you wish to customize when the fans come on, you can modify your configuration using the following command:

`argonone-config`