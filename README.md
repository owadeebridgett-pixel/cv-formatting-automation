# CV Formatting Automation (n8n + Claude + Document Generation)

A demo workflow that combines a candidate's CV, interview notes and the job description into one consistently formatted candidate document, in minutes instead of by hand.

> **Note:** This is a demo built with fictional sample data and a generic template. The production version was built for a recruitment agency in the renewable energy sector, where it cut formatting time from about 30 minutes per CV to under 5 (over 80%), across their South African, UK and Namibian divisions.

![n8n workflow canvas](screenshots/workflow.png)

## The problem
Recruiters had to pull information from several places for every candidate: the CV, notes from the interview and the requirements in the job description. They then copied it all into a standard template by hand. It was slow, repetitive and inconsistent between divisions and regions.

## The solution
The workflow takes all three sources and consolidates them automatically into a single, consistently formatted document, so the team can review it instead of building it from scratch.

## How it works
1. **Inputs:** the candidate's CV, the interview notes and the job description.
2. **Extraction:** Claude reads the sources and pulls out the key details into structured data.
3. **Consolidation:** the information is combined and organised so the candidate's experience lines up with what the role needs.
4. **Mapping:** a Code node arranges the data into the fields the template expects.
5. **Document generation:** a document generation tool fills the template and produces the final formatted document.
6. **Output:** the finished document is ready for review before it goes to the client.

## Tools
n8n · Claude (Anthropic) · Document generation tool · JavaScript (Code node)

## What's in this repo
- `workflow.json`: the sanitised n8n workflow
- `sample-input/`: fictional CV, interview notes and job description
- `sample-output/`: example formatted result
- `screenshots/`: the workflow canvas

## Setup
1. Import `workflow.json` into n8n.
2. Add your own Anthropic and document generation credentials.
3. Upload your own template and update the template ID.
4. Run the workflow with the sample files.

## Result in production
Formatting time: **about 30 minutes to under 5 minutes (80%+ reduction)**, across multiple divisions.

## Want something similar?
I build workflows like this for SMEs. [Message me on LinkedIn](https://www.linkedin.com/in/antwiaa-bridgett-owadee-45b5b1253)
