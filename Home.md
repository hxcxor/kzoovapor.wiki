**Presentation**:
Powerpoint Online - https://office.live.com/start/PowerPoint.aspx

User: CIS4700TEAM3@gmail.com
Pass: SepiaDocRea

# **Activity:**

**ListPageActivity** -- nav page;  

**JuiceListActivity** -- db displaying juices - listview?  

**PromotionsActivity** -- probably static promotions page  

**AdvancedUsersActivity** -- math backend based on user input  

**MoneySaverActivity** -- math backend based on user input  

**LocationsActivity** -- grab user location -- display distance to hardcoded kvs locations?  

**WhatDidIGetActivity** -- sharedpref's storing previous purchases
		       array to store previous order items
		       populate listview using array/arrayadapter  

**JuiceDetailsActivity** -- displays juice details
			implements previous order button
			prompt for qty, calendarview for date

**InformationActivity** (webview) -- displays KVS.com about us page  

**JuiceTourActivity** (webview) -- displays kvs.com leaderboards  

# Layout:  

**activity_listpage** -- linear layout w nested imageview + buttons?
                         create styles for buttons

**activity_juicelist** -- listview  

**activity_promotions** -- static imageviews  

**activity_advancedusers** -- linear layout w imgview, nested gridlayout?, 
			  button, edittext display  

**activity_moneysaver** -- linear layout w imgview, nested gridlayout?, edittexts
		       to grab user input, display results  

**activity_locations** -- linearlayout w nested gridlayout
		      edittexts to pull input, display results  

**activity_whatdidiget** -- listview that populates from previous orders
			