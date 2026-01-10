_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Observability

## Status Indicators
-   **Live Mode Pulse:** The GUI displays a pulsing indicator when it is successfully subscribed to the Redis `events/new_class` channel.
-   **Connection Health:** The system monitors connections to Redis and MySQL. If the signal is lost, it alerts the user and degrades to "Offline Mode".

## Logging
-   **Unattended Pipeline:** Logs ingress events, processing times, and classification results.
-   **Configuration Audit:** All configuration changes are logged with a "Diff" and Author in the Durable Store (MySQL/File) for forensic analysis.


