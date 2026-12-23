# Enterprise-LDAPS-Secure-Implementation
Implementation and validation of LDAPS in Windows Server 2019 AD DS to secure directory communications through SSL/TLS encryption, protect authentication credentials and ensure encrypted access to Active Directory services.


# Security Objective:
Secure Active Directory communications using LDAPS with SSL/TLS encryption to protect authentication credentials and directory data during transmission.

# Business Impact: 
Strengthens identity security, protects sensitive organisational information, ensures secure directory access and supports enterprise security compliance.

# Security Risks Addressed:
Mitigates credential interception, eavesdropping, man-in-the-middle attacks, and exposure of sensitive directory information.


# Program Walk-Through:

<p align="center">
Installing Active Directory Certificate Services (AD CS): <br/>

 <br />
<br />

Installation of AD DC. 

<img src="https://i.imgur.com/DTc0TQU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
DNS Kerberos SRV records
<br />
<br />
Security objective: Demonstrates that domain clients can discover Kerberos services through DNS.
<img src="https://i.imgur.com/6OyixJL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos Group Policy
<br />
<br />
Security objective: Demonstrates centralized authentication policy management.
<img src="https://i.imgur.com/N2y6i84.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos encryption configuration
<br />
<br />
Security objective: Demonstrates awareness of cryptographic protection for Kerberos tickets.
<img src="https://i.imgur.com/YiOfVTD.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Service Principal Names (SPNs)
<br />
<br />
Security objective: Demonstrates service identity registration for Kerberos authentication.
<img src="https://i.imgur.com/P0L9TPl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos Ticket Granting Ticket (TGT)
<br />
<br />
Security objective: Demonstrates service-level Kerberos authentication
<img src="https://i.imgur.com/Bq8eAQO.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />

Kerberos authentication events
<br />
<br />
Security objective: Demonstrates authentication monitoring and auditing.
<img src="https://i.imgur.com/BKsOVMP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />


