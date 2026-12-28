# Parth Dhanani

**I build tools for the stretch between “Publish” and “Did the learner get credit?”**

I’m a learning engineer leading a SCORM team of eight at [Kidvento](https://kidvento.com). Our team ships over 100 K–12 course packages a year. I like turning the tedious parts of that work into small, reusable tools. [Packaging went from four hours to ten minutes.](https://psidex.com/case-studies/01_post_publish_automation.html)

![A course travels from storyboard to package checks to a tracking monitor.](./course-factory.svg)

- **Write** · [Storycraft](https://github.com/parthdhanani/storycraft) turns a Markdown storyboard into a SCORM 1.2 course. [Try it in your browser →](https://psidex.com/demos/storycraft/playground.html)
- **Check** · [scorm-kit](https://github.com/parthdhanani/scorm-kit) checks the ZIP for broken references, accessibility issues and privacy risks. Its mock LMS lets you test the course locally.
- **Trace** · [xapi-doctor](https://github.com/parthdhanani/xapi-doctor) checks xAPI statements and explains why a learning record store rejected them.

### Can you spot the bug?

One of our courses froze mid-quiz. Here’s a simplified version of what the course sent when a learner answered three different questions.

```js
LMSSetValue("cmi.interactions.0.id", "fractions_q1")
LMSSetValue("cmi.interactions.1.id", "fractions_q2")
LMSSetValue("cmi.interactions.2.id", "fractions_q2")
```

<details>
<summary><strong>Reveal the fix</strong> · This took me two days to find.</summary>

The interaction index advances, but the last two questions share an ID. In this example, the third question needs its own ID, `fractions_q3`. The real fix took ten minutes.

That bug changed how I build courses. If I can describe a failure precisely enough to test for it, I want the build to catch it before a learner does.

[Read the debugging story](https://psidex.com/case-studies/04_freeze_bug.html) · [How I built scorm-kit](https://psidex.com/case-studies/08_building_scorm_kit.html)

</details>

<details>
<summary><strong>More tools and field notes</strong> · Localisation, accessibility and course design</summary>

- [SB Translation Tool](https://github.com/parthdhanani/sb-translation-tool) matches translated questions to Storyline slides so you can review them in one place.
- [Accessibility Checker](https://github.com/parthdhanani/eaa-tool) scans a SCORM ZIP and suggests fixes for potential WCAG issues.
- [Adaptive video on slow school networks](https://psidex.com/case-studies/02_adaptive_video_packager.html)
- [Localising eLearning into six Indian languages](https://psidex.com/case-studies/05_localization_lessons.html)
- [Action Mapping in practice](https://psidex.com/case-studies/06_action_mapping_in_practice.html)
- [Working with subject-matter experts](https://psidex.com/case-studies/07_working_with_smes.html)

</details>

---

Open to senior engineering and technical lead roles in learning technology, remote worldwide or based in India.

[Portfolio](https://psidex.com) · [LinkedIn](https://linkedin.com/in/dhananiparth)
