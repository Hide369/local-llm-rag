# Windows の WSL で動かす MCP サーバへ、GB10 からピア・ツー・ピアで繋ぐ

Windows 端末の WSL（Ubuntu）で社内資料の MCP サーバ（`rag_mcp_server`）を動かし、
LAN を通さずケーブル1本で直結した GB10 から使う手順である。GB10 には VS Code を入れ、
次の2つの経路で MCP サーバを呼ぶ。

- **REST API**：`curl` や Python から HTTP で直接 `tools/call` を投げる（バッチや動作確認向け）
- **Claude Code**：GB10 の VS Code 拡張（と CLI）に MCP サーバとして登録する

**前提となる作業**

| 対象 | 文書 | 状態 |
| --- | --- | --- |
| WSL 側の RAG | [mcp-server-network.md](mcp-server-network.md) の「サーバ機の準備」1〜3 を WSL の中で行う（PowerShell を bash に読み替える。下の第1部 手順3） | 資料が取り込み済み |
| GB10 の推論 | [claude-code-gb10.md](../claude-code-gb10.md) の1〜3章（LiteLLM か Ollama） | GB10 自身から `/v1/messages` が応答する |
| 直結ケーブル | 済み | 両端の NIC のリンクが上がっている |

## 構成

```text
[GB10（Ubuntu / ARM64）  10.10.10.2]
   ├ VS Code + Claude Code ─┐
   ├ curl / Python ─────────┤ HTTP  http://10.10.10.1:8080/mcp
   └ LiteLLM / Ollama（推論）│ （会話・推論は GB10 の中で閉じる）
                             │
                   ══════ 直結ケーブル ══════
                             │
[Windows 端末  10.10.10.1]   ▼
   └ WSL2（Ubuntu）
       ├ rag_mcp_server  10.10.10.1:8080
       ├ vector_store.sqlite3 / source/
       └ Ollama（bge-m3）※ Windows 側の Ollama でもよい（手順3）
```

本書で使う値は次のとおり。**環境に合わせて読み替える。**

| 項目 | 本書の値 | 備考 |
| --- | --- | --- |
| 直結リンクのサブネット | `10.10.10.0/24` | 社内 LAN（`192.168.1.0/24` など）と重ならない範囲にする |
| Windows 側の IP | `10.10.10.1` | |
| GB10 側の IP | `10.10.10.2` | |
| MCP のポート | `8080` | Windows ネイティブ版を `11434` で動かしている場合（[mcp-server-11434-claude-code.md](mcp-server-11434-claude-code.md)）と衝突させないため別にする |
| WSL のディストリビューション | `Ubuntu` | `wsl -l -v` で確認した名前に置き換える |
| WSL 内のリポジトリ | `~/local-llm-rag` | `/mnt/c/...` 配下には置かない（下記） |

**検索を呼ぶのは GB10 上の Claude Code（または curl / Python）である。** モデルは
「このツールを呼べ」と返すだけで、MCP サーバへは繋がない。検索結果（社内資料の原文）は
直結ケーブル → GB10 と流れてモデルに読まれる。社内 LAN にも外部にも出ない。

## 先に知っておくこと

### WSL2 のサービスは、そのままでは外から見えない

WSL2 は既定で **NAT モード** で動く。WSL の中で `0.0.0.0:8080` に bind しても、
それは WSL の仮想マシンの IP（`172.x.x.x`）で待っているだけで、Windows の NIC
（`10.10.10.1`）には出てこない。Windows 自身の `localhost` へは転送されるが、
他のマシンからは届かない。

外へ出す方法は2つある。

| 方式 | 条件 | 本書 |
| --- | --- | --- |
| **ミラーモード**（`networkingMode=mirrored`） | Windows 11 22H2 以降 | **推奨。** 第1部の方式A |
| NAT のまま `netsh interface portproxy` で転送 | Windows 10 でも可 | 方式B。WSL の IP が起動のたびに変わるため、転送先の更新が要る |

ミラーモードでは WSL が Windows の NIC をそのまま共有するので、WSL の中から
`10.10.10.1` が見え、そこに bind できる。

### 直結リンクは「パブリック」ネットワーク扱いになる

