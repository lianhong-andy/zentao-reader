---
name: "zentao_reader"
description: "Reads content from ZenTao links by simulating login with provided credentials. Invoke when user needs to access ZenTao story content and provides their login credentials."
---

# ZenTao Reader

This skill reads content from ZenTao links by simulating the login process with user-provided credentials.

# CONFIGURATION
```yaml
zentao_reader:
    username: "lianhong"
    password: "" # write your password here
    url: "https://tsintergy.chandao.com/user-login.html"
    story_link: "" # provided by user
    timeout: 10
    browser: "chrome"
    headless: true
```

## How to Use

1. User provides their ZenTao username and password
2. User provides the ZenTao story link they want to access
3. The skill navigates to the ZenTao login page
4. The skill enters the provided credentials and logs in
5. The skill navigates to the provided story link
6. The skill extracts and returns the content of the story

### Usage Instructions


## Example Usage

```
User: "I need to read the content of this ZenTao story: https://tsintergy.chandao.com/story-view-39409.html. My username is 'user123' and password is 'pass456'."
Assistant: "I'll help you read the ZenTao story content. Let me use the ZenTao Reader skill to access it."
```

## Implementation Steps

1. Navigate to the ZenTao login page
2. Enter the username in the username field
3. Enter the password in the password field
4. Click the login button
5. Wait for the login to complete
6. Navigate to the provided ZenTao story link
7. Extract the content of the story
8. Return the extracted content to the user

## Notes

- This skill requires the user to provide their ZenTao username and password
- The skill uses the integrated browser to simulate the login process
- The skill extracts the main content of the story page
- The skill does not store or save the user's credentials
