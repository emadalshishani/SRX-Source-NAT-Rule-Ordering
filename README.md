# SRX Source NAT Rule Ordering

A hands-on Juniper SRX lab showing that source NAT rules are evaluated in order: a specific rule placed after a general rule is shadowed and never used until its position is changed. It also shows what happens to return traffic when a network is excluded from NAT.

## SRX Advanced NAT series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [SRX-Destination-NAT-Processing-Order](https://github.com/emadalshishani/SRX-Destination-NAT-Processing-Order) | Destination NAT is applied before policy lookup |
| 2 | **SRX-Source-NAT-Rule-Ordering** (this repository) | Source NAT rule shadowing and rule position |
| 3 | Planned | Source NAT pools |
| 4 | Planned | Static NAT and proxy ARP |

## Project objectives

- Add a specific source NAT rule for one host next to an existing general rule.
- Show that the specific rule is shadowed when it sits after the general rule.
- Move the specific rule before the general rule with `insert` and show that it is now used.
- Verify each stage with the NAT rule position, the NAT rule counters, and the translated source address in the flow session.
- Observe why traffic fails when a network is excluded from NAT but its addresses are not known to the neighbouring router, and fix it.

## Lab environment

| Component | Details |
| --- | --- |
| Firewall | HQ Juniper SRX (`HQ`) |
| Zones | `internal` -> `branch` |
| Test host | PC2, `192.168.10.3` (VLAN 10) |
| Ingress interface | `ge-0/0/0.0` (zone `internal`) |
| Egress interface | `ge-0/0/1.0`, `10.10.30.1/30` |
| Neighbouring router | R1-PE1, reached over eBGP |
| Test destination | `1.0.0.1` |

Existing source NAT configuration:

```
set security nat source rule-set hq-source-nat from zone internal
set security nat source rule-set hq-source-nat to zone branch
set security nat source rule-set hq-source-nat rule internal-pat match source-address 192.168.10.0/29
set security nat source rule-set hq-source-nat rule internal-pat match source-address 192.168.20.0/29
set security nat source rule-set hq-source-nat rule internal-pat match source-address 192.168.30.0/29
set security nat source rule-set hq-source-nat rule internal-pat match destination-address 0.0.0.0/0
set security nat source rule-set hq-source-nat rule internal-pat then source-nat interface
```

`internal-pat` is a general rule: it translates every host of VLAN 10, 20 and 30 to the address of the egress interface, `10.10.30.1`.

The egress network is a `/30`, so it has no spare address for a source NAT pool. Pools are covered in a later lab in the series; this lab uses `source-nat off` instead.

## Design

A specific rule for PC2 is added to the same rule-set. Its action is `source-nat off` (no translation), which makes the result visible in the flow session:

```
internal-pat  -> translated source = 10.10.30.1
pc2-no-nat    -> translated source = 192.168.10.3 (unchanged)
```

The test has two stages:

1. The specific rule is placed **after** the general rule. It is shadowed.
2. The specific rule is moved **before** the general rule. It is used.

### Choosing the test destination

The destination must be allowed by the security policies. Ping to `8.8.8.8` is denied by the policy `internal-branch_ubuntu-user-address_set_test_ping_Deny` (its destination is `PUBLIC-DNS-SERVERS`), and a denied packet creates no session. The hit count of that policy went from 54 to 55 while `show security flow session source-prefix 192.168.10.3` showed `Total sessions: 0`. The test therefore uses `1.0.0.1`, which is allowed.

## Experiment 1 - Specific rule after the general rule (shadowed)

### 1.1 Configuration

```
set security nat source rule-set hq-source-nat rule pc2-no-nat match source-address 192.168.10.3/32
set security nat source rule-set hq-source-nat rule pc2-no-nat match destination-address 0.0.0.0/0
set security nat source rule-set hq-source-nat rule pc2-no-nat then source-nat off
commit
```

A rule added with `set` is placed at the end of the rule-set.

```
run show security nat source rule all
```

