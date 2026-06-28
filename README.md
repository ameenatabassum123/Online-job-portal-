# Online Job Portal

A comprehensive role-based J2EE web application designed to connect Job Seekers and Job Providers (Recruiters) in a single interactive platform.

---

## 📖 About the Project

The **Online Job Portal** is a web-based application built to streamline the recruitment process. The system provides two main portal interfaces:
1. **Job Seeker Portal**: Allows job seekers to create detailed profiles (including educational background, work experience, and resume uploads), search for jobs, apply directly, and download study materials uploaded by recruiters.
2. **Job Provider Portal**: Enables recruiters/employers to post new job openings, manage active listings, review candidate profiles, download applicant resumes, and distribute study materials.

The application leverages dynamic AJAX dropdowns using jQuery for seamless country-state-city selections, handles secure logins, and features a security-question-based password recovery system.

---

## 🛠️ Tech Stack & Architecture

- **Backend**: Java (JDK 1.8+) using **JavaServer Pages (JSP)** and **Java Servlets**.
- **Database**: **Oracle Database (Express Edition/XE)** for data storage and relational management.
- **Web Server**: **Apache Tomcat 9.0** servlet container.
- **Frontend**: HTML5, CSS3, JavaScript, and **jQuery** (for dynamic client-side interactions).
- **Libraries**:
  - `ojdbc14.jar` (Oracle JDBC Connection Driver)
  - `commons-fileupload-1.2.1.jar` & `commons-io-1.2.jar` (Multipart file uploading)
  - `javax.mail-1.3.3.01.jar` (Email capabilities)
  - `json.jar` (JSON parsing)

---

## 🌟 Key Features

### 👤 Job Seeker Features
- **Account Registration & Login**: Role-based access control.
- **Profile Building**: Multi-step profile setup including:
  - Personal Details
  - Educational Background
  - Previous Work Experience
- **Resume Upload**: Upload resumes in standard document formats.
- **Job Applications**: View available jobs and apply to listings.
- **Prep Material Access**: Browse and download study materials shared by recruiters.

### 🏢 Job Provider (Recruiter) Features
- **Job Posting**: Form-based job posting defining titles, specifications, and requirements.
- **Manage Openings**: Edit and remove active job postings.
- **Applicant Tracking**: View list of candidates who applied to specific jobs.
- **Resume & Experience Inspection**: Inspect applicant details, download their uploaded resumes, and verify previous work experience.
- **Study Material Upload**: Share guides and preparation resources with job seekers.

---

## 🗄️ Database Schema

The database consists of **13 relational tables** imported from `jobportal.dmp`:
- `USERDETAILS`: Stores account info, usernames, hashes, and profile types.
- `USERTYPE`: Identifies role permissions (Job Seeker / Job Provider).
- `JOBDETAILS`: Details of job openings posted by recruiters.
- `APPLIEDJOBS`: Maps candidates to the jobs they have applied for.
- `RESUMEFILES`: Links job seekers to their uploaded resumes.
- `JOBEXPERIENCE`: Tracks candidate work history.
- `STUDYMATERIAL`: References shared learning materials.
- `EDUQUAL`: Details candidate educational qualifications.
- `FILES`: Handles generic file metadata.
- `COUNTRY`, `STATE`, `CITY`: Hierarchical tables powering the location selectors.
- `SECQUS`: Stores security questions for account recovery.

---

## 🚀 Setup & Local Execution

### 1. Database Setup (Oracle)
Create the database user `jp` and import the schema dump:
1. Log in to SQL*Plus as SYSDBA:
   ```bash
   sqlplus / as sysdba
   ```
2. Create the user and grant permissions:
   ```sql
   CREATE USER jp IDENTIFIED BY jp;
   GRANT CONNECT, RESOURCE, DBA TO jp;
   EXIT;
   ```
3. Import the `.dmp` file:
   ```bash
   imp jp/jp file="job portal/jobportal.dmp" full=y
   ```

### 2. Configure Database Credentials
Verify database settings in the configuration file:
* **File Location**: `WEB-INF/classes/Database.properties`
* **Default Settings**:
  ```properties
  driver=oracle.jdbc.driver.OracleDriver
  url=jdbc:oracle:thin:@localhost:1521:xe
  username=jp
  password=jp
  ```

### 3. Deploy and Run on Apache Tomcat
1. Deploy `online_jobportal.war` by copying it into Tomcat's `webapps/` folder.
2. Start the Tomcat server.
3. Access the portal locally at: `http://localhost:8080/online_jobportal/` (or your configured custom port).

---

## 🏷️ Suggested GitHub Tags / Topics

Adding topics to your GitHub repository improves searchability and categorization. You can add the following tags in your repository settings:

- `#java`
- `#jsp`
- `#servlets`
- `#j2ee`
- `#oracle-database`
- `#tomcat`
- `#job-portal`
- `#web-application`
- `#jdbc`
- `#student-project`
- `#recruitment-system`
- `#job-search`
- `#mvc`
