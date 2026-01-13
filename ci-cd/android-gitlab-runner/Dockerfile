FROM gradle:8.14.3-jdk21

WORKDIR /app

# 设置环境变量
ENV ANDROID_COMPILE_SDK=36
ENV ANDROID_BUILD_TOOLS=30.0.3
ENV ANDROID_SDK_TOOLS=35.0.0
ENV OSS_ENDPOINT=your-oss-endpoint
ENV REPO_OS_OVERRIDE=linux


RUN sed -i \
    -e 's@http://archive.ubuntu.com/ubuntu@https://mirrors.aliyun.com/ubuntu@g' \
    -e 's@http://security.ubuntu.com/ubuntu@https://mirrors.aliyun.com/ubuntu@g' \
    /etc/apt/sources.list
# 安装必要的系统工具
RUN apt-get update && apt-get install -y --no-install-recommends wget unzip

# 下载并解压Android SDK命令行工具
RUN wget --quiet -O android-sdk.zip  https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip \
    && unzip -q android-sdk.zip -d android-sdk
ENV ANDROID_HOME=/app/android-sdk
ENV PATH=$ANDROID_HOME/cmdline-tools/bin:$PATH
RUN yes | sdkmanager --sdk_root=$ANDROID_HOME "platforms;android-$ANDROID_COMPILE_SDK"
RUN sdkmanager --install "build-tools;$ANDROID_BUILD_TOOLS" --sdk_root=$ANDROID_HOME
RUN yes | sdkmanager --licenses --sdk_root=$ANDROID_HOME
