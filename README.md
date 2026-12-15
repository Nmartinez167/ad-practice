<p align="center">
  <img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory logo" />
</p>

<h1 align="center">🔐 Active Directory Account Management</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/Windows_Server_2022-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server 2022" />
  <img src="https://img.shields.io/badge/Windows_10-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10" />
  <img src="https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge&logo=microsoft&logoColor=white" alt="Active Directory" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
</p>

## 📖 Overview

This project walks through everyday **user account management in Active Directory (AD)**, the kind of work a help desk handles daily: configuring **account lockout policies**, **unlocking accounts and resetting passwords**, **disabling and enabling accounts**, and **reading security logs** to troubleshoot sign-in problems.

> **Part of a series:** This lab uses the `DC-1` and `Client-1` environment from my Preparing Active Directory Infrastructure in Azure project.

---

## 🧰 Environments and Technologies Used

| Category | Technology |
|---|---|
| Cloud platform | Microsoft Azure (Virtual Machines / Compute) |
| Remote access | Remote Desktop (RDP) |
| Directory service | Active Directory Domain Services (AD DS) |
| Management tools | Active Directory Users and Computers (ADUC), Group Policy Management Console (GPMC), Event Viewer |
| Command line | PowerShell |

## 💻 Operating Systems Used

| VM | Role | Operating System |
|---|---|---|
| `DC-1` | Domain Controller | Windows Server 2022 |
| `Client-1` | Domain-joined workstation | Windows 10 (21H2) |

## 🎯 Skills Demonstrated

- Configuring account lockout policy with Group Policy
- Unlocking accounts and resetting passwords in ADUC
- Disabling and re-enabling user accounts
- Troubleshooting sign-in failures from user error messages
- Reading Windows Security logs and identifying key Event IDs

---

## 📋 Use Cases

| Use case | What's covered |
|---|---|
| 🔒 **Account Lockouts** | Configure a lockout policy with Group Policy, trigger a lockout with repeated bad passwords, then unlock the account and reset the password |
| 🚫 **Enabling and Disabling Accounts** | Disable and re-enable a user in AD, and observe the error a disabled user sees at sign-in |
| 📜 **Log Observations** | Review Security logs on the Domain Controller and the client to find failed sign-ins, lockouts and other events |

## 🔄 Account States

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Active
    Active --> Active: Wrong password (attempts 1–4)
    Active --> Locked: 5th failed attempt
    Locked --> Active: Admin unlocks + resets password
    Active --> Disabled: Admin disables account
    Disabled --> Active: Admin re-enables account
```

## 🗺️ What Happens During a Lockout

```mermaid
sequenceDiagram
    actor U as 🙋 User on Client-1
    participant C as 💻 Client-1
    participant DC as 🖥️ DC-1
    participant A as 🧑‍💻 Admin
    loop Attempts 1–5
        U->>C: Sign in with wrong password
        C->>DC: Authentication request
        DC-->>C: ❌ Failed (counter +1)
    end
    Note over DC: Threshold reached → account locked<br/>Event ID 4740 logged
    U->>C: Attempt 6
    DC-->>C: 🔒 "The referenced account is currently locked out"
    A->>DC: ADUC → Unlock account + Reset password
    U->>C: Sign in with new password
    DC-->>C: ✅ Success
```

---

## 🪜 Instructions

### Step 1: Getting Started

- Log in to the Domain Controller (`DC-1`) with a domain administrator account.
- Make sure a test user account exists in Active Directory.

<p align="center">
  <img width="49%" alt="Step 1: Logged in to DC-1" src="https://github.com/user-attachments/assets/8b37de2a-a169-4405-8814-0ed1205726a4" />
  <img width="49%" alt="Step 1: Test user in Active Directory Users and Computers" src="https://github.com/user-attachments/assets/74aa5e21-2cee-48f9-8c9f-dfbb2bbdb90d" />
</p>

---

### Step 2: Configuring Account Lockout Policies

1. Open the **Group Policy Management Console** (`gpmc.msc`) and edit the **Default Domain Policy**.
2. Go to **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy**.
3. Set **Account lockout threshold** to **5** invalid sign-in attempts.
4. On `Client-1`, run `gpupdate /force` so the new policy applies right away.
5. Test it by signing in **6 times** with a wrong password.

<p align="center">
  <img width="49%" alt="Step 2: Account Lockout Policy in GPMC" src="https://github.com/user-attachments/assets/50bcb75b-8e80-4a10-a975-1a58eaa3cbb2" />
  <img width="49%" alt="Step 2: Failed sign-in attempts" src="https://github.com/user-attachments/assets/9f670796-ca20-400a-a7c4-dc6c390e3a1d" />
</p>

---

### Step 3: Account Lockout Behavior

1. Confirm the account locks after the **5th** failed attempt.
2. In **Active Directory Users and Computers**, open the user's **Properties → Account** tab and select **Unlock account**.
3. Right-click the user, choose **Reset Password**, and set a new password for testing.

<p align="center">
  <img width="49%" alt="Step 3: Account locked out message" src="https://github.com/user-attachments/assets/3a3a53da-155d-4474-ac13-3b9fb9e43727" />
  <img width="49%" alt="Step 3: Unlocking the account and resetting the password" src="https://github.com/user-attachments/assets/167a67b7-a8dc-4b78-83d9-9f8ee08343f2" />
</p>

---

### Step 4: Enabling and Disabling Accounts

1. In ADUC, right-click the user and select **Disable Account**.
2. Try to sign in with the disabled account and note the error message: *"Your account has been disabled. Please see your system administrator."*
3. Right-click the user, select **Enable Account**, and sign in again successfully.

---

### Step 5: Observing Logs

1. On `DC-1`, open **Event Viewer → Windows Logs → Security** to see the details of sign-in attempts and account lockouts.
2. On `Client-1`, check the **Security** log for events about the sign-in failures.

<p align="center">
  <img width="600" alt="Step 5: Security log in Event Viewer" src="https://github.com/user-attachments/assets/cdf7b088-1dfd-4b10-a62c-bf1ccec210c2" />
</p>

#### 🔎 Key Security Event IDs

| Event ID | Meaning | Where to look |
|---|---|---|
| **4625** | An account failed to log on | Client-1 |
| **4771** | Kerberos pre-authentication failed (bad password) | DC-1 |
| **4740** | A user account was locked out | DC-1 |
| **4767** | A user account was unlocked | DC-1 |
| **4724** | An attempt was made to reset a password | DC-1 |
| **4725** | A user account was disabled | DC-1 |
| **4722** | A user account was enabled | DC-1 |

> 💡 **Tip:** In Event Viewer, use **Filter Current Log** and enter an Event ID (for example, `4740`) to jump straight to lockouts.

<details>
<summary><b>⚡ Bonus: PowerShell equivalents</b></summary>

<br>

The same tasks can be done from PowerShell on `DC-1` with the Active Directory module:

```powershell
# Find all locked-out accounts
Search-ADAccount -LockedOut

# Unlock an account
Unlock-ADAccount -Identity "username"

# Reset a password (prompts for the new one)
Set-ADAccountPassword -Identity "username" -Reset -NewPassword (Read-Host -AsSecureString "New password")

# Disable and re-enable an account
Disable-ADAccount -Identity "username"
Enable-ADAccount  -Identity "username"
```

</details>

---

## ✅ Purpose

This project provides hands-on examples of managing Active Directory accounts. It shows how to configure policies, manage account states and troubleshoot sign-in issues, which are some of the most common tickets a help desk or system administrator handles.
