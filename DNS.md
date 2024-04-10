# Configuring DNS in Server Manager

Now that we have a domain, all joined systems should have a corresponding forward lookup zone. We can also add non domain systems so that they can resolve and a reverse lookup zone. 

Adding a reverse lookup zone:
 * Open Server Manager and select DNS.
 * Right click on a domain controller to and select DNS Manager
 * Add a reverse lookup zone by going to Action and then add zone
 * Enter your network ID and create the zone
> If the reverse zone is not populating with entries, go back to forward zones and refresh the tab that says update associated PTR for each forward lookup zone.  