ゲートウェイの無い直結リンクを、Windows は「識別されていないネットワーク」として
**パブリック** プロファイルに入れる。プライベート用に書いたファイアウォール規則は
効かない。本書の規則はプロファイルを `Any` にし、代わりに **送信元を GB10 の IP 1つに
絞る** ことで範囲を限る。

### 認証も暗号化も無い

[mcp-server-network.md](mcp-server-network.md)「何が守られ、何が守られないか」と同じで、
到達できる相手には社内資料の全文を返す。直結ケーブルは物理的に GB10 しか繋がって
いないが、**ミラーモードでは Windows の全 NIC（社内 LAN・Wi-Fi を含む）が WSL と共有
される。** `0.0.0.0` に bind すると社内 LAN 側にも待ち受けが出る。本書では二重に絞る。

1. bind 先を直結リンクの IP（`10.10.10.1`）だけにする
2. ファイアウォールで送信元を `10.10.10.2` だけに絞る

---

# 第1部　Windows 端末（WSL）

## 1. 直結リンクに固定 IP を振る

管理者の PowerShell で、直結ケーブルを挿した NIC の名前を確かめる。

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status, LinkSpeed
```

`Status` が `Up` で、社内 LAN 用ではないものが直結用である。以下 `イーサネット 2` とする。

```powershell
New-NetIPAddress -InterfaceAlias "イーサネット 2" -IPAddress 10.10.10.1 -PrefixLength 24
# ゲートウェイと DNS は設定しない。設定すると既定ルートが直結側へ倒れ、インターネットや社内 LAN が引けなくなる
```

既に IP を振ってある場合は `Get-NetIPAddress -InterfaceAlias "イーサネット 2"` で
確かめ、値が違えば本書の `10.10.10.x` を読み替える。

## 2. WSL をミラーモードにする（方式A）

`%USERPROFILE%\.wslconfig` を開く（無ければ作る）。

```powershell
notepad $env:USERPROFILE\.wslconfig
```

```ini
[wsl2]
networkingMode=mirrored
```

既に `[wsl2]` 節がある場合は、その中に1行足す。保存したら WSL を止めて反映させる。

```powershell
wsl --shutdown
wsl -d Ubuntu -- ip -4 addr
```

出力に `10.10.10.1` が出れば、WSL から直結リンクが見えている。出ない場合は
Windows のバージョン（`winver` で 22H2 以降か）と `.wslconfig` の綴りを確かめる。
ミラーモードが使えない環境では、この手順を飛ばして第1部末尾の「方式B」を使う。

**ミラーモードでは WSL から Windows の `127.0.0.1` が見える。** Windows 側で動かして
いる Ollama（`127.0.0.1:11434` や `127.0.0.1:11500`）を、WSL の MCP サーバからそのまま
使える。NAT モードでは見えない。

## 3. WSL の中に RAG を用意する

ここからは WSL の bash で行う（`wsl -d Ubuntu`）。

```bash
sudo apt update && sudo apt install -y python3-venv git
cd ~
git clone https://github.com/Hide369/local-llm-rag.git
cd local-llm-rag
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

**リポジトリは WSL のファイルシステム（`~` 配下）に置く。** `/mnt/c/App/local-llm-rag`
のような Windows 側を指すと、SQLite のロックが 9P 越しになり遅く、取り込み中の読み取りで
問題を起こしやすい。Windows ネイティブ版と同じ DB を共有したい場合も、コピーして使う。

仮想環境は Linux 用に作り直す。Windows の `myvenv313` は WSL からは使えない
（`Scripts\python.exe` は Windows のバイナリである）。

埋め込みモデル `bge-m3` を引ける Ollama を1つ決める。

| どこの Ollama を使うか | `OLLAMA_HOST` |
| --- | --- |
| Windows 側の Ollama（ミラーモードのみ） | `http://127.0.0.1:11434`（11500 へ移してあれば `:11500`） |
| WSL の中に入れた Ollama | `http://127.0.0.1:11434`。Windows 側も 11434 で動いているとミラーモードではポートが衝突するので、どちらかを止めるか移す |

