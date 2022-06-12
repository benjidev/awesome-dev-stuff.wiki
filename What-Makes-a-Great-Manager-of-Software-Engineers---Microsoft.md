https://www.microsoft.com/en-us/research/publication/what-makes-a-great-manager-of-software-engineers/

https://www.microsoft.com/en-us/research/uploads/prod/2018/06/kalliamvakou-tse-2018.pdf

https://ieeexplore.ieee.org/document/8094304

This is my personal summary of Academic research from Microsoft into the attributes that make a Great Engineering Manager, credit to authors of the research Eirini Kalliamvakou, Christian Bird,
Thomas Zimmermann, Andrew Begel, Robert DeLine, Daniel M. German.

# The Framework

Through interviews with current employees of Microsoft the researchers identified 15 attributes, and grouped them into Enablers, and Functions across different levels of interactions.

## The Enablers

The two enabling attributes of a "Great Manager" are "Is Available" and "Is Technical". Not much is said in the study about "Is Available" as it reasonably self explanatory, a manager who is stretched too thin to be responsive to their team cannot do the job well. "Is Technical" is discussed in some detail but the essence of the finding is that they should be technical enough to enable the other attributes but do not have to be the most technical person in the team. They went further by stratifying managers into "Technical Managers" and "Social Managers" and indicated that the social aspect of management was more important than the technical. i.e. A Manager with excellent social skills and average technical skills was better than the reverse, one with excellent technical skills and average social skills. In the ranking of attributes "Is Technical" came 14/15. Example of technical enough, would be able to understand the issues in the team to be able to advocate on their behalf, to be able to guide the teams towards desired outcomes, and to be able to clear the path to execution.

## The Levels of Interactions

The study grouped the attributes into two levels of interaction, With the Individual and With the Team/Organisation. 

## The Functions of a Manager

The study grouped the attributes (excluding the two enabling attributes of being available and technical) into three functions of a manager: Cultivating, Motivating, Mediating. 

![a visual representation of what is discussed clearly in the rest of this summary.](https://github.com/benjidev/awesome-dev-stuff/raw/master/images/MS%20great%20managers%20research/MS%20great%20managers%20framework.png)


# The attributes
## Cultivating the Individual

Cultivating the individual (and the team) grows effective decision making skills, getting an engineer from good to great.

### Enables Autonomy
Engineers should be seen and treated as experts in their fields, given as much scope as possible to own decisions on tasks and tools. Manager gets involved in **Guiding the team** and **Driving Alignment**. Collectively the team should decide on Coding Conventions and development process. Trust and support the teams decisions.

### Supports Experimentation
Experimentation is crucial for developing new skills, both from an individual and a team practice level. Experimentation must be safe, i.e. both technically safe from a bugs & tech debt perspective but also psychologically safe, it should be fine if an experiment fails.

### Grows Talent

The first two attributes autonomy and experimentation support growing talent. Other ways to grow talent: Provide challenging work; providing timely and actionable feedback; Creating experiences for engineer to learn on the job ^(how is this different from provide challenging work?); Suggests relevant training

## Cultivating the team

### Builds the team Culture
Demonstrate the rules, norms, and habits of the team, and create “what this team believes in” with input from the team.

_“We have a culture of openness in the team; very open conversations about what works and what we should improve.”_

Another example attitudes towards quality _"Messaging to the team that ‘our goal is to ship a product with 0 known bugs’ is a very aspirational goal, but it should be everybody’s goal. ... there should be no concept in people’s head that it’s okay to ship with bugs."_

### Guides the team
Coaching developers on quality aspects; implementation decisions are left to engineers, but the manager ensures that software quality aspects like reliability, scalability, availability, and extensibility are considered. Keeping the Autonomy attribute in mind, asking open ended questions which guide the team to an outcome is a good approach, help the engineer build independent decisions making skills. Team must be convinced by the direction otherwise moral will drop. 

## Motivating the individual

### Promotes fairness
Show appreciation for the engineers contributions, Holds self accountable for teams progress, "public praise; private correction" this builds trust, and safety allowing engineers to be candid with challenges. Public appreciation, e.g. email to team and to upper management helps build engineers profile in the org. Related to concept of _Perception of procedural justice_ (from other literature) which is correlated with job satisfaction and with performance.

### Builds a relationship with each team member
Care for your engineers as people. Knowing about personal interests beyond work helps create common ground and empathy between the developer and the engineering manager; it contributes to motivate engineers, and helps build trust with the engineering manager. Related to concept of _Employee perceived fit_ (from other literature) which has been found to correlate to organizational commitment, job satisfaction, and turnover intention.

### Recognizes individuality
Understand each engineer’s strengths and weaknesses, value diverse perspectives in the team, and fine tune the definition of success to each individual’s talents and interests.  Tailor the work to the interests and skills of the engineer, and build a team with complementing skills.

_“discover what is unique about each person and then capitalize on it”_

`To me this is the flip-side of the coin to Builds a relationship with each team member, with this one having a particular focus on work preferences, skills, and has a more actionable aspect to it.`

## Motivating the team

### Maintains a positive working environment - No. 1 Attribute.
Provides flexibility to balance work and personal life, energize the team through organizing events, celebrate team successes, and ensure good morale.  

`Used to be lunches and cakes, how to do this with a covid shy team.`

One example is the flexibility to achieve work-life balance; it signals a manager personally interested and invested in the well-being of the engineer beyond the professional level. A second example of maintaining a positive working environment is energizing the team. One of the managers mentioned that the general feeling in the stand up meetings shows the team’s health. Finally, echoing the trait of showing appreciation on the individual level, managers pointed out that celebrating team successes is good for morale, and linked it to job satisfaction.

Engineers also described the importance of having a positive working environment, sometimes even more so than the work they do.

Related to _Employee perceived fit_ (as discussed earlier) found to correlate to organizational commitment, job satisfaction, and turnover intention

### Inspires the team
Be viewed as a leader, respond in situations individually rather than have general approaches, and demonstrate passion about their work, their team, and the company.

* This attribute was more valued by managers than engineers. :) 

