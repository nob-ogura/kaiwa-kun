### リアルタイム音声対話Webアプリケーション MVP 設計書

本設計書は、docs/Requirements.md に定義された要件（機能要件/非機能要件/デプロイ要件）を満たすための設計方針と実装概要を示す。


**目次**
- 1. 目的・前提
- 2. 全体構成（アーキテクチャ）
- 3. ユースフロー
- 4. UI設計
- 5. フロントエンド詳細設計
- 6. バックエンド（Cloudflare Workers）設計
- 7. Supabase 設計（認証/DB/RLS）
- 8. 状態管理（ステートマシン）
- 9. エラー/例外処理方針
- 10. 非機能要件への対応
- 11. 計測/ログ出力（開発支援）
- 12. セキュリティ方針
- 13. デプロイ/環境変数
- 14. 今後の拡張（任意）


1. 目的・前提
- 目的: ブラウザ標準の Web Speech API（STT/TTS）と LLM（GPT-4o mini）を組み合わせ、低遅延な音声対話サイクル（音声入力 → テキスト化 → 応答生成 → 音声出力）を検証するMVPを提供する。
- 前提ブラウザ: PC版/Android版 Google Chrome 最新版（要件 FR/NFR 準拠）。サポート外ブラウザでは利用不可メッセージを表示。
- 言語: 日本語固定（STT/TTS/LLMの応答言語）（FR-07）。
- 認証: Supabase Authentication（GitHub）必須（FR-11）。未認証時はコア機能（音声認識）を無効化。
- 利用制限: 1日合計5分（300秒）まで（FR-12）。JSTで日次リセット。
- デプロイ: Cloudflare Workers（バックエンド）。


2. 全体構成（アーキテクチャ）
- クライアント（フロントエンド / Vanilla JS）
  - Web Speech API で音声認識（STT）・音声合成（TTS）を実行。
  - 中間結果/確定結果/対話履歴表示、ボタン状態制御、エラー表示。
  - Supabase（anon key）経由で認証/利用時間の読み書き（RLS下）。
  - Cloudflare Workers 経由で LLM 応答取得（/api/chat）。
- バックエンド（Cloudflare Workers）
  - /api/chat: OpenAI API（GPT-4o mini）への安全なプロキシ。OpenAI API Key を環境変数で保持し秘匿。
  - CORS/入力バリデーション/エラーマッピングを実施。
- Supabase
  - Authentication: GitHub プロバイダ。
  - Database: 利用時間の集計（ユーザー別/日別）。RLS で本人行のみに限定。

構成図（概念）
- ユーザー → フロントエンド（STT/TTS, Supabase Auth/DB, fetch /api/chat） → Cloudflare Workers → OpenAI GPT-4o mini


3. ユースフロー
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
  - 5) Cloudflare Workers へ /api/chat で LLM 応答取得。状態: 処理中（FR-05）。
  - 6) 応答テキストを履歴に追加し、TTS で自動読み上げ。状態: 再生中（FR-06）。再生中は新規入力不可。
  - 7) 再生完了で状態: 待機中。STTアクティブ時間を Supabase に加算（FR-12）。
  - 8) エラー時は要件に定義の文言でトースト/ステータス表示（NFR-11）。
- 履歴クリア
  - 「履歴をクリア」ボタンで画面表示と内部コンテキスト（LLM送信用メッセージ配列）を両方リセット（FR-10）。


4. UI設計
- 画面構成（ミニマルUI / FR-08）
  - ヘッダー: タイトル、ログイン/ログアウトボタン、ユーザー表示（任意）。
  - ステータス表示: 「マイクの許可をしてください」「待機中」「お話しください」「考え中...」「読み上げ中...」「本日の利用上限に達しました」等。
  - コントロール: 「開始/停止」ボタン（状態に応じてラベル/色を切替）。
  - 中間結果エリア: リアルタイム表示（単一行/複数行）。
  - 対話履歴エリア: スクロール可能。ユーザー/アシスタントで見た目を分ける。最大5ターン保持。
  - 履歴クリアボタン。
- レスポンシブ: 主要モバイル幅 ≒375px で崩れない。
- 許可ダイアログ案内（NFR-06）: 初回にマイク利用理由を短文で提示。


