---
description: Learn about the tools available to Comparator
icon: wrench-simple
metaLinks:
  alternates:
    - https://app.gitbook.com/s/R5a5vQthrOstajUMguZ2/concepts/tools
---

# Tools

## What are tools?

Tools (a.k.a skills) are actions that the assistant can take to provide more relevant answers, or even do things in game! You can set options for each tool in [comparator.conf.md](../basics/configuration/comparator.conf.md "mention").

## Built-in tools

Below you'll find a list of built-in tools. For transparency's sake, each listing details exactly what the tool reads/writes from your Minecraft server.

### player\_info

**Reads**: world time, player's environment, player's biome, player's inventory, nearby entities, player looking at (block/entity), player game mode

**Writes**: nothing

This tool lets the assistant check basic information about the player that asked the question.

### `web_search`

**Reads**: nothing

**Writes**: nothing

This tool allows the assistant to search the web for answers. Most LLMs do not have access to real-time data, so this tool helps you get the most up-to-date answers. Under the hood, it uses the [Ollama Web search API](https://docs.ollama.com/capabilities/web-search#web-search-api), so to use it you'll need to follow the steps to [obtain an Ollama API key](../getting-started/hosting.md#get-your-api-key) regardless of if you're using a cloud model or not. If the tool's API key is left blank, it will attempt to use the one specified in the `ai-provider.ollama`  config section.

### `game_version`

**Reads**: server version

**Writes**: nothing

This tool lets the assistant check the version of your Minecraft server. This tool is frequently used in conjunction with the web search tool to provide results relevant to you server's version.

### `current_date`

**Reads**: systemt time

**Writes**: nothing

This tool lets the assistant check the local system time of the machine your minecraft server is running on. Similar to the game version tool, this tool helps Comparator provide relevant results when using the web search tool.

