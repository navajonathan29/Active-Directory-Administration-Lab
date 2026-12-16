# Active Directory Administration Tasks

This guide will document common Active Directory tasks performed in the `adlab.test` lab. These exercises are intended to demonstrate practical account and directory administration skills.

> **Lab status:** The domain controller has been deployed and validated. The Windows client VM and domain join are still pending. Complete the client setup in the [Lab Setup Guide](./lab-setup-guide.md) before documenting client-side verification.

## Lab details

| Item | Value |
|---|---|
| Domain | `adlab.test` |
| NetBIOS name | `ADLAB` |
| Domain controller | `AD-DC01` |
| DNS / DC address | `192.168.1.10` |
| Main administration tools | Active Directory Users and Computers, Group Policy Management |

## 1. User account management

### 1.1 Create a domain user

1. Sign in with an account that has permission to create users.
2. Open **Server Manager > Tools > Active Directory Users and Computers**.
3. Expand the `adlab.test` domain and select the OU where the account should be created.
4. Right-click the OU and select **New > User**.
5. Enter the user's name and logon name.
6. Set an initial lab password and choose the appropriate password options.
7. Finish the wizard and confirm the account appears in the selected OU.

<!-- Screenshot: New User wizard with example lab account details. -->
<!-- Screenshot placeholder: ../images/tasks/create-domain-user.png — Create a domain user. -->

### 1.2 Reset a user's password

1. Open **Active Directory Users and Computers**.
2. Locate the user account.
3. Right-click the account and select **Reset Password**.
4. Enter and confirm a new lab password.
5. Select whether the user must change the password at next logon, as appropriate for the exercise.
6. Confirm the reset operation.

<!-- Screenshot: Reset Password dialog. -->
<!-- Screenshot placeholder: ../images/tasks/reset-user-password.png — Reset a domain user's password. -->

### 1.3 Unlock a user account

1. Locate the locked user in **Active Directory Users and Computers**.
2. Open the account's **Properties**.
3. Select the **Account** tab.
4. If the account is locked, select **Unlock account**.
5. Apply the change and verify the account can authenticate in the lab.

<!-- Screenshot: Account tab showing the Unlock account option. -->
<!-- Screenshot placeholder: ../images/tasks/unlock-user-account.png — Unlock a user account. -->

### 1.4 Disable and re-enable an account

1. Locate the user account.
2. Right-click it and select **Disable Account**.
3. Confirm the account is disabled.
4. To restore access for the exercise, right-click the account and select **Enable Account**.

<!-- Screenshot: Context menu showing Disable Account / Enable Account. -->
<!-- Screenshot placeholder: ../images/tasks/disable-enable-user.png — Disable or enable a user account. -->

### 1.5 Configure user logon hours

1. Open the user's **Properties** in Active Directory Users and Computers.
2. Select the **Account** tab.
3. Select **Logon Hours**.
4. Choose the allowed and denied time blocks for the lab exercise.
5. Apply the configuration and document the selected schedule.
6. Verify the setting in the account properties.

<!-- Screenshot: Logon Hours schedule with the lab's test schedule. -->
<!-- Screenshot placeholder: ../images/tasks/configure-logon-hours.png — Configure user logon hours. -->

## 2. Group management

### 2.1 Create a security group

1. Open the OU where the group should be stored.
2. Right-click and select **New > Group**.
3. Enter a descriptive group name.
4. Select the appropriate group scope and group type. For a typical domain resource-permission exercise, use a Global security group unless the lab scenario requires otherwise.
5. Create the group and verify it appears in the OU.

<!-- Screenshot: New Group dialog showing the group name, scope, and type. -->
<!-- Screenshot placeholder: ../images/tasks/create-security-group.png — Create a security group. -->

### 2.2 Add and remove group members

1. Open the group's **Properties**.
2. Select the **Members** tab.
3. Select **Add** and enter the user or group name.
4. Use **Check Names** to validate the selection, then apply the change.
5. To remove a member, select the member in the list and choose **Remove**.
6. Verify the final membership list.

<!-- Screenshot: Group Properties > Members showing lab users. -->
<!-- Screenshot placeholder: ../images/tasks/manage-group-membership.png — Manage group membership. -->

## 3. Organizational unit management

### 3.1 Create an organizational unit

1. Open **Active Directory Users and Computers**.
2. Right-click the domain or parent OU where the new OU should be created.
3. Select **New > Organizational Unit**.
4. Enter a descriptive name.
5. Leave accidental-deletion protection enabled unless the exercise specifically requires changing it.
6. Create the OU and verify it appears in the directory tree.

<!-- Screenshot: New Organizational Unit dialog. -->
<!-- Screenshot placeholder: ../images/tasks/create-organizational-unit.png — Create an organizational unit. -->

### 3.2 Organize directory objects