5. フロントエンド詳細設計（Vanilla JS）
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
    - 例: [{role:'system', content:'あなたは親切なアシスタントです。日本語で簡潔に応答してください'}, {role:'user', content:'...'}, {role:'assistant', content:'...'}]
  - usage: { usedSeconds: number, remainingSeconds: number, dateJst: string }
- STT 実装要点（FR-02/03/04）
  - Recognition 実体: new (window.SpeechRecognition || window.webkitSpeechRecognition)()
  - 設定: { lang: 'ja-JP', interimResults: true, continuous: true }
  - イベント: onstart, onresult, onspeechend, onend, onerror
  - 中間結果: result イベントで isFinal=false の transcript を集約して表示。
  - 確定結果: isFinal=true の transcript を対話履歴へ追加。最後の確定時点で STT アクティブ時間を集計。
  - 無音検出: speechend もしくは result の間隔で2秒以上無ければ終了判定（NFR-03）。
- TTS 実装要点（FR-06）
  - utterance = new SpeechSynthesisUtterance(text); utterance.lang = 'ja-JP'; utterance.rate = 1.0。
  - 再生開始→状態 'playing'。再生完了→'idle' へ遷移。playing 中は「開始」ボタンを無効。
- LLM 呼び出し（FR-05）
  - /api/chat に messages をPOST。直近最大5ターンを送る。system プロンプトは日本語の簡潔応答を指示。
  - 受信テキストを履歴に追加後、TTS へ。
- 利用時間計測（FR-12）
  - STT の onstart 時刻を記録。onend/確定時に差分秒を加算。
  - usage.js から Supabase に upsert（当日行が無ければ作成）。残り秒（300 - used）をUIへ反映。
  - 残りが 0 以下で 'limited' 状態に遷移し、開始ボタンを無効化。
- ブラウザサポート検出（NFR-04）
  - window.SpeechRecognition/webkitSpeechRecognition と window.speechSynthesis の存在、UserAgent がChrome であることを確認。


6. バックエンド（Cloudflare Workers）設計
- エンドポイント
  - POST /api/chat
    - リクエスト: { messages: Array<{role: 'system'|'user'|'assistant', content: string}> }
    - バリデーション: 配列長（上限: 11要素程度=system+5ターン×2）、role/文字数、content 非空。
    - 応答: { response: string } | { error: string }
  - CORS: 必要な Origin のみ許可（開発時は * 許容可）。POST/OPTIONS を許容。
- OpenAI 連携
  - モデル: GPT-4o mini。チャットスタイル API に messages をそのまま渡す。
  - タイムアウト/再試行: fetch に timeout を設定（例 15s）。HTTP 429/5xx は再試行1回まで。
  - エラー時は { error: '応答の生成に失敗しました' } を返却（NFR-11）。
- 設定/環境変数
  - OPENAI_API_KEY: 必須。Workers の環境変数で保持。
  - （必要に応じて）SUPABASE_URL/SUPABASE_SERVICE_ROLE_KEY: 現MVPでは FE が RLS 下で直接更新するため未使用。サーバ側で将来の集計や定期ジョブに利用可能。


7. Supabase 設計（認証/DB/RLS）
- 認証
  - GitHub プロバイダでログイン/ログアウト。フロントから anon key で `createClient(SUPABASE_URL, SUPABASE_ANON_KEY)`。
  - ログイン状態により UI の有効/無効を切替（FR-11）。
- DB スキーマ（利用時間）
  - テーブル: usage_stats
    - user_id: uuid（auth.users.id 参照）
    - date_jst: date（日付。JSTの当日。ユニークキー user_id+date_jst）
    - used_seconds: integer（既定 0）
    - updated_at: timestamptz（自動更新）
  - インデックス/制約
    - UNIQUE(user_id, date_jst)
  - RLS ポリシー（NFR-10）
    - 有効化: RLS ON
    - SELECT/INSERT/UPDATE: auth.uid() = user_id の行のみ許可
  - 日付（JST）計算
    - FE 側で JST の「今日」を算出（UTC から +9h シフト）して date_jst を生成。
