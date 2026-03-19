# Architecture Decisions

## Why modular Terraform?
To allow the same infrastructure pattern to be reused across both primary and failover regions.

## Why separate public and private subnets?
Public subnets host internet-facing resources like ALBs and NAT gateways.
Private subnets host application servers and databases for better security.

## Why NAT Gateway?
Private subnet resources need outbound internet access for patching, package installs, and updates without exposing them publicly.