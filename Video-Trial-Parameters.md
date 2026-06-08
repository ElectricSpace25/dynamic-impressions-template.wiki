## Parameters
These are all of the parameters for the video description plugin.

`video_path` is the only required parameter.

| Parameter | Default | Description |
| :-- | :-- | :-- |
| `video_path` | undefined | The full path to the video. |
| `video_name` | null | The name of the video to be saved in the data output. |
| `video_id` | null | The index of the video within its list (only relevant for Exclusive Index Mode). |
| `condition` | null | The condition associated with the video. |
| `instruction_text` | Enter one word at a time, using as many words as would be helpful. | Text displayed under the word list when the video is paused. |
| `default_notice_text` | Click on the video or press space to pause and make an entry. | Text displayed under the video when the video is playing. |
| `paused_notice_text` | You cannot unpause until you submit your list of words. | Text displayed under the video when the video is paused. |
| `too_early_notice_text` | Please wait slightly longer before pausing again. | Text displayed under the video when trying to pause before the pause cooldown has passed. |
| `repeat_word_notice_text` | You cannot add a word already in the list. | Text displayed under the word entry form upon entering a repeat word. |
| `final_impressions_text` | Please add any final words that you feel describe this person. You must include at least two. | Text displayed below the word list after the video ended. |
| `input_placeholder_text` | e.g. 'happy', 'trustworthy' | Gray text displayed inside the textbox when empty. Should provide examples of what to type. Cannot contain double quotes. |
| `pause_cooldown` | 2000 | Duration in milliseconds before the video can be paused again after resuming. |
| `break_start` | null | Time in seconds when the disruption starts. |
| `break_end` | null | Time in seconds when the disruption ends. |
| `demo` | false | If true, enable demo mode. |
| `demo_text` | <p>Before we start, let's do a practice trial</p><p>Please pause the video and practice entering words</p><p>The study will begin after this practice trial</p> | Text to display on the video when in demo mode. |
| `debug_logs` | false | If true, display prints useful for debugging. |
| `debug_quick` | false | If true, videos after 5 seconds. |

## Example
Here is an example of a video description trial with many parameters customized. Note that you will probably never need to do this, since many parameters can be left as their default. You can also change the default for each parameter in `custom-plugin-video-description.js`.

```js
const videoTrial = {
    type: jsPsychVideoDescription,
    video_path: jsPsych.timelineVariable("video_path"),
    video_name: jsPsych.timelineVariable("video_name"),
    video_id: jsPsych.timelineVariable("video_id"),
    condition: jsPsych.timelineVariable("condition"),
    instruction_text: "Enter one word at a time, using as many words as would be helpful.",
    default_notice_text: "Click on the video or press space to pause and make an entry.",
    paused_notice_text: "You cannot unpause until you submit your list of words.",
    too_early_notice_text: "Please wait slightly longer before pausing again.",
    repeat_word_notice_text: "You cannot add a word already in the list.",
    final_impressions_text: "Please add any final words that you feel describe this person. You must include at least two.",
    input_placeholder_text: "e.g. 'happy', 'trustworthy'",
    pause_cooldown: 2000,
    debug_logs: config.DEBUG_LOGS,
    debug_quick: config.DEBUG_QUICK,
};
```