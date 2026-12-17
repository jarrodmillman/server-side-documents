# 2027 Implementation Workshops

```{note}
**Status: in planning.**
No dates or venues are confirmed.
We are talking with potential hosts now and will update this page as plans are settled.
```

We are planning three in-person development workshops in 2027 to implement and test server-side documents and execution in Jupyter.
Each workshop will bring together 8-12 people for 2-3 days of implementation, testing, code review, and technical discussion.

## Why this work matters

In most Jupyter setups today, the browser, not the server, turns a running computation's results into outputs in the notebook.
If you close or reload the tab while code is running, outputs produced while it is closed are lost.
Users have reported this for about a decade ([jupyter/notebook#641](https://github.com/jupyter/notebook/issues/641)).
AI agents and other tools that edit and run notebooks without a browser make the problem harder to ignore.

Moving document state and execution to the server gives browsers, agents, and other tools a shared, reliable foundation.
The work spans several Jupyter projects,
so the workshops bring their maintainers together to build that foundation in one place, in public.

## Goals

Server-side documents and execution are the core of the series.
Real-time collaboration and AI integration depend on them, so both will be part of every workshop.

- Turn the architecture in the [Jupyter Enhancement Proposal (JEP)](https://github.com/jupyter/enhancement-proposals/pull/158) into a common API and document contract shared by the server-side implementations, with the technical details specified publicly as we implement them.
- Integrate server-side document state with real-time collaboration and the JupyterLab and Notebook frontends.
- Write shared tests and readiness criteria for document integrity, synchronization, execution, and recovery.
- Let AI agents and other programmatic clients run cells and read results through the server, with or without a browser attached.
- Grow the group that can maintain this infrastructure, including junior contributors and scientific users.

## Planned schedule

Each workshop will be held in one place, and the location will change from one workshop to the next.
The dates and locations below are what we are aiming for, not commitments.

| Workshop                            | Target dates                         | Focus                                                                  | Candidate locations                         |
| ----------------------------------- | ------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------- |
| 1. Implementation and integration   | March 2027    | Agree on the execution contract and build shared test scenarios        | Paris                                       |
| 2. Reliability and interoperability | June 2027          | Test reconnection, recovery, synchronization, and frontend integration | San Francisco Bay Area                      |
| 3. Hardening and adoption           | October 2027 | Close integration gaps and assess readiness against agreed criteria    | Open; for example, New York or Seattle      |

The [weekly developer sync](https://hackmd.io/@jarrodmillman/ssd-meetings) will confirm each workshop's scope based on project readiness and who can attend.
Later workshops may change depending on what the earlier ones accomplish,
and the number and length of workshops may change too; for example, we may combine the work into two longer workshops.

Each workshop will get its own page with dates, venue, agenda, and participation details,
linked from the table above once it is published.

## Hosting a workshop

We are looking for organizations to host a workshop.
A host would provide:

- A meeting room for 8-12 people for 2-3 days, with space to split into small groups.
- Reliable Wi-Fi, a display, and a camera and microphone for a daily remote check-in.
- Lunch and coffee on site or nearby.

Hosting gives people at your organization a chance to work directly with the maintainers of core Jupyter projects
on infrastructure your users depend on.
If your organization could host, please [get in touch](#contact).
We are glad to hear from hosts in cities not listed above.

## Supporting the workshops

We welcome organizations that want to help this work succeed.
Support could cover travel for junior contributors and scientific users, meals, or extra workshop days.
To discuss supporting the series, please [get in touch](#contact).

## Participation

Each workshop will have 8-12 participants, invited based on the planned work.
A core group of about 5-8 maintainers will attend throughout the series, and the remaining places will depend on each workshop's focus.
Participants will include:

- Developers and maintainers working on the server, collaboration, frontend, and AI projects.
- Junior contributors who will take on defined tasks and pair with maintainers.
- At least one scientific user who will test the work against research workflows.
- Contributors with expertise in testing, security, deployment, or accessibility.

If you would like to take part, tell us what you would work on by [getting in touch](#contact)
or joining the weekly developer sync.
All workshops follow the [Project Jupyter Code of Conduct](https://jupyter.org/governance/conduct/code_of_conduct.html).

## How we will work

- Participants will arrive with scoped issues, reproducible failures, proposed changes, or review tasks prepared through the weekly developer sync.
- Most of the time will go to small-group implementation and cross-project review, with short discussions of unresolved design questions.
- We will record decisions, open questions, and follow-up tasks publicly.
  Each project will make its own decisions through its usual public review process.
- A daily remote check-in and public notes will let contributors elsewhere follow along and give input.
- We will judge progress by public results: merged pull requests, passing shared tests, published API and document specifications, and resolved integration problems.

## Organizers

- **Lead organizer:** Jarrod Millman (Berkeley Institute for Data Science)
- **Co-organizers:** Zach Sailer (Apple), Jeremy Tuloup (QuantStack), Michał Krassowski (OpenTeams)

Affiliations are listed for identification only.

(contact)=

## Contact

To discuss hosting, supporting, or taking part in a workshop,
email Jarrod Millman at [EMAIL ADDRESS].
