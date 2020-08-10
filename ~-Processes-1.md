## Date/Time

[Wednesday 27 July 2020 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=7&day=22&hour=13&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)

## Location

Microsoft Teams / Skype

## Agenda

The focus of this meeting is to restructure the way we approach technical meetings
1. Top-down discussion about OpenCDMS API
2. Bottom up collaboration
3. Going forward

## Attendees

[@steve-palmer](/steve-palmer), [@isedwards](/isedwards), [@githubetna](/githubetna), [@eporrasc](/eporrasc), [@smachua](/smachua), [@mhabimana](/mhabimana), [@volloholic](/volloholic), [@jaggh](/jaggh), [@martinschweitzer](/martinschweitzer)

## Notes

### 1. Top-down discussion about OpenCDMS API
[@martinschweitzer](/martinschweitzer) gave an impressive demonstration of BOM's Climate Data Explorer - an API-driven web interface that provides interactive data as maps, charts, tables and statistics with calculations undertaken real-time on the server. The mapping component uses [Leaflet](https://leafletjs.com/) whilst the charts are currently being created using [Highcharts](https://www.highcharts.com/) (fully open-source alternatives are [Chart.js](https://www.chartjs.org/) and [plotly.js](https://plotly.com/javascript/)).

The API interacts with a copy of the production database that is externally facing in the organisation's [DMZ](https://en.wikipedia.org/wiki/DMZ_(computing)) and is synchronised every hour.
Similar API-driven applications and services exist in other large met services (e.g. Met Office [Weather App](https://play.google.com/store/apps/details?id=uk.gov.metoffice.weather.android)).

This raised the following questions:
1. What would OpenCDMS need to achieve to differentiate it from other solutions such that it may be adopted by large met services?
2. Is our current approach likely to lead to widespread adoption of:
   a) an OpenCDMS API standard
   b) an OpenCDMS software solution

Actions arising: [A1](#actions), [A2](#actions)

### 2. Bottom up collaboration

[@isedwards](/isedwards) reintroduced the idea of separating technical meetings relating to the ACP Project from OpenCDMS technical meetings. The current group should focus on the near-term concrete deliverables required in the ACP Project this year and focus on tasks that progress establishing good software engineering practices including collaborating online using version control and writing automated tests. Specifically, the current team will initially focus on the creation of the process library.

Actions arising: [A3](#actions), [A4](#actions)

### 3. Going forward

[@isedwards](/isedwards) suggested coming up with a proposal for continuing the broad top down technical discussions for the OpenCDMS Project in parallel to the concrete actions needed in the very short term for the ACP Project. Specifically, much of the top down technical work requires input from WMO expert teams and other external experts. Steps must be taken to ensure that these two approaches can meet each other in the middle over time.

The need to sort out mailing lists was also discussed. It was proposed that we need mailing lists for at least the following:
- opencdms-general  (e.g. governance, partnerships, funding opportunities, ...)
- opencdms-technical  (top down design with widest possible technical input)
- acp-project-general (coordination across the ACP Project)
- acp-project-technical (work on ACP 2.4.2 technical deliverables)

[@steve-palmer](\Steve-Palmer) offered the use of SharePoint.

Actions arising: [A5](#actions)

## Actions

*Actions for OpenCDMS Project members*
- A1 - Add information on existing APIs to OpenCDMS API documentation ([#api/3](https://github.com/opencdms/api/issues/3))
- A2 - Create a strategy to outline how to encourage future OpenCDMS adoption ([#opencdms-project/24](https://github.com/opencdms/opencdms-project/issues/24))
- A5 - [@isedwards](/isedwards) to contact [@6a6d74](/6a6d74) to determine whether the OpenWIS Association can still provide mailing lists

*Actions for the ACP Project, to be revisited at the [next meeting](#next-meeting)*
- A3 - Identify sample data for wind speed and wind direction from: Climsoft ([#process/1](https://github.com/opencdms/process/issues/1)), MCH ([#process/2](https://github.com/opencdms/process/issues/2)) and CliDE ([#process/3](https://github.com/opencdms/process/issues/3))
- A4 - Identify windrose modules that can be documented and called with test data for:
  - **R**: R-Instat ([#process/4](https://github.com/opencdms/process/issues/4)) & Climatol ([#process/5](https://github.com/opencdms/process/issues/5))
  - **Pascal**: MCH ([#process/6](https://github.com/opencdms/process/issues/6))
  - **JavaScript**: CliDE or Poltly.js ([#process/7](https://github.com/opencdms/process/issues/7)) 

## Next meeting

[[2020-07-29 ACP 2.4.2 Technical Meeting|~-2020-07-29-ACP-2.4.2-Technical-Meeting]] on [Wednesday 29 July 2020 13h UTC](https://www.timeanddate.com/worldclock/meetingdetails.html?year=2020&month=7&day=29&hour=13&min=0&sec=0&p1=87&p2=170&p3=155&p4=191&p5=215&p6=152&p7=136)
