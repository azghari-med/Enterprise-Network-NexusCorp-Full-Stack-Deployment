# Troubleshooting Checklist — NexusCorp Enterprise Capstone

## ⚡ Diagnostic Order (Build in Phases)

```
Phase 1: Transit switch + Core HSRP (the critical part)
Phase 2: Inter-core link + EtherChannel to distribution
Phase 3: Distribution to access
Phase 4: ASA edge (5 interfaces)
Phase 5: Kali RADIUS server
Phase 6: AnyConnect with RADIUS
```

> Verify each phase before moving on!

\---

## Phase 1 — Transit Switch + Core HSRP

```
! Transit reachability
CORE1# ping 192.168.100.1     ← ASA via transit ✅
CORE2# ping 192.168.100.1     ← ASA via transit ✅

! HSRP status
CORE1# show standby brief     ← all VLANs Active ✅
CORE2# show standby brief     ← all VLANs Standby ✅
```

If a core cannot reach ASA:
\[ ] TRANSIT-SW carries VLAN 100 on all 3 ports
\[ ] Both cores have interface vlan 100 up
\[ ] HSRP VIP 192.168.100.254 on both cores
\[ ] ASA inside 192.168.100.1 up

If HSRP split brain (both active):
\[ ] Inter-core trunk carries VLAN 100
\[ ] Same HSRP group number both cores
\[ ] ip routing on both cores

\---

## Phase 2 — Inter-Core + EtherChannel

```
show etherchannel summary
→ Po10 (inter-core) SU bundled ✅
→ Po1-4 (to distribution) SU bundled ✅
```

If not bundling:
\[ ] Both sides mode active
\[ ] Config on Port-channel not members
\[ ] Same allowed VLANs both ends

\---

## Phase 3 — Distribution to Access

```
show interfaces trunk → VLANs forwarding ✅
show vlan brief → all VLANs active ✅
```

\---

## Phase 4 — ASA Edge

```
show interface ip brief
→ outside, inside, dmz, radius, mgmt all up ✅

show route
→ routes to internal VLANs via 192.168.100.254 ✅
```

If internal unreachable:
\[ ] route inside to each VLAN via 192.168.100.254
\[ ] cores have default route to ASA (192.168.100.1)

\---

## Phase 5 — Kali RADIUS

```
ASA# test aaa-server authentication RADIUS-KALI
  host 192.168.71.128 username employee1 password Emp@2024
→ Authentication Successful ✅

Kali: sudo freeradius -X → watch live requests
```

If RADIUS fails:
\[ ] ASA in clients.conf (ipaddr 192.168.71.12)
\[ ] Shared secret matches both sides
\[ ] User exists in users file
\[ ] freeradius running
\[ ] ASA can ping Kali 192.168.71.128
\[ ] aaa-server uses (radius) interface

\---

## Phase 6 — AnyConnect RADIUS Auth

```
Connect from VMnet2 (192.168.91.204):
  https://192.168.91.12
  employee1 / Emp@2024
→ RADIUS auth ✅ → VPN IP 192.168.60.x ✅
```

If auth fails:
\[ ] tunnel-group authentication-server-group RADIUS-KALI
\[ ] RADIUS reachable from ASA
\[ ] freeradius -X shows request arriving

If connected but no internal access:
\[ ] NAT exemption VPN pool to internal
\[ ] ASA routes to 192.168.100.254
\[ ] Split tunnel ACL correct

\---

## 🔬 THE FAILOVER TEST (Core Resilience)

```
Step 1 — CORE1 active on VLAN 100
  CORE1# show standby brief → Active ✅

Step 2 — Continuous ping internal PC → ASA
  ping 192.168.100.1 -t

Step 3 — Kill CORE1
  CORE1(config)# interface vlan 100
  CORE1(config-if)# shutdown

Step 4 — CORE2 takes over
  CORE2# show standby brief → now Active ✅

Step 5 — Ping continues via TRANSIT-SW → CORE2 → ASA ✅

Step 6 — Restore CORE1
  no shutdown → preempts back ✅
```

