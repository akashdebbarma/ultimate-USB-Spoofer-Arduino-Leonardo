Arduino Leonardo Ultimate USB Spoofer (Interactive + Safe)


Hey everyone, I'm releasing a standalone Python script I put together to perfectly clone real mouse identities onto an Arduino Leonardo (ATmega32U4).

If you are using an Arduino for hardware aim assists or macros, Vanguard and other modern anticheats will easily flag the default Arduino VID/PID and USB descriptors. This script patches your Arduino core files automatically so your Leonardo enumerates exactly like your real gaming mouse.

Features:
Full Descriptor Cloning: Doesn't just spoof VID/PID. It accurately clones manufacturer/product strings, bcdUSB, bcdDevice, bMaxPower, and packet sizes so your Arduino looks legit under deep OS inspection.
Live Probing: Plug your real mouse into your PC, run the script, and select your mouse from a list to clone it instantly.
Safety Engine: Built-in protections prevent you from applying values that will brick the Leonardo's bootloader or cause USB Host Shield crashes.
Cross-Platform: Works out of the box on Windows, Linux, and macOS.

How to Use:
Make sure you have Python installed and the Arduino IDE installed.
Run the script from your terminal:
Code:
python arduino_spoof.py
Use your arrow keys to select "Create profile from connected device" (or choose a built-in safe profile like a generic Dell/Microsoft mouse).
Save the profile and select "Apply a profile" from the main menu.
Once patched, open your Arduino IDE. Go to Tools -> Board -> and select your new "Arduino Leonardo MOD 1 (...)" board.
Flash your regular mouse macro/aimbot sketch. Your Arduino is now completely disguised!

Disclaimer:
This tool modifies your Arduino core files (boards.txt and USBCore.cpp). It creates automatic backups (.spoof.bak), and you can restore them anytime using the script's "Restore" option. Use this at your own risk.
