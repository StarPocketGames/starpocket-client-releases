# StarPocket Client

[日本語](#日本語) | [English](#english) | [简体中文](#简体中文)

## 日本語

StarPocket Client（合同会社StarPocket Games のゲームを入れて、更新して、起動するための Windows のアプリ）を配るための置き場です。ここにあるのは、この README と、リリースに付けた zip だけです。Client のソースはありません。

受け取る入口は、公式サイトの [StarPocket Client のページ](https://starpocketgames.com/client.ja) です。

この置き場の正しい住所は `https://github.com/StarPocketGames/starpocket-client-releases` です。公式サイトの Client のページにある GitHub へのリンクの行き先と、いま見ているページの住所が同じかを見てください。ちがう住所でこの文を見ている時は、だれかが写した物です。そこからは受け取らないでください。

### 入れ方

1. 公式サイトの StarPocket Client のページで、ダウンロードのボタンを押します。この置き場の[いちばん新しいリリース](https://github.com/StarPocketGames/starpocket-client-releases/releases/latest)から `StarPocketClient.zip` を受け取っても同じです。
2. zip が本物かを確かめます（下の「SHA-256 の確かめ方」の ①）。
3. zip を右クリックして「すべて展開」を押し、展開します。zip を開いたまま、中の exe を開かないでください。
4. 展開したフォルダーの `StarPocket Client.exe` を開きます。
5. 青い画面「Windows によって PC が保護されました」が出ることがあります（出ないこともあります）。出た時に「詳細情報」があれば、押します（Windows の版によっては、最初から「発行元:」と「実行」のボタンが出ています）。
6. 「アプリ:」の所に `StarPocket Client.exe` と出て、「発行元:」の所に「StarPocket Games LLC」が入っているのを見て、「実行」を押します（2026-12-02 に見た日本語の Windows の画面では、「発行元:」は「JP, Tokyo, Tokyo, StarPocket Games LLC, StarPocket Games LLC」と出ました。途中で折り返して出ることがあります）。exe には Windows のコード署名を付けています。「発行元:」が「不明な発行元」か、「StarPocket Games LLC」の入っていない名前の時は本物ではないので、開かずに削除して、公式サイトの StarPocket Client のページからダウンロードし直してください。

### 動く PC

Windows 10（1903 以降）／11 用です。.NET Framework 4.8 と Microsoft Edge WebView2 を使います（Windows 11 には最初から入っています。WebView2 が無い PC では、アプリが Microsoft の公式のページを開くボタンを出します）。

### SHA-256 の確かめ方

**① zip を確かめる（いちばん大事）**

1. スタートメニューで「PowerShell」と入れて、Windows PowerShell を開きます。
2. 次の 1 行を入れて Enter を押します（zip を別の場所に置いた時は、`"…"` の中をその場所に替えます）。

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\StarPocketClient.zip"
   ```

3. 出てきた `Hash` を、公式サイトの StarPocket Client のページに載せた SHA-256 と比べます。大文字と小文字のちがいは気にしなくて大丈夫です。
4. 1 字でもちがう時は、開かずに消して、公式サイトから受け取り直してください。

公式サイトの値は、GitHub とは別の所に置いています。だから、この比べ方で、取り替えられた zip を見分けられます。コマンドプロンプトなら `certutil -hashfile "%USERPROFILE%\Downloads\StarPocketClient.zip" SHA256` でも同じ値が出ます。

**② 展開したファイルを確かめる（`SHA256SUMS.txt`）**

zip の中の `SHA256SUMS.txt` には、zip の中のファイル 1 つずつの SHA-256 が書いてあります（`値 *ファイルの名` の形）。zip そのものの値は入っていません。また、zip と同じ所から受け取る物なので、zip が取り替えられた時は、これも一緒に取り替えられているかもしれません。先に ① をしてください。

1. 展開したフォルダーを開き、上の住所の欄に `powershell` と入れて Enter を押します。
2. 次を貼りつけて Enter を押します。何も出ない時は、もう 1 回 Enter を押します。

   ```powershell
   $n = @{ OK = 0; NG = 0; MISSING = 0 }
   Get-Content -LiteralPath .\SHA256SUMS.txt -Encoding UTF8 | Where-Object { $_ -match '^[0-9a-fA-F]{64} \*' } | ForEach-Object {
     $want, $name = $_ -split ' \*', 2
     $path = $name.Replace('/', '\')
     $r = 'MISSING'
     if (Test-Path -LiteralPath $path -PathType Leaf) {
       $r = 'NG'
       if ((Get-FileHash -Algorithm SHA256 -LiteralPath $path).Hash -eq $want) { $r = 'OK' }
     }
     $n[$r]++
     "$r  $name"
   }
   "OK $($n.OK) / NG $($n.NG) / MISSING $($n.MISSING)"
   ```

3. 最後の行に数が出ます。`NG` と `MISSING` が 0 で、`OK` が 1 以上なら大丈夫です。`NG`（値がちがう）か `MISSING`（ファイルが無い）が 1 つでもある時や、`OK` が 0 の時は、使わずに zip を受け取り直してください。

この確かめは、一覧（`SHA256SUMS.txt`）にあるファイルだけを見ます。後から足されたファイルは見つけません。

### 版とリリース

- この置き場には、StarPocket Client 1.2.0 から後の版を置きます。版ごとにリリースを 1 つ作ります。札（タグ）は `v1.2.0` の形です。
- いちばん新しい版は、Releases で「Latest」の印がついたリリースです。
- 入れた版は、`StarPocket Client.exe` を右クリック →「プロパティ」→「詳細」の「製品バージョン」で見られます。
- 各リリースに付けるのは、Client の zip（`StarPocketClient.zip`）と `StarPocketClient.zip.sha256.txt` です。GitHub が自動で付ける「Source code (zip)」と「Source code (tar.gz)」の中身は、この README だけです。
- Client の版（1.2.0 など）と、使用許諾の版（版 1.0 など）は、別の番号です。

### 使用許諾

- StarPocket Client 1.2.0 から後の版は、「StarPocket Client 使用許諾」で配ります。GPL ではありません。いまの使用許諾は版 1.0 です。
- 本文のある所:
  - 公式サイト: [日本語](https://starpocketgames.com/client-license.ja)・[English](https://starpocketgames.com/client-license.en)・[简体中文](https://starpocketgames.com/client-license.zh)
  - zip の中: `LICENSE`（日本語の本文）。英語の訳は `ui\legal\client-license.en.md`、中国語の訳は `ui\legal\client-license.zh-CN.md` です。
  - 日本語の文が正しい物です。英語と中国語の文は訳です。
- 短くまとめると、次のとおりです（これは要約です。条件は使用許諾の本文です）。
  - 公式サイトと、公式サイトの Client のページからリンクしたこの配布用のページから受け取った Client を、自分の PC に入れて、無料で使えます。
  - zip や Client を、ほかの人に渡したり、ほかの場所に置いたりしないでください。ほかの人には、公式サイトのリンクを教えてください。
  - 売る・貸す・変える・中を調べる・守りを外す・権利の表示を消す事などは、してはいけません（法律で認められている範囲は除きます）。
- 一緒に入っている部品（Microsoft Edge WebView2 の部品〈BSD 3-clause〉と Feather Icons〈MIT〉）は、それぞれのライセンスに従います。本文は zip の中の `licenses` フォルダーにあります。くわしくは zip の中の `NOTICE` を見てください。
- Client が入れる PocketRoles（MOD）は GPL-3.0-or-later、BepInEx は LGPL-2.1 です。この使用許諾は、それらには当てはまりません。
- 私たちのサービスの使い方は、[利用規約](https://starpocketgames.com/terms.ja.html)で決めています。

### v1.1.3 までの版

- v1.1.3 までの StarPocket Client は、GPL-3.0-or-later で配りました。この置き場には置いていません。
- 受け取った人は、その版を GPL のとおり使い続けられます。1.2.0 からの使用許諾は、前の版には当てはまりません。
- v1.1.3 までの Client のソースは、2029 年 11 月 30 日まで、求めがあれば渡します。ほしい版を書いて、[問い合わせのページ](https://support.starpocketgames.com/ja/contact)から知らせてください。

### アプリが自動でつなぐ所と、送るもの

- **最初の画面で同意するまでは、アプリはどこにもつなぎません。**
- **ログインしていない時にアプリが自動でつなぐのは、次の 2 つの受け取りだけです**（ログアウトの送り直しだけは別で、下に書きます）。相手には、ふつうの通信と同じく IP アドレスと、アプリか Aegis の名前・版、決まった案内ページの URL（User-Agent。メンテナンスの状態は `StarPocketClient/<版> (+https://starpocketgames.com/client.ja)`、定義ファイルは `Aegis/1.0 (+https://github.com/wakayamachannel/PocketRoles)`）が届きます。
  - ① メンテナンスの状態: `account.starpocketgames.com` の `GET /status/v1/maintenance`（ログインしていても、ログインの鍵は付けません。Cookie・本文なし）。最初の画面で同意した後、起動した時に 1 回と、起動している間 60 秒ごとに受け取ります。プレイを押した時も、ゲームを起動する前にもう一度受け取ります（多いときは 2 回）。
  - ② Aegis の定義ファイル: アプリを開いた時に 1 回と、そのあと窓を開いた時かプレイを押した時に、前回から 12 時間以上たっていればもう 1 回受け取ります。GitHub の `wakayamachannel/PocketRoles` の `main/aegis/definitions.txt` と `.sig` です（1 つにつき 8 秒で打ち切り）。この PC の情報は送りません。
- **本文を送るのは、本人が押した時の StarPocket アカウントのログインと、ログインしている間の通信だけです**（送る先は `account.starpocketgames.com` の 1 つだけ）。
  - ログインの情報を送るのは、最初の画面に答えて、本人がログインのボタンを押した後だけです。ログインで送るのは、メールアドレスと 6 桁のコード（または Discord の戻りの券）と、同意した規約の版・アプリの名前と版・画面の言語です。二段階の確かめを入れた人は、そのコードと、「この端末を覚える」を選んだかどうかと、前に選んだ PC ではその時の印も送ります。
  - ログインしている間は鍵を付けて、ログインした直後と起動時に、アカウントの状態・運営の引き継ぎへの同意の状態・利用の制限のお知らせを自動で確かめます（表示したお知らせには「見た」を返します）。自分の画像を使っている人は、その画像を受け取ります。フレンドの欄を開いている間は、フレンドの状態と一覧をときどき読み直します（フレンドのアイコンの画像も受け取ります）。本人が押した操作（名前・絵の番号・作り直した PNG、フレンド〈聞かれた人は年齢の答えも〉、二段階の確かめの設定、運営の引き継ぎへの同意）を送ります。
  - ログアウトがサーバーに届かなかった時は、見た目はログアウトのまま鍵を残し、次の起動から 7 日まで、その鍵でログアウトを自動で送り直します（ログインしていない時の自動の通信の、ただ 1 つの例外です）。
  - PC の名前・Windows のユーザー名は送りません。ログインの鍵は、この PC の `%LOCALAPPDATA%\StarPocket\Client\account.dat` に、いまの Windows のユーザーだけが読める形（DPAPI）で置きます。
  - **ログインが要るのはアカウントの機能だけで、ほかはログインしなくても全部使えます。ログインしない Client が `account.starpocketgames.com` につなぐのは、①のメンテナンスの状態だけです。**
- 更新の確かめとダウンロード（MOD・BepInEx）は、ボタンを押した時（または自分でコマンドを動かした時）だけです。取りに行くのは、決まった 5 つの https のホストだけです。
- 画面を描く Microsoft Edge WebView2 ランタイム（Microsoft の部品）は、Windows の診断データの設定と Microsoft のプライバシーに関する声明に従って、Microsoft と通信することがあります。画面そのものは、ネットから何も読み込みません。
- くわしくは[プライバシーポリシー](https://starpocketgames.com/privacy.ja.html)の 3.2・3.9 です。

### 困った時・問い合わせ

- 使い方と困った時: [サポートの StarPocket Client のページ](https://support.starpocketgames.com/ja/products/client)
- 問い合わせ: [問い合わせのページ](https://support.starpocketgames.com/ja/contact)
- セキュリティの問題（悪い人に使われるかもしれない弱いところ）を見つけた時は、Issue などの人に見える所に書かず、問い合わせのページから私たちだけに知らせてください。

PocketRoles と StarPocket Client は、非公式のファン MOD とそのランチャーです。Among Us や Innersloth LLC とは関係ありません。

## English

This is the download place for StarPocket Client, a Windows app for installing, updating and launching games from StarPocket Games LLC. It holds only this README and the zips attached to releases. There is no Client source code here.

Start at the [StarPocket Client page on the official site](https://starpocketgames.com/client.en).

The correct address of this place is `https://github.com/StarPocketGames/starpocket-client-releases`. Check that the GitHub link on the official site's Client page goes to the same address as the page you are viewing. If you see this text at a different address, it is a copy made by someone else. Do not download from there.

### How to install

1. On the official site's StarPocket Client page, press the download button. Downloading `StarPocketClient.zip` from the [latest release](https://github.com/StarPocketGames/starpocket-client-releases/releases/latest) of this place is the same.
2. Check that the zip is genuine (step A under "Checking SHA-256" below).
3. Right-click the zip, choose "Extract All" and extract it. Do not open the exe while the zip is still open.
4. Open `StarPocket Client.exe` in the extracted folder.
5. The blue "Windows protected your PC" screen can appear (it may also not appear). If it appears and shows "More info", click it (on some Windows versions, "Publisher:" and the button that runs the app are shown right away).
6. Check that "App:" shows `StarPocket Client.exe` and that "Publisher:" includes "StarPocket Games LLC", then click the button that runs the app ("Run anyway" after "More info"). On the Japanese Windows screen we checked on 2026-12-02, "Publisher:" showed "JP, Tokyo, Tokyo, StarPocket Games LLC, StarPocket Games LLC" (the text can wrap onto more than one line). The exe carries a Windows code signature. If "Publisher:" is "Unknown publisher", or a name that does not include "StarPocket Games LLC", it is not the real file: do not open it; delete it and download it again from the StarPocket Client page on the official site.

### Requirements

For Windows 10 (1903 or later) and 11. It uses .NET Framework 4.8 and Microsoft Edge WebView2 (both come with Windows 11; on a PC without WebView2, the app shows a button that opens Microsoft's official page).

### Checking SHA-256

**A. Check the zip (most important)**

1. Type "PowerShell" in the Start menu and open Windows PowerShell.
2. Enter the line below and press Enter (if you saved the zip somewhere else, change the path inside the quotes).

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\StarPocketClient.zip"
   ```

3. Compare the `Hash` shown with the SHA-256 on the official site's StarPocket Client page. Upper and lower case do not matter.
4. If even one character differs, do not open the zip. Delete it and download it again from the official site.

The value on the official site is kept apart from GitHub, so this comparison can catch a zip that has been replaced. In Command Prompt, `certutil -hashfile "%USERPROFILE%\Downloads\StarPocketClient.zip" SHA256` gives the same value.

**B. Check the extracted files (`SHA256SUMS.txt`)**

`SHA256SUMS.txt` in the zip lists the SHA-256 of each file in the zip (in the form `value *file name`). It does not contain the value of the zip itself. It also comes from the same place as the zip, so if the zip was replaced, this file may have been replaced too. Do A first.

1. Open the extracted folder, type `powershell` in the address bar and press Enter.
2. Paste the lines below and press Enter. If nothing appears, press Enter once more.

   ```powershell
   $n = @{ OK = 0; NG = 0; MISSING = 0 }
   Get-Content -LiteralPath .\SHA256SUMS.txt -Encoding UTF8 | Where-Object { $_ -match '^[0-9a-fA-F]{64} \*' } | ForEach-Object {
     $want, $name = $_ -split ' \*', 2
     $path = $name.Replace('/', '\')
     $r = 'MISSING'
     if (Test-Path -LiteralPath $path -PathType Leaf) {
       $r = 'NG'
       if ((Get-FileHash -Algorithm SHA256 -LiteralPath $path).Hash -eq $want) { $r = 'OK' }
     }
     $n[$r]++
     "$r  $name"
   }
   "OK $($n.OK) / NG $($n.NG) / MISSING $($n.MISSING)"
   ```

3. The last line shows the counts. If `NG` and `MISSING` are 0 and `OK` is 1 or more, the files are fine. If there is any `NG` (the value differs) or `MISSING` (the file is not there), or if `OK` is 0, do not use them; download the zip again.

This check looks only at the files listed in `SHA256SUMS.txt`. It does not find files that were added later.

### Versions and releases

- This place holds StarPocket Client 1.2.0 and later. Each version has one release, tagged like `v1.2.0`.
- The newest version is the release marked "Latest" under Releases.
- To see the installed version, right-click `StarPocket Client.exe` and open "Properties" → "Details" → "Product version".
- Each release has the Client zip (`StarPocketClient.zip`) and `StarPocketClient.zip.sha256.txt` attached. The "Source code (zip)" and "Source code (tar.gz)" that GitHub adds automatically contain only this README.
- The Client version (such as 1.2.0) and the licence version (such as version 1.0) are separate numbers.

### Licence

- StarPocket Client 1.2.0 and later are distributed under the StarPocket Client Licence, not under the GPL. The current licence is version 1.0.
- Where to read it:
  - On the official site: [日本語](https://starpocketgames.com/client-license.ja) · [English](https://starpocketgames.com/client-license.en) · [简体中文](https://starpocketgames.com/client-license.zh)
  - In the zip: `LICENSE` (the Japanese text). The English translation is `ui\legal\client-license.en.md` and the Chinese translation is `ui\legal\client-license.zh-CN.md`.
  - The Japanese version is the original. The English and Chinese versions are translations.
- In short (this is a summary; the conditions are in the licence itself):
  - You may install the Client that you received from the official site, or from this download page linked from the official site's Client page, on your own PC and use it free of charge.
  - Do not give the zip or the Client to other people, and do not put it anywhere else. Give other people the link to the official site.
  - Selling, lending, modifying, analysing its inside, removing its protections, removing the rights notices and so on are not allowed (except what the law allows).
- The included parts (the Microsoft Edge WebView2 parts, BSD 3-clause, and Feather Icons, MIT) follow their own licences. Their texts are in the `licenses` folder in the zip. For details, see `NOTICE` in the zip.
- PocketRoles (the mod that the Client installs) is GPL-3.0-or-later, and BepInEx is LGPL-2.1. This licence does not apply to them.
- How our services are used is set by the [Terms of Use](https://starpocketgames.com/terms.en.html).

### Versions up to v1.1.3

- StarPocket Client up to v1.1.3 was distributed under GPL-3.0-or-later. Those versions are not in this place.
- People who received those versions can keep using them as the GPL allows. The licence for 1.2.0 and later does not apply to them.
- We will provide the source of the Client up to v1.1.3 on request until November 30, 2029. Tell us which version you need through the [contact page](https://support.starpocketgames.com/en/contact).

### What the app connects to and what it sends

- **Until you agree on the first-run screen, the app connects to nothing.**
- **Without signing in, the app connects by itself to two places only, and only to receive** (apart from re-sending a logout that did not get through; see below). Both get the IP address, as with any connection, and a User-Agent that gives the app's (or Aegis's) name and version and the address of a fixed information page (`StarPocketClient/<version> (+https://starpocketgames.com/client.ja)` for the maintenance status, `Aegis/1.0 (+https://github.com/wakayamachannel/PocketRoles)` for the definitions file).
  - The maintenance status from `account.starpocketgames.com` (`GET /status/v1/maintenance`; no token even when signed in, no cookies, no body): at start after the first-run screen has been agreed to, every 60 seconds while the app runs, and again (twice at most) when Play is pressed, before the game starts.
  - Aegis's signed definitions file from GitHub (`main/aegis/definitions.txt` and `.sig` of `wakayamachannel/PocketRoles`; each is cut off after 8 seconds): once when the app opens, and once more when the window is opened or Play is pressed if 12 hours or more have passed since the last time. Nothing about this PC is sent.
- **The app sends data only for the StarPocket account login that the person starts themselves, and while they are signed in**, and only to `account.starpocketgames.com`.
  - Only after the person has answered the first-run screen and pressed "Log in" themselves does the app send sign-in data: the email address and the 6-digit code, or the Discord return ticket, with the consent version, the client name and version and the screen language; with a second factor, also that code, whether the person chose "Remember this device" and, on a PC remembered before, the remembered-device token.
  - While signed in, the app uses the login token. Right after sign-in and at start, it checks by itself the account, the operator-transfer consent state and notices about limits on the person's use (and acknowledges a notice once it has been shown). It fetches the person's own avatar image if they use one, and reads the friends state and lists again from time to time while the friends panel is open (fetching friends' icon images too). It sends what the person does: profile edits (the chosen name, preset icon or rewritten PNG), friends (including the age answer where it is asked), second-factor settings and consent to the operator transfer.
  - If a logout does not get through, the app shows the person as logged out but keeps the token, and sends the logout again with it by itself at each start for up to 7 days. This is the only automatic request without signing in apart from the two above.
  - The PC name and the Windows user name are not sent. The token is kept in `%LOCALAPPDATA%\StarPocket\Client\account.dat` on this PC, wrapped with DPAPI for the current Windows user.
  - **Everything else works without signing in. A Client that never signs in contacts `account.starpocketgames.com` only for the maintenance status above.**
- Downloads (the mod, BepInEx) and the update check happen only when you press a button (or run the command yourself), and only from an allow-list of five https hosts.
- The Microsoft Edge WebView2 runtime that draws the screens (a Microsoft component) may communicate with Microsoft according to the Windows diagnostic data settings and Microsoft's privacy statement. The screens themselves load nothing from the internet.
- For details, see sections 3.2 and 3.9 of the [Privacy Policy](https://starpocketgames.com/privacy.en.html).

### Help and contact

- How to use the Client and what to do when something goes wrong: [StarPocket Client support page](https://support.starpocketgames.com/en/products/client)
- Contact: [contact page](https://support.starpocketgames.com/en/contact)
- If you find a security problem (a weakness that someone could misuse), do not post it in Issues or anywhere public. Tell only us, through the contact page.

PocketRoles and StarPocket Client are an unofficial fan mod and its launcher, not affiliated with Among Us or Innersloth LLC.

## 简体中文

这里是 StarPocket Client（用于安装、更新和启动 StarPocket Games LLC 游戏的 Windows 应用）的分发仓库。这里只有这个 README 和附在发行版（Release）上的 zip，没有 Client 的源代码。

请从官方网站的 [StarPocket Client 页面](https://starpocketgames.com/client.zh)进入。

这个仓库的正确地址是 `https://github.com/StarPocketGames/starpocket-client-releases`。请确认官方网站 Client 页面上的 GitHub 链接，和你正在查看的页面地址是否相同。如果在其他地址看到这段文字，那是别人复制的副本。请不要从那里下载。

### 安装方法

1. 在官方网站的 StarPocket Client 页面按下载按钮。从这个仓库的[最新发行版](https://github.com/StarPocketGames/starpocket-client-releases/releases/latest)下载 `StarPocketClient.zip` 也一样。
2. 确认 zip 是真的（见下面“确认 SHA-256 的方法”的 ①）。
3. 右键点击 zip，选择“全部解压缩”并解压。不要在 zip 打开的状态下直接打开里面的 exe。
4. 打开解压后的文件夹中的 `StarPocket Client.exe`。
5. 可能会出现蓝色画面“Windows 已保护你的电脑”（也可能不出现）。出现时如果有“更多信息”，请点它（有的 Windows 版本一开始就显示“发布者:”和运行应用的按钮）。
6. 确认“应用:”后面是 `StarPocket Client.exe`，并且“发布者:”中含有“StarPocket Games LLC”，然后点运行应用的按钮（点“更多信息”后是“仍要运行”）。2026-12-02 在日文 Windows 的画面上看到的“发布者:”是“JP, Tokyo, Tokyo, StarPocket Games LLC, StarPocket Games LLC”（有时会折行显示）。exe 带有 Windows 的代码签名。“发布者:”是“未知发布者”，或者是不含“StarPocket Games LLC”的名称时，就不是真正的文件：请不要打开，直接删除，并从官方网站的 StarPocket Client 页面重新下载。

### 运行环境

适用于 Windows 10（1903 以后）／11。使用 .NET Framework 4.8 和 Microsoft Edge WebView2（Windows 11 自带。没有 WebView2 的电脑上，应用会显示打开 Microsoft 官方页面的按钮）。

### 确认 SHA-256 的方法

**① 确认 zip（最重要）**

1. 在开始菜单中输入“PowerShell”，打开 Windows PowerShell。
2. 输入下面这一行并按 Enter（如果 zip 放在别的地方，请把引号里的路径换成那个地方）。

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\StarPocketClient.zip"
   ```

3. 将显示的 `Hash` 与官方网站 StarPocket Client 页面上的 SHA-256 比较。不用在意大小写的不同。
4. 哪怕只有 1 个字不同，也请不要打开，删除后从官方网站重新下载。

官方网站上的值放在和 GitHub 不同的地方，所以用这个方法可以发现被替换的 zip。在命令提示符中运行 `certutil -hashfile "%USERPROFILE%\Downloads\StarPocketClient.zip" SHA256` 也会显示同样的值。

**② 确认解压后的文件（`SHA256SUMS.txt`）**

zip 中的 `SHA256SUMS.txt` 写着 zip 里每个文件的 SHA-256（`值 *文件名` 的形式），不包含 zip 本身的值。而且它和 zip 来自同一个地方，如果 zip 被替换了，它也可能一起被替换了。请先做 ①。

1. 打开解压后的文件夹，在上方的地址栏中输入 `powershell` 并按 Enter。
2. 粘贴下面的内容并按 Enter。如果什么都没有显示，请再按一次 Enter。

   ```powershell
   $n = @{ OK = 0; NG = 0; MISSING = 0 }
   Get-Content -LiteralPath .\SHA256SUMS.txt -Encoding UTF8 | Where-Object { $_ -match '^[0-9a-fA-F]{64} \*' } | ForEach-Object {
     $want, $name = $_ -split ' \*', 2
     $path = $name.Replace('/', '\')
     $r = 'MISSING'
     if (Test-Path -LiteralPath $path -PathType Leaf) {
       $r = 'NG'
       if ((Get-FileHash -Algorithm SHA256 -LiteralPath $path).Hash -eq $want) { $r = 'OK' }
     }
     $n[$r]++
     "$r  $name"
   }
   "OK $($n.OK) / NG $($n.NG) / MISSING $($n.MISSING)"
   ```

3. 最后一行会显示数量。如果 `NG` 和 `MISSING` 都是 0，并且 `OK` 是 1 以上，就没有问题。只要有 1 个 `NG`（值不同）或 `MISSING`（没有该文件），或者 `OK` 是 0，请不要使用，重新下载 zip。

这个确认只检查 `SHA256SUMS.txt` 中列出的文件，不会发现后来添加的文件。

### 版本和发行版

- 这个仓库放置 StarPocket Client 1.2.0 及以后的版本。每个版本建立一个发行版，标签为 `v1.2.0` 的形式。
- 最新的版本是 Releases 中带有“Latest”标记的发行版。
- 已安装的版本，可以右键点击 `StarPocket Client.exe`，在“属性”→“详细信息”的“产品版本”中查看。
- 每个发行版附有 Client 的 zip（`StarPocketClient.zip`）和 `StarPocketClient.zip.sha256.txt`。GitHub 自动附加的“Source code (zip)”和“Source code (tar.gz)”只包含这个 README。
- Client 的版本（如 1.2.0）和使用许可的版本（如版本 1.0）是不同的编号。

### 使用许可

- StarPocket Client 1.2.0 及以后的版本按《StarPocket Client 使用许可》分发，不是 GPL。现在的使用许可是版本 1.0。
- 正文所在的地方：
  - 官方网站：[日本語](https://starpocketgames.com/client-license.ja)・[English](https://starpocketgames.com/client-license.en)・[简体中文](https://starpocketgames.com/client-license.zh)
  - zip 中：`LICENSE`（日文正文）。英文译文是 `ui\legal\client-license.en.md`，中文译文是 `ui\legal\client-license.zh-CN.md`。
  - 日文版为原文，英文和中文是译文。
- 简单来说如下（这是摘要，条件以使用许可的正文为准）：
  - 从官方网站，以及从官方网站 Client 页面所链接的这个分发页面接收的 Client，可以免费安装在自己的电脑上使用。
  - 请不要把 zip 或 Client 交给他人，也不要放在其他地方。请把官方网站的链接告诉其他人。
  - 不得出售、出租、修改、解析内部、去除保护、删除权利标示等（法律允许的范围除外）。
- 一起附带的部件（Microsoft Edge WebView2 的部件〈BSD 3-clause〉和 Feather Icons〈MIT〉）遵循各自的许可证。许可证正文在 zip 中的 `licenses` 文件夹里。详情请看 zip 中的 `NOTICE`。
- Client 安装的 PocketRoles（模组）是 GPL-3.0-or-later，BepInEx 是 LGPL-2.1。本使用许可不适用于它们。
- 我们服务的使用方式由[使用条款](https://starpocketgames.com/terms.zh.html)规定。

### v1.1.3 及以前的版本

- v1.1.3 及以前的 StarPocket Client 以 GPL-3.0-or-later 分发，不放在这个仓库中。
- 接收了这些版本的人，可以按照 GPL 继续使用该版本。1.2.0 起的使用许可不适用于以前的版本。
- v1.1.3 及以前的 Client 的源代码，截至 2029 年 11 月 30 日（含当日），如有要求，我们会提供。请写明需要的版本，通过[咨询页面](https://support.starpocketgames.com/zh-cn/contact)告诉我们。

### 应用自动连接的地方和发送的内容

- **在第一个画面上同意之前，应用不连接任何地方。**
- **未登录时，应用自动连接的只有两处，而且都只是接收**（重新发送没能送达的退出登录除外，见下文）。和普通通信一样，这两处会收到 IP 地址和 User-Agent（应用或 Aegis 的名称和版本，以及固定的说明页面的网址：维护状态为 `StarPocketClient/<版本> (+https://starpocketgames.com/client.ja)`，规则文件为 `Aegis/1.0 (+https://github.com/wakayamachannel/PocketRoles)`）。
  - ① 维护状态：`account.starpocketgames.com` 的 `GET /status/v1/maintenance`（即使已登录也不带令牌、没有 Cookie、没有正文）。在第一个画面上同意之后，启动时 1 次、运行期间每 60 秒 1 次；按下开始游戏时，也会在启动游戏前再接收一次（多的时候 2 次）。
  - ② 反作弊（Aegis）带签名的规则文件：打开应用时 1 次；之后打开窗口或按下开始游戏时，如果距上次已超过 12 小时，再接收 1 次。接收的是 GitHub 上 `wakayamachannel/PocketRoles` 的 `main/aegis/definitions.txt` 和 `.sig`（每个最多 8 秒）。不发送这台电脑的信息。
- **只有用户自己按下的 StarPocket 账号登录，以及登录期间的通信，才会发送内容**（只连接一个主机 `account.starpocketgames.com`）。
  - 只有在回答了第一个画面并自己按下登录按钮之后，应用才发送登录信息。登录时发送用户自己输入的邮箱地址和 6 位验证码（或 Discord 凭据），同时附上同意的文档版本、客户端名称和版本以及界面语言；开启两步验证时，还会发送该验证码和是否选择了“记住此设备”，在以前选择过“记住此设备”的电脑上，还会发送当时收到的标记。
  - 登录之后，用登录令牌作为凭据：在登录后和启动时，自动读取账号、运营移交的同意状态和使用限制的通知（显示通知后回复“已看过”）；使用自己头像图片的人还会读取该图片；打开好友栏期间，会不时重新读取好友状态和列表（也会接收好友的头像图片）；发送用户进行的操作（个人资料〈名称、图标编号、重新制作的 PNG〉、好友〈被问到时也包括年龄的回答〉、两步验证设置、同意运营移交）。
  - 退出登录时如果没有送达服务器，界面上会显示为已退出登录，但令牌会保留，之后 7 天内每次启动时自动带上该令牌重新发送退出登录；这是未登录时自动通信的唯一例外。
  - 不发送电脑名和 Windows 用户名。令牌保存在这台电脑的 `%LOCALAPPDATA%\StarPocket\Client\account.dat`，用 DPAPI 保护，只有当前的 Windows 用户能读取。
  - **不登录也能使用其他全部功能；从未登录的 Client 连接 `account.starpocketgames.com`，只是为了接收上面 ① 的维护状态。**
- 检查更新和下载（模组、BepInEx）只在按下按钮时（或自己运行命令时）进行，而且只从固定的 5 个 https 主机下载。
- 绘制画面的 Microsoft Edge WebView2 运行时（Microsoft 的组件）可能会按照 Windows 的诊断数据设置和 Microsoft 隐私声明与 Microsoft 通信。画面本身不从网络读取任何内容。
- 详情见[隐私政策](https://starpocketgames.com/privacy.zh.html)的 3.2 和 3.9。

### 遇到问题时・咨询

- 使用方法和遇到问题时：[客服的 StarPocket Client 页面](https://support.starpocketgames.com/zh-cn/products/client)
- 咨询：[咨询页面](https://support.starpocketgames.com/zh-cn/contact)
- 发现安全问题（可能被坏人利用的弱点）时，请不要写在 Issue 等公开的地方，请通过咨询页面只告诉我们。

PocketRoles 和 StarPocket Client 是非官方粉丝模组及其启动器，与 Among Us 及 Innersloth LLC 无关。
