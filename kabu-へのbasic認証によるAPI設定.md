import request from 'request';
let url = "https://csvex.com/kabu.plus/json/japan-all-stock-prices/daily/japan-all-stock-prices.json"
let username = yourusername; 
let password = yourpassword;
let auth = "Basic " + new Buffer(username + ":" + password).toString("base64");

request.get({
    url: url,
    headers: {
        "Authorization": auth
    }
}, function (error, response, body) {
    console.log('body : ', body);
});
