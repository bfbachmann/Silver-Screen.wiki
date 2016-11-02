Meeting 02/11/2016
===================
- Keep track of what we are working on, what has been done:
  - Meeting minutes (start them)
  - Ditch Asana, use Github wiki and google docs for sprint hours
  - Keep track of sprint hours/progress
- Git
  - No pulling from other peoples branches -> only dev
  - make pull requests to merge into dev, people do code review before 
    confirming merge into dev
  - Travis
  - master for deployment code only
- Sentiment Analysis
  - do a quick review of the sentiment analysis code over the weekend
  - Rory will do a session next week to introduce the code and answer questions
  - move from there into other people improving and working on it
- Database
  - close
  - storing analysis and tweets still
  - currently caching, only pull tweets once (need to update)
  - Mandy working on storing historical tweet data
    - fixed sized arrays: how many tweets <- make new table instead
        - therefore: tweets table (tweets), movie table (ombd), score table
- Concern: Pulling new tweets every time, make sure that they aren't already in the database
- Concern: need to make an algorithm to determine the score and make sure that it
  isn't only based on one batch of tweets - weight old stuff compared to new stuff
- UI Mockups
  - do a couple mockups over weekend? 
  - Discuss next week
- Data Analysis
  - look into plotting

  TASKS - For Thursday
  -----
  - Demo: [everyone]
    - dev branch that is fully functional and complete -> Rory's or Peter's? 
      - clean up dev and make sure it works [Peter mostly]
      - everyone look over the request
    - show sentiment score on website
    - UI mockup draft(s)
    - list of what everyone has been working on
    - Update the sprint sheet
  - Put links to our documents on the github wiki [Liesl]