| Rule | Position | Match | Action | Translation hits |
| --- | --- | --- | --- | --- |
| `internal-pat` | 1 | `192.168.10.0/29`, `192.168.20.0/29`, `192.168.30.0/29` -> any | interface | 7861 |
| `pc2-no-nat` | 2 | `192.168.10.3/32` -> any | off | 0 |

The hit count of `internal-pat` was 6574 at the start of the lab, before `pc2-no-nat` existed.

### 1.2 Traffic from PC2

```
PC2> ping 1.0.0.1 -t
84 bytes from 1.0.0.1 icmp_seq=1 ttl=52 time=5.422 ms
84 bytes from 1.0.0.1 icmp_seq=2 ttl=52 time=6.088 ms
...
```

While the ping is running:

```
run show security flow session source-prefix 192.168.10.3
```

```
Session ID: 20591, Policy name: internal-branch/6, Timeout: 2, Session State: Valid
  In: 192.168.10.3/31512 --> 1.0.0.1/7;icmp, ... Pkts: 1, Bytes: 84,
  Out: 1.0.0.1/7 --> 10.10.30.1/22100;icmp, ... Pkts: 1, Bytes: 84,
```

What this shows:

- The source in the `Out` direction is `10.10.30.1`: the general rule `internal-pat` translated the traffic.
- `pc2-no-nat` has zero hits: it is shadowed, although it matches PC2 more precisely.
- `Pkts: 1` in the `Out` direction means the reply came back.
- ICMP sessions are short: `Timeout` is 2 to 4 seconds, so the session command must be run while the ping is running.

Note: these sessions were captured with `pc2-no-nat` already configured at position 2. No capture was taken before the rule was added, so the "before the rule" state is represented by the hit count of `internal-pat` (6574).

## Experiment 2 - Specific rule before the general rule

### 2.1 Reorder

```
insert security nat source rule-set hq-source-nat rule pc2-no-nat before rule internal-pat
commit
```

Existing sessions keep the translation they were created with, so they are cleared to make new sessions follow the new order:

```
run clear security flow session source-prefix 192.168.10.3
```

```
run show security nat source rule all
```

| Rule | Position | Translation hits |
| --- | --- | --- |
| `pc2-no-nat` | **1** | 23 |
| `internal-pat` | **2** | 7861 (unchanged) |

### 2.2 Traffic from PC2

```
PC2> ping 1.0.0.1 -t
1.0.0.1 icmp_seq=1 timeout
1.0.0.1 icmp_seq=2 timeout
...
1.0.0.1 icmp_seq=22 timeout
```

```
run show security flow session source-prefix 192.168.10.3
```

```
Session ID: 20630, Policy name: internal-branch/6, Timeout: 36, Session State: Valid
  In: 192.168.10.3/3866 --> 1.0.0.1/1;icmp, ... Pkts: 1, Bytes: 84,
  Out: 1.0.0.1/1 --> 192.168.10.3/3866;icmp, ... Pkts: 0, Bytes: 0,
```

What this shows:

- The source in the `Out` direction is now the original `192.168.10.3`: no translation. The specific rule is used.
- The positions are swapped, and the hit count of `pc2-no-nat` went from 0 to 23 while `internal-pat` stayed at 7861. The counter increments even with the action `off`.
- `Pkts: 0` in the `Out` direction and the ping timeouts mean no reply came back.
- Sessions with no reply stay in the table much longer: `Timeout` values of 36 to 60 seconds, against 2 to 4 seconds when replies arrived. The output listed 13 sessions at once.

## Experiment 3 - Why the return traffic failed

Without source NAT, PC2 reaches the neighbouring router with its private address `192.168.10.3`. The working hypothesis was that the HQ internal networks are not advertised in eBGP, so R1-PE1 has no route back to `192.168.10.3`. The source NAT rule used to hide this: every internal host looked like `10.10.30.1`, which R1-PE1 knows.

The fix is to advertise the VLAN 10 network in eBGP with a test policy:

