# Worked Example: "What Is a Network?"

This example demonstrates the expected standard of thoroughness and visual
clarity for the exact style of prompt that inspired this plugin.

## Prompt
> "What is a network? Show me with a graphical UI how networks connect."

## Expected Phase 1: Deep Research (Before Drawing)
Perform multiple targeted searches against authoritative references (e.g.,
RFC/IETF, MDN, Cisco/Cloudflare Learning Center, IEEE 802.3 / 802.11):
1. Definition: two or more nodes linked by wired/wireless media sharing data
   and resources using agreed protocols.
2. Key components & layers: Endpoint/Host (`NIC`), Switch (`L2`, MAC forwarding
   within a LAN), Wireless Access Point (`Wi-Fi / IEEE 802.11`), Router (`L3`,
   IP routing between networks + often NAT/DHCP in home routers), Modem/ONT,
   ISP & Internet backbone (autonomous systems using `BGP`).
3. Network scopes & topologies: `LAN`, `MAN`, `WAN`, `Internet` (network of
   networks); star, mesh, bus, ring, hybrid.
4. Concrete flow: What happens when a laptop opens a webpage?
   - `DNS` query resolves domain -> IP (`UDP/53` or `DoH`).
   - Laptop compares target IP with subnet mask -> sends frame to default
     gateway's `MAC` (resolved via `ARP`).
   - Switch forwards Layer 2 frame to Router.
   - Router strips L2 header, looks up destination IP in routing table, applies
     `NAT` if leaving private RFC 1918 LAN, forwards via ISP across routers.
   - Server responds -> packets return, reassemble, render via `TCP`/`TLS`/`HTTP`.
5. Common misconceptions to clarify:
   - "Switch = Router" (Switch forwards within a LAN via MAC; Router connects
     *different* networks via IP).
   - "Wi-Fi = Internet" (Wi-Fi is local wireless access inside the LAN; Internet
     requires routing through an ISP).

## Expected Phase 2: Format Decision
- The user explicitly asked for a **UI** showing **how networks connect**.
- Best choice: **Interactive HTML/CSS/SVG Widget** (inline `<= 450px` if single
  focused view with 1 toggle/stepper, OR standalone `.html` artifact if adding
  tabs for `LAN/WAN/Internet`, `OSI vs TCP/IP`, and `Packet Journey`).
- Match the user's language (if replying in an RTL language, set `dir="rtl"` and
  wrap technical tokens such as `MAC`, `IP`, `LAN`, `WAN`, `DNS`, `NAT`, `BGP`,
  and `192.168.1.x` in `dir="ltr"` / `font-mono`).

## Expected Phase 3: What Makes the Visual Actually Useful
- **Topology View:** Interactive nodes (`Laptop`, `Phone`, `Switch / Wi-Fi AP`,
  `Router`, `ISP Network`, `Web Server`) connected with **labeled arrows**
  (`L2 Frame / MAC`, `L3 IP Packet`, `NAT / Fiber`, `BGP Inter-AS Routing`).
- **One Clear Interaction (inline) or Multi-Tab (standalone):**
  - Click any node -> updates explanation panel with its role, layer, address
    type (`MAC` vs. `IP`), and real-world example.
  - Step button ("Next packet hop") -> highlights hop 1 -> hop 2 -> hop 3 ->
    hop 4 showing *why* LAN traffic stays at the switch while Internet traffic
    crosses the router.
- **Chat Reply:** Brief, accurate synthesis (3-5 tight bullets + key distinction
  between LAN/WAN/Internet and Switch vs. Router) + verified sources +
  `<agent-embed>` (if inline) or artifact link (if standalone). Zero redundant
  walls of text repeating every tooltip.
