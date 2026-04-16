# Reproducing Customized Cowrie SSH Honeypot
## Ross Imbrock, Emma Ryan, Nick Jones

## Cowrie Setup
Since we have customized our honeypot it would be best to use our files provided instead of recloning Cowrie, however if debugging is needed during the setup https://cowrie.readthedocs.io/en/latest/INSTALL.html is the guide for setting up a Cowrie honeypot.

To set up our project on a Linux system:

1) Run ```sudo apt-get install git python3-virtualenv libssl-dev libffi-dev build-essential libpython3-dev python3-minimal authbind virtualenv```
2) If you have intentions of continuing the project, create a new user other than the root user for saftey
```sudo adduser --disabled-password cowrie```
```sudo su - cowrie```
and to reroute your SSH use port 2222 for your admin controls, so port 22 can be open and have the default SSH port for traffic.
```sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222```
3) Create a Python virtual env ```python -m venv cowrie-env```
4) Run ```source cowrie-env/bin/activate```
5) Run ```python -m pip install --upgrade pip```
6) Run ```python -m pip install --upgrade -r requirements.txt```
7) To start the Cowrie server run ```bin/cowrie start```
To stop the server run ```bin/cowrie stop```

This will launch the Cowrie server for further sample collection, and build upon our previous samples.

## Modified Files
Heres a list of the files modified for our commands to have customized outputs referenced in the presentation and evaluation report.
- uname - ```cowrie/src/commands/uname.py``` and ```cowrie/etc/cowrie.cfg```
- df - ```cowrie/share/cowrie/txtcmds/bin/df```
- lscpu - ```cowrie/share/cowrie/txtcmds/usr/bin/lscpu```
- top - ```cowrie/share/cowrie/txtcmds/usr/bin/top```
- ifconfig - ```cowrie/share/cowrie/txtcmds/usr/sbin/ifconfig``` (which we custom made)

## To See Our Collected Samples
1) For log files naviate to ```cowrie/var/log/cowrie/``` to see a list of all json log files that have the attacker's logged information.
The ```cowrie.json``` file has the most recent attacks in the latest run of the server
2) To see the attacks our server was able to save navigate to  ```cowrie/var/lib/tty``` and run ```ls``` to see the saved attacks. If you want to replay an attack execute ```python3 /home/cowrie/cowrie/bin/playlog <file>``` for example ```python3 /home/cowrie/cowrie/bin/playlog 34817e2ec0e1b80f1d9ad9e3aceda6b87dcfc76e1593c23ed5760425feb6bc67```
3) To see the downloaded files from the attacks navigate to ```cowrie/var/lib/downloads```. These can be analyzed with tools like Ghidra to determine what kind of malware it is.

## Reproducing the statistic for our Cowrie Honeypot
To reproduce the statistics presented in the evaluation report and presentation, there is a Logs.zip file created in the cowrie folder (which originate from the ```cowrie/var/log/cowrie/``` folder).
You can either read these JSON files manually to see our data, or you can automate the processing of the data with Splunk and the Logs.zip file.
With this file, navigate to https://www.splunk.com/ and create an account and start their services (we did the free trial).
Then upload Logs.zip in their input data page, and click search.

To see all countries the attacks come from run:

```source="Logs.zip:*" eventid="cowrie.login.*" | iplocation src_ip | stats count by Country | geom geo_countries featureIdField=Country```

To see all login attempts run:

```source="Logs.zip:*" eventid="cowrie.login.*" | iplocation src_ip | top limit=5 Country```

To see successful logins vs failed logins run:

```source="Logs.zip:*" (eventid="cowrie.login.success" OR eventid="cowrie.login.failed") | stats count(eval(eventid="cowrie.login.success")) as Successful_Logins, count(eval(eventid="cowrie.login.failed")) as Failed_Logins```

To see the top 5 usernames used run:

```source="Logs.zip:*" | top limit=5 username```

To see the top 5 passwords used run:

```source="Logs.zip:*" | top limit=5 password```

To see the top 5 commands used run:

```source="Logs.zip:*" | top limit=5 input```