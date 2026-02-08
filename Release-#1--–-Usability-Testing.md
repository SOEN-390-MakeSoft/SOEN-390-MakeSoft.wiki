# Usability Testing

The usability testing conducted during this sprint, which represents the **first release** of the application, primarily aims to ensure the usability of the **current prototype** and to identify areas for improvement related to the **user experience**. The insights gathered during this sprint will guide design and interaction improvements in subsequent sprints.

At this early stage, we focused mainly on **quantitative usability testing** in order to better understand user behavior, confusion points, and interaction patterns. However, **qualitative insights** were also collected to complement the analysis. Additional qualitative metrics will be further explored and expanded in future sprints to strengthen the evaluation.

---

## Metrics

The following metrics were selected to evaluate the usability of our application:

## Metrics

The usability evaluation for this release relied primarily on **quantitative metrics** collected through Maze in order to objectively assess user performance when interacting with the prototype. These metrics were selected because they directly measure user behavior during navigation tasks and provide actionable insights at an early stage of development. Limited qualitative feedback was also gathered to contextualize the quantitative findings.

### Effectiveness
Effectiveness was measured using **task success rate**, which represents the percentage of users who successfully completed each task. This metric was used to determine whether users were able to achieve their intended goals, such as accessing the map, locating buildings, switching campuses, or enabling accessibility features. High task success rates indicate that the core functionality of the application is understandable and usable.

### Efficiency
Efficiency was evaluated using **time on task** and **number of interactions**, which measure how quickly and smoothly users were able to complete navigation tasks. These metrics are particularly relevant for a campus navigation application, where users expect fast access to information. Longer completion times or unnecessary interactions highlight areas where the interface can be streamlined.

### Interaction Accuracy
Interaction accuracy was assessed through **misclick rate**, which measures how often users clicked on unintended elements. Elevated misclick rates help identify unclear affordances, confusing layouts, or interaction elements that require better visual distinction. This metric was especially useful in detecting usability friction despite high task completion rates.

### Learnability
Learnability was evaluated by observing **first-time user performance**, particularly through **first-click success** and task completion without external guidance. Since the application targets new users such as incoming students or visitors, ensuring that first-time interactions are intuitive is a key usability goal.

### Navigation Flow and Path Deviation
Navigation flow was analyzed by comparing the **expected task path** with the **actual paths taken by users**. Deviations from the expected flow indicate moments of hesitation or misunderstanding and help identify areas where navigation logic or visual cues should be improved.


Overall, these metrics provided a comprehensive view of the application’s usability at its current stage and helped identify both strengths and areas for improvement to be addressed in future sprints.

---

## Tools

To evaluate the usability of our application, research was conducted on usability testing tools commonly used in academic contexts. The objective of this research was to identify a tool that supports usability testing, enables participation from multiple users, and is suitable for evaluating navigation tasks without complex setup requirements.

Several tools were evaluated before selecting the most appropriate option.

### In-Person Testing
In-person usability testing is a common method where users interact with the application in a controlled environment, allowing direct observation and real-time interaction. While this method provides rich feedback, it requires more time, setup, and financial resources[1]. Given that our team consists of 11 full-time students, this option was not practical. Additionally, remote usability testing is more commonly used for application testing due to its flexibility and efficiency. As a result, in-person testing was ruled out.

### Survey Tools
Survey-based tools, such as Google Forms, were considered as an alternative. These tools allow users to provide qualitative feedback through questions and screenshots. However, surveys do not capture **behavioral data** such as misclick rates, task completion time, or navigation paths. Since these metrics are essential for evaluating the usability of a navigation application, survey tools alone were insufficient.

### Remote Usability Testing Platforms
Dedicated remote usability testing platforms were explored to determine whether they could support **task-based testing**, **behavioral metrics**, and **mobile prototype evaluation**. These platforms aligned closely with our testing requirements, leading to the selection of Maze.

---

## Tool Selection Justification: Maze

After comparing available remote usability testing platforms, **Maze** was selected as the primary usability testing tool for this project for the following reasons:

- Free plan suitable for a limited academic budget
- Support for **mobile application usability testing**
- Collection of **quantitative metrics**, including:
  - Task success rate
  - Time on task
  - Misclick rate
- Direct integration with **Figma prototypes**, which aligns with our workflow since all mockups are designed in Figma, significantly reducing setup time and effort

These features allow us to efficiently conduct usability testing and collect meaningful data to evaluate and improve the user experience.
We also followed a remote, unmoderated approach, where there was no direct interaction with the participant [1]
---

