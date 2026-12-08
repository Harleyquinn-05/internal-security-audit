
# 05 – Compliance Assessment

## 1. Purpose

The purpose of this assessment is to identify relevant compliance requirements and understand how they relate to the organization's information security practices.

The fictional organization collects personal information from individuals in the European Union and accepts payment cards both online and in person.

Based on these activities, GDPR and PCI DSS are considered relevant to the assessment.

## 2. Applicable Requirements

| Regulation / Standard | Purpose | Why It Applies |
|---|---|---|
| GDPR | Protects personal data and privacy of individuals in the EU/EEA under its scope. | The organization collects personal information from people in the EU. |
| PCI DSS | Provides security requirements for payment card data. | The organization accepts or processes card payments. |

## 3. GDPR Assessment

### Overview

The General Data Protection Regulation (GDPR) is a data protection regulation that governs the processing of personal data within its scope.

It requires organizations to handle personal information responsibly and implement appropriate security measures.

### Key Areas to Review

| Requirement Area | Audit Check |
|---|---|
| Data Collection | Is personal data collected for a defined purpose? |
| Data Access | Is access to personal information restricted? |
| Data Protection | Are appropriate technical and organizational safeguards implemented? |
| Data Breach Response | Is there a documented procedure for handling personal data breaches? |
| Data Retention | Are data retention and deletion procedures established? |
| Employee Awareness | Are employees informed about data protection responsibilities? |

### Breach Notification

Under GDPR, qualifying personal data breaches generally require notification to the relevant supervisory authority within 72 hours of becoming aware of the breach, unless an exception applies.

### Recommended Actions

- Establish a data protection policy.
- Restrict access to personal information.
- Maintain procedures for reporting data breaches.
- Review data retention practices.
- Provide employee data protection awareness training.

## 4. PCI DSS Assessment

### Overview

The Payment Card Industry Data Security Standard (PCI DSS) provides security requirements for organizations that store, process, or transmit payment card data.

### Key Areas to Review

| Requirement Area | Audit Check |
|---|---|
| Network Security | Are systems handling payment data appropriately protected? |
| Access Control | Is access to cardholder data restricted? |
| Data Protection | Is sensitive payment information protected? |
| Monitoring | Are relevant systems and access activities monitored? |
| Security Testing | Are security weaknesses identified and addressed? |
| Security Policies | Are payment security policies documented? |

### Recommended Actions

- Restrict access to payment information.
- Protect cardholder data using appropriate security measures.
- Monitor systems involved in payment processing.
- Maintain security policies and procedures.
- Review applicable PCI DSS requirements.

## 5. Compliance Gap Assessment

| ID | Compliance Area | Identified Gap | Recommended Action | Priority |
|---|---|---|---|---|
| G-01 | GDPR | Data protection procedures need review. | Establish documented data protection procedures. | High |
| G-02 | GDPR | Breach notification procedures need verification. | Create a personal data breach response process. | High |
| G-03 | GDPR | Access to personal information needs review. | Apply appropriate access restrictions. | High |
| G-04 | PCI DSS | Payment data protection controls need review. | Assess payment data security controls against applicable PCI DSS requirements. | High |
| G-05 | PCI DSS | Payment system monitoring needs verification. | Review logging and monitoring procedures. | High |

## 6. Compliance Recommendations

The organization should:

1. Identify which regulations and standards apply to its activities.
2. Document relevant security policies and procedures.
3. Review access to personal and payment information.
4. Establish data breach response procedures.
5. Conduct periodic compliance assessments.
6. Track and resolve identified compliance gaps.

## 7. Conclusion

The assessment identified GDPR and PCI DSS as relevant compliance requirements for the fictional organization.

The organization should review its data protection and payment security practices and address the identified gaps.

## 8. Project Note

This is an educational compliance assessment, not a legal opinion or formal certification assessment. Applicability and compliance must be verified against the organization's actual operations and current requirements.
