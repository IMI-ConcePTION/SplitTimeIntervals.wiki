# SplitTimeIntervals

## Context

SplitTimeIntervals is meant to be used in studies where the observation periods of subjects must be split in intervals, for instance in pregnancy studies when pregnancies must be split in trimesters 

## Purpose
SplitTimeIntervals takes as input a dataset with a start date and an end date, and multiple intervals in between. The outut is a dataset where each original record is split in as many records as the intermediate dates, plus one. 

<img src="https://github.com/IMI-ConcePTION/SplitTimeIntervals/blob/document/doc/STI.PNG" width="700" height="135" >



## Input

- Structure of input data: 
  - a dataset with
    - identifier of the record
    - start and end date of each record
    - start date of each intermediate interval

## Parameters

  - **dataset (str)**: name of the data.table input dataset
  - **id_SplitTimeIntervals (str)**: name of the variable containing the identifier of the record
  - **start_date (str)**: name of the variable containing the start date of record; the variable must be a date variable
  - **end_date (str)**: name of the variable containing the end date of record; the variable must be a date variable
  - **id_vars (vector)**: a vector containing all the constant variables (excluding id_SplitTimeIntervals, start_date and end_date) 
  - **start_intervals (list of strings)**: list of variable names, each containing a date
  - **label_of_split_records (list of strings)**: list of labels that each new record will contain 
  - **labelvar (str)**: name of the variable containing the labels of the new records
  - **include_end (bool)**: (optional) default FALSE: if TRUE, the date of the 'start_interval' is included in the previous interval, instead of being inlcuded in the new one
  - **include_NA_intervals (bool)**: (optional) default FALSE: if TRUE, the NA intervals are included 

##	Action
- Reshape the original dataset 

##	Structure of output
 - a dataset with
    - identifier of the record
    - identifier of the interval
    - start and end date of each interval

## Example

- Input: **DT**

|person_id |age | start_date | end_date |intermediate_date|
|----------|----|------------|----------|-----------------|
|1         | 34 |2020-01-01  |2020-06-30|   2020-03-01    |
|2         | 26 |2015-03-05  |2018-07-02|   2017-04-17    |


```
DT_splitted <- SplitTimeIntervals(dataset = DT,
                                  id_SplitTimeIntervals = "person_id ",
                                  start_date = "start_date",
                                  end_date = "end_date",
                                  id_vars = c("age"),
                                  start_intervals = list("intermediate_date") ,
                                  label_of_split_records = c("first", "second"),
                                  labelvar = "interval")
```
- Output: **DT_splitted**

| person_id |age | start_date  | end_date   | interval | start      | end        |
|-----------|----|-------------|------------|----------|------------|------------|
| 1         | 34 | 2020-01-01  | 2020-06-30 | first    | 2020-01-01 | 2020-02-29 |
| 1         | 34 | 2020-01-01  | 2020-06-30 | second   | 2020-03-01 | 2020-06-30 |
| 2         | 26 | 2015-03-05  | 2018-07-02 | first    | 2015-03-05 | 2017-04-16 |
| 2         | 26 | 2015-03-05  | 2018-07-02 | second   | 2017-04-17 | 2018-07-02 |
## Other examples

See other examples in the code tab at 
