# SOS demo workflow

## Send a demo SOS

1. Sign in as an administrator or supervisor and open **Mine Map**.
2. In the **SOS Monitor** panel, choose **Open demo simulator**. The simulator
   requires a secure page (HTTPS or localhost) and the backend must be in
   `DACOS_MODE=demo`.
3. Create a pairing code, select an available worker, enter the code and pair
   the simulated device.
4. In **Send simulated readings**, press **SIMULATED SOS**. The server
   acknowledgement confirms whether the packet was accepted. The button sends
   one SOS packet; regular telemetry transmission is optional.

## Find and triage it

- The map's **SOS Monitor** turns red when an active SOS is present. Use
  **Review incident** to open the incident register.
- The incident is recorded as a critical, simulated SOS. It appears in
  **Response → Incidents** (`/operations/incidents`) and can be opened for its
  event timeline and actions.
- A responder acknowledges it, a supervisor or administrator assigns it, and
  the assignee or a supervisor can start and resolve it. A supervisor or
  administrator can close a resolved incident. Add notes through the incident
  detail page as needed.
- Resolving or closing the incident removes it from the active SOS banner.

This workflow is for demonstration and triage testing. It does not notify
responders or emergency services. Hardware SOS packets are rejected by the
current device contract; do not treat this simulator as an emergency channel.
