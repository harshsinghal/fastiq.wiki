# FastIQ - All in one GenAI playground


## Goal
The goal of FastIQ is to be a free and open-source product that can be deployed without a server (just drop the folder into Netlify), runs fully in the browser and lets people get started with GenAI for their tasks quickly. 

## Roadmap
All development will be done in the public Github repository.
https://github.com/harshsinghal/fastiq


### Version v1
Code Name: **Einstein**

1. Modularise the tasks and associated prompt templates. Separate out CSS and Javascript to separate files.

2. Add support to open PDF files and read its content into task specific prompts (E.g., resume assessment should allow reading a resume PDF to import its contents into the resume input text box). Maybe provide a tab to read PDF files and copy-paste. Use https://mozilla.github.io/pdf.js/ for this feature.

3. Properly parse markdown that is received from the LLM and convert to HTML for rendered. Use https://showdownjs.com/.

4. Create an easy UI interface to provide table schemas for text2SQL task. Create a tab where the user can provide the table name and add column name, description and column type by adding rows to the UI and providing details one by one. Store this information in browser localStorage. Let the user reference this in a text2SQL task. 

5. Create text2SQL task where the user is shown the names of the table they have provided in 4 above (multi-select check boxes). Once selected, the user need only to provide the business question. The prompt template will be filled with the business question and the table schemas for only those tables selected by the user.

6. Provide a tab to save API keys against the provider's name. In the main UI, let the user only choose the provider from a drop-down.

7. Set default models for each provider. In the UI hide the model selection dropbox and allow user to view if they click on "Settings".

8. Create a "critique" button for code tasks. Once the user has received the first result set, allow the user to hit "critique" to send back the prompt and response to the LLM for refinement.

9. Create an interface just like the table schema provider to allow the user to provide details of TOOLS. The user should provide the name of the TOOL, its description and a few examples of how to call it with parameters.

10. Create a task called text2Tim (for Tim "The Tool Man" Taylor) where the user can provide a prompt and select which tools the LLM will be told about. The user can select Tools from a multi-option check box UI.

### Version v2
Code Name: **Ramanujam**

1. Add support for image upload to run against models like GPT-4-Turbo (with Vision) or FireLLaVa (from fireworks.ai)

2. Integrate support for history using https://github.com/AlaSQL/alasql (data is stored in browser localStorage).







