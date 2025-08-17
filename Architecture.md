The Blaze-AD-Automation project integrates the Cisco Blaze enterprise network with Active Directory automation.
Its purpose is to ensure that the network topology (VLANs, cities, departments) is directly reflected in the directory structure (OUs, groups, users, and shares).

 **Cisco Blaze Network Model**

The network is divided into two offices connected via a secure IPsec VPN:

City 1 (Central Office)
VLANs for Guest, Office, IT, HR, Servers, and Managers.
Technologies: OSPF routing, HSRP for redundancy, ASA firewall, ACLs, and centralized services (DNS, DHCP, SYSLOG).

City 2 (Second Office)
VLANs for Sales and Marketing.
Connected to City 1 over IPsec VPN, with OSPF route exchange.

This design enforces segmentation, security, and high availability.

 **Active Directory Alignment**

The PowerShell scripts (Setup-Blaze.ps1) and JSON configuration (blaze_config.json) reproduce this model inside Active Directory:

OU Hierarchy (City → Department)

Each site (e.g., Roeselare, Kortrijk, Gent) maps to a VLAN/site in Cisco Blaze.

Each department inside the city has its own OU (e.g., IT, HR, Sales).

**Groups (RBAC model)**

Global Groups (GG) → represent roles (Sales, IT, Manager).

Domain Local Groups (DL) → represent resources (folders, shares).

GG → DL mapping ensures Role-Based Access Control (RBAC).

**Users**

Defined in JSON under UsersByLocation.

Automatically created in the right OU, assigned to GG based on their Title, and indirectly linked to resources via DL.

**Home Folders & Shares**

Each user receives a dedicated home folder (E:\BlazeUsers\USRS_<Dept>\First_Last).

NTFS ACLs ensure only the user and administrators have access.

Optionally, each folder is shared via SMB.

**Department Shares**

Created under E:\Blaze\<Dept>.

NTFS ACLs applied based on DL groups.

Optionally published as SMB shares (e.g., Blaze_Sales).

**Reports**

Every run exports a CSV with created/processed users, groups, and folders.

 **High-Level Flow**
Cisco VLAN Model (City / Dept)
        │
        ▼
JSON Config (UsersByLocation, Groups, Folders)
        │
        ▼
PowerShell Script (Setup-Blaze.ps1)
        │
        ├─ Creates OUs (City → Dept)
        ├─ Creates GG/DL groups + mappings
        ├─ Creates Users and assigns to GG
        ├─ Builds Home Folders (NTFS ACLs)
        ├─ Builds Department Shares (ACLs/SMB)
        └─ Exports CSV Report

**Key Benefits**

1:1 Mapping → VLANs ↔ OUs, ensuring network design = directory design.

Security → Cisco ACLs at network layer + AD RBAC at directory layer.

Automation → Entire enterprise structure provisioned from JSON in minutes.

Scalability → Adding a new site or department requires only JSON edits.