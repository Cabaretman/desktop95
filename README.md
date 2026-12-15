# Desktop 95

Windows 95, in your browser. It has Explorer, Notepad, Paint, Minesweeper, Solitaire, a working DOS prompt and the startup sound, plus one thing Windows 95 definitely never had: an AI chat app. You can play with it at https://rafay-desktop-95.robustcreek66.chatgpt.site.

To run it locally you'll need Node 22.13 or newer, then `npm ci` and `npm run dev`. Your files are saved in the browser, not on your actual disk, so clearing your site data deletes them. The AI chat works with your own API key for any chat-completions provider that allows browser requests, and the key only lives in memory, so it's gone as soon as you refresh.

The fonts are from [98.css](https://github.com/jdan/98.css) and the startup sound belongs to Microsoft. This isn't affiliated with Microsoft or Win95GPT.
