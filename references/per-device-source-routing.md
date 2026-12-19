# Per-device source-IP routing for Android emulators

This guide routes each emulator instance through its own OpenClash/Mihomo policy by matching the stable LAN source address seen by the router. It contains no router credentials, subscription data, provider identifiers, device MACs, or real egress addresses.

## Topology and prerequisites

    Emulator A -> unique stable LAN IPv4 -> source rule A -> target A
    Emulator B -> unique stable LAN IPv4 -> source rule B -> target B

Run both instances and confirm the router sees them as distinct clients. If they share one host address because of emulator NAT, a router source-IP rule cannot distinguish them. Stop and resolve that network-mode constraint separately.

Keep a private record of each instance-to-address mapping. Do not publish MAC addresses or live router configurations. Confirm the core uses rule mode. If IPv6 is active, create and validate corresponding IPv6 source rules or disable IPv6 through the separately authorized network procedure.

## Rule template

Replace every placeholder before applying. Each target must exactly match a proxy-group name or proxy name in the configuration that the core actually loads.

    rules:
      - 'IP-CIDR,<LAN_CIDR>,DIRECT,no-resolve'
      - 'SRC-IP-CIDR,<EMU_A_IP>/32,<TARGET_A>'
      - 'SRC-IP-CIDR,<EMU_B_IP>/32,<TARGET_B>'
      - ...existing rules...

Keep local-network exceptions before the per-device source rules when needed. Put source rules before destination rules that could change the same clients' egress and before MATCH. Match the indentation used by sibling rules in the selected YAML; generated configs may use different indentation.

SRC-IP-CIDR applies to the matching client's IPv4 connections regardless of app or destination. DNS handled locally by the router and IPv6 traffic may follow different paths. Verify them separately.

## Safe candidate workflow

1. Identify the selected source YAML, generated runtime YAML, and the file currently loaded by the core. Do not assume they are the same file.
2. Back up the selected config and custom-rule inputs before editing.
3. Confirm every target exists in the generated YAML. A rule that references a missing group may be rejected or skipped during OpenClash processing.
4. Put the rules in a custom YAML mapping and generate a review candidate with the existing helper:

    python scripts/make_openclash_candidate.py active.yaml custom-rules.yaml candidate.yaml

5. Review the diff, rule order, target names, final MATCH rule, and unrelated settings. This helper reserializes YAML, so comments and formatting can change.
6. Validate the candidate with the installed Mihomo/OpenClash core before applying it. A typical router-side command is:

    /etc/openclash/clash -t -d /etc/openclash -f /tmp/candidate.yaml

7. Apply through the router's supported configuration workflow. After restart, inspect the core's actual loaded config and startup log. A custom-rule file existing on disk is not proof that its rules reached the running config.

The repository's [change runbook](runbook.md) describes backups, candidate review, core validation, application, and rollback.

## Verify each emulator

For every instance, check all of the following:

- The current router lease maps it to the expected stable source address.
- The active core config contains its source rule near the top and the target still exists.
- The connection view shows the expected source client and proxy target.
- Open https://chatgpt.com/cdn-cgi/trace inside that emulator and compare loc with the requested country. colo identifies a Cloudflare edge location; it is not the egress-country field.
- Check normal HTTPS, representative UDP traffic, local-network access, and DNS behavior. One successful web request verifies only that request path.
- Repeat the checks after subscription updates or profile regeneration.

To roll back, restore the backed-up configuration, validate it, and restart only OpenClash. Do not change router network, DHCP, firewall, Wi-Fi, or interface settings as part of this routing workflow.
