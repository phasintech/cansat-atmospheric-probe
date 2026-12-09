# CanSat Atmospheric Probe

Year-1 Team Project · KMITL Space & Geospatial Engineering · Aug 2024 – Feb 2025

A soda-can-sized satellite that measures the atmosphere during descent and streams the data live to a ground station.
The team took it through all three design reviews: PDR, CDR and FDR.

**My role:** Team Leader & Electrical Lead. I also presented the Communication and Flight Software sections at the FDR.

## What we built

| Part | Details |
|---|---|
| Telemetry | ESP32 + XBee 2.4 GHz link, 6 sensors, 1 packet per second |
| Ground station | LabVIEW, receives and logs the live packets |
| Range test | ~100 m across campus, all packets received |
| Constraints | Stayed under the 1,300 g mass limit and the 10,000 THB budget |

## A problem I solved

After about 1,600 packets the data started arriving corrupted.
I traced it to the battery voltage sagging under load and fixed it with a 2-cell supply regulated to 5 V.

## Team

We were a smaller team than most (other teams had 10 people), and two members left before the final phase.
We still made it through all three reviews.

## Documents

- [Final Design Review slides (PDF, 83 pages)](CanSat_FDR_Team_Fourth_Level_of_Hell.pdf): group work by the whole team. My sections are Communication (slides 37–43) and Flight Software (slides 53–56).
