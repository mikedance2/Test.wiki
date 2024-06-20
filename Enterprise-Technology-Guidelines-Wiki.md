Links:

[Engineering Best Practices, Guidance, and Standards ](https://dvagov.sharepoint.com/sites/OITEPMOVAEA/DevSecOps/SitePages/Home.aspx)

[CODE VA](https://code.va.gov/docs/default/component/developer-starter-guide)

[Digital Transformation Portal](https://dvagov.sharepoint.com/sites/oitdigitaltransformation)

[VA Platform Documentation](https://depo-platform-documentation.scrollhelp.site/)

[Technical Reference Model (TRM) ](https://trm.oit.va.gov/)

[VA Enterprise Architecture Repository (VEAR)](https://vaww.vear.ea.oit.va.gov/)

Communications:

#va-cto-aes-team (Slack)

[EA@va.gov](mailto:EA@va.gov) 

[MS Teams](https://dvagov.sharepoint.com/:f:/r/sites/TechnicalArchitectureWeeklyCoordination/Shared%20Documents/General/Enterprise%20Design%20Patterns?csf=1&web=1&e=Wg8QTj)

Automation Tool Interface (ATI) Design Pattern (SAMPLE)

https://confluence.devops.va.gov/display/VAExternal/Automation+Tool+Interface+%28ATI%29+Design+Pattern

1.	Scope
This Enterprise Design Pattern (EDP) represents the technical architecture standard for using an Automation Tool Interface (ATI) to address reoccurring software development and testing problems. This version reflects the latest guidance based on industry best practices as of Fiscal Year (FY) 2024.  
1.	Context and Problem
Product teams face numerous challenges finding ways to get test automation tools up and running in a repeatable way across product lines in Software Product Management (SPM). There is a need to have seamless access to tools enterprise-wide that can be used in different portfolios. Product line managers need to know where they can identify and select the appropriate tools depending on the business need. This includes access to tools that are provided by other groups such as the DevSecOps Tools Suite (DOTS).
2.	Solution 
Establish and maintain an enterprise capability for Software Testing Operations (QAOps) across the product lines. QAOps helps product lines implement and maintain automated software testing solutions, by incorporating an Automation Tool Interface (ATI) into their development activities.  The ATI combines free open-source software tools currently used by OIT, with a library of functions (APIs), to create a framework that adapts to range of testing requirements and solution platforms such as Web, VistA, Windows, Section 508, and application programming interface (API) applications.  QAOps provides training and support for this proven framework which is currently incorporated in multiple Continuous Integration/Continuous Delivery (CI/CD) pipeline solutions. 
3.	Technical Details
•	Highlights
–	Developed using Java / Eclipse or other integrated development environment (IDE).
–	Designed around a 3-tier architecture.
•	Automation Cores (Platform Independent Cores (Automation Tool Interface))
•	Page / Form Definitions / Interfaces (Application Specific)
•	Test Scripts / Suites (Application Specific)
–	Standardized coding practices, test data, and execution result logging
–	Jira Xray repositories house tests cases, scripts and execution results
–	Supports various test script writing tools; Junit, TestNG, Cucumber, and behavior-driven design (BDD)
•	Tools/Technologies
–	Java / Eclipse
–	Java JAX-RS and JAXB (Middle Tier / Web Services testing support) 
–	Java-A11y API (Section 508 scans)
–	Selenium (Automation Tool Interface; Web applications only)
–	WinAppDriver (Appium) (Automation Tool Interface; Windows applications only)
–	Java SSH3 Connection (VistA application)
–	Maven (Dependency Management)
–	GitHub Package Manager
–	JIRA Xray (Test Management /Reporting)
–	Test Persona Manager – Single Sign-on (SSO)
–	JMeter – performance testing
