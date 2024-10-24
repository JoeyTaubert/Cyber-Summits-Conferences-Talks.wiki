# Global AI Threat Landscape
Kate Naunheim - Senior Consultant Director @ Palo Alto Unit 42
Ryan Linn - Exec Dir of Cyber Threat Management @ Wells Fargo

### Tools Used
* MITRE ATT&CK
* MITRE ATLAS
* Voice deepfake (missed the name)

## Risks Arising From Use of AI
The time frame for adopting AI is much shorter than adoption of other technologies. It comes with risks and opportunities.

* Shadow IT is exploding, employees are using gen AI without consistent guardrails.
* Increasing attack surface in the cloud
* AI Risk - Governance policies need to be established defining what is acceptable and what is prohibited
* Data Exposure - Lack of visibility into what data is piped in and out of LLMs
* Least Functionality - Every additional tool presents another attack surface

* AI could be used to more rapidly perform recon/data analysis
* AI Net New Attacks - Phishing campaigns leveraging AI to identify system weaknesses?

## Threats Arising From Use of AI
* AI can be used to accelerate and scale attacks
* AI can find new attack vectors (e.g. finds an issue in a common library)
* Voice deepfakes, phishing that doesn't have bad grammar
* When given access to desktops, AI can execute many simultaneous attacks (via accelerated data collection)
  * Precision attacks vs. crime of opportunity

* There is a lot of bad code on the internet (PHP) and an AI may give vulnerable code because of this
* OWASP Top Ten for LLMs

* JPGs have a footer where you can put malicious code
  * Asking AI to code this can work if jailbreaking outside the restrictions

* LLMs are usually Python on the back stitched together with pickling
  * pickle has many available exploits to achieve RCE

## Protecting Against AI-powered attacks
* Most AI attacks are building on classic attacks, but this could change
* Remember TTPs, as they will still apply
* Tools as well, mostly the same as classic attacks

* Use an ATT&CK navigator to fingerprint techniques
  * Apply mitigations

* Protecting AI is like protecting other components

## CISO Checklist
1. Develop an AI AUP
2. Perform a discover exercise to scope AI
3. Identify an allowlist for specific AI tools AND ENFORCE IT
4. Control browser extensions and tooling
5. Develop and manage a register of AI risks

AI can solve more problems than it creates

AI tooling to combat AI threats.


# Ransomware Threats in the Age of AI
Shane Stansbury - 
Billy M. Evans, Jr. - COO @ Kivu Consulting
Matt - Lawyer/Partner @ Kistange

## Deepfakes
Recorded 3 mins of video, AI processed for 5 minutes, provided a text prompt. Got an insanely good result. 

## Offense
Ransomware is a business model. There are teams handling the different stages of the attack. Some of these stages need less resources and less individuals.

Usually affects smaller businesses. The big ones in the news are the outliers, but are more targeted. AI will run large scans to find opportunities for initial access. 

Spearphishing - AI is making it really difficult to detect. We used to be able to tell by the naked eye, but it is not viable anymore. AI systems to detect MALICIOUS AI generated emails. Some people are using AI to generate legit emails.

AI can help with threat actor research on your company (revenue, insurance, etc), which can influence their negotiation strategy. We now have a third party at the negotiation table.
>💡 See what LLMs know about your company

AI calls for harassment purposes. 

Fake MFA prompt email/notif > soon after AI phone call to user about suspicious activity > leads to compromise

## Defense
One huge issue is that small businesses do not have the resources to stand up AI defenses like larger companies would. If they are having trouble with MFA how do they implement an AI safeguard??? 

There is a lot of thought that goes into IR. What effect would AI have if entrusted with IR responsibilities?

AUP - Preventing employees from using AI at will, or accidentally becoming an insider threat

AI to train users on a more personal level.

When investigating a company after an incident, they look at what your policies are, and how you implemented them.


# AI Cybersecurity Enablement Techniques
Brinnae Bent - Duke Grad & Professor
Dr. Michael Roman - MAXISIQ Executive Director
Michael Reiter - CompSci Professor
Vinay K. Bansal - CTO @ Cisco

## Using AI In the Org
* Understanding how to leverage AI to make outputs better for employees
* Using the AI that is built into tools we use
* Finding out what workflows/frameworks can be automated safely and effectively with AI
* Developing your own AI/LLM for internal use
  * Need to worry about data leakage from prompt injection, jail breaking, etc
  * Providence of the data used to train these models, avoiding poisoning
* Does your model have privileged access to the data it is being trained on. 
* The same way we taught developers how to write safe web apps, we need to teach developers how to write safe LLMs

* AI will make attacks more sophisticated, so defense needs to also use AI to become more sophisticated
* Agents controlled by AI could find vulnerabilities/misconfigurations for you
* honeyword - fake credentials that, if ever used, would indicate a breach
  * Use AI to generate these artifacts that are more convincing than human created artifacts

GAN - Generative model and discriminator that trains each other. Generator tries to fool the discriminator.



<!---
# Presentation Title
Author
### Tools Used
* Tool - Description
## Subtopic 1
## Subtopic 2

✅
❌
>💡 