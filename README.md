# Certified OmniStudio Developer (Certified OmniStudio Developer) Free Sample Questions

Prepare for the **Certified OmniStudio Developer** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/salesforce/certified-omnistudio-developer/).*

## Sample Questions

### Question 1

A developer needs to configure a calculation procedure to calculate a subtotal using two different formulas depending on whether the input Boolean variable isCustomer is set to true or false.
How should a developer configure the calculation procedure to conditionally execute the correct formula?

- A) Use a single Calculation Step with an IF statement directly in the formula definition to reference the isCustomer variable and conditionally perform the appropriate calculation
- B) Use two separate Calculation Steps with the Conditional Step property selected; reference just the isCustomer variable in the Condition syntax (no comparison necessary)
- C) Use two separate Calculation Steps with the Conditional Step property selected; use the ISTRUE(isCustomer) and NOT(ISTRUE(isCustomer) functions in the Condition syntax
- D) Use two separate Calculation Steps with the Conditional Step property selected; compare the isCustomer variable directly to the literal true and false values in the Condition syntax

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Use two separate Calculation Steps with the Conditional Step property selected; compare the isCustomer variable directly to the literal true and false values in the Condition syntax**
</details>

---

### Question 2

A developer needs to retrieve data from an external system that stores policy data. The external system supports REST APIs to access and update the policies. Due to the volume of the policy data and peak hours of business, calls to the REST APIs sometimes take longer than expected to respond.
The developer creates an Integration Procedure to retrieve the policy data for use in an OmniScript.
Given the external system's known performance issues, which two configurations should be used to implement the call to the external system? (Choose two.)

- A) Check the Chain On Step checkbox on the HTTP Action in the Integration Procedure
- B) Set the Timeout property on the HTTP Action in the Integration Procedure
- C) Configure a Remote action with timeout settings of 120000
- D) Check the Chainable checkbox on the Integration Procedure Action in the OmniScript

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Check the Chain On Step checkbox on the HTTP Action in the Integration Procedure and D) Check the Chainable checkbox on the Integration Procedure Action in the OmniScript**
</details>

---

### Question 3

A developer is configuring a DataRaptor Load to save contact data. The developer needs to set the record type of the contact using DeveloperName.
Which two configuration actions should the developer take to set this up in the DataRaptor Load? (Choose two.)

- A) Check Is Lookup property when mapping the fields
- B) Add Link to RecordType object in the Contact Object with the Id field of RecordType object
- C) Select RecordType in the Lookup Object list, ID in the Lookup Field list, and DeveloperName in the Lookup Requested Field list
- D) Select RecordType in the Lookup Object list, DeveloperName in the Lookup field list, and ID in the Lookup Requested Field list

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Check Is Lookup property when mapping the fields and D) Select RecordType in the Lookup Object list, DeveloperName in the Lookup field list, and ID in the Lookup Requested Field list**
</details>

---

### Question 4

A developer creates an OmniScript to update billing information. After analyzing the different types of customer interactions that occur at the company, the developer determines updating billing information should be included in the majority of customer interactions.

What should the developer use to configure the action that invokes the OmniScript?

- A) OmniScript Action
- B) Custom Action
- C) Lightning Action

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Custom Action**
</details>

---

### Question 5

A developer needs to display read-only contact information in an OmniScript. The developer will format the information as a table, using merge codes to dynamically include first name, last name, street address, state, postal code, and country from the data JSON.
Which OmniScript element should the developer use to meet this requirement?

- A) Text Area
- B) Text Block
- C) Edit Block
- D) Rich Text Area

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Text Block**
</details>

---

### Question 6

A developer is building an OmniScript and needs to retrieve data from Salesforce and from an AWS Order Management system.
Which two OmniScript elements could retrieve this data? (Choose two.)

- A) Remote Action
- B) Navigate Action
- C) Response Action
- D) DataRaptor Extract Action

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Remote Action and D) DataRaptor Extract Action**
</details>

---

### Question 7

A developer is creating a FlexCard and needs to display additional information using a Flyout.
Which two types of components can the developer embed in the flyout? (Choose two.)

- A) DataRaptor
- B) An Integration Procedure
- C) An OmniScript
- D) child FlexCard

