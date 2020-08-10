## Date/Time

[Wednesday 29 July 2020 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=7&day=29&hour=13&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)

## Location

Online (skype for business)

## Agenda

1. Discuss technical approach, timeframe and any blockers relating to actions [[A3 and A4 from previous meeting|~-2020-07-22-ACP-2.4.2-Technical-Meeting#actions]]. Add tasks to Kanban project board.
- A3: Identify sample data for wind speed and wind direction from: Climsoft, MCH and CliDE
- A4: Identify windrose modules that can be documented and called with test data for: R-Instat, Climatol, MCH and CliDE

## Attendees

[@steve-palmer](/steve-palmer), [@isedwards](/isedwards), [@githubetna](/githubetna), [@eporrasc](/eporrasc), [@smachua](/smachua), [@mhabimana](/mhabimana), [@volloholic](/volloholic), [@jaggh](/jaggh), [@martinschweitzer](/martinschweitzer)


## Notes

The group discussed the following issues in depth and decided whether or not to add each to the [project board](https://github.com/orgs/opencdms/projects/2) to work on over the next week.

| |[#process/1](https://github.com/opencdms/process/issues/1)|[#process/2](https://github.com/opencdms/process/issues/2)|[#process/3](https://github.com/opencdms/process/issues/3)|[#process/4](https://github.com/opencdms/process/issues/4)|[#process/5](https://github.com/opencdms/process/issues/5)|[#process/6](https://github.com/opencdms/process/issues/6)|[#process/7](https://github.com/opencdms/process/issues/7)|
|-|-|-|-|-|-|-|-|
|Added to project board|✔|✔|✔|✔|✔|✔| |

Further, it was decided not to pursue image tests at this stage. The general aim is to start implementing automated tests, the fact that the first example chosen returned an image was unfortunate in terms of the increased complexity.


## Decisions

* Issue [#process/7](https://github.com/opencdms/process/issues/7) was not added to the project board because it would develop new functionality instead of sharing existing capabilities. However, it should be noted that a client-side wind rose implementation would be the most obvious test of a web API
* Issue [#process/6](https://github.com/opencdms/process/issues/6) was added, although it was discussed that MCH uses the wind rose plot from Climatol ([#process/5](https://github.com/opencdms/process/issues/5)) and not a Pascal implementation

## Actions

The kanban [project board](https://github.com/orgs/opencdms/projects/2) was updated to reflect current actions

## Next meeting


[[2020-08-05 ACP-2.4.2 Technical Meeting|~-2020-08-05-ACP-2.4.2-Technical-Meeting]] [Wednesday 5 August 2020 12h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=8&day=5&hour=12&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)

[[Previous meeting|~-2020-07-22-ACP-2.4.2-Technical-Meeting]]