# K8S环境快速搭建

### Azure订阅配置
此文档将指导大家使用 PowerShell 脚本在 Azure 中创建 K8s环境资源，因此首先我们需要创建能赋予PS脚本访问操作Azure服务权限的资源。

PS脚本将使用Azure Service Principal 授权的方式来访问 Azure 服务，有关 Service Principal 的具体详情可参考：

[Application and service principal objects in Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/develop/app-objects-and-service-principals#service-principal-object)

[How to: Use the portal to create an Azure AD application and service principal that can access resources](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal)


#### 创建 Service Principal
1. 打开 [Azure China](https://portal.azure.cn/)，并使用给予大家的订阅账号登陆：
![image.png](images/k8s-setup-01.png)
登陆成功进入Portal界面：
![image.png](images/k8s-setup-02.png)
1. 点击 AAD -> App registrations -> New registrations 来创建 Service Principal
![image.png](images/k8s-setup-03.png)
1. 输入名称如‘k8s-sp’，其余项维持默认即可，点击 Register
![image.png](images/k8s-setup-04.png)
1. 创建成功后，进入到详情页面，记录下Application ID和 Directory ID的值，后续步骤会用到
![image.png](images/k8s-setup-05.png)
1. 点击 Certificates & secrets，选择创建一个客户端密钥，并输入密钥描述，点击创建
![image.png](images/k8s-setup-06.png)
密钥创建完毕，保存密钥的value值，后面会用得到
![image.png](images/k8s-setup-07.png)

至此创建 Service Principal 完毕，我们已经拿到此 SP 的 Application ID 和密钥，接下来给此SP赋予权限以便在之后的步骤中能够根据 Application ID 和密钥调用对应权限的 Azure 服务.
#### 给 Service Principal 付权限
1. 点击左侧菜单栏 'All Services'，选择 ‘Subscriptions’进入订阅列表界面
![image.png](images/k8s-setup-08.png)
在主页中点击当前订阅，进入订阅详情页面
![image.png](images/k8s-setup-09.png)
1. 在订阅详情页面点击‘Access control(IAM)’，并添加一个新的role assignment
![image.png](images/k8s-setup-10.png)
1. 新建选项中选择'Owner'角色（最大权限），在赋予对象处填写之前创建的SP名称'k8s-sp'，搜索出结果后点击它，将其添加到已选择对象中，最后保存
![image.png](images/k8s-setup-11.png)
1. 保存完成后，点击Role Assignments列表，查看已经添加完毕
![image.png](images/k8s-setup-12.png)

至此给 Service Principal 赋权已经完成，Azure 资源配置结束，接下来我们将使用以上创建的 Azure 资源作为环境变量来运行 Power Shell 脚本，创建出我们的 K8s 服务。

### 开始创建 K8s 服务
