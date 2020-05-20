Being able to collect demographic data, geographic information, and external identiiers is key to merge COVID-19 data with exogenous variables for a better understanding of the virus.

## What sources are accepted?

The quality of the sources is one of our pillars. We always try to refer to government, university, federal sites or qualified information portals (such as Wikipedia) to ensure data quality.

## Which files should I work on?

[Here](https://github.com/covid19datahub/COVID19/tree/master/inst/extdata/db) you will find the csv files to work on. The level of detail is expressed as follows:

- [ISO.csv](https://github.com/covid19datahub/COVID19/blob/master/inst/extdata/db/ISO.csv) file is the one that deals with listing all the countries.
- The files relating to regions/cities of each country are called with the iso code of the country, e.g. `ITA.csv` for Italy.
- [src.csv](https://github.com/covid19datahub/COVID19/blob/master/inst/extdata/src.csv) file is used to store data sources.

You can improve the csv files available by (programmatically or manually) filling-in the missing values.
An important mention is made for the "key" values of our datasets: this information can be very useful for anyone who needs to do research and analysis on our data, feel free to also add the values related to the indexing keys in the various csv files in the in case you found reliable sources.
As for Windows, I strongly suggest the use of the [CSVFileView freeware tool](https://www.nirsoft.net/utils/csv_file_view.html) for ease of use.
For users of the Unix world, the [csvkit 1.0.5 suite](https://csvkit.readthedocs.io/en/latest/) allows you to work well on csv. This suite is integrated with a collection of Python utilities. Among these is *csvjoin*, for example.

## Get started

Let's start with a practical example:
Once you have cloned the repository on github desktop (for more information you can refer to our [guide](https://github.com/covid19datahub/COVID19/wiki/Work-with-Git-(advanced))), you find an authoritative source (in this case wikipedia) which contains information on the population and geographic data on the provinces of Colombia.
The first step 

![COL.csv before adding values](https://storage.covid19datahub.io/wiki/1_csv_tutorial_covid.jpg)

In this case at the link: https://en.wikipedia.org/wiki/Departments_of_Colombia you can obtain almost all the information you need concerning the population and the latitude and longitude data of the departments that you find in the csv file.
In manual or programmatic way you can go to fill these values (in case it is done programmatically, the various identifiers can be useful to do a merge)

![COL.csv after adding values](https://storage.covid19datahub.io/wiki/2_csv_tutorial_covid.jpg)

Once all the values you have found have been added, we will take care of updating the [src.csv](https://github.com/covid19datahub/COVID19/blob/master/inst/extdata/src.csv) file with the sources from which you have retrieved the information.

## Minor Contribution

It is possible to suggest changes directly using the github web platform in 2 simple steps. 

- If you want to suggest a change for some values of a certain number of records, you can simply click on the icon highlighted in the image.

![FRA.csv before update](https://storage.covid19datahub.io/wiki/4_csv_tutorial_covid.png)

- Once you edit the file (Be aware that south latitude and west longitude are negative values), you can proceed with the proposal for the change. Then, remember to submit your work by creating a pull requests as explained in the next paragraph.

![FRA.csv after update](https://storage.covid19datahub.io/wiki/5_csv_tutorial_covid.png)

## Submit your work

Once you've completed your changes, you're ready for the pull request. Remember to fill in the form with information regarding your work. It's necessary to clearly state where the data come from (data source + year) in order to keep track of the sources

![COL.csv pull_request](https://storage.covid19datahub.io/wiki/3_csv_tutorial_covid.jpg)

## Earn a badge

Once your pull request has been accepted, we will award you a [badge](https://eu.badgr.com/public/badges/MC89IAjTTLGs3geP3xHjRw)!