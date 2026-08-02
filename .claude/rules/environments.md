# environments.md — 環境定義

> 実際の値（プロジェクトID、URL、キー）はステップ4で確定する。シークレットはリポジトリにコミットせず、`.env`（gitignore）/ EAS Secrets / Functions config で管理すること。

## 環境一覧（実態・2026-07-14現在）

**実際に稼働しているFirebaseプロジェクトは`tasogare-diary-project`の1つのみ**（`web/.env.local`・`worker/wrangler.jsonc`の`vars.FIREBASE_PROJECT_ID`で確認）。dev/staging/prodの環境分離は行っていない。ローカル開発も本番相当のこの1プロジェクトに対して行う。

`.firebaserc`には`staging`/`prod`のプロジェクトエイリアス（`tasogare-diary-staging`/`tasogare-diary-prod`）が定義されているが、**対応するFirebaseプロジェクト自体が作成されておらず未使用**。同様に`worker/wrangler.jsonc`の`env.staging`はコメントアウトされたサンプルのままで有効化されていない。将来、実際に環境分離が必要になった時点で、これらの雛形を使って個別プロジェクトを作成する想定（下表はその際の設計イメージ。実在するものではない）。**実際に稼働中の`tasogare-diary-project`には`default`エイリアスを追加済み**（2026-07-28。以前はエイリアス自体が無く、`--project`指定を忘れると意図しないプロジェクト（未作成の`staging`/`prod`）を操作しようとしてエラーになる、または将来別名を追加した際に誤操作する余地があったための対策）。

**Firestoreセキュリティルールのデプロイ状況（2026-07-28）**: `firestore.rules`（uidスコープの本人限定read/write）は元々リポジトリには存在していたが、実際の`tasogare-diary-project`へは一度もデプロイされておらず、Firebase既定の「テストモード」ルール（全世界に公開・作成から30日で自動失効）のままだった。Firebaseから「4日後にクライアントアクセスが拒否される」という警告メールが届いたことを契機に、`npx firebase-tools deploy --only firestore:rules --project tasogare-diary-project`でリポジトリの`firestore.rules`を実際にデプロイし解消した。**今後`firestore.rules`を変更した場合も、コミットするだけでは本番へ反映されない（別途デプロイが必要）ことに注意**。

| 環境 | 用途 | Firebase プロジェクト | AI API |
|---|---|---|---|
| （実態） | 開発・検証・本番すべて | `tasogare-diary-project`（実在・唯一稼働中） | Gemini 無料枠キー（共通） |
| `dev`（将来案） | ローカル開発 | `tasogare-diary-dev`（未作成・想定） | dev キー |
| `staging`（将来案） | 検証・社内配布 | `tasogare-diary-staging`（`.firebaserc`にエイリアスのみ存在・未作成） | staging キー |
| `prod`（将来案） | 本番 | `tasogare-diary-prod`（`.firebaserc`にエイリアスのみ存在・未作成） | prod キー |

## API ベース URL（実態＋想定）

| 種別 | 実態（単一プロジェクト） | staging（将来案・未構築） | prod（将来案・未構築） |
|---|---|---|---|
| AI 連携プロキシ（Cloudflare Worker） | `http://localhost:8787`（`wrangler dev`）／本番デプロイ済みURL | `https://tasogare-diary-claude-proxy-staging.<subdomain>.workers.dev`（想定） | `https://tasogare-diary-claude-proxy.<subdomain>.workers.dev`（想定） |
| Gemini API | `https://generativelanguage.googleapis.com`（Worker 経由で呼び出し。クライアントから直叩きしない） | 同左 | 同左 |
| Web ダッシュボード（Firebase Hosting） | `http://localhost:3000`（Next.js dev）／本番デプロイ済みURL | `https://staging.tasogare-diary.app`（想定） | `https://tasogare-diary.app`（想定） |

> **重要**: AI API キーはクライアントに埋め込まず、必ずサーバ側プロキシ（Cloudflare Worker）経由で呼び出す（[constraints.md](constraints.md) のプライバシー方針参照）。

## AI モデル設定（確定事項 U-12・2026-07-09 改定: 無料運用のため Gemini へ変更）

用途別にモデルを使い分け、環境変数（Secrets/vars）で差し替え可能にする（[api-contract.md](../../docs/api-contract.md) 第1.3節）。

> **プロバイダ変更の経緯**: 当初 Anthropic（Claude Haiku 4.5 / Sonnet 5）を採用していたが、**課金を発生させず無料枠で運用したい**というユーザー方針により、**Google Gemini API（Gemini Developer API・無料枠）**に変更した。将来アプリが軌道に乗る／AI 能力に不満が出た場合は Anthropic 等の有料 API へ戻す可能性がある（`worker/src/llm/` にプロバイダ抽象化済み。実装1ファイル追加＋セレクタ分岐追加で移管できる設計）。

