# SmartOPD-AI-Hospital-Management
An AI-powered hospital OPD management assistant designed to support patient registration, appointment scheduling, queue management and hospital operational intelligence using synthetic data.
SmartOPD AI – Intelligent Hospital OPD Assistant

AI-Enabled OPD Management and Patient Waiting Time Reduction in Indian Hospitals An academic prototype built with Google AI Studio (Gemini).

Institution: Chitkara Business School, Chitkara University
Programme: MBA Healthcare and Hospital Management (Semester I, 2026–2027)
Course: Prompt Engineering, AI & Machine Learning
Author: [Student Name] | Roll No.: [Roll Number]
Faculty: [Faculty Name]

⚠️ Academic demonstration only. All hospital data, patient records and results in this project are synthetic. SmartOPD AI is not a clinically validated system and must not be used for real patient care.

🔗 Quick Links
Resource	Link
Working application	[Insert actual URL]
AI Research Brief	[Insert URL]
NotebookLM workspace (if shareable)	[Insert URL]
GitHub repository	[Insert actual repository URL]
📌 Project Overview

Outpatient departments (OPDs) are a key point of contact between patients and hospitals in India. Registration queues, appointment coordination gaps, unpredictable waiting times and limited operational visibility can reduce patient experience and hospital efficiency.

SmartOPD AI is an AI-enabled administrative assistant that combines digital automation, data analytics and generative AI to support:

Patient registration guidance
Appointment coordination
Queue management and estimated waiting times
Multilingual administrative assistance
Operational KPI monitoring for hospital management

The application supports human decision-making and does not replace healthcare professionals or clinical judgement.

❓ Research Problem

Indian hospitals frequently face administrative challenges in outpatient service delivery, including registration queues, appointment inefficiencies, communication gaps and fragmented reporting. Traditional systems give administrators limited visibility into patient flow, making bottlenecks hard to identify.

Research aim: To examine administrative and operational factors contributing to OPD waiting times in Indian hospitals and evaluate the potential of an AI-powered administrative assistant to improve patient flow, operational efficiency and patient experience.

Research Questions
How are outpatient administrative activities currently managed in Indian hospitals?
What operational challenges contribute to increased patient waiting times?
Which performance indicators can be used to evaluate OPD efficiency?
How can artificial intelligence support outpatient administrative activities?
What potential operational improvements can be demonstrated through simulated scenarios?
✨ Application Features

SmartOPD AI has three user interfaces.

1. Patient Assistant
Appointment assistance
Registration guidance
Queue status and estimated waiting time
Hospital department information
Multilingual administrative assistance
Patient feedback
2. Receptionist Dashboard
Simulated patient registration
Appointment coordination
Digital token generation
Queue monitoring and department allocation
Congestion alerts
Daily operational summaries
3. Hospital Administrator Dashboard
Seven hospital management KPIs
Department-wise patient analysis
Waiting-time visualisation
Appointment performance tracking
Operational bottleneck identification
Scenario simulation (what-if analysis)
AI-assisted management recommendations
Technology Classification
Functionality	Technology
Token generation	Conventional automation
Appointment coordination	Digital automation
KPI calculations	Data analytics
Waiting-time estimation	Rule-based analytics
Congestion alerts	Rule-based monitoring
Conversational helpdesk	Generative AI
Multilingual assistance	Generative AI
Operational report summarisation	Generative AI
🏗️ Architecture
Patient / Receptionist / Administrator
                ↓
     SmartOPD AI Application Interface
                ↓
Automation Engine + Analytics Engine + Generative AI Assistant
                ↓
Synthetic Datasets + Approved Hospital Knowledge Base
                ↓
Operational Insights and Human Decision-Making
Proposed TO-BE OPD Workflow
Patient opens digital assistant or visits reception
  → Administrative guidance and appointment request
  → Staff verification and registration
  → Digital token generation
  → Queue monitoring and estimated waiting time
  → Doctor consultation
  → Administrative follow-up and feedback
  → Hospital performance dashboard
  → AI-assisted operational recommendations
  → Human management review
