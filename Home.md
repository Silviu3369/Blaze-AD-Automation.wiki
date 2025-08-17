Welcome to the Blaze-AD-Automation Wiki.
This project is a PowerShell automation framework for provisioning Active Directory in alignment with the Cisco Blaze enterprise network model (City → Department).

 What is Blaze-AD-Automation?

Blaze-AD-Automation ensures consistency between network topology (Cisco Blaze VLANs/sites) and directory services (Active Directory).
It simplifies the deployment of enterprise environments by automating:

OU hierarchy (City → Department)

Role-based groups: Global Groups (GG) for roles, Domain Local Groups (DL) for resources

GG → DL mappings for RBAC

Users created from JSON configuration

Home folders with NTFS ACLs

Departmental shares with access rules

CSV reports for audit and compliance

Project Structure

Blaze-AD-Automation/

docs/ → Cisco Blaze documentation

config/ → JSON configuration file

scripts/ → PowerShell provisioning scripts

.gitignore

README.md

Key Benefits

Standardization → IT infrastructure mirrors Cisco network design

Automation → no manual OU/group/user creation

Security → RBAC enforced via GG/DL mappings + NTFS ACLs

Traceability → all actions logged into CSV reports

Flexibility → easy to adapt JSON for new sites/departments

Next Steps

Visit the Architecture page for a high-level diagram.

See Configuration Guide for details on the JSON file.

Check Usage for step-by-step execution.