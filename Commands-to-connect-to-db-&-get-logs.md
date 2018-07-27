1. Access sacct

       sacct -a -P -X -S 2018-07-19 --format=Account,AllocTRES,JobName,JobID,User,Priority,Partition,QOS,Start,State,Submit,ReqNodes,ReqTRES,ReqMem,Timelimit,NodeList,NNodes,End > test.csv

* -a = All the users (if no -a, then it's just yourself)
* -P = Separate fields by '|' (Like UID|Partition|TimeLimit|Elapsed)
* -X =  Only  show  statistics relevant to the job allocation itself, not taking steps into consideration.
* --format=ALL = Gets all the fields
* "> test.csv" = Log data goes in the test.csv file

* complete guide on using sacct

       man sacct
2. Access sacctmgr (sample of node events yesterday) 
       
       sacctmgr show events event=node Start=070918-00:00:00 End=070918-23:59:59 | head

* complete guide on using sacctmgr 

       man sacctmgr
3. noll db

       psql allocations -Ualloc_read -h noll.psc.edu

4. alloc db

       psql allocations -Ualloc_read -h bell.psc.edu -p 5494


* (sacct -S 070918-00:00:00 -E 070918-01:00:00  -aX -P —format Start,End,Submit,state -s COMPLETED,FAILED,CANCELLED,TIMEOUT,OUT_OF_MEMORY)