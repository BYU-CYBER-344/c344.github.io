---
title: "HW 3: Host Firewalls"
---
Your computer has a host firewall—or, at least, it should. A *host firewall* is software that runs on an individual computer and controls network traffic to and from that computer. This contrasts with a network firewall, which usually runs on dedicated hardware at the boundary between a local-area network and the internet.

On **Windows**, the host firewall is **Windows Defender Firewall**. It is part of the **Windows Security** toolset, which also includes **Microsoft Defender Antivirus** and **Microsoft Defender SmartScreen**.

On **macOS**, two services jointly perform the role of a host firewall. The **Application Firewall** controls incoming network access by applications, while **Packet Filter**, or **PF**, controls network traffic at the packet and port levels.

On **Linux**, the host-firewall framework is **Netfilter**, which is built into the Linux kernel. Netfilter is commonly configured through tools such as **UFW (Uncomplicated Firewall)**, although UFW is an optional application and is not used by every Linux distribution.

In this homework assignment, you will review the existing settings on your host firewall, experiment with changing a few settings, and write up your findings. What you learn here will inform your **Lab 3** assignment, in which you will use a host firewall and related tools to harden a web server running on Ubuntu.

Choose one of the three options below: **Windows**, **macOS**, or **Linux**; whichever is most convenient or is your "daily driver."

## Windows

To perform these tasks, you need administrator access to Windows. Therefore, if you are completing this homework on a lab computer where you do not have administrator access, you will need to use a Windows virtual machine on which you do have administrator rights.

Open **Windows Defender Firewall**. The easiest way to find it is to search for it from the Start menu.

The basic settings interface is relatively limited. Take note of the following:

* There are distinct settings for private and public networks. Some computers may also display a domain network profile. When you connect to a network, you can indicate whether it is private or public in your network settings. New networks are generally treated as public by default.
* You can turn the firewall on or off.
* You can control whether Windows notifies you when an application is blocked from accessing the network.

Select **Advanced settings**. This opens the interface containing the firewall rules.

Take note of the following:

* The top entry in the left column displays the overall firewall profile. In particular, it shows the default actions for inbound and outbound connections that do not match a rule.
* **Inbound Rules** lists the active rules controlling inbound network connections.
* **Outbound Rules** lists the active rules controlling outbound network connections.

Do the following:

