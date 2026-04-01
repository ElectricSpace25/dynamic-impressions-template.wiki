## Config Options
`VIDEO_PATH`: The base path where your videos are stored

`SHUFFLE_ALL`: When true, shuffles the order of order of all v. This will override the shuffle option for individual lists and makes SHUFFLE_LIST_ORDER

`SHUFFLE_LIST_ORDER`: Shuffles the order of the video lists (NOT the order of the videos within the lists)

`EXCLUSIVE_INDEX_MODE`: When enabled, ensures that if a participant sees a video from List A, they won't see the corresponding version at the same index in List B (or any other list). See [[Exclusive Index Mode]] for more information.

`COMPLETION_MESSAGE`: Message shown to participants before redirection upon successful completion of the study

`COMPLETION_LINK`: Link participants are redirected to 2 seconds after seeing the completion message

`FAILURE_MESSAGE`: Message shown to participants before redirection upon early termination of the study

`FAILURE_LINK`: Link participants are redirected to 2 seconds after seeing the failure message

`DEBUG_LOGS`: When enabled, logs debug messages to the console, which can be seen in the browser using inspect element. Disable this before officially running your study.

`DEBUG_SAVE`: When enabled, saves data to your downloads folder instead of to a server and does not redirect. Useful for local testing. Disable this before officially running your study.

## Video Lists
A video list looks like this:

```js
{
    condition: "control",
    selectionNum: 2,
    shuffle: true,
    videos: [
        "video1.mp4",
        "video2.mp4",
        "video3.mp4"
    ]
}
```
`condition`: Every list must have a unique condition name. This name will be saved in the data CSV.

`selectionNum`: How many videos will be selected from this list. Cannot be higher than the number of videos in the list.

`shuffle`: Whether the list will be shuffled before videos are selected. If false, the videos will be selected in order. If the SHUFFLE_ALL config option is enabled, the list will be shuffled regardless.

`videos`: The file names of the videos in this list. `VIDEO_PATH` will be used as a starting point. So if `VIDEO_PATH` is "assets/videos/stimuli" and your video is at "assets/videos/stimuli/control/video1.mp4", then you must put "control/video1mp4" in the list.

You can add as many video lists as you want. Remember to separate them with a comma. Here is an example of two video lists:

```js
export const videoLists = [
    {
        condition: "control",
        selectionNum: 2,
        shuffle: false,
        videos: [
            "video1.mp4",
            "video2.mp4",
            "video3.mp4"
        ]
    },
    {
        condition: "example", 
        selectionNum: 2,
        shuffle: false,
        videos: [
            "video4.mp4",
            "video5.mp4",
            "video6.mp4"
        ]
    }
];
```

## Video Selection Process

Video selection and shuffling is done in `utils.js`. If you enable `DEBUG_LOGS`, you can see logs regarding the selection process in the console.

For each video list in `config.js`, these steps are repeated:
1. The list is shuffled if its `shuffle` parameter is enabled or if SHUFFLE_ALL is enabled.
2. If EXCLUSIVE_INDEX_MODE is enabled, any videos with indices that have already been chosen in previous lists are removed.
3. A number of videos are chosen according to the video list's `selectionNum` parameter. These are chosen from the beginning of the shuffled or unshuffled list.
4. The list of chosen videos is added to a final video list.

After going through every list, one of three things occur:
- If SHUFFLE_ALL is enabled, the final list is flattened (Instead of [[A, B], [C, D]], it becomes [A, B, C, D]) and shuffled
- Otherwise, if SHUFFLE_LIST_ORDER is enabled, the final list is shuffled BEFORE flattening. This shuffles the order of the lists while maintaining the order of the contents of each list.
- Otherwise, the final list is just flattened.