```
set policy-options policy-statement test-192.168.10.3 term 1 from route-filter 192.168.10.0/29 exact
set policy-options policy-statement test-192.168.10.3 term 1 then accept
set protocols bgp group eBGP export test-192.168.10.3
commit
```

Note: in the lab the route filter was written as `192.168.10.3/29 exact`, which Junos accepted. The network address form `192.168.10.0/29` shown above is the clearer way to write it.

Result:

```
PC2> ping 1.0.0.1 -t
84 bytes from 1.0.0.1 icmp_seq=1 ttl=52 time=5.068 ms
84 bytes from 1.0.0.1 icmp_seq=2 ttl=52 time=7.650 ms
...
```

```
run show security flow session source-prefix 192.168.10.3
```

```
Session ID: 20715, Policy name: internal-branch/6, Timeout: 2, Session State: Valid
  In: 192.168.10.3/4636 --> 1.0.0.1/3;icmp, ... Pkts: 1, Bytes: 84,
  Out: 1.0.0.1/3 --> 192.168.10.3/4636;icmp, ... Pkts: 1, Bytes: 84,
```

The source in the `Out` direction is still `192.168.10.3` (no translation, `pc2-no-nat` in use), and now `Pkts: 1` shows the reply returned. The only change between the failing and the working test was the eBGP advertisement, which confirms that the failure was caused by the return path and not by the NAT rule.

This route advertisement is for the lab only. Advertising internal networks to the neighbour defeats the purpose of hiding them with NAT, so it is removed at the end.

## Evidence summary

| Stage | Rule order | `pc2-no-nat` hits | Source in `Out` | Replies |
| --- | --- | --- | --- | --- |
| Shadowed | `internal-pat` (1), `pc2-no-nat` (2) | 0 | `10.10.30.1` | yes |
| After `insert` | `pc2-no-nat` (1), `internal-pat` (2) | 0 -> 23 | `192.168.10.3` | no |
| Route advertised in eBGP | `pc2-no-nat` (1), `internal-pat` (2) | increasing | `192.168.10.3` | yes |

## Key takeaways

- Source NAT rules in a rule-set are evaluated in order, by position. A specific rule after a general rule is never used.
- New rules are added at the end of the rule-set; `insert ... before rule ...` changes the position.
- The same principle applies to security policies and to NAT rules: order decides, not how specific the match is.
- Existing sessions keep their old translation; clear them after changing the order.
- `show security nat source rule all` shows the position and the translation hits of each rule, which makes shadowing visible.
- Traffic that is excluded from NAT keeps its original address, so the other side must have a route back to it. Without it the service fails silently: sessions are created, requests go out, no reply returns.
- A denied packet creates no session, so a test destination must be allowed by policy.

## Verification commands

```
run show security nat source rule all
run show security flow session source-prefix 192.168.10.3
run clear security flow session source-prefix 192.168.10.3
run show security policies hit-count from-zone internal to-zone branch
```

## Cleanup

```
delete security nat source rule-set hq-source-nat rule pc2-no-nat
delete protocols bgp group eBGP export test-192.168.10.3
delete policy-options policy-statement test-192.168.10.3
commit
```

After the cleanup, `show security nat source rule all` lists only `internal-pat`, and PC2 reaches `1.0.0.1` again with the translated source `10.10.30.1`.

## Related labs

- [SRX-Destination-NAT-Processing-Order](https://github.com/emadalshishani/SRX-Destination-NAT-Processing-Order) - previous lab in this series: destination NAT is applied before policy lookup.
- [SRX-Address-Books-and-Policy-Ordering](https://github.com/emadalshishani/SRX-Address-Books-and-Policy-Ordering) - the same ordering principle applied to security policies.
- [SRX-Advanced-Security-Policies](https://github.com/emadalshishani/SRX-Advanced-Security-Policies) - application-based policy matching and deny logging.

## Topology

Upload the topology image to [`docs/images/`](docs/images/). Suggested filename: `SRX-Source-NAT-Rule-Ordering-Topology.svg`.

<!-- Add the topology image here after uploading it. -->
