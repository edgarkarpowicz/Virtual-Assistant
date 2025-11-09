# Virtual Voice Assistant - Jarvis

A Windows desktop application that provides voice-controlled command execution with customizable commands and speech synthesis feedback.

## Features

- **Voice Recognition**: Hands-free command execution using speech recognition
- **Speech Synthesis**: Audio feedback for all commands and actions
- **Custom Commands**: Add, edit, and delete your own voice commands
- **Application Launcher**: Open applications and websites with voice commands
- **Persistent Storage**: Custom commands are saved and loaded automatically

## Built With

- **C# / .NET Framework 4.7.2**
- **WPF (Windows Presentation Foundation)** - UI Framework
- **System.Speech** - Voice recognition and synthesis
- **Visual Studio** - Development environment

## Prerequisites

- Windows OS (Windows 7 or later)
- .NET Framework 4.7.2 or higher
- English (US) language pack installed on Windows
- Microphone for voice input
- Audio output device for speech synthesis

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/virtual-voice-assistant.git
   ```

2. Open the solution file:
   ```
   PGE - Parcial 2 - Asistente Virtual.sln
   ```

3. Restore NuGet packages (if any)

4. Build the solution in Visual Studio

5. Run the application

## Usage

### Starting the Application

1. Launch the application
2. Click the microphone button (🎙) to activate voice recognition
   - **Red background**: Microphone is OFF
   - **Light blue background**: Microphone is ON

### Using Voice Commands

All commands must be prefixed with **"Jarvis"** followed by the command phrase.

#### Built-in Commands:
- `Jarvis Hello` - Greets you
- `Jarvis What is your name` - Introduces itself
- `Jarvis Read the Commands` - Reads all available commands aloud
- `Jarvis Open Notepad` - Opens Windows Notepad
- `Jarvis Open Youtube` - Opens YouTube in Chrome
- `Jarvis Open Microsoft Email` - Opens Outlook.com in Chrome
- `Jarvis Open Google` - Opens Google in Chrome
- `Jarvis Open Gmail` - Opens Gmail in Chrome
- `Jarvis Open Studio` - Opens Visual Studio
- `Jarvis Close the Application` - Closes the application
- `Jarvis Initiate Fat Mode` - Launches Riot Client

### Managing Custom Commands

#### View Commands
- Click the **"👀 - Ver - 👀"** button to see all available commands
- Click **"🗣️ - Leer - 🗣️"** to have all commands read aloud

#### Add New Commands
1. Click **"Agregar - ➕"** button
2. Fill in the fields:
   - **Palabra Clave** (Keyword): The voice command phrase
   - **Respuesta** (Response): What Jarvis will say when executing
   - **Archivo** (File): Path to executable (.exe) - optional
3. Click **"📁"** to browse for executable files
4. Click **"➕ - Agregar - ➕"** to save the command

#### Edit/Delete Commands
1. Click **"Editar - ✏️"** button
2. Enter the existing command's keyword
3. Modify the response or file path
4. Click **"✏️ - Editar - ✏️"** to update or **"🗑️ - Borrar - 🗑️"** to delete

## File Structure

```
PGE - Parcial 2 - Asistente Virtual/
│
├── App.xaml                    # Application entry point
├── App.xaml.cs                 # Application code-behind
├── MenuPrincipal.xaml          # Main window UI
├── MenuPrincipal.xaml.cs       # Main window logic
├── FileManager.cs              # File I/O operations
├── bin/Debug/
│   └── comandos.txt            # Custom commands database
└── Properties/                 # Assembly information
```

## Data Storage

Custom commands are stored in `bin/Debug/comandos.txt` in CSV format:
```
Keyword, Response, ExecutablePath, Argument
```

Example:
```
ARE YOU HERE, YES I AM!, C:\Program Files\Git\git-bash.exe, N/A
```

## Notes

- Command keywords and responses **cannot contain commas** (,)
- Only custom commands can be edited or deleted (built-in commands are protected)
- The application requires the English (US) speech recognition language pack
- File paths for executables must be valid and accessible

## Troubleshooting

**Issue**: "No tiene la Cultura / Datos de Lenguaje de Ingles - Estados Unidos instalados"
- **Solution**: Install the English (US) language pack in Windows Settings

**Issue**: Commands not recognized
- **Solution**: Ensure microphone is enabled (blue button) and you're saying "Jarvis" before commands

**Issue**: "Archivo / Proceso a ejecutar no encontrado"
- **Solution**: Verify the executable path is correct and the file exists

## Future Enhancements

- Multi-language support
- Voice activation keyword customization
- Command execution history
- Import/Export command sets
- Web API integration

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Academic project for Generic Programming and Events course (Programación Genérica y Eventos)

## Acknowledgments

- Windows Speech Recognition API
- WPF Framework
- .NET Framework