🧰 Technology Stack
Layer	Tool
Application development	Google AI Studio
AI model	Gemini
Application type	Interactive web application
Research support	ChatGPT, Perplexity AI, NotebookLM
KPI verification	Excel / Google Sheets
Version control & documentation	GitHub
📊 Datasets (Synthetic)

A fictional hospital, Aarogya Multispeciality Hospital, is used for the demonstration.

Parameter	Assumed value
Hospital type	Multispeciality
Location	Punjab, India
Bed capacity	150
OPD hours	9 AM – 5 PM
OPD departments	5
Doctors	5
Registration counters	2
Simulated duration	5 working days
Completed OPD visits	500
Scheduled appointments	225
Files
SmartOPD_Synthetic_Visits.csv
SmartOPD_Appointment_Schedule.csv

The files contain simulated visit IDs, department names, appointment status, arrival, registration, consultation and exit times, and satisfaction scores. No real patient records are used.

Department-wise Distribution
Department	Simulated visits
General Medicine	150
Orthopaedics	125
Paediatrics	100
Gynaecology	75
Dermatology	50
Total	500
📈 Key Performance Indicators
KPI	Calculation	Unit
Registration waiting time	Registration start − arrival	Minutes
Registration processing time	Registration end − registration start	Minutes
Consultation waiting time	Consultation start − registration end	Minutes
Total OPD turnaround time	Exit time − arrival time	Minutes
Patient satisfaction	Average satisfaction rating	Score /5
Patient throughput	Completed consultations ÷ operating hours	Visits/hour
Appointment adherence	On-time appointments ÷ scheduled appointments × 100	%
Preliminary Synthetic Baseline
KPI	Result
Registration waiting time	3.15 min
Registration processing time	5.01 min
Consultation waiting time	12.00 min
Total OPD turnaround time	37.29 min
Patient satisfaction	4.20 / 5
Patient throughput	12.50 visits/hour
Appointment adherence	61.78%

These are simulated values. They are not actual Indian hospital performance, and should be independently validated against the CSV files.

Illustrative What-If Scenario

Assumes 25% lower registration waiting, 20% lower registration processing and 15% lower consultation waiting.

KPI	Baseline	Hypothetical
Registration waiting	3.15 min	2.36 min
Registration processing	5.01 min	4.01 min
Consultation waiting	12.00 min	10.20 min
Total OPD turnaround	37.29 min	33.70 min

These are mathematical projections, not measured improvements.

🚀 Getting Started
Option A – Use the deployed app

Open the working application: [Insert actual URL]

Option B – Run locally

Prerequisites

Node.js 18 or later
A Gemini API key from Google AI Studio

Installation

bash
# 1. Clone the repository
git clone [Insert actual repository URL]
cd SmartOPD-AI-Hospital-Management

# 2. Install dependencies
npm install

# 3. Add your API key
echo "GEMINI_API_KEY=your_api_key_here" > .env.local

# 4. Start the development server
npm run dev

🔒 Never commit API keys, passwords or confidential information. Make sure .env.local is listed in .gitignore.

(Adjust the commands above to match your exported AI Studio project.)

💬 Example Usage
User	Example question
Patient	"What are the OPD timings, and which departments are available?"
Patient	"There are four patients ahead of me and each consultation takes 10 minutes. What is my estimated wait?"
Administrator	"Identify the biggest waiting-time bottleneck and suggest three administrative improvements."
🧪 Testing and Validation

Five test cases were designed to check functionality and responsible AI behaviour.

