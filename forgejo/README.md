# forgejo (Phase 1)

セルフホスト Git 基盤 Forgejo。設計: `infra/docs/forgejo-design.md`。基盤サービスのため dev/stg 分割は無く、単一環境 `platform-forgejo`。

## 構成

| ファイル | 内容 |
|---|---|
| `namespace.yaml` | Namespace `platform-forgejo` |
| `postgres.yaml` | PostgreSQL 16(StatefulSet + headless Service `forgejo-postgres`、PVC 10Gi `rook-ceph-rbd`) |
| `forgejo.yaml` | ConfigMap(app.ini)、StatefulSet(Forgejo 17.0.2、`/data` PVC 20Gi `rook-ceph-rbd`)、Service `forgejo:3000` |
| `ingress.yaml` | `git.kigawa.net` → `forgejo:3000`(haproxy、TLS は Ingress 側で終端) |
| `ssh-service.yaml` | `forgejo-ssh` LoadBalancer(22 → コンテナ 2222) |

- app.ini は initContainer が ConfigMap から `/data/gitea/conf/app.ini` へ毎回コピーする。
- 秘密は ConfigMap に置かず Secret から `FORGEJO__section__KEY` の env で渡す。
- **注意**: rootful イメージの entrypoint は env を app.ini へ書き出す。そのため PVC 上の app.ini には秘密が入る(ConfigMap / Git には入らない)。起動ごとに ConfigMap + env で再生成されるので、Secret を更新して Pod を再起動すればローテーションできる。
- 内蔵 SSH サーバー(`START_SSH_SERVER=true`)は 2222 で待ち受け、Service で 22 に変換する(イメージ同梱の sshd が 22 を使うため)。
- 初回起動の DB マイグレーションは Ceph の fsync 遅延で十数分かかり得るため、`startupProbe` を最大 20 分にしてある。

## 初期セットアップ(手動。Secret は Git に入れない)

Namespace 作成後、以下の Secret を `openssl rand` で作る。

| Secret | key |
|---|---|
| `forgejo-db` | `password` |
| `forgejo-secrets` | `secret-key`, `internal-token`, `jwt-secret`, `lfs-jwt-secret` |
| `forgejo-oidc` | `client-secret`(Keycloak client `forgejo` と同じ値) |
| `forgejo-admin` | `password` |

1. Keycloak(realm `develop`)に confidential client `forgejo` を作る。Standard Flow のみ有効、redirect URI `https://git.kigawa.net/user/oauth2/keycloak/callback`、secret は `forgejo-oidc` と同じ値。
2. 一時的に StatefulSet へ projected volume `bootstrap-secrets`(Secret `forgejo-oidc` の `client-secret` → `oidc-client-secret`、`forgejo-admin` の `password` → `admin-password`)を `/bootstrap-secrets` に読み取り専用でマウントして apply し、Forgejo Pod 内で CLI を実行する。**完了後は必ず volume / volumeMount を外して再 apply する(恒久的にマウントしない)**:
   ```sh
   forgejo admin auth add-oauth --name keycloak --provider openidConnect --key forgejo \
     --secret "$(cat /bootstrap-secrets/oidc-client-secret)" \
     --auto-discover-url https://user.kigawa.net/realms/develop/.well-known/openid-configuration \
     --scopes "openid email profile"
   forgejo admin user create --admin --username kigawa-admin --email kigawa-admin@kigawa.net \
     --password "$(cat /bootstrap-secrets/admin-password)" --must-change-password=false
   ```
   (`su-exec git` と `cd /data` を付けて実行する。)

## 未決

- Secret を Bitwarden Secrets Manager(BitwardenSecret CRD)へ移行する。kigawa-net-k8s 側の `TARGET_NAMESPACES` には `platform-forgejo` を追加済みだが、BitwardenSecret は未作成。
- Keycloak ユーザーの初回ログイン時の管理者権限・アカウント紐付け方針(`DISABLE_REGISTRATION=true` のため、OAuth の自動登録設定 `[oauth2_client] ENABLE_AUTO_REGISTRATION` を決める)。
- LFS: サーバーは有効だが Push Mirror 対象外(設計書 D-05)。保存先は PVC のまま。
- SSH の外部経路: 外部公開しない(D-14)。VIP は kube-vip が払い出す(内部)。WireGuard 経由の到達性は未検証。
- PostgreSQL は設計書 D-06 の local SSD ではなく Ceph RBD(Phase 1 の指示どおり)。性能・バックアップは Phase 5。
