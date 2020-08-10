## Date/Time

[Wednesday 5 August 2020 12h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=8&day=5&hour=12&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)

## Location

Online (skype for business)

## Agenda

1. Review of progress on Kanban project board
2. Further discussion on technical approach

## Attendees

[@steve-palmer](/steve-palmer), [@isedwards](/isedwards), [@githubetna](/githubetna), [@eporrasc](/eporrasc), [@smachua](/smachua), [@mhabimana](/mhabimana), [@volloholic](/volloholic), [@jaggh](/jaggh)


## Notes

When we started the technical meetings in June, we intended to list the possible processes that could be made available from MCH, Climsoft / R-Instat.

In recent weeks, we agreed instead to focus on working through a single example with windroses. One of the main outcomes of this work was the discovery that neither MCH nor R-Instat maintain code to create windroses (MCH uses Climatol and R-Instat uses Clifro).

Also, the R-Instat team noted that they made a breakthrough by instead considering "[a broader set of examples](https://github.com/opencdms/process/issues/4#issuecomment-668760233)".

The original approach, of beginning with a list of possible processes, is helpful because it allows us to better understand each other's software and also document existing processes that may be available for reuse.

We have therefore agreed to return to listing the processes that could be available to share. These may include quality control processes, summary statistics, charts and other capabilities (e.g. importing, exporting, backup, ...)

Further, we have agreed to move the discussion of a Web API into a separate sub-group and focus the current online meetings on:

#### Deliverables
- Listing processes (to improve awareness among the teams)
- Agreeing a set of core processes (for an OpenCDMS process catalogue)
- Describing the core processes (including docstrings and parameterisation)
- Identifying suitable test data (for use in automated tests)
- Writing automated tests (to guarantee that processes are working as expected)

The separate sub-group working on a Web API is likely to approach their work by closely following examples of existing APIs.

In our core (funded) work over the remaining 4 months we are trying to avoid solving any significant new problems. This is not to say that additional sub-teams cannot be created to work on topics including a grammar, but the focus of the main group must be exposing existing capabilities (processes) as they are. Crucially, this will not require any changes to R-Instat, Climatol or other external libraries.

<!-- ## Decisions -->


## Actions

Each team will work on creating an initial list of existing processes along the lines of:

Climatol
| Process                                   | Language  | Modular and testable?  |
|-------------------------------------------|-----------|------------------------|
| Rosavent (windrose)                       | R         | Y |
| diagwl (Walter and Lieth climate diagram) | R         | Y |

MCH
| Process name                           | Language   | Modular and testable? |
|----------------------------------------|------------|-----------------------|
| SPI (Standardised Precipitation Index) |  R         |                       |
| Stream Flow                            |  Pascal    |                       |
| Import data                            |  Pascal    |                       |
| Backup                                 |  Pascal    |                       |


## Next meeting

TBC. The next meeting will be discussed during the next project-level meeting

<!--[Wednesday 5 August 2020 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=8&day=5&hour=12&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)-->

[[Previous meeting|~-2020-07-29-ACP-2.4.2-Technical-Meeting]]