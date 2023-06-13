# Installing Nagios by compiling from source
To install Nagios by compiling from source, start by updating your CentOS 7 OS with `yum update` command.

Create nagios user and group by using 

`useradd nagios`

`groupadd nagcmd`

`usermod -aG nagcmd nagios`

`usermod -aG nagcmd apache`

Install the necessary packages by running `yum install httpd php gcc glibc glibc-common gd gd-devel make net-snmp openssl-devel xinetd unzip` command.

Next, download and extract the Nagios source code using `curl -L -O https://github.com/NagiosEnterprises/nagioscore/archive/nagios-4.4.9.tar.gz`
 and `tar xvf nagios-4.4.9.tar.gz` commands respectively.

Proceed with the compilation and installation steps:
`cd nagioscore-nagios-4.4.9/`

`./configure`

`make all`

`make install`

`make install-init`

`make install-commandmode`

`make install-config`

`make install-webconf`

 Create a user to login into the nagios dashboard and give it a password using

`htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin `

Start the Apache service with `systemctl start httpd `and enable it to start on boot using `systemctl enable httpd`.

Start the Nagios service with `systemctl start nagios` and enable it to start on boot with `systemctl enable nagios` commands.

If you have a firewall, open port 80 for web access using `firewall-cmd --add-port=80/tcp --permanent` and reload the firewall settings with `firewall-cmd --reload` command.

Finally, access the Nagios web interface by opening a web browser and navigating to http://<your-server-IP>/nagios, where <your-server-IP> is the IP address or domain name of your CentOS 7 machine.

Note: While installing nagios by compiling the source code you might face some errors make sure to check your _**cgi.cfg**_ in the starting of this file there is path of _**__main_config_file__**_ sometimes there is a path _** minimal.cfg**_ you need to change the path to _**nagios.cfg**_ and it'll work. 