## **Use Ansible to install a yum package (nmap):**

Again, to talk about the inventory.txt file we created, it has all the boxes that are RHEL based systems under the [linux] tab. (the boxes highlighted): 

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/415a88a5-b54d-4c85-bd3a-128051d3d5d5)

And so in order to install nmap on these boxes using ansible, we edited the same .yml file (yumaptinstall.yml) and added more to the ansible script: 

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/ce5e6bef-4812-4d69-8fbc-76feef56c0a2)

So now when we run the ansible-playbook script, it should install the application (nmap) to the RHEL based systems. Here is what it looks like:

ANSIBLE PLAYBOOK SCRIPT: 
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/90f801c5-a8e9-4f81-bd0a-13d85dd33227)
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/29d611a9-b821-405f-a249-ff9a6ca96ae0)

In this image, it is showing that it skipped RHEL based systems to install Neofetch on Debian based systems and it skipped Debian based systems to install nmap on RHEL based systems. Very nice tool for installing packages on different systems in linux.