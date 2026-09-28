# Design

## First approach: URL text only (2026-09-28)

The program will take a website link pasted by a user and predict
whether it is phishing or legitimate.

I chose to start with information that can be found in the link itself.
The PhiUSIIL dataset also has information from the webpage, such as its
title and favicon. Using those columns would mean the program would
need to open each new website before making a prediction.

This is an initial design choice. I will test it with a simple model
and revise it if the results show a problem.