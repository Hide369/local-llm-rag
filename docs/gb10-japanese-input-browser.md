# GB10のブラウザーで日本語を入力する（再起動後も保つ）

[gb10-japanese-input.md](gb10-japanese-input.md) でIMEを入れ、テキストエディターでは
日本語が打てるようになったのに、**ブラウザー（Gemini などのWebページ）では打てない**、
また**再起動すると打てない状態に戻る**ときの手当て。

> **この文書の位置づけ**
> DGX OS 7（Ubuntu 24.04ベース・`aarch64`・GNOME / Wayland）を前提にした手順である。
> **手元にGB10が無いため実測はしていない。** ブラウザーの種類（Firefox / Chrome /
> Chromium）と入れ方（snap / deb）、IME（ibus / fcitx5）の組み合わせで手当てが変わる
> ので、必ず[1節](#1-いまどうなっているかを確かめる)で現物を見てから進めること。

## 目次

- [0. 症状から分かること](#0-症状から分かること)
- [1. いまどうなっているかを確かめる](#1-いまどうなっているかを確かめる)
- [2. 方針：GNOMEでは ibus-mozc に一本化するのが近道](#2-方針gnomeでは-ibus-mozc-に一本化するのが近道)
- [3. ブラウザーごとの手当て](#3-ブラウザーごとの手当て)
- [4. 恒久化：再起動しても戻らないようにする](#4-恒久化再起動しても戻らないようにする)
- [5. 再起動して確かめる](#5-再起動して確かめる)
- [6. トラブルシュート](#6-トラブルシュート)
- [出典](#出典)

## 0. 症状から分かること

|症状|分かること|
|---|---|
|テキストエディターでは打てる|IME（Mozc）本体と切り替えキーは動いている。入れ直しは要らない|
|ブラウザーだけ打てない|ブラウザーがIMEに繋がっていない。繋ぐ経路の問題である|
|再起動すると戻る|直したときの操作の一部が、そのセッション限りのもの（端末での `export`、手で起動した `ibus restart` / `fcitx5`、端末から付けた起動フラグ）だった|

GNOME（Wayland）でアプリがIMEに繋がる経路は大きく2本ある。

- **Wayland の経路（text-input-v3）**：アプリ → GNOME（mutter）→ IME。GNOME は
  この経路を **ibus のD-Busプロトコル**で IME に渡す。fcitx5 は ibus のふりをする
  ことで（ibus フロントエンド）この経路に乗る。
- **XWayland の経路（X11互換）**：アプリが `XMODIFIERS` や GTK の IM モジュール
  （`GTK_IM_MODULE`）を読んで IME へ直接つなぐ。

テキストエディター（`gnome-text-editor`、GTK4）は前者で何もしなくても繋がる。
ブラウザーは版と起動方法によってどちらの経路を使うかが変わり、そこで外れることが多い。

## 1. いまどうなっているかを確かめる

GB10のデスクトップで**端末を開いて**（SSH越しではなく）実行する。SSH越しだと
セッション種別や環境変数がデスクトップのものと違って見える。

```bash
# (a) セッション種別。wayland か x11 か
echo "$XDG_SESSION_TYPE"

# (b) どのIMEが選ばれていて、実際に動いているか
im-config -m                      # 1行目がシステム既定、2行目以降が利用者の選択
cat ~/.xinputrc 2>/dev/null
pgrep -a 'ibus-daemon|fcitx5'     # 両方出たら取り合いになっている（2節）

# (c) IMまわりの環境変数。端末の値と、GUIアプリが受け取る値の両方を見る
env | grep -E 'GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS|INPUT_METHOD'
systemctl --user show-environment | grep -E 'GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS'
grep -E 'IM_MODULE|XMODIFIERS' /etc/environment ~/.config/environment.d/*.conf ~/.profile ~/.bashrc 2>/dev/null

# (d) ブラウザーの種類と入れ方（snap か deb か）
xdg-settings get default-web-browser
snap list 2>/dev/null | grep -Ei 'firefox|chromium'
dpkg -l | grep -Ei 'google-chrome|firefox|chromium' | awk '{print $1, $2, $3}'

# (e) 自動起動の登録
ls /etc/xdg/autostart ~/.config/autostart 2>/dev/null | grep -Ei 'ibus|fcitx|im-launch'
```

ブラウザーの中からも確かめる。**いま開いているウィンドウがどちらの経路で描かれて
いるか**が分かる。

|ブラウザー|開くURL|見る項目|
|---|---|---|
|Chrome / Chromium|`chrome://gpu`|`Ozone platform` が `wayland` か `x11` か|
|Chrome / Chromium|`chrome://version`|版（140以降は既定でWaylandで動く）と `Command Line`（付いている起動フラグ）|
|Firefox|`about:support`|`Window Protocol` が `wayland` か `xwayland` か|

結果を次の表に当てはめて、2節・3節のどこを読むか決める。

|(b) のIME|(d) のブラウザー|読むところ|
|---|---|---|
|ibus|Firefox|[3.1](#31-firefoxsnap-版deb-版とも)|
|ibus|Chrome / Chromium|[3.2](#32-chrome--chromium)|
|fcitx5|どれでも|まず[2節](#2-方針gnomeでは-ibus-mozc-に一本化するのが近道)。fcitx5のまま行くなら[3.3](#33-fcitx5-のまま使う場合)|
|両方動いている|どれでも|[2節](#2-方針gnomeでは-ibus-mozc-に一本化するのが近道)で片方に寄せる|

## 2. 方針：GNOMEでは ibus-mozc に一本化するのが近道

GNOME の Wayland 経路は ibus のプロトコルで IME と話す（0節）。ibus-mozc ならこの経路に
そのまま乗るので、**環境変数をほとんど足さずに** Wayland 版の Firefox・Chrome まで
繋がる。fcitx5 は GNOME 上でも動くが、ブラウザーごとに XWayland へ逃がす・IMモジュール
を指定する・候補窓の位置のために拡張機能（Kimpanel）を入れる、と手当てが増える
（[Fcitx の Wayland 解説](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland)の GNOME の節）。

gb10-japanese-input.md の「A（ibus-mozc）を試し、駄目なら B（fcitx5）」で fcitx5 に
移っていて、かつブラウザーで詰まっているなら、ここで ibus-mozc に戻すことを勧める。

```bash
sudo apt install -y ibus-mozc
im-config -n ibus
```

fcitx5 のときに `/etc/environment` へ足した3行（`GTK_IM_MODULE=fcitx` /
`QT_IM_MODULE=fcitx` / `XMODIFIERS=@im=fcitx`）は**消す**。残すと、ibus に戻したあとも
アプリが居ない fcitx を探しに行く。

```bash
sudo cp /etc/environment /etc/environment.bak
sudo sed -i -E '/^(GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS)=/d' /etc/environment
cat /etc/environment   # 3行が消えていること
```

fcitx5 のパッケージは残っていても、`im-config` が ibus を指していれば起動しない。
取り合いを確実に避けたいなら外す（`sudo apt remove fcitx5`）。

入力ソースに Mozc が入っていることを確かめる（`gsettings` の値は dconf に保存されるので
再起動で消えない）。

```bash
gsettings get org.gnome.desktop.input-sources sources
# ('ibus', 'mozc-jp') が含まれていること。無ければ gb10-japanese-input.md の3節A
```

ここで**一度ログアウトして入り直す**（再起動でもよい）。環境変数と im-config の選択は
ログインのときにしか読まれない。

## 3. ブラウザーごとの手当て

各手当てのあとは、ブラウザーを**すべてのウィンドウを閉じて**から開き直す。Chrome は
ウィンドウを閉じても裏で残ることがあるので `pkill -f chrome` / `pkill -f chromium`
で落としてから起動する。

### 3.1 Firefox（snap 版・deb 版とも）

Firefox は現行版では Wayland で動き、GNOME + ibus なら Wayland 経路でそのまま繋がる。
繋がらないときは次の順に見る。

1. `about:support` の `Window Protocol` が `wayland` であること。`xwayland` なら
   環境変数 `MOZ_ENABLE_WAYLAND=1` を[4.2](#42-環境変数はenvironmentdに置く)の方法で入れる。
2. [1節](#1-いまどうなっているかを確かめる) (c) で `GTK_IM_MODULE=fcitx` などが残って
   いないこと。残っていれば2節のとおり消して再ログインする。
3. **snap 版**は、ホスト側に入れた GTK の IM モジュール（fcitx 用など）を読めないことが
   ある。`GTK_IM_MODULE` で IM モジュールを指定して繋ぐ経路は snap 版では効かないと考え、
   Wayland 経路（ibus）で繋ぐ。
4. それでも駄目なら、新しいプロファイルで試して（`about:profiles` → 新しいプロファイル
   を作成 → 新しいウィンドウで起動）、プロファイル側の問題かを切り分ける。

### 3.2 Chrome / Chromium

Chrome / Chromium は 140 以降、既定で Wayland で動く。Wayland のときは IME への繋ぎ方を
起動フラグか `chrome://flags` で選ぶ必要があり、ここが外れているとエディターでは打てる
のにブラウザーでは打てない、という今回の症状になる。

**手当て1：Wayland 経路（text-input-v3）を使う（ibus ならまずこれ）**

`chrome://flags` を開き、`wayland` で検索して次を設定し、`Relaunch` で再起動する。
`chrome://flags` の設定はプロファイルに保存されるので、**再起動しても残る**。

|フラグ|設定|
|---|---|
|`Wayland text-input-v3`（`#wayland-text-input-v3`）|`Enabled`|
|`Preferred Ozone platform`（`#ozone-platform-hint`、残っている版のみ）|`Wayland` または `Auto`|

版によってはフラグ名が違う、または既定で有効になっていて項目自体が無い。見つからない
ときは起動フラグで同じことをする（恒久化は[4.3](#43-ブラウザーの起動フラグは-desktop-に書く)）。

```bash
google-chrome --ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3
# Chromium なら chromium（snap 版は chromium、deb 版は chromium-browser の場合がある）
```

**手当て2：XWayland 経路に逃がす（手当て1で駄目なとき）**

X11 として動かすと、Chrome は `XMODIFIERS` / GTK の IM モジュール経由で IME に繋ぐ。

```bash
# ibus の場合
XMODIFIERS=@im=ibus GTK_IM_MODULE=ibus google-chrome --ozone-platform=x11
```

これで打てたら、この起動方法を[4.3](#43-ブラウザーの起動フラグは-desktop-に書く)で
恒久化する（または `chrome://flags` の `Preferred Ozone platform` を `X11` にする）。

`--enable-wayland-ime` と `--gtk-version=4` は**どちらか一方だけ**使う。両方付けると
取り合う（[Fcitx の Wayland 解説](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland)）。

### 3.3 fcitx5 のまま使う場合

2節の ibus への一本化をしない場合の手当て。Fcitx 公式が GNOME 向けに勧める構成は次の
とおりである。

1. GTK は環境変数ではなく設定ファイルで fcitx を指定する（`GTK_IM_MODULE` は**設定
   しない**）。

   ```bash
   sudo apt install -y fcitx5-frontend-gtk3 fcitx5-frontend-gtk4 fcitx5-frontend-qt5
   mkdir -p ~/.config/gtk-3.0 ~/.config/gtk-4.0
   printf '[Settings]\ngtk-im-module=fcitx\n' >> ~/.config/gtk-3.0/settings.ini
   printf '[Settings]\ngtk-im-module=fcitx\n' >> ~/.config/gtk-4.0/settings.ini
   gsettings set org.gnome.settings-daemon.plugins.xsettings overrides "{'Gtk/IMModule':<'fcitx'>}"
   ```

   `settings.ini` が既にあって `[Settings]` 節を持っているなら、追記ではなくその節に
   `gtk-im-module=fcitx` の1行だけを足す（節が2つになるのを避ける）。

2. 環境変数は `XMODIFIERS=@im=fcitx` と `QT_IM_MODULE=fcitx` だけにする
   （[4.2](#42-環境変数はenvironmentdに置く)の置き場所に書く）。

3. **Chrome は XWayland で、`GTK_IM_MODULE=fcitx` を付けて起動する**。

   ```bash
   GTK_IM_MODULE=fcitx google-chrome --ozone-platform=x11
   ```

   これを[4.3](#43-ブラウザーの起動フラグは-desktop-に書く)で `.desktop` に書いて恒久化
   する。Wayland のまま使う `--gtk-version=4` もあるが、変換候補の窓の位置がずれ、
   GNOME では拡張機能 Kimpanel を入れないと直らない。

4. Firefox は Wayland 経路で、fcitx5 の ibus フロントエンド経由で繋がる。snap 版では
   3.1の3のとおり IM モジュール経由は効かないと考える。

## 4. 恒久化：再起動しても戻らないようにする

「再起動すると戻る」の原因は、**ログインのたびに自動で行われる場所**に設定が書かれて
いないことである。次の表で、自分が直したときにやった操作がどれに当たるかを見て、右の
置き場所に移す。

|直したときにやった操作|再起動で消える理由|恒久化する場所|
|---|---|---|
|`ibus restart` / `ibus-daemon -drx` / `fcitx5 -d` を手で実行|手で起こしたプロセスは再起動で消える|[4.1](#41-imeの自動起動) im-config と autostart|
|端末で `export GTK_IM_MODULE=...` などを実行|その端末と、そこから起動したアプリにしか効かない|[4.2](#42-環境変数はenvironmentdに置く) `~/.config/environment.d/`|
|`~/.bashrc` に `export ...` を書いた|`.bashrc` は端末を開いたときにしか読まれず、ドックやアプリ一覧から起動したブラウザーには届かない|[4.2](#42-環境変数はenvironmentdに置く) `~/.config/environment.d/`|
|端末から `google-chrome --...` と起動フラグを付けて起動|ドックやアプリ一覧から起動するとフラグが付かない|[4.3](#43-ブラウザーの起動フラグは-desktop-に書く) `chrome://flags` か `.desktop`|
|ログイン画面で「Ubuntu on Xorg」を選んだ|（利用者ごとに記憶されるので通常は消えない）|変更不要。1節 (a) で毎回確認|

### 4.1 IMEの自動起動

`im-config -n <ibus|fcitx5>` が書く `~/.xinputrc` と、`im-config` が入れる自動起動
（`/etc/xdg/autostart/im-launch.desktop`）によって、ログインのたびに選んだ IME が起動する。
手で起動していたなら、次で選択を書き直す。

```bash
im-config -n ibus      # fcitx5 のまま使うなら im-config -n fcitx5
cat ~/.xinputrc        # run_im ibus（または fcitx5）の行があること
ls /etc/xdg/autostart | grep -Ei 'im-launch|ibus|fcitx'
```

`im-launch.desktop` も IME 側の自動起動も見当たらないときだけ、利用者の自動起動に置く。

```bash
mkdir -p ~/.config/autostart
# fcitx5 の場合（パッケージが入れるデスクトップファイルを写す）
cp /usr/share/applications/org.fcitx.Fcitx5.desktop ~/.config/autostart/
```

ibus は GNOME（gnome-shell）が自分で起動するので、ibus の自動起動を足す必要はない。

### 4.2 環境変数は environment.d に置く

GNOME（Wayland）のGUIアプリは、ログイン時に systemd の利用者セッションが読む
`~/.config/environment.d/*.conf` の値を受け取る。ここに書いた値はドックから起動した
ブラウザーにも届く。

**ibus に一本化した場合**は、原則として何も書かなくてよい。Firefox を Wayland で動かす
必要があったときだけ次を置く。

```bash
mkdir -p ~/.config/environment.d
cat > ~/.config/environment.d/90-japanese-input.conf <<'EOF'
# ブラウザーで日本語を入力するため（docs/gb10-japanese-input-browser.md）
MOZ_ENABLE_WAYLAND=1
EOF
```

**fcitx5 のまま使う場合**（3.3）は次を置く。`GTK_IM_MODULE` は書かない。

```bash
mkdir -p ~/.config/environment.d
cat > ~/.config/environment.d/90-japanese-input.conf <<'EOF'
# fcitx5 を GNOME / Wayland で使うため（docs/gb10-japanese-input-browser.md）
XMODIFIERS=@im=fcitx
QT_IM_MODULE=fcitx
EOF
```

書いたら再ログインし、GUIアプリが受け取る値として見えることを確かめる。

```bash
systemctl --user show-environment | grep -E 'XMODIFIERS|QT_IM_MODULE|MOZ_ENABLE_WAYLAND'
```

同じ変数を `/etc/environment`・`~/.profile`・`~/.bashrc` にも書いていると、どれが勝つか
が分かりにくくなる。**置き場所は environment.d の1か所にまとめ**、他から消す。
複数の利用者で共有するGB10で全員に効かせたいときだけ `/etc/environment` を使う。

### 4.3 ブラウザーの起動フラグは .desktop に書く

`chrome://flags` で済んだならそれで恒久化は終わっている（設定はプロファイルに残る）。
起動フラグや環境変数が要った場合は、アプリ一覧・ドックが使う `.desktop` を利用者側に
写して書き換える。`~/.local/share/applications/` に同じ名前のファイルを置くと、
システム側（`/usr/share/applications/`）より優先され、ブラウザーを更新しても上書き
されない。

```bash
mkdir -p ~/.local/share/applications

# Chrome（deb 版）の場合
cp /usr/share/applications/google-chrome.desktop ~/.local/share/applications/
# Chromium（snap 版）の場合
# cp /var/lib/snapd/desktop/applications/chromium_chromium.desktop ~/.local/share/applications/

grep -n '^Exec=' ~/.local/share/applications/google-chrome.desktop
```

`Exec=` の行は**複数ある**（通常起動・新しいウィンドウ・シークレットウィンドウ）。
すべてに同じフラグを足す。3.2の手当て1で済んだ場合の例：

```bash
sed -i -E 's#^Exec=/usr/bin/google-chrome-stable#Exec=/usr/bin/google-chrome-stable --ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3#' \
  ~/.local/share/applications/google-chrome.desktop
grep -n '^Exec=' ~/.local/share/applications/google-chrome.desktop   # 全行に付いたこと
```

環境変数も要る場合（3.2の手当て2、3.3の3）は `env` を前に置く。

```
Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 %U
```

`sed` の置換元（`/usr/bin/google-chrome-stable`）は、上の `grep` で見えた実際の `Exec=` に
合わせること。書き換えたら反映させ、**ドックに固定してあるアイコンは一度外して付け直す**
（古い `.desktop` を指したままのことがある）。

```bash
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

既定のブラウザーとして別アプリ（Geminiのリンクを開くメールなど）から起動されるときも、
この `.desktop` が使われる。

## 5. 再起動して確かめる

**手で何も起動せずに**確かめないと、恒久化できたかは分からない。

1. `sudo reboot` で再起動し、ログインする。
2. 端末を開く前に、ドック（またはアプリ一覧）からブラウザーを起動する。
3. 次の3か所で、切り替えキー（ibus は `Super`+`Space`、fcitx5 は `Ctrl`+`Space`）を
   押して「にほんご」と打ち、変換候補が出て確定できることを見る。
   - ブラウザーのアドレスバー（ブラウザー自身のUI）
   - Google 検索の入力欄（Webページの普通の入力欄）
   - Gemini の入力欄（リッチテキストの入力欄）
4. 打てたら端末で次を実行し、結果を控えておく（次に壊れたときの比較用）。

```bash
echo "$XDG_SESSION_TYPE"; im-config -m; pgrep -a 'ibus-daemon|fcitx5'
systemctl --user show-environment | grep -E 'IM_MODULE|XMODIFIERS|MOZ_ENABLE_WAYLAND'
```

**3つとも通り、再起動をまたいでも通るまで「直った」と呼ばないこと。** アドレスバーでは
打てるがページ内で打てない、のようにばらつくときは6節を見る。

## 6. トラブルシュート

|症状|原因|対処|
|---|---|---|
|エディターでは打てるがブラウザーでは打てない|ブラウザーが Wayland で動いていて IME の繋ぎ方が未設定|3.2の手当て1（`chrome://flags` の text-input-v3）、駄目なら手当て2|
|ログイン直後は打てず、`ibus restart` すると打てる|ibus が起動していない／fcitx5 と取り合っている|1節 (b)。`im-config -n ibus` で選び直し、fcitx5 を外す（2節）|
|再起動すると打てなくなる|設定がその場限りの場所にある|4節の表で置き場所を移す|
|端末から起動したブラウザーでは打てるが、ドックからだと打てない|フラグ・環境変数が端末にしか無い|4.2 / 4.3。ドックのアイコンを付け直す|
|`.desktop` を書き換えたのに効かない|`Exec=` の一部しか変えていない／ドックが古い `.desktop` を指している／Chrome が裏で残っている|全 `Exec=` 行を確認、アイコンを付け直す、`pkill -f chrome` してから起動|
|snap 版 Firefox / Chromium だけ打てない|snap 版はホストの GTK IM モジュールを読めないことがある|Wayland 経路（ibus）で繋ぐ（2節）。駄目なら deb 版への入れ替えを検討|
|変換はできるが候補の窓が離れた場所に出る|`--gtk-version=4` を使っている（GNOME の仕様）|手当て1か2に替える。fcitx5 なら Kimpanel 拡張|
|アドレスバーでは打てるが Gemini のページ内では打てない|ページ側の問題、または拡張機能が入力を奪っている|シークレットウィンドウ（拡張機能が無効）で試す。Google 検索欄でも打てないかで切り分ける|
|`chrome://flags` に該当の項目が無い|その版では既定で有効になったか、名前が変わった|起動フラグで指定し、4.3で恒久化|

## 出典

- [Fcitx — Using Fcitx 5 on Wayland](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland)（GNOME では `GTK_IM_MODULE` を設定せず `settings.ini` と `Gtk/IMModule` で指定すること、`XMODIFIERS` / `QT_IM_MODULE`、Chrome を XWayland + `GTK_IM_MODULE=fcitx` で動かすこと、`--enable-wayland-ime` と `--gtk-version=4` は一方だけ、GNOME の候補窓には Kimpanel。2025-09 時点の版を参照）
- [Chromium — Make WaylandTextInputV3 enabled by default](https://chromium.googlesource.com/chromium/src/+/e48954bdc391fcba2fd20a5a40a8a16332cf1638)（Wayland では GTK IME ではなく text-input-v3 を既定にした変更。`chrome://flags` で手動有効化されていた）
- [Chromium — Add wayland-text-input-v3 chrome flag](https://chromium.googlesource.com/chromium/src/+/4ecfdbd7eed2491c1a753d0fb1482841c9214c49)（`chrome://flags` の項目の由来）
- [OMG! Ubuntu — Chrome 140 Wayland auto detection](https://omgubuntu.co.uk/2025/08/chrome-140-wayland-auto-detection-linux)（Chrome 140 から `--ozone-platform-hint` が既定で `auto`）
- [ArchWiki — Chromium](https://wiki.archlinux.org/title/Chromium)（Wayland での IME 関連フラグ）
- [Snapcraft forum — Compatibility with CJKV input method frameworks](https://forum.snapcraft.io/t/compatibility-with-cjkv-input-method-frameworks/7788)（snap 版アプリと入力メソッドの相性）
- [Google — Bringing Chrome to ARM64 Linux devices](https://blog.google/chromium/bringing-chrome-to-arm64-linux-devices/)（arm64 Linux 向け Chrome。DGX Spark 向けに NVIDIA と協力）
- 関連: [gb10-japanese-input.md](gb10-japanese-input.md)（IME・フォント・ロケールの導入）
