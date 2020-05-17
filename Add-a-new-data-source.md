Which data-sources are eligible?

- Official, complete, fast-updating. If missing, well-documented and well-structured sources are accepted.

- To have a better idea, check out the [sources](https://github.com/covid19datahub/COVID19dev/tree/master/R) that have already been implemented (`ds_*` files).

How to find an eligible data-source?

- Check our list [of data-sources](https://github.com/covid19datahub/COVID19/wiki/Data-Sources-TODO-List ) that have to be implemented 

- Search online for a new data-source

## Get started 

Install the latest version of the package

```R
# install COVID19
remotes::install_github("covid19datahub/COVID19")
```
  
## Write the R function

Create a new file where you define a function taking care of the following:

- **Load** the COVID19 and (if any) other required packages

  ```R
  # load COVID19
  library("COVID19")
  ```

- **Download** the data 

  ```R
  # example
  repo <- "https://raw.githubusercontent.com/opencovid19-fr"
  url  <- "/data/master/dist/chiffres-cles.csv"
  x    <- read.csv(paste0(repo,url), cache = cache) 
  ```

- **Rename** the columns according to our [format](https://covid19datahub.io/articles/doc/data.html): 

  - `date` (date object)
  - `tests` (cumulative number of tests)
  - `confirmed` (cumulative number of confirmed cases)
  - `deaths` (cumulative number of deaths)
  - `recovered` (cumulative number of recovered)
  - `hosp` (hospitalized on date)
  - `vent` (requiring ventilation on date)
  - `icu` (intensive therapy on date). 

  Remember that only the column `date` is required, all the others could be dropped if the data is missing

  ```R
  # example
  x <- map_data(x, c(
    'date',
    'depistes'      = 'tests',
    'cas_confirmes' = 'confirmed',
    'deces'         = 'deaths',
    'gueris'        = 'recovered',
    'hospitalises'  = 'hosp',
    'reanimation'   = 'icu',
    'granularite',
    'maille_code',
    'maille_nom'
  ))
  ```

- **Format** the data correctly. Most importantly, `date` should be of the format date.

  ``` 
  # example
  x$date <- as.Date(x$date)
  ```

- **Clean** your data! This could include operation such as:

  - Imposing `NA`s on values different than `NA` and numeric
  - Dropping non-useful columns
  - Fixing encoding issues
  - ...

  ```R
  # example
  x <- x %>% 
    distinct(date, maille_code, .keep_all = TRUE)
  ```

- **Filter** your data, based on the function input `level`*(Required only if your data contains more than one level)*

  ```R
  # example
  if(level==1)
    x<- x[x$granularite=="pays",]  
  if(level==2)
    x<- x[x$granularite %in% c("region", "collectivite-outremer"),]
  if(level==3)
    x<- x[x$granularite=="departement",]
  ```

- **Return** the result

**Hints**: you may want to have a look at the [functions](https://github.com/covid19datahub/COVID19/tree/master/R) that have already been implemented (ds_* files).
The utilities that you can find [here](https://covid19datahub.io/reference/) could save you a lot of time!

## Check the format

- Is the output of the function in the correct format? Use [`ds_check_format`](https://covid19datahub.io/reference/ds_check_format.html)
- Is the function working properly with all the possible levels? Run [`ds_check_format`](https://covid19datahub.io/reference/ds_check_format.html) for all levels supported by your function.

  ```R
  # example: check the format of your newly implemented 'new_data_source' function
  x <- new_data_source(level = 1)
  ds_check_format(x, level = 1)
  ```

## Check the data

Try answering the following questions.

- Are the data coherent with the original source?
- Are the data coherent with other sources? (*fast trick*: google COVID19 + country)

## Submit your work

Once you created the function and passed the tests, you're ready for the [pull request](https://github.com/covid19datahub/COVID19/wiki/Create-a-pull-request)!