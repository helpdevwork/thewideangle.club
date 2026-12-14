---
title: "Azure Outage IndiGo: What We Know About the Storage Failure and the Flight Cancellations"
description: "India's aviation ministry linked IndiGo's 14 December cancellations to an Azure disruption. Here is what is confirmed, what is reported, and what is still inference."
vertical: technology
subcategory: "Cloud Infrastructure"
tags: ["Azure outage IndiGo", "Azure storage outage", "Microsoft Azure incident", "IndiGo flight cancellations", "cloud infrastructure failure", "Navitaire"]
heroImage: "https://images.unsplash.com/photo-1775519520461-6b6e068d9250?w=1600&h=900&fit=crop&crop=entropy&q=80&auto=format"
heroAlt: "Two blue equipment racks packed with circuit boards and cabling (file photo, not a Microsoft or IndiGo facility)"
publishDate: 2026-12-14
author: "Suraj Ghorpade"
published: true
topicCluster: "Cloud outages and resilience"
sourceLinks:
  - "https://www.forbesindia.com/business/aviation/microsoft-outage-disrupts-indigo-operations-over-260-flights-cancelled-article/3001574"
  - "https://www.business-standard.com/world-news/what-is-microsoft-azure-and-how-its-outage-disrupted-indigo-flights-126121400627_1.html"
  - "https://explainx.ai/blog/azure-storage-outage-rdagent-host-agent-12-services-december-13-2026"
  - "https://shiftdelete.net/en/azure-storage-outage-indigo-flights-cancelled"
  - "https://www.nacionale.com/en/articles/was-azure-outage-cyberattack-what-caused-it-microsoft-review-due-december-17"
  - "https://skift.com/2026/12/14/nearly-300-cancellations-show-indias-biggest-airline-is-only-as-reliable-as-its-cloud/"
  - "https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html"
  - "https://news.sulat.com/2026/12/14/indigo-azure-outage/"
  - "https://navitaire.com/news-move-to-the-cloud.aspx"
  - "https://www.nationalheraldindia.com/national/microsoft-azure-outage-disrupts-over-270-indigo-flights"
  - "https://www.thetraveler.org/indigo-warns-of-delays-as-azure-storage-outage-disrupts-systems/"
  - "https://gulfnews.com/business/aviation/indigo-hit-by-microsoft-outage-what-passengers-need-to-know-1.500782491"
  - "https://openthemagazine.com/india/indigo-cancelled-281-flights-can-it-still-get-you-home-today"
---

**In short:** According to Microsoft's status updates, as relayed by news outlets, a management component on Azure Storage servers called the Host Agent (RDAgent) kept terminating or failing to start across multiple regions, starting at about 17:30 UTC on 13 December. India's Ministry of Civil Aviation said an Azure disruption affected IndiGo's systems and led to flights being rescheduled or cancelled. The ministry's figures, relayed by Skift and Sulat, put cancellations at 287 of 2,253 scheduled flights on 14 December, with 51,264 passengers affected. Microsoft says its initial analysis found no evidence of a cyberattack and suspects a recent software or configuration change. It has not named the change. Microsoft has not named IndiGo, and no source I found describes exactly which IndiGo system was affected.

A note on method: I did not access Microsoft's status page directly. Microsoft statements below come from news outlets quoting it, and I say so where it matters.

## Key takeaways

