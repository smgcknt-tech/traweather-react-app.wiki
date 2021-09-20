## development
docker-compose up --build (-d)[^1]    [^1]: Use COMPOSE_HTTP_TIMEOUT = 300 only if an error occurs.
テキスト[^1]
[^1]: 注釈内容
***

## production
docker build -t smgcknt0801/traweather-frontend .  
docker run -it -p 3000:3000 smgcknt0801/traweather-frontend  
docker build -t smgcknt0801/traweather-backend .  
docker run -it -p 5000:5000 smgcknt0801/traweather-backend  