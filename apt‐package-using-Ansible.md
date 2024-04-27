## **Use Ansible to install an apt-package (neofetch):**

To do this, we first we created an inventory.txt files on mgmt02 that shows witch boxes are linux and witch boxes are windows. (highlighted debian based servers):  

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/7510794a-4afa-463d-83e0-d167f91ff138)


In order to install a package on debain based operating system, we created an .yml file called yumaptinstall.yml:
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/07e04fc9-2884-4559-b791-90b41c91cc93)

And in this file is our ansible command to download each application. In this example, on the hosts tabs it shows linux. This is making sure that it is installing neofetch on all the boxes listed under linux in the inventory.txt file that are debian based systems as I showed above. In this case mgmt01 and docker01 are the only debian based systems.

Then, in order for it to install on Debian based systems we had to add the following:
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/5a3f255d-b686-4eeb-adb8-d7f3fb621ba1)

When running the ansible playbook it should download in this case neofech for debian based systems.

Asnible Playbook Command: 
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/82600cad-71fe-48ae-a427-87495be11a41)

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/4215fd39-72ea-4025-942a-417344376026)

This image is showing Neofetch installed on debian based system. It skipped dhcp01, dhcp02 and util01 because they are not debain based systems. 
