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


# Bryan


# Overall team
