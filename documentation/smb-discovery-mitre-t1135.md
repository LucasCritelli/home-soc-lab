# SMB Share Discovery Attempt — MITRE ATT&CK T1135

## Objective
Attempt to discover SMB shares on a Windows 10 endpoint.

```
nmap -p 445 --script smb-enum-shares 192.168.100.30
```

## Detection & Analysis

The SMB enumeration attempt was blocked because TCP/445 was filtered by the Windows Firewall. No share enumeration was completed, and the `smb-enum-shares` script had no open port to run its checks against.

## Evidence

Nmap SMB scan output showing TCP/445 filtered (`microsoft-ds`), with no shares returned.

![Nmap SMB scan showing TCP/445 filtered](screenshots/documentationprints/nmap-smb-445-filtered.png)

## Conclusion

The firewall prevented SMB share discovery. The attempt was unsuccessful, and T1135 activity was not confirmed — the endpoint's default-deny firewall posture is effective against this specific technique.

## Recommendations / Mitigations

- Keep TCP/445 blocked from untrusted network segments; only allow it where SMB file sharing is explicitly required.
- Disable the SMB server service entirely on endpoints that do not need to share files.
- Monitor for SMB enumeration attempts (repeated connections to TCP/445 from unexpected sources) even when the port is filtered, since it signals reconnaissance activity worth investigating.
