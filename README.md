Title
Routing Protocol – Secure Network Simulator

Description
A cybersecurity puzzle game where you design network routes to deliver a data packet safely from client to server. You must avoid hacker sniffing zones, collect encryption keys, and obtain authentication tokens – all while obeying the rules of a zero‑trust network. The game simulates real‑world network security concepts in a minimalist, digi‑punk interface.

How to Play
Draw a path – Tap/click the client tile, then drag through adjacent tiles (up, down, left, right) to reach the server.

Follow the rules –

You cannot cross walls or step directly on hackers.

Hackers have a 3×3 sniff zone; entering it without a good encryption key will expose your data and fail the mission.

Collect green encryption keys (good) to protect your payload.

Red keys (bad) will encrypt your data with a honeypot key – safe‑looking but the hacker can still break it.

In later levels, you must also grab an auth token (mTLS), or the server will drop your packet.

Execute – Once the path connects client to server, hit Execute Route and watch the packet travel step‑by‑step, checking each tile.

Learn from failure – The terminal log explains exactly why a route failed, teaching you how to improve.

Gameplay Concepts
Route Planning – Build multi-step paths from client to server while avoiding blocked or unsafe areas.

Sequence Logic – Apply encryption and authentication in the correct order before entering protected zones or reaching the server.

Constraint Solving – Work around walls, hacker zones, key placement, and limited path options.

Security State Management – Track whether the packet is encrypted, authenticated, or exposed as the route progresses.

Risk Avoidance – Compare shorter routes with safer routes and choose paths that satisfy the security rules.

Cybersecurity Concepts – The game uses simplified representations of AES-256, mTLS, honeypot keys, sniffing zones, and zero-trust network behavior.

The game presents these network-security concepts as an interactive routing puzzle.
