# Lab 4: RSAT Tools and GUI-Based AD Management

Installed the Remote Server Administration Tools (RSAT) on the Windows 11 client so the domain could be managed graphically from a client machine rather than only from the Core server's command line, which is the standard model for day-to-day help-desk and sysadmin work.

## Steps Performed

1. Temporarily added a NAT adapter to the Windows 11 VM to reach Microsoft's servers, then installed the following optional features (Settings > Apps > Optional features):
   - RSAT: Active Directory Domain Services and Lightweight Directory Services Tools
   - RSAT: Group Policy Management Tools
   - RSAT: DNS Server Tools
2. Removed the NAT adapter afterward, restoring the lab's network isolation.
3. Opened Active Directory Users and Computers from Windows 11 and confirmed it read the live domain from DC1 (the LabUsers OU, Computers, and Domain Controllers containers were all visible).
4. Created an additional domain user and a security group through the GUI (New > User, New > Group), and added the user to the group via "Add to a group".
5. Opened Group Policy Management from Windows 11 and confirmed the "Logon Banner" GPO (Lab 3) was visible and linked at the domain root.

## Outcome

Demonstrated standard help-desk tasks — user creation, group membership management, and policy review — performed entirely through the GUI from a client machine against a remote Server Core domain controller.

## Evidence

Screenshots in `../screenshots/04-rsat-user-management/` — Active Directory Users and Computers showing the domain tree, the created user and security group, Group Policy Management showing the linked GPO.
