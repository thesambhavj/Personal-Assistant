# Personal Assistant

A voice-controlled desktop personal assistant built with Python for Windows. It uses speech recognition and text-to-speech (`pyttsx3` with `sapi5`) to execute system commands, search the web, automate messaging, and provide quick utilities.

## Features

- **Wake & Sleep Control**: Starts listening on `"wake up"` and pauses on `"sleep now"` or `"you can sleep"`.
- **Application & Window Control**: Open and close Notepad, Chrome, VS Code, Microsoft Edge, Spotify, Teams, Command Prompt, and Adobe Reader; switch windows (`"switch window"`).
- **System Controls**: Adjust volume (`"volume up"`, `"volume down"`, `"volume mute"`), check battery percentage, hide/unhide files, and shut down, restart, or sleep the system.
- **Web & Information**:
  - Search Google, Wikipedia, and wikiHow (`"search on Google"`, `"wikipedia"`, `"Seach for ..."`).
  - Fetch top tech headlines via NewsAPI (`"tell me news"`).
  - Check current temperature, IP address, approximate location, and internet speed (`"internet speed test"`).
- **Communication & Media**:
  - Send WhatsApp messages (`"send message on Whatsapp"`) and make calls via Twilio (`"make call"`).
  - Play songs on YouTube (`"play a song"`), tell jokes (`"tell me a joke"`), and download Instagram profile pictures (`"Instagram profile"`).
- **Utilities**:
  - Set and stop alarms (`"set alarm"`, `"stop alarm"`).
  - Open the webcam (`"open camera"` — press `ESC` to close).
  - Take screenshots (`"take a screenshot"`), read PDFs aloud (`"read pdf"`), and perform basic calculations (`"do some calculation"`).

## Prerequisites

- **OS**: Windows (uses `sapi5` for text-to-speech and Windows-specific commands/paths)
- **Python**: Python 3.x
- **Microphone**: Required for voice input

### Python Dependencies

Install the required packages:

```bash
pip install pyttsx3 SpeechRecognition pyaudio wikipedia pywhatkit pyjokes pyautogui instaloader beautifulsoup4 pywikihow psutil speedtest-cli twilio opencv-python PyPDF2 requests
```

> **Note**: If `pyaudio` fails to install via `pip`, install it using `pipwin` or a prebuilt wheel for your Python version.

## Configuration

Before running `"Personal Assistant.py"`, update the following in the script to match your environment:

1. **Application Paths**: Update the executable paths for apps like Chrome, VS Code, Edge, Spotify, Teams, and Adobe Reader to match where they are installed on your machine.
2. **News API Key**: Replace `apiKey=yourkey` in the `news()` function with your own API key from [NewsAPI](https://newsapi.org/).
3. **Alarm Music Directory**: Update `music_dir` in `set_alarm()` to point to a folder containing at least one `.mp3`, `.wav`, or `.aac` file.
4. **WhatsApp & Twilio**: Configure your phone number, message text, scheduled time, and Twilio credentials if using messaging or calling features.

## Usage

Run the assistant from the project directory:

```bash
python "Personal Assistant.py"
```

- Say **"wake up"** to activate the assistant.
- Speak any supported command.
- Press **`ESC`** to close the camera window if opened.
- Say **"sleep now"** or **"you can sleep"** to put the assistant to sleep.
