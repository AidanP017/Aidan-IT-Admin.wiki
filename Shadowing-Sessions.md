# Purpose
While interning at the Leahy Center, I completed shadowing sessions with members of the Security Engineer, Security Analyst, and IT Analyst teams.
***
# Security Engineer: Eamon Stackpole
During my shift on November 17th, I met with Eamon Stackpole for shadowing the Security Engineer role. This session was mainly focused on reviewing the daily responsibilities and roles of this position. The Security Engineer primarily manages the backend of the security framework using Elastic, Fleet, Kibana, Zabbix, and other relevant management tools.

First, Elastic represents the database of the framework where logs are managed based on rules. If any malicious behavior is detected, they need to be logged and sent to a security engineer. Depending on the timeframe, these logs will be categorized into hot, cold, and master nodes. Hot nodes are recent logs that are the easiest to pull, while cold nodes are older logs that assume this categorization after about a month and are removed after a year of creation. Meanwhile, master nodes perform load balancing activities and essentially direct traffic like a router.

Second, Fleet represents a monitoring application used to maintain devices and address unhealthy devices. Ultimately, Fleet manages digital infrastructure and protects it from threats.

Third, Kibana represents the user interface that security analysts mostly interact with, but there can be overlap. Kibana makes logs readable and can sort them in a multitude of ways. There are three instances of Kibana that exist in the framework. Each instance performs load balancing and manages proxies, which direct traffic to all boxes. Overall, compared to Elastic, this is the interface that users are able to interact with.

Fourth, Zabbix represents another monitoring application used to monitor devices, their specs, and issues that arise. Although the specs are numerous, CPU usage and storage capacity are two of the most important specs tracked. In the event that storage exceeds its capacity, hot and cold permissions have to be changed.

Finally, in terms of other relevant management tools, security engineers also use Gitt, a local GitHub, to upload their scripts and programs. They also work with development tools to accomplish similar tasks.

In summation, the daily responsibilities of the Security Engineer are to make sure that everything is working properly, resolve issues, stay updated on Elastic documentation, and operate on the maintenance side of the framework.
***
