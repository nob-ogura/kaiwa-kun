### **リアルタイム音声対話Webアプリケーション MVP 設計書**

本設計書は、docs/Requirements.md に定義された要件（機能要件/非機能要件/デプロイ要件）を満たすための設計方針と実装概要を示す。

**目次**
- 1. 目的・前提
- 2. 全体構成（アーキテクチャ）
- 3. ユースフロー
- 4. UI設計
- 5. フロントエンド詳細設計
- 6. バックエンド（Google Cloud Run）設計
- 7. Supabase 設計（認証/DB/RLS）
- 8. 状態管理（ステートマシン）
- 9. エラー/例外処理方針
- 10. 非機能要件への対応
- 11. 計測/ログ出力（開発支援）
- 12. セキュリティ方針
- 13. デプロイ/環境変数
- 14. 今後の拡張（任意）


1. **目的・前提**
   - 目的: ブラウザ標準の Web Speech API（STT/TTS）と LLM（Groq API）を組み合わせ、低遅延な音声対話サイクル（音声入力 → テキスト化 → 応答生成 → 音声出力）を検証するMVPを提供する。
   - 前提ブラウザ: PC版 Google Chrome 最新版（要件 FR/NFR 準拠）。サポート外ブラウザでは利用不可メッセージを表示。
   - 言語: 日本語固定（STT/TTS/LLMの応答言語）（FR-07）。
   - 認証: Supabase Authentication（GitHub）必須（FR-11）。未認証時はコア機能（音声認識）を無効化。
   - 利用制限: 1日合計5分（300秒）まで（FR-12）。JSTで日次リセット。
   - デプロイ: フロントエンドは Cloudflare Workers 経由で静的アセットを配信し、バックエンドは Google Cloud Run にデプロイする。


2. **全体構成（アーキテクチャ）**
   - クライアント（フロントエンド / Vanilla JS）
     - Web Speech API で音声認識（STT）・音声合成（TTS）を実行。
     - 中間結果/確定結果/対話履歴表示、ボタン状態制御、エラー表示。
     - Supabase（anon key）経由で認証/利用時間の読み書き（RLS下）。
     - Google Cloud Run 上のバックエンド経由で LLM 応答を取得（/api/chat）。
   - 静的配信（Cloudflare Workers）
     - HTML/CSS/JS を配信し、環境変数（Supabase anon key 等）を注入。
     - HTTPS 提供・キャッシュ制御。
   - バックエンド（Google Cloud Run）
     - /api/chat: Groq API への安全なプロキシ。APIキーは環境変数または Secret Manager で管理。
     - CORS/入力バリデーション/エラーマッピングを実施。
   - Supabase
     - Authentication: GitHub プロバイダ。
     - Database: 利用時間の集計（ユーザー別/日別）。RLS で本人行のみに限定。

   構成図（概念）
   - ユーザー → フロントエンド（STT/TTS, Supabase Auth/DB, fetch /api/chat） → Google Cloud Run（/api/chat） → Groq API


3. **ユースフロー**
   - 初期表示
     - ブラウザ機能検出（STT/TTS/Chrome）。非対応なら「このブラウザはサポートされていません」を表示（NFR-04）。
     - Supabase セッション確認。未ログインなら「GitHubでログインしてください」を表示し、開始ボタンは無効。
     - 認証済みなら当日利用残り時間を取得して表示。
   - ログイン/ログアウト
     - 「GitHubでログイン」→ Supabase Auth フロー → セッション確立後に残り時間表示を更新。
     - ログアウトでセッション破棄、コア機能を無効化。
   - 音声対話（1ターン）
     - 1) ユーザーが「開始」クリック（FR-01）。利用残 > 0 を確認。状態: 待機中 → 認識中。
     - 2) STT 開始（continuous: true, interimResults: true, lang: ja-JP）（FR-02）。
     - 3) 中間結果をリアルタイム表示（FR-03）。
     - 4) 発話終了/2秒無音で確定判定。確定テキストを対話履歴に追加（最大5ターン保持）（FR-04）。
     - 5) Google Cloud Run（/api/chat）へ fetch し、Groq API から LLM 応答を取得。状態: 処理中（FR-05）。
     - 6) 応答テキストを履歴に追加し、TTS で自動読み上げ。状態: 再生中（FR-06）。再生中は新規入力不可。
     - 7) 再生完了で状態: 待機中。STTアクティブ時間を Supabase に加算（FR-12）。
     - 8) エラー時は要件に定義の文言でトースト/ステータス表示（NFR-11）。
   - 履歴クリア
     - 「履歴をクリア」ボタンで画面表示と内部コンテキスト（LLM送信用メッセージ配列）を両方リセット（FR-10）。


