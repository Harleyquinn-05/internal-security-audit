
# 03 – Risk Register

## 1. Purpose

A risk register is used to document, evaluate, prioritize, and track security risks that may affect an organization's assets, information, and business operations.

This risk register is prepared for a fictional organization as part of an internal security audit.

## 2. Risk Scoring Methodology

Each risk is evaluated using two factors:

- Likelihood: How likely is the risk to occur?
- Impact: How serious would the consequences be?

For this project, the following scoring scale is used:

| Score | Rating |
|---|---|
| 1 | Very Low |
| 2 | Low |
| 3 | Moderate |
| 4 | High |
| 5 | Very High |

**Risk Score = Likelihood × Impact**

| Risk Score | Priority |
|---|---|
| 1–5 | Low |
| 6–10 | Medium |
| 11–15 | High |
| 16–25 | Critical |

These ratings are illustrative and should be reviewed against the organization's actual risk appetite.

## 3. Identified Risks

| ID | Asset | Risk Description | Likelihood | Impact | Risk Score | Priority |
|---|---|---|---:|---:|---:|---|
| R-01 | Employee Accounts | Weak passwords may allow unauthorized access to company systems. | 4 | 4 | 16 | Critical |
| R-02 | Employee Devices | Inadequate asset management may result in lost or untracked devices. | 4 | 4 | 16 | Critical |
| R-03 | Internal Network | Lack of intrusion detection may delay identification of suspicious network activity. | 3 | 5 | 15 | High |
| R-04 | Customer Data | Inadequate protection of personal information may result in unauthorized disclosure. | 3 | 5 | 15 | High |
| R-05 | Payment Information | Insufficient protection of cardholder data may lead to a payment data security incident. | 3 | 5 | 15 | High |
| R-06 | Office Premises | Inadequate physical security may allow unauthorized access to equipment. | 3 | 4 | 12 | High |

## 4. Risk Analysis

### R-01: Weak Passwords
Weak password practices can increase the possibility of unauthorized account access.

**Recommended action:**
- Establish a strong password policy.
- Enforce multi-factor authentication where appropriate.
- Review account access regularly.

### R-02: Inadequate Asset Management
The organization may not have a complete record of employee devices and other IT assets.

**Recommended action:**
- Maintain an updated asset inventory.
- Assign ownership to each asset.
- Establish a process for reporting lost or stolen devices.

### R-03: Lack of Intrusion Detection
Without suitable monitoring, suspicious network activity may not be identified promptly.

**Recommended action:**
- Implement an Intrusion Detection System (IDS).
- Review security alerts.
- Establish an incident reporting procedure.

### R-04: Customer Data Exposure
Insufficient controls may expose customer and employee personal information.

**Recommended action:**
- Restrict access to sensitive information.
- Implement appropriate encryption.
- Review data protection procedures.

### R-05: Payment Information Exposure
Inadequate protection of payment information may create security and compliance risks.

**Recommended action:**
- Review payment data handling processes.
- Apply appropriate access restrictions.
- Assess applicable PCI DSS requirements.

### R-06: Physical Security Weaknesses
Unauthorized individuals may gain access to office equipment or restricted areas.

**Recommended action:**
- Install CCTV surveillance.
- Use physical locks and access restrictions.
- Review visitor access procedures.

## 5. Risk Prioritization

The following risks require the most immediate attention:

1. Weak password practices.
2. Inadequate asset management.
3. Lack of intrusion detection.
4. Protection of customer and payment information.

## 6. Risk Treatment Approach

The organization should prioritize reducing risks by implementing suitable administrative, technical, and physical security controls.

Risk owners should be assigned, and remediation progress should be reviewed regularly.

## 7. Conclusion

The assessment identified risks related to account security, asset management, network monitoring, data protection, and physical security.

Improving these areas can help strengthen the organization's security posture and reduce the likelihood and impact of security incidents.

## 8. Project Note

All company details, risk ratings, and scenarios in this document are fictional and created for educational purposes.
