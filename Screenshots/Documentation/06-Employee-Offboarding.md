# 06 — Employee Offboarding

## Project Overview

This section documents the employee offboarding process using Active Directory and PowerShell.

The goal was to simulate an employee leaving an organization by disabling their domain account, verifying that login access was blocked, and removing their membership from a security group.

## Step 1 — Disabled Account Login Verification

Attempted to sign in using a disabled domain account to verify that access was denied.

![Disabled Account Login Blocked](../06-Employee-Offboarding/01-disabled-account-login-blocked.png)

*Figure 1. Windows sign-in message confirming that the disabled account cannot access the domain.*

## Step 2 — PowerShell Account Status

Used PowerShell to check the enabled status of the domain user account.

![PowerShell Account Status](../06-Employee-Offboarding/02-powershell-account-status.png)

*Figure 2. PowerShell verification of the disabled Active Directory account.*

## Step 3 — Account Management Properties

Reviewed the user's account properties in Active Directory after disabling the account.

![Account Management Properties](../06-Employee-Offboarding/03-account-management-properties.png)

*Figure 3. Active Directory account management properties.*

## Step 4 — Group Removal Using PowerShell

Used PowerShell to remove the former employee from the IT-Support security group and verify group membership.

![Group Removal PowerShell](../06-Employee-Offboarding/04-group-removal-powershell.png)

*Figure 4. PowerShell group membership administration during employee offboarding.*

---

## Section 6 Complete

Successfully simulated an employee offboarding process using Active Directory and PowerShell.

Skills demonstrated include disabling domain user accounts, verifying account status, confirming blocked login access, and removing users from security groups.

These tasks reflect common identity and access management responsibilities performed by IT support teams.