4. **UI設計**
   - 画面構成（ミニマルUI / FR-08）
     - ヘッダー: タイトル、ログイン/ログアウトボタン、ユーザー表示（任意）。
     - ステータス表示: 「マイクの許可をしてください」「待機中」「お話しください」「考え中...」「読み上げ中...」「本日の利用上限に達しました」等。
     - コントロール: 「開始/停止」ボタン（状態に応じてラベル/色を切替）。
     - 中間結果エリア: リアルタイム表示（単一行/複数行）。
     - 対話履歴エリア: スクロール可能。ユーザー/アシスタントで見た目を分ける。最大5ターン保持。
     - 履歴クリアボタン。
   - レスポンシブ: 主要モバイル幅 ≒375px で崩れない。
   - 許可ダイアログ案内（NFR-06）: 初回にマイク利用理由を短文で提示。


5. **フロントエンド詳細設計（Vanilla JS）**
   - ファイル構成（例）
     - index.html: UI要素/スクリプト読み込み。
     - styles.css: 状態別にボタン/ステータスの色を変更。
     - app.js: アプリのエントリ/状態管理/イベント結線。
     - stt.js: Web Speech API ラッパ（認識開始/停止/イベント購読）。
     - tts.js: SpeechSynthesis ラッパ（読み上げ/中断/イベント）。
     - api.js: /api/chat 呼び出し。入力/出力の型検証とエラーマッピング。
     - auth.js: Supabase 認証（GitHub）/セッション管理。
     - usage.js: 利用時間の取得/加算（RLS 下で upsert）。
     - ui.js: DOM 更新/トースト表示/ボタン活性制御。
   - 主要データ構造
     - appState: 'unsupported' | 'unauthenticated' | 'idle' | 'recognizing' | 'processing' | 'playing' | 'limited' | 'error'
     - messages: LLM送信用メッセージ配列（最大5ターン分を保持）。
       - *6ターン目以降は、最も古いユーザーとアシスタントの応答ペアを削除する（FIFO）。*
       - 例: `[{role:'system', content:'...'}, {role:'user', content:'...'}, {role:'assistant', content:'...'}]`
     - usage: `{ usedSeconds: number, remainingSeconds: number, dateJst: string }`
   - STT 実装要点（FR-02/03/04）
     - Recognition 実体: `new (window.SpeechRecognition || window.webkitSpeechRecognition)()`（標準 API を優先し、未サポート時に `webkitSpeechRecognition` へフォールバック）
     - 設定: `{ lang: 'ja-JP', interimResults: true, continuous: true }`
     - イベント: onstart, onresult, onspeechend, onend, onerror
     - 中間結果: result イベントで isFinal=false の transcript を集約して表示。
     - 確定結果: isFinal=true の transcript を対話履歴へ追加。最後の確定時点で STT アクティブ時間を集計。
     - 無音検出: speechend もしくは result の間隔で2秒以上無ければ終了判定（NFR-03）。
   - TTS 実装要点（FR-06）
     - *`window.speechSynthesis` の存在を確認した上で利用する。*
     - `utterance = new SpeechSynthesisUtterance(text); utterance.lang = 'ja-JP'; utterance.rate = 1.0;`
     - 再生開始→状態 'playing'。再生完了→'idle' へ遷移。playing 中は「開始」ボタンを無効。
   - LLM 呼び出し（FR-05）
     - /api/chat に messages をPOST。直近最大5ターンを送る。system プロンプトは日本語の簡潔応答を指示。
     - 受信テキストを履歴に追加後、TTS へ。
   - 利用時間計測（FR-12）
     - STT の onstart 時刻を記録。onend/確定時に差分秒を加算。
     - usage.js から Supabase に upsert（当日行が無ければ作成）。残り秒（300 - used）をUIへ反映。
     - 残りが 0 以下で 'limited' 状態に遷移し、開始ボタンを無効化。
   - ブラウザサポート検出（NFR-04）
     - `window.SpeechRecognition`/`webkitSpeechRecognition` と `window.speechSynthesis` の存在、UserAgent がChrome であることを確認。


