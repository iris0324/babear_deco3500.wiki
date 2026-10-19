# Ethical Considerations

## Ethics Framework

We used the **Ethical Disclaimer** from the *Ethics for Designers* toolkit to structure our ethical reflection.

The framework asks designers to consider:

1. the current design context;
2. relevant stakeholders;
3. design intentions;
4. potentially unethical situations created by the design;
5. which consequences and risks the design team should take responsibility for.

Rather than treating ethics as a final checklist, we used these questions to identify risks that became more visible as Borrowed Eyes evolved from anonymous visitor traces into paired, group and live social interaction.

Reference:  
[Ethics for Designers — Ethical Disclaimer](https://www.ethicsfordesigners.com/ethical-disclaimer)

---

## 1. Current Design Context

Borrowed Eyes is designed for use in a physical art gallery.

The current design includes different levels of social participation:

- independent exploration of visitor-created perspectives;
- **Blind Eyes**, where two visitors exchange information and interpretations;
- small-group collaborative artwork finding;
- **Live Gallery Chat**;
- **Leave Your Eyes**, where visitors create content for future participants.

The system therefore involves not only interaction with artworks, but also communication between visitors, visitor-generated content, possible account/profile data, and participation in a shared public environment.

---

## 2. Stakeholders

Relevant stakeholders include:

- participating gallery visitors;
- visitors who prefer not to participate;
- quieter or socially anxious visitors;
- children and families;
- visitors with mobility, sensory or cognitive accessibility needs;
- gallery staff and facilitators;
- artists and artwork rights holders;
- the project/design team;
- future visitors who may encounter previously created content.

Ethical decisions therefore need to consider people beyond the immediate user completing the activity.

---

## 3. Design Intentions

Our design intentions are to:

- support personal interpretation without implying that there is one correct meaning;
- help visitors encounter different perspectives;
- encourage closer observation of physical artworks;
- offer different levels of social participation;
- avoid forcing direct interaction with strangers;
- keep digital interaction secondary to the physical gallery experience;
- allow visitors to contribute perspectives for future participants.

These intentions are positive, but they do not guarantee positive outcomes. The following sections identify situations in which the design could create harm, pressure or exclusion.

---

## 4. Social Pressure and Participation

### Risk

The newer design introduces direct interaction through Blind Eyes, team activities and Live Gallery Chat.

Visitors may feel pressure to reply, continue a conversation, meet another participant, or express an interpretation when they would prefer not to.

Our survey reinforces this concern: only a minority of respondents reported feeling confident sharing interpretations with other visitors, and some participants were concerned about communication difficulty or social pressure.

### Design response

- participation should remain optional;
- visitors should be able to choose different levels of social interaction;
- a Solo / independent pathway should remain available;
- activities should clearly communicate duration and expectations;
- users should be able to leave an interaction without penalty.

### Remaining concern

A technically optional activity may still feel socially compulsory if the interface strongly rewards group participation or makes solo participation appear secondary.

---

## 5. Unequal Participation and Dominant Voices

### Risk

Group interaction does not automatically create equal participation.

Round 3 Face-to-Face testing showed that a quieter participant found it harder to speak up, even though they still contributed to the task.

Dominant participants may shape group decisions, interrupt others, or cause less confident visitors to withdraw.

### Design response

- provide complementary clues so different members have useful information;
- design prompts that create opportunities for multiple perspectives;
- avoid assuming that equal speaking time is necessary for meaningful contribution;
- allow low-verbal or text-based contribution where possible.

### Remaining concern

Structured participation can help, but excessive turn-taking rules may make the experience artificial or uncomfortable.

---

## 6. Partner Dependency and Non-Response

### Risk

Blind Eyes depends on another participant responding.

Survey respondents identified an unresponsive partner as a concern. If one person stops responding, the other visitor may be unable to continue the activity.

This creates a dependency that does not exist in a purely individual gallery experience.

### Design response

Possible safeguards include:

- clear response expectations;
- the ability to leave or rematch;
- fallback clues if communication stops;
- an independent route to continue the activity.

### Remaining concern

The system should not punish or blame a participant who stops responding, since they may have legitimate reasons for leaving.

---

## 7. Privacy, Accounts and Personal Data

### Risk

The latest digital flow includes account/login and profile features.

Persistent accounts may create unnecessary collection of personal information, activity histories, or identifiable contribution records.

This creates greater privacy risk than the earlier anonymous paper prototype.

### Design response

The final prototype should minimise data collection and clearly distinguish between information needed for the experience and information that is optional.

Where possible:

- allow guest participation;
- avoid displaying unnecessary personal information;
- keep contributions anonymous or pseudonymous;
- provide clear control over what is shared publicly.

### Remaining concern

Even anonymous contributions may become identifiable when combined with profile, location or activity history.

---

## 8. Live Gallery Chat and Unwanted Contact

### Risk

Live Gallery Chat creates additional risks that were not present in the original asynchronous concept.

Possible issues include:

- unwanted messages;
- harassment;
- inappropriate content;
- repeated contact;
- disclosure of personal information;
- pressure to meet strangers in person.

### Design response

A deployed system would require:

- reporting and blocking functions;
- moderation rules;
- clear community expectations;
- controls over who can contact whom;
- minimal exposure of personal information.

### Remaining concern

Moderation itself introduces questions about who decides what is inappropriate and how legitimate disagreement is distinguished from harmful behaviour.

---

## 9. Visitor-Generated Content and Moderation

### Risk

Leave Your Eyes allows visitors to create clues, visual fragments and interpretations for others.

Content may be:

- offensive;
- irrelevant;
- misleading;
- personally identifying;
- intentionally disruptive.

Anonymous participation may reduce social pressure but can also reduce accountability.

### Design response

- keep contributions artwork-specific;
- provide reporting mechanisms;
- apply clear content guidelines;
- allow inappropriate content to be removed;
- avoid ranking interpretations as objectively correct or incorrect.

### Remaining concern

Over-moderation could remove unusual or minority interpretations simply because they differ from dominant viewpoints.

---

## 10. Interpretive Influence and Anchoring

### Risk

Showing another visitor's interpretation too early may influence the current visitor before they have formed their own response.

It may also create the impression that an earlier or popular interpretation is more authoritative.

### Design response

A principle retained from earlier iterations is:

> **Independent interpretation first.**

Where relevant, visitors should have space to form their own response before seeing another person's interpretation.

The design should also avoid presenting agreement as the goal.

### Remaining concern

Popularity metrics, ratings or highly visible comments could still create a majority effect even if interpretations are shown later.

---

## 11. Accessibility and Physical Gallery Space

### Risk

The interaction asks visitors to move through the gallery, inspect artworks, communicate with others and sometimes use a mobile device.

This may disadvantage people with:

- mobility limitations;
- visual impairments;
- hearing impairments;
- cognitive or sensory access needs;
- limited confidence using mobile technology.

Group activity could also contribute to crowding or obstruct non-participating visitors.

### Design response

The experience should:

- avoid requiring one fixed physical route;
- support alternative clue formats;
- allow sufficient time;
- avoid requiring rapid movement;
- consider screen, text and interaction accessibility;
- respect shared gallery space.

### Remaining concern

The current formative testing has not included a sufficiently diverse accessibility sample, so accessibility cannot yet be claimed as validated.

---

## 12. Mobile Attention and Physical Artwork

### Risk

A central project goal is to support engagement with physical artworks.

However, features such as chat, profiles, clues and team interaction could increase screen time and shift attention away from the gallery.

### Design response

Digital interactions should remain brief and should repeatedly return attention to the artwork through:

- searching;
- observation;
- comparison;
- re-observation;
- physical movement.

### Remaining concern

The latest digital interface has not yet been fully evaluated for actual screen time or attention competition.

---

## 13. Location and Gallery Safety

### Risk

Live and collaborative activities may depend on knowing whether a visitor is physically inside the gallery.

Fine-grained location tracking could introduce unnecessary surveillance or movement-history collection.

### Design response

The design should use the minimum location information required.

Where possible, gallery presence or room selection should be confirmed without storing continuous movement histories.

### Remaining concern

The final technical implementation will determine whether location data is actually collected and how sensitive that data becomes.

---

## 14. Artwork Photography and Rights

### Risk

Borrowed Eyes uses visual fragments of artworks.

Photography and image use may be restricted by gallery rules, copyright conditions or artist rights.

### Design response

A public implementation should:

- follow gallery photography policies;
- use authorised images where necessary;
- provide attribution where required;
- avoid assuming that every artwork can legally be photographed or redistributed.

---

## 15. Responsibilities We Accept as Designers

Using the Ethical Disclaimer framework, we consider the following to fall within our design responsibility:

- avoiding unnecessary collection of personal data;
- keeping participation voluntary;
- providing alternatives when social interaction fails or becomes uncomfortable;
- reducing opportunities for harassment and harmful content;
- supporting quieter participants;
- avoiding interface choices that imply one interpretation is correct;
- keeping attention on the physical artwork;
- considering accessibility and non-participating gallery visitors;
- clearly communicating activity expectations;
- documenting known limitations rather than overstating what testing demonstrates.

Some risks, such as institutional gallery policy and final production-level data security, would require collaboration with gallery staff and technical stakeholders. However, identifying these dependencies remains part of our responsibility as designers.

---

## 16. Ethical Principles to Preserve

The following principles should remain visible in future iterations:

1. **Participation is optional.**
2. **Different levels of social engagement should remain available.**
3. **Independent interpretation should be protected where appropriate.**
4. **Disagreement is valid and should not be treated as failure.**
5. **Visitors should control what they share.**
6. **Personal data collection should be minimised.**
7. **Visitor-generated content requires moderation and reporting mechanisms.**
8. **Quieter participants should have meaningful opportunities to contribute.**
9. **Technology should redirect attention to the artwork rather than dominate it.**
10. **Accessibility and the experience of non-participants must be considered.**

---

## Limitations and Ongoing Ethical Review

This ethics analysis reflects the current design and formative evaluation.

Several ethical questions remain unresolved because the system has not been deployed publicly at scale. These include long-term moderation, real account data, location handling, accessibility across diverse visitor groups and actual behaviour in a busy gallery environment.

The Ethical Disclaimer is therefore treated as a **living document** that should be revisited as the prototype and deployment context change.

---

## AI Use

Generative AI was used to assist with organising documentation and language editing. Final ethical interpretations and design decisions were reviewed by the team.