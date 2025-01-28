# Day 1: New2CTI
## Ransomware Syndicates: Cartels or Twisted Tech Unicorns?
Dr. Ferhat Dikbiyik

![image](https://github.com/user-attachments/assets/d04555aa-0d46-487e-b1ae-cec8e83dffa0)

Ransomware groups do market analysis on their victims in order to demand the maximum possible ransom. They also may justify their actions as "security services" for the affected organization.

Most ransomware groups we see today did not exist one year ago. New groups can rise to #1 (by most published victims) in just a few months.

Ransomware affiliates also transition between groups frequently. 

Attack on Change Healthcare changed the dynamics of the ransomware business. 8% of ransomware victims are in healthcare and this number is increasing.

![image](https://github.com/user-attachments/assets/a5d72779-ed1b-4716-ba12-395f34f44c17)

Top attack vectors:
1. Exploiting Vulnerabilities (think MOVEit)
2. Phishing & Social Engineering (close to #1)
3. Credential Stuffing
4. Open RDP/SMB/VPN Connections

![image](https://github.com/user-attachments/assets/840789b8-5611-4301-8a81-da679c42471d)

* Need to be proactive
* Focus on making yourself less of a target
* Use a good backup strategy

## Dissecting the Cicada: In the shadow of the Black Cat
Nicklas Keijser

Mattias Wahlen

Attack path of Cicada3301 ransomware

![image](https://github.com/user-attachments/assets/e3558201-4444-4328-897c-e9c21a1b041f)

IoCs:
* 91.92.249.203 - Initial compromise IP
* 109.107.173.60 - C2

Reverse Engineering the ransomware
* Used DIE (Detect It Easy) for static analysis

>💡 Note on Rust malware: Rust binaries can be easily compiled to work on different CPU architectures

When they run the ransomware, it requires a key. They also use strange extensions, but the same binary will use the same extension.

When it comes to ESXi ransomware, they usually want to shut down the virtual machines so that they can erase the snapshots. BlackCat and Cicada3301 use similar techniques to achieve this:

![image](https://github.com/user-attachments/assets/9099bffa-1cc1-4649-b889-88b576af6c8f)

![image](https://github.com/user-attachments/assets/395538ac-721c-4e18-a818-bf92160d5b97)

## The Pyramid of Pain and IoCs
Eli Woodward

![image](https://github.com/user-attachments/assets/fbe399f2-7579-43d7-9f2a-f0cbca63ccff)

>💡 Created by David J. Bianco

Alert workflow

![image](https://github.com/user-attachments/assets/94b847ae-9762-424b-abb5-f411d76451dc)

![image](https://github.com/user-attachments/assets/93492332-a8ca-4933-ac98-e06885d0302a)


## Building the CTI Brand 
Ryan Miller & Matt Brady - Target

A brand is the experience and reputation you cultivate both internally and externally. Also includes communication between teams. Establishes **trust**. 


Defining the Brand
* Mission (Priorities)
  * Define a mission to provide a clear goal for the CTI team
* Deliverables
  * Stakeholder requirements?
  * Creating intel that is productive

Core Elements
* Reliability
  * Generating good data
* Consistency
  * Repeatability through defined processes
* Scalability
  * Automation
* Proactivity
  * Ability to respond and anticipate
  * Threat profiles

Relationships
* How you handle partnerships with internal/external stakeholders

![image](https://github.com/user-attachments/assets/bcbc848c-b503-491e-9ad4-065169755b20)


Creating Value
* How we ensure the stakeholders see relevance of CTI
* Identify audience
* Define problems to solve
* Use a built-in feedback loop to increase value in the future
* Able to explain in simple terms

Delivering on Expectations
* Feedback loops
* Metrics & Reporting
  * Metrics like how analysts reduced risk across the org, not just showing what analysts did
  * Collection (what intel are we collection)
  * Detection (how much of that intel is actionable)
  * Volume & Trends
  * Highlight gaps
  * Team objectives
* Continuous improvement

# Day 2: CTI Summit

## Your Mental Health and Wellbeing: Combating the Adversaries of Stress and Burnout in Cybersecurity
Dr. Daniel Shore

Theory of Intrinsic Motivation
* Autonomy
* Belonging
* Competence

Intrinsic motivation leads you to WANT to work MORE

![image](https://github.com/user-attachments/assets/d287f0db-d4c4-4533-9476-682e3963453d)

Autonomy
* Control over your actions and choices
* Sense of ownership

Belonging
* A sense of connection
* Feeling valued and supported by others

Competence
* Feeling proficient and effective at what you do
  * You may not feel proficient at EVERYTHING you do
* And getting feedback that validates your proficiency
* Competence = CONFIDENCE

How to build autonomy:
* Identify and set a boundary for a day
* Choose emotional transparency with a confidante
* Take an hour to develop a skill you're excited to develop
* Separate your work and living space more
* Slow down for 5 minutes during a rush

How to build belonging:
* Deepen a connection with one person you're already connected to
* Get to know them before you need them
* Ask for someone's perspective/be curious 
* Share a success and lesson learned

How to build competence:
* Appreciate the early victories (success happens along the way)
* Ask for support
* Take time to improve a skill
* Shift from failure to setback, and setback to next time
* Own and share how you're feeling


## What a Cluster
Jono Davis

Attribution challenges
* Attribution is hard
  * Too many threat actor names
  * Open source is a great resource
  * We don't talk to each other enough (soiled intel)
  * Overclustering leads to inaccuracies and slowdowns

![image](https://github.com/user-attachments/assets/f92ed14f-1d14-4192-9457-cd4f35fa8586)

![image](https://github.com/user-attachments/assets/0d3eb423-8084-493c-9a13-67de819c266a)
>💡 Due to resemblances in code, Jono says it is very likely the same threat actor. I would argue we can't assume this, as attackers may just be sharing tools, or purchasing tools from the same source.

![image](https://github.com/user-attachments/assets/17608c82-812a-4141-b64f-d7bc5391b9ba)
>💡 We have all sorts of names for similar combinations of TTPs, suggesting they are either all related in some way, or could be the same actor

Attribution Assessment Process

![image](https://github.com/user-attachments/assets/4e20c25a-d4c0-4b9d-8465-d3e2351b73af)

## Startup Mindset for CTI

MVP - Minimum Viable Product
>💡 Instead of writing a report draft, self reviewing multiple times, sending to multiple other organization members for review, then getting your final draft, develop the MVP draft and send around/group review. MVP saves time otherwise spent on perfecting something that will be changed in the next iteration anyway. 

![image](https://github.com/user-attachments/assets/eceedf64-95b7-40c6-89c0-aa41df4cb009)

## Attack Trees
* Gert-Jan Bruggink
* Sherman Chu

Attack trees visualize attack scenarios and help us make informed decisions.

Made up of nodes & leaves that visualize relationships.

![image](https://github.com/user-attachments/assets/4ce968dd-9216-4d73-a700-a0459946634c)

![image](https://github.com/user-attachments/assets/cafdd79e-6060-4d69-8e5d-caac4f8bcf24)

Useful to model out different scenarios, also can be used in communication to stakeholders.

# Leveraging Human Tactics in Forensic Investigations
* Eliska Puckova
* Julien Mascaro

HUMINT - Human Intelligence
* Gathering info from human interactions
  * Relies on trust and interpersonal skills

CyberHUMINT 
* HUMINT adapted to the online realm
* Active engagement with online sources
* Relies on trust and OPSEC
* Leverages online anonymity

Can use CyberHUMINT to lower the guards of attackers and infiltrate their infrastructure (gain access to their communication channels).

CyberHUMINT is a strategic advantage when used to obtain privileged information and fill in intelligence gaps.
* Anticipate threats
* Enhance incident response
  * Deepens understanding of adversary
* Counter adversary activity

CyberHUMINT operations need to align with laws in your country. (Legal Considerations when Gathering Online Cyber Threat Intelligence and Purchasing Data from Illicit Sources - US DOJ)

Risks that must be addressed before HUMINT operation:
* Operational
* Legal
* Ethical
* Reputational

OPS Framework
1. Determine Your Needs
* Understand relevant of your operation and define objectives
2. Draft Framework Documents
* Determine necessary documents to frame your operation
3. Discuss With Stakeholders
* Gain necessary approvals
4. Develop Operation Infrastructure
* Set up non-attributable infrastructure and tools
5. Craft Your Operation

OPS Documents:

![image](https://github.com/user-attachments/assets/20d173ef-5eb4-4681-abab-f6ae30d64db0)


Sock Puppets - Believable online personas used to engage with your target
>💡 Make sure this persona has a consistent backstory. It may need a presence across multiple platforms and a history of posting, commenting, etc.

Targeting a specific culture means learning about the culture, language, slang, trends, etc. 

Keep track/document the creation process and activity of your sock puppets.

Example sock puppet:

![image](https://github.com/user-attachments/assets/e6a61ddc-ca2f-4d95-ae73-d8944e5fcc39)

![image](https://github.com/user-attachments/assets/1e61fe51-d1c9-4a23-8fd1-695af17090d4)

![image](https://github.com/user-attachments/assets/39b33304-59f8-4a5d-af4a-b402a447fcd0)

MICE Framework - Why someone would be willing to do something they wouldn't normally want to do:
* M - Money
* I - Ideology
* C - Compromission
* E - Ego
>💡 Or they may just do it for fun, as they get enjoyment out of playing both sides

Building Rapport:

![image](https://github.com/user-attachments/assets/78feab1e-aae1-4736-a00b-aa076e0dfa8a)


Exit Strategies:
* Soft Scenario - You got the info you need so it is time to end the relationship without being suspicious
* Hard Scenario - In case it goes bad, erase all tracks and disappear

Hard Scenario (Crisis Checklist)

![image](https://github.com/user-attachments/assets/451f3381-f638-4721-b42c-0a3fb48dfd47)