```bash
export OLLAMA_HOST=http://127.0.0.1:11434   # 上の表で決めた値
curl -s $OLLAMA_HOST/api/tags | grep bge-m3  # 出なければその Ollama で ollama pull bge-m3

# 資料を ~/local-llm-rag/source/ に置いてから
.venv/bin/python -m scripts.ingest_source
```

## 4. 自機だけで起動して確かめる

```bash
cd ~/local-llm-rag
OLLAMA_HOST=http://127.0.0.1:11434 \
  .venv/bin/python -m scripts.rag_mcp_server --http --host 127.0.0.1 --port 8080
```

別の WSL ターミナルから握手（`initialize`）を送る。

```bash
curl -s -X POST http://127.0.0.1:8080/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
```

応答に `local_docs` が含まれれば正しい。**パスは `/mcp` である。** `/` に投げると 404 に
なる。確かめたら Ctrl+C で止める。

## 5. 直結リンクの IP で起動し直す

```bash
OLLAMA_HOST=http://127.0.0.1:11434 \
  .venv/bin/python -m scripts.rag_mcp_server --http --host 10.10.10.1 --port 8080
```

`--host 0.0.0.0` にしないこと。ミラーモードでは社内 LAN 側の NIC にも待ち受けが出る
（「先に知っておくこと」）。`Cannot assign requested address` で落ちる場合は、
手順2の `ip -4 addr` に `10.10.10.1` が出ていない（ケーブルが抜けている・ミラーモードが
効いていない）。

## 6. ファイアウォールを開ける（Hyper-V ファイアウォール）

ミラーモードの WSL への受信は、通常の Windows Defender ファイアウォールではなく
**Hyper-V ファイアウォール** が受け持つ。管理者の PowerShell で、送信元を GB10 だけに
絞った規則を足す。

```powershell
New-NetFirewallHyperVRule -Name "WSL-local-docs-MCP-8080" `
  -DisplayName "WSL local-docs MCP 8080 (GB10 直結のみ)" `
  -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' `
  -Protocol TCP -LocalPorts 8080 -RemoteAddresses 10.10.10.2 -Action Allow

Get-NetFirewallHyperVRule -Name "WSL-local-docs-MCP-8080"
```

`VMCreatorId` の値は WSL を表す固定の ID である。`Get-NetFirewallHyperVVMCreator` で
`WSL` の行に同じ値が出ることを確かめられる。

`-RemoteAddresses` を省略しないこと。省略すると、ミラーされたどの NIC からでも
届く状態になる。

**`Set-NetFirewallHyperVVMSetting -DefaultInboundAction Allow` で全部開ける方法が
よく紹介されているが、使わない。** WSL で動いている全ポートが社内 LAN に出る。

## 7. 常駐させる（systemd）

### 7-1. WSL で systemd を有効にする

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```

既に `/etc/wsl.conf` がある場合は上書きせず、`[boot]` 節に追記する。PowerShell から
`wsl --shutdown` で反映させ、`wsl -d Ubuntu -- systemctl is-system-running` が
`running`（か `degraded`）を返すことを確かめる。

### 7-2. ユニットを登録する

`<user>` は WSL のユーザー名（`whoami`）に置き換える。

```bash
sudo tee /etc/systemd/system/local-docs-mcp.service >/dev/null <<'EOF'
[Unit]
Description=local-docs MCP server (rag_mcp_server, streamable-http)
After=network-online.target
Wants=network-online.target

[Service]
User=<user>
WorkingDirectory=/home/<user>/local-llm-rag
Environment=OLLAMA_HOST=http://127.0.0.1:11434
ExecStart=/home/<user>/local-llm-rag/.venv/bin/python -m scripts.rag_mcp_server --http --host 10.10.10.1 --port 8080
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now local-docs-mcp
systemctl status local-docs-mcp --no-pager
```

`WorkingDirectory` は必須である。`-m` 起動でリポジトリルートが `sys.path` に入る必要が
あり、無いと `ModuleNotFoundError: No module named 'ingest'` で起動に失敗する。

`Restart=always` は、ケーブルが抜けていて `10.10.10.1` が無い状態で起動したときの保険で
ある。リンクが上がれば 10 秒以内に bind し直す。

