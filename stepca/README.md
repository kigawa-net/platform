# step-ca (Keycloak OIDC -> SSH 証明書)

Forgejo の git over SSH を Keycloak OIDC で認証するための CA。設計と手順は
`infra/docs/forgejo-oidc-ssh.md`。

## 構成

| ファイル | 内容 |
|---|---|
| `namespace.yaml` | Namespace `platform-stepca` |
| `stepca.yaml` | Service `step-ca`(LoadBalancer 10.0.0.64:443 -> 9000)、StatefulSet、PVC 1Gi `rook-ceph-rbd` |

- 初回起動時に initContainer が `step ca init --ssh` と `step ca provisioner add keycloak --type OIDC --ssh` を実行する。
- `ca.json` が PVC にあれば initContainer は何もしない。CA の鍵を作り直さないこと。
- CA の TLS 証明書は自分自身の root(CA)で署名される。クライアントは `step ca bootstrap --fingerprint` で pin する。
- この Service は内部 DNS(`ca.kigawa.net`)からのみ引く。Cloudflare には公開しない。

## 必要な Secret(手動作成。Git に入れない)

```sh
kubectl -n platform-stepca create secret generic step-ca-secrets \
  --from-file=ca-password=./ca-password \
  --from-file=oidc-client-secret=./oidc-client-secret
```

- `ca-password`: `openssl rand -base64 32` など。改行を入れない。
- `oidc-client-secret`: Keycloak realm `develop` の confidential client `step-ca` の secret。

## 初期化後に取り出すもの

```sh
# CA の root fingerprint(クライアントの bootstrap 用)
kubectl -n platform-stepca exec step-ca-0 -- \
  step certificate fingerprint /home/step/certs/root_ca.crt

# Forgejo が信頼する SSH user CA 公開鍵
kubectl -n platform-stepca exec step-ca-0 -- cat /home/step/certs/ssh_user_key.pub
```

後者を `platform-forgejo/stepca-ssh-user-ca` Secret の `user_ca.pub` に入れる
(`forgejo/forgejo.yaml` が参照する)。Secret が無いと Forgejo は起動しない。
