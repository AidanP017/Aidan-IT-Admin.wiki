# Purpose
While interning at the Leahy Center, I completed shadowing sessions with members of the Security Engineer, Security Analyst, and IT Analyst teams.
***
# Security Engineer: Eamon Stackpole
I met with Eamon Stackpole for shadowing the Security Engineer role. This session was mainly focused on reviewing the daily responsibilities and roles of this position. The Security Engineer primarily manages the backend of the security framework using Elastic, Fleet, Kibana, Zabbix, and other relevant management tools.

First, Elastic represents the database of the framework where logs are managed based on rules. If any malicious behavior is detected, they need to be logged and sent to a security engineer. Depending on the timeframe, these logs will be categorized into hot, cold, and master nodes. Hot nodes are recent logs that are the easiest to pull, while cold nodes are older logs that assume this categorization after about a month and are removed after a year of creation. Meanwhile, master nodes perform load balancing activities and essentially direct traffic like a router.

Second, Fleet represents a monitoring application used to maintain devices and address unhealthy devices. Ultimately, Fleet manages digital infrastructure and protects it from threats.

Third, Kibana represents the user interface that security analysts mostly interact with, but there can be overlap. Kibana makes logs readable and can sort them in a multitude of ways. There are three instances of Kibana that exist in the framework. Each instance performs load balancing and manages proxies, which direct traffic to all boxes. Overall, compared to Elastic, this is the interface that users are able to interact with.

Fourth, Zabbix represents another monitoring application used to monitor devices, their specs, and issues that arise. Although the specs are numerous, CPU usage and storage capacity are two of the most important specs tracked. In the event that storage exceeds its capacity, hot and cold permissions have to be changed.

Finally, in terms of other relevant management tools, security engineers also use Gitt, a local GitHub, to upload their scripts and programs. They also work with development tools to accomplish similar tasks.

In summation, the daily responsibilities of the Security Engineer are to make sure that everything is working properly, resolve issues, stay updated on Elastic documentation, and operate on the maintenance side of the framework.
***
# Security Analyst: Eamon Stackpole
Eamon also offered to conduct a shadowing session for the Security Analyst role. Similar to the Security Engineer session, this session was also mainly focused on reviewing the daily responsibilities and roles of this position. In comparison to the Security Engineer, the Security Analyst primarily manages the frontend of the security framework by using Kibana. The Security Analyst uses Kibana to monitor alerts and observe the health of its devices.

Using Kibana’s built-in observer tools, the Security Analyst can observe various aspects about its devices such as executables, files, registries, and updaters. With these tools, the Security Analyst needs to observe what is being masked and collect the hash of a program that can be scanned to determine if it is malicious. With the assistance of bots, the Security Analyst can also make a case for an alert on a system including its associated username to determine if the alert is benign or malicious. If the alert is found to be benign, then it is reported to be appropriate for the system and can continue its course. But if the alert is found to be malicious, then it is reported as an issue that needs to be addressed by the team. Notably, some alerts can be triggered by false positives like file copying, therefore rule exceptions are often enforced to help discard false flags and alerts in abundance.

But regardless, the Security Analyst is required to produce monthly reports on the alerts that were addressed and illustrate their implications with statistical breakdowns. Ultimately, the daily responsibilities of the Security Analyst are to monitor alerts, observe the health of devices, troubleshoot observable issues, and manage monthly reports for the purposes of documentation.
***
# IT Analyst: Gavin Francisco
I met with my supervisor, Gavin Francisco, for shadowing the IT Analyst role. This session was mainly focused on reviewing the daily responsibilities and roles of this position, similar to the Security Engineer and Analyst positions. The IT Analyst primarily manages tickets and the health of devices using the NinjaOne RRM. They also utilize the Fog server to keep track of hosts and perform tasks like reimaging workstations. WhenIWork and Slack are additional tools for managing schedules and communications, but NinjaOne RRM and Fog are at the forefront.

NinjaOne RRM contains a dashboard for device management of the Leahy Center, Cyber.Local, and Forensics Lab workstations. Users can also see the health of the devices including “Healthy”, “Needs attention”, “Unhealthy”, and “Unknown”. Device health can pertain to various issues like inactive servers, failed patches, quarantined threats, and condition alerts. "Paused", "new", "open", and "waiting" tickets are also accessible in a separate tab, which can be publicly or privately addressed. For example, you can submit a private note for reimaging workstations when a certain workstation finishes reimaging.

Using Fog, tasks can be created to reimage hosts. They can be deployed and managed in a task management table that tracks its processes. The F1, F2, and F12 keys are pressed on the computers during restarts to access the BIOS menu and reimage them. It is a simple process but admittedly takes some time to perform.

Overall, the daily responsibilities of the IT Analyst are to manage tickets, validate the health of devices, and ensure everything is looking optimal.