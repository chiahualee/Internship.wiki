Environment: CentOS

1. to know if a package is already downloaded
            
        which inotifywait

2. If it's not there, first download a rpm file

        wget http://springdale.math.ias.edu/data/puias/unsupported/7/x86_64//inotify-tools-3.14-8.sdl7.x86_64.rpm

3. make a directory for this rpm file
     
        mkdir inotify

4. change directory

        cd inotify

5. cp the rmp file at scratch to inotify directory 

        cp ../inotify-tools-3.14-8.sdl7.x86_64.rpm ./

6. extract data out of rpm folder 

        rpm2cpio inotify-tools-3.14-8.sdl7.x86_64.rpm | cpio -idv

7. see what's in the directory 
        
        ls

Output: inotify-tools-3.14-8.sdl7.x86_64.rpm  usr

8. move all files inside user to the current directory

        mv usr/* .

9. remove user directory 

       rm usr -r

10. See what's in the directory after usr is removed

        ls

Output: bin  inotify-tools-3.14-8.sdl7.x86_64.rpm  lib64  share

11. See what's in the bin directory   

        ls bin

Output: inotifywait  inotifywatch

12. export the path 

        export PATH=$PWD/bin:$PATH

13. Check again if inotifywait is now accessible  

        which inotifywait

Output: /pylon5/cc5fp8p/chiahual/inotify/bin/inotifywait

14. If you directly execute your shell script at this time, you will get this error:
error while loading shared libraries: libinotifytools.so.0: cannot open shared object file: No such file or directory. This means you have to export the following path 

        echo 'export LD_LIBRARY_PATH=/pylon5/cc5fp8p/chiahual/inotify/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc

 