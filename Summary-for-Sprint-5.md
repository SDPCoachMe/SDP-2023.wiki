# Damian
First, I implemented the caching functionality of the schedule. Now, the schedule starts on the current monday and has +-4 weeks as edges that determine when to prefetch and update the cache. So, whenever the currently shown monday reaches one of the edges, the cache updates the edges and prefetches from the database. 
This task definitely took me longer than expected because I had to change the way events are stored in the database. The events are not stored inside the userInfo anymore. Just as the messages, the events are stored separately now. This was necessary to implement caching in an efficient manner.

As second task, I added the possibility for a user to add events. The back-end took me a bit longer, because I had some difficulties with the event color. I used existing composables for the date picker, time picker, and color picker. The color picker however worked with SingleColor instead of Color, which made it difficult to switch between them and convert correctly. In the end, I found a workaround that assumes predefined colors and seems to work fine. Another small issue was that those composables do not have any modifiers, so the testing was more difficult. Some things could not really get tested, but I still managed to increase our overall code coverage by 1.6%.


# Luca
In this sprint, I had one large task of adding push notifications to our application and a smaller task of adding the caching functionality of the in-app messaging.

The caching functionality task was no problem to implement and didn't cause any unexpected problems. Therefore, I was able to complete it in the allocated time.

The push notifications were very interesting to implement. I had to read up on quite a lot of documentation as I had not used cloud functions and in-app push notifications before. Additionally, as I had not had a lot of experience with TypeScript, I also needed to spend more time than usual to implement the cloud function. However, this allowed me to learn a lot during this sprint and allowed our application to receive a very cool feature. The main problem with this task was testing. As discussed with the assistants, testing the cloud function was not required. Additionally, I needed to refactor the InAppNotificationService class and move most of its logic into the InAppNotifier class to allow testing the notifications as the method that receives push notifications from the cloud function (onMessageReceived) inside the InAppNotificationService could not be tested due to it being impossible to create a RemoteMessage containing the information needed for push notifications. Nevertheless, I was able to achieve a decent test coverage for this task thanks to the refactoring. These factors, however, increased the time spent on the task and, therefore, it took me a little longer to implement this task than initially planned.


# Yann (Scrum Master)
My sprint consisted essentially in finding a better way to implement all the location-related processes to allow a better code abstraction/modularization and more tests. This took me longer as expected as I had to handle with sometimes official deprecated or unprecise documentation and understand/use different APIs. In the end I've managed to provide all the needed features. 

My two other tasks took less or the same time as estimated. They did not present any particular issues.

I've appreciated the team communication this sprint, as the code base growing larger and larger, each teammate explaining his parts and choices to help other developpment branches gives us all an enormous time gain.


# Lindsay

My sprint consisted in the implementation of data persistence for the state of the app and coherence with the database.

The implementation was harder than I thought and I had to spend a lot of time reading documentation and analyzing which way was the best way to locally store data in android.

The functionality consists in a CachingStore which will be the only thing accessed in the whole app. CachingStore interacts with the database, implements caching, and writes data back on the disk to have persistence of state when the app is closed.

This functionality needed the refactoring of the whole codebase as some variables (like the current email) went from being synchronous to asynchronous. This refactoring of all activities and all tests took an enormous amount of time. The whole codebase as well as tests were entirely refactored.

Unfortunately, due to a very painful bug with Datastore, I was not able to launch the tests and therefore not able to merge code during this sprint.


# Bryan
The biggest issue I encountered during this sprint was (again) related to testing. As suggested by the SDP coaches, it was decided to refactor the package structure of the code to better understand which activity relates to which other activity. While it seemed a simple task (Android Studio can refactor everything automatically for you), it created a lot of issues related to testing: a lot of tests were not passing anymore. I suspect that it was related to the order in which UI tests are launched, which changed because of the refactoring. As I dug more into the code, I realized it was mostly related to synchronization issues with the UI, some of which I could not fix. Synchronization in UI testing seems to be really hard to get right, and I lost a lot of time in this. This is something I will now take more into account: UI testing is very very delicate and it can create very obscure synchronization bugs that can take a lot of time to fix.

Other than that, given the enormous amount of refactoring in Lindsay's task #111, it was decided in accordance with the Scrum Master that I would drop my 1h task #110 to help refactor code in #111. However, even with this extra effort, #111 could unfortunately not be merged in time for this week's meeting. It will thus be merged at the beginning of next sprint.

Given that my task #109 depended on the code from #111, my commits for #109 were merged into the branch for #111. This means that #109 is completed and working properly, but the code is not merged yet due to its dependencies in task #111, itself not merged. I would like to emphasise that the late merging of #111 was out of my control.


# Overall team

As in every sprint so far, we were able to make a lot of progress and add some cool features to our application. Our team members communicated their progress very transparently and the pull request descriptions are very detailed and help the reviewer quickly understand what feature is being added and what design choices have been made.

However, we had some issues with interdependence between tasks of two different members which made it hard to create a pull request for all tasks. Additionally, as the offline mode is a very large task and none of us had done anything in this direction before, even spending a lot more than 13 hours on it, did not suffice to finish this task. Therefore, this task will be completed in the next sprint.

Nevertheless, our team is pleased with the outcome of this sprint and we learned a lot for the planning of our future tasks. Also, our application now contains all main features that we planned to add and, after the next sprint, it will also contain the offline mode.