There are several tools you can use to measure network bandwidth in Linux:

1. `iperf`: `iperf` is a popular command-line tool used to measure network bandwidth between two devices. To use it, you need to install it on both the client and server machines. On the server machine, run the command `iperf -s` to start the server. On the client machine, run the command `iperf -c <server IP>` to initiate the test.

[The iftop command explanation](https://eng.libretexts.org/Bookshelves/Computer_Science/Operating_Systems/Linux_-_The_Penguin_Marches_On_(McClanahan)/10%3A_Network_Management/6.11%3A_How_to_Troubleshoot_Networking_Problems/6.11.05%3A_Network_Troubleshooting_Commands_-_iftop#:~:text=The%20mtr%20Command-,The%20iftop%20Command,looks%20like%20an%20external%20interface.)

2. `nload`: nload is a console-based tool that provides real-time monitoring of network traffic. It displays the current network usage in a graph format. You can install it using the command `sudo apt-get install nload`. Once installed, run the command `nload` to start monitoring network traffic. [Source code](https://github.com/rolandriegel/nload) (last commit was 5 years ago)

3. `iftop`: `iftop` is another console-based tool that displays network usage in real-time. It shows the current bandwidth usage for each network connection. You can install it using the command `sudo apt-get install iftop`. Once installed, run the command `sudo iftop -i <interface>` to start monitoring network traffic on a specific interface. [Source Code](https://github.com/soarpenguin/iftop)(last commit 11 years ago)

4. `vnstat`: vnstat is a command-line tool that provides daily, weekly, and monthly network traffic reports. You can install it using the command `sudo apt-get install vnstat`. Once installed, run the command `vnstat` to view the current network usage statistics. You can also use the `vnstat -d`, `vnstat -w`, and `vnstat -m` commands to view daily, weekly, and monthly network usage statistics, respectively.

5. `bmon`: `bmon` is another command-line tool that can be used to monitor network bandwidth. It displays the current bandwidth usage for each network interface in a terminal-based interface. To use bmon, you need to install it on your Linux machine. Once installed, you can run the following command to start monitoring network bandwidth:

`bmon`
This will display the current bandwidth usage for each network interface.

[Source Code](https://github.com/tgraf/bmon)(last commit 6 years ago)

These tools should give you a good idea of your network bandwidth usage on a Linux system.