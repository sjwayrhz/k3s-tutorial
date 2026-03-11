# 1. 打开配置文件
```
vi ~/.bashrc
```

# 2. 在文件末尾添加以下两行
```
if [ -f /etc/rancher/k3s/k3s.yaml ]; then    
    export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
    alias kubectl='k3s kubectl'
    source <(k3s kubectl completion bash)
fi
```

# 3. 保存并退出
```
:wq!
```

# 4. 让配置立即生效
```
source ~/.bashrc
```