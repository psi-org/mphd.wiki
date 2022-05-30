# Introduction

It is often common that mistaken can occur at the time of data entry, either with invalid data values or data values that, alongside other values, do not make sense at the time of constructing indicators (e.g. having more children treated than children born in a single period). To minimize the level of error found at the time of data analysis, validations were created. Currently, this project only utilizes validations for data reporting at a facility level for monthly and six-monthly starting april, data reporting periods.

# Validations

## Facility Monthly & Facility Six-Monthly

|Validation name|Period|Instruction|Left|Operation|Right|
|--------|--------|--------|--------|--------|--------|
|MPHD FM - CH.1 Diarrhea 0-59d|Monthly|CH.1 Number of treated diarrhea cases 0-59d (ORS + ORS & Zinc; Left side) is greater than the total number of diarrhea cases 0-59d (diagnosed; Right side). Please review.|CH.1 Diarrhea treated (ORS + ORS & Zinc)|<=|CH1 Diarrhea Diagnosed|