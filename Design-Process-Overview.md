# Design Process Overview

## Project access

- [Online prototype](https://iris0324.github.io/babear_deco3500/) · [Tradeshow poster](https://github.com/iris0324/babear_deco3500/blob/main/docs/Poster/poster.png)
- [Source and local setup](https://github.com/iris0324/babear_deco3500/tree/main/Prototype/functional-prototype) · [Blind Eyes online setup](https://github.com/iris0324/babear_deco3500/blob/main/supabase/BLIND_EYES_SETUP.md). For local use, serve the prototype folder, open `index.html` and select Guest.
- [Ethical Considerations](https://github.com/iris0324/babear_deco3500/wiki/Ethical-Considerations) · [Internal Meeting Records](https://github.com/iris0324/babear_deco3500/wiki/Internal-Meeting-Records)

## Project summary

**Borrowed Eyes** explores how visitors' observations can help others engage with physical artworks. We investigated interpretation confidence, social comfort and mobile distraction through research, prototypes and formative evaluation. The design developed through **Art Persona → Borrowed Eyes → Flexible Social Participation**: from supporting personal reflection, to exchanging perspectives asynchronously, to exploring shared tasks and paired communication.

The final concept offers four parallel features: **Borrow the Eyes**, **Blind Eyes**, **Group Chat** and **Leave Your Eyes**. These provide independent, paired, group and creator-based participation. They are equally important parts of the concept, rather than successive stages or a hierarchy controlled by Group Chat. Their implementation and evaluation status differ.

Our challenge is to support observation, communication and cooperation while keeping the physical artwork central. Reciprocal understanding remains a design goal; our tests do not establish lasting social connection or deep mutual understanding.

## 1. Research and experience requirements

Five documented semi-structured gallery interviews identified uncertainty about interpreting art, interest in others' viewpoints and discomfort with forced conversation. Research on visitor-generated contextual information suggests that others' responses can support comparison and alternative ways of appreciating artworks ([Yi et al., 2022](#references)). Research on interpersonal museum experiences also examines how one visitor can shape another's encounter ([Ryding et al., 2021](#references)). These studies provide a rationale for our concept, without validating its specific game rules.

Our opportunity became: **How might visitors exchange interpretations while keeping the physical artwork central?** We subsequently explored how visitors could communicate and collaborate without requiring everyone to participate in the same way. See [research documentation](https://github.com/iris0324/babear_deco3500/tree/main/docs/Research).

| ID | Initial experience requirement |
|---|---|
| ER1 | Form an independent interpretation before seeing others' perspectives. |
| ER2 | Look back at and notice details in the physical artwork. |
| ER3 | Keep social interaction optional and low-pressure. |
| ER4 | Encounter similar and contrasting interpretations. |
| ER5 | Keep digital interaction brief and redirect attention to the artwork. |
| ER6 | Control whether contributions are shared, with privacy and anonymity considered. |

These requirements guided design and evaluation. Later implementation revealed tensions between independent interpretation, voluntary participation and contribution-based game mechanics. We therefore review requirements against specific interactions rather than treating the presence of features as evidence of success.

### Connecting evidence to design decisions

| Evidence | Design response | Question carried forward |
|---|---|---|
| Interviews identified uncertainty about interpretation. | Art Persona used mood, detail and story prompts. | How could individual reflection become visitor-to-visitor exchange? |
| Interviews and literature suggested value in others' perspectives; Round 2 suggested these could redirect attention. | Borrowed Eyes combined fragments, clues, personal interpretation, comparison and contribution. | Could visitors ask follow-up questions or make decisions together? |
| Collaborative exploration introduced complementary clues and shared goals. | Borrow the Eyes offered Solo and Team Play. | Would cooperation extend beyond exchanging task information? |
| Survey responses indicated different social preferences and limited confidence sharing interpretations. | Four parallel features offered different participation choices. | Would these choices feel comfortable and accessible in practice? |
| Round 3 recorded explanations, responses, perspective differences and newly noticed details. | Blind Eyes explored descriptions and questions between complementary roles. | Would exchanges change participants' interpretations? |
| A quieter Face-to-Face participant found contributing difficult. | We considered structured contributions and lower-pressure opportunities. | How could participation avoid pressure and unequal influence? |

These responses are design hypotheses informed by formative evidence. The following sections explain how the interaction structures changed and what remained unresolved.

## 2. Iteration 1: Art Persona

Art Persona used mood, detail and story prompts to support interpretation without requiring art-history knowledge. Accessible prompts drew on ARTeMuse, which explored structured activities for beginning art viewers ([Shaer et al., 2011](#references)); that study did not evaluate our concept. Visitors observed artworks, responded to prompts and reflected on their interpretations, with opportunities to encounter others' responses.

Design reflection identified a weak social structure: visitors could receive a Persona result without another visitor affecting their experience. The next iteration therefore made **one visitor's observation shape another's search and attention**. Visitor-generated interpretations became resources for someone else's exploration, extending the earlier emphasis on personal reflection.

![Art Persona interaction flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/Design_Iteration_2/images/art-persona-flow.png)

*Figure 1. Early prompts supported individual interpretation; the next concept strengthened the visitor-to-visitor relationship.*

The transition question was: **How could one visitor's interpretation become the starting point for another visitor's observation and response?** See [Iteration 1 documentation](https://github.com/iris0324/babear_deco3500/blob/main/docs/Design/Design_Iteration_1.md).

## 3. Iteration 2: Borrowed Eyes

The paper prototype used an asynchronous loop: **Choose → Find → Interpret → Compare → Re-observe → Contribute**. A creator selected an artwork or fragment and supplied a clue and personal perspective. A later visitor followed these traces, found the artwork, recorded an independent interpretation, compared perspectives and contributed a response for someone else.

![Borrowed Eyes interaction flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/Design_Iteration_2/images/borrowed-eyes-flow.png)

*Figure 2. Independent interpretation precedes the social reveal; contribution continues the exchange across visits.*

This structure supported **asynchronous visitor-to-visitor communication mediated by the artwork**. Visitors could encounter a subjective interpretation, compare it with their own and continue the exchange without meeting simultaneously. Another visitor's contribution could influence what they searched for or noticed.

Round 2 findings suggested that another perspective could redirect attention even when a visitor's interpretation stayed the same. Agreement was therefore unnecessary for a contribution to be useful. This directed our attention towards perspective expansion, re-observation and clearer progressive clues. Paper testing could not establish mobile distraction or comfort with digital sharing. See [Round 2 evidence and requirement review](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_2/Borrowed_Eyes_Round_2_Testing_Findings.md).

The asynchronous structure nevertheless limited immediate questions, real-time discussion, negotiation and shared decisions. The next challenge was to extend existing communication towards active cooperation while preserving individual interpretation. This informed the collaborative and paired concepts in Iteration 3.

## 4. Iteration 3: Flexible social participation

An exploratory survey of **30 respondents** found that **21/30 (70%)** enjoyed quiet artwork viewing, while **9/30 (30%)** felt confident sharing interpretations. Communication difficulty, unresponsive partners and dominant members were concerns. These self-reported preferences supported offering alternatives to compulsory interaction, but did not establish those alternatives' effectiveness. See [survey findings](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_3/Survey_Findings.md).

### 4.1 Collaborative Borrowed Eyes

We explored Solo and Team Play to make contributions useful within a shared artwork-finding task. Team members could hold complementary clues, exchange observations and coordinate a collective answer. This extended the earlier asynchronous relationship into interaction where participants could influence one another during the same activity.

In the implemented team flow, **each participant writes a personal interpretation to unlock one private clue, then shares that clue with the group before a collective guess**. Every player must comment before a formal answer. These mechanics create a reason to contribute, but mandatory comments can conflict with low-pressure participation. Equal comment counts also do not guarantee equal influence over decisions.

Cooperation may remain focused on identifying the artwork. A group can exchange clues effectively without discussing why members noticed different details or experienced different emotions. This distinction between task completion and interpretive exchange informed Blind Eyes.

![Iteration 3 Borrowed Eyes flow](https://raw.githubusercontent.com/iris0324/babear_deco3500/main/docs/Design/Design_Iteration_3/User_Flow_image/Page2.png)

*Figure 3. Solo and team routes expand participation choices; the flow does not establish implementation or validation of every feature.*

See the [Borrowed Eyes interface](https://github.com/iris0324/babear_deco3500/blob/main/Prototype/functional-prototype/src/pages/borrow.js), [submission checks](https://github.com/iris0324/babear_deco3500/blob/main/Prototype/functional-prototype/src/core/events.js) and [full interaction flows](https://github.com/iris0324/babear_deco3500/blob/main/docs/Design/Design_Iteration_3/Interaction_Flow.md).

### 4.2 Blind Eyes and Face-to-Face exploration

Blind Eyes introduces complementary **Eye / Describer** and **Finder / Guesser** roles. The Describer has privileged information about the target artwork and explains visual details and subjective impressions. The Guesser asks questions, interprets descriptions and makes guesses. Colour and composition can be discussed alongside impressions such as warmth, tension or peacefulness.

This structure creates reasons to communicate and opportunities to explore how people experience an artwork differently. The Describer can choose an explanation, and the Guesser can question it. However, participants may still concentrate on guessing correctly. Evaluating interpretive exchange therefore requires examining the content and consequences of communication alongside its frequency.

Face-to-Face testing separately explored shared clues, negotiation and joint decisions in a small group. It raised questions about quieter participants' influence when others spoke more confidently. Face-to-Face was an evaluated collaborative concept; **Group Chat** is a separate feature in the final design.

### 4.3 Final integration: Four parallel features

| Feature | Intended experience and social role |
|---|---|
| **Borrow the Eyes** | Explore artworks independently or in teams through cropped images, clues and visitor perspectives; combine observation, asynchronous sharing and collaborative discovery. |
| **Blind Eyes** | Communicate in pairs through asymmetric information, descriptions, questions and guesses, with opportunities for interpretive exchange. |
| **Group Chat** | Communicate with gallery visitors, find teammates, organise groups and coordinate activities. |
| **Leave Your Eyes** | Create challenges using images, clues, interpretations and questions, leaving visitor-generated content for future experiences. |

The four features describe the final concept; the three iterations describe its development. Visitors need not complete every feature or follow a fixed sequence. Their choices are intended to accommodate different social preferences, a proposition that still requires evaluation.

### 4.4 Reviewing the experience requirements

| Requirement | Current assessment |
|---|---|
| **ER1: Independent interpretation** | **Partially supported.** Comments precede clue unlocking, but browsing and detail pages already expose the creator's perspective. The original interpretation-before-any-social-view sequence is not fully preserved. |
| **ER2: Physical observation** | **Partially supported.** Round 2 suggested re-observation, and artwork finding remains central. Attention in the final digital experience needs measurement. |
| **ER3: Optional participation** | **Partially supported.** Solo provides an alternative to direct interaction, but required comments and team decisions may introduce pressure. |
| **ER4: Different interpretations** | **Supported by formative observations of comparison**, perspective differences and new details. Exchange quality and lasting effects remain uncertain. |
| **ER5: Brief digital interaction** | **Not yet validated.** Intended returns to artworks need evaluation through screen time and attention measures. |
| **ER6: Sharing and privacy** | **Partially addressed.** Paper reuse permission and guest or anonymous participation provide some controls; sharing consent, retention and withdrawal remain incomplete. |

ER1 and ER3 expose a central tension: encouraging contributions can undermine independent interpretation and voluntary participation. Further refinement should address that tension rather than assume additional features satisfy the requirements.

## 5. Round 3: Evaluation and design implications

On **14 October 2026**, **four people** completed four two-player Blind Eyes rounds. Three also joined one Face-to-Face session. These overlapping activities were small formative evaluations, rather than independent comparative trials or validation of the final online build.

| Blind Eyes observation category | Recorded events |
|---|---:|
| Perspective initiations | 17 |
| Interpretive explanations | 17 |
| Substantive responses | 21 |
| Perspective differences | 10 |
| Newly noticed details | 14 |

These are **event counts**, not participant numbers or direct measures of exchange quality. Participants explained, responded and encountered differences, but some interpretive questions mainly served artwork identification. Communication created opportunities for perspective exchange without establishing deeper understanding.

Face-to-Face interviews described negotiation and influence, while a quieter participant found speaking up difficult. Structured observation and confirmed task-success data were incomplete. The evidence therefore supports questions about interaction design rather than claims that a particular mode produces stronger social outcomes.

### Implications and proposed refinements

The findings suggest evaluating task success and social value separately. Identifying an artwork is one outcome; understanding another person's interpretation is another. Future tests should examine whether contributions change what someone notices, how they interpret the artwork or how the group decides.

We propose testing an **optional post-reveal comparison**, clearer opportunities for the Describer to explain subjective impressions, and participation structures that support quieter members without requiring equal speaking time. Alternatives are also needed when partners do not respond or visitors wish to leave. These are proposed refinements; the post-reveal comparison is not a confirmed implemented and tested feature.

Small overlapping samples, missing observations and the absence of a controlled mode comparison limit generalisation. The activities did not establish long-term engagement, lasting reciprocal understanding, production-level safety or the effectiveness of every online feature. See [Round 3 results](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_3/Testing_Results.md).

## 6. Theory and ethical reflection

The asymmetric-interaction framework of **[Bréhault et al. (2025)](#references)** helps analyse access to previous visitors' traces, the Describer's privileged information, the Guesser's dependence on questions and team members' complementary clues. It explains opportunities for communication and coordination, while leaving their quality open to evaluation. We use this framework retrospectively and do not claim it guided every earlier decision. Our [literature synthesis](https://github.com/iris0324/babear_deco3500/blob/main/docs/Research/Iteration3/Literature_And_Findings.md) connects asymmetry with museum coordination and meaning-making research.

We use communication, cooperation, coordination and collaboration as working distinctions, rather than a validated scale of social depth. Communication includes asynchronous exchange; cooperation includes contributing to a shared task; coordination concerns organising contributions and actions. Collaboration may involve joint interpretation and decision-making. These forms can overlap, and a team or shared goal does not establish interpretive depth. This distinction prevents message counts, task completion and reciprocal understanding from being treated as equivalent outcomes.

Ethical questions changed alongside the interaction structures. Round 2 contribution sheets requested permission for anonymous reuse. Later accounts, location checks, live communication and visitor-generated content raise questions about consent, retention, withdrawal, unwanted contact and moderation. Early exposure to others' views may anchor interpretation; compulsory contribution may exclude visitors or create social pressure.

The [dedicated ethics page](https://github.com/iris0324/babear_deco3500/wiki/Ethical-Considerations) applies the Ethical Disclaimer tool to affected stakeholders, potential harms and accepted responsibilities ([Ethics for Designers, n.d.](#references)). Its analysis is ongoing design reflection, not evidence that all risks are resolved. Encouraging interaction must remain compatible with a visitor's decision to participate quietly or stop.

## 7. Prototype scope and next priorities

The prototype combines implemented functionality with interaction concepts. **Conceptual design, implemented behaviour and evaluated outcomes require separate assessment.**

| Component | Current scope |
|---|---|
| **Borrow the Eyes** | Browser-based Solo and Team proof of concept, including comments, private clues, sharing and collective guessing. Local interaction does not establish shared persistence across independent devices. |
| **Blind Eyes** | Iris completed and refined the adopted backend, including anonymous sign-in, matching, room chat and backend-managed game state. The team confirmed two-phone QR access, successful matching and visibility of the partner on site. This verifies the tested connection flow, without establishing evaluation of every feature or edge case. |
| **Group Chat** | Gallery communication and group coordination are represented in the prototype; wider gallery chat is not a validated production-level online service. |
| **Leave Your Eyes** | The creator interface supports images, comments, clues and questions. Publication is browser-local and does not automatically add challenges to the online Blind Eyes dataset. |
| **Accounts and location** | Guest and interface flows are available. Successful location permission does not establish gallery presence or secure geofencing. |
| **Safety controls** | Reporting, muting or blocking demonstrations include local controls, without operational server-side moderation, enforceable blocking or a complete incident-response process. |

Further evaluation should examine interpretive depth, physical attention and participation comfort across the available features. It should also test matching, disconnection, non-response and multi-device reliability in realistic conditions. Consent, privacy, moderation and accessible alternatives require further work before gallery deployment. The online connection test cannot establish the safety, accessibility or social effectiveness of the whole system.

## 8. Team contributions

This summary records the team's contributions, with backend ownership clarified by the team.

Responsibilities overlapped; all members participated in testing and design discussions.

| Member | Main contributions |
|---|---|
| Yunlin Wang (Iris) | Initial website architecture, frontend and UI/UX foundation; completed the backend used in the final prototype; code integration and repository organisation. |
| Yining Zhu (Ning) | Research documentation, survey design and interview synthesis; GitHub, Wiki and submission organisation and review; developed an earlier backend version not adopted in the final prototype. |
| Binyan Zhang (Zoe) | Interviews, testing and analysis; user flows for both rounds; later website and final prototype refinement. |
| Muchu Wang (Muchu) | Wiki and process documentation; interviews, testing, evaluation synthesis and collaborative concept development. |
| Xinyue Chang (Ivy) | Team coordination, concept and interaction design, prototype development and visual refinement; poster design. |

See the [repository](https://github.com/iris0324/babear_deco3500), evaluation records and [meeting records](https://github.com/iris0324/babear_deco3500/wiki/Internal-Meeting-Records) for supporting activity.

## References

Bréhault, V., Dubois, E., Prouzeau, A., & Serrano, M. (2025). A systematic literature review to characterize asymmetric interaction in collaborative systems. In *Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems*. Association for Computing Machinery. [https://doi.org/10.1145/3706598.3713129](https://doi.org/10.1145/3706598.3713129)

Ethics for Designers. (n.d.). *Ethical disclaimer*. [https://www.ethicsfordesigners.com/ethical-disclaimer](https://www.ethicsfordesigners.com/ethical-disclaimer)

Ryding, K., Spence, J., Løvlie, A. S., & Benford, S. (2021). Interpersonalizing intimate museum experiences. *International Journal of Human–Computer Interaction, 37*(12), 1151–1172. [https://doi.org/10.1080/10447318.2020.1870829](https://doi.org/10.1080/10447318.2020.1870829)

Shaer, O., Olson, J., Edwards, M., & Valdes, C. (2011). Art App-reciation: Fostering engagement and reflection in museums through a social-mobile application. In *Museums and the Web 2011*. [Conference paper](https://museumsandtheweb.com/mw2011/papers/art_app_reciation_fostering_engagement_and_ref.html)

Yi, T., Lee, H.-Y., Yum, J., & Lee, J.-H. (2022). The influence of visitor-based social contextual information on visitors’ museum experience. *PLOS ONE, 17*(5), Article e0266856. [https://doi.org/10.1371/journal.pone.0266856](https://doi.org/10.1371/journal.pone.0266856)

### Project evidence

Interview findings, survey percentages and prototype observation counts reported above are the team's primary research, not findings from the publications listed here. Their evidence is available in the [five interview records](https://github.com/iris0324/babear_deco3500/blob/main/docs/Research/Iteration1/interview-round-1.md), [survey findings](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_3/Survey_Findings.md), [Round 2 findings](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_2/Borrowed_Eyes_Round_2_Testing_Findings.md) and [Round 3 testing results](https://github.com/iris0324/babear_deco3500/blob/main/docs/Evaluation/Round_3/Testing_Results.md).

## AI use

Generative AI assisted documentation organisation and language editing, including this revision.

Research data and reported evaluation results come from team records.

The team remains responsible for reviewing the revised account and its final submission.
