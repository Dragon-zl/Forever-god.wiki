[配置git与github](https://github.com/Dragon-zl/Forever-god/wiki/Linux%E5%90%8E%E5%8F%B0#%E9%85%8D%E7%BD%AEgit%E4%B8%8Egithub)
### 配置git与github
1.查看git版本
> git --version

2.生成密钥
> ssh-keygen -t rsa -C “your email address” 

> 连续按3个回车（密码默认为空），得到 id_rsa 和 id_rsa.pub 文件，在/root/.ssh 下说明生成成功

3.查看密钥内容
> cat ~/.ssh/id_rsa.pub 

4.将密钥内容复制

5.打开github的settings , 找到SSH and GPG keys , 点击New SSH key ， 将密钥内容粘贴并保存

6.测试是否连接成功
> ssh git@github.com

7.如果在github已经有仓库， 拷贝远端代码到本地
> git clone git@github.com:*****/*****.git

8.添加文件上传到远端仓库
> git add filename

> git commit -m "first commit"

> git push