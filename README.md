# がっこう鬼ごっこ 3D

ブラウザで遊べる3Dの鬼ごっこ。2階建ての校舎・グラウンド・体育館で、逃げる人35人と鬼5人が走り回る。

- ゲーム本体：`public/index.html`（three.js r128、1ファイル）
- BGM：`public/bgm_schoolyard_1.mp3`（差し替えるときはファイル名を変える）
- 配信：Cloudflare Workers（静的ファイルのみ、`wrangler.jsonc`）。`main` に push すると自動で公開し直す。
- コインはブラウザ（localStorage）に保存。サーバー機能はなし。
