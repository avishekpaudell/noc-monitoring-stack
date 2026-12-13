# NOC Monitoring Stack: Zabbix Home Lab

A small Network Operations Center (NOC) lab that monitors virtual and physical devices with Zabbix 7.0, and sends alerts to Bale Messenger.

## Architecture

```mermaid
graph LR
  Z[Zabbix 7.0 Server<br/>Ubuntu on VMware] --- V((VMware NAT))
  D[Zabbix Database] --- V
  C[Cisco CSR1000v] --- V
  W[Windows 11 Client] --- V
  W --- T[TP-Link TD-W8961N]
  T --- I((Internet))
  Z -. Webhook .-> B[Bale Messenger]
```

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

## Screenshots

### Network topology
![Network topology map](dashboards/network-topology-map.png)

### Cisco CSR1000v
![Cisco CSR1000v dashboard](dashboards/cisco-csr1000v-dashboard.png)

### Web scenario performance
This capture shows HTTP 301, taken before the scenario was set to follow redirects.

![Web scenario performance](dashboards/web-scenario-performance.png)

### Zabbix server
![Zabbix server dashboard](dashboards/zabbix-server-dashboard.png)

### Windows client
![Windows client dashboard](dashboards/windows-client-dashboard.png)

## Repository structure

```
├── configs/       Cisco CLI commands and modem SNMP steps
├── dashboards/    Screenshots
├── templates/     Zabbix 7.0 host exports
└── README.md
```

## Getting started

1. Apply the settings in `configs/`, replacing `<SNMP_COMMUNITY>` with your own string.
2. In Zabbix, go to **Data collection > Hosts > Import** and import the YAML files from `templates/`.
3. Set the `{$SNMP_COMMUNITY}` macro and update the IP addresses to match your network.
4. Check **Monitoring > Latest data** to confirm values are arriving.

The Windows client export, network map and Bale webhook are not included in this repository.

## Security

Community strings are shown as placeholders. SNMPv2c sends data unencrypted, so use it only on a trusted network.

## Future improvements

- Move to SNMPv3 where devices support it
- Add the Bale webhook export with secrets removed
- Add interface traffic graphs (bits received and sent)
