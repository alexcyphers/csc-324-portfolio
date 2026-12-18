---
title: Security
parent: Development
nav_order: 4
permalink: /development/security/
---

# Security
{: .no_toc }

Advanced
{: .label .label-purple }

1. TOC
{:toc}

---

## Sample

```go
// forwardFilter is the forward chain's drop rules for one family:
//
//    iifname <tunnel> oifname <tunnel> drop           (unless ClientToClient)
//    iifname <tunnel> ip daddr 169.254.0.0/16 drop    (IPv4)
//    iifname <tunnel> ip6 daddr fe80::/10 drop        (IPv6)
//    iifname <tunnel> ip6 daddr fd00:ec2::254 drop    (IPv6: AWS's metadata service)
//
// Link-local addresses include cloud metadata services, which hand out the
// machine's credentials to anyone who can reach them.
func forwardFilter(fam nftables.TableFamily, r NATRules) [][]expr.Any {
    // ...
    blocked := []netip.Prefix{
        netip.MustParsePrefix("169.254.0.0/16"),
    }

    if fam == nftables.TableFamilyIPv6 {
        blocked = []netip.Prefix{
            netip.MustParsePrefix("fe80::/10"),
            netip.MustParsePrefix("fd00:ec2::254/128"),
        }
    }
}
```

## My contributions

I looked at how the VPN gateway uses firewall rules to protect the network and keep clients from reaching places they shouldn't. Mainly I looked at how the forwarding rules limit VPN clients from talking to each other and block them from getting to sensitive addresses.

## What is the "surface area" of your project, i.e., what are the potential points of interaction that users have with the system?

The main places users interact with the system are the desktop and Android apps, the login system, the VPN servers, and the connection between the app and the daemon. The network forwarding layer matters too, because all the traffic from VPN clients goes through it and someone could try to use it to get to other devices or internal parts of the network.

## What are the possible threats against your project? State these threats in terms of actors/actions/attacks/assets/objectives.

Someone connected to the VPN could try to reach another user's device, or get into parts of the network that should be off limits. An attacker could also try to reach the cloud metadata service through a link-local address to get the server's credentials. If any of these worked, it could put user data, our servers, and the whole VPN network at risk.

## Triage each threat, describing how you will handle the threat in your project (if any).

The project already handles some of these with the gateway's forwarding rules. For example, it stops VPN clients from talking to each other when they're not supposed to, and it blocks the sensitive IPv4 and IPv6 link-local addresses, including AWS's metadata service. To make it safer I'd go back over the firewall rules every so often and test the system against possible network attacks.

---

[← Previous: Domain-specific architecture]({{ '/development/domain-architecture/' | relative_url }}) &nbsp;·&nbsp; 4 of 18 &nbsp;·&nbsp; [Next: Testing strategies →]({{ '/verification/testing-strategies/' | relative_url }})
