***
## command  
* start CloudWatchAgent  
$ `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s`

* check status  
$ `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status`

* stop  CloudWatchAgent
$ `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a stop`


***
## reference
* [（初心者向け）EC2に CloudWatch エージェントをインストールして SSM で起動する](https://dev.classmethod.jp/articles/ec2-how-to-install-cloudwatch-agent-for-beginner/)  
* [ログファイルをCloudWatchで表示する](https://tech.fusic.co.jp/posts/2020-12-12-cloudwatch-agent/)  
* [[AWS] Ubuntu EC2インスタンスのメモリ使用率をCloudWatchに連携する](https://qiita.com/VA_nakatsu/items/2012bb3038d468005fe2) 