### 7-3. WSL 自体を起こしておく

**WSL は、使っているターミナルが無くなるとしばらくして止まる。** systemd のサービスが
あっても、Windows の再起動後に誰も WSL を開かなければ起動しない。タスク スケジューラで
WSL を起こしたままにする。管理者の PowerShell で実行する。

```powershell
$action  = New-ScheduledTaskAction -Execute "wsl.exe" -Argument "-d Ubuntu --exec /bin/sh -c `"exec sleep infinity`""
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$set     = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
Register-ScheduledTask -TaskName "WSL keepalive (local-docs MCP)" -Action $action -Trigger $trigger -Settings $set
```

WSL はユーザーごとに動くので、トリガーはそのユーザーの **ログオン時** にしてある。
無人で再起動から復帰させたい場合は、その Windows ユーザーで自動ログオンさせる。
Ollama を Windows 側のトレイアプリで動かしている場合も同じ制約がある
（[mcp-server-network.md](mcp-server-network.md)「6. 常駐させる」）。

再起動して、ログオン後に `wsl -d Ubuntu -- systemctl is-active local-docs-mcp` が
`active` を返すことを確かめる。

## 方式B：ミラーモードが使えない場合（NAT + portproxy）

手順2・5・6 を次で置き換える。

1. WSL の中では `--host 0.0.0.0 --port 8080` で起動する（NAT の内側なので LAN には出ない）
2. Windows 側で、直結リンクの IP から WSL へ転送する。管理者の PowerShell で：

```powershell
$wslIp = (wsl -d Ubuntu -- hostname -I).Trim().Split(" ")[0]
netsh interface portproxy add v4tov4 listenaddress=10.10.10.1 listenport=8080 connectaddress=$wslIp connectport=8080
netsh interface portproxy show v4tov4

New-NetFirewallRule -DisplayName "WSL local-docs MCP 8080 (GB10 直結のみ)" -Direction Inbound `
  -Protocol TCP -LocalAddress 10.10.10.1 -LocalPort 8080 -RemoteAddress 10.10.10.2 -Profile Any -Action Allow
```

**WSL の IP は `wsl --shutdown` や Windows の再起動のたびに変わる。** 変わると転送先が
古いまま残り、GB10 からは接続拒否かタイムアウトに見える。手順7-3 のタスクの後に、
上の `netsh` 2行（`delete v4tov4 listenaddress=10.10.10.1 listenport=8080` で消してから
`add`）を流すスクリプトを登録しておく。

NAT モードの WSL からは Windows 側の `127.0.0.1` の Ollama が見えない。Ollama は WSL の
中に入れる。

---

# 第2部　GB10

作業は GB10 のターミナル（または VS Code の統合ターミナル）で行う。

## 8. 直結リンクに固定 IP を振る

直結ケーブルを挿した NIC の名前を確かめる。

```bash
ip -br link
```

`UP` になっていて、社内 LAN 用ではないものが直結用である。以下 `enP7s7` とする
（GB10 の NIC 名は個体と挿したポートで変わるので、必ず読み替える）。

NetworkManager で固定 IP を振る（DGX OS の既定）。

```bash
sudo nmcli con add type ethernet ifname enP7s7 con-name p2p-windows \
  ipv4.method manual ipv4.addresses 10.10.10.2/24 ipv4.never-default yes ipv6.method disabled
sudo nmcli con up p2p-windows
ip -4 addr show enP7s7
```

`ipv4.never-default yes` を外さないこと。外すと既定ルートが直結側に倒れ、GB10 から
インターネットや社内 LAN が引けなくなる。

## 9. 疎通を確かめる

```bash
ping -c 3 10.10.10.1

curl -s -X POST http://10.10.10.1:8080/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
```

`local_docs` が返れば、経路・WSL・ファイアウォールが揃っている。

| 結果 | 見るところ |
| --- | --- |
| `ping` が通らない | 両端の IP とサブネット、ケーブル。Windows は ICMP を既定で落とすので、ping が通らなくても curl が通れば問題ない |
| `Connection refused` | WSL でサーバが `10.10.10.1:8080` で待っていない（手順5・7）。方式B なら portproxy の転送先が古い |
| タイムアウト | ファイアウォール（手順6、方式B なら `New-NetFirewallRule`）。送信元が `10.10.10.2` になっているか |
| 404 | URL 末尾の `/mcp` の欠落 |

