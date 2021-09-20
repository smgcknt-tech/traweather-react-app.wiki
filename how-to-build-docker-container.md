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
3*2 ()
> テキスト
>> テキスト