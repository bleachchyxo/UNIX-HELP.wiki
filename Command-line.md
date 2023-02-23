# ifconfig

## Changing your MAC Address

In order to change your MAC address start by turning off the network interface

    ifconfig <network interface> down

Now set the new MAC address

    ifconfig wlan0 hw ether <new mac-address>

