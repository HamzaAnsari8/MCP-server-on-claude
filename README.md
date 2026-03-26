# 🌦️ MCP Weather Server

A lightweight MCP (Model Context Protocol) server built using Python that provides real-time weather information using the OpenWeatherMap API. This server integrates with AI tools like Claude Desktop to fetch weather data dynamically via MCP tools.

---

## 🚀 Features

- 🌍 Fetch real-time weather data using OpenWeatherMap API  
- ⚡ Built using MCP (Model Context Protocol) server architecture  
- 🔌 Seamless integration with Claude Desktop  
- 🧠 Tool-based interface for AI assistants  
- 🧩 Simple and modular Python implementation  

---

## 📁 Project Structure

mcp-server/
│
├── weather.py                # MCP server implementation
├── .env                      # API keys
├── pyproject.toml            # Project configuration
├── steps.txt                 # Setup instructions
├── README.md
├── .gitignore
└── .python-version

---

## ⚙️ Installation

1. Install uv (Python package manager)

Mac/Linux:  
curl -LsSf https://astral.sh/uv/install.sh | sh  

Windows (PowerShell):  
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"  

---

2. Install dependencies

uv add "mcp[cli]" httpx python-dotenv requests  

---

## 🔑 Environment Variables

Create a `.env` file in the root directory:

OPENWEATHERMAP_API_KEY=your_api_key_here  
OPM_WEATHER_URL=https://api.openweathermap.org/data/2.5/weather  

---

## ▶️ Running the Server

Run the MCP server:

python weather.py  

---

## 🔌 Claude Desktop Integration

1. Install Claude Desktop  
2. Locate config file:

Mac:  
~/Library/Application Support/Claude/claude_desktop_config.json  

Windows:  
C:\Users\YourUsername\AppData\Roaming\Claude\claude_desktop_config.json  

3. Add this configuration (update paths accordingly):

{
  "mcpServers": {
    "weather": {
      "command": "C:\\Users\\YourUsername\\.local\\bin\\uv.exe",
      "args": [
        "run",
        "C:\\path\\to\\your\\project\\weather.py"
      ]
    }
  }
}

---

## 🧠 How It Works

- MCP server exposes a tool `get_weather(city)`  
- Uses OpenWeatherMap API to fetch real-time weather data  
- Returns formatted output including:
  - Location  
  - Weather description  
  - Temperature (°C)  
- Claude (or any MCP client) can call this tool dynamically  

---

## 📌 Example Output

Pune: Clear sky, 28°C  

---

## 🛠️ Tech Stack

Python  
MCP (Model Context Protocol)  
FastMCP  
Requests  
python-dotenv  
OpenWeatherMap API  

---

## 📊 Key Highlights

- Built a custom MCP server for real-world API integration  
- Demonstrates tool-calling architecture for AI systems  
- Enables AI assistants to access external real-time data  
- Lightweight and easy-to-extend backend service  
- Practical use-case of AI + API integration  

---

## ⚠️ Notes

- Ensure your API key is valid  
- Internet connection is required  
- Update paths correctly in Claude config  

---

## 🤝 Contributing

Feel free to fork and improve this project.
