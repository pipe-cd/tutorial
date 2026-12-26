# 2. Control Planeの構築

**Docker Compose** または **Helm** のどちらかを選んでください。同じ `tutorial` プロジェクト名とローカルポートを使うため、同時には実行しないでください。

## Docker Compose

1. 下記のコマンドを、ローカルの`src/install/control-plane/docker-compose.yaml`に対して実行します。
    ```sh
    docker-compose up
    ```

    コマンド実行後、下記のようなログが表示されます。
    ```log
    pipecd-server-1   | successfully loaded control-plane configuration
    pipecd-server-1   | successfully connected to file store
    pipecd-server-1   | successfully connected to data store
    pipecd-server-1   | grpc server will be run without tls
    pipecd-server-1   | grpc server will be run without tls
    pipecd-server-1   | grpc server is running on [::]:9080
    pipecd-server-1   | grpc server is running on [::]:9083
    pipecd-server-1   | grpc server will be run without tls
    pipecd-server-1   | admin server is running on 9085
    pipecd-server-1   | grpc server is running on [::]:9081
    pipecd-server-1   | start running http server on :9082
    ```

## Helm

`kubectl` の接続先がローカルの検証用クラスターであることを確認します。
クローンしたチュートリアルのリポジトリのルートで、以下のコマンドを実行します。
クイックスタート用の設定に、チュートリアルの Control Plane の設定と MySQL のデータベース名を指定します。

```sh
helm install pipecd oci://ghcr.io/pipe-cd/chart/pipecd --version v0.50.1 \
  --namespace pipecd-tutorial --create-namespace --wait \
  -f https://raw.githubusercontent.com/pipe-cd/pipecd/v0.50.1/quickstart/control-plane-values.yaml \
  --set-file config.data=src/install/control-plane/volume/pipecd-config/control-plane.yaml \
  --set mysql.database=tutorial --set service.type=ClusterIP
```

クラスター内でゲートウェイ、サーバー、MySQL、MinIO が起動します。
コンソールにはゲートウェイのポートを、ローカルの Piped にはサーバーのポートを転送します。
以下のコマンドを別々のターミナルで実行し、チュートリアルが終わるまで起動したままにしてください。

```sh
kubectl -n pipecd-tutorial port-forward svc/pipecd 8080
```

```sh
kubectl -n pipecd-tutorial port-forward svc/pipecd-server 9080
```

次の手順で動作を確認します。チュートリアルをすべて終えたら、両方のポート転送を Ctrl+C で停止し、
`helm uninstall pipecd -n pipecd-tutorial` を実行します。クイックスタートのデータも削除されます。

## Confirmation

1. [http://localhost:8080](http://localhost:8080) でコンソールにアクセスします。
2.　下記の値を入力して、`CONTINUE`をクリックします。
   - `Project Name`: `tutorial`

    ![signin-project](/images/install/signin-project.png)

3. 下記の値を入力して、`LOGIN`をクリックします。
   - `Username`: `hello-pipecd`
   - `Password`: `hello-pipecd`

    ![signin-user](/images/install/signin-user.png)

4. 成功した場合、下記の画面が表示されます。

    ![applications-page](/images/install/applications.png)


## 関連情報

- [Architecture Overview](https://pipecd.dev/docs/user-guide/managing-controlplane/architecture-overview/)
- [Managing Control Plane](https://pipecd.dev/docs/user-guide/managing-controlplane/)
- [Installing Control Plane on Kubernetes](https://pipecd.dev/docs/installation/install-control-plane/installing-controlplane-on-k8s/)

---

[次: 3. Pipedのインストール >](03-piped.md)

[< 戻る: 1. Gitリポジトリのセットアップ](01-git.md)