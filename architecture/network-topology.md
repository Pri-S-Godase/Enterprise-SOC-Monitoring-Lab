# Network Topology

```text
Kali Linux
10.0.2.5
    │
    │ authorized simulations
    ▼
Windows 11
10.0.2.6
    │
    │ Winlogbeat
    ▼
Ubuntu ELK
10.0.0.4
    ├── Logstash :5044
    ├── Elasticsearch :9200
    └── Kibana :5601
```

## Network Note

The lab uses two private subnets:

- `10.0.2.0/24`
- `10.0.0.0/24`

A functioning route between the relevant hosts is required for cross-subnet log delivery and testing.
