## Basic Start
1. On the [github page](https://github.com/ElectricSpace25/dynamic-impressions-template) for this template, click "Use this template" in the top right to create your own copy of this repo.
2. Add your video files to `assets/stimuli`. To use a different location, change `VIDEO_PATH` in `config.js`.
3. Create your [video lists](https://github.com/ElectricSpace25/dynamic-impressions-template/wiki/Config-and-Video-Lists#video-lists) in `config.js`.
4. Choose your [config](https://github.com/ElectricSpace25/dynamic-impressions-template/wiki/Config-and-Video-Lists) options. This includes video shuffling options and study completion message/link.
5. Customize the instructions (and other trials as desired) in `content.js`. See the [[Creating Trials with SurveyJS]] page to learn how to easily do so.

For more customization options, see the [[Trials]] page.

## JS File Organization
- `main.js` - Trials, timelines
- `content.js` - SurveyJS JSONs
- `init.js` - jsPsych initialization, data saving, ending screen and redirection
- `config.js` - Config options and video lists
- `utils.js` - Video selection and randomization, disruption time parsing
- `disruptions.js` - Disruption times (can be safely deleted if not using disruptions)
- `custom-plugin-video-description.js` - Plugin for video trials where you can pause and enter words