---
name: "zentao_plan_reader"
description: "Reads a ZenTao plan and all its contained stories by simulating login with provided credentials. Invoke when user needs to read a ZenTao plan and its stories."
---

# ZenTao Plan Reader

This skill reads a ZenTao plan and all its contained stories by simulating the login process with user-provided credentials.

## How to Use

1. User provides their ZenTao username and password
2. User provides the ZenTao plan link they want to access
3. The skill navigates to the ZenTao login page
4. The skill enters the provided credentials and logs in
5. The skill navigates to the provided plan link
6. The skill extracts all story links from the plan
7. For each story link, the skill invokes the zentao_reader skill to read the story content
8. The skill aggregates all story content into a single document
9. The skill returns the aggregated content to the user

## Example Usage

### Example 1: Basic Usage

```
User: "I need to read all stories in this ZenTao plan: https://tsintergy.chandao.com/productplan-view-3592.html. My username is 'user123' and password is 'pass456'."
Assistant: "I'll help you read the ZenTao plan and its stories. Let me use the ZenTao Plan Reader skill to access them."
```

### Example 2: Providing Credentials Separately

```
User: "Please help me read all stories in this ZenTao plan: https://tsintergy.chandao.com/productplan-view-3592.html"
Assistant: "To access the ZenTao plan, I need your ZenTao username and password."
User: "My username is 'testuser' and password is 'mypassword'"
Assistant: "Thank you. I'll use the ZenTao Plan Reader skill to retrieve all stories from the plan."
```

### Example 3: Requesting Specific Information from Plan

```
User: "Can you get all stories from this ZenTao plan and summarize them for me? The plan link is https://tsintergy.chandao.com/productplan-view-3592.html. My credentials are username: 'user123', password: 'pass456'"
Assistant: "I'll help you get all stories from the ZenTao plan and provide a summary. Let me use the ZenTao Plan Reader skill."
```

## Implementation Steps

1. Navigate to the ZenTao login page
2. Enter the username in the username field
3. Enter the password in the password field
4. Click the login button
5. Wait for the login to complete
6. Navigate to the provided ZenTao plan link
7. Extract all story links from the plan page
8. For each story link:
   a. Navigate to the story link
   b. Extract the content of the story
   c. Add the story content to the aggregated document
9. Return the aggregated document to the user

## Notes

- This skill requires the user to provide their ZenTao username and password
- The skill uses the integrated browser to simulate the login process
- The skill extracts all story links from the plan page
- The skill invokes the zentao_reader skill to read each story
- The skill aggregates all story content into a single document
- The skill does not store or save the user's credentials
