# BORIS - The intelligent monitoring tool

The BORIS Tool is a system monitoring, security and performance analysis agent developed entirely in Python. Its key features are portability, powerful configuration and ease of expansion. BORIS is a fork of Chris Miles excellent [eddie-tool] (http://eddie-tool.psychofx.com/) modified to work with Python 3.4+ and Python 2.7.

## What is it really?

The BORIS Tool is a monitoring agent. It runs standalone on a system and performs checks and other actions as defined by an extensible configuration.

## What can it do?
The BORIS Tool can perform all basic system monitoring checks, such as: filesystem; processes; system load; and network configuration. It can also perform such network monitoring tasks as: ping checks; HTTP checks; POP3 tests; SNMP queries; RADIUS authentication tests; and customized TCP port checks. Finally, a few checks lend themselves to security monitoring: watching files for changes; and scanning logfiles. 
The BORIS Tool can also send any collected statistic to RRD files to be displayed graphically by any standard RRD tool. No need to run multiple monitoring and data collection agents. 
Monitoring rules are just like Python expressions and can be as simple or as complex as needed. Advanced alert control functionality such as exponential back-off and dependencies are also standard.

## What platforms does it support?

The BORIS Tool has been designed to be as platform-independent as possible. It is written in 100% Python and will run on all platforms that Python runs on. Only a few system-dependent modules must be customized for individual platforms for system data collection.  

## Menu
[Install Help](Install-Help) - how to install Boris on various systems.

## Other Monitoring Info
[Other Monitoring Tools](Other-Monitoring-Tools) - other monitoring software.