This proves: CORE1 failure does NOT isolate the edge.
CORE2 reaches the firewall through the transit switch ✅

\---

## 🔬 REAL BUG SOLVED — VPN Client Can Reach DMZ but NOT Internal VLANs

This one is subtle and worth understanding deeply.

### Symptom

```
AnyConnect client connects ✅
Client can ping DMZ (192.168.80.x) ✅
Client CANNOT ping VLAN 10 (192.168.10.x) ❌
ASA itself CAN ping VLAN 10 ✅
Split-tunnel ACL is correct (VLAN 10 listed) ✅
Client route table HAS 192.168.10.0 via VPN ✅
```

### Diagnosis Path

```
1 → ASA reaches VLAN 10        → routing/NAT fine ✅
2 → Client has the route       → split tunnel fine ✅
3 → So the FORWARD path works  → problem is the RETURN path

4 → Check core route to VPN pool:
    CORE1# show ip route 192.168.60.0

    BAD OUTPUT:
      C  192.168.60.0/24 is directly connected, Vlan60
      L  192.168.60.2/32 is directly connected, Vlan60
```

### Root Cause

```
The core had an SVI for VLAN 60 (interface vlan 60).
VLAN 60 is the VPN-CLIENTS pool — but those clients
live on the ASA, NOT on the core.

The core thought 192.168.60.0/24 was DIRECTLY CONNECTED.
So when the VLAN 10 host replied to the VPN client (60.10),
the core looked for 60.10 on its own Vlan60 interface,
never found it, and dropped the reply.

Forward worked (ASA → core → VLAN 10).
Return broke (VLAN 10 → core → "60.x is mine" → lost).
```

### The Fix

```
! Remove the VLAN 60 SVI from BOTH cores
CORE1(config)# no interface vlan 60
CORE2(config)# no interface vlan 60

! Now the core no longer claims 60.x as local.
! It uses the default route to send 60.x to the ASA:
!   ip route 0.0.0.0 0.0.0.0 192.168.100.1
! ASA delivers it back through the tunnel ✅
```

### Verify

```
CORE1# show ip route 192.168.60.0
→ should NOT say "directly connected" anymore
→ resolves via default route to ASA ✅

From AnyConnect client:
  ping 192.168.10.10 ✅ WORKS
```

### The Lesson

```
The VPN pool subnet must NOT exist as an SVI
on any internal Layer 3 device.

VPN clients live on the ASA. Only the ASA owns
that pool. If a core has an SVI in the same
subnet, it "steals" the return traffic.

Two valid designs:
  A → No VLAN 60 SVI on cores (pool only on ASA) ✅ (used here)
  B → Use a VPN pool subnet that no VLAN uses at all
      (e.g. 192.168.200.0/24) so no conflict is possible
```

\---

## 🔑 Most Common Mistakes

|Mistake|Symptom|Fix|
|-|-|-|
|VPN pool subnet has an SVI on core|DMZ works, internal VLANs don't|`no interface vlan 60` on cores|
|Transit VLAN not on all SW ports|Core can't reach ASA|VLAN 100 on all 3 SW ports|
|HSRP group mismatch|Both cores active|Same group # per VLAN|
|Inter-core missing VLAN 100|Split brain on failover|Allow VLAN 100 on inter-core trunk|
|Wrong RADIUS secret|Auth fails silently|Match key both sides|
|ASA route to core IP not VIP|Failover breaks|route to 192.168.100.254|
|EtherChannel on members|Po flapping|Config on Port-channel|
|Split-tunnel changed, client old routes|New network unreachable|Disconnect/reconnect AnyConnect|

\---

## ⚡ Key Commands

```
! HSRP and transit
show standby brief
show standby vlan 100
ping 192.168.100.254

! EtherChannel
show etherchannel summary

! VLANs and trunks
show vlan brief
show interfaces trunk

! ASA
show interface ip brief
show route
show aaa-server RADIUS-KALI
show vpn-sessiondb anyconnect

! RADIUS (Kali)
sudo freeradius -X
test aaa-server authentication RADIUS-KALI host 192.168.71.128 username employee1 password Emp@2024
```

