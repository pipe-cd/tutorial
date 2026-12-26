# 2. Install Control Plane

Choose **Docker Compose** or **Helm**. Both use the same `tutorial` project and local ports, so run only one at a time.

## Docker Compose

1. Execute the following command on your `src/install/control-plane/docker-compose.yaml`.
    ```sh
    docker-compose up
    ```

    After the command, you will see logs as below.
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

Check that `kubectl` points to your local test cluster. From the root of the cloned
tutorial repository, install the quickstart chart with the tutorial's control plane
configuration and matching MySQL database name.

```sh
helm install pipecd oci://ghcr.io/pipe-cd/chart/pipecd --version v0.50.1 \
  --namespace pipecd-tutorial --create-namespace --wait \
  -f https://raw.githubusercontent.com/pipe-cd/pipecd/v0.50.1/quickstart/control-plane-values.yaml \
  --set-file config.data=src/install/control-plane/volume/pipecd-config/control-plane.yaml \
  --set mysql.database=tutorial --set service.type=ClusterIP
```

The chart runs the gateway, server, MySQL and MinIO in the cluster. Forward the
gateway port for the console and the server port for the local Piped agent.
Run each command in a separate terminal and keep both running throughout the tutorial.

```sh
kubectl -n pipecd-tutorial port-forward svc/pipecd 8080
```

```sh
kubectl -n pipecd-tutorial port-forward svc/pipecd-server 9080
```

Continue with the confirmation steps below. When you finish the entire tutorial,
stop both port forwards with Ctrl+C and run `helm uninstall pipecd -n pipecd-tutorial`.
This removes the quickstart data.

## Confirmation

1. Access the console running on [http://localhost:8080](http://localhost:8080)
2. Enter the following value and click `CONTINUE`.
   - `Project Name`: `tutorial`

    ![signin-project](/images/install/signin-project.png)

3. Enter the following values and click `LOGIN`.
   - `Username`: `hello-pipecd`
   - `Password`: `hello-pipecd`

    ![signin-user](/images/install/signin-user.png)

4. If successful, the following page will appear.

    ![applications-page](/images/install/applications.png)


## See Also

- [Architecture Overview](https://pipecd.dev/docs/user-guide/managing-controlplane/architecture-overview/)
- [Managing Control Plane](https://pipecd.dev/docs/user-guide/managing-controlplane/)
- [Installing Control Plane on Kubernetes](https://pipecd.dev/docs/installation/install-control-plane/installing-controlplane-on-k8s/)

---

[Next: 3. Install Piped >](03-piped.md)

[< Previous: 1. Setup Git Repository](01-git.md)