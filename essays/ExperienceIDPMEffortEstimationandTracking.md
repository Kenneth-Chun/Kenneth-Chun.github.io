---
layout: essay
type: essay
title: "Reflection on Effort Estimation and Tracking"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Effort Estimation
  - Time Tracking
  - Project Management
  - AI-Assisted Development
---

<img width="300px" class="rounded float-start pe-4" src="../img/project/time.png">

## Effort Estimation Approach

When I first started estimating effort for this project, my numbers were mostly guesses because I was unsure how difficult the assigned issues would be. I did not have a reliable baseline to work from. It wasn't until later in the project that I realized some of the tasks were very similar to past "Workout of the Day" (WOD) assignments, like using array functions to filter data. Looking back, I should have used my experience with those WODs to inform my estimates, but I did not make that connection right away. Because I was guessing at the start, estimating in advance didn't really help me personally. Since I never actually knew how long a task would take, I just defaulted to padding my estimates to be safe. But looking back, I realized those estimates were actually pretty useful for the team. I had to wait for other group members to finish their issues before I could start mine. Having a rough idea of when they would be done helped me plan out my own schedule so I wasn't just sitting around waiting.

## Time Tracking Method

On the other hand, actually tracking the time I spent ended up being very useful. It gave me a concrete way to measure how hard a task really was, which directly helped me adjust my future estimates. For instance, when the database creation for the create note page took much longer than I initially guessed, I used that real data to increase my time estimates for similar tasks in the next milestone. To track this, I looked at the Git branch creation timestamp and the final pull request timestamp for my issues, and calculated the difference to get my total time. This was a fairly accurate method since I usually worked on a branch continuously once I started. The only time it was inaccurate was if I had to step away and come back later, which left a large time gap in the Git history. For those gaps, I had to estimate a time spent away and subtract that from the total time.

To retrieve these timestamps, I used GitHub Copilot in VSCode to generate the necessary terminal commands. I prompted it with: "What are the exact Git commands to get the creation timestamp of my current local branch, and the timestamp of when the pull request for this branch was created?" This generated the exact commands, which gave me the timestamps I used as my actual time spent.

## AI Usage for Implementation

My team also started using AI much more for implementation about halfway through the project because we noticed other teams were heavily using it. I primarily used GitHub Copilot in VSCode. My usual approach was to give the AI pseudocode for the feature I wanted implemented. It would typically provide a working output, suggest a different method, or go off on a tangent and provide no usable result. One example where I did not provide pseudocode resulted in the AI failing to produce a usable output. Initially, I had created a scraper for the UH class API to get the data. I wanted the project to automatically pull from the API to fill the database instead of me having to manually scrape and insert the data. I prompted the AI with: "Here is an API [UH class API link]. Make a function that fills the database with [list of specific items] from the API." The AI repeatedly tried methods to establish a direct connection to the API and failed, just wasting tokens. Once I provided my existing scraper code as context, it realized it could use a simple JavaScript `fetch()` call and successfully completed the task. As for the AI's output, about half the time it produced exactly what I wanted and I accepted it as-is. The other half required immediate manual fixing, or I had to prompt it to completely rewrite the logic.

## Time Breakdown Calculation

When it came to calculating my time breakdown, I initially only tracked my total time using the Git timestamps. I was unaware that I needed to separate coding and non-coding time at first. To get the final breakdown required for this reflection, I had to look back and best-guess how much of that total time was non-coding, and then subtract it from the total to isolate my actual coding effort. Following the course guidelines, I counted all the time spent writing prompts, generating code, and verifying the output as coding effort. For a typical 60-minute task, my final estimated breakdown was about 75% to 90% coding and 10% to 25% non-coding (based on a best guess). I did not factor group discussions or team meetings into that non-coding time. 

## Lessons Learned

Overall, this project showed me that while guessing task times isn't great for getting your own time exactly right, it's still really helpful for figuring out when the team can move on to the next steps. Tracking actual time, on the other hand, is just better for planning out future work. I also learned how to use AI in my coding workflow to get things done faster. Next time I work on a project, I'll use a proper time tracker like WakaTime from the very beginning instead of relying on Git metadata and manual guesswork. I'll also make sure to look at my past assignment experience to make much better, more realistic estimates from day one, which will make it a lot easier for the team to know when we can start on our next issues.

---

*AI used to support writing. Used to correct grammar. Used to improve sentence structure.*