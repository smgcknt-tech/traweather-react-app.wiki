## Overall picture  
![Screen Shot 2021-09-21 at 11 14 26](https://user-images.githubusercontent.com/54715182/134101705-65f5896f-2a3e-4b8c-b464-09dc6898929c.png)  

## development  
* build all containers   
`COMPOSE_HTTP_TIMEOUT=300 docker-compose up --build`    
#Use COMPOSE_HTTP_TIMEOUT=300 only if an error occurs.  
`docker-compose down` 

***

## production
* build react container  
`$ docker build -t smgcknt0801/traweather-frontend .`  
`$ docker run -it -p 3000:3000 smgcknt0801/traweather-frontend`  
* build express container  
`$ docker build -t smgcknt0801/traweather-backend .`  
`$ docker run -it -p 5000:5000 smgcknt0801/traweather-backend`  

***

## local (not using docker)
* use this command to start backend server 
`npm run local`  
* add this to package.json in frontend 
`"proxy": "http://localhost:5000"`  

***
## caution  
* if you install new package, you need to rebuild image  

***
## command
* stop container  
`$ docker stop $(docker ps -q)`  
* remove container  
`$ docker rm $(docker ps -aq)`  
* remove image  
`$ docker rmi $(docker images -q)`  
* remove container and image  
`$ docker system prune`  
* remove volume  
`$ docker volume prune`  
* list   
`$ docker container ls`  
* get logs  
`$ docker container logs`  
* execute command in container  
`$ docker container exec {container_name} {command}`  
* access container  
`$ docker exec -it {container_name} /bin/bash`  



***
## reference
* [Nodemon doesn't reload in docker container when files change](https://stackoverflow.com/questions/57946095/nodemon-doesnt-reload-in-docker-container-when-files-change)  
* [React+Docker+DockerComposeの開発環境の構築について説明](https://marsquai.com/745ca65e-e38b-4a8e-8d59-55421be50f7e/f83dca4c-79db-4adf-b007-697c863b82a5/3956cdb7-44ac-410b-b9bc-508c341a45ca/)  
* [Dockerizing a React application with Nodejs Postgres and NginX | dev and prod | step by step](https://www.youtube.com/watch?v=-pTel5FojAQ)  
* [今さら聞けないWebSocketとは~](https://qiita.com/chihiro/items/9d280704c6eff8603389)
* [Docker-docs-ja](https://docs.docker.jp/engine/reference/commandline/build.html)

