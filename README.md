# SnipOCR

**SnipOCR** is a powerful and modern screen snipping tool that instantly extracts text from your captures using advanced AI.

![SnipOCR Demo](path/to/demo.gif)
*(Add a demo video or GIF here to show the tool in action)*

## 🚀 Key Features

*   **AI-Powered OCR**: Utilizes **Google Gemini AI** for high-accuracy text recognition.
*   **Offline Fallback**: Automatically switches to **Tesseract OCR** (local) if no API key is provided or internet is unavailable.
*   **Modern UI**: Sleek, dark-themed interface with a non-intrusive design.
*   **System Tray Integration**: Runs quietly in the background; access it anytime via the system tray.
*   **Global Hotkeys**: Trigger a snip instantly from anywhere.
*   **Clipboard Integration**: Recognized text is automatically copied to your clipboard.

## 📥 Installation

1.  **Download**: Get the latest release from the [Releases](../../releases) page.
2.  **Extract**: Unzip the downloaded file to a folder of your choice.
3.  **Run**: Double-click `SnipOCR.App.exe` to start the application.

> **Note**: This application requires the **.NET 8 Desktop Runtime**. If it doesn't run, please [download and install it here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).

## ⚙️ Configuration

To unlock the full power of AI text recognition, you need a Google Gemini API Key.

1.  **Get an API Key**: Visit [Google AI Studio](https://aistudio.google.com/app/apikey) and create a free API key.
2.  **Open Settings**: Right-click the SnipOCR icon in the system tray and select **Settings** (or click the Settings button in the main window).
3.  **Enter Key**: Paste your API key into the "Gemini API Key" field.
4.  **Save**: Click Save. The status should update to "Engine: Gemini AI".

## 🎮 Usage

*   **Snip & Copy**: Press the global hotkey (Default: `Ctrl + Shift + S`) to dim the screen. Click and drag to select the text you want to copy.
*   **Paste**: The text is now in your clipboard! Just press `Ctrl + V` to paste it anywhere.
*   **Background Mode**: Close the main window to minimize it to the system tray. It will keep running in the background.

## ⌨️ Default Hotkeys

*   **Start Snip**: `Ctrl + Shift + S` (Customizable in Settings)

---
*Built with ❤️ for Windows.*