## User Group Characteristics

The target users of our application are **current university and college students across Canada**, as well as **school personnel**. The age range of the participants typically falls between **18 and 40 years old**.

The usability test participants consisted of:
- Concordia University students
- Students from other universities
- A small number of college instructors

These participants represent potential end-users of the application. Their characteristics closely align with the intended user group in terms of age, technical familiarity, and academic environment, making them suitable representatives for evaluating the usability of the application.

Although the application is designed to accommodate **color-blind users** through accessibility considerations, we were not able to specifically recruit participants with color-vision deficiencies during this release. We acknowledge the importance of this user group and plan to include them in future testing phases, as their feedback is essential to ensuring the application is fully accessible and inclusive.

---

## Test Scenarios

The usability test evaluated all functionalities currently implemented in the application. The tested scenarios included:

- Accessing the map from the welcome screen
- Opening building information using two methods:
  - Clicking directly on a building
  - Selecting the building from shortcut cards
- Switching the campus to Loyola
- Activating color-blind mode
- Locating the user’s current position on the map

---

## Results and Analysis

### Overall Performance

The results show a **high task success rate across all missions**, ranging between **94.7% and 100%**, depending on the task. This indicates that most participants were able to complete the assigned navigation tasks and achieve their intended goals, demonstrating strong **effectiveness** of the current design.

Drop-off rates remained consistently low (between **0% and 5.3%**), suggesting that users rarely abandoned tasks once they had started them. This reinforces the conclusion that the application does not present major blocking usability issues at this stage, which is something positive. 

---

### Efficiency and Interaction Analysis

Despite high success rates, the analysis highlights **elevated misclick rates** in several missions, particularly during more complex interactions:

- Opening H Building information showed a misclick rate of **60.2%**, despite a success rate of **95.5%**
- Activating color-blind mode resulted in a misclick rate of **53.3%**, even though most users completed the task successfully

These findings suggest that while users are generally able to recover from mistakes and complete tasks, certain interface elements may lack clarity or strong affordances. High misclick rates combined with successful task completion indicate interaction inefficiencies rather than functional failures, pointing to opportunities for improving visual hierarchy, button placement, or labeling.

We observed that users ultimately completed the tasks, but often required additional time to do so. This result was expected, as the task involved minimal guidance and allowed two different methods for accessing building information. However, the report shows that the elevated misclick rate was primarily caused by users having difficulty identifying the H Building directly on the map. Many participants clicked on adjacent buildings instead.

Although the building is clearly labeled in Google Maps, users who are unfamiliar with the university campus may still find it difficult to correctly identify the building, highlighting the need for clearer visual cues or enhanced map labeling within the application.  

---

### Learnability and Navigation Flow

First-time users were generally able to understand the application flow, as evidenced by high completion rates and reasonable average task durations (approximately **6.5s to 12.6s** for most missions). This suggests good **learnability**, particularly for core navigation features such as locating buildings, switching campuses, and identifying the user’s current location.

Path analysis shows that most participants followed the **expected navigation paths**, indicating alignment between intended user flows and actual user behavior. However, screens with higher time spent and misclick rates highlight moments of hesitation that should be refined in future sprints.

---

### Accessibility Considerations

Although the application includes a color-blind mode and accessibility-aware design decisions, the lack of direct participation from users with color-vision deficiencies represents a limitation of this release. While the feature was functionally tested, its real-world accessibility effectiveness could not be fully validated.

Future releases will explicitly include users with accessibility needs to ensure design decisions are validated by the intended audience and aligned with inclusive design principles.

---

### Summary and Next Steps

In summary, Release #1 usability testing demonstrates that the application is **effective, learnable, and functionally usable** for its core navigation tasks. However, elevated misclick rates reveal areas where interaction design can be improved to enhance efficiency and reduce user friction.

Based on this analysis, the next sprint will focus on:
- Reducing misclicks by adding visual cues to building layouts, such as clearly displaying the building short code directly on the map.
- Expanding usability testing to include accessibility-focused user groups.

These improvements will help strengthen the overall user experience and ensure the application is both efficient and inclusive.

---

## Maze test link

- [Usability test - release #1 ](https://t.maze.co/498670761)

---

## Report

- [Release 1 – Maze Usability Testing Report (PDF)](https://github.com/user-attachments/files/25170193/release-1_report.pdf)

---

## References

- Nielsen, J. (2012). *Usability Testing 101*. Nielsen Norman Group.  
  https://www.nngroup.com/articles/usability-testing-101/
