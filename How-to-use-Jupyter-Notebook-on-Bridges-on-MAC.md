1. Open one terminal and ssh onto bridges

        <pscusername>@bridges.psc.edu

2. Request Resources (remember the gpu node number you get EX: gpu045)

        interact --gpu -t 3:00:00

3. Load relevant modules
        
        module load AI/anaconda3-5.1.0_gpu

4. start working on that particular virtualenv
        
        source activate $AI_ENV

5. Open jupyter notebook
        
        jupyter notebook --no-browser --ip=0.0.0.0

6. Open another terminal (The first port is your the local port, the second is the port on bridges)
Remember if you are already running jupyter notebook on the local, then you have to pick a different port number.
  
        ssh -L 8888:<gpunodenumber>.pvt.bridges.psc.edu:8888 <pscursername>@bridges.psc.edu
  
7. Paste the link given in the previous terminal into the browser (Remember change the port number based accordingly if you have changed it in step 6. The default is 8888. )

        Copy/paste this URL into your browser when you connect for the first time,
           to login with a token:
            http://localhost:8888/?token=c21ece82c5fe265d1ccc45149bcdbf4dda82b1445fd100b2


