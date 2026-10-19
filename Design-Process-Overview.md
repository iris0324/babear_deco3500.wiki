# Design Process Overview

## Project Summary

**Borrowed Eyes** explores how social and contextual computing can support meaningful engagement with physical artworks.

Our project began by investigating how casual and less-experienced gallery visitors form interpretations of artworks, how other visitors' perspectives might support reflection, and how mobile technology could support this process without distracting attention from the physical gallery experience.

Across multiple rounds of research, prototyping and evaluation, the project evolved through three major stages:

> **Art Persona → Borrowed Eyes → Flexible Social Participation**

The latest design direction supports different levels of social interaction rather than assuming that every gallery visitor wants the same type of experience.

The overall process followed an iterative cycle:

> **Research → Design → Prototype → Evaluation → Refinement**

---

## 1. Research and Design Opportunity

Our initial literature and domain research focused on three connected issues:

- **Personal interpretation** — less-experienced visitors may be interested in art but lack confidence in forming or expressing their own response.
- **Other visitors' perspectives** — social perspectives can become a resource for meaning-making without requiring expert knowledge.
- **Physical artwork attention** — mobile technology can support engagement, but digital interaction should not become the main focus of the gallery visit.

Five fully documented semi-structured gallery interviews reinforced these themes. Participants described uncertainty about whether their interpretations were "right", interest in hearing other viewpoints, and a preference for short, low-pressure interactions rather than forced conversation with strangers.

These findings led to our initial design opportunity:

> **How might social and contextual interaction help gallery visitors form, exchange and reflect on interpretations without distracting attention from the physical artwork?**

