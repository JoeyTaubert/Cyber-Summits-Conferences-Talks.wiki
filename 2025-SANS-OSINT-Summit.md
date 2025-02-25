# Keynote: The Power of OSINT
Andrew Borene - Exec Dir @ Flashpoint

* OSINT enables real-time insights, which is not characteristic of classified intelligence
* OSINT tracked troop movements, debunked information, and exposed war crimes in the Ukraine-Russia war.

OSINT needs to be a profession, not just a practice


# Finding Threat Actor Infrastructure
Steven Harris - Certified SANS Instructor

1. SSL Certificates 101

2. Attribution

3. Finding Hidden Infrastructure

4. Internet level hunting with **ZGrab2**


* Security certificates are really useful for attribution
* The SSL certificate logs ([crt.sh](https://crt.sh)) also expose parts of an org's infrastructure that we may not otherwise know about (mapping subdomains)
* Seemingly unrelated subdomains can share IP addresses, showing that they are related
  * Also can see the employees for a company on LinkedIn and identify any overlap suggesting that two companies are related

SNI (Server Name Indication)


# Processing Data Gathered From OSINT
Matt Gorman / Prae, LLC

![image](https://github.com/user-attachments/assets/bcf3db0b-a18b-4962-b7ee-e5a9ce3f2c0c)

![image](https://github.com/user-attachments/assets/2e08ed6c-06d1-467f-ac70-71130dcbbec2)

![image](https://github.com/user-attachments/assets/97744291-1eb8-49d7-a308-e3c59c5914e0)

The main point is that data science tools can also be used for processing data gained from OSINT. 

# Back to Basics
David Wells / ShadowDragon

Two types of OSINT investigations:
* Entity Enumeration
  * Generally immediate feedback
  * Workflows are repeatable
* Monitoring
  * Requires waiting for the target to generate activity
  * Sometimes similar workflows

![image](https://github.com/user-attachments/assets/68cf1c3c-3993-4227-b5e6-07a075991775)

![image](https://github.com/user-attachments/assets/a0d28d6c-7543-4fe8-a7b9-6fcecd505a21)

![image](https://github.com/user-attachments/assets/8d6f80ba-c03e-4b81-bdff-ab4de329be7b)

![image](https://github.com/user-attachments/assets/2415da4b-b42f-47ae-81ed-a5e800e767d0)


# Shadow Hunting

Across several breaches, linking together data points to find commonalities between records. Using entity graphs works well for this. (Think M365 incident graphs)

Cookies files are challenging because of their Mozilla format, its like a blob of data with Epoch timestamps.

![image](https://github.com/user-attachments/assets/2298f19e-af26-4c3a-810f-c4a24bcd82c6)


