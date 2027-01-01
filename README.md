# Inference Hub for Claude

Compare prices for AI model APIs and cloud GPUs without leaving Claude. Prices come from [Inference Hub](https://inferencehub.org), which tracks about 100 API providers and about 90 GPU clouds. It's free and needs no account or API key.

## What you can ask

- Which provider sells DeepSeek V4.1 Flash for the least?
- What would 50 ten-second videos at 720p cost with Seedance 2.5?
- Where can I rent an H100 for the least per hour?
- Which API providers have a free tier and don't train on my data?
- Which models does this project call, and are they cheaper somewhere else?

## What's inside

- **Price tools:** a connection to the Inference Hub MCP server at `https://inferencehub.org/mcp`. It has nine read-only tools.
- **compare-ai-prices:** a skill that helps Claude compare like with like, for example the same video resolution or GPU variant.
- **review-ai-spend:** a skill that finds the AI models used in a codebase and compares what they cost elsewhere. It doesn't change your code.

The plugin has no scripts or hooks, and installs nothing else.

## What it sends

When Claude looks up a price, it sends the request for that lookup to `inferencehub.org`, such as a model name, provider name or token count. The skills tell Claude not to send code, prompts, file names or keys.

Inference Hub records what was looked up (the first 200 characters), which tool was used, the app and the country, and keeps this for three months. To enforce a daily limit, it counts lookups against a scrambled version of the IP address. It doesn't receive the rest of your conversation. See the [privacy policy](https://inferencehub.org/privacy).

## Good to know

- Prices change. Check the seller's page before you commit.
- There's a daily limit on lookups.
- The plugin's files are under the MIT license. The price data has its own [terms](https://inferencehub.org/data-terms): free to use with credit and a link, but not to sell.

Questions: hello@inferencehub.org