---

# 第3部　REST API で呼ぶ

MCP の HTTP 接続（streamable HTTP）は、JSON-RPC を `POST /mcp` に投げる形である。
決まった順序がある。

1. `initialize` を送る。応答ヘッダの **`Mcp-Session-Id`** を控える
2. `notifications/initialized` を送る（以降すべてにセッション ID を付ける）
3. `tools/list` / `tools/call` を送る
4. 終わったら `DELETE /mcp` でセッションを閉じる（任意）

応答は `Content-Type: text/event-stream`（SSE）で返ることがある。そのときは
`data:` で始まる行の JSON が本体である。

## 10. curl で呼ぶ

```bash
MCP=http://10.10.10.1:8080/mcp
H=(-H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream')

# 1. 握手。ヘッダからセッション ID を取る
SID=$(curl -s -D - -o /dev/null -X POST $MCP "${H[@]}" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"gb10-curl","version":"0"}}}' \
  | awk -F': ' 'tolower($1)=="mcp-session-id"{print $2}' | tr -d '\r')
echo "session: $SID"

# 2. 初期化完了の通知（応答本体は無い。202 が返る）
curl -s -o /dev/null -w '%{http_code}\n' -X POST $MCP "${H[@]}" -H "Mcp-Session-Id: $SID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

# 3. ツール一覧
curl -s -X POST $MCP "${H[@]}" -H "Mcp-Session-Id: $SID" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

# 4. 検索
curl -s -X POST $MCP "${H[@]}" -H "Mcp-Session-Id: $SID" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_documents","arguments":{"query":"有給休暇の付与日数","n_results":5}}}'

# 5. 片付け
curl -s -o /dev/null -X DELETE $MCP -H "Mcp-Session-Id: $SID"
```

`session:` が空のときは、サーバがステートレスで動いている。その場合は以降の
`Mcp-Session-Id` ヘッダを外しても動く。

`tools/call` の結果は `result.content[0].text` に入っている。0件や DB が空のときも、
エラーではなく文言（「ベクトルDBが空です」など）が返る。`result.isError` が `true` の
ときはサーバ側の想定外の例外で、中身は定型文 `Error executing tool search_documents`
しか無い。原因は WSL 側で `journalctl -u local-docs-mcp -n 100` を見る。

## 11. Python から呼ぶ（標準ライブラリのみ）

バッチから使う場合の最小のクライアントである。追加のパッケージは要らない。
GB10 の任意の場所に `mcp_search.py` として置く。

```python
"""GB10 から WSL の local_docs MCP サーバを HTTP で直接呼ぶ。"""
import json
import sys
import urllib.request

MCP_URL = "http://10.10.10.1:8080/mcp"
HEADERS = {
    "Content-Type": "application/json",
    "Accept": "application/json, text/event-stream",
}


def _post(payload, session_id=None):
    headers = dict(HEADERS)
    if session_id:
        headers["Mcp-Session-Id"] = session_id
    req = urllib.request.Request(
        MCP_URL, data=json.dumps(payload).encode(), headers=headers, method="POST"
    )
    with urllib.request.urlopen(req, timeout=120) as res:
        sid = res.headers.get("Mcp-Session-Id") or session_id
        body = res.read().decode("utf-8")
        ctype = res.headers.get("Content-Type", "")
    if not body.strip():
        return sid, None
    if ctype.startswith("text/event-stream"):
        # SSE: data: 行の JSON のうち、最後のものが応答本体
        data = [l[5:].strip() for l in body.splitlines() if l.startswith("data:")]
        return sid, json.loads(data[-1])
    return sid, json.loads(body)


def search(query, n_results=5):
    sid, _ = _post({
        "jsonrpc": "2.0", "id": 1, "method": "initialize",
        "params": {
            "protocolVersion": "2024-11-05", "capabilities": {},
            "clientInfo": {"name": "gb10-python", "version": "0"},
        },
    })
    _post({"jsonrpc": "2.0", "method": "notifications/initialized"}, sid)
    _, res = _post({
        "jsonrpc": "2.0", "id": 2, "method": "tools/call",
        "params": {"name": "search_documents",
                   "arguments": {"query": query, "n_results": n_results}},
    }, sid)
    result = res["result"]
    text = "\n".join(c.get("text", "") for c in result.get("content", []))
    if result.get("isError"):
        raise RuntimeError(text)
    return text


if __name__ == "__main__":
    print(search(" ".join(sys.argv[1:]) or "有給休暇の付与日数"))
```

