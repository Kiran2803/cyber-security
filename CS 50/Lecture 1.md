# CS50 Introduction to Cybersecurity --- Week 0 Notes

## Securing Accounts


## 1. What Is Cybersecurity?

Cybersecurity is the practice of protecting computers, networks,
systems, applications, and data from unauthorized access, attacks,
damage, or theft.

**Example:** Protecting an online banking account from hackers.

Why cybersecurity is important: - Protects sensitive information. -
Prevents financial loss. - Maintains privacy. - Protects business
operations. - Builds customer trust.

## 2. Common Cybersecurity Threats

A threat is anything that can potentially cause harm to an information
system.

### Phishing

Phishing is a social engineering attack in which attackers send fake
emails, messages, or websites to trick people into revealing sensitive
information.

**Example:** An email claims your bank account will be blocked and asks
you to click a link and enter your password.

**Prevention:** - Verify the sender. - Avoid suspicious links and
attachments. - Use multi-factor authentication (MFA). - Report
suspicious messages.

### Social Engineering

Social engineering is the manipulation of people into sharing
confidential information or performing unsafe actions.

**Example:** Someone calls an employee pretending to be IT support and
asks for their login credentials.

### Malware

Malware is malicious software designed to damage, disrupt, or gain
unauthorized access to systems.

  Type         Meaning
  ------------ -----------------------------------------------------
  Virus        Attaches itself to files and spreads when executed.
  Worm         Spreads automatically across systems.
  Trojan       Disguises itself as legitimate software.
  Spyware      Secretly collects user information.
  Keylogger    Records keyboard inputs.
  Ransomware   Locks or encrypts data and demands payment.

### Man-in-the-Middle (MitM) Attack

An attacker secretly intercepts communication between two parties.

**Example:** An attacker intercepts communication between a user and a
website over an insecure network.

**Prevention:** Use HTTPS, secure networks, and appropriate encryption.

### SIM Swapping

SIM swapping is an attack in which criminals fraudulently transfer a
victim's mobile number to another SIM card.

**Why it is dangerous:** Attackers may receive OTPs and attempt to
access online accounts.

### Credential Stuffing

Attackers use previously leaked usernames and passwords to attempt
logins on other websites.

**Example:** A password leaked from one website is used to try accessing
the victim's email account.

**Prevention:** Use unique passwords for every account and enable MFA.

### Spoofing

Spoofing means pretending to be a trusted person, device, or source.

Examples: - Email spoofing. - IP spoofing. - Website spoofing.

### Insider Threat

An insider threat comes from someone within an organization who has
legitimate access to its systems.

Examples: - An employee stealing confidential data. - An employee
accidentally sharing sensitive information. - An employee misusing
access privileges.

## 3. CIA Triad

The CIA Triad is one of the most important concepts in cybersecurity.

### Confidentiality

Only authorized people can access information.

**Example:** Only authorized employees can view salary records.

### Integrity

Information remains accurate and is not improperly modified.

**Example:** No unauthorized person can change employee salary details.

### Availability

Information and systems are accessible when needed.

**Example:** Employees can access the payroll system when required.

## 4. Authentication and Authorization

These two concepts are important for access control.

**Authentication** verifies who you are.

Example: Entering your username and password.

**Authorization** determines what you are allowed to access or do.

Example: An employee can view files but cannot delete them.

Remember: - Authentication = Who are you? - Authorization = What can you
do?

### Authentication Methods

1.  Passwords
2.  One-time passwords (OTPs)
3.  Biometrics
4.  Security keys
5.  Multi-Factor Authentication (MFA)

### Multi-Factor Authentication (MFA)

MFA requires two or more different authentication factors.

Common factor categories: - **Something you know:** Password or PIN. -
**Something you have:** Phone or security key. - **Something you are:**
Fingerprint or face recognition.

Using two passwords is not MFA because both are the same type of factor.

## 5. Password Security

Weak passwords create security risks.

**Good password practices:** - Use long, unique passwords. - Never reuse
passwords across accounts. - Use a password manager. - Enable MFA. -
Never share passwords.

### Password Manager

A password manager securely stores and manages passwords. It helps users
create and maintain unique passwords for different accounts.

### Single Sign-On (SSO)

SSO allows users to access multiple applications using one
authentication process.

**Example:** Using one company account to access email, HR software, and
internal applications.

SSO can make access easier to manage, but the central account must be
strongly protected.

### Passkeys

Passkeys are passwordless authentication credentials based on public-key
cryptography. They are commonly unlocked using a fingerprint, face
recognition, or device PIN.

Passkeys help reduce risks associated with stolen or reused passwords.

