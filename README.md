# 🔐 Task 6: Cryptographic Entropy & Password Resilience Analysis

## 📌 Project Overview
**Objective:** To evaluate password strength beyond basic complexity rules by analyzing cryptographic entropy, resistance to automated attacks, and the mathematical superiority of passphrases. 
**Tool Used:** PasswordMeter.com (Online Cryptographic Strength Checker).

## ⚙️ Methodology & Simulation
I generated multiple tiers of credentials to simulate how modern GPU hardware approaches password cracking. By analyzing these strings using the **PasswordMeter.com** algorithm, I evaluated the direct correlation between character length, complexity bonuses, and overall security resilience.

### 📊 PasswordMeter.com Evaluation Findings

| Tier | Example Credential | PasswordMeter Score | Vulnerability & Analysis |
| :--- | :--- | :--- | :--- |
| **Weak** | `Kanishka2026` | **27% (Weak)** | Highly vulnerable to Dictionary Attacks (pre-loaded lists of common names, words, and dates). |
| **Complex** | `K@n!shk#` | **80% (Strong)** | Gains points for symbols/mixed-case, but its short length keeps it vulnerable to modern Brute-Force Attacks. |
| **Passphrase** | `I study BCA at Christ University in Bangalore!` | **100% (Very Strong)** | Achieves maximum score. Mathematically resistant to current GPU hardware due to massive character space and length. |

*(Note: Real passwords used for personal accounts were not exposed during this simulation).*

## 💡 Core Innovation: Length > Complexity
A key finding from the PasswordMeter.com testing is that **Length exponentially defeats Complexity**. 
Adding a symbol to an 8-character password only slightly increases the mathematical combinations. However, extending a password to 15+ characters—even without special symbols—multiplies the brute-force search space into the trillions. 

Therefore, the modern cybersecurity standard is shifting away from short, randomized strings toward long, memorable **Passphrases** (e.g., full sentences with spaces).

## 🛡️ Security Best Practices
Based on the analysis, a robust credential policy must include the following layers:
1. **Adopt Passphrases:** Utilize strings of 15+ characters to render brute-force attacks mathematically impossible.
2. **Implement Multi-Factor Authentication (MFA):** Require a secondary piece of evidence (like an authenticator app token) to ensure that even if a password is breached, the account remains secure.
3. **Utilize Password Managers:** Leverage encrypted vaults to generate and store unique, high-entropy passwords for every individual service, eliminating the critical risk of credential reuse.

---
**Author:** Kanishka Reddy DA 
**Role:** Cyber Security Intern, Elevate Labs