| 用途 | モデル（既定） |
|---|---|
| 連想語提案 / AI対話 / 調整 | `gemini-3.1-flash-lite`（低遅延・低コスト） |
| 日記文生成 / 週次・月次まとめ | `gemini-3.5-flash`（品質優先） |

> モデル ID は環境変数（例: `GEMINI_MODEL_INTERACTIVE` / `GEMINI_MODEL_GENERATE`）で上書き可能とし、dev/staging/prod で切り替えられるようにする。

## AI 実接続プロキシ（Phase2・Cloudflare Workers）

**Firebase は Spark プラン（無料枠）を維持する**方針のため、AI 連携は **Firebase Functions ではなく Cloudflare Workers 経由**で呼び出す（クライアント直叩き禁止）。Firebase Functions（Cloud Functions）は世代を問わず Blaze プラン必須のため採用しない。実装は `worker/`（別 npm プロジェクト・TypeScript／Cloudflare Workers ランタイム）。詳細・デプロイ手順は [worker/README.md](../../worker/README.md)。

- **Gemini API キー**は Cloudflare の Secret に保持（`wrangler secret put GEMINI_API_KEY`）。**リポジトリ／`.env`／クライアントには置かない**（[constraints.md](constraints.md)）。
- **認証**: Firebase Callable の `context.auth` は使えないため、クライアントが取得した **Firebase ID トークン**を `Authorization: Bearer` で送り、Worker 側がサードパーティ JWT ライブラリ（`jose`）で検証する（`worker/src/auth.ts`）。Firebase 側は **Spark プランのまま**（Firestore/Authentication のみ使用、Functions は使わない）。
- モデルは Worker の環境変数 `GEMINI_MODEL_INTERACTIVE` / `GEMINI_MODEL_GENERATE`（上表・`wrangler.jsonc` の `vars`）で差し替え可能。
- クライアントは `isClaudeWorkerConfigured`（`EXPO_PUBLIC_CLAUDE_WORKER_URL` の有無、`src/services/claudeWorker/config.ts`）により **モック（未設定）↔ Worker（設定済）** を自動切替する（`src/services/diaryApi.ts`）。ディレクトリ名・関数名に `claudeWorker` を残しているが、裏側の LLM プロバイダとは独立させている（`worker/README.md` 参照）。

## デバイス要件

- **iOS**: iOS 15 以上を想定
- **Android**: Android 8（API 26）以上を想定
- Expo SDK は最新安定版を採用（実装開始時に確定）
- 開発は Expo Go / Development Build いずれも可。ネイティブモジュール導入時は Development Build に切替。

## 環境切り替え

- `app.config.ts` の `extra` + `process.env.APP_ENV` で環境を分岐する想定
- Firebase 設定は環境ごとに読み分ける（[.claude/skills/firebase](../skills/firebase) 参照）

## Firebase クライアント設定（Phase2・匿名認証）

**当面はアプリ配布しない**前提のため、認証は **Firebase 匿名認証（JS SDK）** を採用（開発ビルド／Apple Developer Program 不要・Expo Go 可）。ただし**将来、任意のタイミングでアプリ配布も考慮する**ため、認証は差し替え可能なプロバイダ抽象で実装し、配布時に Apple/Google サインイン（匿名アカウントへのリンク昇格）へ拡張できるようにしておく。

- クライアント設定は環境変数 `EXPO_PUBLIC_FIREBASE_*` から読み込む（[.env.example](../../.env.example)、`src/services/firebase/config.ts`）。**公開可能なクライアント値のみ**で、シークレットは含めない。
- 値が揃うと `isFirebaseConfigured=true` となり、認証がローカル匿名 → Firebase 匿名認証へ自動で切り替わる（`src/services/auth`）。
- **セットアップ手順**:
  1. Firebase Console で無料プロジェクト作成（環境ごと推奨: dev/staging/prod）
  2. 「ウェブアプリ」を追加し `firebaseConfig` を取得
  3. Authentication → Sign-in method → **匿名（Anonymous）を有効化**
  4. 取得値を `.env`（gitignore 済み）に設定 → 再起動で Firebase 匿名認証に切替
