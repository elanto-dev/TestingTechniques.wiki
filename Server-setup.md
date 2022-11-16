Source: https://www.howtoforge.com/how-to-install-matrix-synapse-chat-on-ubuntu-22-04/

# Setup server

To set up Matrix server you can use this tutorial. The tutorial only covers VM VirtualBox, since this is the thing I used.

The configured virtual machine that can be set up can be downloaded here (almost 7GB):
 
https://1drv.ms/u/s!Ah--kYm75uZXhMAQPuuTHdDGP_8h4A

After downloading the OVA, add machine to the VB through **Import appliance**:

![image](https://user-images.githubusercontent.com/49846331/194850554-c3f04b0e-cb3b-423b-b2c3-ab317eb49547.png)

Finish import of the machine and check your network settings in **Settings** -> **Network**. The adapter should be bridged adapter, that allows all hosts (your adapter name and type might differ): 

![image](https://user-images.githubusercontent.com/49846331/194851323-3971b1ec-f230-4657-b1ab-21daa3f5b0f5.png)

User password can be asked from me. Once you are in, check the IP-address of this machine. When server was set up, it was equal to 192.168.0.170 and all the parameters use this IP. Once you get the IP like shown below, you can continues with setting up Matrix Synapse.

![image](https://user-images.githubusercontent.com/49846331/194861250-09767632-53e2-4495-a851-e709bb9f07c4.png)

# Setting up Matrix Synapse
Got to **/etc/matrix-synapse** location and edit **homeserver.yaml** file using your favourite editor and sudo rights.

![image](https://user-images.githubusercontent.com/49846331/194866338-34f57e96-5ef1-4da9-9a14-85fe32897027.png)

Change **bind_addresses** to the IP address you got from ifconfig:

![image](https://user-images.githubusercontent.com/49846331/194866663-3bb31584-6f4c-409a-be5c-3dedf81d092e.png)

Save the file and restart the synapse using command ```systemctl restart matrix-synapse```:

![image](https://user-images.githubusercontent.com/49846331/194867376-5aa78708-6fb5-4be4-a04f-39b6b0198313.png)

Now you should be able to reach your server from your VM. Open the browser and type in **http://localhost:8008**. To reach the server from your host machine: try to ping it, if it succeeds then try to reach the web-page from your browser using **http://192.168.0.120:8008** or **https://192.168.0.120:443**. You should be able to see the following: 

![image](https://user-images.githubusercontent.com/49846331/194868596-727038ab-a221-4ce3-92d7-02a1591f2ef1.png)

Now you can launch any of the matrix clients (e.g. https://app.element.io/). At the login page, where you are suggested to select home server, press edit and add your home server address (e.g. https://192.168.0.120:443) and now you can log in with username _matrixadmin_ and password _admin_. 

When using the python script make sure to update the `server_ip` in the  `constants.py` with the ip address of the virtual machine.
