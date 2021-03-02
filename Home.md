# Thailand covid testing numbers

Numbers are taken from ddc.moph.go.th to try to answer a few questions.

The graphs are updated at 22:00 UTC+7 each night (if this badge is Green [![CI](https://github.com/djay/covidthailand/actions/workflows/main.yml/badge.svg)](https://github.com/djay/covidthailand/actions/workflows/main.yml))

# How much Covid testing is Thailand doing?

This was the original question I wanted to answer. There was people saying there were few cases because there was little testing. This seemed unlikely because even if there was little free testing, private testing has been widely available and also due to universal health care the very sick would end up in hospital and most likely get tested. But still, better to see the real numbers.

## PUI Counts

I'd long suspected PUI counts is a good proxy for testing numbers. PUI stands for Person Under Investigation and represents someone MOPH has determined is a high risk of having Covid. There is a formal criteria which is available and is a mix of symptoms and who you have had contact with. 
Then I started seeing Test numbers appear next to daily PUI numbers so I started by trying find an existing graph or data source for these daily reported numbers. MOPH apis don't report this. Just cases, deaths, hospitalisations and recoveries. Turns out that there is a daily situation report in PDF format with tables a cumulative PUI number among other data. There are Thai versions and English translations (delayed by a few days). I'm parsing both getting numbers back to April 2020. 

[[ tests.png ]]

It turns out the "Tests" number in the situation reports is unlikely to mean "Tests Performed" but rather a measure of the number people tested including those who did not meet PUI criteria. This number is not very useful as it seems to just be the daily PUI number with a couple of dumps additional numbers mid year (possibly everyone privately tested up to that point). 

## OurWorldInData

After this I discovered OurWorldInData was also graphing Thailand testing data. However at that time it was at least a month out of date.

[![OurWorldInData Thailand Tests](blob:https://ourworldindata.org/3a031a53-b416-49e8-b11b-c78e4912b2d3)](https://ourworldindata.org/grapher/daily-tests-per-thousand-people-smoothed-7-day?tab=chart&stackMode=absolute&time=earliest..latest&country=~THA&region=World)


After talking to OurWorldInData about if they could use the PUI numbers instead to get more up to date testing data they said that MOPH had made available an XLSX on their site previously that had actual testing data and this is what they preferred to use.

Note they are using the XLSX data which is turns out is only the public testing data. Private tests would include quarantine hotels and anyone paying for a test for fit to fly or because they don't qualify as a PUI.

A few days later they let me know the XLSX data was available again and updated.

## MOPH Testing data

Next I parsed the XLSX with testing data from the MOPH shared folder. It contains a Pos number (presumably Positive test results) and a Total number (presumably total number of tests performed. In also also numbers for data that didn't have an assigned date up until the 3rd April. In the tests graph above I've included this data by distributing it relative to existing data before the 3rd of April.

Next I discovered there was additional testing information is a series of powerpoints (in both PPTX and PDF formats). This broke the tests down by health area and by private vs public. It also includes information of which hospitals performed the tests (not yet parsed). Due to missing files I ended up having to parse all these different formats.

# Understanding the testing data.

The PUI's follow the testing numbers reasonably well (except for April and Jan which we will discuss later), but there are a lot more tests performed than PUI. Even during the period between the waves, PUI's numbers dropped but tests remained at about 8000 a day. In the graph above I've included the total tests (public+private) and just the private for comparison. The situation report "tests" number (blue) is mostly hidden as its the same as the PUI each day except for a couple of "catch-up" periods?


# How many confirmed cases and positive tests?

You'd think this number would be the easiest to get and understand but there seems to be some big differences between positive tests and confirmed cases. 

## First Wave
In the first wave (April) there seemed to be a lot more positive test results than confirmed cases. Even the number of private positive results was greater than confirmed cases. A single case could be tested multiple times so you would expect positive results to be larger than confirmed cases, however in April it was up 8 times higher (if including public and private results).

## Second Wave

During the second wave positive results and cases were closer up until early February. At this time there was a government inititive to do large amounts of proactive testing in factories with migrant workers. This resulted in a big jump in confirmed cases however it didn't seem to result in a similar jump in positive test results. For some reason these tests seem to be excluded from the testing data. At the same time there isn't a large jump in numbers of tests either. There could be many reasons for this such as a different kinds of tests being used (such as rapid tests or antibody tests) and those aren't part of the data set. It could also mean the testing data is slower than the confirmed cases get reported. This seems possible. As of late Feb the positive results are rising while confirmed cases are falling.

[[ cases.png ]] 


# Is enough testing being done (Positive Rate)?

One way to work out if enough testing is being done is to measure positive rate, or the share of positive results of tests being performed. Since we also have an idea of the share of positive people compared to the people who were tested (at least for free/public) we can also compare this rate. This should answer the question "if we test more will we find more", because if we are currently testing and only finding 1 in 100 positive then testing more might not that much more.  

Since we aren't sure on the confirmed cases in April or the positive test data in Feb it makes it hard to know which positivity metric is more correct.

WHO recommends a positivity rate of under 3%.

Note OurWorldInData seems to be [using both the public and private testing date to determine their positive rate for thailand](https://ourworldindata.org/coronavirus/country/thailand?country=~THA#are-countries-testing-enough-to-monitor-their-outbreak) 

[[ positivity.png ]]

Using positivity as a way to measure testing does depend however how you determine who to test. It assumes everyone has an equal chance of being tested.
The outbreak in with the migrant workers showed that positivity is not enough, since these workers had strong disincentives to not get tested (lack of insurance, illegal immigration status, not much money or time to go to the doctor, fear of losing income by being quarantined etc).


# Where is the testing happening?

This data is taken from the weekly summary of testing across the various Thailand health districts. The data is aggregated in date ranges so for this graph I've averaged the value across those dates. There is also one period of missing data in Nov. It seems to correspond with the public tests but it's hard to tell. This means the total tests done would be more than this.

[[ tests_area.png ]]

# Where are the cases/positive results

I don't yet have a source for confirmed cases by area over time. This graph comes from the public MOPH testing data. It's not clear if this is where the people who tested positive live or just where the labs where the testing took place and some tests were sent to labs in different areas to be processed. The high number of positives in Bangkok during jan/feb suggest that some tests might have related to cases in other provinces?

[[ pos_area.png ]]

# Is enough testing being done in each part of thailand?

Positivity is calculated as pos/tests for each area and then scaled according to the total positivity for that time period.

As previously noted this seems to be missing positives and tests for feb.

[[ positivity_area.png ]]

# Data Sources

Gathers stats from 4 sources and produces some graphs

## Open API Time summary 

- Open API Time summary (2020-01-01 - Yesterday):
  - Confirmed Cases/Deaths
  - https://covid19.th-stat.com/th/api

## MOPH daily situation reports

- MOPH daily situation reports (1 Jan 2020 - Yesterday)
  - PUI/Tested counts
  - contains many other stats (not parsed)
  - https://ddc.moph.go.th/viralpneumonia/situation.php

## MOPH weekly Public and Private Covid testing Powerpoints

- weekly(ish) summary report - (2020-04-04 - a week or 2 ago? (missing mid nov)
- Tests/Positives per health area
- Tests/Positives Public vs Private
- Tests per hospital (not parsed)
- https://service.dmsc.moph.go.th/labscovid19/indexen.php

## Thailand COVID-19 testing data XLSX
- (2020-01-01 - 1-2 weeks ago) 
- Tests/Positive results (only from PCR tests?)
- https://service.dmsc.moph.go.th/labscovid19/indexen.php (link at bottom of page)