- **Microsoft's description.** The Host Agent (RDAgent) was reported to be terminating or failing to start on Azure Storage servers across multiple regions.
- **The reported link to IndiGo.** The ministry linked the disruption to IndiGo's systems. IndiGo uses Navitaire's reservation platform, and Navitaire says it moved its airline customers to Azure. No source I found joins those links for this outage in a single statement.
- **Air India.** Skift reports Air India, which runs on a different Amadeus platform, reported no operational disruption.
- **Backups.** IndiGo said it switched to an alternative system immediately but still cancelled flights, four days after the DGCA (India's aviation regulator) asked airlines to maintain manual backup procedures (Skift).
- **Cause.** Microsoft's root cause is preliminary. Its post-incident review had not been published when I wrote this.

## What is confirmed, what is reported, what is inferred

Different parts of this story carry different levels of proof. This section sorts them, and the rest of the article sticks to these tiers. Opinion is kept in the Analysis section further down.

**Stated by Microsoft (as relayed by news outlets)**
- Host Agent (RDAgent) failures hit a subset of Azure Storage infrastructure across multiple regions.
- Microsoft's first analysis showed indications of memory corruption inside the agent. A later status summary reportedly no longer mentioned it (ShiftDelete.Net).
- Microsoft found no evidence of a cybersecurity event. A spokesperson said customer data is not at risk (CNBC, The Register).
- Microsoft suspects a recent software or configuration change and has not named it (Forbes India, CNBC).
- Microsoft paused deployments, validated a recovery procedure and applied it across affected infrastructure (explainx, ShiftDelete.Net).

**Stated by Indian authorities and IndiGo**
- The aviation ministry said an Azure service disruption affecting IndiGo's systems led to flights being rescheduled or cancelled (ShiftDelete.Net, CNBC).
- IndiGo attributed its problems to the Azure storage incident and later said its systems were "restored and are functioning normally" (Skift, Gulf News).

**Reported by a single outlet or attributed to a named person**
- Aviation minister Ram Mohan Naidu said IndiGo's check-in systems depend on an Azure server that went down (Sulat). Sulat also reports he put the start at about midnight IST and the recovery at about 6:10 am.
- The minister said IndiGo cancelled flights instead of leaving passengers waiting at airports because Microsoft could not initially give a restoration time (Sulat).
- Skift reports IndiGo runs on Navitaire New Skies and Air India on Altéa.

**Inferred, not stated by anyone**
- That Navitaire's hosted systems lost access to Azure Storage and that IndiGo's booking, check-in and boarding failed as a result. Neither IndiGo, Navitaire nor Microsoft has said which IndiGo system sat on the affected storage.

**What was not reported as affected**
- You may have seen claims that social media platforms or banks went down too. I found no source for that. The ministry linked only IndiGo, and one report found no stated Azure link for Kotak, HDFC or Meta (Sulat).

## What happened on the night of 13 December

Microsoft's status updates, as relayed by news outlets, put the start at about 17:30 UTC on 13 December (about 23:00 IST). Sources give start times from 17:20 UTC (Business Standard's 10:50 pm IST) to 17:30 UTC. The window to "broadly mitigated" was about 11 hours (ShiftDelete.Net).

| When (UTC) | When (IST) | Event | Source |
|---|---|---|---|
| About 17:30, 13 Dec | About 23:00, 13 Dec | Azure Storage failures begin across multiple regions | Microsoft status, via explainx |
| 22:00, 13 Dec | 03:30, 14 Dec | The Register counts 12 Azure services as inaccessible | The Register, via explainx |
| 22:25, 13 Dec | 03:55, 14 Dec | Aviation ministry says an Azure disruption "has led to some flights being rescheduled or cancelled" | Ministry post, via ShiftDelete.Net |
| 23:40, 13 Dec | 05:10, 14 Dec | North Central US and West Central US return to healthy operation | Microsoft status, via explainx |
| 01:31, 14 Dec | 07:01, 14 Dec | Microsoft reports about 80% of affected virtual machines recovered | Microsoft status, via explainx |
| About 04:30, 14 Dec | About 10:00, 14 Dec | Microsoft describes the incident as "broadly mitigated" | Microsoft status, via ShiftDelete.Net |

The ministry's post came about five hours after the first reported failures (calculated from the table above).

## How the Azure failure reached IndiGo

Skift describes the failure as occurring "two steps down" IndiGo's technology chain. The chain below is assembled from separate public statements.

