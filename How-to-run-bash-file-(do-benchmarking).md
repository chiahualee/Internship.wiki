* Simple Script
1. create a file
       
       touch script.sh

2. view the script

       vi script.sh
3. change to edit mode
       
       i
4. Create a sample script file

       #!/bin/bash
       echo "Scripting is fun!"

5. save and exit the file 

       esc
       :wq
6. activate the script(the script becomes green)

       chmod 755 script.sh

7. run the script
 
       ./script.sh

* Tutorial Benchmarking

1. Convert your jupyter notebook to a .py format 

2. Create a small script to submit batch job on Bridges (Sample Code: [https://github.com/chiahualee/Internship/blob/master/Tutoril/benchmark/gpuJob.sh](gpuJob.sh) )

3. But we do not directly run with that small script. Instead, we write another script so that multiple batch jobs can be submitted at once using different resources. (Smple Code: [https://github.com/chiahualee/Internship/blob/master/Tutorial/benchmark/benchmark.sh](benchmark.sh))

         ./[benchmark.sh]

4. The output of the jobs are located in the results folder

[chiahual@br018 results]$ ls
2018-07-26-CPU-RM:1   2018-07-26-CPU-RM:2   2018-07-26-CPU-RM:4
2018-07-26-CPU-RM:10  2018-07-26-CPU-RM:20  2018-07-26-CPU-RM:5
2018-07-26-CPU-RM:11  2018-07-26-CPU-RM:21  2018-07-26-CPU-RM:6
2018-07-26-CPU-RM:12  2018-07-26-CPU-RM:22  2018-07-26-CPU-RM:7
2018-07-26-CPU-RM:13  2018-07-26-CPU-RM:23  2018-07-26-CPU-RM:8
2018-07-26-CPU-RM:14  2018-07-26-CPU-RM:24  2018-07-26-CPU-RM:9
2018-07-26-CPU-RM:15  2018-07-26-CPU-RM:25  2018-07-26-GPU-k80:1
2018-07-26-CPU-RM:16  2018-07-26-CPU-RM:26  2018-07-26-GPU-k80:2
2018-07-26-CPU-RM:17  2018-07-26-CPU-RM:27  2018-07-26-GPU-k80:3
2018-07-26-CPU-RM:18  2018-07-26-CPU-RM:28
2018-07-26-CPU-RM:19  2018-07-26-CPU-RM:3

5. Collect and format the results in tabular form (Sample Code: https://github.com/chiahualee/Internship/blob/master/Tutorial/benchmark/Benchmark_Format.ipynb)