[View research documentation](https://github.com/iris0324/babear_deco3500/tree/main/docs/Research)

---

## 2. Experience Requirements

Research findings were translated into six experience requirements:

| ID | Experience Requirement |
|---|---|
| **ER1** | Visitors should form their own interpretation before seeing other visitors' perspectives. |
| **ER2** | The experience should encourage visitors to look back at and notice details in the physical artwork. |
| **ER3** | Social interaction should be optional and low-pressure. |
| **ER4** | Visitors should encounter both similar and contrasting interpretations. |
| **ER5** | Digital interaction should remain brief and redirect attention to the artwork. |
| **ER6** | Visitors should have clear control over whether their contribution is shared, with privacy and anonymity considered. |

These requirements were used as design criteria rather than as a fixed list of interface features.

---

## 3. Iteration 1 — Art Persona

Our first concept, **Art Persona**, used playful artwork-specific prompts about mood, detail and story to help visitors form an interpretation without requiring art-history knowledge.

![Art Persona interaction flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/images/art-persona-flow.png)

Art Persona supported personal reflection and reduced the pressure of finding a single "correct" meaning. However, the social layer remained weak. A visitor could complete the activity, receive a Persona result and leave without another visitor meaningfully affecting how they moved through or observed the gallery.

This led to an important design decision:

> Instead of simply showing another visitor's response, the next concept would make **one visitor's observation shape another visitor's physical gallery experience**.

[View Design Iteration 1](https://github.com/iris0324/babear_deco3500/blob/main/docs/Design/Design_Iteration_1.md)

---

## 4. Iteration 2 — Borrowed Eyes

Iteration 2 introduced **Borrowed Eyes**, an asynchronous visitor-to-visitor experience.

A visitor left a visual fragment, clue and interpretation. A later visitor followed that trace, searched for the artwork, formed an independent interpretation, revealed the previous perspective, looked again and then contributed a new trace for somebody else.

![Borrowed Eyes interaction flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/images/borrowed-eyes-flow.png)

The core interaction was:

> **Choose → Find → Interpret → Compare → Re-observe → Contribute**

Round 2 paper-prototype testing showed that another visitor's perspective could encourage **re-observation** even when it did not change the participant's overall interpretation. Participants could also disagree while still finding another perspective useful.

This changed our design focus from trying to create agreement or change someone's opinion toward supporting:

> **perspective expansion and attentional change**

[View Round 2 findings](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_2/Borrowed_Eyes_Round_2_Testing_Findings.md)

---

## 5. Reframing the Social Design Problem

Iteration 2 raised a new question:

> **Is simply encountering another visitor's perspective enough to create meaningful social interaction?**

To investigate this, we conducted further targeted research and an exploratory survey with **30 respondents**.

The survey showed significant variation in preferred social participation:

- **21/30 (70%)** respondents enjoyed looking at artworks quietly;
- only **9/30 (30%)** felt confident sharing their interpretations with other visitors;
- participants were interested in discovering overlooked details and different viewpoints;
- concerns included communication difficulty, unresponsive partners, social pressure and dominant group members.

The research suggested that social engagement should be **flexible rather than compulsory**.

This shifted our design goal from creating one social interaction for all visitors toward supporting **different levels and structures of participation**.

[View Survey Findings](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_3/Survey_Findings.md)

---

## 6. Iteration 3 — Flexible Social Participation

The latest design expands Borrowed Eyes into a broader social gallery experience.

### Borrowed Eyes

Visitors can browse visual details and perspectives left by others, then choose to explore independently or participate with a team. Comments and contributions can unlock clues that support artwork discovery.

### Blind Eyes

Two visitors interact through **information asymmetry**.

One participant acts as the **Eye / Describer** and knows the target artwork. The other acts as the **Finder / Guesser** and asks factual and perspective-based questions.

Wrong guesses progressively reveal additional clues, while the interaction encourages participants to communicate how they see and interpret the artwork.

### Collaborative / Face-to-Face Interaction

Small groups receive different information and work together through:

> **share clues → discuss possibilities → negotiate interpretations → make a shared decision**

Testing this mode informed the collaborative elements of the latest Borrowed Eyes team interaction.

### Leave Your Eyes

Visitors can contribute a visual fragment and personal perspective for future visitors, preserving the cumulative visitor-to-visitor aspect of the earlier concept.

The latest digital interface direction also includes **Live Gallery Chat**, allowing visitors inside the gallery to communicate around artworks and challenges.

### Latest Digital Interaction Flows

The latest interface design translates the earlier conceptual interactions into a more complete mobile experience. Rather than treating the prototype as a single linear activity, the system now connects account access, gallery verification and several different levels of social participation.

#### 1. Login and Gallery Access

![Iteration 3 Login and Location Flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/Design_Iteration_3/Flow_image/Page1.png)

The entry flow introduces account creation, login and gallery-location verification. Location is used to distinguish between general browsing and features intended for visitors who are physically inside the gallery.

Visitors who do not provide location access can continue with limited functionality, while on-site visitors can access social and collaborative features.

#### 2. Borrowed Eyes

![Iteration 3 Borrowed Eyes Complete Flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/Design_Iteration_3/Flow_image/Page2.png)

The updated **Borrowed Eyes** flow retains the original idea of exploring another visitor's way of seeing an artwork, but expands it into both individual and collaborative play.

Visitors first browse artwork fragments and previous perspectives. They may then:

- continue independently through **Play Alone**; or
- join or create a team through **Play Together**.

In team play, each visitor contributes a personal comment to unlock an individual clue. These clues are then shared with the group, encouraging members to combine different information before making a collective artwork guess.

The flow develops the earlier visitor-trace concept into a more reciprocal structure:

> **Encounter another perspective → contribute your own perspective → receive information → share with others → collaboratively interpret and search**

#### 3. Blind Eyes

![Iteration 3 Blind Eyes Flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/Design_Iteration_3/Flow_image/Page3.png)

**Blind Eyes** explores a more direct form of social interaction through information asymmetry.

One visitor acts as the **Describer / Eye**, while another acts as the **Guesser / Finder**. The pair must communicate because they do not initially have access to the same information.

The interaction combines:

- factual questions;
- perspective-based questions;
- personal interpretations;
- progressive clues;
- repeated artwork guesses.

The intention is not only to identify the artwork, but to create reasons for visitors to explain how they perceive it and respond to another person's way of seeing it.

Round 3 testing showed that interpretive questions could still be used mainly as search strategies. For this reason, perspective exchange remains an ongoing design challenge rather than an assumed outcome of communication.

---

## 7. Round 3 Formative Evaluation

On **14 October 2026**, we conducted four two-player **Blind Eyes** rounds and one three-person **Face-to-Face** session.

Participants overlapped between activities, so these tests were treated as small formative evaluations rather than independent comparative trials.

Across the four Blind Eyes rounds, observations recorded:

- **17 perspective initiations**
- **17 interpretive explanations**
- **21 substantive responses**
- **10 perspective differences**
- **14 newly noticed details**

However, one of the most important findings was that:

> **Talking about interpretation does not automatically mean meaningful perspective exchange.**

Perspective-related questions sometimes functioned primarily as search strategies for identifying the artwork.

Face-to-Face testing demonstrated clue sharing, negotiation and joint decision-making, but also showed that collaboration does not automatically produce equal participation. A quieter participant reported greater difficulty speaking up.

This changed our evaluation focus from simply measuring how much participants talked toward asking:

- Did another person's contribution change what someone noticed?
- Did participants respond to or build on another perspective?
- Did the interaction move beyond task completion?
- Did the social structure create opportunities for quieter participants?

[View Round 3 Testing Results](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_3/Testing_Results.md)

---

## 8. Current Design Direction

The project has evolved through the following sequence:

> **Individual interpretation → asynchronous visitor traces → perspective expansion → flexible social participation → reciprocal exchange and collaboration**

The current design does not assume that every visitor wants direct social interaction.

Instead, visitors can engage at different levels: independently, asynchronously through visitor-created traces, through a paired Blind Eyes interaction, or through collaborative group activity.

The central design challenge is now to move from **task-oriented information exchange** toward **reciprocal understanding**, while keeping participation optional and maintaining the physical artwork as the centre of attention.

The latest digital user flows bring these interactions into one interface system. The final functional implementation, technical setup and simulated features are documented separately in the prototype section of the repository.

[View Prototype Documentation](https://github.com/iris0324/babear_deco3500/tree/main/Prototype)

---

## 9. Limitations

The current evidence is formative rather than conclusive.

Key limitations include:

- small and overlapping testing samples;
- survey findings based on self-reported preferences rather than observed gallery behaviour;
- incomplete structured observation for the Face-to-Face session;
- no controlled comparison between the different interaction modes;
- limited evidence about long-term participation, moderation and public deployment.

These limitations identify questions for refinement rather than invalidating the design direction.

---
## 10. Team Contributions

The project was developed collaboratively by all five team members. While each member took primary responsibility for particular areas, many activities — including research synthesis, concept development, testing, documentation and design refinement — were completed through shared discussion and iterative team work.

The table below summarises each member's **primary contribution areas**, rather than implying strict or exclusive task ownership.

| Team member | Primary contributions |
|---|---|
| **Yunlin Wang (Iris)** | Contributed to the early development and implementation of the web prototype, including initial page construction and front-end setup. Maintained and updated GitHub throughout the project, supported repository organisation and documentation, and helped keep project materials accessible and traceable. Also contributed to shared design discussions, project coordination, prototype refinement and the integration of team outputs into the repository. |
| **Yining Zhu (Ning)** | Took a major role in organising, consolidating and archiving project files within GitHub. Contributed to the design of the exploratory survey, including question development and the structuring of research topics around participation, communication and gallery experience. Participated in interview analysis and research synthesis, helping translate qualitative findings into clearer design implications. Also contributed to team documentation, concept discussion and the preparation of research evidence for later design iterations. |
| **Binyan Zhang (Zoe)** | Contributed extensively to user research, including participant-facing research activities, interviews and the collection of qualitative evidence about visitor behaviour, interpretation and social comfort. Supported the analysis of user feedback and helped identify recurring themes that informed design decisions. Also contributed to website optimisation and maintenance during later development, helping refine the usability and presentation of the digital prototype. Participated in shared testing, evaluation and iterative design discussions. |
| **Muchu Wang (Muchu)** | Contributed to interview analysis and user-experience interpretation, with a particular focus on translating research findings into interaction requirements and design decisions. Led substantial work on interaction-flow development, user journeys and the structure of key social interactions across Art Persona, Borrowed Eyes, Blind Eyes and later collaborative modes. Contributed to webpage UI/UX design, interface structure, visual interaction logic and prototype refinement. Also supported user testing, evaluation synthesis, Wiki documentation and the communication of the design process across iterations. |
| **Xinyue Chang (Ivy)** | Took a major coordination role in organising team responsibilities, maintaining progress across parallel tasks and helping align research, design and technical work. Contributed substantially to prototype development and implementation, including the transition from conceptual and paper prototypes toward the integrated digital proof of concept. Led or supported final visual refinement of the prototype and overall presentation quality. Also contributed to testing, technical decision-making, feasibility discussions and the integration of design feedback into the final prototype direction. |

### Collaborative Work

Although the table identifies primary contribution areas, the project involved substantial overlap between roles. All team members contributed to multiple stages of the process, including:

- research and literature discussion;
- interpretation of user research findings;
- design ideation and concept critique;
- development and refinement of interaction concepts;
- prototype review and testing;
- discussion of tutor feedback;
- iterative decision-making between design rounds;
- shared documentation and preparation for assessment deliverables.

For this reason, the contribution summary should be read as an overview of each member's main areas of responsibility, rather than a complete record of every individual action.

More detailed evidence of project activity can be traced through:

- GitHub commits and file history;
- repository documentation;
- evaluation records;
- shared design artefacts;
- Internal Meeting Records.
---

## Key Project Links

- [Repository](https://github.com/iris0324/babear_deco3500)
- [Research](https://github.com/iris0324/babear_deco3500/tree/main/docs/Research)
- [Requirements](https://github.com/iris0324/babear_deco3500/tree/main/docs/Requirements)
- [Design](https://github.com/iris0324/babear_deco3500/tree/main/docs/Design)
- [Evaluation](https://github.com/iris0324/babear_deco3500/tree/main/docs/Evaluation)
- [Prototype](https://github.com/iris0324/babear_deco3500/tree/main/Prototype)
- [Poster / Promotional Material](https://github.com/iris0324/babear_deco3500/tree/main/docs/Poster)

---

## AI Use

Generative AI was used to assist with organising documentation and language editing. Final content and design decisions were reviewed by the team.