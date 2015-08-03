# < Objective >
Voyager is a multi-destination mapping service. Given a user-entered list of several locations, the Voyager app uses a built in mathematical algorithm (Traveling Salesman) and calculates the most efficient route that successfully visits all given points.

# < Audience >
Delivery Service Businesses: For newspaper routes or FedEx / UPS / Postal Office, the delivery person might have multiple houses that he or she will have to go to. Voyager would trace out the optimal route that would go through all given points. The app would help them save time and gas, making both customer and delivery man happy. Optimizes delivery routes

Leisure and Travel: For vacationers and tourists who may not know the layout of a foreign country very well but know where they want to go. After entering the points of interest, Voyager will map out a route that will allow them to visit all points, saving the burden of having to manually plan out what could be very inefficient routes + leaving more time for people to tour and walk around.

Frequent Commuters: For people that have to travel multiple places daily as a part of their career, Voyager could be very helpful for ensuring that they find the best route to traverse every day. An additional feature that would expand the target audience would be the capability for routes to dynamically adjust and construct new paths based daily occurrences (i.e. traffic, construction) that might deter what the optimal route would end up being.

Age Range: People from early 20s to late 50s
Interests / Backgrounds: This is a utility app. Could be more oriented to people w/ jobs involving getting around
Time: This person is probably on the move, so most likely won’t have that much time
Will use the app during commuting hours. At that point, it really depends on the career, but for normal travelers, probably around 9 in the morning and 5 in the afternoon.

# < Experience >
* The app should be extremely simple and straightforward.
* When the user first opens up the app, he/she is looking at a table view containing the list of different paths that were created before.
* The user can either select an already created path. If so, they will be able to view route information and will be given an option below to either “edit path” or “begin navigation”
* The user can also create a new path. They will be redirected to the create / edit page where they can make changes to the list of destinations. This will also be what happens if the user decides to click edit path while viewing an already created path.
* If the user chooses navigate, he/she will be redirected to a maps page with the route shown. They can then begin navigation there.

Apps to refer to: Google Maps, Apple Maps, Routes App

# < Technical >
External Services:
* For the map: Google Maps / Apple Maps / Waze API
* For Core Data: Either Realm or Core Data (Depends on how many relationships)
* Debating whether Parse is really necessary

Screens: 4 Total
* Home Screen (initial view controller): Displays all routes, similar formatting to MakeSchool Notes
* Create / Edit Path Page: Make Changes to OR Create Path
* Segmented View Control: 
a. Path Info Page: Displays information of each Path (time, distance, step-by-step direction)
b. Maps Page: Displaying entire path, provides option for navigation
* Navigate Screen: Generally blank screen that allows user to voyage, redirects user to google maps / apple maps

View/View Controllers/Classes

Data Models

# < MVP Milestones >
July 15 - 17: All Completed
* Finish Autocomplete Function
* Create, implement data model for a "Path" along with other classes 

July 20 - 24:
THEME: Data Persistence** - Completed**
* Import, install Realm framework
* Create, implement data models relative to Paths (similar to goal of previous week)
* Successfully display this information in a designated "Path Description" view controller
* Update the save screen so that users are capable of selecting saved paths
* Stretch - Beginning to work on Navigation

July 27 - 31:
THEME: Navigation** - Completed**
* Translation data model elements into a route
* Determining and implementing user interface for navigation
* Making the navigation work

THEME: FEATURES
August 3 - 7:
* Sharing maps
* Building an account / login
* Allowing users to set day / time frame schedule + Categorization of Maps + Search Bar
* Sends notifications when time comes
* Gray out Save button when creating new path before user enters info in all data fields.
* Error Handling  - If there's no route between two points
* Current Location?

August 10 - 14:
* Shifting from local save to Parse based, server memory
* Implement Settings: Allow user to switch between time-efficient vs. distance efficient mapping

