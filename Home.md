Welcome to the BGCPPChallenge wiki!

The steps to test the developed challenge will be the following: 
1. git clone \<git repository URL\>
2. cd \<local repository folder\>
3. docker run -d -it gcc /bin/bash
4. docker ps
5. docker cp \<source code file\> \<container\>:/\<source code file\>
6. docker exec -it <container> /bin/bash
7. \<execute steps to setup required libraries to compile and execute the program mentioned in the Readme.md\>
8. g++ \<source code file(s)\> -o <executable file> -l \<library1\> -l \<library1\>
9. ./ \<executable file\> \<XSD file location\>