6. **バックエンド（Google Cloud Run）設計**
   - エンドポイント
     - POST /api/chat
       - リクエスト: `{ messages: Array<{role: 'system'|'user'|'assistant', content: string}> }`
       - バリデーション: 配列長（上限: 11要素程度=system+5ターン×2）、role/文字数、content 非空。
       - 応答: `{ response: string } | { error: string }`
     - CORS: 開発・本番それぞれのフロントエンド Origin のみ許可。POST/OPTIONS を許容し、プリフライト応答を実装。
   - Groq API 連携
     - エンドポイント: `https://api.groq.com/openai/v1/chat/completions`（想定）。
     - モデル: Groq が提供する日本語対応モデル（例: `llama-3.1-70b-versatile`）。会話履歴をそのまま渡す。
     - *タイムアウト/再試行: バックエンドからGroq APIへのfetchにタイムアウト（例 15s）を設定。429/5xx系エラーの場合は指数バックオフで1回再試行する。再試行後も失敗した場合はエラー応答を返す。*
     - エラー時は `{ error: '応答の生成に失敗しました' }` を返却し、ログには詳細を残す（NFR-11）。
   - 設定/環境変数
     - GROQ_API_KEY: 必須。Cloud Run の環境変数または Secret Manager で保持。
     - （将来用途）SUPABASE_SERVICE_ROLE_KEY: バックグラウンド集計等を行う場合に使用。現行フローでは不要。


7. **Supabase 設計（認証/DB/RLS）**
   - 認証
     - GitHub プロバイダでログイン/ログアウト。フロントから anon key で `createClient(SUPABASE_URL, SUPABASE_ANON_KEY)`。
     - ログイン状態により UI の有効/無効を切替（FR-11）。
   - DB スキーマ（利用時間）
     - テーブル: `usage_stats`
       - `user_id`: uuid（`auth.users.id` 参照）
       - `date_jst`: date（日付。JSTの当日）
       - `used_seconds`: integer（既定 0）
       - `updated_at`: timestamptz（自動更新）
     - *インデックス/制約*
       - *PRIMARY KEY (`user_id`, `date_jst`) - これにより `(user_id, date_jst)` の組み合わせのユニーク性が保証される。*
     - RLS ポリシー（NFR-10）
       - 有効化: RLS ON
       - SELECT/INSERT/UPDATE: `auth.uid() = user_id` の行のみ許可
     - *日付（JST）計算*
       - *FE 側で JST の「今日」を算出（UTC から +9h シフト）して `date_jst` を生成。（注: この方法はクライアントPCの時刻設定に依存するが、MVPの範囲ではこのシンプルさを優先する）*
   - 主要操作（FE から）
     - 初回読み込み: `select used_seconds from usage_stats where user_id = uid and date_jst = today_jst`
     - upsert: `insert ... on conflict (user_id, date_jst) do update set used_seconds = excluded.used_seconds`
     - 残り秒: `Math.max(0, 300 - used_seconds)`


8. **状態管理（ステートマシン）**
   - 状態集合
     - unsupported（非対応ブラウザ）
     - unauthenticated（未認証）
     - idle（待機中）
     - recognizing（認識中）
     - processing（処理中/LLM呼出し）
     - playing（再生中/TTS）
     - limited（上限到達）
     - error（致命的エラー）
   - 遷移の要点（抜粋）
     - unauthenticated → idle: 認証成功
     - idle → recognizing: 開始クリック（残り秒>0, マイク許可OK）
     - recognizing → processing: 確定結果が出た
     - processing → playing: LLM応答受領
     - playing → idle: 読み上げ完了
     - any → limited: 残り秒=0
     - any → error: 想定外エラー
     - *error → idle: エラー通知をユーザーが確認後（例: トーストを閉じる、OKボタンを押すなど）*


9. **エラー/例外処理方針（NFR-11 準拠）**
   - 認証エラー: 「GitHubでの認証に失敗しました」
   - マイク拒否: 「マイクが許可されませんでした」
   - 音声認識エラー（onerror）: 「音声認識でエラーが発生しました」
   - 音声入力なし（no-speech）: 「音声入力が検出されませんでした」等の案内
   - LLM API エラー: 「応答の生成に失敗しました」
   - 利用時間取得/更新エラー: 「利用時間の確認に失敗しました」
   - ネットワークエラー: 「ネットワーク接続に問題があります」
   - いずれも UI にトースト/ステータスで提示。開発時は console に詳細ログ。


