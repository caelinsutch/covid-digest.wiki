Welcome to the COVID updates project!

# v0.0.1

[v0.0.1 Flowchart](https://drive.google.com/file/d/13IyiFujU79Wu-FsHdM4AWaEp2rkF-KJo/view?usp=sharing)

## Website
- React website
- Basic overview of project
- Form to signup to recieve updates - Firebase Auth via Phone Authentication

## Firebase Functions (Backend)
- Typescript
***Main Functions***
1. Firebase function that watches the phone numbers database for new users, then sends a welcome message to the users
2. Webhook to recieve messages for Twillio and process them. Mainly for an unsubscribe function
3. Chron Job 
  - Scrape top news articles on COVID for the day
  - Summarize articles
  - Parse and send articles out via SMS to all users [reference](https://www.twilio.com/blog/2017/12/send-bulk-sms-twilio-node-js.html)