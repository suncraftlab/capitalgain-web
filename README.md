# CapitalGain Web版（公開用）

不動産投資ボードゲーム CapitalGain の Web版です。ブラウザで遊べます。

**▶ https://suncraftlab.github.io/capitalgain-web/**

## このリポジトリについて

- ここには Unity で書き出した**公開用のファイルだけ**（`index.html` と `Build/`）を置いています。GitHub Pages が `main` の直下をそのまま配っています。
- ソース（Unity プロジェクト）は非公開リポジトリ `suncraftlab/capitalgain-app` にあります。
- **ここは手で直さないでください。** 公開のたびに、capitalgain-app の GitHub Actions（「Web版を公開」）が `index.html` と `Build/` を上書きします。

## 公開の流れ（ビルド手順）

1. PC の Unity で Web版を書き出す（出力先 `Builds/Web`）
2. capitalgain-app の `tools\deploy-web.bat` を実行
3. capitalgain-app の Actions が、このリポジトリへコピーして push
4. 1〜3分で上のURLに反映

詳しい手順は capitalgain-app の `docs/build-and-deploy.md` にあります。

## 前の版に戻すとき

```powershell
git clone https://github.com/suncraftlab/capitalgain-web.git
cd capitalgain-web
git log --oneline     # 公開の履歴（「Web版を更新：…」）
git revert HEAD       # 直前の公開を取り消す
git push
```

## 書き込みの権限

capitalgain-app の Actions は、このリポジトリの Settings ＞ Deploy keys にある「capitalgain-app Actions」（書き込み可）の鍵で push しています。消すと公開できなくなります。
