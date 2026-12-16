# seabird-dashboards

Dashboards for the seabird org on [Grafana](https://grafana.elwert.cloud).

Grafana's Git Sync follows `dashboards/` on `main`. A push here shows up in
Grafana within a minute or so, and saving a dashboard in Grafana commits it
here. The connection is set up in the seabird org under Administration, and uses
a Forgejo token.

The data comes from the seabird hosts. See the Monitoring section of
[seabird-nix](https://forgejo.elwert.cloud/seabird-chat/seabird-nix).
