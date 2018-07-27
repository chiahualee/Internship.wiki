Because you can not really see much information when the time span is as small as one hour, I have used the data from 19th of July 00:00:00 to around noon of 20th of July in order to show some drain/down nodes.  

*** This is how I transformed the data (like taking a snapshot at a specific point of time):
If a job has a start time of 2018-07-19T13:28:35 - 2018-07-19T13:32:21 in sacct, this single job will be converted to four rows with timestamp like the following:
* `2018-07-19T13:29:00 `
* `2018-07-19T13:30:00 `
* `2018-07-19T13:31:00`
* `2018-07-19T13:32:00`

(which means the job wasn't present at 2018-07-19T13:28:00)

## GPU

Graph 6,7,8,9 are in GPU Backlog Dashboard 
Graph 1,2,3,4,5 are in GPU Utilization Dashboard 

1) for Graph 1,2,3,4,5 
Data source: sacct (columns: NodeList, Start, State, End, AllocTRES)/ sacctmgr(columns: TimeStart, TimeEnd,State NodeName)
Data format:

<img src="https://github.com/chiahualee/Internship/blob/master/images/gpu1.png" width="400">

* I am not sure if there are cases where part of one k80 node is drain and the rest are still being used at the same time
Size of the table is 85823 rows * 5 columns

2) 
for graph 8 --Interactive Jobs 
Data source: sacct (columns: JobName, Start, Submit, AllocTRES) 
Data format: (Ignore the start column):

<img src="https://github.com/chiahualee/Internship/blob/master/images/gpu2.png" width="400">

Size of the table is 141 rows * 3 columns

3) 
for graph 6,7,9 (Backlog)
Data Source: sacct (columns: Start, Submit, ReqTRES, Timelimit, User) 
Data format: with granularity down to job 

<img src="https://github.com/chiahualee/Internship/blob/master/images/gpu3.png" width="300">

Size of the table is 996199rows * 4 columns
In elasticsearch, the storage is around 400 mb  (primary storage size 200mb)
(P.S. For a job that waited 10 days to be run, it t will take up 10*24*60 = 14400rows)




# RM

RM Graph 6,7,8,9    RM Utilization Dashboard
RM Graph 1,2,3,4,5     RM Backlog Dashboard

1) For RM graphs 1,2,3,4,5
The y axis: Total number of cores
This is the input data into elasticsearch:
The meaning for each row: (take the first row as an example)
At 2018-07-20T02:10:00 5 RM-shared nodes were  allocated with one core to jobs with COMPLETED state. 

<img src="https://github.com/chiahualee/Internship/blob/master/images/RM1.png" width="400">

2) For RM graphs 6,7,8
<img src="https://github.com/chiahualee/Internship/blob/master/images/RM2.png" width="400">

3) From RM graph 8 (Interactive job)
<img src="https://github.com/chiahualee/Internship/blob/master/images/RM3.png" width="300">




## LM

LM Graph 6,7,8,9     LM Utilization Dashbaord
LM Graph 1,2,3,4,5    LM Backlog Dashboard

1) For LM graphs 1,2,3,4,5
The y axis: Total memories (GB) allocated
The meaning for each row: (take the first row as an example)
At 2018-07-20T07:00:00 1 xl node was allocated with11G memories to a job with COMPLETED state 

<img src="https://github.com/chiahualee/Internship/blob/master/images/LM1.png" width="400">

2) For LM graphs 6,7,9
<img src="https://github.com/chiahualee/Internship/blob/master/images/LM2.png" width="400">

3) For LM graph 8 (interactive jobs)

<img src="https://github.com/chiahualee/Internship/blob/master/images/LM3.png" width="400">