## Mediating for the individual

### Clears path to execution
Shield the engineer from randomization, remove distractions and blockers, and help to resolve issues or conflicts.

Any type of interruption can be detrimental to the engineers’ productivity

"Giving [engineers] the space to focus is important, just be the person that tells other people to go away. Defend their time"

Developers and managers see the great engineering manager shielding the team from changing requirements (“randomization”, in corporate lingo), and manage upwards to negotiate workload. Through insulation from randomization, the engineering manager helps the team maintain its collective flow and performance.

Is relentless in removing obstacles for the team.

## Mediating for the team

### Facilitates external communication

Act as a buffer with other teams and managers, negotiate what the team can provide when, and mediate their own team’s requests to other teams.

In facilitating communication with external entities the manager is not bypassing the engineer or limiting their autonomy; the manager is instead using their status and connections to achieve results on behalf of their team. Another form of external communication is meetings with upper management, where the engineering manager represents the team.

### Drives alignment
Share information about higher level context, explain the business intent for the product/service, create a mission
with input from the team, and set clear goals for the trajectory.

_“They have to know and believe in it, it’s about what our
mission is and why is that important, why does it matter.”_

The engineers’ focus is on implementation details and
delivery of features; there lies a risk that the goals they see
are removed from the strategic vision of the organization
because they are unaware of business drivers. The great
engineering manager actively drives alignment between
individual output and the organizational scope. By sharing
strategic information about goals, and clearly explaining
the intent and desired outcome, the engineering manager
ensures that effort is channeled in the right direction, and
that engineers know enough to make informed decisions as
part of their autonomy on implementation.

# Relative importance

As per the research the relative importance of the attributes as viewed by the research participants:
![Atributes ordered from most important to least, Positive work environment, grows talent, enables autonomy, promotes fairness, recognizes individuality, inspires team, supports experimentation, clears path to execution,  drives alignment, builds culture, guides team, is available, facilitates interaction, is technical, builds relationships.  ](https://github.com/benjidev/awesome-dev-stuff/raw/master/images/MS%20great%20managers%20research/MS%20great%20manager%20relative%20importance.png)


