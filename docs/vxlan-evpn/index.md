<div class="hero hero--section" markdown="1">

<div class="hero__text" markdown="1">

<p class="hero__eyebrow">Technology domain</p>

# VXLAN EVPN

Build VXLAN BGP EVPN fabrics from the underlay through the overlay, then verify how endpoints, routes, and packets behave, whether you configure from the CLI or with Nexus Dashboard Fabric Controller.

[Browse the Labs](#cli-driven-fabrics){ .md-button .md-button--primary }

</div>

<div class="hero__art" aria-hidden="true">
<svg viewBox="0 0 420 300" xmlns="http://www.w3.org/2000/svg" role="img">
  <g stroke="currentColor" stroke-width="1.5" fill="none" opacity=".45">
    <line x1="120" y1="70" x2="60" y2="190"/><line x1="120" y1="70" x2="160" y2="190"/>
    <line x1="120" y1="70" x2="260" y2="190"/><line x1="120" y1="70" x2="360" y2="190"/>
    <line x1="300" y1="70" x2="60" y2="190"/><line x1="300" y1="70" x2="160" y2="190"/>
    <line x1="300" y1="70" x2="260" y2="190"/><line x1="300" y1="70" x2="360" y2="190"/>
  </g>
  <path d="M60 190 C 60 120, 360 120, 360 190" stroke="#4dd0e1" stroke-width="2" stroke-dasharray="6 5" fill="none"/>
  <text x="210" y="128" text-anchor="middle" fill="#4dd0e1" font-size="11" font-weight="700">VXLAN EVPN overlay</text>
  <g font-size="11" font-weight="700" text-anchor="middle">
    <g><rect x="80" y="48" width="80" height="44" rx="8" fill="#0b2a4a" stroke="#4dd0e1" stroke-width="2"/><text x="120" y="75" fill="#fff">SPINE</text></g>
    <g><rect x="260" y="48" width="80" height="44" rx="8" fill="#0b2a4a" stroke="#4dd0e1" stroke-width="2"/><text x="300" y="75" fill="#fff">SPINE</text></g>
    <g><rect x="25" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="60" y="215" fill="#fff">LEAF</text></g>
    <g><rect x="125" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="160" y="215" fill="#fff">LEAF</text></g>
    <g><rect x="225" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="260" y="215" fill="#fff">LEAF</text></g>
    <g><rect x="325" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="360" y="215" fill="#fff">LEAF</text></g>
  </g>
  <g font-size="10" fill="currentColor" text-anchor="middle" opacity=".8">
    <text x="60" y="262">L2 VNI</text><text x="160" y="262">L2 VNI</text><text x="260" y="262">L3 VNI / VRF</text><text x="360" y="262">Hosts</text>
  </g>
  <g stroke="currentColor" stroke-width="1.5" opacity=".45">
    <line x1="60" y1="230" x2="60" y2="248"/><line x1="160" y1="230" x2="160" y2="248"/>
    <line x1="260" y1="230" x2="260" y2="248"/><line x1="360" y1="230" x2="360" y2="248"/>
  </g>
</svg>
</div>

</div>

## The Learning Path

<div class="flow" markdown="1">

<div class="flow__step" markdown="1">
<span class="flow__num">1</span>
**Underlay**
Reachability and multicast between VTEPs
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">2</span>
**Overlay**
MP-BGP EVPN control plane
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">3</span>
**Services**
VNIs, VRFs, and networks for endpoints
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">4</span>
**Verify**
Routes, endpoints, and packet flow
</div>

</div>

## CLI-Driven Fabrics

Configure every layer by hand to understand exactly what the controller automates.

<div class="grid cards" markdown>

-   :material-console: **[VXLAN BGP EVPN (CLI) – Single Site](single-site-cli.md)**

    ---

    Underlay OSPF unicast routing, PIM ASM multicast underlay, MP-BGP EVPN overlay peering, and intra-VNI (Layer 2) and inter-VNI (Layer 3) configuration and verification, with a Wireshark capture of the VXLAN-encapsulated packet flow.

    <span class="chip">OSPF underlay</span> <span class="chip">PIM ASM</span> <span class="chip">MP-BGP EVPN</span> <span class="chip">L2 / L3 VNI</span> <span class="chip">Wireshark</span>

-   :material-lan-connect: **[VXLAN BGP EVPN Multi-Site (CLI) Configuration and Verification](multi-site-cli.md)**

    ---

    Interconnect multiple VXLAN BGP EVPN fabrics to extend Layer 2 and Layer 3 domains across sites.

    <span class="chip">Multi-Site</span> <span class="chip">Layer 2 extension</span> <span class="chip">Layer 3 extension</span>

</div>

## Controller-Driven Fabrics

Build and operate the same fabrics with Cisco Nexus Dashboard Fabric Controller (NDFC).

<div class="grid cards" markdown>

-   :material-view-dashboard-outline: **[Building a VXLAN EVPN Fabric with Cisco NDFC](fabric-fundamentals.md)**

    ---

    Fabric creation, switch onboarding and role assignment, VRF and network creation, endpoint attachment, and EVPN route verification.

    <span class="chip">NDFC</span> <span class="chip">VRFs & networks</span> <span class="chip">Endpoints</span> <span class="chip">EVPN routes</span>

-   :material-rocket-launch-outline: **[VXLAN BGP EVPN Fabric Bring Up Using NDFC – Single Site](single-site-ndfc.md)**

    ---

    Deploy a VXLAN BGP EVPN fabric from scratch using Nexus Dashboard Fabric Controller.

    <span class="chip">NDFC</span> <span class="chip">Bring-up</span> <span class="chip">Single Site</span>

</div>
