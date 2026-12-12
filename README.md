# Viarчик bot (Cloudflare Worker `viarchik-bot`)

Deployed code of the bot. Cloudflare Workers Builds deploys it on every push to `main`.

Changes in this version:
- @xjjjj1j ("Лампуля") removed from VIP list, compliments, protections and prompts.
- Short/"light" replies use the main model (Mistral Small 24B) instead of Llama 3.1 8B.
- Stickers: an operator sends any sticker to the bot in DM, and the whole pack is added. The bot sometimes replies with a sticker in group chats (more often when the sticker emoji matches the reply). `.стикеры` lists packs, `.стикеры очистить` removes all.
