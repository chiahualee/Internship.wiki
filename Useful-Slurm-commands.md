1. Describe the status of all the nodes

       sinfo

2. Describe my job status

       squeue -u <username>

3. Submit a batch file

       sbatch -p GPU-shared --gres=gpu:k80:1 -o ./results/2018-07-23-GPU-k80:1 gpuJob.sh
