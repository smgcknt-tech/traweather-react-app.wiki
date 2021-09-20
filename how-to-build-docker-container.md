## development
1. docker-compose up --build  
Use COMPOSE_HTTP_TIMEOUT = 300 only if an error occurs.

***

## production
1. docker build -t smgcknt0801/traweather-frontend .  
2. docker run -it -p 3000:3000 smgcknt0801/traweather-frontend  
3. docker build -t smgcknt0801/traweather-backend .  
4. docker run -it -p 5000:5000 smgcknt0801/traweather-backend  

***
## reference
[今さら聞けないWebSocket~WebSocketとは~](https://qiita.com/chihiro/items/9d280704c6eff8603389)