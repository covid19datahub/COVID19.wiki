COVID19 is a package for programming language r. This page is meant for those, who knows programming (and e.g. csv format), but do not program in r. Using following codes you can easily export the data from r and then load it by your favourite programming language.

## Export data

Install the package COVID19 by writing into R console:

```r
install.packages("COVID19")
```

The data of your choice can be downloaded and processed by following r code:

```r
# import package COVID19
library(COVID19)

# download data
x <- COVID19::covid19("USA",level=2)

# export data to csv
write.csv(x, file="output.csv", row.names=F)
```

Description of function `COVID19::covid19()` can be found in [README.md](https://github.com/covid19datahub/COVID19/blob/master/README.md).

Find more information about function `write.csv` by typing into r console:

```r
?write.csv
```

The exported file is `output.csv`. Read it using some csv-reading library in your favourite language.

## Load into Python

```python
import csv

with open("output.csv") as f:
    rdr = csv.reader(f)
    header = next(rdr)
    data = [line for line in rdr]
```

## Load into Node

In example we use popular node library [csv-parse](https://csv.js.org/).

```node

// standard
var fs = require('fs');
// install from npm
var parse = require('csv-parse');


fs.createReadStream('output.csv')
    // create pipe for read
    .pipe(parse())
    // callback for each line
    .on('data', (row) => {
        for(i in row) {
            item = row[i];
            // process item
        }
    })
    // callback for end
    .on('end', () => {
        console.log('CSV file successfully processed');
    });
```

*More languages will be added.*

