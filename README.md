# TryHackMe | Offensive Security Intro

I completed a guided web security exercise in a fictional banking application. The exercise showed how weak authorisation can put the integrity of sensitive records at risk.

| Training record | Detail |
| --- | --- |
| Platform | [TryHackMe Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro) |
| Completion date | 11 December 2026 |
| Result | Four of four tasks and 32 points, as recorded in the supplied learner brief |
| Scope | Authorised simulation using a Linux desktop and browser |

## Security finding

A staff-only feature in the fictional application was insufficiently protected. In a production system, a similar weakness could permit unauthorised changes to sensitive records. Hiding a feature from normal navigation leaves the server responsible for checking permissions.

![Defensive workflow showing an administrative request, a server-side authorisation check, and the separate outcomes for permitted and blocked actions.](assets/authorisation-workflow.svg)

[Read the security finding and defensive recommendations](docs/security-findings.md)

## Skills practised

- Explained how authorised offensive assessment helps identify weaknesses and how defensive controls reduce risk.
- Used a simulated Linux desktop and browser and interpreted HTTP success and redirect responses.
- Recognised broken access control and connected it to a potential loss of data integrity.
- Described server-side authorisation, least privilege and audit logging as complementary controls.

[Read the glossary and HTTP status notes](docs/learning-notes.md)

## Completion evidence

**Evidence placeholder.** The supplied brief records the result. A separately reviewed completion screenshot was unavailable for this package.

## Acknowledgements and disclaimer

This independent portfolio entry records personal learning from the guided TryHackMe Offensive Security Intro room. The work took place within an authorised simulation with fictional records and funds. It represents guided training rather than professional employment or a production incident. The proposed controls were outside the scope of the exercise and were not tested. TryHackMe trademarks and training materials belong to their respective owners.
