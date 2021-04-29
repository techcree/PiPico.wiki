Welcome to the PiPico wiki!

Since April 2021, Chromebook users that operate at least version 91.0.4471.19 (beta) have also been able to program the Raspberry Pi Pico microcontroller via the Chromebook. A few more things are needed, however.

The chrome: // flgas "GPU support" must be switched off at this point. The Chrombook must support Linux (Crostini) and you need, for example, a Python IDE such as Thonny IDE in the latest version with the support of the Raspberry Pi Pico. 

A comprehensive description and instructions for setting up the Pico are easy to understand and detailed on the Foundation's website (https://www.raspberrypi.org/).

Of course, the Pico can also be programmed using other systems (operating systems) such as Windows or Mac or Linux. But the programming via a Chromebook (ChromeOS) and the Linux container is a specialty and a bit tricky, which is due to the architecture of the system and the high level of security.

Although the Pico has a built-in temperature sensor on the board, it does not have a time module, for example. In order to program time references, an RTC (Real Time Clock) module is required. Installing additional modules usually means that GPIO connections are occupied, which are then omitted for the implementation of projects. Often, modules also use the same GPIO connections and therefore cannot be combined with one another.

So that the Pico can still be reached after refueling with the * .uf2 file, e.g. in the case of Python, the USB port in the USB device management must be explicitly enabled in the Linux settings of the Chromebook. Only then can the Pico be reached via the IDE. There are also alternative options via Web REPL in the browser, but this is only of limited convenience.

The use of extensive libraries and extensions is also restricted with the Pico, for example in the case of Tkinter or extensions that are necessary for the use of Google APi. This currently limits the usability of the Picos, but it can be assumed that a lot will change here. Such solutions work with a Chromebook and a standard Python interpreter at least version Python 3.6 and higher without problems, so that a Chrombook is also well suited for other programming. You can also find detailed descriptions and many details about projects in my blog: https://skanta-blog.de/. By the way, you can also use Visual Studio Code and install the appropriate extensions for the Raspberry Pi Pico there.