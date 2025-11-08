# Troubleshooting

Common issues and solutions when using Melon.

## Installation Issues

### Problem: "Module not found" errors

**Symptoms:**
```
ModuleNotFoundError: No module named 'xai_sdk'
```

**Solutions:**
1. Ensure you've installed dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Check if you're using the correct Python environment
3. Try reinstalling dependencies:
   ```bash
   pip install --upgrade -r requirements.txt
   ```

### Problem: Python version incompatibility

**Symptoms:**
- Syntax errors on startup
- "Feature not supported" messages

**Solution:**
Ensure you're using Python 3.7 or higher:
```bash
python --version
```

## API Key Issues

### Problem: "Invalid API key" error

**Symptoms:**
```
Error: Authentication failed - Invalid API key
```

**Solutions:**
1. Verify your API key at [xAI Console](https://console.x.ai/team/default/api-keys)
2. Check your `.env` file format:
   ```
   XAI_API_KEY=your-key-here
   ```
3. Ensure no extra spaces or quotes around the key
4. Try regenerating your API key

### Problem: Rate limit exceeded

**Symptoms:**
```
Error: Rate limit exceeded. Please try again later.
```

**Solutions:**
- Wait a few minutes before trying again
- Check your API usage at xAI Console
- Consider upgrading your API plan if needed

## Runtime Issues

### Problem: Commands not executing

**Symptoms:**
- Melon generates a command but nothing happens
- "Command failed" messages

**Solutions:**
1. Check if the command requires elevated privileges
2. Verify the command syntax in your terminal manually
3. Check file/directory permissions
4. Look for error messages in the output

### Problem: Conversation stops unexpectedly

**Symptoms:**
- Melon exits after a certain number of commands
- "Maximum iterations reached" message

**Solution:**
This is a safety feature. Use `/clear` to start a new conversation:
```
/clear
```

### Problem: Incorrect command interpretation

**Symptoms:**
- Melon generates wrong commands
- Commands don't match your intent

**Solutions:**
1. Be more specific in your requests
2. Provide context (file names, directories)
3. Break complex tasks into smaller steps
4. Review and modify suggested commands before execution

## Performance Issues

### Problem: Slow response times

**Possible causes:**
- Network latency to xAI API
- Complex command analysis
- Large conversation history

**Solutions:**
- Check your internet connection
- Use `/clear` to reset conversation history
- Try simpler, more direct requests

### Problem: High memory usage

**Solution:**
- Clear conversation history regularly with `/clear`
- Restart Melon periodically for long sessions

## Platform-Specific Issues

### Windows

**Problem: PowerShell vs CMD differences**

**Solution:**
Melon generates commands for your active shell. Specify if needed:
```
using PowerShell, list all files
```

**Problem: Permission errors**

**Solution:**
Run Command Prompt or PowerShell as Administrator when needed.

### Linux/Mac

**Problem: Permission denied errors**

**Solution:**
1. Check file permissions with `ls -l`
2. Use `chmod` to adjust permissions if appropriate
3. Avoid running Melon with sudo unless necessary

## Safety Review Issues

### Problem: Safe commands blocked

**Symptoms:**
- Melon asks for confirmation on harmless commands

**Solution:**
This is by design. Review the command and confirm if safe:
- Type `y` or `yes` to proceed
- Type `n` or `no` to cancel

### Problem: Dangerous commands allowed

**Solution:**
Always review commands before execution. If you notice unsafe behavior:
1. Report it as an issue on GitHub
2. Include the command and context

## Error Messages

### Common error messages and meanings:

| Error Message | Meaning | Solution |
|---------------|---------|----------|
| `Command not found` | Command doesn't exist on your system | Install required tool or check spelling |
| `Permission denied` | Insufficient permissions | Check file/directory permissions |
| `File not found` | Path doesn't exist | Verify path and filename |
| `Syntax error` | Invalid command syntax | Review command structure |
| `Connection refused` | Network service unavailable | Check if service is running |

## Getting Help

If your issue isn't covered here:

1. **Check existing issues:** [GitHub Issues](https://github.com/NateSpencerWx/melon/issues)
2. **Search discussions:** Look for similar problems
3. **Create a new issue:**
   - Describe the problem clearly
   - Include error messages
   - Specify your OS and Python version
   - Provide steps to reproduce

## Related Pages

- [Getting Started](Getting-Started) - Installation guide
- [Safety & Best Practices](Safety-and-Best-Practices) - Using Melon safely
- [FAQ](FAQ) - Frequently asked questions