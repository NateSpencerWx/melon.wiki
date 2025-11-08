# Getting Started

This guide will help you install, configure, and start using Melon.

## Prerequisites

- Python 3.7 or higher
- pip (Python package manager)
- xAI API key

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/NateSpencerWx/melon.git
cd melon
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

The main dependencies include:
- `xai-sdk` - For interacting with xAI's Grok 4 model
- `dotenv` - For managing environment variables
- `rich` - For terminal formatting and output

### 3. Get Your xAI API Key

1. Visit [xAI Console](https://console.x.ai/team/default/api-keys)
2. Sign in or create an account
3. Generate a new API key
4. Copy the key for the next step

### 4. Configure API Key

On first run, Melon will prompt you for your API key if not found. Alternatively, you can create a `.env` file:

```bash
echo "XAI_API_KEY=your-api-key-here" > .env
```

## Running Melon

### Option 1: Using Python

```bash
python melon.py
```

### Option 2: Make Executable (Linux/Mac)

```bash
chmod +x melon.py
./melon.py
```

### Option 3: Install as Package

```bash
pip install -e .
melon
```

## First Commands

Once Melon is running, try these simple commands:

### List Files
```
list files in current directory
```

### Create a Directory
```
create a new folder called test
```

### Check System Info
```
show me system information
```

## Understanding the Interface

When you run Melon, you'll see:

1. **ASCII Logo** - The Melon branding
2. **Input Prompt** - Where you type your requests
3. **Command Preview** - Melon shows the generated command
4. **Safety Review** - Melon evaluates the command's safety
5. **Execution** - The command runs (with confirmation if needed)
6. **Output** - Results displayed in your terminal

## Conversation History

Melon maintains conversation history, allowing contextual follow-ups:

```
> create a file called test.txt
[Command executes]

> now add "Hello World" to it
[Melon understands "it" refers to test.txt]
```

To clear history:
```
/clear
```
or
```
clear
```

## Next Steps

- Explore [Use Cases & Examples](Use-Cases-and-Examples) for inspiration
- Read [Safety & Best Practices](Safety-and-Best-Practices) for secure usage
- Check [Troubleshooting](Troubleshooting) if you encounter issues

## Quick Tips

- ✅ Be specific in your requests for better results
- ✅ Use natural language - no need for command syntax
- ✅ Review commands before execution, especially destructive ones
- ✅ Use `/clear` to start fresh conversations
- ❌ Don't share your API key publicly
- ❌ Don't run Melon with elevated privileges unless necessary