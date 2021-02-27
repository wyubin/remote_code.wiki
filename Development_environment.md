# introduction
如何用 vscode 串到 container 裡面做開發, 這邊會主要用 ruby 作為一個例子，因為不想把開發環境需要的程式及版本全部放在 host os 上，避免之後需要裝新版本的問題。

# outline
* vs code 是使用 dockerfile 跟一個 devcontainer.json 來控制開發需要環境跟預載模組: [link](https://docs.microsoft.com/zh-tw/learn/modules/use-docker-container-dev-env-vs-code/2-use-as-development-environment)
* 

# 學習流程
## 需求
### docker
在環境中需要先有 docker 的執行環境。
```sh
sudo systemctl start docker
```
### vscode
目前code-oss 並不支援 remote container, 最好還是安裝 vscode
### 安裝 remote containers
使用 ctrl + shift + X 安裝 Remote - Containers 模組

## 從範例專案建立 dev container
範例的流程如下: [link](https://docs.microsoft.com/zh-tw/learn/modules/use-docker-container-dev-env-vs-code/3-exercise-add-development-container)
* 先 git clone 一個 flask 的 project, 並在 vscode 中開啟
* 使用 add dev container 命令來新增 devcontainer.json 跟 dockerfile 設定檔
* 然後再使用 reopen in container 來重新開啟 vscode with container
然後就會在 vscode 的 編輯視窗都使用 remote container 的資源

## 自訂 dev container
上面的範例只是快速看一下 remote container 可以有什麼基本功能，但還是要自己知道可以怎麼做一個自己想要的環境
### devcontainer.json
vscode 是使用這個設定檔控制 docker 怎麼透過 dockerfile 建立 container，可參考 [link](https://code.visualstudio.com/docs/remote/create-dev-container)

## 使用已經建立好的 container 做為開發環境
當已經針對開發語言做好環境後，只要 docker 服務有開的狀態下，就可以直接從左邊container 的 icon 去選擇需要開啟的 remote container。

### source images
基本上還是只能用 ms 為 vscode 所 build 的 images: [link](https://github.com/microsoft/vscode-dev-containers/tree/master/containers)

# References
* 使用 Visual Studio Code 搭配 Docker 容器做為開發環境: [link](https://docs.microsoft.com/zh-tw/learn/modules/use-docker-container-dev-env-vs-code/)