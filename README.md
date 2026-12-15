# Desktop 95

Windows 95 in the browser. It has Explorer, Recycle Bin, Notepad, Calculator, Paint, Minesweeper, Solitaire, an MS-DOS prompt and an AI chat app, plus the boot sound and shutdown screen.

Live: https://rafay-desktop-95.robustcreek66.chatgpt.site

## Run

Node 22.13+.

```sh
npm ci
npm run dev -- --port 5173
npm test
npm run build
```

The desktop itself is plain JS in `public/`. Vinext handles the server routes and hosting.

## Notes

- Files are saved in browser storage, not on your disk. Clearing site data deletes them, so use Save As for anything you want to keep.
- Type `HELP` in the DOS prompt. It works on the same files as Explorer.
- AI Chat works with any chat-completions API that allows browser requests (CORS). Enter the endpoint, model and key under Connection. The key stays in memory only and is gone on refresh. Requests go straight from your browser to the provider, billed to you.

## Credits

Icons and sound effects are original. Fonts are from [98.css](https://github.com/jdan/98.css) (license in `public/fonts/LICENSE.txt`). The startup sound is Microsoft's, from [here](https://cs.gettysburg.edu/~duncjo01/archive/icons/OEM/windows/Windows%2095/noise/mssound.wav).

Not affiliated with Microsoft or Win95GPT.
