When Exclusive Index Mode is set to `true` in `config.js`, the program ensures that a participant never sees more than one version of the same video.

Let's say you have a set of original videos and a set of "disrupted" versions.

```js
export const videoLists = [
    {
        condition: "control",
        selectionNum: 2,
        shuffle: true,
        videos: [
            "v1.mp4", // Index 0
            "v2.mp4", // Index 1
            "v3.mp4", // Index 2
            "v4.mp4"  // Index 3
        ]
    },
    {
        condition: "disrupted",
        selectionNum: 2,
        shuffle: true,
        videos: [
            "v1_disrupted.mp4", // Index 0
            "v2_disrupted.mp4", // Index 1
            "v3_disrupted.mp4", // Index 2
            "v4_disrupted.mp4"  // Index 3
        ]
    },
];
``` 

A standard random selection might pick both `v1.mp4` and `v1_disrupted.mp4`, showing the participant two versions of the same video.

Exclusive Index Mode treats the position (index) of a video as its unique ID. If the program selects `v1.mp4`, it automatically excludes index 0 for all other lists, making it impossible to pick `v1_disrupted.mp4`.

For Exclusive Index Mode to function properly, **all lists must be the same length and in the same order**. Every video must have a counterpart with the same index in every other list.