# Security Report


## THE SECURITY WEAKNESSES FOUND 

[List from first scan]

* * Theris No Firewall Installed 
The system currently has no active firewall using ufw.
Traffic filtering is not enforced.

Without a firewall :

All services may be exposed to the network.

Attackers could detect open ports and exploit vulnerable services.

Even simple malware or botnets can target machines with no filtering.

* * Weak Password Policy
Minimum password length is only 8 characters, which is not sufficient.
No requirements for uppercase, digits, or special characters.

A weak password policy:

Allows users to set simple or predictable passwords.

Enables brute-force attacks.

Reduces the overall system hardening level.

* * SSH Root Login Hardening Not Completed 
[sudo] password for kali:
This means SSH configuration could not be analyzed yet.
Likely the script will check PermitRootLogin, but for now SSH hardening is incomplete.
If root login is allowed:

Attackers can directly target the root account.

One compromised SSH password = full system compromise.

# Risk level: Critical

## FIX RECOMMENDATIONS ACTIONS 
- Install and Enable UFW Firewall 
Install UFW, enable it, and apply secure rules. 

- Strengthen System Password Policy 
Update /etc/security/pwquality.conf to require strong passwords

- Disable Root Login Over SSH 
Ensure PermitRootLogin no is configured in /etc/ssh/sshd_config.
Restart SSH after changes. 

## RESULTS AFTER FIX
- Firewall: UFW installed, active, and correctly configured.
- Root SSH: Disabled  
- Password policy: Strong (min=12, all character types required) and enforced.
- System: updated   


## CONCLUSION 
## Conclusion
the system is now significantly more secure and aligned with best practices.     
Gap analysis successful.  