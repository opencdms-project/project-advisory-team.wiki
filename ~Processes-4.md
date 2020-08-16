## Date/Time

[Wednesday 12 August 2020 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=8&day=12&hour=13&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)

## Location

Online (Microsoft Teams)

## Agenda

1. Process catalogue (list of available processes)
2. Test data
3. Suggestion to form a sub-team to progress our Web API (the proposed approach will be presented at the main OpenCDMS Project meeting on 19th August)
4. Offers of demonstrations for CliDE and CliDEsc
5. AOB
6. Next meeting date (proposed 26th August)

## Attendees

[@steve-palmer](/steve-palmer), [@isedwards](/isedwards), [@githubetna](/githubetna), [@eporrasc](/eporrasc), [@jaggh](/jaggh), [@smachua](/smachua), [@mhabimana](/mhabimana), [@volloholic](/volloholic), [@lloyddewit](/lloyddewit), <!-- [@martinschweitzer](/martinschweitzer) -->


## Notes

The meeting began with a review of the approach taken over the previous five technical meetings (with the most recent three meetings focused on progressing the [[intial process library|Meetings#technical-meetings---initial-process-library-working-group]]).

We also revisited the outcomes of the workshop in Reading in [[May 2019|Workshop-Reading-May-2019#joint-statement-from-workshop]] and the deliverables required by the WMO ACP Project and reaffirmed that (*in terms of an intial process library*) we don’t currently have the resources required to redevelop everything from scratch. Therefore our aims are to:

- Reuse existing code where possible
- Isolate existing code into reusable modules called “processes”
- Where we do rewrite capabilities, we need to understand what we’re replacing

The *Initial Process Library Working Group* will continue to focus on identifying reusable capabilities from existing CDMS solutions and on "following best-practice agile software development to avoid technical debt and ensure repeatability of results using Python as a common language".

A *Simple Web API Working Group* will be created to progess the design and creation of an intial OpenCDMS Web API.

The group noted the importance of achieving good automated test coverage using unit tests, but also that further integration tests and performance testing would be needed.

<!-- ## Decisions -->


## Actions

The team is focused on completing exhaustive lists of processes available in each existing solution by the end of August, in order to improve awareness among the teams and allow us to progress to agreeing a core set of processes to make available through OpenCDMS.

[@steve-palmer](/steve-palmer) and [@isedwards](/isedwards) will continue to discuss possible ways to obtain a large test database that can be used across solutions.


## Next meeting

[[Processes 5|~Processes 5]] - [Wednesday 26 August 2020 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=8&day=25&hour=13&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)

[[Previous meeting|~Processes-3]]