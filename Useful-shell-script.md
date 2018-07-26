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
 
