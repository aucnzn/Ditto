# Ditto Clipboard Manager

Ditto is an extension to the Windows Clipboard. You copy something to the Clipboard and Ditto takes what you copied and stores it in a database to retrieve at a later time.

## Features

- **Multiple Clipboard Storage**: Save multiple clipboard entries for later use
- **Search Functionality**: Quickly find previously copied items
- **Global Hotkeys**: Access clipboard history with customizable hotkeys
- **Support for Multiple Formats**: Text, images, HTML, and other clipboard formats
- **Network Support**: Share clipboard across multiple computers
- **Encryption**: Secure sensitive clipboard entries
- **Quick Paste**: Rapidly paste frequently used text snippets

## Basic Usage

- Run Ditto
- Copy things to the clipboard, e.g. using Ctrl-C with text selected in a text editor.
- Open Ditto by clicking its icon in the system tray or by pressing its Hot Key which defaults to Ctrl + ` – i.e. hold down Ctrl and press the back-quote (tilde ~) key.
- Double click or press enter on the item to paste it to the previous window.

## Building the Project

This project is a C++ application for Windows. To build:

1. Open the solution file (`CP_Main_10.sln`) in Visual Studio
2. Select the desired configuration (Debug/Release) and platform (x86/x64)
3. Build the solution (Ctrl+Shift+B)

## Dependencies

- Windows SDK
- MFC (Microsoft Foundation Class)
- SQLite for database storage
- ChaiScript for scripting support
- GDI+ for image handling

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## Support

For support, please open an issue in the GitHub repository or visit the official Ditto website.
