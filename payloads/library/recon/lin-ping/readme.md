# Lin-Ping
- Title: 		Readme
- Payload::		Lin-Ping (Linux-Ping)
- Description: 	Interactive network connectivity test
- Author: 		974sei
- Version: 		v1.0.0
- Category: 	recon

---

## Description
*Lin-Ping is an interactive ICMP ping payload for the Shark Jack Display, designed to test the network connectivity and target availability.*

---

## Features
- Target IP selection
- Configurable packet count
- Configurable timeout
- Configurable interval
- ICMP connectivity testing
- Packet loss and response time measurement
- Success or failure notification
- Loot saving

---

## Usage
- Launch Lin-Ping
- Configure the ping parameters
- Start the connectivity test
- Evaluate the results using the packet loss assessment
- <10% lost 	-> acceptable connection
- 10-25% lost 	-> poor connection
- >25% lost 	-> better as no response
- 100% lost 	-> no response

---

## Testing
- Connectivity Testing
- External Reachabbility Testing
- Target Reachability Testing
- Network Rsponse Testing
- Connection Quality Testing
- Initial Network Assessment

---

## Loot
- Ping results are saved locally for further analysis.

---

## Notes
- A failed ping does not necessariy indicate that the target is offline, as ICMP request may be blocked by a firewall.

---

## Changelog
### v1.0.0
- Initial release.
- Standardized version numbering.
- Added changelog.
