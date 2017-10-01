# Initial Design

Our minimum viable product for this application would be

1. Proper authentication process - we are going to use firebase authentication SDK to achieve this
2. Proper implementation of the Donor module - this includes
a. Donor would be able to make donation.
b. Donor can view,edit or delete his donation details and its status.
c. Donor should be able to receive notification, whenever the requestor requested for the
donation from donor.
d. Donor should be able to approve/cancel the request from requestor.
3. Proper Implementation of the Requestor module - this includes
a. Requestor would be able to view the available requests.
b. Requestor would be able to view the donation details.
c. Requestor would be able to request for donation.
d. Requestor would be able to receive notification, whenever the donor accepted his request.

# UI/UX Design

1. Our application establish a link between restaurants and the charity homes for food donation.
2. Restaurants can donate leftover excess food with fewer clicks.
3. Charity homes can request for any available item with just one click.
4. Main aim of our application is to help reduce the food wastage and feed needy whenever possible.
5. We have designed UI in such a way that everything can be very intuitive and provide a smooth interaction between the restaurant and charity people.

# Technical Architecture
Our application provides an interactive way for the users (restuarants/charity) to donate and request for food. Our application has three major modules Authentication, Donor and Requestor module. All the modules will be communicated to the firebase system, through the business component router. Business component router is a swift component which will route the request to the corresponding service and also will add the analytics data in this stage to measure the application success criteria. we have firebase notification components to handle the push notification from Donor to Requestor and vice versa. We have review system where restuarant can view all the reviews related to them. Charity can write a review for particular restaurant and also can view the review posted for that restaurant by the other charity members.

![Architecture Diagram](https://raw.githubusercontent.com/wiki/sarankrish0413/DonateNow/images/Architecture.jpg)
 
# Third Party services/API Details
## Firebase Analytics
### Unlimited Reporting
Firebase Analytics provides unlimited reporting on up to 500 distinct event
### Audience segmentation
Custom audiences can be defined in the Firebase console based on device data, custom events, or user properties. These audiences can be used with other Firebase features when targeting new features or notifications.
Firebase analytics can be integrated with other systems like
### Firebase Crash Reporting
Firebase Analytics logs events for each crash so you can get a sense of the rate of crashes for different versions or regions, allowing you to gain insight into which users are impacted. You can also create audiences for users who have experienced multiple crashes and respond with Firebase Notifications directed at that audience.
### Firebase Notifications
Firebase Analytics automatically logs events that correspond to your Firebase Notifications and supports reporting on the impact of each campaign.
## Firebase Realtime Database
The key capabilities of firebase realtime database are
### Realtime
Instead of typical HTTP requests, the Firebase Realtime Database uses data synchronization— every time data changes, any connected device receives that update within milliseconds. Provide collaborative and immersive experiences without thinking about networking code.
### Offline
Firebase apps remain responsive even when offline because the Firebase Realtime Database SDK persists your data to disk. Once connectivity is reestablished, the client device receives any changes it missed, synchronizing it with the current server state.
### Accessible from Client Devices 
The Firebase Realtime Database can be accessed directly from a mobile device or web browser; there’s no need for an application server. Security and data validation are available through the Firebase Realtime Database Security Rules, expression-based rules that are executed when data is read or written.
## Firebase Authentication
### Email and password based authentication
Authenticate users with their email addresses and passwords. The Firebase Authentication SDK provides methods to create and manage users that use their email addresses and passwords to sign in. Firebase Authentication also handles sending password reset emails.
### Federated identity provider integration
Authenticate users by integrating with federated identity providers. The Firebase Authentication SDK provides methods that allow users to sign in with their Google, Facebook, Twitter, and GitHub accounts.
### Custom auth system integration 
Connect your app's existing sign-in system to the Firebase Authentication SDK and gain access to Firebase Realtime Database and other Firebase services.
   
# Challenges and Open Questions
Identify technical challenges that may come up (e.g. hardware limitations, access to data/services, performance issues, etc.) and propose some solutions to the identified challenges. Also include questions on matters that you are unsure/unclear about that requires feedback from peers, users, or additional research.
1. Donor Credibility Verification
Restaurants will be validated by their physical locations or using yelp/zomato/ third party web services etc.
-User generated content
Users tend to add listings voluntarily on these sites and this is a great way to add business listings
-Business generated listings
Business owners themselves add their businesses on these sites on occasion
-Data providers
There are large data providers like Acxiom and Localeze in the US who provide business data for a cost. Review sites assimilate this over time into their databases.
-Crawls
Some providers may do crawls of the general web to augment or to add new business listings to sites
2. Requestor Credibility Verification
Food banks will be validated by their 501(c3) number maintained by the county system.
Feeding America Non-Profit Organization – nationwide network for more than 200 food banks.
https://foodlifeline.org/sites/default/files/488-usdanondiscriminationstatement.pdf
https://www.resourcehouse.info/win211legacy/results.aspx?SearchID=D4FFF32C-8A40-4D39-8E35- D5EBB5796C98
3. Firebase Backend Services Dependencies
Firebase is a mobile platform that helps you quickly develop high-quality apps, grow your user base, and earn more money. Firebase is made up of complementary features that you can mix-and-match to fit your needs.
  
 