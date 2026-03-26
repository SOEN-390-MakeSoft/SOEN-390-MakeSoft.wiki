## Usability Testing (Release 3)

To prepare for full-scale usability testing in Release 3, we re-evaluated our tool choice based on one key requirement:  
we needed to test the **running mobile app** (Expo), not only a prototype.

---

### Why We Revisited the Tool Choice

Our initial testing approach used Maze (Used for pilot testing and revised after the teacher's feedback), which worked well during prototyping.  
However, at this stage we needed runtime behavioral data from real app interactions (maps, search, navigation flows), so we compared multiple tools again.

---

### Tool Comparison

### 1) Maze (Prototype Testing)

**Pros**
- Excellent for early-stage prototype testing.
- Strong task-based metrics (success rate, time on task, misclicks, path analysis).
- Integrates well with design workflows (e.g., Figma).
- Easy to run remote unmoderated studies.

**Cons**
- Primarily focused on **prototype** flows rather than instrumentation of a live Expo mobile app.
- Not ideal for capturing runtime interactions in the implemented product.

**Why we did not use Maze for Release 3**
- Maze is best for prototype validation, but Release 3 required runtime testing in the implemented app.
- Our key usability evidence had to come from real app behavior, especially live map interactions.

---

### 2) Microsoft Clarity

**Pros**
- Useful behavioral analytics and session insights.
- Good for general web interaction analysis.

**Cons**
- Not a good fit for our Expo-based mobile testing context.
- Google Maps content did not display reliably in our testing setup.
- Important UI regions (including search input) were masked, reducing the value of usability evidence.

**Why we did not use Clarity**
- Map visibility and search observability are critical in our campus navigation app.
- Since these areas were limited in Clarity for our setup, it was not suitable for our Release 3 testing goals.

---

### 3) UXCam

**Pros**
- Designed for mobile app analytics and session recording.
- Potentially useful for in-app usability observation.

**Cons**
- Account/project setup required creator-side approval before full access.
- This introduced onboarding delay during our testing timeline.

**Why we did not use UXCam**
- Although UXCam looked promising, we could not proceed in time because we had to wait for account approval by the platform creator team.
- Due to Release 3 schedule constraints, we needed a tool that could be used immediately.

---

### 4) Smartlook 

**Pros**
- Better compatibility with our Expo development build workflow.
- Captures key map-based behavior in the running app.
- Google Maps views are visible in recordings.
- Free plan is sufficient for our current scope.

**Cons**
- Building search bar text is still masked.
- Some input-level detail is unavailable due to masking/privacy behavior.

---

### Final Decision: Smartlook (Quantitative Data) + Google Forms (Qualitative Data)

After investigating and comparing different options, we decided to use **Smartlook** for collecting quantitative usability data and **Google Forms** for collecting qualitative feedback.

We selected **Smartlook** because it offered the best overall trade-off for **Release 3**, for the following reasons:

- It captures the **most important interactions** for our project, such as map navigation, taps, and user flow behavior.
- It worked more reliably in our app-testing environment than **Microsoft Clarity**.
- It was better suited for **runtime usability testing** at this stage than **Maze**, which is stronger for prototype-based testing.
- It was available immediately, unlike **UXCam**, which required an approval waiting period.
- Its **free plan** was sufficient for our planned round of **14 usability tests (14 users)**.

Even with search-bar masking, Smartlook still provides enough actionable behavioral data for this release.

To complement the quantitative data, we also included a **Google Form** that participants could access through a **QR code** included in the testing instructions shared with them. The purpose of this form was to collect **qualitative feedback** in order to better capture users’ feelings, thoughts, frustrations, and overall impressions while using the app.

The Google Form included questions aimed at understanding:

- how easy or difficult each task felt,
- what participants found confusing,
- what features felt intuitive,
- what issues they encountered,
- and what improvements they would suggest.

This combination allowed us to collect both:
- **quantitative behavioral data** from Smartlook, and
- **qualitative user feedback** from Google Forms,

which gave us a more complete understanding of the usability of our application during Release 3.

---

### Practical Impact for Release 3

Using Smartlook allows us to:
- Run realistic remote usability testing on the implemented app.
- Collect evidence from core user journeys.
- Keep testing feasible within academic time and budget constraints.

---

## Tool Links

- Maze: [https://maze.co](https://maze.co)
- Microsoft Clarity: [https://clarity.microsoft.com](https://clarity.microsoft.com)
- UXCam: [https://uxcam.com](https://uxcam.com)
- Smartlook: [https://www.smartlook.com](https://www.smartlook.com)

### Experimentation 

- Clarity testing branch -> https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/usability_testing_clarity
- Smartlook testing branch -> https://github.com/SOEN-390-MakeSoft/SOEN-390-MakeSoft/tree/smartlook-docs-update
