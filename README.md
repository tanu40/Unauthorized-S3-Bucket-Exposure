# ☁️ Unauthorized S3 Bucket Exposure - CTF Challenge

## 📋 Overview

**Unauthorized S3 Bucket Exposure** is an interactive, browser-based Capture The Flag (CTF) challenge designed for cybersecurity training. This challenge focuses on detecting and remediating cloud misconfigurations where Amazon S3 buckets are left publicly accessible. Participants analyze bucket ACLs, identify exposed data, review access logs, and implement proper security controls.

## 🎯 Learning Objectives

By completing this CTF, participants will learn:

- **Cloud Security Assessment**: Identify publicly accessible S3 buckets and their ACLs
- **Data Exposure Analysis**: List and categorize exposed objects in cloud storage
- **Access Log Analysis**: Review CloudTrail logs for unauthorized access patterns
- **Cloud Remediation**: Block public access, rotate credentials, and implement bucket policies
- **Security Hardening**: Enable proper bucket policies and default encryption

## 🛠️ Challenge Tasks (5 Total)

| Task | Description | Skill Focus |
|------|-------------|-------------|
| **Task 1** | Identify bucket ACL status (public) | Cloud Security |
| **Task 2** | List exposed object types (CSV files) | Data Discovery |
| **Task 3** | Remediation - block public access | Cloud Remediation |
| **Task 4** | Check access logs for unauthorized downloads (47) | Log Analysis |
| **Task 5** | Enable bucket policy for protection | Security Hardening |

## 🚀 Quick Start

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari)
- No server required - runs entirely in the browser
- No installation needed

### Access the Challenge
1. Open the HTML file directly in your browser
2. Enter your name
3. Use the password: `45_2026`
4. Complete all 5 tasks to capture the flag

### Hosting on GitHub Pages
1. Fork or clone this repository
2. Go to repository Settings > Pages
3. Select the branch (usually `main`) and save
4. Access via `https://your-username.github.io/repository-name`

## 🎮 How to Play

### Login
```
Password: 45_2026
Name: Enter any name (progress is saved locally)
```

### Game Features

- **Simulated S3 Console**: AWS S3 bucket interface showing objects and permissions
- **Pulsing ACL Badge**: Red animated "PUBLIC" badge indicating misconfiguration
- **Object Listing**: Table view of exposed CSV files with sizes and dates
- **CloudTrail Access Logs**: Unauthorized download records with source IPs
- **Remediation Guidance**: Step-by-step security hardening instructions
- **Answer Validation**: Immediate feedback on submitted answers
- **Progress Tracking**: Local storage saves your progress across sessions

### Completing Tasks
1. Read each task description carefully
2. Review the S3 console and object listings
3. Analyze the CloudTrail access logs
4. Type your answer in the input field
5. Click "Submit" to validate
6. Complete all 5 tasks to reveal the flag

## 🏆 Flag

```
FLAG{PUBLIC_S3_BUCKET}
```

The flag is revealed only after completing all 5 tasks successfully.

## 📊 Challenge Details

### S3 Bucket Configuration

```
📦 s3://finance-backup
├── ACL Status: 🔴 PUBLIC (Read access for everyone)
├── Objects: 5 CSV files
└── Total unauthorized downloads: 47
```

### Exposed Objects

```
Object Name              | Size    | Last Modified
-------------------------|---------|---------------
customers_2024.csv       | 2.3 MB  | 2024-03-15
transactions_Q1.csv      | 5.1 MB  | 2024-03-20
employee_salaries.csv    | 1.2 MB  | 2024-04-01
tax_records_2023.csv     | 8.7 MB  | 2024-04-05
credit_card_info.csv     | 0.5 MB  | 2024-04-10
```

### CloudTrail Access Logs (Unauthorized)

```
2024-04-10 03:15 | 45.33.32.156 | GET customers_2024.csv | 200
2024-04-10 03:16 | 45.33.32.156 | GET transactions_Q1.csv | 200
2024-04-10 03:18 | 45.33.32.156 | GET employee_salaries.csv | 200
2024-04-10 03:20 | 45.33.32.156 | GET tax_records_2023.csv | 200
2024-04-10 03:22 | 45.33.32.156 | GET credit_card_info.csv | 200
... (47 total downloads from IP 45.33.32.156)
```

## 🔍 Investigation Walkthrough

### Task 1: Identify Bucket ACL
The bucket ACL is **public**. This means:
- Anyone on the internet can list and download objects
- No authentication or authorization required
- The bucket is accessible via simple HTTP requests
- Data is exposed to unauthorized parties
- This is a critical security misconfiguration

### Task 2: List Exposed Objects
The exposed files are **CSV** (Comma-Separated Values) files. This is concerning because:
- CSV files are easily readable in any text editor or spreadsheet
- They contain structured data that can be immediately parsed
- The filenames indicate sensitive financial and personal data
- Files include customer information, transactions, salaries, and tax records
- The most sensitive file (credit_card_info.csv) was also exposed