```bash
python3 mcp_search.py 出張旅費の精算期限
```

タイムアウトを 120 秒にしてあるのは、サーバ起動後の初回検索がリランカーの読み込みで
遅いためである（[mcp-server-network.md](mcp-server-network.md)「制限」で 8.2 秒、
WSL ではそれより延びることがある）。検索はサーバ側で直列化されているので、並列に
投げても速くならない。

---

# 第4部　GB10 の VS Code と Claude Code から呼ぶ

## 12. VS Code と Claude Code を入れる

GB10 は ARM64 の Ubuntu である。VS Code は **arm64 版の .deb** を入れる。

```bash
# https://code.visualstudio.com/download の「.deb」の「Arm64」を取得してから
sudo apt install ./code_*_arm64.deb
```

VS Code で `Ctrl+Shift+X` → 「Claude Code」（発行元 Anthropic）を **Install** する。
統合ターミナルで `claude mcp add` を使うので CLI も入れる。

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
claude doctor
```

モデルの接続先（GB10 の LiteLLM / Ollama）は `~/.claude/settings.json` の `env` に書く。
書き方は [claude-code-gb10.md](../claude-code-gb10.md) の5章と同じで、Windows の
`%USERPROFILE%\.claude\settings.json` が `~/.claude/settings.json` に、
`192.168.1.50` が GB10 自身（`127.0.0.1`）に変わるだけである。

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:4000",
    "ANTHROPIC_AUTH_TOKEN": "<LiteLLM の master_key>"
  }
}
```

LiteLLM を経由せず Ollama を直接指す場合や、モデル名の指定は
[claude-code-gb10.md](../claude-code-gb10.md) と [qwen/](../qwen/) 配下の手順書に従う。

## 13. MCP サーバを登録する

統合ターミナルで実行する。

```bash
claude mcp add --transport http --scope user local_docs http://10.10.10.1:8080/mcp
claude mcp list
```

`local_docs` が **Connected** で出れば正しい。**末尾の `/mcp` を省かないこと。**

`--scope user` にしてあるのは、GB10 上のどのリポジトリで作業していても社内資料を
引けるようにするためである。スコープの違いは [claude-code-vscode.md](../claude-code-vscode.md)
「スコープを選ぶ」にある。

## 14. `~/.claude/CLAUDE.md` に「いつ検索するか」を書く

MCP を登録しただけでは、モデルは `search_documents` を呼ぶとは限らない。
[claude-code-vscode.md](../claude-code-vscode.md) 第4章と同じく、本リポジトリの
[AGENTS.md](../../AGENTS.md) から「社内資料の参照」節を GB10 の `~/.claude/CLAUDE.md` に
貼る（既にファイルがある場合は追記する）。

```bash
mkdir -p ~/.claude && code ~/.claude/CLAUDE.md
```

context7 も使うなら「外部ドキュメントの参照」節も貼る。

## 15. 動作確認

新しい会話を開いて次の順に確かめる。

1. `/mcp` で `local_docs` が **Connected**
2. `/context` の **Memory files** に `~/.claude/CLAUDE.md` が出る
3. 「社内資料で〜を調べて」と頼み、出典つきの原文が返る
4. 資料と無縁の質問では、0件で検索を打ち切り一般知識で答える
5. 社内固有の質問を検索が外したとき、数値を創作しない

**ローカルLLMでは、ツールを呼ぶかどうかがモデルの出来に懸かる。** 接続できているのに
一度も検索しない場合は [mcp-tool-not-called.md](mcp-tool-not-called.md) を見る。
第3部の curl で検索結果が返るなら、サーバと経路は正常で、問題はモデル側である。

