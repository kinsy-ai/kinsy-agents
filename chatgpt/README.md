# ChatGPT plugin upload

`mcp.json` here is the full MCP manifest for the OpenAI plugin directory, with the sign-in settings OpenAI reads. It lives outside `plugins/kinsy` because the Claude plugin directory refuses a plugin folder that holds another tool's sign-in settings.

To build the zip for an OpenAI upload: copy `plugins/kinsy` to a folder named `kinsy`, replace its `mcp.json` with this one, and zip the folder.
