# Windows Server RDS Learning Path 04 — Configure DC01 Static IP and DNS

**Level:** Beginner · **Module:** 4/70

## Goal
Configure `DC01` with static address `10.30.30.10/24`, gateway `10.30.30.1`, and the correct DNS transition before and after AD DS promotion.

## Prerequisites
- DC01 installed and patched
- Lab address plan
- Elevated PowerShell

## Setup
1. Identify the connected adapter and rename it `LAN`.
2. Disable DHCP and assign the static address and gateway.
3. Before promotion, use an approved temporary resolver only if Internet updates require it.
4. After forest creation, point DC01 to `10.30.30.10` for DNS.
5. Validate gateway, routes and name resolution.

```powershell
$Nic=Get-NetAdapter | Where-Object Status -eq Up | Select-Object -First 1
Rename-NetAdapter -Name $Nic.Name -NewName LAN
New-NetIPAddress -InterfaceAlias LAN -IPAddress 10.30.30.10 -PrefixLength 24 -DefaultGateway 10.30.30.1
Set-DnsClientServerAddress -InterfaceAlias LAN -ServerAddresses 1.1.1.1

Get-NetIPConfiguration -InterfaceAlias LAN
Test-NetConnection 10.30.30.1
Get-DnsClientServerAddress -InterfaceAlias LAN
```

## Evidence
Capture IP configuration, routes, gateway test and DNS settings before and after promotion under `evidence/`. Document any duplicate-address or resolution failure and its correction.

## Troubleshooting
A duplicate-IP warning must be resolved, not ignored. If the gateway works but names fail, test the configured resolver. After promotion, public DNS must be removed from the NIC.

## Security
Domain members must use internal AD DNS. Keep Windows Firewall enabled.

## Rollback
Restore the recorded address configuration only if rebuilding the lab.

## Next
`Windows-Server-RDS-Learning-Path-05-Install-Active-Directory-Domain-Services`
