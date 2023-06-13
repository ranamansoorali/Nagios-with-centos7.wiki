You must be having CentOS7 machine up and running with network access. 
## Introduction 
Nagios is an open-source tool for monitoring network applications, services, and other essential network devices. It detects faults through active monitoring and sends notification alerts when suspicious activity is detected. Similarly, it sends notifications when devices or services are back to their functional state.
You can run
`yum update`
to update your OS.
### There are two ways to install Nagios on you machine.
1. Using Yum repository 2. Downloading the source code and compiling it 
### Installing Nagios from yum repository
It is the easiest way to do it. Just update your OS using `yum update`.

And now run `yum install nagios`.

If you face error not package found, you can try to add epel repo using this command `sudo yum install epel-release`.  

After installing Nagios, create a password file for Nagios login using `sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin` command. 

Start the Nagios service with `systemctl start nagios` and enable it to start on boot using `systemctl enable nagios` command. 

If you have a firewall, open port 80 for web access with `firewall-cmd --add-port=80/tcp --permanent` and reload the firewall settings with `firewall-cmd --reload` command. 

Finally, you can access the Nagios web interface by opening a web browser and navigating to http://<your-server-IP>/nagios, where <your-server-IP> is the IP address or domain name of your CentOS 7 machine.