| Link | What it is | Source |
|---|---|---|
| IndiGo | India's largest airline, with nearly 65% of the domestic market | CNBC (Skift says more than 60% of domestic traffic) |
| Navitaire New Skies | The passenger service system IndiGo uses for booking, check-in and boarding | IndiGo's January 2024 release, as cited by Sulat and Open |
| Amadeus | Owns Navitaire | Skift |
| Microsoft Azure | Where Navitaire says it moved New Skies and its 60+ airline customers between 2021 and 2023 | Navitaire's own announcements |
| Azure Storage | The layer Microsoft says failed on 13 and 14 December | Microsoft status, via news outlets |

A passenger service system holds seat inventory, bookings, fares, check-in records and boarding lists. That description is general industry knowledge, not something IndiGo or Microsoft said about this outage.

Navitaire's announcements say it began moving pieces of New Skies to Azure in 2021, hired Accenture and Avanade in 2022 to complete the move within 24 months, and had migrated its 60+ airline customers by May 2023. Those are company claims, not independent audits.

### The likely sequence

The first step below is stated by Microsoft. The others are my reading of how the reported pieces fit together. None has been confirmed by IndiGo, Navitaire or Microsoft.

```
Host Agent (RDAgent) failures on Azure Storage servers   [stated by Microsoft]
        |
        v
Dependent Azure services degrade                         [stated by Microsoft]
        |
        v
Navitaire-hosted airline systems affected                [inferred]
        |
        v
IndiGo booking, check-in and boarding disrupted          [minister's statement; IndiGo statement]
        |
        v
Flights rescheduled or cancelled                         [ministry and IndiGo]
```

### Air India

Skift reports that Air India runs on Amadeus's Altéa suite and reported no operational disruption. Altéa is a different product from New Skies. Skift offers that difference as the explanation for why the two carriers were affected unequally. Neither airline nor Microsoft has confirmed that reasoning.

## The numbers, with sources

Counts rose through the day, from 166 to 250+, then 269, 281 and 287, with India Today later reporting at least 297 (progression as compiled by Sulat). The ministry's official figures:

| Figure | Number | Source |
|---|---|---|
| Flights cancelled on 14 December | 287 of 2,253 scheduled (about 12%) | Ministry, via Sulat and Skift |
| Flights that departed | 458 | Ministry, via Sulat |
| Passengers affected | 51,264 | Ministry, via Skift and Sulat |
| Passengers rebooked | 31,134 | Ministry, via Skift |
| Passengers who took refunds | 3,497 | Ministry, via Skift |
| IndiGo on-time departures | 24.8% on Monday, against 75.6% the day before | Cirium data, via Skift |
| Cities with most cancellations | Delhi about 90, then Mumbai, Kolkata, Hyderabad, Bengaluru, Chennai | NDTV count via Sulat; Open reports 90 for Delhi |
| Airports with cancellations | 68, counted from IndiGo's own list at about 04:55 UTC | ShiftDelete.Net |
| Flights delayed | No count found in any source | n/a |

The counts differ between outlets. ShiftDelete.Net, counting at about 04:55 UTC, reported 293 cancellations and 92 at Delhi, before the ministry's final figure of 287. Open notes that IndiGo's cancellation list does not separate flights hit by the outage from flights cut during rescheduling. The minister later put re-accommodated passengers at about 35,000 and refunds at about 5,000 (Sulat), so treat passenger figures as moving.

There are two durations in circulation. The minister put IndiGo's system recovery at about 6 am IST (Sulat), and IndiGo said at 6:55 am IST that its systems were running (Gulf News, Open). Microsoft's incident window ran to about 10 am IST. Sources do not explain the gap. It is possible IndiGo's specific dependency came back before Microsoft declared the whole incident mitigated, but no source says so.

## What passengers saw at the airport