1. In **Outbound Rules**, add a rule that blocks outbound TCP traffic to port 80, the standard port for HTTP.
2. Open your browser and attempt to browse to [http://echo.dicax.org](http://echo.dicax.org). (Be sure to specify HTTP, not HTTPS.) The request should fail.
3. Open your browser and attempt to browse to [https://echo.dicax.org](https://echo.dicax.org) (with HTTPS). The request should succeed.
4. Disable your new rule and attempt to access the same URLs again. Both requests should succeed.

Proceed to the **Writeup and Submission** section below to complete this homework.

## macOS

*If you encounter problems with these instructions, consult [this article](https://inventivehq.com/knowledge-base/macos/how-to-configure-macos-firewall-pf), the `pf.conf` and `pfctl` man pages (`man pf.conf`, `man pfctl`), and/or an AI assistant.*

**macOS** has two services that jointly perform the role of a host firewall. The **Application Firewall** controls *incoming* network access by application, while **Packet Filter (PF)** handles packet-level rules in both directions. The Application Firewall cannot block outbound traffic, which is why the port 80 exercise below uses PF.

You need an administrator account on the Mac for these steps.

### Application Firewall

Open the **macOS Application Firewall** at `Apple menu > System Settings > Network > Firewall`. (On macOS 12 Monterey and earlier it is at `System Preferences > Security & Privacy > Firewall`.)

Take note of the following:

* How to turn the firewall on or off. It is **off** by default on most Macs.
* Select **Options…** to see the rest of the settings:
    * **Block all incoming connections** blocks every incoming connection except those required for basic services such as DHCP and Bonjour.
    * **Automatically allow built-in software to receive incoming connections** and **Automatically allow downloaded signed software to receive incoming connections** control the default for apps that have no rule of their own.
    * The application list shows each app that has been explicitly allowed or blocked.
    * **Enable stealth mode** makes the Mac ignore unsolicited probes such as ping (ICMP echo) and connection attempts to closed ports, rather than replying.

You can view the same settings from Terminal:
```sh
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
/usr/libexec/ApplicationFirewall/socketfilterfw --getblockall
/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode
/usr/libexec/ApplicationFirewall/socketfilterfw --listapps
```

### Packet Filter

PF reads its main ruleset from `/etc/pf.conf`. Take a look at it before you change anything:
```sh
cat /etc/pf.conf
sudo pfctl -s info
```
The stock file contains only Apple's anchors (`com.apple/*`) and no `block` rules, so when PF is enabled, any packet that matches no rule is **passed**. `pfctl -s info` shows whether PF is currently enabled; it is normally disabled.

For the following steps, you will configure **Packet Filter** using configuration files and the command line.

1. Create a custom anchor file named `/etc/pf.anchors/block-http`. The directory is owned by root, so use `sudo`:
```sh
sudo nano /etc/pf.anchors/block-http
```
2. In that file, add the following rule, then save and exit:
```
block return out proto tcp from any to any port 80
```
> `return` makes PF send a TCP reset, so the browser fails immediately. With a plain `block`, PF silently drops the packets and the browser waits until it times out.

3. Back up `/etc/pf.conf`, then edit it (`sudo nano /etc/pf.conf`) and add the following two lines **at the end of the file**, after the existing `com.apple` lines:
```
anchor "block-http"
load anchor "block-http" from "/etc/pf.anchors/block-http"
```
```sh
sudo cp /etc/pf.conf /etc/pf.conf.bak
```
> PF requires its rules in a fixed order, so lines added before Apple's anchors can cause a syntax error.

4. Validate your changes with the following command:
```sh
sudo pfctl -nf /etc/pf.conf
```
> The `-n` option performs a dry run, validating the configuration without loading it. No output means the file is valid. You may see a warning that `-f` could flush ALTQ rules; it is harmless.

5. Load the configuration and enable the packet filter:
```sh
sudo pfctl -f /etc/pf.conf
sudo pfctl -e
```
> `pfctl -e` reports `pf enabled`. If PF was already enabled it reports `pfctl: pf already enabled`, which is fine.

6. Verify the loaded rules. The main ruleset only shows a reference to your anchor, so you also need to list the rules *inside* the anchor:
```sh
sudo pfctl -s rules
sudo pfctl -a block-http -s rules
```
The second command should print your `block return out` rule.

7. Open your browser and attempt to browse to [http://echo.dicax.org](http://echo.dicax.org). (Be sure to specify HTTP, not HTTPS.) The request should fail.
> Safari and Chrome may silently upgrade an `http://` address to HTTPS, which makes the test appear to succeed. If that happens, test from Terminal instead, where `curl` will report that the connection was refused:
> ```sh
> curl -v http://echo.dicax.org
> ```

8. Open your browser and attempt to browse to [https://echo.dicax.org](https://echo.dicax.org) (with HTTPS). The request should succeed. (`curl -I https://echo.dicax.org` should also succeed.)
9. Disable your packet filter rule. Either of the following works:
    * Flush only the rules in your anchor:
    ```sh
    sudo pfctl -a block-http -F rules
    ```
    * Or remove (or comment out with `#`) the two lines you added to `/etc/pf.conf` and reload the configuration:
    ```sh
    sudo pfctl -f /etc/pf.conf
    ```
10. In your browser, verify that HTTP (unencrypted) access has been restored.
11. Clean up. Disable PF if it was disabled when you started, and restore the original `/etc/pf.conf` if you edited it:
```sh
sudo pfctl -d
sudo cp /etc/pf.conf.bak /etc/pf.conf
```

> Rules loaded with `pfctl` do not survive a reboot, and macOS updates can replace `/etc/pf.conf`. If you want the settings to be loaded automatically, you need a LaunchDaemon or another startup mechanism.

Proceed to the Writeup and Submission section below to complete this homework.

## Linux

If you use **Linux** for your daily driver, you should be accustomed to adapting instructions to your platform. You will need to do the same here. However, you will have an advantage on **Lab 3** which follows since that will all be on a Linux VM.

Here is some info to get you started:
* The host firewall on Linux **NetFilter** which is in the kernel and always present.
* You configure the host firewall with **UCW (Uncomplicated Firewall)** which must be installed:
    * Debian/Ubuntu: `sudo apt install ufw`
    * Arch: `sudo pacman -S ufw`
* Once installed, enable UFW with:
```sh
sudo ufw enable
```
* You can check its status with:
```sh
sudo ufw status verbose
```

Explore UFW configuration and options sufficiently to answer the associated submission questions.

Use UFW to do the following:
1. Add a rule that blocks outbound TCP traffic to port 80, the standard port for HTTP.
2. Open your browser and attempt to browse to [http://echo.dicax.org](http://echo.dicax.org) (Be sure to specify HTTP, not HTTPS.) It should fail.
3. Open your browser and attempt to browse to [https://echo.dicax.org](https://echo.dicax.org) (with HTTPS). It should succeed.
4. Disable your new rule and attempt access those same URLs.

Proceed to the Writeup and Submission section below to complete this homework.

## Writeup and Submission

To complete this homework, you will write up what you did and submit it **in PDF format** to LearningSuite.
You may use the word processing or writing software of your choice so long as it can produce a **PDF** (Markdown, Google Docs, LibreOffice, LaTeX, Microsoft Word, etc.).

Please follow this outline:
* [2 Points] Name, Date, and Homework Title
* [8 Points] What did you observe about your host firewall before you made any changes?
    * What default settings apply when no rule matches?
    * What applications (if any) were enabled or blocked?
    * What IP addresses or ports (if any) were enabled or blocked?
    * Any other observations?
* [10 Points] Blocking Port 80
    * How did you block port 80?<br/>(Include a configuration setting or a screenshot.)
    * What did your browser report when you attempted to browse to [http://echo.dicax.org](http://echo.dicax.org) with the port blocked?
* [10 Points] Unblocking port 80
    * How did you unblock port 80?<br/>(Delete rule, disable rule, other?)

Upload your **PDF** writeup to LearningSuite.

## Extra Credit

*Extra credit can be done any time before the last regular day of class. It need not be completed before the due date of this lab.*

* [8 Points] I have not validated the macOS instructions. Make improvements as follows:
    * Fork the course website repo [located here](https://github.com/BYU-CYBER-344/c344.github.io).
    * Make corrections and improvements to your fork.
    * Submit a pull request with your fixes.
* [8 Points] Add details to the Linux instructions equivalent to those given for Windows.
    * Fork the course website repo [located here](https://github.com/BYU-CYBER-344/c344.github.io).
    * Make corrections and improvements to your fork.
    * Submit a pull request with your fixes.
* [10 Points] Block one or more websites from reporting to Google Analytics
    * Research how Google Analytics functions.
    * Create one or more host firewalls rules to block that reporting.
