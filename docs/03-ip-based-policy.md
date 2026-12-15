# 03 — IP-Based Policy

## Goal
Demonstrate access restrictions using the `aws:SourceIp` condition key.

## Documentation-only addresses
The sample ranges `203.0.113.0/24` and `198.51.100.0/24` are reserved for documentation (TEST-NET). They are not real office or home public IP ranges.

## Lab decision
The policy was created for demonstration but deliberately not attached to the test user or role. Attaching a policy with placeholder IP ranges could block legitimate test requests.

## Before using in production
Replace placeholders with verified public egress IP ranges, consider VPN/NAT behavior, and test from an approved source network. Avoid broad allowlists.