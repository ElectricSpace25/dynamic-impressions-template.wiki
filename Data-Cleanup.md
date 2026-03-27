A Python cleanup script (`cleanup.py`) is included in this repository. It will read **ALL** CSV files in the `data` folder and create 4 files:

### words.csv
| subject_id | word | timestamp | response_state | video | video_id | condition |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | 
| mn3q7bp9pj73o6npr7 | happy | 26.862329 | during | v1.mp4 | 0 | control | 

### ratings.csv
| subject_id | trait | value | video | rt |
| :-- | :-- | :-- | :-- | :-- |
| mn3q7bp9pj73o6npr7 | warmth | 6 | v1.mp4 | 10940.0 |

### demographics.csv
| subject_id | age | gender | race | education | feedback |
| :-- | :-- | :-- | :-- | :-- | :-- |
| mn3q7bp9pj73o6npr7 | 22 | Female | White | Bachelor's Degree | Great study! |

### id_key.csv
| subject_id | prolific_id | start_time | end_time |
| :-- | :-- | :-- | :-- |
| mn3q7bp9pj73o6npr7 | 000 | 3/24/2026, 5:54:30 PM | 3/24/2026, 6:37:19 PM |