- **Systems affected.** The Traveler reports IndiGo confirmed parts of its own IT environment were hit, affecting web and kiosk check-in, boarding pass issuance and real-time booking changes. IndiGo said the problems were "linked to the wider Azure storage incident rather than an airline-specific failure" (The Traveler). At 2:03 am IST it described "intermittent problems with some of its systems and online services" (National Herald).
- **Manual workarounds.** National Herald reports IndiGo began issuing boarding passes manually at Pune at 12:50 am. The Traveler, citing airport reports and not IndiGo, says staff at Delhi and Mumbai used manual check-in and boarding in some windows and printed handwritten or simplified boarding documents.
- **Delays.** National Herald reports delayed departures were accommodated within an extended operating window until 10:40 am.
- **Cancel or wait.** The minister said IndiGo cancelled flights because Microsoft could not give a restoration time (Sulat). IndiGo's airport teams stayed on the ground to help passengers (Gulf News).
- **Caution.** IndiGo also had a similar disruption on 19 July 2024, caused by a CrowdStrike update, with handwritten boarding passes. Some articles blend the two events. The details above come from 14 December reports only.

## What Microsoft says went wrong: the Host Agent

Microsoft's status updates, as relayed by The Register and explainx, describe the Host Agent (RDAgent) as a component that manages the servers behind Azure Storage. Microsoft said it was unexpectedly terminating or failing to start on a subset of those servers. I have not found Microsoft describing, in more detail, how the Host Agent works or exactly how its failure stops storage requests, so I do not explain those internals here.

Coverage lists these Azure services as affected: Backup, Container Registry, Cosmos DB, Data Explorer, SQL Database, Event Hubs, Key Vault, Logic Apps, Service Bus, Virtual Machines, Virtual Machine Scale Sets and Web Apps (The Register, via explainx, at 22:00 UTC).

| Question | What has been said |
|---|---|
| What failed? | Host Agent (RDAgent) on a subset of Azure Storage infrastructure (Microsoft, via explainx) |
| Why? | Early indications of memory corruption inside the agent (Microsoft, via explainx and Business Standard). A later summary reportedly dropped this detail (ShiftDelete.Net) |
| What triggered it? | Microsoft suspects a recent software or configuration change, based on new failures slowing after deployments were paused. It has not named the change (explainx, Forbes India) |
| Was it an attack? | Microsoft's initial analysis found no evidence of one (CNBC) |
| Final root cause? | Not published |

## How Microsoft says it recovered

As reported by explainx and ShiftDelete.Net, quoting Microsoft's updates:

1. Microsoft paused deployment activity, after which the rate of new server failures stabilised.
2. Engineers validated a recovery procedure that clears the Host Agent's internal state, restarts it and resets the server's health status, which explainx says lets servers resume without a reboot.
3. Microsoft automated the procedure and applied it in parallel across affected infrastructure.
4. A subset of storage stamps needed additional investigation and manual recovery (explainx).

Microsoft's first estimate was at least three hours, which it said was not a confirmed restoration time (explainx). The incident ran about 11 hours (ShiftDelete.Net). One outlet reported more than 99.99% of Azure virtual machines recovered; I could not verify that figure against Microsoft's own statement. Microsoft said "the vast majority" of affected resources recovered and a small number of resources and dependent services may see residual impact (ShiftDelete.Net).

## Region and customer scale: who is reporting what

No region figure in my sources comes directly from Microsoft. Microsoft's own wording, as quoted, is "multiple regions" or "a subset of Azure Storage infrastructure across multiple regions."

| Figure | Where it comes from |
|---|---|
| "Multiple regions" | Microsoft statement, via ShiftDelete.Net and explainx |
| 37 regions | Third-party reporting that counts Microsoft's incident feed (Nacionale) |
| 58 for Storage Accounts | Third-party tracker counting rows in the status page's regional table (Nacionale) |
| "All Azure locations except China" | The Register, via explainx |
| North Central US and West Central US recovered by 23:40 UTC | Microsoft status, via explainx |

I found no industry analysis giving a verified count of regions, storage accounts or customers affected. Microsoft has not said how many customers were hit or named any.

## Open questions

- Which change, if any, set off the Host Agent failures.
- Whether the memory corruption was a cause or a symptom.
- How many regions, storage accounts and customers were affected.
- Which IndiGo system depended on the affected storage, and why IndiGo's fallback did not prevent cancellations.
- Whether the six-hour and eleven-hour durations describe different parts of the same incident.

