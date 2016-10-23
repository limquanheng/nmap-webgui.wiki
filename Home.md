Welcome to the nmap-webgui wiki!

Original Code by https://github.com/savon-noir/nmap-webgui, with the ability to add nmap scans.

Remember to create user directly on Mongodb!




Various debugs, added a simple network graph representation, powered by d3.js. Graphs can be accessed from 2 locations, The tasks page, on the details button and the compare tab.

![3](https://cloud.githubusercontent.com/assets/5868501/19626804/560250f6-996b-11e6-8687-1f7a68e5b9ee.png)

![1](https://cloud.githubusercontent.com/assets/5868501/19626805/5627ea82-996b-11e6-8651-d31a8d10dd24.png)

Scans are done with Celery, with rabbitMQ for updating status.

In addition to the details accordion, open and filtered ports are displayed below as a network graph. Joining line thickness varies according to the state of the port (open/filtered)

![2](https://cloud.githubusercontent.com/assets/5868501/19626806/5631039c-996b-11e6-8184-1ce47aed377c.png)

On the compare tab, you can see the various diagrams generated from all the reports run.

