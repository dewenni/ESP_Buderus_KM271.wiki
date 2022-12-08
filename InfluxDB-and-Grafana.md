# my Setup
I´m writing all informations that are transmitted over MQTT into a influxDB Database.  
In my case I'm using node red to receive the MQTT messages and to write it into the influxDB. Everything runs in Docker on my Synology NAS.  
But there are a lot of other possibilities - use the one that fits you best.

To visualize the informations, I'm using [grafana](https://grafana.com) that gets the data out of the influxDB.  
For me this gets me more possibilities to analyze and behavior of the heating system compare to a static dashboard.  

#  Examples
Here are some impressions of what I did with all the informations that comes out of the Logamatic:

<img width="1602" alt="image" src="https://user-images.githubusercontent.com/46074831/206542329-c3cf9e0a-15a4-41c7-aba1-0987e2df8a63.png">

<img width="1601" alt="image" src="https://user-images.githubusercontent.com/46074831/206542380-bf5e2d17-9372-45fc-976e-97ddb719a91e.png">

<img width="1602" alt="image" src="https://user-images.githubusercontent.com/46074831/206542412-5d67ddcc-73f7-4522-82ac-34cda3b744ee.png">
