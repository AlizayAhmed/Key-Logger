# Key Logger

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pynput](https://img.shields.io/badge/pynput-Keyboard%20Listener-FF8C00?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Use](https://img.shields.io/badge/Use-Local%20%26%20Educational-D73A49?style=for-the-badge)

A basic key logger built in a **controlled, local environment** to understand how keystroke logging works. It captures keys typed in its own terminal window, groups them into words, timestamps every entry, and logs them to a text file.

Built as **Task 2** of the Cyber Security internship at **Arch Technologies**, to study the mechanics and risks of keylogging attacks — not to monitor anyone without consent.

## Features

- Captures key events via [pynput](https://pynput.readthedocs.io/)
- Groups letters into words, split on `Space` / `Enter`
- Handles `Backspace` correctly
- Timestamps every logged entry, appends to `keylog.txt`
- Press `Esc` to stop and print a summary (characters, words, special keys)

## Requirements

- Python 3.9+
- `pip install pynput`

## Usage

```bash
python keylogger.py
```

Type in the same terminal window, then press **Esc** to stop and save the log.

## ⚠️ Security & Ethics

This project only captures keystrokes typed in its own window, on the machine it runs on — it does not hide itself, persist, or send data anywhere. Installing a key logger on a device without the owner's knowledge and consent is **illegal in most jurisdictions**. Use this only on your own machine, for learning purposes.