10. **非機能要件への対応**
    - 低遅延（NFR-01）
      - STT の中間結果を即時描画。DOM 更新は `requestAnimationFrame` 等で過剰再描画を抑制。
      - 余計な再レンダリングを避けるため、差分更新（前回テキストとの比較）。
    - 応答速度（NFR-02）
      - /api/chat の入力を最小化（5ターン制限）。
      - Cloud Run 側で接続/応答タイムアウトと再試行を実装。
    - 発話検出（NFR-03）
      - `speechend` と result の無音時間（2秒）で終了ロジック。AudioContext による高度検出は実装しない。
    - ブラウザサポート（NFR-04）
      - 機能検出と UA チェックでガードし、非対応メッセージを表示。
    - フィードバック（NFR-05/06）
      - 状態別の明確なUIと、マイク許可理由の短文表示。
    - セキュア通信（NFR-07）
      - HTTPS 前提（localhost 開発を除く）。
    - データプライバシー/キー保護/RLS（NFR-08/09/10）
      - 音声や個人情報を保存しない。Groq APIキーは Cloud Run で保持し、DB は RLS で本人のみアクセス。
    - 堅牢性（NFR-11）
      - 想定エラーをUI文言にマップ。Console へ詳細ログ。
    - 技術スタック（NFR-12）
      - FE: HTML/CSS/ES6+、依存最小。BE: Google Cloud Run（Node.js 等の軽量フレームワーク）。


11. **計測/ログ出力（開発支援）**
    - 指標
      - STTレイテンシ: 発話開始検知→最初の中間結果描画まで。
      - 応答レイテンシ: 確定結果→TTS開始まで（目標10秒）。
    - 実装
      - `performance.now()` で時刻計測し、`console.table` で一時表示。
      - 本MVPでは永続保存しない。


12. **セキュリティ方針**
    - Groq API Key はフロントに出さない（Cloud Run の環境変数または Secret Manager）。
    - Supabase は anon key をフロントで使用。RLS を厳格化し、`user_id=auth.uid()` の行に限定。
    - CORS で許可 Origin を制限。エラーメッセージは一般化して機密情報を含めない。


13. **デプロイ/環境変数**
    - フロントエンド（Cloudflare Workers）
      - 開発: `wrangler dev` で静的アセットをローカル配信。`.dev.vars` に `SUPABASE_URL` / `SUPABASE_ANON_KEY` を設定。
      - 本番: `wrangler deploy`。Cloudflare ダッシュボードまたは `wrangler secret put` で本番用環境変数を登録。
      - 役割: 静的アセット配信、環境変数注入、HTTPS 提供。
    - バックエンド（Google Cloud Run）
      - 開発: Docker コンテナとしてローカル実行（例: `docker compose up backend`）。`.env` に `GROQ_API_KEY` を設定。
      - 本番: `gcloud run deploy` でデプロイ。機密情報は Cloud Run の環境変数か Secret Manager に格納。
      - CORS: 開発用オリジン（http://localhost:xxxx）と本番用オリジン（https://<workers>.dev）を許可。
    - *Supabase 事前設定*
      - *Auth（GitHub プロバイダ有効化、リダイレクトURL登録）: 開発環境（例: `http://localhost:xxxx`）と本番環境（例: `https://your-app.workers.dev`）の両方のリダイレクトURLを、Supabase および GitHub の OAuth アプリケーション設定に登録する。*
      - DB: `usage_stats` テーブル作成 + RLS ポリシー適用。


14. **今後の拡張（任意）**
    - ストリーミング応答（LLM→TTS への逐次読み上げ）
    - 音声合成の声種/速度/音量のユーザー設定
    - 優先度の高い異常検知（ネットワーク断の早期検出/再接続戦略）
    - サーバ側での利用時間集計とアラート（Cloud Run jobs + Cloud Scheduler）
    - Safari/Samsung Internet などへの対応検証


**付録A: Supabase SQL（例）**
```sql
-- usage_stats テーブル
create table if not exists public.usage_stats (
  user_id uuid not null references auth.users(id) on delete cascade,
  date_jst date not null,
  used_seconds integer not null default 0,
  updated_at timestamptz not null default now(),
  constraint usage_stats_pkey primary key (user_id, date_jst)
);

-- RLS
alter table public.usage_stats enable row level security;

create policy "usage_stats_select_own"
  on public.usage_stats for select
  using ( auth.uid() = user_id );

create policy "usage_stats_insert_own"
  on public.usage_stats for insert
  with check ( auth.uid() = user_id );

create policy "usage_stats_update_own"
  on public.usage_stats for update
  using ( auth.uid() = user_id );
```

**付録B: /api/chat I/F（例）**
```json
POST /api/chat
Content-Type: application/json

{
  "messages": [
    {"role": "system", "content": "あなたは親切なアシスタントです。日本語で簡潔に応答してください"},
    {"role": "user", "content": "こんにちは"}
  ]
}

-- 200 OK
{"response": "こんにちは！今日はどんなご用件ですか？"}

-- 4xx/5xx
{"error": "応答の生成に失敗しました"}
```
