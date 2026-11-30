# MCP Personal Assistant – Claude Desktop Integration

This project provides a custom [MCP](https://modelcontextprotocol.io) server for use with the Claude Desktop client.

## Features

- Downloads folder organizer: sorts files into Images, Documents, Archives, Executables and Videos folders, with a dry-run mode
- Mood analysis: an early experiment while I was learning MCP

## Quick Start

1. **Clone this repository**  
   ```sh
   git clone https://github.com/doctoralex9/MCP.git
   cd MCP
   ```

2. **Install dependencies**  
   ```sh
   pip install -r requirements.txt
   ```

3. **Configure Claude Desktop**  
   In the Claude Desktop app, click the menu icon (☰) in the top-left corner. Navigate to File > Settings, then select Edit Config to open the claude_desktop_config.json file. Add the following configuration:
   ```json
   {
     "mcpServers": {
       "Personal_assistant": {
         "command": "uv",
         "args": [
           "run",
           "--with",
           "mcp[cli]",
           "--with",
           "textblob",
           "mcp",
           "run",
           "c:\\Users\\<YourUser>\\Desktop\\MCP\\src\\main.py"
         ]
       }
     }
   }
   ```
   Replace the path with the full path to `src\main.py` in the folder you cloned.

4. **Start Claude Desktop**  
   Launch the Claude Desktop app.  
   Click the Tools button to see your new tools available for use.

## Usage

Interact with your new tools directly within the Claude interface. For example, you can ask Claude to organize your Downloads folder (try a dry run first) or to analyze your mood.