- Apple/Google サインインは、恒久アカウントが要る段階（設定画面のWeb連携QR/バックアップ）で **匿名アカウントへリンク**して昇格する。**昇格ロジックは実装済み**（`firebaseAuthProvider.linkWith`＝`linkWithCredential`、`authStore.linkAccount`、設定画面（`SettingsScreen`）の導線。`credential-already-in-use` 等のエラーは `AuthLinkError` に写像）。
- **ネイティブの資格情報取得（Apple/Google サインインUI）も実装済み**（`src/services/auth/nativeCredentialSource.ts`＝中核ロジック＝ネイティブ非依存で単体テスト可能／`src/services/auth/nativeCredentialSourceInstall.ts`＝実モジュール束ね＋`installNativeCredentialSource()`）。実装は `expo-apple-authentication`＋`expo-crypto`（Apple。生 nonce→SHA256→署名→`identityToken`＋rawNonce）と `@react-native-google-signin/google-signin`（Google。`idToken`＋accessToken）。`OAuthCredentialSource` シーム（`credentialSource.ts`）越しに `setCredentialSource` で差し込む。
- **有効化には開発ビルドが必要**（下記のためネイティブモジュールが要る。Expo Go では未適用）:
  1. `app.config.ts` に config plugin（`expo-apple-authentication`／`@react-native-google-signin/google-signin`）と `ios.usesAppleSignIn: true` を設定できる。iOS の `pod install` で `AppCheckCore`（`@react-native-google-signin` 由来）が `GoogleUtilities`/`RecaptchaInterop` の未モジュール化を理由に失敗する場合があるため、`expo-build-properties`（`{ ios: { useFrameworks: 'static' } }`）を追加して解消済み（`ios/` は prebuild のたびに再生成されるため `Podfile` 直接編集ではなく config plugin 経由で対応）。
  - **Apple サインインは既定で無効**（有料 Apple Developer Program が必須で、無料の Personal Team だと `com.apple.developer.applesignin` entitlement 付きの provisioning profile を作成できずビルド自体が失敗するため。当面は Google のみで検証する方針）。`EXPO_PUBLIC_APPLE_SIGNIN_ENABLED=1`（または `true`）を設定したときのみ `ios.usesAppleSignIn`・`expo-apple-authentication` プラグインを含める。**このフラグは `app.config.ts`（ビルド設定）と `nativeCredentialSourceInstall.ts`（クライアント実行時の可用性判定）の両方で同じ1つを参照する**必要がある — `AppleAuthentication.isAvailableAsync()` は entitlement の有無を見ず OS 対応のみで `true` を返すため、ビルド側だけ無効化してクライアント側のガードを忘れると「表示されるが押すと必ず失敗するボタン」になる（実機検証で発覚・reviewer 指摘で修正）。
  - **`expo-apple-authentication` は `plugins` 配列に列挙していなくても entitlement を注入する**（package root の `app.plugin.js` が `@expo/prebuild-config` の `versionedExpoSDKPackages` 経由でユーザーの `plugins` 解決より後段に自動適用されるため。実機検証で確認）。そのため無効時は `plugins` から外すだけでなく、`withEntitlementsPlist`（`expo/config-plugins`）で `com.apple.developer.applesignin` を明示的に `delete` する追加のプラグイン（`app.config.ts` の `withoutAppleSignInEntitlement`）で確実に除去している。
  2. Google は `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID`（webClientId＝Firebase 用 idToken 取得）を `.env` に設定（[.env.example](../../.env.example)）。未設定なら Google は利用不可。**iOS はさらに `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID`（iosClientId）が必須**——`GoogleService-Info.plist` を使わない構成のため、未設定だと `GoogleSignin.configure()` 自体が呼ばれず Google が利用不可のまま（`nativeCredentialSourceInstall.ts` の `googleConfigured` 判定。未設定のまま `configure()` を呼ぶと `RNGoogleSignin: failed to determine clientID` でクラッシュする）。加えて `EXPO_PUBLIC_GOOGLE_IOS_URL_SCHEME`（同じ iOS 用 OAuth クライアントの逆順クライアントID）を設定すると `app.config.ts` が config plugin の `iosUrlScheme` に渡す（リダイレクト受け取りに必要）。この2つはいずれも同じ Firebase Console の iOS アプリ用 OAuth クライアントから取得する別々の値（逆順か否か）で、Android ではどちらも不要。**さらに `EXPO_PUBLIC_FIREBASE_IOS_APP_ID`（Firebase **iOS アプリ**の App ID。`EXPO_PUBLIC_FIREBASE_APP_ID` は Web アプリの App ID で別物）も必須**——`@react-native-google-signin` の新しい iOS SDK（AppCheck連携）は、上記の逆順クライアントIDとは別に、この App ID から派生した URL scheme（`:` を `-` に置換し `app-` を付けた形。例: `app-1-1234567890-ios-abcdef1234567890`）の登録も要求する。未設定のまま試すと `account.google.com` で404になる（`app.config.ts` の `withGoogleSignInAppIdUrlScheme` が `withInfoPlist` で `CFBundleURLTypes` に追加登録する。実機検証で発覚）。**`EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID` にこの派生 URL scheme 文字列を誤って設定してしまうミスに注意**（実機検証で実際に混同が発生し 404 の原因になった。`EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID` には `GoogleService-Info.plist` の `CLIENT_ID`＝`....apps.googleusercontent.com` で終わる値を設定する）。
  3. **起動エントリでの `installNativeCredentialSource()` 呼び出しは配線済み**（`index.ts` → `src/services/auth/nativeAuthBootstrap.ts` の `bootstrapNativeCredentialSource()`）。`.env` に **`EXPO_PUBLIC_ENABLE_NATIVE_AUTH=1`（または `true`）** を設定した開発/配布ビルドでのみ有効化される。bootstrap はネイティブモジュールを**静的 import せず**、フラグが真のときだけ `nativeCredentialSourceInstall` を**動的 require**するため、App.tsx／Expo Go 既定バンドルにネイティブモジュール（`expo-apple-authentication`／`@react-native-google-signin`）を引き込まない（Metro の require は遅延評価。フラグ未設定の Expo Go では評価されず起動が壊れない）。
  - フラグ未設定（既定＝Expo Go）では bootstrap は何もせず `canLinkAccount()` は false のまま＝導線非表示。**Expo Go では本フラグを設定しないこと**（ネイティブモジュールを評価して起動が壊れるため）。Firebase Console 側で Apple/Google プロバイダの有効化（Apple は Apple Developer の「Sign in with Apple」構成）が別途必要。
  - **Web（Expo Web / ブラウザ）は対象外**——`@react-native-google-signin`／`expo-apple-authentication` は Web 実装を持たないため、`bootstrapNativeCredentialSource()` は `Platform.OS === 'web'` のときフラグの真偽に関わらず何もしない。Web での恒久アカウント化は QRペアリング（モバイル側の QR を Web で読む導線）を使う。この Platform ガードが無いと、Web で本フラグを有効にした際に `RNGoogleSignIn: ... Web support is only available to sponsors` 警告→`PLAY_SERVICES_NOT_AVAILABLE` で失敗する（実機検証で発覚）。

