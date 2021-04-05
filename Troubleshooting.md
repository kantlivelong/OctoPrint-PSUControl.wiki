- **The power indicator is out of sync with the power supply state.**  
    There are a handful of factors that play into this when using *Internal* **[Sensing](https://github.com/kantlivelong/OctoPrint-PSUControl/wiki/Settings#sensing)**.  
Use *GPIO* or *System Command* **[Sensing](https://github.com/kantlivelong/OctoPrint-PSUControl/wiki/Settings#sensing)** for the best experience.
 
- **"No access to /dev/mem. Try running as root!"**  
    See [Access GPIO pins without root. No access to /dev/mem. Try running as root!](https://raspberrypi.stackexchange.com/questions/40105/access-gpio-pins-without-root-no-access-to-dev-mem-try-running-as-root)

- **Not installing / working on Raspberry Pi 64-bit distributions**  
    RPi.GPIO currently(04/05/21) does not support 64-bit installations and will fail during install.