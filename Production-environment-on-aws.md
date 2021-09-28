![image](https://user-images.githubusercontent.com/54715182/135028393-ce762d9c-cb13-413c-b6fc-0b3eb47b673e.png)


## version
* node v14.17.6 
* psql (PostgreSQL) 12.8 (Ubuntu 12.8-0ubuntu0.20.04.1)
* nginx version: nginx/1.18.0 (Ubuntu)

***
## pm2
pm2 restart server when rebooted
* restart pm2 when environment valuable is changed  
`$ pm2 restart 0 --update-env`   
* check status  
`$ pm2 status`
* check logs   
`$ pm2 logs`
 
***
## reference
* [Deploying Full Stack App onto Ubuntu/AWS: Postgres, Express, React, Node + SSL Let's Encrypt](https://www.youtube.com/watch?v=NjYsXuSBZ5U)  