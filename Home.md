Welcome to the Dj HITMan wiki!

Goal: Solution to streamline turk-work.  Utilize the automation and open source tools to parse, format, and analyze the data and prep for human final review.  For HIT (Human Intelligence tasks) work items, the automation will efficiently do the work of processing and layout out the tasks and wait for human approval (read/approve/done).

Day 1 Plan: Learn turk flow and develop home-grown automation engine.  Investigate creating an 'Approval View' for human approval.  Collect BL of HITs. Focus on OCR and transcribing work items.

Week 1 Plan: Install and configure IDE.  Begin automation engine.  Create DTO for info in HITs.

TODOs:

# Stages of Dev
 * Register and gain approval with Amazon's turking service
 * Build account HIT/Acceptance rate
 * Eyeball and record trends and times of work items

# mTurk Trends
 * Monday 10/1
 * * ~ 650 total HITs 10:10AM
 * * Hot HITs: Transcribe and Audio captioning, scrape LinkedIn profile, Find URL for hotels, Collect data about a business

 * * ~ 599 total HITs 10:30AM
 * * Hot HITs: Market Surveys, Object segmentation, reformatting text 

# Automation Engine TODOs
 * Wait for window
 * Find item by text/label
 * Button Click (left/right/hold)
 * Sendkeys
 * Copypasta 

# Turk workflow 
 * Transcribe visual (receipts printouts etc) 
 * Find the Thing (ex. Find rental property address)
 * SEO and copy pasta tasks
 * Transcribe audio
 * Survey work

# Tech Needed (IDE/Scripts/OCR)
 * VS 2017 Free Edition
 * Tessaract/IronOCR? (TODO: 3rd party research)
 * Spellchecker for string validation
 * Audio to Text
 * Mobile VM (TODO)
 * Github Repo (Done)

# Extensibility and Mobile Access Research (for remote work)
 * More machines (virtual ideally)
 * Different types of HITs
 * Different turk client