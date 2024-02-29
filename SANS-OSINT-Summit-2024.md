# Helicopters of DC
By: Andrew Logan

Government Accountability Office (GAO) - Made a report about what helicopters they fly and where they fly them. 

Federal Aviation Administration (FAA) has a SWIM system data feed. They have a LADD (Limiting Aircraft Data) policy. 

ICAO is a 6-digit hex code that is the "primary key" to the airplane in the database. 

ADSBExchange used to be a good database for helicopter OSINT. ALso can pay for FlightAware, and flightradar24. 

Better free option came out:
* TheAirTraffic
* ADSB.fi
* airplanes.live
* ADSB.lol
* ADSB.one

OpenSky is a good option for research,

ADSB.im is an image you can use to contribute to the data feed. 

No API for historical data. 

Federal regulations have an exemption for military and government craft being tracked. 

MLAT is a technology flight aggregators use to calculate older transponder codes. 

![image](https://github.com/JoeyTaubert/Cyber-Summits-Conferences-Talks/assets/71150744/ef73633e-c778-4116-a888-f8bcc471068a)


# The Impact of AI With OSINT
By: Chris Poulter

## OSINT Emergent Technologies - Generative AI
Capable of creating new data based on the patterns it has learned from massive amounts of existing data

AI models generate content like text, images, music or video.

LLMs are the hype, but there are other models. 

You can prompt ChatGPT to create an intelligence briefing for world events, like Israel Hamas war. You can also using plugins to point it to different sites to scrape from.

It can also be used for Terrain Mapping purposes. "Generate an overpass turbo query that shows the major waterways and land bridges within Malaysia's borders". The resulting query can be put into [https://overpass-turbo.eu/](https://overpass-turbo.eu/)

Can also do stuff with Shodan. "write a shodan query URL that finds IOT devices close to 30.94529,121.90515"

DFIR log analysis is a huge advantage that AI can provide us with. We can upload a (sanitized) log file and tell ChatGPT to analyze the log for signs of unusual behavior from a DFIR perspective. 

You can also tell ChatGPT to build you a website with certain things in it. 

We can also provide ChatGPT with a real-life image of a location, and it will help us find out where it might be taken.

You can also use ChatGPT to write a facebook comment you can inject client-side and take a screenshot. 
