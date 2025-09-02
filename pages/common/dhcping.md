# dhcping

> Send a DHCP request to the DHCP server to see if it's up and running.
> More information: <https://linux.die.net/man/8/dhcping>.

- Check if the DHCP server at `server_ip` is operational:

`sudo dhcping -c {{client_ip}} -s {{server_ip}} -h "{{client_mac}}"`
