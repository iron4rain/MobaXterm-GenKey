# MobaXterm-GenKey
你懂的！！

## GitHub Pages（纯前端在线版）
`gitpage-deploy/` 目录包含纯浏览器端实现的密钥生成页面（不依赖后端，逻辑与 `app.py` 一致，直接生成并下载 `Custom.mxtpro`）。

部署方式：仓库使用 GitHub Actions 工作流 `.github/workflows/pages.yml`，将 `gitpage-deploy/` 目录发布到 GitHub Pages（Settings → Pages 的 Source 为 `GitHub Actions`）。

- 页面文件：`gitpage-deploy/index.html`
- 禁用 Jekyll：`gitpage-deploy/.nojekyll`

## 演示地址
http://149.129.94.166:5000/


## 本地启动
需要安装Python3!!!
```
pip install --no-cache-dir -r requirements.txt
python app.py
```

## Docker
```
docker pull malaohu/mobaxterm-genkey
docker run -d -p 5000:5000 malaohu/mobaxterm-genkey
```


## 使用方法
访问：IP:5000

![image](https://img14.360buyimg.com/ddimg/jfs/t1/327451/37/1655/17390/68940230F93909c3f/80f2e5a285489ac1.jpg)

### 激活方式
直接放到软件目录即可！



核心内容来自：https://github.com/flygon2018/MobaXterm-keygen
详细介绍文章：https://51.ruyo.net/17008.html
