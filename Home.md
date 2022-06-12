Welcome to the InfluxQL-Grafana wiki!

First create a new Bucket

![image](https://user-images.githubusercontent.com/38528391/173245479-30e49427-3bda-4a69-aedd-85d43da9c463.png)


Then Create a new Configuration for Telegraf

![image](https://user-images.githubusercontent.com/38528391/173244577-6c896db9-ec53-455f-a743-4917173b425e.png)


Here Take the System to Monitor, and choose the right Bucket.

![image](https://user-images.githubusercontent.com/38528391/173244675-b3a3c15d-0b0c-474f-97a6-1d85d5e94329.png)


Give Name and Description

![image](https://user-images.githubusercontent.com/38528391/173244689-531064a2-ae3c-49a3-9c2f-a76eae8b7881.png)


Test the Configuration and put both in to the CLI

![image](https://user-images.githubusercontent.com/38528391/173249083-8d05d0fd-3f7f-422d-9a97-d861c7dc70af.png)


After that, go to Boards and go to your bucket

![image](https://user-images.githubusercontent.com/38528391/173244778-551fb7c1-1df1-4667-9582-313803656861.png)


Go to Grafana Configuration, and then Data sources

![image](https://user-images.githubusercontent.com/38528391/173244868-1d50812b-f624-43f0-b730-afd1c837e4c4.png)


Add new Data Source

![image](https://user-images.githubusercontent.com/38528391/173244902-2c1b90b2-508a-4c44-a322-9f290db9d781.png)


Give a Name

Query choose InfluxQL

URL: Localhost or Ip from Server

User and Password, is the login to use to log in to Influx GUI

* Create a new HTTP Header
* Header: Authorization
* Value: Token from your admin account in influx and then you have to write (**Token yourtokenxxxxxxxxxxxxxx**)

![image](https://user-images.githubusercontent.com/38528391/173245092-63a9f8c0-6361-467f-a049-716b48d618a9.png)


How to get your Token: Go to Influx GUI, Data, API Tokens click on your admin account and copy the Token.

![image](https://user-images.githubusercontent.com/38528391/173245131-c1291f75-8349-412c-9df8-dcce26b4a37f.png)


Next, change the configureation file from Telegraf

in the config file search: outputs.influxdb_v2

And change these four things

* url: your ip or localhost
* token: Token from your bucket
* organization: your Org name
* bucket: name of your bucket wich is connected to your Telegraf Config

![image](https://user-images.githubusercontent.com/38528391/173245687-43e9caf1-4d4f-4acd-8578-b1c0c25fe177.png)


you cant take your token here
click on your bucket and it opens a new window with your token

![image](https://user-images.githubusercontent.com/38528391/173245730-23bd92c1-04ec-4822-a27d-a2b976645320.png)


After that go back to Grafana and give the name of your Database wich is connected to grafana, the same login like above

and HTTP Method GET

![image](https://user-images.githubusercontent.com/38528391/173245862-59f4e049-1ca9-441d-a17f-e16ae41dadba.png)

click on Save and test

Next go to Import

![image](https://user-images.githubusercontent.com/38528391/173245890-e66629a1-fd43-4318-9d33-b8aeb4efb97d.png)


Give the Number 5955 and click Load

![image](https://user-images.githubusercontent.com/38528391/173245920-b53a1978-7701-4b89-8c5d-f6ce149e9c1e.png)


Give a Name and choose the right Data source

![image](https://user-images.githubusercontent.com/38528391/173245947-9ed9f488-d393-40d2-96c7-33bfea67ce7c.png)


then go to your Dashboards and choose the right datasource and Server and wait about 5 Minutes

![image](https://user-images.githubusercontent.com/38528391/173245983-a6871ab4-4dd5-428c-a148-e15e7fcc2c3a.png)


And that's it.

![image](https://user-images.githubusercontent.com/38528391/173249289-4fc0c129-8361-4100-96e8-287e4e89d255.png)

