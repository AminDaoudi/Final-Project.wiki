# Configuring DNS in Server Manager

Now that we have a domain, all joined systems should have a corresponding forward lookup zone. We can also add non domain systems so that they can resolve and a reverse lookup zone. 

Adding a reverse lookup zone:
 * Open Server Manager and select DNS.
 * Right click on a domain controller to and select DNS Manager
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/eac77a50-6ea6-421a-b670-bf4a5ed1e978)

 * Add a reverse lookup zone by going to Action and then add zone
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/0e0602e9-cf4e-40ef-b572-81d625f4b7a6)

 * Enter your network ID and create the zone
![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/d92072e3-6733-48a4-8e02-c0adf5a5e961)

**Forward Lookup Zones:**

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/8a195882-9bfd-476f-80e4-d435900f02e2)

**Reverse Lookup Zones**

![image](https://github.com/AminDaoudi/Final-Project/assets/89942514/45cc5c0d-09a4-4638-8127-2ceba38f4415)




> If the reverse zone is not populating with entries, go back to forward zones and refresh the tab that says update associated PTR for each forward lookup zone.  
