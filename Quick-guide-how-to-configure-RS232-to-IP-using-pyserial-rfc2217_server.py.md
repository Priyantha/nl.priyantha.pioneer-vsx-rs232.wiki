Because we are using the RS232 port on our Pioneer receivers, instead of the Ethernet port or WiFi (which both are not present on my own ageing VSX-AX2AS-S), we need to bridge this serial-port communication to a Network reachable manner.
For this purpose I am using a very small and easy Python software created by the [pyserial project](/../../../../pyserial). This has to be running 24/7, or at least at the moments you would like to use your Pioneer receiver in combination with your Athom Homey.

You have to download the [rfc2217_server.py](/../../../../pyserial/pyserial/blob/master/examples/rfc2217_server.py/) file.
By clicking on the "Raw" button you can copy/paste everything to a file on your filesystem in my example I used the location "/usr/local/bin/rfc2217_server.py". After you have created that file you have to make in executable by issuing "chmod +x /usr/local/bin/rfc2217_server.py"

Before you are able to use the application you have to install some dependencies depending on your distribution:
* Debian/Ubuntu: "python-serial", "python3-serial"
* Fedora / RHEL / CentOS / EPEL: "pyserial"
* Arch Linux: "python-pyserial"
* Gentoo: "dev-python/pyserial"

To ensure the rfc2217_server will still be running when you close your SSH connection to your Linux(or other OS which runs Python?) we want to have it started by our INIT system.
In Ubuntu you can put in in /etc/rc.local

> python /usr/local/bin/rfc2217_server.py -p 23 -v /dev/ttyUSB0 >/var/log/pioneer_rs232.log 2>&1 &

As you may see does the above commmand the following:
* -p 23, ensures that it opens the standard Telnet port 23 for communication to the Pioneer receiver
* -v, gives us useful logging
* /dev/ttyUSB0 is the path to the USB-to-RS232 cable I am using, this could be for your situation another device so be aware of that!
* >/var/log/pioneer_rs232.log 2>&1 &, will ensure that all that useful logging will be sent to a file

Well that's it :) I think it is quite simple.