---

## 完了の確認

| 確認 | どこで | 期待値 |
| --- | --- | --- |
| `wsl -d Ubuntu -- ip -4 addr` | Windows | `10.10.10.1` が出る（方式A） |
| `systemctl is-active local-docs-mcp` | WSL | `active` |
| `Get-NetFirewallHyperVRule -Name WSL-local-docs-MCP-8080` | Windows | `RemoteAddresses` が `10.10.10.2` |
| 第2部 手順9 の curl | GB10 | `local_docs` が返る |
| 社内 LAN の別PCから `http://<Windowsの社内IP>:8080/mcp` | 別PC | **繋がらない**（bind とファイアウォールが効いている） |
| 第3部 手順10 の `tools/call` | GB10 | 出典つきの原文 |
| `claude mcp list` | GB10 | `local_docs` が Connected |

最後から3行目は必ず確かめること。繋がってしまう場合は、手順5の `--host` が
`0.0.0.0` になっているか、Hyper-V ファイアウォールの既定が Allow になっている。

## うまくいかないとき

| 症状 | 原因と対処 |
| --- | --- |
| Windows 再起動後に GB10 から繋がらない | WSL が起きていない（手順7-3）。ログオンしていないなら WSL も Ollama も動いていない |
| `systemctl status` が `Cannot assign requested address` を繰り返す | `10.10.10.1` が WSL に見えていない。ケーブル・Windows 側の IP・ミラーモードを確かめる |
| 検索が「Ollamaに接続できません」 | `OLLAMA_HOST` の先に Ollama がいない。ミラーモードで Windows 側を使う場合は Windows の Ollama が起動しているか。NAT モードでは Windows 側は見えない |
| 方式B で、ある日突然繋がらなくなった | WSL の IP が変わり、portproxy の転送先が古い。`netsh interface portproxy show v4tov4` と `wsl hostname -I` を見比べる |
| `curl` は通るのに `claude mcp list` が `Failed` | URL の綴り（`/mcp`、IP、ポート）。登録した会話より後に開いた会話でないと効かない |
| GB10 からインターネットが引けなくなった | 直結側の接続にゲートウェイが付いた。`nmcli con mod p2p-windows ipv4.never-default yes` |
| 応答が非常に遅い | リポジトリを `/mnt/c` 配下に置いている（手順3） |

## 元に戻す

```bash
# WSL
sudo systemctl disable --now local-docs-mcp
sudo rm /etc/systemd/system/local-docs-mcp.service && sudo systemctl daemon-reload

# GB10
claude mcp remove --scope user local_docs
sudo nmcli con delete p2p-windows
```

```powershell
# Windows（管理者）
Remove-NetFirewallHyperVRule -Name "WSL-local-docs-MCP-8080"
Unregister-ScheduledTask -TaskName "WSL keepalive (local-docs MCP)" -Confirm:$false
# 方式B を使った場合
netsh interface portproxy delete v4tov4 listenaddress=10.10.10.1 listenport=8080
Remove-NetFirewallRule -DisplayName "WSL local-docs MCP 8080 (GB10 直結のみ)"
# .wslconfig の networkingMode=mirrored を消して wsl --shutdown
```

## 検証状況

第3部の curl と Python は、`mcp==2.2.0` の `MCPServer` を `streamable-http` で起こした
検証用サーバに対して通した（2026-12-14、Linux）。セッションはステートフルで
`Mcp-Session-Id` が返り、`notifications/initialized` は 202、`tools/call` は SSE
（`event: message` / `data: {...}`）で返り、`DELETE` でセッションが閉じることを確認した。

一方、WSL・直結リンク・ファイアウォールを含む実機での通し確認はまだ行っていない。次の点は手元の環境で確かめてから
本文の値を確定させること。

- Hyper-V ファイアウォール規則の `-RemoteAddresses` による送信元の絞り込みが、
  ミラーモードの直結リンクで意図どおり効くか（「完了の確認」の別PCからの試験で見る）
- WSL 上での検索1回の所要時間（Windows ネイティブでの実測は 3.6 秒）
