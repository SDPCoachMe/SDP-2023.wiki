# Damian
During this one-week-sprint, I changed the design of the app a bit. I completed all my tasks on one branch, considering that no new feature was added and no bug fix was made. Defining the behaviour of the return/back button over the whole app turned out to get way too complex. Therefore, the team decided to keep down to a minimum. 

The CI during this sprint was already taking quite a while, so I had to wait a lot to find out if the tests pass online.

Also, as I could not use the weekend for this sprint because of exams, the time to complete my tasks was quite short. However, I prioritized my tasks the right way so that the goal of this sprint on my side could be reached.

# Luca
In this short sprint I had to do two bugfixes and improve how the login was implemented and its design. As all three of these tasks were separated nicely, I was able to work on them in parallel and could advance as intended. It is hard to predict how long bugfixes will take in advance before thoroughly looking at the code. Nevertheless, I allocated the right amount of time to my tasks and was able to fully complete them in the time allocated for them. I was also able to fix multiple codeclimate issues in my pull requests which increased the maintainability of our application.

# Yann
For this sprint, I had to implement the rating-frontend on a coach profile. It took some time to find the right library/implementation for a rating star bar. The rest did not raise any particular issue. But the end of this week was a bit stressful because of all the merging code coming in on the main, but mostly because of personal work organization.

We've managed to efficiently split out the work with lindsay on this rating system work.
	
I've also added the weather forecast to a group event page.


# Lindsay
During this one week sprint, I did the backend code for the rating functionality.

I spent some time to clearly define how I thought the rating should be implemented and got the approval of the team.
This turned out to be very useful as the implementation itself went very smoothly and faster than I thought.

Therefore as time permitted, I coded some parts fo the frontend, including the display of the rating of each coach in the Nearby Coaches section and in the coach bubbles that appear when clicking on the markers of the main map.
This allowed me to check some of my backend code and allow Yann to focus more on certain parts of the rating frontend.


# Bryan (Scrum Master)

No big problems on my side during this short sprint. Implementing dark mode was a matter of details and took much longer than anticipated, but I could win some time in the way I implemented profile pictures which was quite simple (but still fully functional). However, the real issues came from the CI. Indeed, given the fact that we have more than 200 tests, with most of them being UI tests, we started to see weird issues in the CI where random tests would not pass (although they were passing locally) for no apparent reason. My guess is that it is related to a bad synchronization. But given the fact that a non-deterministic set of test do not pass on the CI, and this set is different for each re-run, it is hard to know if the issues come from our side or from non-deterministic issues of the UI testing libraries that we use. This considerably slowed down the merging process and it appears as a real issue in the course SDP itself (non-determinism of UI tests seems to be hard to avoid)

# Team Summary

In this sprint, the available time to do all the PRs was very short. The implementations themselves where done quite early, but since the CI took way longer, there was a lot of waiting time. Also, we have the feeling that the CI is quite random to pass or fail tests in the case where all tests pass locally and with connectedCheck. This could be due to non-deterministic behavior of UI tests, or something on our side in the synchronization of asynchronous state loading. It is very hard to guess given that all tests pass locally. For us, it appears to be a major issue in the later stages of this course.
All in all, the app got a very clean finish and is ready to be presented to the public. All of the tasks could be finished more or less as previewed and in time.