## Usability Testing

To prepare for the full-scale usability testing planned for Release 3, our team researched different usability testing methods and tools, selected the most appropriate platform, and conducted a pilot usability test on the current prototype. The purpose of this pilot was both to evaluate the usability of the current release and to identify any issues in the interface or testing process before scaling up the evaluation.

### Research on Usability Testing Tools

Before selecting a tool, we explored several usability testing approaches commonly used in academic and professional settings.

One option considered was **in-person usability testing**. This method allows direct observation of participants and makes it possible to collect rich qualitative feedback in real time. However, it also requires more time, coordination, physical setup, and human resources [1]. Since our team consists of 11 full-time students and participants would need to be scheduled around academic commitments, this option was not practical for our project at this stage.

We also considered **survey-based tools**, such as Google Forms. These tools are useful for collecting users’ opinions, comments, and general impressions. However, they do not capture behavioral usability data such as task completion time, misclicks, success rate, or the actual navigation paths users follow. Because our project is a campus navigation application, these behavioral metrics are essential for evaluating whether users can interact with the interface effectively and efficiently.

As a result, we focused on **remote usability testing platforms** that support task-based testing and automatically collect quantitative usability data. These platforms were better aligned with our needs because they allow users to complete realistic tasks independently while still generating measurable results.

### Selected Tool and Justification

After comparing the available options, we selected **Maze** as the main usability testing tool for this project.

Maze was chosen for several reasons. First, it supports **mobile usability testing**, which is important because our application is designed as a mobile solution. Second, it integrates directly with **Figma**, which fits naturally with our design workflow since our prototype was already created there. This reduced setup time and allowed us to test the prototype without rebuilding it in another tool.

Maze was also selected because it provides useful quantitative usability metrics, including:

- **task success rate**
- **time on task**
- **misclick rate**
- **navigation path data**

These metrics allow us to evaluate whether users can complete tasks, how efficiently they do so, and where they experience confusion or friction.

Another important reason for selecting Maze is that it offers a **free plan**, making it suitable for an academic project with limited resources. In addition, it supports **remote unmoderated testing**, meaning participants can complete the test without requiring a live moderator [1]. This made the process more flexible and practical for both our team and our participants.

For these reasons, Maze was the most appropriate tool for our pilot usability testing.

### Pilot Usability Testing

After selecting the tool, we recruited a small group of representative users and conducted a **pilot usability test** on the current prototype. The goal of this pilot was not only to evaluate the prototype itself, but also to ensure that the testing process, tasks, and instructions would work properly before the full-scale usability testing in Release 3.

The participants ( N=23 ) included:

- Concordia University students
- students from other universities
- a small number of college instructors

These participants were considered suitable because they closely match the intended user group of the application, which includes university and college students as well as school personnel.

The pilot test covered the main features currently implemented in the prototype. The tested scenarios included:

- accessing the map from the welcome screen
- opening building information by clicking directly on a building
- opening building information through shortcut cards
- switching the campus to Loyola
- activating color-blind mode
- locating the user’s current position on the map

These tasks were selected because they represent the core interactions of the application and reflect the main features users are expected to use.

### Pilot Results

Overall, the pilot usability testing produced positive results. Task success rates were high across all missions, ranging from **94.7% to 100%**, which indicates that most participants were able to complete the assigned tasks successfully. Drop-off rates were also low, between **0% and 5.3%**, suggesting that users rarely abandoned tasks once they had started them.

These results suggest that the prototype already performs well in terms of basic usability and that users are generally able to understand the main navigation flow of the application. The pilot also showed promising **learnability**, since first-time users were able to complete the tasks without external guidance.

However, the pilot also revealed several important usability issues. Although most participants eventually completed the tasks, some tasks had relatively high **misclick rates**, indicating friction in the interaction design.

For example:

- the task involving **opening H Building information** had a success rate of **95.5%** but also showed a **misclick rate of 60.2%**
- the task of **activating color-blind mode** showed a **misclick rate of 53.3%**, even though most users still completed it successfully

These findings show that success rate alone does not fully reflect usability quality. Users were often able to recover from mistakes and eventually finish the task, but they did not always do so in an efficient or intuitive way. This suggests that while the application is functional, some interface elements are not yet sufficiently clear.

The pilot also showed that users generally followed the expected navigation paths and that average task completion times were reasonable for most scenarios. However, tasks with higher time spent and higher misclick rates revealed moments of hesitation or confusion that should be improved before the next round of testing.

### Problems Identified During the Pilot

The pilot usability test helped identify both **interface issues** and **testing limitations** that need to be addressed before full-scale testing.

One issue was that some users had difficulty identifying specific buildings directly on the map, especially when they were unfamiliar with the campus. This was especially visible in the H Building task, where many participants clicked on nearby buildings instead. This suggests that the map needs stronger visual cues to make target buildings easier to recognize.

Another issue was that some interface elements, especially the accessibility option, were not visually prominent enough. The high misclick rate for activating color-blind mode suggests that users may have hesitated because the option was not immediately visible or intuitive.

A further limitation of the pilot involved participant recruitment. Although the application includes accessibility-related features such as a color-blind mode, we were not able to specifically recruit participants with color-vision deficiencies during this pilot phase. As a result, the feature was tested functionally, but its real accessibility effectiveness could not yet be properly validated with the intended user group.

Finally, the pilot confirmed the usefulness of running a small test before the full evaluation. It helped us verify which tasks were clear, which interactions caused confusion, and which parts of the interface should be improved before Release 3.

### Improvements for Full-Scale Usability Testing in Release 3

The issues identified during the pilot will guide the improvements made before the full-scale usability testing in Release 3.

First, we plan to improve **map clarity** by adding stronger visual cues to buildings, such as clearer labels, more visible building short codes, or other indicators that help users distinguish buildings more easily.

Second, we will improve the **visibility and discoverability** of accessibility-related features, especially the color-blind mode, so that users can locate and activate them more easily.

Third, we will refine the prototype in the areas where high misclick rates were observed in order to reduce unnecessary interactions and improve efficiency.

Fourth, we will improve **participant recruitment** for the full-scale test by including a broader range of users, including participants with accessibility needs. This is important to ensure that accessibility-related design decisions are validated by the users they are intended to support.

Overall, the pilot usability test confirmed that the application is usable for its core navigation tasks, while also revealing specific design and testing issues that must be addressed before the full-scale usability evaluation in Release 3.

---

## Maze test link

- [Usability test - Pilot ](https://t.maze.co/498670761)

---

## Report

- [Pilot test – Maze Usability Testing Report (Maze)](https://app.maze.co/report/Pilot-test/e5j4f7mlbxzpzp/intro)

---
### References

[1] Nielsen, J. (2012). *Usability Testing 101*. Nielsen Norman Group.  
https://www.nngroup.com/articles/usability-testing-101/