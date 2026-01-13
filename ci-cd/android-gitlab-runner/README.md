# 安卓gitlab自动打包脚本
## 步骤
### 1.用dockerfile新建一个基础镜像,推送到harbor
```shell
docker build . -t  github.com/base/android-base

docker push  github.com/base/android-base
```
### 2.运行gitlab-ci.yml 打包应用

### 3.从gitlab pipelines 界面 action列下载打包好的成品
<img width="1548" height="497" alt="image" src="https://github.com/user-attachments/assets/b0ba2108-cd47-4772-8e54-8a9d4af42d40" />