## ネイティブ Firebase 移行設定（Phase1〜6実装・実機検証完了・`@react-native-firebase`）

Firestore のオフライン永続キューを得るため、認証・Firestore アクセスを Firebase JS SDK からネイティブ SDK（`@react-native-firebase/app` / `/auth` / `/firestore`）へ移行済み（設計・手順の正は [docs/migration-react-native-firebase.md](../../docs/migration-react-native-firebase.md)）。既存の「ネイティブ資格情報取得」と同じく **フラグで開発/配布ビルドのみ有効化し、Expo Go / Web は現行の JS SDK 経路のまま**にする。

- **有効化フラグ**: `.env` に `EXPO_PUBLIC_USE_NATIVE_FIREBASE=1`（または `true`）。`app.config.ts` が `@react-native-firebase/app`（+ `auth`）の config plugin と下記 `googleServicesFile` を有効時のみ含める（`firestore` は config plugin を持たない）。**未設定ではプラグインを含めない**ため、ネイティブ設定ファイルが無くても prebuild は通り、現行動作に影響しない。**Expo Go では設定しないこと**。**フェーズ7（移行計画書第7章）**: 既存匿名ユーザーのuid継続・Apple/Googleリンク昇格・オフライン書込→復帰後自動同期のいずれも実機検証済みのため、**開発/配布ビルドではこのフラグを `1` にするのが既定の推奨設定**（[.env.example](../../.env.example) もこれに合わせて更新済み）。TestFlight/Play Store配信は本セッション時点で未定（開発ビルドのみで運用中）のため、社内配布→一部ユーザー→全体という段階ロールアウトの実施自体は配信開始時期が決まってから着手する。JS SDK経路（`firebaseAuthProvider.ts`/`firestoreEntriesRepository.ts`等）はWeb・Expo Go向けに撤去せず残す（廃止するのはモバイルのネイティブビルドがデフォルトでネイティブ経路を使う、という既定値の切り替えのみで、コード自体は削除しない）。
- **ネイティブ設定ファイル（ユーザー側で取得・配置）**: iOS は `GoogleService-Info.plist`、Android は `google-services.json`（Firebase Console → プロジェクト設定 → iOS/Android アプリを追加 で取得。公開可能だが**環境ごとに別ファイルのため `.gitignore` 済み・コミットしない**）。既定の参照パスはリポジトリルート直下（`./GoogleService-Info.plist` / `./google-services.json`）で、`EXPO_PUBLIC_GOOGLE_SERVICES_PLIST` / `EXPO_PUBLIC_GOOGLE_SERVICES_JSON` で上書きできる（環境別に `APP_ENV` で切り替える運用にも対応可能。切り替え方式の最終決定は移行計画書第9章の未決事項）。
- **`useFrameworks: 'static'` との併用**: 本プロジェクトは既に `expo-build-properties` で iOS の静的フレームワークを指定済み。`@react-native-firebase` は静的フレームワーク併用時に追加の Podfile 設定（`$RNFirebaseAsStaticFramework` 等）を要する場合があるが、**Phase1〜6の実機ビルド（`pod install`＋Xcode Run）で問題なく通ることを確認済み**（移行計画書第9章は解決済みとして整理）。
- **実機検証**: ネイティブモジュールの動作・オフライン永続化（機内モードでの書込→復帰後同期）・既存 uid の継続（移行ブリッジ）・Apple/Googleリンク昇格（Googleのみ）は、いずれもユーザー側の開発ビルド/実機で確認済み（同第8章）。
- **既知の詰まりどころ（Phase5実機検証で発覚）: `GoogleService-Info.plist` を `ios/` 直下に置くと静かに失敗する**。`expo prebuild` は**リポジトリルート直下**（`./GoogleService-Info.plist`）を参照してXcodeプロジェクトへ登録する。`ios/GoogleService-Info.plist` のように配置場所を誤ると、ファイルは存在するのに `project.pbxproj` へ登録されずアプリバンドルに含まれない → `@react-native-firebase/app` のネイティブ自動初期化が失敗し、`No Firebase App '[DEFAULT]' has been created - call firebase.initializeApp()` という実行時エラーになる。`src/stores/authStore.ts` の `initialize()` はこの失敗を**キャッチして `localAuthProvider` へ静かにフォールバックする**ため、Firestoreへの保存自体はローカルのみで動き続けてしまい、症状（例: 「Googleと連携」ボタンが出ない＝`user.provider` が `'anonymous'` ではなく `'local'` になっている）から原因を辿るのに手間取った。**対処**: `GoogleService-Info.plist`/`google-services.json` は必ずリポジトリルート直下に置き、`npx expo prebuild --clean`（Android未設定なら `--platform ios` を付ける。`google-services.json` が無いと prebuild が Android 側でエラーになるため）→ `pod install` → Xcode再ビルドで解消する。

