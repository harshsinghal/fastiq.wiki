# FastIQ - All in one GenAI playground


## Goal
The goal of FastIQ is to be a free and open-source product that can be deployed without a server, runs fully in the browser and lets people get started with GenAI for their tasks quickly. 

## Roadmap
All development will be done in the public Github repository.
https://github.com/harshsinghal/fastiq


### Version 1
Code Name: **Einstein**

1. Modularise the tasks and associated prompt templates. Separate out CSS and Javascript to separate files.

2. Add support to open PDF files and read its content into task specific prompts (E.g., resume assessment should allow reading a resume PDF to import its contents into the resume input text box). Maybe provide a tab to read PDF files and copy-paste. Use https://mozilla.github.io/pdf.js/ for this feature.

3. Properly parse markdown that is received from the LLM and convert to HTML for rendered. Use https://showdownjs.com/.

4. Create an easy UI interface to provide table schemas for text2SQL task. Create a tab where the user can provide the table name and add column name, description and column type by adding rows to the UI and providing details one by one. Store this information in browser localStorage. Let the user reference this in a text2SQL task. 

5. Create text2SQL task where the user is shown the names of the table they have provided in 4 above (multi-select check boxes). Once selected, the user need only to provide the business question. The prompt template will be filled with the business question and the table schemas for only those tables selected by the user.