- 主要操作（FE から）
  - 初回読み込み: `select used_seconds from usage_stats where user_id = uid and date_jst = today_jst`
  - upsert: `insert ... on conflict (user_id, date_jst) do update set used_seconds = excluded.used_seconds`
  - 残り秒: `Math.max(0, 300 - used_seconds)`


8. 状態管理（ステートマシン）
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


9. エラー/例外処理方針（NFR-11 準拠）
- 認証エラー: 「GitHubでの認証に失敗しました」
- マイク拒否: 「マイクが許可されませんでした」
- 音声認識エラー（onerror）: 「音声認識でエラーが発生しました」
- 音声入力なし（no-speech）: 「音声入力が検出されませんでした」等の案内
- LLM API エラー: 「応答の生成に失敗しました」
- 利用時間取得/更新エラー: 「利用時間の確認に失敗しました」
- ネットワークエラー: 「ネットワーク接続に問題があります」
- いずれも UI にトースト/ステータスで提示。開発時は console に詳細ログ。


10. 非機能要件への対応
- 低遅延（NFR-01）
  - STT の中間結果を即時描画。DOM 更新は requestAnimationFrame 等で過剰再描画を抑制。
  - 余計な再レンダリングを避けるため、差分更新（前回テキストとの比較）。
- 応答速度（NFR-02）
  - /api/chat の入力を最小化（5ターン制限）。
  - Workers 側で接続/応答タイムアウトと再試行を実装。
- 発話検出（NFR-03）
  - speechend と result の無音時間（2秒）で終了ロジック。AudioContext による高度検出は実装しない。
- ブラウザサポート（NFR-04）
  - 機能検出と UA チェックでガードし、非対応メッセージを表示。
- フィードバック（NFR-05/06）
  - 状態別の明確なUIと、マイク許可理由の短文表示。
- セキュア通信（NFR-07）
  - HTTPS 前提（localhost 開発を除く）。
- データプライバシー/キー保護/RLS（NFR-08/09/10）
  - 音声や個人情報を保存しない。APIキーは Workers で保持。DB は RLS で本人のみアクセス。
- 堅牢性（NFR-11）
  - 想定エラーをUI文言にマップ。Console へ詳細ログ。
- 技術スタック（NFR-12）
  - FE: HTML/CSS/ES6+、依存最小。BE: Cloudflare Workers。


11. 計測/ログ出力（開発支援）
- 指標
  - STTレイテンシ: 発話開始検知→最初の中間結果描画まで。
  - 応答レイテンシ: 確定結果→TTS開始まで（目標10秒）。
- 実装
  - performance.now() で時刻計測し、console.table で一時表示。
  - 本MVPでは永続保存しない。


12. セキュリティ方針
- OpenAI API Key はフロントに出さない（Workers の環境変数）。
- Supabase は anon key をフロントで使用。RLS を厳格化し、user_id=auth.uid() の行に限定。
- CORS で許可 Origin を制限。エラーメッセージは一般化して機密情報を含めない。


13. デプロイ/環境変数
- Cloudflare Workers
  - wrangler.toml 例（概要）
    - routes: /api/*
    - vars/secrets: OPENAI_API_KEY, （将来用途: SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY）
  - 開発: `wrangler dev`
  - 本番: `wrangler deploy`
- フロントエンド（静的配信想定）
  - 環境設定: SUPABASE_URL, SUPABASE_ANON_KEY（公開可能キー）。
- Supabase 事前設定
  - Auth（GitHub プロバイダ有効化）
  - DB: usage_stats テーブル作成 + RLS ポリシー適用


14. 今後の拡張（任意）
- ストリーミング応答（LLM→TTS への逐次読み上げ）
- 音声合成の声種/速度/音量のユーザー設定
- 優先度の高い異常検知（ネットワーク断の早期検出/再接続戦略）
- サーバ側での利用時間集計とアラート（Workers CRON）
- Safari/Samsung Internet などへの対応検証


付録A: Supabase SQL（例）
```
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

create policy "usage_stats_upsert_own"
  on public.usage_stats for insert
  with check ( auth.uid() = user_id );

create policy "usage_stats_update_own"
  on public.usage_stats for update
  using ( auth.uid() = user_id );
```

付録B: /api/chat I/F（例）
```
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

以上。
