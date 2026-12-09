# Lan-SuH
- Title: 		Readme
- Payload::		Lan-SuH
- Description: 	Retrieving the networkdata of the Lan summary of hosts
- Author: 		974sei
- Version: 		v1.0.0
- Category: 	recon

---

## Description
*Lan-SuH is an interactive network reconnaissance payload for the Shark Display, designed to retrieve and display essential network and host information from the Shark, a device as client or server.*

---

## Features
- IP address identification
- MAC address identification
- Hostname resolution
- Open Ports information
- Operating system information
- DHCP conflict warning

---

## Usage
- Launch Lan-Suh
- Configure the IP parameters for a device scan as a DHCP-Client
- Select the scan-typ (Shark,Station,Client)
- Shark -> Get the ip, mac, hostename from the shark in this session
- Station -> Scan a Station or AP as a DHCP-Client
- Client -> Scan a Station or AP as a DHCP-Server
- Start the scan

---

## Testing
- Verification of Shark Jack visibility within the network.
- Rapid assessment of network devices for potential security weaknesses.
- Identification of exposed ports and network services. 

---

## Loot
- The loot save the ip addresses, mac addresses, hostname, operating system information and open ports.

---

## Notes
*A failed scan resultionn  can may indicate the use of anonymization  tools, traffic filteringg mechanisms or firewall configurations*
---

## Changelog
### v1.0.0
- Initial release.



