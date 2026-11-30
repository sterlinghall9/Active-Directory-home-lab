# 04 — Group Policy and Verification

## Project Overview

This section documents the creation, configuration, and testing of a Group Policy Object (GPO) in the Active Directory environment.

The goal was to apply a user-level restriction to accounts in the IT organizational unit and verify that the policy was successfully applied to a domain user.

## Step 1 — Control Panel Restriction

Configured a Group Policy Object to prohibit access to Control Panel and Windows Settings for users in the IT organizational unit.

![Control Panel Restriction Result](../04-Group-Policy-and-Verification/01-control-panel-restriction-result.png)

*Figure 1. Control Panel restriction successfully applied to a domain user.*

## Step 2 — Group Policy Results

Used Group Policy results to verify that the configured policy was applied to the intended user account.

![Group Policy Results](../04-Group-Policy-and-Verification/02-group-policy-results.png)

*Figure 2. Group Policy results showing the applied policy.*

## Step 3 — Policy and Domain Verification

Verified the Group Policy configuration and domain environment to confirm that the restriction was being enforced.

![Policy and Domain Verification](../04-Group-Policy-and-Verification/03-policy-and-domain-verification.png)

*Figure 3. Group Policy and domain verification.*

---

## Section 4 Complete

Successfully configured and tested a user-level Group Policy restriction in the Active Directory environment.

This exercise demonstrated the ability to configure Group Policy, apply restrictions to an organizational unit, and verify policy application on a domain-connected Windows client.
