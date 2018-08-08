1. list all docker images
       
       docker images

2. remove an image

       docker rmi <imageid>
3. change image tag name
  
       docker tag <old_name> <new_name>

4. see the content in an image

       docker run -it image_name sh