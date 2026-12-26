# SmartCampus Network Operations Dashboard

Responsive HTML/CSS/JavaScript prototype for **The Development of a Real-Time Network Communication and Resource Allocation System for Smart Campus Applications**.

## Run
Extract the ZIP and open `index.html` in a modern browser. No build step or package installation is required.

## Modules included
1. Network architecture and campus network design
2. Socket-based client/server communication simulator
3. Routing, switching and packet forwarding
4. Bandwidth and resource allocation controls
5. QoS, DiffServ classes and queue scheduling
6. Traffic shaping, policing and congestion simulation
7. ACL, firewall policy and reliability overview
8. Performance analytics and CSV report export

## Important note
This is a front-end demonstration. Metrics, topology, routing entries, security rules and uptime are illustrative sample data. The socket console simulates connection and framed-message behavior in the browser; it does not create real TCP/UDP connections or start a C server. For a live implementation, connect the interface to a C socket server/API or WebSocket service and feed it measured values from tools such as iPerf3, Wireshark, Linux `tc` and Mininet.

## Files
- `index.html` — all module screens
- `style.css` — responsive dashboard design
- `script.js` — navigation, chart, simulators, allocation and report export
