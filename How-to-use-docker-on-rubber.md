### Docker commands (step by step)

1. ssh onto rubber 


`<pscusername>@rubber.bridges.psc.edu`
 
2. List all the containers in the docker

`docker ps`

![docker ps](https://github.com/chiahualee/Internship/blob/master/images/docker1.png)

3. Find the container id you want and enter container to see what files are inside (switch to bash mode )

* Method1: You don't need to type the entire id
`docker exec -it 1a864469cadc bash`
* Method2: You don't need to type the entire id
`docker exec -it 1a8 bash`



4. Find out current path 
`pwd`

  
5. Two steps to copy files from local to docker container on rubber:


* Scp from local to rubber 
`scp /Users/chiahualee/Documents/Summer_2018/dashboard/logstash-6.2.4/conf_files/gpu_rubber.conf chiahual@rubber.bridges.psc.edu:/home/<pscusername>/.`
* Copy files from rubber into container (inside the container the file is read only --> can only edit outside)
    5. Copy file from local to rubber 
* Logstash conf files are in the pipeline directory
 `docker cp docker.conf  fa835f732a66:/usr/share/logstash/pipeline/.`
* Configuration files are in config directory
 `docker cp logstash.yml  fa835f732a66:/usr/share/logstash/config/.`


6.  Commit 

    `docker commit  fa835f732a66 local/logstash:alice`



7. Stop the current docker 
    ` docker stop cedfc018d4d1 && docker rm cedfc018d4d1`


9. Run the new one
  `   docker run --rm -it -p 9603:9600 local/logstash:alice`
`     docker run  -it -p 9602:9600 local/logstash:alice`

You can run a new one from existing container like local/logstash:dev and commit to a different name like local/logstash:alice_3


Open Kibana on the browser

http://rubber.bridges.psc.edu:5601/