<details>
<summary>Click to reveal answer</summary>

**Answer: C) An OmniScript and D) child FlexCard**
</details>

---

### Question 8

Users receive an APEX CPU Limit Exceeded error when running an OmniScript in a Salesforce Community. The OmniScript includes an Integration Procedure that contains two DataRaptors.
Which two locations should the developer check to troubleshoot the issue? (Choose two.)

- A) Community logs
- B) DataRaptor configuration
- C) Action Debugger
- D) Script Configuration

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Community logs and C) Action Debugger**
</details>

---

### Question 9

A company wants to allow agents to send customers a quote for signature. The quote is a document created using a DocuSign template that has been prefilled with all of the quote details. The document will be emailed to one or more recipients for signature.
How should a developer configure this functionality in an OmniScript?

- A) DocuSign Envelope Action
- B) Email Action
- C) DocuSign Signature Action
- D) PDF Action

<details>
<summary>Click to reveal answer</summary>

**Answer: A) DocuSign Envelope Action**
</details>

---

### Question 10

A developer is configuring an Integration Procedure Action in an OmniScript. The OmniScript needs a JSON response from the Integration Procedure but does not need to wait for the response for the user to proceed.

Which feature should the developer enable?

- A) Invoke Mode Non-Blocking
- B) Invoke Mode Fire and Forget
- C) Toast Completion
- D) Use Future

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Invoke Mode Non-Blocking**
</details>

---

### Question 11

A developer is creating a FlexCard for a new Community page. The FlexCard will display case information along with actions to close the case and update the case, and it will be styled using the Community's theme.
What must the developer do to configure the FlexCard for deployment in a Community?

- A) Set the Deployment property in Card Configuration to "Community"
- B) Add the FlexCard's API name to the FlexCard Player component
- C) Configure the Component Visibility in the Custom Component
- D) Set the Target property in Publish Options to "CommunityPage"

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Set the Target property in Publish Options to "CommunityPage"**
</details>

---

### Question 12

A communications provider wants to enable their customers to troubleshoot mobile devices using a self-service portal. The developer builds an OmniScript to meet this requirement.
The OmniScript must retrieve device details stored in the Asset object and then call an external system to send troubleshooting commands via REST API to the device.
Which two OmniScript elements should the developer use to configure this functionality?

- A) SOQL Action
- B) HTTP Action
- C) REST API Action
- D) DataRaptor Extract Action
- E) Navigate Action

<details>
<summary>Click to reveal answer</summary>

**Answer: B) HTTP Action and D) DataRaptor Extract Action**
</details>

---

### Question 13

What OmniStudio tool pre-populates the data in a PDF used by an OmniScript?

- A) Data Raptor Extract
- B) Data Raptor Transform
- C) DataRaptor Load
- D) SOQL Query

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Data Raptor Transform**
</details>

---

### Question 14

A developer is building an OmniScript and needs to retrieve data from a single field in a Salesforce record.
Which OmniScript element does this?

- A) HTTP Action
- B) Lookup
- C) Select
- D) DataRaptor Post Action

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Lookup**
</details>

---

### Question 15

A developer creates a FlexCard with five state elements. Four of the states have a condition. To test the FlexCard, the developer previews it using sample data that causes two of the states to have true conditions.
In this scenario, how will the developer know which state will display?

- A) The first state with a true nested condition, regardless of sequence in the FlexCard canvas, will display
- B) The first state with true conditions sequenced closest to the top of the FlexCard canvas will display
- C) The first state with a true AND condition, regardless of sequence in the FlexCard canvas, will display
- D) The state sequenced first in the FlexCard canvas will display

<details>
<summary>Click to reveal answer</summary>

**Answer: B) The first state with true conditions sequenced closest to the top of the FlexCard canvas will display**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch Certified OmniStudio Developer Practice Simulator**](https://mockingowl.com/exams/salesforce/certified-omnistudio-developer/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full Certified OmniStudio Developer Exam**](https://mockingowl.com/exams/salesforce/certified-omnistudio-developer/)

---

*OmniStudio developer, Salesforce OmniStudio dev, OmniStudio development*
