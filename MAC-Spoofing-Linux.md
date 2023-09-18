## MAC Spoofing Linux

### General Help Page
`macchanger -h`

![image](https://github.com/benjamin-weatherill/NET-215/assets/36055231/814e8785-5798-4742-a856-f8ef0bb32368)

### Show the current MAC Address
`macchanger -s eth0`

![image](https://github.com/benjamin-weatherill/NET-215/assets/36055231/35777f10-b626-47c4-bdff-2e67337055e8)

### Spoofing the MAC
Here is a fake MAC address: `00:D0:F1:DE:FA:CE`

`sudo macchanger -m 00:D0:F1:DE:FA:CE eth0`

![image](https://github.com/benjamin-weatherill/NET-215/assets/36055231/832842e9-1d1b-42de-b73b-73d355825ca8)

Spoofed MAC Address in Wireshark: 
![image](https://github.com/benjamin-weatherill/NET-215/assets/36055231/5b2db0cb-4278-4541-a8fd-961bd60bc642)


