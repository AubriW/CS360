# CS360 Portfolio Reflection Weight Tracking App 

## What the app does and who it’s for 

I created the weight-tracking app that lets users set weight goals and log their daily weight. The main idea of the app was to keep it as simple as possible for daily use, letting user's login, set their goal, track their progress, and give them a notification when their target weight is reached. 

The app is designed for three types of users, although anyone can use it. These users can consist of people trying to lose weight, gain weight for fitness, or anyone who needs to track their weight for health reasons. 

## Screen designs and why it was successful 

I kept the screen design simple, with the app consisting of only 3 different screens: 

Login screen: For users to log in with their username and password, including a register option for new users 

Home screen: Where users will spend the most time, consisting of the main functionalities in the app. 

SMS verification screen: Where users can enable the app's SMS notification feature for their weight tracking goals. 

This simple approach to the app's design was successful because most users don’t want to navigate through multiple screens just to quickly log their weight. The home screen of the app has every function that the users require: weight entry, goal setting, and progress tracking, all in one place. The SMS verification screen was added to make the notification feature much more reliable, as people may miss their phone app notifications, but not an SMS message. 

The design also follows the Android guidelines by keeping related actions grouped as well as making the most important feature in the application easily accessible from the main screen. 

## Coding Approach 

I first started with the application's UI design by sketching out the general layout I wanted and focusing on how users would navigate each feature, building each screen one at a time. My main approach was to break down the core functions into smaller, more manageable pieces, such as the app's login feature. Later on, this made the debugging phase much easier since I could quickly determine which function was causing the issue.  

## Testing and Debugging 

For testing, I used both the Android Studios emulator and my own Android device to make sure everything worked as expected across different devices and operating systems. Testing the application's SMS feature on my own device was also important since the emulators SMS was not working properly. This allowed me to ensure the feature worked in a real environment and provided much more accurate feedback on the user's experience. 

While testing my application, it caught a lot of issues that I initially overlooked while I was coding, such as users entering text instead of numbers for weight and SMS carrier delays. Without testing on both emulated and real devices, users could have run into crashes and unexpected behavior in the application. 

## Overcoming Challenges 

The most challenging part of the project was implementing the SMS notification system by far. I initially planned to just use in-app or email notifications, but I realized people might not see those. While SMS was a better option, this also introduced many aspects I didn’t consider, such as android permissions and making sure it worked across different carriers. 

I ran into a problem with the message not being sent when the users reached their target weight, taking a lot of time and debugging to figure out why it wasn’t working as planned. The issue turned out to be a logic error in my conditional statement, preventing the SMS function from being triggered when the goal weight was reached. Implementing this feature ended up being much more complex than I expected, but it made the app much more useful for keeping users motivated. 

## What I was most successful in 

I would say I was the most successful in the UI design in my application, since I have never done any UI design or front-end work before, only a little bit with web development.  Creating the layouts in Android’s XML system was entirely new to me, and I was unsure of how to make the application look good. 

I had to learn different layout types, how to make elements responsive on a variety of screen sizes, and how to design the interface so users could easily navigate the application. The most difficult part was arranging the home screen to include all the features without making it look cluttered, although after learning and studying Android Studio's design tools, I was able to organize the layout more effectively. 
