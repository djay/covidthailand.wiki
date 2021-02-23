# Thailand covid testing numbers

Numbers are taken from ddc.moph.go.th to try to answer a few questions.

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


# How many confirmed cases/positive tests?

You'd think this number would be the easiest to get and understand.

The Confirmed cases seems to be more useful to use than the positive test results as the positive test results seems to exclude the results from tests done as part of the active case finding during Jan/Feb 2021. However confirmed cases in April seem to be much lower than positive tests results during that period which is so far unexplained.

[[ cases.png ]] 



# Is enough testing being done?

WHO recommends a positivity rate of under 3%. This is the number of positive results / number of people tested.
There are several possible numbers that could be used for this. The most accurate is perhaps the purple "Positivity Tests/Cases" line. 

[[ positivity.png ]]

# Where is the testing happening?

This data is taken from the weekly summary of testing across the various Thailand health districts. The data is aggregated in date ranges so for this graph I've averaged the value across those dates. There is also one period of missing data in Nov.

[[ tests_area.png ]]

# Where are the cases/positive results

I don't yet have a source for confirmed cases by area over time. This graph comes from the public MOPH testing data. It's not clear if this is where the people who tested positive live or just where the labs where the testing took place and some tests were sent to labs in different areas to be processed. The high number of positives in Bangkok during jan/feb suggest that some tests might have related to cases in other provinces?

[[ pos_area.png ]]

# Is enough testing being done in each part of thailand?

Positivity is calculated as pos/tests for each area and then scaled according to the total positivity for that time period

[[ positivity_area.png ]]
