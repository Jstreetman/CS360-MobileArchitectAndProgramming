
# CS 360 – Mobile Application Development

## Inventory Management Application

### Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The application I developed throughout this course was an inventory management app. The main goal was to give users an easier way to keep track of their inventory without having to manually record everything. Users can create an account, log in, add and remove products, update quantities, and search for specific items. I also included SMS notifications so users could receive an alert whenever an item ran out of stock. My intention was to develop something that was both practical and easy to use.

### What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

My application included a login screen, an inventory dashboard, an add-item screen, and an SMS notification settings screen. When designing these screens, I wanted users to be able to figure out how to use the application without needing instructions. I kept the colors consistent, made the buttons easy to identify, and avoided placing too much information on a single screen. I also added summary cards to the dashboard so users could quickly see their total products and out-of-stock items. I believe my design was successful because it allowed users to accomplish what they needed without going through unnecessary steps.

### How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

When coding my application, I worked on one feature at a time rather than trying to develop everything at once. I started with the SQLite database and gradually worked my way through authentication, inventory management, search functionality, and SMS notifications. I also created separate Java classes for different responsibilities, which helped keep my code organized. Having previous programming experience, I understand how quickly code can become difficult to manage as an application grows. Breaking the development process into smaller tasks made things much easier, and this is an approach I will continue using in my future software development projects.

### How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

I used the Android Emulator to test my application throughout the development process. Whenever I finished implementing a feature, I would run the application and make sure it behaved the way I intended before moving on. I tested account creation, login credentials, inventory updates, search functionality, and whether the data remained saved after closing the application. I also considered what would happen if a user denied SMS permissions. This process helped me realize that getting the code to run without errors does not necessarily mean everything is working correctly. It is equally important to test how users might interact with the application under different circumstances.

### Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

One of the more interesting challenges was turning the static inventory dashboard from Project Two into a functional dashboard for Project Three. During the design phase, the inventory items were manually placed on the screen to demonstrate how the application would look. Once I started developing the functionality, I needed a way to display actual records from the database and update them whenever the user made changes. I accomplished this by dynamically generating inventory rows and refreshing the dashboard after each operation. It was rewarding to see the original design come to life and behave like an actual inventory management application.

### In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I am particularly proud of the database and inventory management components of my application. I was able to implement all four CRUD operations while also incorporating password hashing, input validation, individual user inventories, and real-time search functionality. Having experience with web development, I enjoyed applying some of that knowledge to an Android application and seeing how similar programming concepts could be used in a different environment. Overall, this project gave me more confidence in my mobile development abilities and provided me with another opportunity to demonstrate my skills as an aspiring software engineer.

---

## Technologies Used

- Java
- XML
- SQLite
- Android Studio
- Android SDK
- Gradle

## Application Features

- User registration and authentication
- Secure password hashing
- Persistent SQLite database
- Individual user inventories
- Inventory creation, retrieval, updating, and deletion
- Real-time inventory search
- Dynamic inventory summary cards
- Automated out-of-stock SMS notifications
- Runtime permission handling
- Input validation

---

**Developer:** Jonathan Streetman  
**Course:** CS 360 – Mobile Application Development  
**University:** Southern New Hampshire University
