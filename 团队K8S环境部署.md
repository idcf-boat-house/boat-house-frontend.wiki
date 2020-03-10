### Boat House K8S (Test & Prod) 环境部署


在前面的文档中，我们已经部署好 Jenkins 的流水线，并成功的部署了 Boat House 的 Dev 环境。
接下来，我们会使用已分配给团队的K8S环境部署 Boat House 的 Test & Prod 环境：

#### 配置 K8s 集群 & Jenkins 凭据

1. 请使用分配给团队的K8s Config 登陆集群
![image.png](images/k8s-01.png)
1. 创建 test & prod 命名空间
    ```
    kubectl create namespace boathouse-test
    kubectl create namespace boathouse-prod
    ```
    ![image.png](images/k8s-02.png)
1. 为命名空间创建 docker-registry-secrets
    ```
    kubectl create secret docker-registry regcred --docker-server=docker.pkg.github.com --docker-username=[username] --docker-password=[password] --docker-email=info@idcf.io -n boathouse-test
    kubectl create secret docker-registry regcred --docker-server=docker.pkg.github.com --docker-username=[username] --docker-password=[password] --docker-email=info@idcf.io -n boathouse-prod
    ```
    ![image.png](images/k8s-03.png)
1. Jenkins 添加 Kubeconfig 凭据
    ![image.png](images/k8s-04.png)
    注意：ID 字段同我们的 K8s 部署 yaml 对应，以此默认需要写为 creds-test-k8s
1. 至此，Jenkins 和 K8s 的集群配置就完毕了。


#### 部署测试环境和生产环境
1. 打开Jenkins流水线，点击同意部署到测试环境
![image.png](images/k8s-05.png)
1. 等待测试环境部署完毕，可以看到该步骤执行成功
![image.png](images/k8s-06.png)
1. 回到命令行，查看测试环境命名空间下的 pods
    ```
    kubectl get pods -n boathouse-test
    ```
    可以看到测试环境已经在部署中
    ![image.png](images/k8s-07.png)
1. 打开Jenkins流水线，点击同意部署到生产环境
![image.png](images/k8s-08.png)
1. 等待生产环境部署完毕，可以看到该步骤执行成功
![image.png](images/k8s-09.png)
1. 回到命令行，查看生产环境命名空间下的 pods
    ```
    kubectl get pods -n boathouse-prod
    ```
    可以看到生产环境已经在部署中
    ![image.png](images/k8s-10.png)