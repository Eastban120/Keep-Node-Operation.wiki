Basic Node Maintenance
Once the node is set up and running you have to monitor while in operation and upgrade it whenever new contracts or new versions of the clients are deployed by the Keep Team.
- Checking
- Updating
- Troubleshooting
- Misc Logs & Alerts

Separate INFURA Accounts
![image](https://user-images.githubusercontent.com/68167410/88484551-07d77b00-cf35-11ea-974e-5dddd0162bab.png)


**ECDSA Node Maintenance**

Verify that ECDSA node is connected to Peers:

Type: sudo docker logs ecdsa --since 5m | grep "connected"

![Imagen](https://user-images.githubusercontent.com/68167410/88097681-2668fb00-cb5e-11ea-94d4-c080e20d5a15.png)

Checking for Keep Creation
![image](https://user-images.githubusercontent.com/68167410/88484709-30ac4000-cf36-11ea-8baf-3a54b48523b2.png)

General Log Checking, searching for "connected" peers

Type: sudo docker logs ecdsa --since 5m | grep "connected"
![image](https://user-images.githubusercontent.com/68167410/88487822-226a1e00-cf4e-11ea-8351-60cf0a68d968.png)

**ECDSA Node Updates**

From time to time, the Contracts in Ethereum that are used for the Keeps may be updated.
In this case you have to do the following:
* Stop the Node --> sudo docker stop ecdsa
* Edit the configuration file that lists the contracts "config.toml" --> nano $HOME/keep-ecdsa/config/config.toml
* Update the Contracts and Lists of Peers as indicated by the Keep Team
  - For example,this update to contracts and List of Peers was made in June 2020 (in green)
![image](https://user-images.githubusercontent.com/68167410/88488480-0026cf00-cf53-11ea-9ef6-cf65551f5cb1.png)