## Web ダッシュボード クライアント設定（Phase4・`web/`）

Web ダッシュボード（`web/`・Next.js 静的エクスポート）は**モバイルと同一 Firebase プロジェクト**を参照する（同じ Firestore を読む）。設定値は `NEXT_PUBLIC_*` から読み込む（[web/.env.example](../../web/.env.example)、`web/src/lib/firebase.ts`）。**公開可能なクライアント値のみ**で、シークレットは含めない。

- `NEXT_PUBLIC_FIREBASE_*`: モバイルの `EXPO_PUBLIC_FIREBASE_*` と同一プロジェクトの値。
- `NEXT_PUBLIC_WORKER_URL`: Cloudflare Worker の URL（モバイルの `EXPO_PUBLIC_CLAUDE_WORKER_URL` と同一）。QRペアリング照合（`verifyPairingToken`）とまとめ取得（`generateInsight`）に使う。
- 初回サインインは**モバイルの QR ペアリング**（`web/src/app/pair`・`web/src/app/connect`）。Apple/Google サインインは上記の恒久アカウント昇格タスクと合わせて対応する。詳細は [web/README.md](../../web/README.md)。
- **対になるモバイル側変数**: QR に `<WEB_URL>/pair?token=…` のディープリンクを埋め込むには、モバイルの `EXPO_PUBLIC_WEB_URL` に Web デプロイ URL を設定する（`src/services/pairing.ts` の `pairingQrPayload`）。未設定時はトークン文字列のみを QR 化し、Web 側は `/connect` でその文字列を貼り付けて連携する。
- **デプロイ**: リポジトリルートの `firebase.json`（`hosting` セクション）・`.firebaserc`（`staging`/`prod` エイリアス）で Firebase Hosting 配信を定義済み。手順は [web/README.md](../../web/README.md) の「デプロイ」節。`dev` は Hosting を使わずローカル起動のみ。
