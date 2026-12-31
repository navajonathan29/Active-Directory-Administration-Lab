# Active Directory Administration Tasks

This guide documents practical Active Directory administration exercises performed in the `adlab.test` lab. The tasks are arranged in the order they should be completed: build the directory structure first, create users and groups within that structure, practice account administration, and then apply and verify Group Policy.

> **Lab status:** The domain controller is deployed and validated. The Windows 11 Pro client, `AD-CLIENT01`, has joined `adlab.test`, and domain sign-in has been verified. The administration exercises in this guide are still pending until they are completed and documented.

## Table of Contents  
 - [Lab details](#lab-details)
 - [1. Create the organizational unit structure](#1-create-the-organizational-unit-structure)
   - [1.1 Create an organizational unit](#11-create-an-organizational-unit)
   - [1.2 Plan the OU structure](#12-plan-the-ou-structure)
 - [2. Create domain user accounts](#2-create-domain-user-accounts)
   - [2.1 Create a domain user](#21-create-a-domain-user)
 - [3. Create and manage security groups](#3-create-and-manage-security-groups)
   - [3.1 Create a security group](#31-create-a-security-group)
   - [3.2 Add and remove group members](#32-add-and-remove-group-members)
 - [4. Organize directory objects](#4-organize-directory-objects)
   - [4.1 Move existing objects into OUs](#41-move-existing-objects-into-ous)
 - [5. Perform user account administration](#5-perform-user-account-administration)
   - [5.1 Reset a user's password](#51-reset-a-users-password)
   - [5.2 Unlock a user account](#52-unlock-a-user-account)
   - [5.3 Disable and re-enable an account](#53-disable-and-re-enable-an-account)
   - [5.4 Configure user logon hours](#54-configure-user-logon-hours)
 - [6. Configure Group Policy](#6-configure-group-policy)
   - [6.1 Create and link a Group Policy Object](#61-create-and-link-a-group-policy-object)
   - [6.2 Configure a domain password policy](#62-configure-a-domain-password-policy)
   - [6.3 Configure account lockout policy](#63-configure-account-lockout-policy)
   - [6.4 Configure a desktop policy](#64-configure-a-desktop-policy)
 - [7. Verify Group Policy on the client](#7-verify-group-policy-on-the-client)
 - [8. Troubleshooting notes](#8-troubleshooting-notes)
 - [Documentation checklist](#documentation-checklist)



## Lab details

| Item | Value |
|---|---|
| Domain | `adlab.test` |
| NetBIOS name | `ADLAB` |
| Domain controller | `AD-DC01` |
| DNS / DC address | `192.168.1.10` |
| Domain-joined client | `AD-CLIENT01` (`192.168.1.103`) |
| Main administration tools | Active Directory Users and Computers, Group Policy Management |

Before starting, sign in to `AD-DC01` with an account that has the permissions required for the exercise. Use the domain-joined Windows client when a task specifically calls for client-side testing. These are isolated lab exercises; use test accounts and avoid applying experimental settings to systems outside the lab.

## 1. Create the organizational unit structure

Start by creating the OUs that will contain the lab's users, groups, and (where appropriate) computers. Establishing the structure first gives each object a clear location and makes it easier to target Group Policy later.

### 1.1 Create an organizational unit

1. On `AD-DC01`, open **Server Manager > Tools > Active Directory Users and Computers**.
2. Expand the `adlab.test` domain.
3. Right-click the domain or the parent OU where the new OU should be created.
4. Select **New > Organizational Unit**.
5. Enter a descriptive name that reflects the OU's purpose.
6. Leave **Protect container from accidental deletion** enabled.
<img width="365" height="254" alt="image" src="https://github.com/user-attachments/assets/bbf60eeb-0816-4e91-ab7b-b9a9b98c3209" />
  
7. Select **OK** and verify that the OU appears in the directory tree.

### 1.2 Plan the OU structure

For this introductory lab, keep the structure small and understandable. For example, you could create separate OUs for lab users, groups, and workstations. Only create OUs that have a clear purpose in the exercises. 
OU's Created:
- Lab_Users
- Lab_Groups
- Lab_Computers

Record what each OU is intended to contain. Remember that OUs are directory containers used to organize objects and apply or delegate administration; they are not security groups and do not directly grant resource permissions.

## 2. Create domain user accounts

Once the destination OU exists, create test user accounts directly in the appropriate OU. Use fictional lab identities rather than real personal information.

### 2.1 Create a domain user

1. Open **Active Directory Users and Computers** on `AD-DC01`.
2. Expand `adlab.test` and select the OU where the test account belongs.
3. Right-click the OU and select **New > User**.
4. Enter a fictional user's name and a suitable logon name.
<img width="421" height="373" alt="image" src="https://github.com/user-attachments/assets/3079ca7a-96df-4c4c-89c5-5634978f2ef2" />
  
5. Select **Next**, set a unique lab password, and choose the appropriate account options for the exercise.
6. Finish the wizard.
7. Confirm that the account appears in the intended OU.
<img width="361" height="83" alt="image" src="https://github.com/user-attachments/assets/a46e2a0c-3257-4c61-a010-b7c66da80f77" />
  

For a first-sign-in exercise, you can select **User must change password at next logon**. Keep track of which test account is used for each later exercise.


## 3. Create and manage security groups

Create groups after the OU structure is in place and the test users exist. In practice, group membership is commonly used to organize access rather than assigning permissions to individual users one by one.

### 3.1 Create a security group

1. In **Active Directory Users and Computers**, open the OU intended to contain lab groups.
2. Right-click the OU and select **New > Group**.
3. Enter a descriptive group name.
4. Select the appropriate group scope and group type.
5. For a typical domain resource-permission exercise, a **Global** scope and **Security** group type are a suitable starting point unless the scenario calls for something different.
- Why these settings?
  - **Global**: Allows us to organize users from this domain into a group.
  - **Security**: Allows the group to be assigned permissions to resources.
<img width="400" height="360" alt="image" src="https://github.com/user-attachments/assets/c1c4369e-4613-4f9f-8e14-a6bba7e66112" />
  
6. Select **OK** and verify that the group appears in the OU.
<img width="294" height="45" alt="image" src="https://github.com/user-attachments/assets/ea748b39-7ea2-4556-a75e-a4bdc6b948be" />
  
### 3.2 Add and remove group members

1. Open the group's **Properties**.
2. Select the **Members** tab.
3. Select **Add** and enter the name of the test user or group.
4. Select **Check Names** to validate the selection, then apply the change.
<img width="443" height="248" alt="image" src="https://github.com/user-attachments/assets/58afd3a9-9421-418c-8ee8-0ab485d64f27" />
  
5. To remove a member, select the member in the list and choose **Remove**.
6. Verify the final membership list.
<img width="321" height="132" alt="image" src="https://github.com/user-attachments/assets/ec81fe8b-0ab5-441c-bea8-edaa5adee563" />


Use test accounts and document why each member belongs in the group.

## 4. Organize directory objects

With the OUs, users, and groups created, place any existing objects in their intended locations. When creating new users and groups, prefer selecting the correct destination OU in the creation wizard rather than creating everything in the default containers and moving it afterward.

### 4.1 Move existing objects into OUs

1. In **Active Directory Users and Computers**, locate the existing user or group.
2. Right-click the object and select **Move**.
3. Select the destination OU and confirm.
<img width="312" height="326" alt="image" src="https://github.com/user-attachments/assets/64eac7b8-57a7-4f14-a542-943419f9cebd" />
  
4. Verify that the object appears in the intended OU.
<img width="369" height="145" alt="image" src="https://github.com/user-attachments/assets/318b5d6e-5525-46a4-ac3d-845dc7a89989" />

5. Review the directory tree and record the purpose of the resulting structure.

## 5. Perform user account administration

These exercises simulate common help desk tasks. Use the test user created earlier, and verify the account state after each change.

### 5.1 Reset a user's password

1. Open **Active Directory Users and Computers**.
2. Locate the test user account.
3. Right-click the account and select **Reset Password**.
<img width="372" height="123" alt="image" src="https://github.com/user-attachments/assets/ed2fbfc0-b7ad-4f4a-b8e9-99bf4e349798" />
  
4. Enter and confirm a new lab password.
<img width="372" height="254" alt="image" src="https://github.com/user-attachments/assets/0adc53fe-9414-4d73-a7c8-905aebc39730" />
  
5. Select whether the user must change the password at next logon, as appropriate for the exercise.
6. Confirm the reset operation.
7. If appropriate, test the user's next sign-in from `AD-CLIENT01`.

### 5.2 Unlock a user account   
<!-- need to complete -->
This exercise requires a test account to be locked. Do not intentionally lock out the domain Administrator account.

1. Locate the locked test user in **Active Directory Users and Computers**.
2. Open the account's **Properties**.
3. Select the **Account** tab.
4. If the account is locked, select **Unlock account**.
5. Apply the change.
6. Verify that the account is no longer locked and can sign in when appropriate.

<!-- Screenshot: Account tab showing the Unlock account option. -->
<!-- Screenshot placeholder: ../images/tasks/unlock-user-account.png — Unlock a user account. -->

### 5.3 Disable and re-enable an account

1. Locate the test user account.
2. Right-click it and select **Disable Account**.
3. Confirm that the account is disabled.
<img width="277" height="151" alt="image" src="https://github.com/user-attachments/assets/4a21b271-7269-4685-bef3-49c7636d1c21" />
  
5. For the exercise, right-click the account and select **Enable Account**.
6. Verify the account is enabled again.
<img width="275" height="148" alt="image" src="https://github.com/user-attachments/assets/119d79cc-2fe5-4362-af6f-a2961b238d6f" />
  

### 5.4 Configure user logon hours

1. Open the test user's **Properties** in Active Directory Users and Computers.
2. Select the **Account** tab.
3. Select **Logon Hours**.
<img width="227" height="236" alt="image" src="https://github.com/user-attachments/assets/3a58970d-c54c-4d10-bd21-ecf8a7ab60e9" />
  
4. Choose a limited test schedule for the lab.
   - I chose to simulate a real-world work environment with a Mon-Fri, 8AM-5PM schedule.  
<img width="462" height="300" alt="image" src="https://github.com/user-attachments/assets/cbe6a6eb-54cb-42c3-9ee2-8a6fa0583073" />
  
5. **Apply** the configuration and document the selected schedule.
6. Reopen the setting to verify that the schedule was saved.
<img width="506" height="440" alt="image" src="https://github.com/user-attachments/assets/675c4d47-a9f2-48e0-b73d-77bbf16eb4ea" />
  

Treat this as a configuration exercise. Do not use a restrictive schedule on an account needed for normal lab administration.

## 6. Configure Group Policy

Group Policy settings should be linked where they are intended to apply. A policy linked to an OU can target the users or computers in that OU, while domain account password and account lockout policies normally belong in a GPO linked at the domain level. For more specialized password requirements, a fine-grained password policy may be appropriate.

### 6.1 Create and link a Group Policy Object

1. On `AD-DC01`, open **Server Manager > Tools > Group Policy Management**.
2. Expand **Forest > Domains > adlab.test**.
3. Right-click the OU that should receive the test policy.
4. Select **Create a GPO in this domain, and Link it here**.
5. Give the GPO a descriptive name that identifies its purpose.
<img width="392" height="228" alt="image" src="https://github.com/user-attachments/assets/d49f3757-f990-4afc-ab87-771f3ec75cd1" />
  
6. Right-click the new GPO and select **Edit**.
7. Configure only the setting required for the exercise, and keep the policy scoped to the intended test OU.
   - For this exercise, I will enable the "Prevent changing desktop background" policy on the `GPO_Lab_User_Settings` linked to the `Lab_Users` OU.
<img width="468" height="58" alt="image" src="https://github.com/user-attachments/assets/aa8067cd-800d-432f-b2eb-bc2c2605412d" />
  
8. On `AD-CLIENT01`, verify the GPO.
    - Sign in using the domain account ADLAB\jdoe.
    - Open Command Prompt.
    - Run: `gpupdate /force`
<!-- screenshot of `gpupdate /force` result -->
<img width="456" height="104" alt="image" src="https://github.com/user-attachments/assets/9fe675fb-8f8e-4b71-8a72-cd89e82d160f" />
  
   - Run: `gpresult /r`
   - Under USER SETTINGS -> Applied Group Policy Objects, `GPO_Lab_User_Settings` should be there.
<!-- screenshot of USER SETTINGS -> Applied Group Policy Objects, `GPO_Lab_User_Settings` -->
<img width="272" height="71" alt="image" src="https://github.com/user-attachments/assets/21dea74d-729f-41dc-b071-aecd9997e7d4" />

9. Verify Policy Behavior.
  
   Because we are using an unactivated ISO of Windows 11 pro, we cannot change the background regardless if there was a GPO or not.
     
   Option 1 is how we would test it in a real-world environment.  
   Option 2 is how we are going to test it in our environment.  
  - **Option 1:**
    - Open Settings.
    - Navigate to Personalization -> Background
    - Check whether Windows prevents you from changing the desktop background
  - **Option 2:**
    - Press `Win + R`
    - Enter `regedit` and press Enter
    - Navigate to: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\ActiveDesktop`
    - Current settings should appear:
      - Name: `NoChangingWallPaper`
      - Type: `REG_DWORD`
      - Data: `0x00000001 (1)`
<img width="371" height="84" alt="image" src="https://github.com/user-attachments/assets/b70dd637-b386-46ba-bf72-c1c66445e03d" />


For the domain password and account lockout policy exercises below, create or edit the selected policy at the domain level rather than linking it only to a child OU.


### 6.2 Configure a domain password policy

For this introductory lab, use a controlled test policy and document the settings selected.

1. Open **Group Policy Management**.
2. Edit the domain-level GPO selected for the exercise (commonly the **Default Domain Policy** in a small lab).
3. Navigate to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy**.
4. Review the available settings and configure the intended lab values.
5. Avoid weakening settings on any real environment; use only test accounts in this isolated lab.
6. Apply the policy and later verify the resulting settings and behavior.

<!-- Screenshot: Group Policy Editor showing Password Policy settings. -->
<!-- Screenshot placeholder: ../images/tasks/configure-password-policy.png — Configure password policy. -->

### 6.3 Configure account lockout policy

1. In **Group Policy Management**, edit the intended domain-level GPO.
2. Navigate to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy**.
3. Review the lockout threshold, lockout duration, and reset counter settings.
4. Configure a controlled test policy for the lab.
5. Apply the policy and verify the resulting settings on the domain client.
6. Use only a dedicated test account when validating lockout behavior.

<!-- Screenshot: Group Policy Editor showing Account Lockout Policy. -->
<!-- Screenshot placeholder: ../images/tasks/configure-account-lockout.png — Configure account lockout policy. -->

### 6.4 Configure a desktop policy

1. Create or edit a GPO linked to a dedicated test OU.
2. Navigate to the appropriate **User Configuration** or **Computer Configuration** policy path for the selected setting.
3. Configure one desktop-related restriction for the test scenario.
4. Confirm that the GPO is linked to the intended OU and that the test user or computer is in scope.
5. Refresh Group Policy on the client and verify the setting.

<!-- Screenshot: Group Policy Editor showing the selected desktop policy. -->
<!-- Screenshot placeholder: ../images/tasks/configure-desktop-policy.png — Configure a desktop policy. -->

## 7. Verify Group Policy on the client

Complete this section after creating and linking at least one test GPO. The user or computer being tested must be in the OU targeted by that policy.

1. Sign in to `AD-CLIENT01` with the relevant domain account.
2. Open Command Prompt.
3. Run `gpupdate /force` to request a policy refresh.
4. Run `gpresult /r` to review the applied Group Policy Objects.
5. If needed, generate a detailed report with `gpresult /h gp-report.html`.
6. Compare the applied policies with the GPO links and security filtering configured in Group Policy Management.
7. If a policy is missing, confirm the OU location, whether the policy is linked and enabled, and whether security filtering permits the account or computer.

<!-- Screenshot: gpupdate /force completing successfully on the client. -->
<!-- Screenshot placeholder: ../images/tasks/gpupdate-client.png — Refresh Group Policy. -->

<!-- Screenshot: gpresult /r showing the expected GPOs. -->
<!-- Screenshot placeholder: ../images/tasks/gpresult-client.png — Verify applied Group Policy. -->

## 8. Troubleshooting notes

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

Complete each item as you perform and verify it. Capture evidence where it adds value, and do not mark an item complete based only on following the instructions.

- [x] Create an organizational unit structure
- [x] Create a test domain user in the intended OU
- [x] Create a security group
- [x] Add and remove group members
- [x] Move existing directory objects into the intended OUs
- [x] Reset a user's password
- [ ] Unlock a test user account
- [x] Disable and re-enable a user account
- [x] Configure user logon hours
- [ ] Create and link a GPO
- [ ] Configure a domain password policy
- [ ] Configure an account lockout policy
- [ ] Configure a desktop policy
- [ ] Verify applied policies from the Windows client
- [ ] Document a troubleshooting scenario
