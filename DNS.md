# Configuring DNS in Server Manager

Now that we have a domain, all joined systems should have a corresponding forward lookup zone. We can also add non domain systems so that they can resolve and a reverse lookup zone. 

Adding a reverse lookup zone:
 * Open Server Manager and select DNS.
 * Right click on a domain controller to and select DNS Manager
![[Pasted image 20240427173712.png]]
 * Add a reverse lookup zone by going to Action and then add zone
![[Pasted image 20240427173940.png]]
 * Enter your network ID and create the zone
![[Pasted image 20240427174027.png]]

**Forward Lookup Zones:**

![[Pasted image 20240427173413.png]]

**Reverse Lookup Zones**

![[Pasted image 20240427173520.png]]




> If the reverse zone is not populating with entries, go back to forward zones and refresh the tab that says update associated PTR for each forward lookup zone.  
