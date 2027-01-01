# Update My Employment Information

> **Module:** `ssi_hr_employee`\
> **Model:** `hr.employee`\
> **Extends:** ssi_hr — model `hr.employee`\
> **Menu:** Human Resource > My Employment Information\
> **Actor:** employee user\
> **Inline Actions:** `action_dummy_save` (Save)

## Pre-Condition

- **Record:** The user is linked to an employee record.
- **Access:** User is an internal user. The menu is not limited to a group.

## Flow

1. Open the **Human Resource > My Employment Information** menu. The form of the
   employee linked to the user opens directly, without a list.
2. Change the contact details as needed:
   - **Work Mobile**, **Work Phone**, **Work Email**: Enter the work contact details.
   - The photo and **Employee's Name** are shown but cannot be changed here.
3. On the **Private Information** tab, change the personal data as needed, for example
   the work permit, marital status, citizenship, and the number of children.
4. On the **Experiences** tab, add or change the academic, certification, and
   professional experience lines. Repeat the following as many times as needed.
   - Under **Academics**, click **Add a line** to open the line form, fill in the
     fields, then click **Save & Close**:
     - **Institution**: Select the school or university.
     - **Location**: Enter the location.
     - **Active**: Leave selected. Clear it to archive the line.
     - **Date Start** _(required)_: Select the start date.
     - **Expire**: Selected by default. Clear it if there is no end date.
     - **Date End** _(required if **Expire** is selected)_: Select the end date.
     - **Diploma Number**: Enter the diploma number.
     - **Education Level**: Select the education level.
     - **Field of Study**: Select the field of study.
     - **Latest GPA**: Enter the latest grade point average.
     - **Activities and associations**: Describe the activities and associations.
     - **Note**: Additional information, on the **Note** tab of the line form.
   - Under **Certifications**, click **Add a line** to open the line form, fill in the
     fields, then click **Save & Close**:
     - **Certification**: Enter the name of the certification.
     - **Certification Number**: Enter the certificate number.
     - **Issued By**: Select the certification authority.
     - **Location**: Enter the location.
     - **Active**: Leave selected. Clear it to archive the line.
     - **Date Start** _(required)_: Select the start date.
     - **Expire**: Selected by default. Clear it if there is no end date.
     - **Date End** _(required if **Expire** is selected)_: Select the end date.
     - **Note**: Additional information, on the **Note** tab of the line form.
   - Under **Professional Experiences**, click **Add a line** to open the line form,
     fill in the fields, then click **Save & Close**:
     - **Job Position**: Enter the job position.
     - **Job Level**: Enter the job level.
     - **Employer**: Select the employer.
     - **Location**: Enter the location.
     - **Active**: Leave selected. Clear it to archive the line.
     - **Date Start** _(required)_: Select the start date.
     - **Expire**: Selected by default. Clear it if there is no end date.
     - **Date End** _(required if **Expire** is selected)_: Select the end date.
     - **Note**: Additional information, on the **Note** tab of the line form.
5. On the **Languages** tab, add or change the language lines. Repeat the following as
   many times as needed.
   - Click **Add a line**, then fill in the new row:
     - **Language** _(required)_: Select the language.
     - **Reading** _(required)_: Select the reading rating.
     - **Writing** _(required)_: Select the writing rating.
     - **Speaking** _(required)_: Select the speaking rating.
     - **Listening** _(required)_: Select the listening rating.
6. Click **Save**. This is the **Save** button in the form header; it only stores the
   changes.

## Post-Condition

- The changes are stored on the employee record of the user.
- The **Job Description** tab shows the job descriptions of the job position of the
  employee. It is read only.
