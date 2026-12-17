# CS-360-Project
Repository for the final journal in my CS-360 class.

## Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The goal of this application was to track inventory items in a warehouse. It features a login screen with different inventories based on who is logged in. Users can create new items, increment and decrement their counts, and delete them. There are optional SMS notifications for when an item decrements past a certain user defined threshold.

## What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

There are four total screens. The login screen serves both to allow the user to login and allow the registration of new users. This then leads to the main screen, where all of the inventory items and their counts are displayed.
The two other screens are the settings screen and the add items screen. These are both bottom modal sheets, which was chosen so as to not obstruct the existing list of items when the user is adding a new one. This both gives the user a sense of continuity, and helps them make a more informed decision when adding an item that may already be in the list.

## How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

I approached this app with a MVC design pattern. The separation of these elements helps both with testing individual parts, and with swapping them out later on. As of right now, the Model uses a local SQL database for the sake of testing, though this pattern allows us to easily replace it with a secure cloud database in the future.

## How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

Test early, test often. This helps find mistakes or bugs when they are still small, before can snowball into something greater later on.

## Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

The initial plan was to read the database into a TableView with a button for each item. However, while working on the project I felt that it was much more resourceful to create my own Adapter and use a RecyclerView.

## In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I think the decision to have a FAB for adding new items, and then to use a modal sheet for the screen that pops up helps to demonstrate my design sensibilities, and how they work toward creating a seamless and intuitive experience for the user. 
