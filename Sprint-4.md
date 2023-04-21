# David
This time we did not have any conflicts like the previous sprint, thanks to the fact our codebase is well modularised I was able to work on my task comfortably. This time I made a more challenging task and worked out great, but I had to sacrifice my two other smaller tasks which is a consequence of underestimation of the challenging one, and as well because it was quite hard to test. Next time I will be more reasonable and do less fancy features (or at least add a larger uncertainty factor in my estimation), so that all tasks that I assigned myself can be done.

# Mikael

I had some unforeseen problems that happened during my tasks, basically some old unit tests that did not passed. I spent way too much time trying to figure out what posed the problem. I found one of them for one task, but still not for the other one. Apart from that, the two functionalities have been completely implemented, but maybe not rigorously tested due to lack of time. What was cool this time is that my tasks did not depend on those of someone else!

# Aymeric (scrum master)
During this sprint, I had two tasks. The first one consisted of the User-interface and firebase for the calendar view of the registered events. This task wasn't too complex in practice; however, I faced a major issue when running the tests in the CI. Indeed, the tests worked locally but not on the CI. After many hours of debugging, I concluded that the CI was in another timezone which caused the Calendar test to fail. This issue made me lose too much time (4 hours over the estimated time) so I didn't do my second task. In hindsight, I'm not sure there was any way of avoiding this issue. I'd say that without it my time estimation was spot on, but when programming it is quite inevitable to end up facing such issues.

# Luc
This sprint was ok, I had some issue with the organisation because I don't know where was the extra week in this sprint and I have planned on this. But Overall, I was ok. I have found that going to other members of the group to get another point of view helps to avoid being stuck for hours on end on the same problem. I also overestimate a bit one task.

# Thösam
During this sprint, I focused on implementing form validation for edit profile and event creation, but also the local persistence (offline mode). It took me some time to understand the logic behind the local persistence and how it worked with Firebase. Since I had some time left, I added a cancel button to the edit profile too. I didn't encounter any difficult problem.

# Eric
Globally, my sprint went well, especially since my tasks were complementary rather than  dependent on other tasks.
Despite rather complex problems in both of my issues(data races in participant update and asynchronous filtering) a bit of research prevailed. Therefore, I learned and remembered how to handle asynchronous situations with different interfaces LiveData, CompletableFuture and Tasks with firebase.

# Overall team
The team worked remarkably well this sprint! We had very few issues with interdependencies which is a big improvement from the previous weeks. We made it one of our top priorities when establishing the sprint backlog to avoid intertwined tasks, and we are proud to say that we were successful. This enabled us to spend much less time merging code and more on developing intricate features. The app is starting to become more elaborate yet our great communication and collaboration are enabling us to tackle issues with great efficiency. As we reach the midpoint in this project, we are thankful for what we've learned and enthusiastic about the future.