# Research Log

## 2026-09-28

I set up the project repository and created an issue and branch for dataset research. I downloaded the UCI PhiUSIIL dataset and checked its columns and labels. My count found 100,945 phishing links and 134,850 legitimate links. I decided to start with information from the URL itself so the eventual program can evaluate a link someone pastes in. Next, I will prepare the URL data and build a simple first model.

I also wrote and ran a script to inspect the URL data. It found no blank
URLs or labels, but 425 links were repeated; none had conflicting labels.
I decided to remove exact repeats before dividing the data into training
and test groups.

I removed exact repeated links and made a repeatable 80/20 split: 188,296 training links and 47,074 test links, with no link in both groups.