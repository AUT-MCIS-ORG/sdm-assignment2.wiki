As Jim requested, everyone has one virtual machine image installed on our personal laptop. 
#1, How to access internet from inside the virtual machine?
##1.1 Create a new Host-Only Network
This could be easily implemented by 'adding a new virtual network card to the virtual machine with type Host-only". Virtualbox -> Preferences -> Network -> Host-only Networks -> Click + button

![](https://github.com/AUT-MCIS-ORG/public/blob/master/virtualbox.preferences.png)

##1.2 Add and Enable a new Network Card onto your virtual machine of Host-Only type
Right click the virtual machine -> Settings -> Network -> Click Adapther2 or 3 or 4
![](https://github.com/AUT-MCIS-ORG/public/blob/master/machine.network.setting.png)