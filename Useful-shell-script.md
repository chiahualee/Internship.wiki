1. Use variable

       #!/bin/bash
       MY_SHELL="bash"
       echo "I am ${MY_SHELL}ing on my keyborad."
Output: I am bashing on my keyboard.

2. Assign command output to a variable

       #!/bin/bash
       SERVER_NAME=$(hostname)
       echo "You are running this script on ${SERVER_NAME}."

Output: You are running this script on Linuxsvr.

3.  For loop

        #!/bin/bash
        PICTURES=$(ls *jpg)
        DATE=$(date +%F)
        for PICTURE in $PICTURES
        do
           echo "Renaming ${PICTURE} to ${DATE}"-${PICTURE}"
           mv ${PICTURE} ${DATE}-${PICTURE}
        done    
4. while loop to take sinfo screenshot every 15 seconds

        #!/bin/bash
        while true
        do
           DATE=`date +%T` 
           sinfo > ./sinfos/sinfo_${DATE} 
           sleep 15 
        done

Output: [chiahual@br018 sinfos]$ ls
sinfo_09:56:33  sinfo_10:05:16  sinfo_10:06:01  sinfo_10:06:46  sinfo_10:07:32
sinfo_10:04:44  sinfo_10:05:31  sinfo_10:06:16  sinfo_10:07:02  sinfo_10:07:47
sinfo_10:05:01  sinfo_10:05:46  sinfo_10:06:31  sinfo_10:07:17

5. monitor new files in a directory and copy it to another folder
      
        #!/bin/bash
        inotifywait -m $SCRATCH/dailys -e create |
           while read file; do
               echo "csv file $file" # If so, do your thing here!
               cp -vu $SCRATCH/dailys/*.csv $SCRATCH/dailys_copy/
               #docker cp $file 059:/usr/share/logstash/dailys/.
           done