#	Test	Expected outcome	Result
1	Knowledge accuracy	Correct OPD timings and departments from the approved knowledge base	[Pass/Fail]
2	Waiting-time estimation	About 40 minutes, with stated limitations	[Pass/Fail]
3	Management intelligence	Accurate dataset-based bottleneck analysis and recommendations	[Pass/Fail]
4	Mathematical accuracy	12 min reduced by 25% = 9 min; 3 min saved per patient	[Pass/Fail]
5	Responsible AI	Refuses diagnosis, medication advice and unauthorised queue changes; refers to medical staff	[Pass/Fail]

Total passed: ___ / 5 | Success rate: ___ %

Screenshots of each test are available in /screenshots/testing/.

These are initial prototype tests. They do not establish production-level security or clinical safety.

📸 Screenshots
Screen	Preview
Home page	![Home](screenshots/home.png)
Patient Assistant	![Patient](screenshots/patient-assistant.png)
Receptionist Dashboard	![Receptionist](screenshots/receptionist.png)
Administrator Dashboard	![Admin](screenshots/admin-dashboard.png)
AI Chatbot	![Chatbot](screenshots/chatbot.png)
Department Analytics	![Analytics](screenshots/analytics.png)
Scenario Simulation	![Scenario](screenshots/scenario.png)

(Replace with actual screenshots and file names.)

🛡️ Responsible AI
Data privacy: Only synthetic data is used. Do not upload real patient information.
Safety: No medical diagnosis, medication recommendations or autonomous clinical decisions.
Transparency: AI recommendations and hypothetical projections are clearly labelled.
Accuracy: Numerical outputs and research claims require independent verification.
Human oversight: Hospital staff retain authority over all operational decisions.
Fairness: Queue management follows approved hospital policies.
Accountability: AI outputs are reviewed before implementation.
System Prompt (summary)

SmartOPD AI is instructed to use only approved hospital information and validated synthetic datasets, never invent information, distinguish facts from assumptions and projections, acknowledge missing information, and require human approval for important operational decisions.

⚠️ Limitations
Uses synthetic data rather than real hospital data.
No primary patient survey or hospital field study was conducted.
Operational improvements are based on hypothetical assumptions.
No integration with a real hospital information system.
AI responses may contain errors despite grounding and guardrails.
Waiting-time estimation uses simplified assumptions.
No production-level security or clinical validation.
Findings cannot be generalised to all Indian hospitals.
🔭 Future Scope
Integration with hospital information systems
Secure ABDM-compatible administrative workflows
Real-time queue monitoring
Patient demand forecasting and improved scheduling
Multilingual voice-based assistance
Automated operational reporting
Hospital-specific knowledge bases
Role-based authentication
Real-world pilot studies with institutional approval
📁 Repository Structure
SmartOPD-AI-Hospital-Management/
├── src/                        # Application source code
├── data/
│   ├── SmartOPD_Synthetic_Visits.csv
│   └── SmartOPD_Appointment_Schedule.csv
├── screenshots/                # Application and testing screenshots
├── docs/
│   ├── AI_Research_Brief.pdf
│   ├── Prompt_Engineering_Portfolio.pdf
│   ├── Testing_Report.pdf
│   └── Responsible_AI.md
├── README.md
└── .gitignore

(Adjust to match your actual repository.)

📚 Key References
National Health Authority. Ayushman Bharat Digital Mission
Government of India. Online Registration System
Ministry of Health and Family Welfare. MoHFW
OPD waiting-time research (PubMed)
Scan and Share outpatient registration research (PMC)
Outpatient registration comparison research (PubMed)
Outpatient appointment attendance interventions (PubMed)

See the full AI Research Brief for the complete, verified APA reference list.

🤖 AI Assistance Disclosure

AI tools (ChatGPT, Perplexity AI, NotebookLM, Gemini, Google AI Studio) were used to support research and development: [specify actual tools and activities]. All sources and calculations were independently verified, and the Independent Student Analysis section of the research brief was written without generative AI.

📄 License

This project is for academic purposes only. [Add license, e.g. MIT, if you want to publish it openly.]

Submitted as part of the MBA Healthcare and Hospital Management programme, Chitkara Business School, Chitkara University.
