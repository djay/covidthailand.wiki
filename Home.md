# Thailand covid testing numbers

Numbers are taken from ddc.moph.go.th to try to answer a few questions.

# How much Covid testing is Thailand doing?

This was the original question I wanted to answer. There was people saying there were few cases because there was little testing. This seemed unlikely because even if there was little free testing, private testing has been widely available and also due to universal health care the very sick would end up in hospital and most likely get tested. But still, better to see the real numbers.

## PUI Counts

I'd long suspected PUI counts is a good proxy for testing numbers. PUI stands for Person Under Investigation and represents someone MOPH has determined is a high risk of having Covid. There is a formal criteria which is available and is a mix of symptoms and who you have had contact with. 
Then I started seeing Test numbers appear next to daily PUI numbers so I started by trying find an existing graph or data source for these daily reported numbers. MOPH apis don't report this. Just cases, deaths, hospitalisations and recoveries. Turns out that there is a daily situation report in PDF format with tables a cumulative PUI number among other data. There are Thai versions and English translations (delayed by a few days). I'm parsing both getting numbers back to April 2020. 

[[ tests.png ]]

It turns out the "Tests" number in the situation reports is unlikely to mean "Tests Performed" but rather a measure of the number people tested including those who did not meet PUI criteria. This number is not very useful as it seems to just be the PUI number with 

After this I discovered OurWorldInData was also graphing Thailand testing data. However at that time it was at least a month out of date.

<iframe src="https://ourworldindata.org/grapher/daily-tests-per-thousand-people-smoothed-7-day?tab=chart&stackMode=absolute&time=earliest..latest&country=~THA&region=World" loading="lazy" style="width: 100%; height: 600px; border: 0px none;"></iframe>

After talking to OurWorldInData about if they could use the PUI numbers instead to get more up to date testing data they said that MOPH had made available an XLSX on their site previously that had actual testing data and this is what they preferred to use. 

A few days later they let me know the XLSX data was available again and updated

There are two sourcing for testing data. The situation reports quote a PUI and Tests performed numbers. However they are largely follow the same curve which indicates the Tests number is most likely "People tested" rather than actually tests performed. It is about 30% larger than the PUI number which seems to indicate it might include those tested privately that weren't considered for free testing since they didn't qualify for the PUI criteria. PUI stands for Person Under Investigation and the criteria determine that someone should be tested based on their symptoms and/or who they have had contact with. That criteria has changed over time.

The other source of testing seems to show numbers of tests performed and is consistently higher than the PUI numbers indicating it most likely includes private tests and repeat tests.





# Is enough testing being done?

WHO recommends a positivity rate of under 3%. This is the number of positive results / number of people tested.
There are several possible numbers that could be used for this. The most accurate is perhaps the purple "Positivity Tests/Cases" line. 

[[ positivity.png ]]

# How many confirmed cases?

The Confirmed cases seems to be more useful to use than the positive test results as the positive test results seems to exclude the results from tests done as part of the active case finding during Jan/Feb 2021. However confirmed cases in April seem to be much lower than positive tests results during that period which is so far unexplained.

[[ cases.png ]] 


# Where is the testing happening?

This data is taken from the weekly summary of testing across the various Thailand health districts. 

[[ tests_area.png ]]

