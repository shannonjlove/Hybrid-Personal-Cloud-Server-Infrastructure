# File Routing

Automated file routing based on PARA categories, naming conventions, and metadata.

## Role

- Ingest pipeline: new files routed to correct PARA category
- Naming convention enforcement: [PARA]_[YYYY-MM-DD]__[DOCID]__[TITLE]__[vMAJOR-MINOR]__[SHA8].[ext]
- 8 shell scripts for routing logic
- LaunchAgents for scheduled execution

## 4-Week Deployment Plan

Complete automation system ready for phased deployment:
1. Week 1  Hazel rules activation
2. Week 2  Shell script deployment
3. Week 3  LaunchAgent scheduling
4. Week 4  Monitoring and tuning

---
*Last updated: February 2026*