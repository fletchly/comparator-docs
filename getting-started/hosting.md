---
description: Choose a hosting strategy
icon: cloud
metaLinks:
  alternates:
    - https://app.gitbook.com/s/R5a5vQthrOstajUMguZ2/getting-started/hosting
---

# Hosting

## Choosing a hosting strategy

Comparator uses the [Ollama chat API](https://docs.ollama.com/api/introduction), giving you two hosting options:

* **Cloud hosting on ollama.com (recommended)** - Free with generous usage limits, zero performance impact on your server
* **Self-hosting** - Also free, but requires dedicated infrastructure; running AI models directly on your Minecraft server can have a significant performance impact.

**Recommendation:** Use cloud hosting unless you have dedicated infrastructure for self-hosting.

## Cloud Hosting (ollama.com)

{% stepper %}
{% step %}
### Get your API key

1. Go to [ollama.com](https://ollama.com/) and sign in or create an account
2. Navigate to [Profile > Settings > Keys](https://ollama.com/settings/keys)
3. Click "Add API Key", enter a name, and copy the generated key

{% hint style="info" %}
You won't be able to copy this key later, so be sure to save it somewhere secure to avoid having to create a new one
{% endhint %}
{% endstep %}

{% step %}
### Configure the plugin

1. Locate `plugins/Comparator/comparator.conf` on your server
2. Set `ai-provider.ollama.base-url` to `https://ollama.com/`
3. Set `ai-provider.ollama.api-key` to your API key from step 1
4. _(Optional)_ Change `ai-provider.ollama.model` to a different [cloud model](https://docs.ollama.com/cloud#cloud-models) (default is `deepseek-v3.1:671b`)
{% endstep %}

{% step %}
### Start your server

Start your server to apply changes
{% endstep %}
{% endstepper %}

## Self-Hosting

{% stepper %}
{% step %}
### Install Ollama

1. Follow the [official quickstart guide](https://docs.ollama.com/quickstart) to install Ollama on your machine
2. Pull the model you want to use (Comparator does not pull models automatically)
{% endstep %}

{% step %}
### Configure the plugin

1. Locate `plugins/Comparator/comparator.conf` on your server
2. Set `ai-provider.ollama.base-url` to the URL of your local Ollama instance
3. Change `ai-provider.ollama.model` to the model you pulled in step 1
{% endstep %}

{% step %}
### Start your server

Start your server to apply changes
{% endstep %}
{% endstepper %}
