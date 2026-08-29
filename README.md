STUDENT WORKSHEET: SDLC, AGILE, DEVOPS & GIT FOUNDATIONS

Course Code / Subject: NTC_PC14  Software Engineering

Student Name: Kurt David A. Dela Cruz

Date: 29/8/26  Section: 3.5

GitHub Repository URL: https://github.com/kurt112211/sdlc-foundations-lab.git

PART 1: GITHUB ONBOARDING & SETUP VERIFICATION 

Part 1: GitHub Account Creation & Onboarding 
Objective: Set up a centralized remote repository environment for future CI/CD and GitFlow collaboration.
Account Registration 
Go to github.com and click Sign Up.
Enter your academic email address, create a strong password, and select a professional username (e.g., j-perminola).
Complete the verification puzzle and enter the launch code sent to your email.
Profile & Security Setup 
Set your display name to your full name and upload a profile picture.
Go to Settings > Password and authentication and enable Two-Factor Authentication (2FA) using an authenticator app or SMS.
Verification Task 
Click the + icon in the top right and select New repository.
Name the repository sdlc-foundations-lab, set visibility to Public, check Add a README file, and click Create repository.
Copy your public repository URL to submit alongside Part 2.

Task Checklist
[ ] Created GitHub account using academic email.
[ ] Enabled Two-Factor Authentication (2FA) in Settings.
[ ] Created public repository named sdlc-foundations-lab with a README.md.
[ ] Pasted public repository link in the header above.



PART 2: REAL-WORLD ENGINEERING SCENARIOS 
Scenario A: SDLC & Framework Selection

Context: A fintech company wants to release a new peer-to-peer payment feature. A government regulatory agency requires complete compliance auditing before release, but competitors are rapidly capturing market share.
Task:
Compare Waterfall vs. Agile (Scrum) for this launch using the criteria below:
Adaptability & Time-to-Market


Regulatory & Compliance Risk Handling


Choose a hybrid or primary framework (e.g., Scrum vs. Waterfall vs. Spiral). Explain your reasoning in 2–3 sentences.

Framework Comparison Table


Criteria
Waterfall 
Agile (Scrum) 
Adaptability & Time-to-Market


Very low flexibility once the stages start. Time to market is slow because the feature can only be launched after the entire product is developed and approved.
High adaptability to changing market trends. Time-to-market is fast for early iterations, allowing you to deliver features to users in small, rapid sprints.
Regulatory & Compliance Risk Handling


Great for compliance. Upfront documentation and subsequent sign-offs create a clear and predictable audit trail that regulators love.
It can be dangerous for heavy regulations if compliance is not integrated into every sprint, as frequent changes make it difficult to track ongoing audits.


2. Framework Recommendation & Justification:
Which primary or hybrid framework (e.g., Scrum, Waterfall, or Spiral) do you recommend for this fintech regulatory project? Explain your choice in 2–3 sentences.



Answer:

I recommend a Hybrid Framework (Water-Scrum-Fall). You would use Waterfall early to freeze regulatory, security, and audit requirements, then run Scrum during development to quickly build and outperform competitors, and finally use Waterfall for final compliance approval before release. This gives you the speed to capture market share without being shut down by regulators.





Scenario B: DevOps & CI/CD Pipeline Breakdown

Context: A team merges code, but the production app breaks during deployment because testing was done manually on individual laptops rather than in an automated pipeline.
Task:
Identify where the communication and process gap occurred between Dev and Ops.
Map out the automated CI/CD pipeline stages (Plan -> Code -> Build -> Test -> Release -> Deploy ->Operate -> Monitor) and state which stage would catch this bug before it reaches production.

1. Gap Analysis:
Identify where the communication and process breakdown occurred between Dev and Ops.
Answer:

The breakdown occurred at the transition between development and operations due to the lack of automated and standardized test environments. Developers relied on "works on my machine" testing on isolated laptops, while Ops deployed code directly without continuous integration testing in an environment that mirrored production.

2. Pipeline Stage Identification:
Fill in the missing stages of the continuous assembly line and circle/bold the stage that catches local testing bugs before production release:


Plan -> Code -> Build ->  Test  -> Release -> Deploy -> Operate -> Monitor



Scenario C: Git Lifecycle & Branching Strategy
1. Data Movement Command Mapping

Write the standard Git command used to transfer code between each environment:

Working Directory ->  Staging Area: git add
Staging Area -> Local Repository: git commit
Local Repository -> Remote Repository (GitHub): git push
Remote Repository -> Working Directory: git pull


2. GitFlow Collision Prevention:
Explain how utilizing Feature Branches and a Develop branch prevents two developers from overwriting each other's code on Main. ( 2 to 3 sentences)

Answer:

Feature branches isolate each developer's work in a separate space so that it doesn't directly touch the stable main branch. All new code first goes to the shared develop branch, where pull requests and automated tests check for conflicting changes before they're pushed to production. This ensures that developers can resolve code overlaps in dev, preventing anyone from accidentally deleting someone else's work in main.



FINAL SUBMISSION CHECKLIST
[ ] Part 1 checklist completely verified.
[ ] All scenario questions answered clearly.
[ ] Repository set to Public for grading access.


