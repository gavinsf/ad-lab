Active Directory Lab: User Account Tasks

These steps use Active Directory Users and Computers (dsa.msc) on the lab.local domain controller.

Set up a new user
1. Right-click the department OU and choose New > User.
2. Enter the name and logon name, then click Next.
3. Set a temporary password and keep "User must change password at next logon" checked.
4. Click Next, then Finish.
5. Right-click the user, choose Add to a group, enter the department group (e.g. IT-Staff) and click OK.

Reset a password
1. Open Active Directory Users and Computers.
2. Right-click lab.local, choose Find, then search for the user.
3. Right-click the user and choose Reset Password.
4. Enter a temporary password twice.
5. Check "User must change password at next logon" and click OK.

Lock/Unlock an account
First, turn on account lockout:
1. Open Group Policy Management and edit Default Domain Policy.
2. Go to Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy.
3. Set the lockout threshold to 5 and accept the suggested values.
4. Run gpupdate /force.

Then, when an account is locked:
1. Open the user's Properties and go to the Account tab.
2. Check "Unlock account" and click OK.

Disable or re-enable a user
1. Right-click the user and choose Disable Account.
2. To restore access, right-click and choose Enable Account.
