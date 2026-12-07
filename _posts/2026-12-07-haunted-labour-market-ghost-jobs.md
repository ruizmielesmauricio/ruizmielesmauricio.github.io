---
layout: post
title: "The Haunted Labour Market: How Ghost Jobs Scar Jobseekers and Distort Economic Indicators"
date: 2026-12-07
categories: [Data Analytics, Labour Market]
tags: [Ghost Jobs, Ireland, Python, NLP, Job Market, Research]
description: "An investigation into ghost jobs, jobseeker experiences, recruitment data and economic indicators, including an analysis of 18,627 Irish-labelled vacancy records."
---

# **The Haunted Labour Market: How Ghost Jobs Scar Jobseekers and Distort Economic Indicators**

There are many things that can trigger our anxiety as professionals but there are two that are very stressful: job hunting and ghosting. 

Before we go forward, there are two key factors to consider here: Whether we are getting ghosted deliberately by recruiters or we are getting fooled by jobs that are never meant to be filled. This last escenario is known as ghost jobs and that will be the epicentre of this investigation. 

[Original diagram: genuine and ghost job advertisements versus jobseeker ghosting](https://app.notion.com/p/Ghost-Jobs-in-Ireland-4156d063645a8084bef2f240241a0ea4)

One more thing to consider  is that not all the ghost jobs will ghost you and that some of the actual jobs will do. 

As a professional looking for a new role I have noticed that a vast majority of the applications I have sent have not produced a single answer after weeks. I could not certainly say whether the roles I have applied are genuine or not so I decided to dive into this subject and analyze it from different perspectives: 

Firstly, understanding the current situation in the labour market. Secondly, how this impacts the individual, benefits the companies and distorts economic indicators. Lastly, analyse some of the data available to get a much clearer picture of the situation. 

## Ghost Jobs: An overview of the situation

Ghost jobs are not as surreal as ghosts. They do exist. They are out there and sometimes, more often than not, are almost imperceptible. 

There are no clear guidelines to identify if we are looking at a real or a ghost job. Sometimes we might get a hint if the companies are suspicious but when they come from well established companies, then it is certainly almost impossible to detect them. After looking for a role for a few weeks you might start seeing some jobs closed and reopened with the same details. That is as much as you can get to identify a potential ghost job. Roles that have been opened and reposted after a few days or weeks with the same or very similar descriptions.

There have been some research done on that quantifies this. One of them done in 2024  by Greenhouse who surveyed 2.500 jobseekers across USA , UK and Germany, claims that 18% to 22% of the jobs posted never hired a candidate [[1]](https://www.greenhouse.com/blog/greenhouse-2024-state-of-job-hunting-report). That is 20% of the jobs advertised on the site. A research published in October 2024 using Glassdoor data found that up to 21% of the jobs posted were ghost jobs [[2]](https://arxiv.org/pdf/2410.21771). This study used LLM-BERT to get to this conclusion (BERT is a pretrained Natural Language Processing model that can be used, in this case, to classify jobs posts). 

Both research show similar numbers using different samples and data collection techniques. Both seem to capture the same feeling from jobseekers. This only quantifies the impact of ghost jobs but not the impact on the jobseekers and their mental health. 

## The Mental Impact

Overall, the impact of ghost jobs on the mental health of job seekers has not been firmly established. However, there are certainly negative mental health issues correlated to unemployment. According to a research published in 2023, which  compiled 327 observations from 65 different peer reviewed articles published between 1990 and 2021, there is a small correlation coefficient that links unemployment to negative effects on mental health [[3]](https://onlinelibrary.wiley.com/doi/10.1111/joes.12588). 

So, job hunting is stressful due to different factors for everyone, and that’s without taking into account the socio-economical situation of the individual. Ghost jobs cause fatigue in job seekers and this is something that is not just coming from someone actively trying to land a new eight hours shift five days a week. This fatigue, stress and mental health impact is also mentioned by some other sources. Korn-Ferry mentions in an article posted in September 2026 that, for example, in the US “tech workers, the average [waiting] is 9.7 months, meaning that many are weathering rejections for a year or more. The typical applicant will send in 63 job applications, spending 44 minutes per application—and land just five interviews” [[4]](https://www.kornferry.com/insights/briefings-magazine/issue-76/the-era-of-rejection). Taking this numbers as average, we can say that just applying to jobs take over 46 hours a week. More than a job office role (40 hours a week). From my personal applications,  have applied to 45 jobs a week on average from week 44 to week 48. 

Taking the findings from the research mentioned previously (20%-21%) and the 46 hours calculated above as a baseline, an individual spends 9 hours and 40 minutes applying to 13 jobs that don’t exist. 

So we can start to quantify the time wasted but then, one can only wonder, how much stress did it cause to have that extra load that more likely than not will not answer back? Or worst, how much impact those fake jobs will have in your mental health once they come back as a rejection for no reason?

Each individual going through the job hunting process will have different experiences based on their circumstances, geolocation, as well as the fields they are applying to, metal health balance, among some other factors. So these numbers presented based on the research used as our source, can only be considered as an approximation to the reality and not as an exact depiction of the current status. 

## What’s in it for the companies?

So far, we are just mentioning the impact job seekers face mentally and how much time they can spend on this process. But, now we need to ask, what’s in it for the companies posting this ghost jobs? What do they benefit of?

### The Data Empowering

Nowadays, we all are walking data bearers. For every single service you want to use you need to go online, sign up and agree to terms and conditions that, to be frank, not many people read at all. This is just a requirement that we are forced to tick because if we don’t consent then we don’t get access to that service. Big part of that agreement mentions how all the data we input during the sign up process is kept by the vendor and how they can use it for different purposes after we tick the “*I Agree”* box.

Looking for a job in these times is another full time job. Almost every job offer requires to create an account on the employer’s website where they ask you even the smallest details about yourself. Some even dare to send you personality tests that you need to do if you at least want to be considered. So applying to jobs is a very time consuming task and we are not even aware whether those roles are real anymore. But we still follow the protocol. We provide the data requested. We agree to their T&Cs. This data collection protocol through ghost jobs has turned into “a new evolution in the use of deceit to erode individual privacy” [[5]](https://www.columbialawreview.org/content/ghost-jobs/). 

So, now  we are not just looking for a job, we are not just competing with hundreds -if not thousands- of people for a job, but we are also being used by the companies that collect our data for their own profits. We are now the main source of the harvesting data business. 

I took a couple of this consent contracts the companies provide when jobseekers are applying to jobs and I went through the terms and conditions, as well as I did some research about some key points in the contracts. These two agreements come from big well known worldwide companies. 

Both of these companies would gather personal information beyond the one in the CV. Some of that information outside our basic personal details is: legal status, gender, sexual orientation, eth­nicity, veteran status, physical disabilities among some other.

Both contracts have a few things in common but the most relevant are:

- Do not confirm how long data will be kept for.

- Data could be shared with third parties.

- Use of data to train machine learning models and AI.

One of the two contracts is very clear: the data gathered can be de-identified and sold to third parties. One of the those beneficiaries mentioned in the company’s data processing agreement is Eightfold AI, a company sued in California in January 2026 over the allegation that the service offered by the company in ranking jobseekers to match compatibility with the roles offered is unfair [[6]](https://www.reuters.com/sustainability/boards-policy-regulation/ai-company-eightfold-sued-helping-companies-secretly-score-job-seekers-2026-01-21/). This is not the only case linked to unfair candidates scoring. The Information Commissioner's Office (ICO) of the UK published in 2024 insights about AI models affecting certain candidates. Some of the examples presented by ICO are “allowing recruiters to filter out candidates with certain protected characteristics. Others were inferring characteristics, including gender and ethnicity, from a candidate’s name instead of asking for this information. [[7]](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/11/ico-intervention-into-ai-recruitment-tools-leads-to-better-data-protection-for-job-seekers)”.

So, our data is used for the companies profitability in different ways. They can sell our data to third parties for their own usage. They can use our data for their internal AI training helping them to improve their tools. Lastly, use those AI tools to reduce costs in hiring processes. These reasons allow us to see why using fake jobs can be a profitable practice for some companies. 

### The Fake Growing Image

Harvesting data does not seem to be the only motivation companies have to post non existent roles. 

Posting new openings suggests that companies demands in the labour market are inherently related to their financial growth according to the report “When vacancies become cheap” posted by the Bank of England in November 2026 that states: “*Firms may also maintain active vacancies to signal growth* [[8]](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2026/when-vacancies-become-cheap-vacancy-posting-costs-and-equilibrium-labour-market-tightness.pdf)“

This seems to be confirmed by a research carried by Clarify Capital that claims that 1 out of 5 companies felt the pressure from stakeholders to keep roles open to suggest growing [[9]](https://clarifycapital.com/ghost-jobs). This results come after surveying one thousand companies in the U.S. in 2025. Another research that complements this hypothesis is the one carried by the website [resumebuilder.com](https://www.resumebuilder.com/) that surveyed 1.641 hiring managers and got as a result that 68% of the sample believe that ghost jobs had a positive impact in the company’s revenue [[10]](https://www.resumebuilder.com/3-in-10-companies-currently-have-fake-job-posting-listed/). 

These claims are not just presented by these research but also some other authors are aligned with this premise. Despite not being able to find a direct correlation between company growth and ghost jobs, the results presented in the aforementioned surveys allow to imply that companies experience a financial growth, or at least a perceived one. 

## Ghost jobs impact on economic metrics

Ghost jobs affect not only the jobseekers but also how  macroeconomic metrics like unemployment rates are perceived. There is an intimate connection between job posting and employment rate and is known as the Beveridge Curve. This framework compares how the increase in the job post rate has an inverse relationship with unemployment [[11]](https://www.econstor.eu/bitstream/10419/33802/1/538720255.pdf). Here is an example of how the curve represents the relationship:

[Original Beveridge Curve figure (see Federal Reserve Bank of Richmond reference)](https://www.richmondfed.org/publications/research/economic_brief/2021/eb_21-36)

*SOURCE: Federal Reserve Bank of Richmond *[*[12]*](https://www.richmondfed.org/publications/research/economic_brief/2021/eb_21-36)

The connection between the job postings and employment seems to be obvious but according to Hunter Ng over the past 15 years there has been a phenomena that is causing a breakup between the two variables [[2]](https://arxiv.org/pdf/2410.21771). The author continues to claim that “that ghost jobs can explain the recent
disconnect in the Beveridge Curve” [[2]](https://arxiv.org/pdf/2410.21771) referring to the past 15 years. 

This give us another perspective on how the ghost jobs have a negative impact on society. It is not just about how it affects jobseekers but also how it creates a distorted view of the current state of unemployment. This misperception can lead to countries and policy makers to misunderstand the inflationary process which could misguide them into making legislations that can worsen the inflationary circumstances [[13]](https://www.oecd.org/content/dam/oecd/en/publications/reports/2000/06/the-concept-policy-use-and-measurement-of-structural-unemployment_g17a1412/785730283515.pdf).   

## How are ghost posts controlled?

During these times it is hard to control what is being posted as it is easy to access any online job board and post roles without disclosing the intention to fill the position. However, New York seems to be taking an initiative to control ghost jobs with a bill that as of December 3rd, 2026 is awaiting to be signed by the Governor. This law intends to control job posts from employers with over 100 employees by explicitly posting the intention of filling the role (over or under 90 days or just looking for CVs) failure to comply with those requirements could incur in fines from 2.500$ to 5.000$ [[14]](https://www.nysenate.gov/legislation/bills/2025/S8877). New Jersey has introduced a similar bill that seeks to control ghost jobs in the same way as New York but in this case is directed towards companies with a lower number of employees. This bill is also less restrictive and with much smaller fines in place (ranging from 300$ to 600$) [[15]](https://legiscan.com/NJ/text/S2136/2026). 

Ontario has also taken control of the situation by implementing a bill to control the fake jobs postings where companies must disclose if the company is actively filling or not for the role advertised [[16]](https://www.ontario.ca/document/your-guide-employment-standards-act-0/requirements-related-publicly-advertised-job). 

These 3 approaches are a good way to start. They protect the jobseekers and make the search less traumatic and with a clearer view of the actual roles that are open and when the roles are expected to be filled by. 

In the case of the EU it seems that as of now, there is not an initiative in place to control the situation. I personally could not find any source that shows the intention to improve the state of affairs by the organization nor any of the state members.

## What data tells us about Ireland?

So far, we have looked at what ghost jobs are, how they affect jobseekers and why companies might benefit from posting them. But what about Ireland? Are we experiencing the same situation here? And more importantly, can we actually identify these ghost jobs?

To investigate this, I downloaded data from [Headcount Labs](https://headcountlabs.com/) on **3 December 2026**. The original dataset contained **31,875 job advertisements associated with 23,466 job IDs**, gathered from recruitment platforms and company websites. After cleaning the data, removing irrelevant records and grouping advertisements that appeared to represent the same vacancy, I was left with **18,627 job records from 25,443 advertisements**. This distinction matters because a company might advertise one position on several platforms, making it look like multiple job openings when it could actually be the same one.

**Looking for the warning signs**

I started by creating a series of flags to identify potentially suspicious advertisements. These included jobs with descriptions identical or very similar to others, advertisements with different reference numbers but similar responsibilities, publication dates over a year old, inconsistent dates and language suggesting ongoing recruitment or the collection of CVs for future opportunities. Using Python, I identified **2,956 records with identical-description matches, 1,337 with publication metadata at least one year old and 1,869 with inconsistencies between publication and observation dates**. These flags can overlap, and none of them proves that a vacancy is fake. However, they gave me a starting point to investigate which advertisements deserved a closer look.

![Frequency of observable recruitment warning signs](https://raw.githubusercontent.com/ruizmielesmauricio/Ghost-Jobs/main/figures/01_candidate_indicators.png)

*Figure 1. The most common warning signs identified across the 18,627 job records.*

**Can AI tell us which jobs are suspicious?**

I wanted to go beyond matching identical words. Two advertisements can describe exactly the same responsibilities while using different language. For that reason, I used **Qwen3-Embedding**, an AI model that compares the meaning of written text, to identify **13,330 highly similar pairs of job descriptions**. I then compared information such as locations, publication dates and job reference numbers to understand why these descriptions matched. The results were interesting: **5,345 pairs appeared to relate to different hiring locations, 335 were possible duplicate advertisements across recruitment sources and 576 showed patterns consistent with possible re-advertising**. Another 7,074 remained unresolved.

![Similar job description pair classifications](https://raw.githubusercontent.com/ruizmielesmauricio/Ghost-Jobs/main/figures/02_semantic_pair_classes.png)

*Figure 2. Classification of similar job-description pairs based on their recruitment information.*

But how accurate were these comparisons? To investigate further, I selected **120 pairs** for a second AI review using Gemini: 60 showing possible re-advertising, 30 unresolved cases and 30 different-location examples for comparison. Gemini identified 118 pairs as describing essentially the same type of work, but that exposed an important limitation. Two jobs can have identical responsibilities and still be completely separate vacancies. Think of a company recruiting the same position in Dublin and Cork. The descriptions might match perfectly, but that doesn't make either advertisement a ghost job. In other words, **AI can tell us whether two jobs look alike, but not whether the company genuinely intends to hire someone.**

**What happened when I checked the jobs myself?**

I also prepared a sample of advertisements for manual verification, selecting cases with different warning signs. Of these, **20 advertisements were checked** to see whether their application pages were still accessible. The results were mixed: **12 had accessible application routes, four were explicitly closed and four could not be verified because the pages were unavailable or failed to load**. This is another important distinction. A job that has closed might have been filled, while a page that doesn't open could simply have a technical problem. Neither outcome proves that the employer never intended to hire.

![Manual verification outcomes for twenty reviewed advertisements](https://raw.githubusercontent.com/ruizmielesmauricio/Ghost-Jobs/main/figures/03_manual_verification.png)

*Figure 3. Results from the 20 manually reviewed advertisements. This was a targeted sample, not a representative sample of all Irish vacancies.*

**So, how many potential ghost jobs did we find?**

Finally, I developed a scoring system to identify advertisements with several warning signs. The idea was straightforward: a repeated description might be worth investigating, but a repeated description combined with a different job reference number, a significant gap between publication dates and recruitment-pool language might deserve greater attention. Each indicator received a number of points according to its importance. After three versions of the model, including adjustments for advertisements that appeared to have legitimate explanations, **678 of the 18,627 job records (3.64%) scored 40 points or more**, placing them in our Moderate-or-higher investigation-priority group.

However, I wanted to test how reliable that figure was. I reduced and increased the points assigned to repeated-advertising patterns by **25%**, leaving the other indicators and the investigation threshold unchanged. The results changed considerably: with lower weighting, only **177 records (0.95%)** crossed the threshold, while higher weighting increased the number to **1,508 (8.10%)**. Essentially, changing how important we considered one warning sign made a substantial difference to how many jobs the model flagged.

![Weight sensitivity of the exploratory screening model](https://raw.githubusercontent.com/ruizmielesmauricio/Ghost-Jobs/main/figures/04_weight_sensitivity.png)

*Figure 4. How changing the importance of advertising-pattern flags by 25% affected the number of job records requiring further investigation.*

**What can we conclude?**

> **The main finding:** Our screening model flagged 678 of 18,627 Irish-labelled vacancy candidates (3.64%) for further investigation.

Going into this investigation, I wanted to find out whether ghost jobs could be identified through the data available in Ireland. What I found is that **there are observable recruitment patterns that deserve further investigation, but identifying an actual ghost job is much harder than identifying a suspicious advertisement**.

The 678 records flagged by the model are **not 678 confirmed ghost jobs**. They are vacancies that matched our chosen warning signs, and the number changed substantially when I adjusted their weighting. The dataset also doesn't tell us whether employers eventually hired somebody, which would be essential to reach a stronger conclusion.

Nevertheless, the findings highlight something relevant to the broader discussion. Repeated advertisements, outdated information and unclear recruitment practices can make it difficult for jobseekers to understand which opportunities are genuinely available. And while I cannot say what percentage of Irish vacancies are ghost jobs, this investigation reinforces why **greater transparency from employers about whether positions are actively being filled would benefit jobseekers and make recruitment data more reliable**.

# Sources

1. [Ghosting, ghost jobs and bots: Candidates reveal their top challenges in the Greenhouse 2024 State of Job Hunting report](https://www.greenhouse.com/blog/greenhouse-2024-state-of-job-hunting-report)
2. [arxiv.org](https://arxiv.org/pdf/2410.21771)
3. [Unemployment and health: A meta‐analysis](https://onlinelibrary.wiley.com/doi/10.1111/joes.12588)
4. [The Era of Rejection](https://www.kornferry.com/insights/briefings-magazine/issue-76/the-era-of-rejection)
5. [GHOST JOBS - Columbia Law Review](https://www.columbialawreview.org/content/ghost-jobs/)
6. [AI company Eightfold sued for helping companies secretly score job seekers](https://www.reuters.com/sustainability/boards-policy-regulation/ai-company-eightfold-sued-helping-companies-secretly-score-job-seekers-2026-01-21/)
7. [ICO intervention into AI recruitment tools leads to better data protection for job seekers](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/11/ico-intervention-into-ai-recruitment-tools-leads-to-better-data-protection-for-job-seekers)
8. [www.bankofengland.co.uk](https://www.bankofengland.co.uk/-/media/boe/files/working-paper/2026/when-vacancies-become-cheap-vacancy-posting-costs-and-equilibrium-labour-market-tightness.pdf)
9. [Ghost Jobs 2.0: The Hiring Mirage in 2025](https://clarifycapital.com/ghost-jobs)
10. [3 in 10 Companies Currently Have Fake Job Postings Listed](https://www.resumebuilder.com/3-in-10-companies-currently-have-fake-job-posting-listed/)
11. [www.econstor.eu](https://www.econstor.eu/bitstream/10419/33802/1/538720255.pdf)
12. [Revisiting the Beveridge Curve: Why Has It Shifted so Dramatically?](https://www.richmondfed.org/publications/research/economic_brief/2021/eb_21-36)
13. [www.oecd.org](https://www.oecd.org/content/dam/oecd/en/publications/reports/2000/06/the-concept-policy-use-and-measurement-of-structural-unemployment_g17a1412/785730283515.pdf)
14. [NY State Senate Bill 2025-S8877](https://www.nysenate.gov/legislation/bills/2025/S8877)
15. [New Jersey S2136 | 2026-2027 | Regular Session](https://legiscan.com/NJ/text/S2136/2026)
16. [Requirements related to publicly advertised job postings | Your guide to the Employment Standards Act](https://www.ontario.ca/document/your-guide-employment-standards-act-0/requirements-related-publicly-advertised-job)

---

**Research methodology and code:** [Ghost-Jobs GitHub repository](https://github.com/ruizmielesmauricio/Ghost-Jobs) · [Technical report](https://github.com/ruizmielesmauricio/Ghost-Jobs/blob/main/docs/REPORT.md)
