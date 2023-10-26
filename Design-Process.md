# 4-1 Main Design Process
Throughout the semester, our design process encompassed several key stages:<br>
1. Literature Review:<br>
* Pre-exist social media or community can help user increase the concern in our domain [1].
* Wearables: Can accurately calculate a person’s daily caloric expenditure[2].

2. Understanding User Needs:<br>
* Surveys and interviews conducted with our target audience - individuals focused on fitness or looking to change/maintain their physique using our app - highlighted a desire for not only tracking but also for social interaction and fun challenges.
* Common feedback indicated a lack of engaging ways to manage and understand personal dietary and fitness data.

3. Development of Core Features:<br>
* Based on insights gathered, we developed three primary features:
> 1. For each meal, the app suggests simple recipes aligned with the user's fitness goals.
> 2. Users can engage in a month-long competition with a stranger or friend, comparing net calorie intake and output, with scores reflecting their performance.
> 3. Ranking the scores among friends including new added stranger.

4. Iterative Design and Innovation:
* Initially, our app's design was more conventional, focused mainly on tracking nutritional intake and physical activities.
* Post our "Stand Up 2" innovation phase, we introduced the competition feature, incorporating a social element. This significantly enhanced user engagement, as observed in beta testing.

5. Crafting [sketches](https://github.com/UQdeco3500/SpongeBobs_Team-17/wiki/Sketches-of-each-members-low-fidelity-prototype) and [low fidelity prototypes](https://github.com/UQdeco3500/SpongeBobs_Team-17/wiki/Low-fidelity-Prototype) informed by insights and findings from user research.
6. Developing [high-fidelity prototypes](https://github.com/UQdeco3500/SpongeBobs_Team-17/wiki/High-Fidelity-Prototype) by Figma.
7. Executing [user testing](https://github.com/UQdeco3500/SpongeBobs_Team-17/wiki#3-2-user-testing-setting) sessions.
8. Crafting html file with css, JavaScript to give better interactions.

# 4-2 The Problem Space
We've identified a significant problem in the market: there are numerous tools available for `calculating food calories`, yet very few people consistently use them.  This lack of `sustained engagement` suggests that these tools might not be meeting users' needs effectively or providing sufficient motivation to maintain a routine.  Understanding this gap is crucial for developing solutions that not only track nutritional intake but also encourage long-term, consistent usage.

# 4-3 Project Summary with Emphasis on Social and Mobile Technology Aspects

Our project centers around a fitness-focused mobile application, uniquely designed to cater to individuals seeking to improve, change, or maintain their physique. Recognizing the power of social connectivity and mobile technology, our app integrates these elements to enhance user experience and engagement.<br>

**Social Technology:**
* Community Building: The app not only targets fitness enthusiasts but also serves as a platform for users to connect with like-minded individuals. This aspect fosters a community environment where users can share experiences, motivate each other, and find companionship in their fitness journeys.
* Competitive Feature: A novel addition post the initial design phase (introduced after 'stand up2') is the competitive functionality. Users can engage in a month-long contest with friends or strangers. This competition is based on comparing the net calorie intake and expenditure between the participants, turning the tracking of these metrics into an exciting and socially engaging challenge.

**Mobile Aspects:**
* Dietary Guidance: At each meal, the app offers simple yet tailored recipe suggestions. These recommendations are aligned with the users' specific fitness goals, making meal planning both straightforward and effective directly from their mobile device.
* Real-Time Data Interaction: The app goes beyond monotonous calorie counting. It provides an interesting and interactive way to understand one's body data. Users can track, view, and interact with their personal health statistics in an engaging manner, leveraging the convenience and accessibility of mobile technology.

# 4-4 Development during the product
1. Creating Options for different meal recipe<br><br>
When designing the unique features of our app, we specifically focused on differentiating from traditional calorie calculators. We realized that one reason people shy away from using calorie calculators is their complexity in determining the grams of meat or vegetables consumed, as well as cumbersome recording interfaces. Thus, our approach is aimed at guiding users on what to eat in a way that's conducive to their health and lifestyle.
<img width="235" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/1a367d34-7e8a-4c77-92e9-748c29b5b8fa">
<img width="235" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/6cfc39d7-d717-4392-b8be-26b64973d15f">

2. The changes after ethical consideration<br><br>
We aspire to foster healthy competition, aiming to enhance users' well-being by amending unhealthy habits. Providing essential educational resources about healthy practices and lifestyles is crucial to this endeavor.
<img width="235" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/355c58d2-7336-44a2-b007-18deee60eee3">

3. Ranking with Friends <br><br>
Competing with friends to compare daily health metrics offers several advantages, especially when incorporating a ranking system. Such friendly competition can significantly enhance motivation, as it taps into the natural human desire for social connection and recognition. When users see where they stand in relation to their friends, it can inspire a fun, competitive spirit, driving them to improve their own health behaviors.
<img width="236" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/946c2bb7-e524-4883-b3cd-edfe9d8c505d">

4. Matching random stranger Function <br><br>
After conducting a "think-aloud" test, we discovered that our project still lacked interactive features. For a one-week competition, from an ethical standpoint, we've set it up so participants can compete with friends, and there's also an option to compete with strangers. You'll be able to communicate with each other, sharing insights about fitness or other interesting topics.


<img width="235" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/419b3450-6fc9-4b1d-a2c1-ca1480c52e14">
<img width="235" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/3ed663c9-2436-41f0-a741-fcc45b2c0fec">
<img width="235" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/6553f8ba-95a8-47bd-b538-54f407c815ac">

5. Main Function HTML creating

<img width="1000" alt="image" src="https://github.com/UQdeco3500/SpongeBobs_Team-17/assets/142583685/d0025c9a-df71-4038-8dc2-fc582eb6c17e">

# 4-5 Limitations

`Product Presentation:` Due to the skill limitations within our team, we were unable to fully develop a main function app. We managed to draft a rough outline of the app's appearance using HTML, but this approach falls short of a fully realized, interactive application. This limitation means that while we have a conceptual design, the actual user experience and functionality might differ from our initial vision.<br>

`Product Content and Integrity in User Testing:` During the user testing phase, we encountered a critical issue with the week-long competition feature of our app, specifically regarding the intake of calories. We found that the calorie intake reported by users could be falsified, leading to potential fairness and integrity concerns in the competition. Ensuring fair competition is challenging because it's hard to verify if users are only consuming the food recommended by the app. This raises questions about the reliability and effectiveness of the competition aspect of our app.<br>

The limitation here is two-fold: first, the difficulty in monitoring and verifying users' actual food intake, which is vital for the app's core functionality of comparing health metrics accurately. Second, the reliance on users strictly adhering to the app's food recommendations may be unrealistic, as it requires a high level of discipline and may not always align with users' personal preferences, circumstances, or nutritional needs.<br>

These limitations highlight areas where further development, testing, and innovative solutions are needed to enhance the app's reliability and user experience. Addressing these concerns will be crucial for ensuring the app's success and user engagement in the long term.

# 4-6 Team Task Allocation
1. Interview, survey, sketching, user testing: All members

2. Literature Research: Chen Hu (Kevin), Caiwei Tan

3. Prototype 
* Figma: Tinghao Yan, Weitong Zhou
* HTML,CSS< JavaScript: Yihang Song

4. Week 6 Prensentation
* Slides: Chen Hu (Kevin)
* Speaker: Chen HU (Kevin)

5. Github Follow Up - Chen Hu (Kevin)

6. Final Tradeshow
* Poster and Flyer Design: Weitong Zhou, Tinghao Yan
* Poster Content: Chen Hu (Kevin)
* Promotion Video: Caiwei Tan
* Speaker: Chen Hu (Kevin)

# Reference
[1] Gui, X., Chen, Y., Caldeira, C., Xiao, D., & Chen, Y. (2017, May). When fitness meets social networks: Investigating fitness tracking and social practices on werun. In Proceedings of the 2017 CHI conference on human factors in computing systems (pp. 1647-1659).<br>
[2] Mejova, Y., & Kalimeri, K. (2019, June). Effect of values and technology use on exercise: Implications for personalized behavior change interventions. In Proceedings of the 27th ACM Conference on User Modeling, Adaptation and Personalization (pp. 36-45).

