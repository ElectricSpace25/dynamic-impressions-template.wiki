## Create your trial content
You can use this website to create a survey-like trial with an easy to use editor: https://surveyjs.io/create-free-survey. You can use multiple pages and can add any number of any type of question. You can find more customization options for each question on the right sidebar. Note that some some features, like those under the "Themes" and "Logic" tabs, are not supported by this template.

**Important:** Each question has a name. By default this will be something like "question1". You should change the name of each question to something descriptive because this how you will identify each question in the data CSV.

## Import your trial content
After finishing your trial, click on the "JSON Editor" tab to get the JSON code for your trial. Copy it all with the copy button in the top right.

In `content.js`, create a new variable for your trial content (or find the variable for an existing trial you want to replace). Paste your JSON code after the equals sign. Here is an example:

```js
export const exampleContent = {
  "pages": [
    {
      "name": "page1",
      "title": "Colors",
      "elements": [
        {
          "type": "text",
          "name": "question1",
          "title": "What is your favorite color?",
          "isRequired": true
        }
      ]
    }
  ]
}
```

## Create your trial

In `main.js`, create a new variable for your trial. It should look like this:

```js
const exampleTrial = {
    type: jsPsychSurvey,
    survey_json: content.exampleContent,
    data: { trial_name: "example" }
};
``` 
Make sure that after `survey_json: content.` you put the exact name of your trial content variable from the previous step. The text after `trial_name:` is what your trial will be called in the data CSV, which may be important for cleaning.

## Add the trial to the timeline

At the bottom of `main.js`, you will see a list of trials under `timeline.push`. Add the name of your trial variable to this list in the desired position. For example:

```js
timeline.push(
    someOtherTrial,
    exampleTrial, // <- we could add the new trial here
    yetAnotherTrial,
);
```
