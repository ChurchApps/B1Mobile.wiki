This roadmap is a starting point for defining direction.  It'll undoubtedly change and there will be smaller needs discovered along the way that aren't directly tied to this roadmap.

# 1.0 - Minimum Viable Product
The goal is to offer a very basic app for small churches that don't have anything yet.  This version is not very feature rich, but provides quick access to key content for members.

* Allow churches to register and admin the content within their app (via ChurchApps and B1Admin)
* Support the Bible, external url and page tab types.  The "external url" feature is a good stop-gap solution for giving, streaming, etc with this release.
* Add a church search screen (via AccessApi) to allow users to find their church without needing to log into the app.
* Remember their church selection after it's been made the first time.

# 1.1 - Integrate with other products

* Add a home page/brochure site for B1.church
* Add checkin page type to allow for self-checkin via the app.  This will largely be a copy/paste from the Chums Checkin app with modifications to default to the current family (requires login).
* Add stream page type that will point to the church's page on StreamingLive.church automatically.

# 1.2 - Online Giving

* Add the ability to give online via the app. 
* This will require updating Giving Api to accept popular gateways like Stripe and Paypal.  Need to research other platforms that are easy for churches to gain access to and have low fees.
* LCS will not be involved in handling the money.  The app connects directly to the church's payment gateway.

# 1.3 - Pollish

* Update the Bible tab to work offline.  We can store JSON values of the WEB and KJV, but will have copyright issues with other versions.  May need a toggle to still get to BibleGateway for other translations when online.
* Update checkin to optionally send commands to a checkin station (ChumsCheckin) to print name tags.
* Update Stream to natively embed the content rather than embedding the streaminglive.church website.
* Add real time chat/prayer requests.
* To the extend possible, allow churches to brand this app.  Change the splash screen and if possible change the app logo to the churches, once users select a church.

# 1.4 - Groups

* Use the group membership data from MembershipApi / Chums to show the groups the user is a member of.
* Optionally allow for group chat / message board to be enabled.  This should be a way for small groups to connect, send prayer requests, etc.

# Future Ideas

* Integrate with SermonAudio to pull live sermons and a feed of previous ones.
* Add an events calendar once Chums is updated to track resources