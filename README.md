# vscode

## 安装
    docker run -d \
      --name code-server \
      -p 8080:8080 \
      -e PASSWORD=1521575701 \
      -v $PWD:/home/coder/project \
      codercom/code-server:latest
