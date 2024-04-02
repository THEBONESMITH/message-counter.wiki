# ChatGPT Message Counter Extension Wiki

Welcome to the official wiki for the ChatGPT Message Counter Extension for Safari. This tool is designed to help you monitor your ChatGPT usage by tracking your message count, providing a straightforward way to understand when you might reach the message cap.

## Features

### Command-Enter Shortcut

Send messages quickly by using the Command-Enter shortcut, streamlining your interaction with ChatGPT.

### Intelligent Typing and Paste Detection

Our extension goes beyond simple send button clicks:
- **Typing Detection**: Tracks your typing activity to intelligently predict when you've sent a message.
- **Paste Action**: Recognizes paste actions as part of your messaging, ensuring comprehensive activity tracking.

### Accurate Send Button Monitoring

Every click of the send button is accurately counted, ensuring that all your messages are tracked.

### Real-time Message Count Updates

The extension provides real-time updates of messages sent within a rolling three-hour window, offering up-to-the-minute insights.

## Getting Started

1. **Installation**: First, install the extension from the Safari Extensions Gallery.
2. **Navigation**: Access the extension via the Safari toolbar icon.
3. **View Your Activity**: Click the icon to see your message count and other relevant statistics.

## How It Works

- The extension runs in the background, monitoring your activity on ChatGPT without disrupting your browsing experience.
- When you type, paste content, or click the send button, the extension logs the activity.
- It uses a combination of event listeners and timers to intelligently detect message sends.
- Data is stored locally, with timestamps used to track activity within a dynamic three-hour window.

### Background Logic

The `background.js` script is responsible for:
- Maintaining a list of message timestamps.
- Filtering this list to keep only the timestamps within the last three hours.
- Responding to content script messages to update and fetch the message count.

### Content Script

The `content.js` script handles:
- Detecting typing, paste events, and Command-Enter actions.
- Attaching event listeners to the ChatGPT send button for accurate click tracking.
- Sending messages to the background script to increment the message count.

### Popup UI

The popup provides a user-friendly interface to view:
- The number of messages sent in the last three hours.
- Time until the next update (when the oldest message will drop out of the three-hour window).

## Contributing

Interested in contributing to the ChatGPT Message Counter Extension? We welcome contributions of all kinds, from code improvements to documentation updates. Check out our [Contributing Guide](https://github.com/yourusername/yourrepository/CONTRIBUTING.md) for more information on how you can contribute.

## Feedback and Support

Encounter an issue or have suggestions for improvement? Please open an issue on our GitHub repository. Your feedback is invaluable in helping us improve the extension.

Thank you for using the ChatGPT Message Counter Extension!

