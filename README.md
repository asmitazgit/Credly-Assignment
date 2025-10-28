# Credly-Assignment
LangGraph Certification Credit Points Agent
Goal
An intelligent agent built with LangGraph that processes calculates the credit point assigned to each certification where the certification URL is scraped through WebDriver component of Selenium
User Interaction
How Users Interact with the Agent

Step 1: Launch the Agent
Users can interact with the agent through below method:

Method : Python Script (Programmatic)

(python) from langgraph_cred_agent import run_agent

response = run_agent("your query here")

Step 1: Submit a Query
Users can ask following types of questions:

Query Type 1: Check Credit Points for a Specific Badge (Expired)

User: "How many credit points can I get for https://www.credly.com/badges/e192db17-f8c5-46aa-8f99-8a565223f1d6?"

Agent Response: "Sorry, your cert has expired. So you won't get any credit points. But otherwise you would have stood to obtain 5 credit points for your Hashicorp Terraform Cert"

Query Type 2: Check Credit Points for a Valid Badge

User: "What about https://www.credly.com/badges/90ee2ee9-f6cf-4d9b-8a52-f631d8644d58?"

Agent Response: "I see that this is Microsoft Azure Fundamentals cert. And it is still valid. So you can be granted 2.5 credit points for it."

Query Type 3: Query regarding Credit Points

User: "If I clear Microsoft Azure Fundamental cert how many points will I get?"

Agent Response: "You will get 2.5 credit points for that cert."

Step 3: View Results
The agent provides:-

Credit Points: Numerical value based on certification tier

Certification Name: Extracted from the badge or query

Validity Status: Whether the certification is currently valid

Reasoning: Clear explanation of the decision

Agent Specification Overview
Architecture Overview
System Components

image alt