**Expected follow-up (estimates, not commitments).** Nacionale reports a preliminary post-incident review is due by about 17 December, which is within 72 hours of mitigation. Large incidents often get a final review within about 14 days, which would be around 28 December. Treat both as estimates. Microsoft may publish earlier, later or differently, and I could not confirm a published commitment on Microsoft's own pages. Check the Azure status history page.

## Analysis

This section is my reading of the evidence, not reporting. Where Skift or another outlet offers the same view, I say so.

**The backup question.** The DGCA asked airlines on 10 December to maintain backup systems and manual procedures for check-in, boarding and baggage (Skift). IndiGo said it switched to an alternative system immediately but still cancelled flights, and Skift's report does not describe how that fallback worked. My reading is that manual workarounds are built for exceptions and may struggle at the scale of an airline with this much of the market, and that a fallback working at one airport on a bad evening is different from one working across a network overnight. That is a hypothesis. I have no evidence on how IndiGo's fallback performed.

**Concentration risk.** IndiGo holds nearly 65% of India's domestic market (CNBC). Skift's framing is that this makes India's biggest airline "only as reliable as its cloud" and turned one upstream failure into a national travel problem. I agree this is a fair reading of the reported facts, though the exact dependency is unconfirmed.

**Dependency risk and vendors' vendors.** IndiGo's exposure appears to have come through its reservation provider and not through a direct contract with Microsoft, if the inference above is right. Companies may not see the full chain beneath their suppliers. Air India reporting no disruption suggests, but does not prove, that platform choice mattered.

**Multi-region is not a guarantee.** Microsoft's own wording is that the failure spread across multiple regions. My reading is that spreading workloads across regions protects against a regional event, not against a fault in a component shared across regions or a bad change rolled out widely. Whether that applied here depends on the unpublished root cause.

**Change-management risk.** Microsoft suspects a recent change because failures slowed once deployments paused. That is circumstantial evidence, not a root cause. If the review confirms a change, the lesson would be familiar: routine changes are a common source of large outages. I would not draw that conclusion until Microsoft publishes.

**My overall read.** This looks like an internal fault, not an attack, based on Microsoft's initial analysis. What made it a national story was less the fault than the length of the chain between Azure and a passenger at a check-in desk. What would change my read: a review pointing to a hardware or platform defect instead of a change, or a statement from IndiGo or Navitaire describing a different dependency.

## What passengers and businesses can do

- **Passengers:** Check flight status with the airline directly before leaving for the airport, as the ministry advised.
- **If your flight was cancelled:** IndiGo offered a full refund or a free change to another flight on the same route. Its Plan B facility lets eligible passengers pick between a new flight and a refund, and later changes or cancellations may carry charges (Open). If you booked through a travel agency, seek the refund from the agency. Delhi airport advised anyone who got a cancellation message to reconfirm with IndiGo. Unresolved complaints can go to AirSewa, the government's air passenger grievance portal. Compensation beyond a refund depends on the notice given and the alternative offered, so do not assume it (Open).
- **Businesses on Azure:** Check Azure Service Health for notices targeted at your subscriptions and read the post-incident review when it appears. Map which of your services share a single storage dependency.
- **Engineering teams:** Treat a deployment pause as an emergency option and test whether your failover plan survives a problem across several regions.

## What to watch next

- Microsoft's preliminary post-incident review, which one outlet expects around 17 December 2026 (estimate).
- A final review, which would typically follow within about two weeks, around 28 December 2026 (estimate).
- Any statement from IndiGo or Navitaire on which system failed.
- Any compensation, refund or regulatory follow-up from the Ministry of Civil Aviation or the DGCA.

*Image: equipment racks, file photo by [Eric Stoynov](https://unsplash.com/@ericstoynov) via Unsplash (Unsplash License). Not a Microsoft or IndiGo facility. Figures come from news coverage of Microsoft's status updates and ministry statements, and may change as the review is published.*
