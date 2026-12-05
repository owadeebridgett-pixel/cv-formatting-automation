# cv-formatting-automation
![n8n workflow canvas](screenshots/CV Generation image.png)

Demo n8n workflow that turns unformatted CVs into consistently formatted documents using Claude and document generation tool. Cut formatting from 30 to 5 minutes.
# CV Formatting Automation (n8n + Claude + Document generation tool)

A demo of a workflow that turns unformatted CVs into consistently formatted documents in minutes instead of by hand.

> **Note:** This is a demo version built with fictional sample data and a generic template. The production version was built for a recruitment agency in the renewable energy sector, where it cut formatting time from about 30 minutes per CV to under 5 (over 80%).

## The problem
Recruitment teams spend a large share of their day reformatting CVs into a standard template: copying details across, fixing layouts and checking nothing was missed. It's slow and repetitive and it gets inconsistent when several teams or regions do it differently.

## How it works
1. **Input:** a CV is received (PASTE: email attachment / upload / form/ CRM).
2. **Extraction:** Claude reads the CV and pulls out the key details into structured data.
3. **Mapping:** a Code node arranges that data into the fields the template expects.
4. **Document generation:** document generation tool fills the template and produces the final formatted CV.
5. **Output:** the finished document is (PASTE: emailed / saved to folder / returned/ stored on cloud storage/ CRM).

## Tools
n8n · Claude (Anthropic) · Carbone · JavaScript (Code node)

## What's in this repo
- `workflow.json`: the sanitised n8n workflow
- `sample-input/`: fictional candidate information 
- `sample-output/`: example formatted results
- `screenshots/`: the workflow canvas

## Setup
1. Import `workflow.json` into n8n.
2. Add your own Anthropic and Carbone credentials.
3. Upload your own template and update the template ID as well as code node.
4. Run the workflow with a sample CV.

## Result in production
Formatting time: **~30 min → under 5 min (80%+ reduction)**, across multiple divisions.

## Want something similar?
I build workflows like this for SMEs. [Message me on LinkedIn](https://www.linkedin.com/in/antwiaa-bridgett-owadee-45b5b1253).
