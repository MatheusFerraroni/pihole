# Pi-hole list snapshots

These files collect third-party domain and hosts lists. The headers in each file identify its source and often describe the original filtering criteria. Update schedules in those headers belong to the source projects. This repository contains static copies.

| Source or grouping | Files |
|---|---|
| Firebog mirrors | [AdGuard DNS](AdguardDNS.txt), [EasyPrivacy](Easyprivacy.txt), [Prigent Ads](Prigent-Ads.txt) |
| Combined hosts and tracking lists | [Extended ads and tracking](ads-and-tracking-extended.txt), [ad servers](adservers.txt), [StevenBlack hosts](default_hosts.txt), [NoTrack](notrack-blocklist.txt) |
| Disconnect | [Advertising](simple_ad.txt), [Tracking](simple_tracking.txt) |

Inspect the format and source terms before importing a file. Start with one list and check the Pi-hole query log if a service stops working. Lists overlap, and a domain used for tracking can also serve application content.