### Task 3: Remediation Steps
The primary remediation is to **block public access**. This involves:
- Enable "Block all public access" setting on the S3 bucket
- Remove any public bucket policies or ACLs
- Rotate any exposed access keys
- Enable default encryption for data at rest
- Implement proper IAM policies for authorized access only

### Task 4: Check Access Logs
**47 unauthorized downloads** were detected from IP address 45.33.32.156. This indicates:
- The attacker systematically downloaded all exposed files
- Access occurred during off-hours (3:15 AM)
- All files were downloaded within 7 minutes
- The attacker had complete access to all sensitive data
- This is a confirmed data breach

### Task 5: Enable Protection
A **bucket policy** should be implemented to:
- Deny public access by default
- Allow only specific IAM roles and users
- Require secure transport (HTTPS)
- Enable server-side encryption
- Log all access attempts to CloudTrail
- Implement least privilege access principles

## 🎨 Visual Features

- **S3 Console Simulation**: Styled AWS S3 interface with header and object listing
- **Pulsing PUBLIC Badge**: Red animated badge indicating critical misconfiguration
- **Object Table**: Clean table display with file icons, sizes, and timestamps
- **Access Log Display**: Red-bordered log entries showing unauthorized downloads
- **Color-coded Severity**: Red for security issues, green for remediated states
- **Progress Indicators**: Visual completion status for each task
- **Glowing Flag Animation**: Celebratory golden flag reveal
- **Toast Notifications**: Non-intrusive success/error messages
- **Dark Theme**: Orange-accented UI for cloud security theme

## 💾 Data Storage

- **Progress**: Saved in browser's `localStorage`
- **Persistence**: Progress survives page refreshes
- **Privacy**: All data stays on the user's device
- **Reset**: Clear browser data to reset progress

## 🛡️ S3 Security Best Practices

### Immediate Actions After Exposure
1. **Block Public Access** immediately
2. **Rotate all access keys** associated with the bucket
3. **Review CloudTrail logs** for unauthorized access
4. **Notify affected parties** if sensitive data was exposed
5. **Document the incident** for compliance requirements

### Preventive Measures
- Enable S3 Block Public Access at account level
- Use AWS Config rules to detect public buckets
- Enable default encryption on all S3 buckets
- Implement bucket policies with explicit deny for public access
- Enable CloudTrail logging for all S3 operations
- Use IAM roles instead of access keys where possible
- Regular security audits of S3 bucket permissions
- Enable Macie for sensitive data discovery

### S3 Security Settings Hierarchy
```
Account Level
└── S3 Block Public Access (account-wide)
    └── Bucket Level
        ├── Block Public Access (bucket-specific)
        ├── Bucket Policy (resource-based permissions)
        ├── ACL (access control lists - legacy)
        └── Object Level
            ├── Object ACL (per-object permissions)
            └── Encryption (SSE-S3, SSE-KMS, CSE-KMS)
```

## 📁 File Structure

```
unauthorized-s3-bucket-exposure/
│
├── index.html          # Main CTF challenge file
├── README.md           # This documentation
└── (no other files required)
```

## 🔧 Technical Implementation

- **Pure Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **No Dependencies**: Zero external libraries
- **Responsive Design**: Works on desktop and mobile
- **Animations**: CSS keyframe animations for pulsing PUBLIC badge
- **Storage**: Browser localStorage API
- **Gamification**: Progress tracking, badge system, visual rewards
- **Console Simulation**: Styled S3 interface with object listings

## 📊 Data Breach Impact Assessment

### Exposed Data Categories
| Category | File | Sensitivity | Impact |
|----------|------|-------------|--------|
| PII | customers_2024.csv | High | Identity theft risk |
| Financial | transactions_Q1.csv | High | Financial fraud |
| HR Data | employee_salaries.csv | Critical | Privacy violation |
| Legal | tax_records_2023.csv | Critical | Regulatory fines |
| PCI | credit_card_info.csv | Critical | Payment card fraud |

### Regulatory Implications
- **GDPR**: Personal data breach notification required
- **PCI DSS**: Credit card data exposure must be reported
- **SOX**: Financial data exposure for public companies
- **HIPAA**: If healthcare-related data was exposed
- **CCPA**: California resident data exposure notification

## 🎓 Educational Use Cases

- **Cloud Security Training Programs**
- **SOC Analyst Onboarding**
- **DevSecOps Workshops**
- **Blue Team Exercises**
- **Incident Response Training**
- **Academic Courses** (Cloud Security, AWS Security)
- **Self-paced Learning**
- **Compliance Training**

## 🔄 Version History

- **v1.0** - Initial release
  - 5 tasks with validation
  - Simulated S3 console with object listing
  - CloudTrail access logs with 47 unauthorized downloads
  - Public ACL visualization with pulsing badge
  - Local storage progress tracking
  - Student login system

## 👥 Target Audience

- Security Operations Center (SOC) Analysts
- Cloud Security Engineers
- Incident Response Team Members
- DevSecOps Engineers
- Compliance Officers
- Cybersecurity Students
- IT Security Professionals
- AWS Administrators

---

**Happy Cloud Security Hunting! ☁️**
