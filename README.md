## Christoph Glennon — industrial systems engineer

I build industrial systems end to end — the plant network, the data plumbing, and the software people use — and run them in production.

**Day job:** Systems Engineer at a Toyota-group Tier-1 automotive plant (80–120 production lines). Designed the plant-wide PLC-integration network (multi-VRF architecture, ~$450K edge hardware avoided, Cisco Modeling Labs–validated, parent-company approved — a dozen lines live). Built the data platform on top: Kepware · OPC Router · MSSQL · Node.js, 99%+ count accuracy. My quality pipeline has run unattended for 2+ years: ~1.45M gauge measurements a quarter, out-of-spec anomalies routed to the owning engineering team by 5:15 AM daily. Also wrote our multi-vendor VMS (ONVIF/RTSP/REST, 200+ devices) after concluding the commercial market had abandoned own-your-hardware buyers.

**The pattern:** building capacity that previously didn't exist. Five years of FDA-regulated paper records made queryable (as an intern). A 400-geometry CAD template library compressed to ~25 by treating profiles as topology. A checkbox andon system replaced by real telemetry.

**Public builds here are miniatures of locked systems** — my production work is employer IP, so each repo below re-implements one of its architectural patterns in the open, on synthetic data, small enough to read in an evening.

**Stack I'll claim:** C#/.NET · Node.js · MSSQL · OPC UA / MQTT / EtherNet/IP · Kepware / Ignition · OT network design (VLAN/VRF, IPAM, IOS-XE) · Wireshark. **Working method:** AI-native on a hand-coded foundation — architecture, debugging, and delivery sequencing are the human layer.

📫 christophglennon@gmail.com
