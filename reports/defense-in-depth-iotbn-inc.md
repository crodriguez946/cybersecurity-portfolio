# Defense-in-Depth Security Recommendations for IOTBN Inc.

> *Course project — Implementing and Supporting Client Operating Systems. IOTBN Inc. is a fictional company from the course scenario.*

## Executive Summary

Defense-in-depth means using several layers of security that overlap, so if one layer fails, another one can still stop the attack (Andrews et al., 2023, p. 810). Even with only 15 employees and no in-house IT team, IOTBN Inc. needs this approach because small businesses are common targets for phishing and ransomware (Cybersecurity and Infrastructure Security Agency [CISA], n.d.), and one infected workstation can put the whole office network at risk.

This report outlines simple, low-cost recommendations for IOTBN's new Windows 11 workstations across seven layers: physical security, user access and authentication, operating system hardening, application security, network protection, data protection, and user education. For each layer, it explains what to put in place and why it matters for IOTBN.

> **Assumption:** The workstations run Windows 11 Pro. BitLocker and the Group Policy editor are not included in Windows 11 Home, so the edition should be confirmed first.

---

## Layer 1: Physical Security

Physical security comes first because if someone can touch a computer, they can get around many of the other protections. IOTBN's open office makes this risk higher. There are no doors around each desk, screens are easy to see from behind, and visitors or delivery drivers can walk right past unlocked workstations. I recommend these physical controls (Andrews et al., 2023, p. 772):

- **Lock up the network equipment.** Keep the router, switch, and backup drives in a locked cabinet or closet. Only the owner and the tech consultant get a key.
- **Cable locks.** Lock laptops and small desktops to the desks so they cannot be carried out.
- **Privacy screens.** Add privacy filters to monitors that face walkways or the front door to stop shoulder surfing.
- **Lock the screen.** Staff press `Windows key + L` every time they leave their desk. An automatic screen lock is the backup (see Layer 3).
- **Visitor rules.** Visitors sign in at the front so there is a log of who came in, and they stay with an employee in the work area. Outside doors stay locked after hours.
- **No personal USB drives.** USB ports are a big risk because a small flash drive can bring malware in or carry sensitive files out (Andrews et al., 2023, p. 772). I recommend blocking removable storage (the setting is in Layer 3) and having the consultant approve any USB drive that is needed for work.

These controls are cheap and simple, which matters because nobody at IOTBN works on security full time.

---

## Layer 2: User Access & Authentication

This layer controls who can sign in and what they can do after signing in. Every employee gets their own account, and nobody shares a login. That way one leaked password does not open everything.

- **Password policy.** NIST says a password used by itself should be at least 15 characters, but it can be shorter (8 or more) when MFA is also required (National Institute of Standards and Technology [NIST], 2025). Since IOTBN will use MFA, I recommend at least 12 characters, and 15 or more for any account that cannot use MFA. A passphrase (a few random words together) makes this easy. NIST also says not to force special-character rules or scheduled password changes. Instead, new passwords should be checked against lists of common and breached passwords, and a password only gets changed if there is a sign it was stolen (NIST, 2025). Strict rules usually lead to weak patterns like `"Summer2026!"` or passwords on sticky notes.
- **Multi-factor authentication (MFA).** With MFA, a password alone is not enough to sign in. I recommend the Microsoft Authenticator app for all Microsoft 365 logins, the VPN, and every admin account (CISA, n.d.). On the workstations, staff can sign in with Windows Hello using a PIN, fingerprint, or face (Andrews et al., 2023, p. 812). If a password gets phished, the attacker still cannot get in without the second factor.
- **Role separation.** Staff use standard (non-admin) accounts for daily work. A separate admin account is used only for installing software or changing settings, and only the owner and the consultant know it. This follows the principle of least privilege (Andrews et al., 2023, p. 773). If an employee clicks a bad link, the malware runs with limited rights and has a harder time installing itself or turning off security settings.
- **Account lifecycle.** When someone leaves the company, their account is disabled the same day. The owner should keep a short offboarding checklist: disable the account, remove MFA devices, and collect keys and equipment.

---

## Layer 3: Operating System Hardening

Hardening means setting up Windows 11 so it stays safe even when a user makes a mistake.

- **Windows Update.** Keep automatic updates on for all 15 workstations, with active hours set so restarts happen after work. Updates fix known security holes, and attackers look for computers that are behind on patches.
- **Antivirus and firewall.** In the Windows Security app, confirm that Microsoft Defender Antivirus real-time protection is on. Windows Defender Firewall should always stay on (Andrews et al., 2023, p. 796), and it should be on for all three profiles: domain, private, and public. The public profile matters because a laptop on coffee shop Wi-Fi uses it.
- **Group Policy / Local Security Policy settings.** Applying the same settings across every workstation—either through Local Group Policy on each PC or centrally with Microsoft Intune if IOTBN uses Microsoft 365 Business Premium—is safer than trusting each person to set up their own computer. These are the settings I recommend:

| Setting | Where to find it | Value | Why |
|---|---|---|---|
| Interactive logon: Machine inactivity limit | Security Settings > Local Policies > Security Options | 600 seconds (10 min) | Locks unattended screens in the open office |
| Account lockout threshold | Security Settings > Account Policies > Account Lockout Policy | 10 invalid attempts | Slows down password guessing |
| Minimum password length | Security Settings > Account Policies > Password Policy | 12 characters | Matches the policy in Layer 2 |
| All Removable Storage classes: Deny all access | Administrative Templates > System > Removable Storage Access | Enabled | Blocks the USB drives from Layer 1 |

- **Turn off what is not needed.** SMBv1 is an old file-sharing protocol with known security problems. Windows 11 does not install it by default (Microsoft, n.d.-b), so the consultant just needs to confirm it is still off and never turn it on for an old device. The same goes for features IOTBN does not use, like Remote Desktop on computers that do not need it.

---

## Layer 4: Application Security

Every program on a workstation is another way in for an attacker, so IOTBN should control what software can run. I recommend allow-listing with AppLocker, which is set up through Group Policy or Local Security Policy. Microsoft removed the old Windows edition check for AppLocker, so it now works on Windows 11 Pro (Microsoft, 2023).

- **Allow-listing vs. blocklisting.** A block list only stops programs already known to be bad, so anything new gets through. An allow list works the opposite way: only approved programs can run, and everything else is blocked. This fits IOTBN because a 15-person office uses a small set of software, like Microsoft 365, a web browser, a PDF reader, and maybe an accounting program. The consultant should create the default AppLocker rules first and run the policy in audit-only mode before enforcing it, so nothing staff need gets blocked by accident.
- **Least privilege.** Staff have standard accounts (Layer 2), so they cannot install software on their own. If someone needs a new program, they ask the owner, and the consultant installs it with the admin account. This also blocks most malware that tries to install itself.
- **Patching third-party apps.** Windows Update does not update most programs from other companies. Outdated software can have flaws that attackers use (CISA, n.d.), and browsers and PDF readers are common targets because they open files from the internet all day. My patching plan:
  - Leave automatic updates on in every app that has them, especially browsers.
  - Once a month, the consultant checks all 15 workstations for apps that are behind.
  - If a serious security fix comes out, install it that week instead of waiting for the monthly check.
  - Uninstall programs nobody uses, because unused software still needs patching.

---

## Layer 5: Network Protection

This layer protects the path between the workstations and the internet, which for IOTBN is mostly the router and the office Wi-Fi. Small office routers are often left on factory settings, which makes them easy targets. I recommend these router and Wi-Fi changes:

- Change the router's default admin username and password and store the new one where only the owner and consultant can get to it.
- Set the Wi-Fi to **WPA2/WPA3-Personal** with a long passphrase. Devices will use WPA3, and only older devices that cannot use it will fall back to WPA2 (Andrews et al., 2023, p. 932).
- Turn off **WPS**. It was made for easy setup, but attackers can use it to get on the Wi-Fi without the passphrase.
- Keep the router firmware updated and leave its built-in firewall on.
- **Guest network.** The textbook says the most secure choice is to not allow guest access at all (Andrews et al., 2023, p. 931), so I recommend keeping guest Wi-Fi turned off. If the owner decides visitors really need Wi-Fi, they should only use a separate guest network with its own name (SSID) and password. A guest network gives visitors the internet but keeps their devices away from things like shared drives and printers, and it should be turned off when nobody is using it (Andrews et al., 2023, p. 965). A separate VLAN adds even more separation if the router supports it.
- **Remote access.** The part-time consultant will probably need to connect from outside the office. This should go through a VPN with MFA, or a cloud-managed remote access tool the consultant already trusts. Remote Desktop (RDP) and file shares should never be open directly to the internet, because attackers scan for those ports all the time.
- **Sharing settings.** Network discovery and file sharing should be off for the public profile, and inside the office, only needed folders and printers should be shared. Legacy protocols like SMBv1 should also stay disabled (as noted in Layer 3), which makes it harder for an attacker on one computer to move across the network to others.

---

## Layer 6: Data Protection

A hard drive can fail, ransomware can get through, or someone can delete the wrong folder. This layer makes sure IOTBN can get its data back and that a lost computer does not turn into a data breach.

- **Backup strategy.** I recommend the **3-2-1 rule**: 3 copies of the data, on 2 types of storage, with 1 copy off-site (Andrews et al., 2023, p. 628). For IOTBN that looks like this:

| Copy | Where it lives | Schedule |
|---|---|---|
| 1. Working copy | The workstation | Used every day |
| 2. Cloud copy (off-site) | OneDrive and SharePoint in Microsoft 365, with version history | Syncs automatically while staff work |
| 3. Local backup | Encrypted external drive kept in the locked cabinet | Weekly, by the owner or consultant |

Version history lets IOTBN go back to an older copy of a file if it gets changed or encrypted by ransomware. The external drive should be unplugged after each backup, because ransomware can also encrypt a drive that stays connected.

