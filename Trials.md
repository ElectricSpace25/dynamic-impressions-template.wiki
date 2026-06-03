This page will describe every trial in the template and notable customization options. For more information on customizing SurveyJS trials, see the SurveyJS wiki page.

## Browser Check
Determines which browser the participant is using and saves it under the "browser" column of the final data CSV.

**Customization:** You can save additional features to data, including whether the participant is on mobile, the size of their browser window, what operating system they are using, and more. This can be customized in `main.js` under `const browserCheck` by changing the `features` list. Learn more [here](https://www.jspsych.org/v8/plugins/browser-check/).

## Check Safari
Checks if the participant is using Safari. If so, traps them on a page with the message "You cannot use Safari to participate in this study. Please re-open the study in Chrome or Firefox."

**Customization:** The exclusion message can be customized in `main.js` under `const safariWarning`.

## Preload Videos
Preloads the videos that the participant will see. The participant sees the message "Please wait while we load the study." alongside a loading bar. While not required, preloading prevents loading time during video trials and thus is highly recommended.

**Customization:** The loading message can be customized in `main.js` under `const preloadVideos`.

## Screener Trial (SurveyJS)
Asks the participant if they are fluent in English and has them complete an attention check question. If either question is failed, the study aborts without saving any data and redirects the participant to Prolific with a failure code.

**Customization:** The screener questions can be customized in `content.js` under `export const screenerContent`. The correct answers can be customized in `main.js` under `const screenerTrial`. The abort message and redirection link can be customized in `init.js` under `export const jsPsych`.

## Instructions Trial (SurveyJS)
Shows the participant multiple pages of instructions. By default, there are 4 pages of instructions on watching and describing videos, forming a final impression, and rating the individual on various traits. There are videos embedded into the instructions demonstrating how the trials work. You will likely want to re-record these videos (or remove them) so they reflect your customized study.

**Customization:** The instructions can be customized in `content.js` under `export const instructionsContent`. The instructional videos can be found in `assets/videos/instruct`.

## Audio Check Trial (SurveyJS)
Instructs the participant to listen to an audio recording and type the numbers heard. This is to ensure the participant has functioning audio. The participant will be told if they typed the number sequence incorrectly and cannot pass the trial until correct.

**Customization:** The instructions and correct answer (or anything else) can be customized in `content.js` under `export const audioCheckContent`. The audio recording can be found in `assets/audiocheck.wav`.

## Fullscreen
Instructs the participant to enter fullscreen mode by clicking the continue button. Note that this trial will not work when using Safari, which is why Safari users are excluded in a previous trial.

**Customization:** The message and button text can be customized in `main.js` under `const fullscreen`.

## Demo Trial
A demo version of the video description trial that allows the participant to practice pausing the video and entering words. The video starts un-paused and will loop infinitely until paused. Instructional text will be displayed over the video. After entering words and pressing submit, the demo trial will end.

**Customization:** The demo video file path and the text displayed over the video can be customized in `main.js` under `const demoTrial`. See the video trial section below for how to customize other text in the video description trial.

## Start Message Trial
Simply displays the message "Press continue to begin the experiment." with a continue button. Serves as a transition between the demo trial and the real trials.

**Customization:** The message and button text can be customized in `main.js` under `const startMessageTrial`.

***
## (Video Timeline)

The following 3 trials are repeated for every video the participant sees.

## Check Fullscreen
Checks if the participant is still in fullscreen mode. If not, prompts them to re-enter fullscreen by clicking the continue button.

**Customization:** The message and button text can be customized in `main.js` under `const reFullscreen`.

## Video Trial
Displays a video on the left and a form to enter words on the right. The video starts paused, with text prompting the participant to enter words. Only letters and hyphens (-) can be typed in the textbox. Pressing enter will add the typed word to the list, and clicking the "X" button next to a word will remove it from the list. If at least one word is in the list, the participant can press the submit button to submit the list of words and resume the video. The video can be paused again after a 2 second cooldown by pressing the spacebar or clicking the video. When the video ends, the video is removed and the participant must enter at least 2 more words to finish the trial.

**Customization:** All text and several other parameters can be customized. [See here for details.](https://github.com/ElectricSpace25/dynamic-impressions-template/wiki/Video-Trial-Parameters)

## Rating Trial (SurveyJS)
Instructs the participant to rate the person in the video on various traits using the provided sliders.

**Customization:** The traits can be customized in `content.js` under `const traits`. The range of the sliders can be customized in `content.js` under `const traitSliders`. Note that the sliders are dynamically built from the list of traits. If you prefer to create all the sliders with the SurveyJS survey builder, remove `const traits` and `const traitSliders` and set `export const ratingContent` to your JSON.

***

## Demographics Trial (SurveyJS)
Asks the participant for their age, gender, race, education level, and feedback.

**Customization:** The questions can be customized in `content.js` under `export const demographicsContent`.

## Completion Trial (SurveyJS)
This trial marks the study as complete, notifying the program to save the data and provide the participant with the completion code when redirecting them to Prolific. It also saves the Prolific ID, start time, and end time to data. The participant will see a simple thank you message and a button to complete the study.

**Customization:** The message and button text can be customized in `content.js` under `export const completionContent`. The redirection message can be customized in `init.js` under `export const jsPsych`. The completion (and failure) URL can be customized in `config.js` by changing COMPLETION_LINK (and FAILURE_LINK).