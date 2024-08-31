---
### Members:
- Andres Fernando Galvis
- Felipe Rueda
-Line Ojeda

## 1. Chosen APP NOICE: [https://github.com/trynoice/android-app](https://github.com/trynoice/android-app)

### Core Functionalities:

Noice is an app designed to create personalized sound environments to help users stay calm, focused, and relaxed. It allows users to mix various sounds at different volume levels to craft the perfect ambient atmosphere. The app's core functionalities include:

-Sound Mixing and Customization:Users can combine different sounds (such as nature sounds, weather noises, or everyday sounds) and adjust the volume of each to create a personalized soundscape.
- The app offers a rich sound library divided into categories: Life (birds, crickets, wolves), Weather (rain, thunder), Places (coffee shop, library), Travel (train, in-flight), Things (fan, wind chimes), and Raw Noise (white noise, pink noise).
- Productivity and Relaxation Tools:Users can use these customized sounds to mask distractions, aid concentration, reduce stress and anxiety, or help with sleep and meditation.The app also includes tools like a sleep timer, alarm clock, and mindful alarms that start the day with gentle, soothing sounds.
- Personalized and Random Mix Generation:Users can create and save their sound mixes or use the random mix generator to suit different moods.

- Integration with Other Devices:Noice supports Chromecast, allowing users to stream their soundscapes on larger devices.
It also integrates with other music players, allowing simultaneous playback.

Some of the functionalities we were able to observe firsthand are as follows:

### Revenue Model:
Noice follows a freemium model with both free and premium offerings:

- Free Features:Access to a rich sound library, ability to create and save personalized mixes, set up to two active alarms, and integration with Chromecast.No advertisements, enhancing the user experience.

- Premium Features:Unlock additional sounds, access real and natural sound variations generated on demand, full offline playback, ultra-high-quality audio (up to 320 kbps), and unlimited active alarms.Premium features are accessed through a subscription or one-time payment, providing the primary revenue stream for the app.

### Downloads:
- As of now, Noice has over 100,000 downloads on the Google Play Store. This indicates a moderate user base, showing that the app has a niche audience but is growing in popularity.

### Interesting Aspects:
- Open Source Nature:One of the most compelling aspects of Noice is that it is an open-source app. This transparency can attract privacy-conscious users and developers who may want to contribute to its development or customize it further for personal use.

- Focus on Well-being and Productivity:The app’s focus on mental well-being by providing tools to reduce anxiety, improve focus, and aid sleep is particularly appealing. It caters to a growing market of users who prioritize mindfulness and self-care.

- Minimalist, Ad-Free Experience: Offering a completely ad-free experience in its free version distinguishes Noice from many other freemium apps. This could enhance user satisfaction and retention, potentially converting more users to its premium features.

- High-Quality Sound Customization:The app allows for high-quality audio mixing and offers ultra-high-quality sound in its premium tier. This feature is crucial for users who value the authenticity and clarity of their soundscapes, like audiophiles or those with specific needs (e.g., masking tinnitus).

- Diverse Use Cases:Noice appeals to a broad audience, from individuals looking to boost productivity or focus, relax, sleep better, or calm their babies. This versatility makes it a flexible tool that can adapt to different user needs.


---

## 2. Repo Description:

### Programming Languages:
![image](https://github.com/user-attachments/assets/69182560-1280-4ccb-8827-aef073b9163f)

Primary Language: Kotlin accounts for 99.5% of the codebase, highlighting it as the primary language used for app development. Kotlin is a modern language known for its safety features like null safety and conciseness, which enhances app stability and performance.

Other Languages: The remaining 0.5% likely includes XML for layout designs, Gradle scripts for build configurations.

### Commits:
![image](https://github.com/user-attachments/assets/7788d313-8882-48e3-821c-10f80c705440)

Total Commits: The repository has a total of 2,411 commits, demonstrating substantial development and maintenance efforts over time.

![image](https://github.com/user-attachments/assets/0e82158e-0db3-4647-9aaa-14cf2474a0f2)

Recent Activity: Over the last year, the repository has seen 45 commits. This indicates ongoing but moderate activity, likely focusing on maintenance, minor feature enhancements, or bug fixes.
Commit Pattern: The commit graph shows sporadic activity throughout the year with no significant concentration on any specific day of the week, suggesting contributions are made as needed rather than on a strict schedule.

### Lines Of Code:
![image](https://github.com/user-attachments/assets/55a64f49-5659-44aa-8e79-250927fd5b7d)

The total lines of code in the repository are 39,493. The breakdown includes:
.kt (Kotlin) files: 23,947 lines (60.6%)
.xml files: 13,990 lines (35.4%)
Other files (LICENSE, Gradle, etc.) contribute less than 1% each.

### Components(Forks,branches):
![image](https://github.com/user-attachments/assets/da75859d-657d-4aac-873d-ccd97573cbe0)
![image](https://github.com/user-attachments/assets/d0f934a8-f2c8-420b-90ca-d0f79411b3f6)

The repository has several branches, as evidenced by the multiple dependabot branches shown in the second image. These branches are used for dependency updates and feature or bug-fix developments.
Important Components:

Dependency Management: There is active usage of Dependabot for updating various dependencies, such as Gradle and Bundler. This indicates good maintenance practices for ensuring the app is secure and up-to-date.
Sound Library: The repository includes a rich sound library divided into categories (Life, Weather, Places, Travel, Things, Raw Noise) with specific sounds like birds, rain, and white noise.
App Permissions: The app requests several permissions to function properly, such as network access, running at startup, and preventing the device from sleeping. These are essential for features like continuous playback, alarms, and dynamic sound downloading.

---

## 3. Business Questions
Type 2 Business Questions:

Question: How frequently do users utilize specific sound categories (e.g., Life, Weather, Places)?

Possible Data Source: Usage data collected from the app, specifically from user interactions with the sound library. This can be logged anonymously to track which sound types are most commonly played.
Display on Mobile App: Insights can be displayed in the app through a dashboard or user statistics page, showing the most played sounds or categories. This data can also be leveraged for personalized sound suggestions.

Question: What are the peak times for app usage?

Possible Data Source: Usage logs, timestamp data from app sessions.
Display on Mobile App: Analyzed data can be displayed as user insights, allowing users to see their app usage trends. The app might also use this data to send notifications or reminders at optimal times to encourage usage.

Type 4/5 Business Questions:

Question: How can user engagement be increased to boost app retention and premium subscriptions?
Possible Data Source: Analytics data from in-app events, such as sound plays, mix creations, and alarm settings. Data on user session length and frequency of use can be valuable.
Benefit to Business/App:
Type 4/5 Benefits: The app can use this data to create targeted marketing strategies, like offering free trials of premium features to frequent users or creating personalized notifications to re-engage users. Additionally, insights from usage patterns could inform future updates, enhancing user experience and encouraging more people to switch to premium subscriptions.

