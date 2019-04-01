# Complete OS installation
Boot from the SecurityOnion ISO or installation disk
Upon boot completion, run the installation link on the Desktop.

This installation guide begins after first boot following installation of the Operating System.

# First Stage: Security Onion Setup

Follow the prompts in the screens below ensuring you select you listed interfaces
![Configure Interfaces](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-0.png)

![Select Management Interface](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-1.png)

![Select Static](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-2.png)

![Enter Management Interface IP Address](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-3.png)

![Enter Management Interface Subnet Mask](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-4.png)

![Enter Management Interface Gateway Address](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-5.png)

![Enter Management Interface DNS Server IP Address](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-6.png)

![Enter Management Interface Domain Name](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-7.png)

Choose "No, only configure a management interface."  This choice is critical.
![Choose No only configure management interface](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-8.png)

![Select Yes Make Changes](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-9.png)

![Select Yes Reboot](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-10.png)

# Second Stage: Security Onion Setup

![Select Yes Continue](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-11.png)

![Select Yes skip network configuration](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-12.png)

![Select Production Mode](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-13.png)

![Select Existing](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-14.png)

![Enter Master Server IP Address or Hostname](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-15.png)

![Enter a user who can execute as sudo on the master server](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-16.png)

![Select Heavy](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-17.png)

![Select Custom](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-18.png)

Default values are acceptable as the functionality will be disabled in subsequent prompts
![Select OK with no changes](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-19.png)

Check the non management interface from the list
![Select remaining NON MANAGEMENT Interfaces](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-20.png)

![Select Disable the IDS Engine](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-21.png)

![Select Disable Bro](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-22.png)

![Select Disable full packet capture](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-23.png)

![Leave default disk usage and select OK](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-24.png)

![Select Disable Salt](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-25.png)

![Leave Elastic logs default and Select OK](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-26.png)

![Visually confirm entries and select Proceed with changes](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-27.png)

Type "yes" at the prompt, then enter password for master server user
![Type yes and enter master server user password at prompt](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-28.png)

Reboot the system upon completion of the Second Stage

# Third Stage: Host Configuration from Project
Download HELK4SO project and unzip in any directory of your choosing
cd or Change Directory into the HELK4SO folder

![Execute host-setup.sh script](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-29.png)

Follow prompts to identify interfaces and settings for monitored interface
![Follow prompts to identify interfaces and addresses](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-30.png)

Allow beats from monitored subnet or address with [b] option
This command accepts cidr notation as well (10.0.0.0/24) for example
![Enter Management Interface IP Address](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-32.png)

Once complete, the script will prompt for username to connect to master server.
This user must be allowed to execute as sudo on master server.
![Follow prompts to execute as sudo on master server](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-33.png)

Use [e] option and the IP address of the management interface of this sensor in the so-allow prompts
![Allow management ip address of sensor in so-allow](https://github.com/mutedmouse/HELK4SO/blob/master/resources/Setup-34.png)

Reboot and enjoy.  Please add index pattern "logs-*" on the master server to start displaying logs.

[Home](https://github.com/mutedmouse/HELK4SO/wiki/Home)

[Prerequisites](https://github.com/mutedmouse/HELK4SO/wiki/1:-Prerequisites)

[Post Installation](https://github.com/mutedmouse/HELK4SO/wiki/3:-Post-Installation)

[Usage](https://github.com/mutedmouse/HELK4SO/wiki/4:-Usage)

[Resources](https://github.com/mutedmouse/HELK4SO/wiki/5:-Resources)