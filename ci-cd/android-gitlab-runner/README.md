# 安卓gitlab自动打包脚本
## 步骤
### 1.用dockerfile新建一个基础镜像,推送到harbor
```shell
docker build . -t  github.com/base/android-base

docker push  github.com/base/android-base
```
### 2.运行gitlab-ci.yml 打包应用

### 3.从gitlab pipelines 界面 action列下载打包好的成品
