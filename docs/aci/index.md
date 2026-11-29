<div class="hero hero--section" markdown="1">

<div class="hero__text" markdown="1">

<p class="hero__eyebrow">Technology domain</p>

# ACI

Hands-on Cisco ACI labs covering fabric deployment, policy and segmentation, external routing, multi-fabric architectures, and operations. Work through individual capabilities or combine them to see how ACI behaves as a complete Data Center system.

[Start with the Progression](#suggested-progression){ .md-button .md-button--primary }

</div>

<div class="hero__art" aria-hidden="true">
<svg viewBox="0 0 420 300" xmlns="http://www.w3.org/2000/svg" role="img">
  <g stroke="#4dd0e1" stroke-width="1.5" stroke-dasharray="5 4" fill="none" opacity=".8">
    <line x1="190" y1="44" x2="120" y2="84"/><line x1="230" y1="44" x2="300" y2="84"/>
  </g>
  <g stroke="currentColor" stroke-width="1.5" fill="none" opacity=".45">
    <line x1="120" y1="124" x2="60" y2="190"/><line x1="120" y1="124" x2="160" y2="190"/>
    <line x1="120" y1="124" x2="260" y2="190"/><line x1="120" y1="124" x2="360" y2="190"/>
    <line x1="300" y1="124" x2="60" y2="190"/><line x1="300" y1="124" x2="160" y2="190"/>
    <line x1="300" y1="124" x2="260" y2="190"/><line x1="300" y1="124" x2="360" y2="190"/>
  </g>
  <g font-size="11" font-weight="700" text-anchor="middle">
    <g><rect x="140" y="8" width="140" height="36" rx="8" fill="#0b2a4a" stroke="#4dd0e1" stroke-width="2"/><text x="210" y="31" fill="#fff">APIC cluster</text></g>
    <g><rect x="80" y="84" width="80" height="40" rx="8" fill="#0b2a4a" stroke="#4dd0e1" stroke-width="2"/><text x="120" y="108" fill="#fff">SPINE</text></g>
    <g><rect x="260" y="84" width="80" height="40" rx="8" fill="#0b2a4a" stroke="#4dd0e1" stroke-width="2"/><text x="300" y="108" fill="#fff">SPINE</text></g>
    <g><rect x="25" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="60" y="215" fill="#fff">LEAF</text></g>
    <g><rect x="125" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="160" y="215" fill="#fff">LEAF</text></g>
    <g><rect x="225" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="260" y="215" fill="#fff">LEAF</text></g>
    <g><rect x="325" y="190" width="70" height="40" rx="8" fill="#12406e" stroke="#fff" stroke-opacity=".6" stroke-width="1.5"/><text x="360" y="215" fill="#fff">LEAF</text></g>
  </g>
  <text x="210" y="68" text-anchor="middle" fill="#4dd0e1" font-size="10" font-weight="700">policy</text>
  <g font-size="10" fill="currentColor" text-anchor="middle" opacity=".8">
    <text x="60" y="262">EPG</text><text x="160" y="262">vPC</text><text x="260" y="262">EPG</text><text x="360" y="262">L3Out</text>
  </g>
  <g stroke="currentColor" stroke-width="1.5" opacity=".45">
    <line x1="60" y1="230" x2="60" y2="248"/><line x1="160" y1="230" x2="160" y2="248"/>
    <line x1="260" y1="230" x2="260" y2="248"/><line x1="360" y1="230" x2="360" y2="248"/>
  </g>
</svg>
</div>

</div>

## Suggested Progression

New to the ACI labs? This is a suggestion, not a requirement. Jump straight to whichever lab you need.

<div class="flow" markdown="1">

<div class="flow__step" markdown="1">
<span class="flow__num">1</span>
[**Fabric Foundation**](#fabric-foundation)
Bring up and verify the fabric
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">2</span>
[**Policy & Segmentation**](#policy-segmentation)
Contracts, ESGs, and PBR
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">3</span>
[**External Connectivity**](#external-connectivity)
L3Outs to external networks
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">4</span>
[**Routing & Route Sharing**](#routing-route-sharing)
Transit routing and VRF leaking
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">5</span>
[**Multi-Fabric**](#multi-fabric)
Multi-Pod and Multi-Site
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">6</span>
[**Operations & Visibility**](#operations-visibility)
Inspect traffic and gather evidence
</div>

<div class="flow__step" markdown="1">
<span class="flow__num">7</span>
[**Automation**](#automation)
Network as Code
</div>

</div>

## Fabric Foundation

Build the ACI fabric foundation, onboard nodes, establish access connectivity, and verify the fabric is operational before tenant services are introduced.

<div class="grid cards" markdown>
-   :material-map-marker-path: **[Fabric Bring Up – from Scratch!](fabric-bring-up.md)**

    ---

    <span class="chip chip--solid">Guided Lab</span>

-   :material-flask-outline: **[Virtual Port-Channel (vPC)](virtual-port-channel-vpc.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[Configure NTP with Fabric-Wide Policy](ntp-fabric-wide-policy.md)**

    ---

    <span class="chip">Standalone Lab</span>
</div>

## Policy & Segmentation

Practice ACI policy, segmentation, endpoint grouping, and communication control using the application policy model.

<div class="grid cards" markdown>
-   :material-flask-outline: **[Contracts](contracts.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[Endpoint Security Groups (ESGs)](endpoint-security-groups.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[L4-L7 Policy-Based Redirect (PBR)](l4-l7-pbr.md)**

    ---

    <span class="chip">Standalone Lab</span>
</div>

## External Connectivity

Connect ACI tenants to external routed networks and validate adjacency, route exchange, endpoint reachability, and policy enforcement.

<div class="grid cards" markdown>
-   :material-flask-outline: **[L3OUT (BGP & OSPF) Configuration](l3out-bgp-ospf.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[External Layer 3 Network Connectivity (OSPF L3Out)](external-l3-connectivity.md)**

    ---

    <span class="chip">Standalone Lab</span>
</div>

## Routing & Route Sharing

Explore how ACI handles transit traffic, shared external connectivity, route leaking, and controlled routing between tenant contexts.

<div class="grid cards" markdown>
-   :material-flask-outline: **[Transit Routing Configuration](transit-routing.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[Enable Transit Routing](enable-transit-routing.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[Shared L3OUT (VRF Leaking)](shared-l3out.md)**

    ---

    <span class="chip">Standalone Lab</span>

-   :material-flask-outline: **[Inter-VRF Route-Leaking](inter-vrf-route-leaking.md)**

    ---

    <span class="chip">Standalone Lab</span>
</div>

## Multi-Fabric

Build and operate ACI across multiple pods or sites and understand the control-plane, data-plane, and orchestration dependencies involved.

<div class="grid cards" markdown>
-   :material-map-marker-path: **[Multi-Pod Fabric Bring Up – from Scratch!](multipod-fabric-bring-up.md)**

    ---

    <span class="chip chip--solid">Guided Lab</span>

-   :material-map-marker-path: **[Multi-Site Configuration](multi-site-bring-up.md)**

    ---

    <span class="chip chip--solid">Guided Lab</span>
</div>

## Operations & Visibility

Observe ACI operational state, inspect traffic, validate endpoint behavior, and gather evidence before troubleshooting.

<div class="grid cards" markdown>
-   :material-flask-outline: **[Local SPAN, Ethanalyzer & SPAN-to-CPU](local-span.md)**

    ---

    <span class="chip">Standalone Lab</span>
</div>

## Automation

Describe the fabric as declarative YAML and deploy it with Terraform, validating the intent before the change and the operational state after it.

<div class="grid cards" markdown>
-   :material-map-marker-path: **[Introduction to Network as Code (NaC)](network-as-code.md)**

    ---

    <span class="chip chip--solid">Guided Lab</span>
</div>
