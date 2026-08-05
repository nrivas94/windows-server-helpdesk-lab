\# File Sharing and Permissions



\## Overview



This section documents the creation and administration of shared folders in the Windows Server 2022 help desk environment.



The lab demonstrates share permissions, NTFS permissions, Active Directory security groups, mapped network drives, access testing, and user-specific network folders.



Because the environment was completed before the portfolio documentation was created, the screenshots show the current working configuration and reproduced access tests.



\## Objectives



\- Create shared folders on the Windows Server

\- Configure share-level permissions

\- Configure NTFS security permissions

\- Remove unnecessary broad access

\- Assign access through Active Directory security groups

\- Apply the principle of least privilege

\- Test authorized and unauthorized access

\- Map a shared folder as a network drive

\- Verify mapped drives through the command line



\## Shared-Folder Configuration



A shared folder was created on `CA-DC-01` to provide centralized storage for authorized domain users.





File server: CA-DC-01

Shared folder name: Personal

UNC path: \\\\CA-DC-01\\Personal

Authorized security group: Personal

Access level: Read/write

Mapped drive letter: P:



!\[Configured server shares]windows-server-helpdesk-lab\\screenshots\\06-file-sharing-and-permissions\\01-server-shares.png



\## Share Permissions



The default broad access was removed from the shared folder.



Only administrative accounts and the appropriate Active Directory security group were granted access.



!\[Shared-folder permissions]windows-server-helpdesk-lab\\screenshots\\06-file-sharing-and-permissions\\02-share-permissions.png



\## NTFS Permissions



NTFS permissions were configured through the folder’s Security properties.



The authorized security group was granted the permissions required to read, create, edit, and delete files within the department folder. Full Control was not granted to regular users.



!\[NTFS security permissions]windows-server-helpdesk-lab\\screenshots\\06-file-sharing-and-permissions\\03-ntfs-permissions.png



\## Security-Group-Based Access



The 'Personal' security group was created in Active Directory and used to manage access to the shared folder.



Instead of adding every user directly to the folder permissions, users can be added to or removed from the security group. This makes access administration more consistent and scalable.



!\[Tech security-group membership]windows-server-helpdesk-lab\\screenshots\\06-file-sharing-and-permissions\\04-personal-security-group-members.png



\## Authorized Access Test



I signed into the Windows 11 domain client with an authorized user account.



The user successfully opened the shared folder through its UNC path and created a test file.



!\[Authorized Access Test]windows-server-helpdesk-lab\\screenshots\\06-file-sharing-and-permissions\\05-authorized-user-access.png





\## Mapped Drive

For authorized user 'Laura', a mapped drive labeled under P: was created for easy access.



!\[Mapped Drive]windows-server-helpdesk-lab\\screenshots\\06-file-sharing-and-permissions\\07-mapped-network-drive.png