- **Encryption.** Turn on BitLocker full-disk encryption on all 15 workstations. If a laptop is lost or stolen, the thief cannot read the files by pulling the drive and putting it in another computer. BitLocker needs Windows 11 Pro or higher (Microsoft, n.d.-a).
- **Recovery keys.** Each encrypted drive has a recovery key, and without it IOTBN could be locked out of its own data. If the workstations are joined to Microsoft Entra ID through Microsoft 365, the keys can be backed up there automatically (Microsoft, n.d.-a). They should never be on a sticky note or saved on the same computer.
- **Restore testing.** A backup that has never been tested cannot be trusted. Once a quarter, the consultant should restore a few files from the cloud copy and the external drive and make sure they open. Once a year, practice a bigger restore, like moving one employee's files onto a different computer.

---

## Layer 7: User Education

People are a big target because tricking a person is often easier than breaking a firewall. This is called social engineering, and the textbook recommends anti-phishing training so employees learn to recognize these tricks (Andrews et al., 2023, p. 777). CISA also lists phishing training as one of its basic steps for small businesses (CISA, n.d.). With no IT team, IOTBN's staff are often the first ones to notice a problem, so training them really matters.

- **Training topics:**
  - **Phishing and social engineering.** How to spot a fake email, text, or phone call (Andrews et al., 2023, p. 779): a sender address that does not match, urgent pressure, surprise attachments, and links that go somewhere other than what they show.
  - **Safe browsing.** Only download approved software, pay attention to browser warnings, and never type a work password into a page opened from an email link.
  - **Reporting.** Report anything suspicious to the owner right away, even after clicking. Nobody gets in trouble for reporting.
  - **Updates.** Why restarting for updates matters, so people stop clicking "remind me later."
- **Cadence.** Every new hire gets a short security session in their first week. Everyone gets a 20 to 30 minute refresher every quarter.
- **Connecting to the other layers.** Training also explains the *why* behind the other rules, like locking screens and avoiding personal USB drives (Layer 1), never sharing passwords or approving an unexpected MFA prompt (Layer 2), and asking before installing software (Layer 4). People follow rules better when they understand them.
- **Reinforcement.** A few times a year, the consultant can send a practice phishing email and use the results for coaching, not punishment. A monthly tip email and a one-page "what to do if something looks wrong" sheet at each desk keep the training fresh.

---

## Conclusion & Next Steps

No single layer can protect IOTBN by itself—a locked cabinet does not stop a phishing email, antivirus does not help when a laptop is stolen, and backups do not keep an attacker out. Because the seven layers work together, when one misses something, the next one can catch it. Putting these steps in place keeps IOTBN's new workstations secure and still easy for staff to use.

Since IOTBN has no in-house IT team, I recommend a quarterly security review with the part-time consultant to verify updates and backups, run a test restore, match user accounts against the current staff list, and review any phishing reports. Once a year, the owner and the consultant should also review and update the written policies as IOTBN adds new staff, devices, or software.

---

## Appendix A: Quick Checklist by Layer

| Layer | Main actions | Who | How often |
|---|---|---|---|
| 1. Physical Security | Lock up network gear, cable locks, privacy screens, visitor sign-in, no personal USB drives | Owner and all staff | Every day |
| 2. User Access & Authentication | 12+ character passwords, MFA, standard accounts, disable accounts when staff leave | Owner and consultant | Set up once, check quarterly |
| 3. OS Hardening | Automatic updates, Defender and firewall on, policy settings applied, SMBv1 off | Consultant | Set up once, check quarterly |
| 4. Application Security | AppLocker allow-list, no admin rights for staff, third-party app updates | Consultant | Monthly |
| 5. Network Protection | New router password, WPA3, WPS off, guest Wi-Fi off or kept separate, VPN for remote access | Consultant | Set up once, check quarterly |
| 6. Data Protection | 3-2-1 backups, BitLocker, recovery keys stored safely, restore test | Owner and consultant | Weekly backup, quarterly test |
| 7. User Education | Onboarding session, quarterly refresher, phishing practice, monthly tip | Owner and consultant | Quarterly |

---

## References

- Andrews, J., Shelton, J. D., & Pierce, N. (2023). *CompTIA A+ guide to information technology technical support* (11th ed.). Cengage Learning.
- Cybersecurity and Infrastructure Security Agency. (n.d.). *Secure your business.* https://www.cisa.gov/secure-your-business
- Microsoft. (n.d.-a). *BitLocker overview.* Microsoft Learn. https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/
- Microsoft. (n.d.-b). *SMBv1 is not installed by default in Windows.* Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/smbv1-not-installed-by-default-in-windows
- Microsoft. (2023). *KB5024351—Removal of Windows edition checks for AppLocker.* Microsoft Support. https://support.microsoft.com/en-us/topic/kb5024351-removal-of-windows-edition-checks-for-applocker-e3a763c9-6a3e-4d9c-8623-0ffe69046470
- National Institute of Standards and Technology. (2025). *Digital identity guidelines: Authentication and authenticator management* (NIST Special Publication 800-63B-4). U.S. Department of Commerce. https://pages.nist.gov/800-63-4/sp800-63b.html