## 6. Common Account Security Attacks

  -----------------------------------------------------------------------
  Attack                              Explanation
  ----------------------------------- -----------------------------------
  Brute Force Attack                  Trying many password combinations
                                      until one works.

  Dictionary Attack                   Trying passwords from a list of
                                      common words and passwords.

  Keylogging                          Recording keystrokes to capture
                                      passwords and other information.

  Credential Stuffing                 Using leaked username-password
                                      combinations on other websites.

  Password Spraying                   Trying a few common passwords
                                      against many accounts.

  SIM Swapping                        Taking control of someone's mobile
                                      number through a fraudulent SIM
                                      transfer.
  -----------------------------------------------------------------------

**Important distinctions:** - **Brute force:** Many password
combinations are tried against an account. - **Password spraying:** A
few common passwords are tried against many accounts. - **Credential
stuffing:** Previously stolen username-password combinations are reused.

## 7. Security Controls for Protecting Accounts

Organizations use security controls to reduce the risk of unauthorized
access.

  -----------------------------------------------------------------------
  Security control                    Purpose
  ----------------------------------- -----------------------------------
  MFA                                 Adds another layer of
                                      authentication.

  Strong password policy              Reduces weak-password risks.

  Account lockout or throttling       Limits repeated failed login
                                      attempts.

  Access control                      Restricts access based on
                                      authorization.

  Password manager                    Helps users maintain unique
                                      passwords.

  Login monitoring                    Helps detect suspicious login
                                      activity.

  Security awareness training         Educates employees about phishing
                                      and other attacks.
  -----------------------------------------------------------------------

## 8. Vulnerability, Threat, and Risk

These three terms are especially important for GRC.

  -----------------------------------------------------------------------
  Term                    Meaning                 Example
  ----------------------- ----------------------- -----------------------
  Threat                  Something that can      Cybercriminal
                          cause harm              

  Vulnerability           A weakness that can be  Password-only
                          exploited               authentication

  Risk                    Potential loss when a   Unauthorized account
                          threat exploits a       access
                          vulnerability           
  -----------------------------------------------------------------------

### GRC Example

An organization does not enforce MFA.

-   **Asset:** Employee email account.
-   **Threat:** Cybercriminal.
-   **Vulnerability:** Password-only authentication.
-   **Risk:** Unauthorized access to company information.
-   **Control:** Enforce MFA.

## 9. GRC Analyst Perspective

Cybersecurity knowledge helps GRC analysts identify risks and evaluate
whether security controls are working.

For example, an organization has a password policy requiring strong
passwords, but employees reuse passwords across different websites.

A GRC analyst may:

1.  Identify password reuse as a security risk.
2.  Review the organization's password policy.
3.  Check whether MFA is implemented.
4.  Review access and authentication evidence.
5.  Identify control gaps.
6.  Recommend corrective actions.
7.  Follow up to verify implementation.

**Remember:** Having a security policy does not automatically mean the
organization is secure. Controls must be implemented and effective.

## 10. Quick Revision

  -----------------------------------------------------------------------
  Concept                             Key point
  ----------------------------------- -----------------------------------
  Phishing                            Fake communication designed to
                                      trick users.

  Social engineering                  Manipulating people to disclose
                                      information or take unsafe actions.

  Malware                             Malicious software.

  Ransomware                          Malware that blocks or encrypts
                                      access to data.

  MitM                                Secretly intercepting
                                      communication.

  SIM swapping                        Fraudulently transferring a
                                      victim's phone number to another
                                      SIM.

  Credential stuffing                 Reusing leaked credentials on other
                                      services.

  Spoofing                            Pretending to be a trusted source.

  Insider threat                      Risk arising from someone with
                                      legitimate internal access.

  CIA Triad                           Confidentiality, Integrity,
                                      Availability.

  Authentication                      Verifying identity.

  Authorization                       Determining permitted access.

  MFA                                 Using two or more different
                                      authentication factors.

  SSO                                 One authentication process for
                                      multiple applications.

  Passkey                             Passwordless credential using
                                      public-key cryptography.

  Vulnerability                       A weakness that can be exploited.

  Threat                              Something capable of causing harm.

  Risk                                Potential impact if a threat
                                      exploits a vulnerability.
  -----------------------------------------------------------------------

## 11. GRC Interview Questions



1.  What is the difference between authentication and authorization?
2.  What is the CIA Triad? Give one example of each principle.
3.  What is phishing, and how can an organization reduce phishing risk?
4.  What is the difference between brute force and credential stuffing?
5.  What is MFA, and why is it important?
6.  What is the difference between a threat and a vulnerability?
7.  What is an insider threat?
8.  What is SSO?
9.  What are passkeys?
10. Why is having a password policy alone not enough to secure accounts?

------------------------------------------------------------------------


