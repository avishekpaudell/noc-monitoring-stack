# NOC Monitoring Stack: Zabbix Home Lab

A small Network Operations Center (NOC) lab that monitors virtual and physical devices with Zabbix 7.0 and sends alerts to Bale Messenger.

## Architecture

![Network topology map](Dashboards/network-topology-map.png)

```
 Zabbix Server ──┐
                 │
 Zabbix Database ┼── VMware (NAT) ── Cisco CSR1000v
                 │         │
                 └─────────┴── Windows 11 client ── TP-Link ADSL2+ modem ── Internet
```

The Zabbix server and database host run as Ubuntu virtual machines in VMware. The CSR1000v is polled over SNMPv2c, the physical TP-Link modem is polled over SNMPv2c, and the Linux and Windows hosts report through the Zabbix agent.

## Components

| Device | Role | Monitoring |
|---|---|---|
| Ubuntu Server | Zabbix server | Zabbix agent |
| Zabbix database host | Database | Zabbix agent |
| Cisco CSR1000v (IOS-XE) | Virtual core router | SNMPv2c |
| TP-Link TD-W8961N | Physical gateway | SNMPv2c |
| Windows 11 | Client | Zabbix agent |

## Features

- **Low-level discovery:** finds interfaces and other resources automatically
- **Web scenario:** tracks response time, download speed and HTTP status
- **Network map:** shows device and link status visually
- **Alerting:** sends problems to Bale Messenger through a custom webhook
- **Housekeeping:** limits raw history while keeping long-term trends
- **Maintenance windows:** suppress alerts during planned work

## Incident example: router restart

The Cisco CSR1000v was restarted during the lab, and Zabbix handled it as follows:

1. **Detection:** the trigger *"Cisco IOS: Cisco-CSR1000v has been restarted (uptime < 10m)"* fired at 09:57 PM.
2. **Investigation:** the ICMP ping and Gi1 operational status graph on the dashboard showed the router's state during the event.
3. **Recovery:** once uptime passed 10 minutes, the problem moved to RESOLVED at 10:06 PM, after 8m 33s.
4. **Verification:** the router's ICMP ping and interface status returned to normal on the dashboard.

## Screenshots

### Network topology
![Network topology map](Dashboards/network-topology-map.png)

### Router availability (Cisco CSR1000v)
ICMP ping and interface status for the CSR1000v, CPU utilization, and the resolved restart problem.

![Cisco CSR1000v dashboard](Dashboards/cisco-csr1000v-dashboard.png)

### Web scenario performance
Response time, download speed and HTTP status for the web scenario. This capture shows HTTP 301, taken before the scenario was set to follow redirects.

![Web scenario performance](Dashboards/web-scenario-performance.png)

### Zabbix server
Filesystem usage for `/`, `/boot` and `/home`, with the low-space triggers at 80% and 90%.

![Zabbix server dashboard](Dashboards/zabbix-server-dashboard.png)

### Windows client
Disk usage for C:, D: and E:. At the time of capture, C: was about 95.7% used, above the 90% critical trigger threshold.

![Windows client dashboard](Dashboards/windows-client-dashboard.png)

## Repository structure

```
├── Configs/        Cisco CLI commands and modem SNMP steps
├── Dashboards/     Screenshots
├── Templates/      Zabbix 7.0 host exports
└── README.md
```

## Getting started

1. Apply the settings in `Configs/`, replacing `<SNMP_COMMUNITY>` with your own string.
2. In Zabbix, go to **Data collection > Hosts > Import** and import the YAML files from `Templates/`.
3. Set the `{$SNMP_COMMUNITY}` macro and update the IP addresses to match your network.
4. Check **Monitoring > Latest data** to confirm values are arriving.

The Windows client export, network map and Bale webhook are not included in this repository.

## Security

Community strings are shown as placeholders. SNMPv2c sends data unencrypted, so use it only on a trusted network.

## Future improvements

- Move to SNMPv3 where devices support it
- Add the Bale webhook export with secrets removed
- Add interface traffic graphs (bits received and sent)
