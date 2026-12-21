# What improves when AI helps?

*Formation Lab · Research note 01 · Edition 1.0 · Prepared 18 December 2026*

*Three experiments in writing, mathematics and physics, and a question about what a reader encounters next.*

Give a group of writers the option of asking AI for a story idea. Now imagine two jobs. A reader has to decide how original each story feels. A magazine editor has to assemble an issue in which every story earns its place alongside the others.

*The reader might have a very good afternoon. The editor might have a harder time.*

In a [2024 experiment by Anil Doshi and Oliver Hauser](https://doi.org/10.1126/sciadv.adn5290), readers gave higher marks for novelty to stories from writers who had access to AI suggestions. On the researchers’ measure of textual similarity, stories in each group offered suggestions were more alike than those in the group writing alone.

Both findings can hold. A reader might admire the voice of a single story. An editor might want the next story to sound quite different. The experiment leaves open which differences an editor would notice and which stories would end up together in print.

Whenever someone says AI improved the work, it’s worth asking a more precise question.

**What improved, compared with what, and for how long?**

Even a careful answer about the finished work can leave us with remarkably little information about the person who made it.

---

[Writing](#a-story-and-a-stack-of-stories) · [Mathematics](#when-the-laptop-closes) · [Physics](#a-tutor-that-helped-students-learn) · [Three questions for work](#three-questions-to-take-back-to-work)

## A story and a stack of stories

Doshi and Hauser asked participants to write eight sentences about an adventure at sea, in the jungle or on another planet. One group wrote without AI. A second could request one AI-generated idea. A third could request up to five. The experiment compared the opportunities writers received, including cases where a writer chose to leave that opportunity unused.

The final collection contained 293 stories. Independent readers each rated six stories, one at a time, before learning about AI involvement. Both groups offered ideas earned higher average novelty ratings than the group working alone.

For the second comparison, the researchers needed a different instrument. They used a model to represent each text as a sequence of numbers called an embedding. For each story they averaged the embeddings of all the *other* stories in its group and measured how closely the story resembled that average. Both groups offered ideas scored higher on this measure than the group writing alone.

A literary editor might care much more about the rhythm of the sentences, the moral choices of the characters or whose experience a story brings into view. The study gives no guarantee that its measure captures the differences that editor values. It does give the editor a good reason to inspect the collection as a whole.

Now imagine inviting the writers back a month later with a different assignment. Could they find a more promising premise on their own? Would they be better at recognizing a tired idea among five suggestions? Either would be an interesting form of development. Nobody took that second writing test in this experiment.

[Check the writing experiment](../READING.md#1-the-story-and-the-collection) · Novelty ratings and textual similarity

## When the laptop closes

*Formation Lab · Research note 01 · Study 2*

Imagine a school choosing a tutor based on practice scores alone. What might it miss?

[Hamsa Bastani and colleagues](https://doi.org/10.1073/pnas.2422633122) studied nearly 1,000 students at one high school in Turkey. In the main sample, the school assigned students to classes at random. Researchers assigned whole classes to practice conditions, matching class characteristics while accommodating the timetable.

Everyone could use books and notes. Some classes used those alone. Others also had laptops with one of two GPT-4 tools. General chat (GPT Base) could give solutions directly. The guided tutor (GPT Tutor) received teacher-prepared solutions, guidance on common errors and instructions to offer hints.

In each of four sessions, a teacher reviewed the answers after practice. Students then took an exam on similar problems without books, notes or laptops.

**Differences from books and notes alone, in points out of 100**

**General chat**  
Practice **+13.7 (3.1)**  
Unaided exam in the same session **−5.4 (2.2)**

**Guided tutor**  
Practice **+36.1 (3.2)**  
Unaided exam in the same session **−0.4 (1.3)** **Inconclusive**

Each estimate compares groups on the same task. Parentheses give classroom-clustered standard errors. We multiplied estimates and errors on the 0–1 scale by 100. Both practice differences and the general chat exam difference were statistically significant at the 5% level.

[Bastani et al. · Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC12232635/#t01) · [Correction to an author affiliation](https://doi.org/10.1073/pnas.2518204122)

**General chat.** Choosing on practice scores alone, the school would have missed an exam shortfall of 5.4 points against the books-and-notes group.

**Guided tutor.** The exam estimate was close to zero. It does not establish equal performance. The data allow a gain, a loss or no difference. The two significance labels alone cannot tell us which tutor was better.

Subtracting estimates for different tasks cannot measure forgetting. The guided tutor changed several things at once, so the effect of hints alone remains open. This exam cannot establish long-term retention.

[Check Study 2](../READING.md#2-practice-and-the-exam) · [Mathematics and programming](../READING.md#what-can-people-do-when-the-help-stops) · [Note opening](#what-improves-when-ai-helps)

## A tutor that helped students learn

Can AI tutoring help students learn? A [physics experiment by Greg Kestin and colleagues](https://doi.org/10.1038/s41598-025-97652-6) gives us a reason to look closely at the lesson itself.

Over two weeks, students in an introductory physics course studied surface tension and fluid flow. One group worked through an AI-tutored lesson at home while the other took part in an active-learning class. The groups switched formats for the second topic.

The researchers gave the tutor detailed solutions and designed it to guide students through the material in steps. Students could set their own pace. The classroom lesson also required active participation.

Across the two lessons, students scored higher on post-tests after the AI-tutored format. How much did it matter to control the pace? To get feedback at the moment of difficulty? To work through a sequence of questions alone?

Those features changed together, along with the setting. Separating their contributions would take another experiment. So would finding out whether students could apply the ideas to an unfamiliar problem next semester.

The mathematics and physics studies are easy to cast as a disagreement. Look at what each asked of students and a more useful question emerges.

*Which part of the work did the learner still have to do?*

[Check the physics experiment](../READING.md#3-a-physics-lesson-at-home) · Post-tests, engagement and motivation

## Three questions to take back to work

Consider a junior analyst who uses an assistant to turn a spreadsheet into a clear account of why sales fell. The report arrives early. Its numbers check out. What else might a supervisor want to know?

1. **The work.** Did the report identify a meaningful cause? Try changing the comparison period. Does the explanation survive?

2. **The person.** Next month, can the analyst spot a misleading baseline, explain why it matters and ask for a better comparison? Let them use the tools they ordinarily rely on if that is the capability the job requires.

3. **The wider environment.** When several teams use the same assistant, which explanations reach the meeting? Who still has the knowledge and opportunity to propose a different one?

It’s easy to lose sight of which explanations reach the meeting. Suppose five analysts independently deliver polished reports built around the same comparison period. They might have chosen it for excellent reasons. They might also have inherited a default that obscures a seasonal pattern. Ask each team to explain the choice and test another interval. Agreement becomes more informative once we know how it was reached.

There are good reasons to value a capability that depends on continued support. A person who gains access to work previously closed to them has gained something real. Whether they can detect a consequential mistake, direct the assistance or continue if a service disappears are further questions worth asking separately.

## What reaches the reader?

Return to the editor with the stack of stories. Suppose the editor selects for contrast and publishes a wonderfully varied issue. Or suppose a flood of similar submissions crowds out unusual work before anyone reads it. A third possibility is that writers who had never submitted a story before finally send one in.

The next investigation could follow a magazine through several submission cycles. With the writers’ consent, compare what arrives, what gets shortlisted and what gets published. Ask readers which differences they noticed. Track who submits again and what those writers attempt next.

That would begin to connect the circumstances of production to the intellectual environment other people inherit.

**Somewhere between the story a writer finishes and the story that inspires the next writer, an editor makes a choice. We should find out what happens there.**

---

*Formation Lab · Research note 01 · Edition 1.0*

[Reading guide](../READING.md) · [Methods](../METHODS.md) · [Citation guidance](../README.md#about-this-edition) · [Research home](../README.md)