1. Identify the users and groups that belong in the new OU.
2. Move the appropriate objects into the OU using **Move** from the context menu, or drag them into the destination OU.
3. Confirm the objects appear in the intended location.
4. Document the OU structure and the reason for the organization.

<!-- Screenshot: Active Directory Users and Computers showing the completed OU structure. -->
<!-- Screenshot placeholder: ../images/tasks/organize-directory-objects.png — Organize Active Directory objects. -->

## 4. Group Policy management

### 4.1 Create and link a Group Policy Object

1. Open **Server Manager > Tools > Group Policy Management**.
2. Expand the forest and domain.
3. Right-click the OU that should receive the policy.
4. Select **Create a GPO in this domain, and Link it here**.
5. Give the GPO a descriptive name.
6. Right-click the new GPO and select **Edit** to configure the required setting.
7. Keep the policy scoped to the intended test OU.

<!-- Screenshot: Group Policy Management showing a newly created and linked GPO. -->
<!-- Screenshot placeholder: ../images/tasks/create-link-gpo.png — Create and link a GPO. -->

### 4.2 Configure a domain password policy

Password policy settings for the domain account policy are normally configured in a GPO linked at the domain level (commonly the Default Domain Policy), or through a properly designed fine-grained password policy. For this introductory lab:

1. Open **Group Policy Management**.
2. Edit the domain-level policy selected for the exercise.
3. Navigate to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy**.
4. Review the available settings and configure a documented test policy.
5. Avoid weakening settings on any real environment; use only test accounts in this isolated lab.
6. On the client, refresh policy and verify the resulting behavior.

<!-- Screenshot: Group Policy Editor showing Password Policy settings. -->
<!-- Screenshot placeholder: ../images/tasks/configure-password-policy.png — Configure password policy. -->

### 4.3 Configure account lockout policy

1. Edit the intended domain-level policy.
2. Navigate to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy**.
3. Review the lockout threshold, duration, and reset counter settings.
4. Configure a controlled test policy for the lab.
5. Apply policy and verify the setting on the client.

<!-- Screenshot: Group Policy Editor showing Account Lockout Policy. -->
<!-- Screenshot placeholder: ../images/tasks/configure-account-lockout.png — Configure account lockout policy. -->

### 4.4 Configure a desktop policy

1. Create or edit a GPO linked to a dedicated test OU.
2. Navigate to the appropriate **User Configuration** or **Computer Configuration** policy path.
3. Configure one desktop-related restriction for the test scenario.
4. Close the editor and confirm the GPO is linked to the intended OU.
5. Refresh Group Policy on the client and verify the setting.

<!-- Screenshot: Group Policy Editor showing the selected desktop policy. -->
<!-- Screenshot placeholder: ../images/tasks/configure-desktop-policy.png — Configure a desktop policy. -->

## 5. Verify Group Policy on the client

After the Windows client is joined to the domain and placed in the appropriate OU:

1. Sign in to the client with a domain account.
2. Open Command Prompt.
3. Run `gpupdate /force` to request a policy refresh.
4. Run `gpresult /r` to review the applied Group Policy Objects.
5. If needed, generate a detailed report with `gpresult /h gp-report.html`.
6. Compare the applied policies with the GPO links and security filtering configured in Group Policy Management.

<!-- Screenshot: gpupdate /force completing successfully on the client. -->
<!-- Screenshot placeholder: ../images/tasks/gpupdate-client.png — Refresh Group Policy. -->

<!-- Screenshot: gpresult /r showing the expected GPOs. -->
<!-- Screenshot placeholder: ../images/tasks/gpresult-client.png — Verify applied Group Policy. -->

## 6. Troubleshooting notes

Use this section to record issues encountered during the lab, the evidence collected, the corrective action, and the final verification. Do not record a troubleshooting procedure as completed unless it was actually tested.

Suggested cases to document:

- Account lockout and unlock workflow
- Domain sign-in failures
- DNS resolution problems affecting domain services
- Group Policy not applying to the expected user or computer

For each case, include:
- **Symptom:** What failed or appeared incorrect?
- **Checks:** What commands, logs, or console views were reviewed?
- **Cause:** What was determined to be the cause?
- **Resolution:** What change was made?
- **Verification:** How was the fix confirmed?

<!-- Add troubleshooting screenshots beside the relevant case once investigated. -->

## Documentation checklist

- [ ] Create a test domain user
- [ ] Reset a user's password
- [ ] Unlock a user account
- [ ] Disable and re-enable a user account
- [ ] Configure user logon hours
- [ ] Create a security group
- [ ] Manage group membership
- [ ] Create and organize OUs
- [ ] Create and link a GPO
- [ ] Configure password and account lockout policies
- [ ] Configure a desktop policy
- [ ] Verify applied policies from the Windows client
