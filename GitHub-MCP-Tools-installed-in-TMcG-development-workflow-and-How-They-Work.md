Available MCP Tools installed in TMcG development workflow and How They Work

🔧 Available MCP Tools
1. Workflow Information Tools
get_workflow_info (Python) / get_workflow_structure (Node.js)
Purpose: Get overview and structure of the global workflow system
Parameters: component (optional) - "jobs", "scripts", "configs", "overview"
Returns: Detailed information about workflow components, systems, and organization
2. Job Script Discovery
list_job_scripts (Both Python & Node.js)
Purpose: List all available job scripts in the workflow
Parameters: None required
Returns: Complete list of JGDAS, JGFS, JGLOBAL job scripts with descriptions
3. System Configuration
get_config_info (Python) / get_system_configs (Node.js)
Purpose: Get configuration information for different HPC systems
Parameters: system - "hera", "orion", "hercules", "wcoss2", "gaeac5", "gaeac6"
Returns: System-specific configuration details and file locations
4. Component Explanation (Node.js only)
explain_workflow_component
Purpose: Explain specific workflow components in detail
Parameters: component (required) - "rocoto", "gsi", "ufs", "mom6", "cice", etc.
Returns: Detailed explanations of workflow components and their roles
💡 How These Tools Work
MCP Protocol Architecture

GitHub Copilot ←→ VS Code ←→ MCP Server ←→ Global Workflow Repository
Integration Point: Tools are integrated through VS Code's MCP extension
Communication: Uses JSON-RPC over stdin/stdout for real-time communication
Context Enhancement: Provides GitHub Copilot with repository-specific knowledge
Real-time Access: Tools query live repository structure and files
Tool Execution Flow
Trigger: GitHub Copilot requests context about global workflow
Route: VS Code forwards request to MCP server
Process: MCP server executes appropriate tool function
Return: Contextual information flows back to Copilot
Enhancement: Copilot provides more accurate, context-aware suggestions
🎯 Can You Use Them Directly?
Yes, you have several direct usage options:
1. Manual Command Line Testing

# Test Python MCP Serverecho '{"method": "tools/list", "id": 1}' | python3 mcp-server.py# Test specific toolecho '{"method": "tools/call", "params": {"name": "list_job_scripts", "arguments": {}}, "id": 2}' | python3 mcp-server.py# Test Node.js MCP Serverecho '{"method": "tools/list", "id": 1}' | node mcp-server.js
2. Through VS Code Integration
Automatic: Tools work automatically when using GitHub Copilot in VS Code
Configuration: Already configured in settings.json
Transparent: Runs in background, enhancing Copilot responses
3. Custom Script Integration

# Start MCP server and interact programmatically./start-mcp-server.sh start
4. Direct Function Calls (If Extending)
You can import the Python MCP server classes and call tool functions directly
Extend the Node.js server to add custom tools
Integrate with other development tools that support MCP
🛠️ Practical Usage Examples
When GitHub Copilot Uses These Tools:
Asking about jobs: "What job scripts handle atmospheric analysis?" → Uses list_job_scripts
System questions: "How do I configure for Hera?" → Uses get_system_configs
Component queries: "Explain the GSI component" → Uses explain_workflow_component
Workflow questions: "What's the structure of this workflow?" → Uses get_workflow_structure