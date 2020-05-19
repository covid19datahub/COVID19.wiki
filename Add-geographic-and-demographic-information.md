Being able to collect geographic and demographic information is key to merge COVID-19 data with exogenous variables for a better understanding of the virus.

## What sources are accepted?

The quality of the sources is one of our pillars. We always try to refer to government, university, federal sites or qualified information portals (such as Wikipedia) to ensure data quality.

## Which files should I work on?

[Here](https://github.com/covid19datahub/COVID19/tree/master/inst/extdata/db) you will find the csv files to work on. The level of detail is expressed as follows:

- [ISO.csv](https://github.com/covid19datahub/COVID19/blob/master/inst/extdata/db/ISO.csv) file is the one that deals with listing all the countries.
- The files relating to regions/cities of each country are called with the iso code of the country, e.g. `ITA.csv` for Italy.
- [src.csv](https://github.com/covid19datahub/COVID19/blob/master/inst/extdata/src.csv) file is used to store data sources.

You can improve the csv files available by (programmatically or manually) filling-in the missing values. 

## Get started

Let's start with a practical example:
You find an authoritative source (in this case wikipedia) which contains information on the population and geographic data on the provinces of Colombia.

![COL.csv before adding values](https:/storage.covid19datahub.io/wiki/1_csv_tutorial_covid.jpg)

In this case at the link: https://en.wikipedia.org/wiki/Departments_of_Colombia you can obtain almost all the information you need concerning the population and the latitude and longitude data of the departments that you find in the csv file.
In manual or programmatic way you can go to fill these values (in case it is done programmatically, the various identifiers can be useful to do a merge)

![COL.csv after adding values](https:/storage.covid19datahub.io/wiki/2_csv_tutorial_covid.jpg)

Once all the values you have found have been added, we will take care of updating the *[src.csv](https://github.com/covid19datahub/COVID19/blob/master/inst/extdata/src.csv)* file with the sources from which you have retrieved the information.

## Submit your work

Once you've completed your changes, you're ready for the pull request.

![COL.csv pull_request](https:/storage.covid19datahub.io/wiki/3_csv_tutorial_covid.jpg)

Remember to fill in the form with information regarding your work.
It's necessary to clearly state where the data come from (data source + year) in order to keep track of the sources

## Earn a badge

Once your pull request has been accepted, we will award you a [badge](https://eu.badgr.com/public/badges/MC89IAjTTLGs3geP3xHjRw)!