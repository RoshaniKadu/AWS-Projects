**AWS Squid Proxy Server with Web Server Integration**



**Overview:**

This project demonstrates the design and implementation of a proxy-based web access architecture using Squid Proxy Server and Apache Web Server on AWS EC2.

It simulates a real-world enterprise scenario where all client web traffic is routed through a proxy server for access control, monitoring, and logging.



**Problem Statement:**

Organizations often require controlled and monitored internet access for security, compliance, and auditing purposes.

This project addresses that requirement by implementing a centralized Squid Proxy Server that handles all outbound web requests before forwarding them to the destination web server.



**Solution Architecture:**

Client Browser

→ Squid Proxy Server (EC2 – Port 3128)

→ Apache Web Server (EC2 – Port 80)

The proxy server acts as an intermediary, enforcing access policies and maintaining detailed logs of user activity.



**Technologies \& Tools:**

**Cloud Platform:** AWS EC2

**Operating System:** Amazon Linux 2

**Proxy Server:** Squid

**Web Server:** Apache (httpd)

**Networking:** Security Groups, Public \& Private IPs

**Version Control:** Git \& GitHub



**Key Features:**

Centralized proxy-based web access

Access control using Squid ACLs

Traffic logging and monitoring

Secure EC2 networking configuration

Real-world enterprise proxy simulation



**Implementation Details:**

**Web Server:**

Hosted on AWS EC2

Apache installed and configured

Website accessible on HTTP (Port 80)

**Proxy Server:**

Squid installed on separate EC2 instance

Listening on Port 3128

Configured ACLs to allow client access

Requests forwarded to the web server

Access logs enabled for monitoring



**Security Configuration:**

**Web Server:** HTTP (80), SSH (22 – restricted)

**Proxy Server:** Squid (3128), SSH (22 – restricted)

Traffic flow controlled using AWS Security Groups



**Logging \& Monitoring:**

All client requests passing through the proxy are logged:

/var/log/squid/access.log



This enables auditing, troubleshooting, and traffic analysis.



**Project Structure:**

aws-squid-proxy-project/

├── README.md

├── commands.txt

├── squid.conf

└── screenshots/



**commands.txt:** Setup commands for proxy and web server

**squid.conf:** Proxy configuration used in the project

**screenshots/:** Verification and output screenshots



**Challenges Faced \& Resolution:**

**Website inaccessible via proxy:**

Resolved by correctly configuring Squid ACL rules and allowing Port 3128 in security groups.

**Access denied errors:**

Fixed by adjusting http\_access rules and client network definitions.



**Key Learnings:**

Proxy server fundamentals and enterprise use cases

Squid configuration and ACL management

AWS EC2 networking and security best practices

Log-based traffic monitoring and debugging

End-to-end request flow analysis



**Future Enhancements:**

Integration of VPN for secure client tunneling

HTTPS inspection and SSL bumping

User authentication with Squid

Automated deployment using shell scripts or Terraform



**Conclusion:**

This project provides hands-on experience in building a secure, scalable, and monitored web access solution using cloud infrastructure.

It reflects real-world DevOps and cloud networking practices commonly used in enterprise environments.

