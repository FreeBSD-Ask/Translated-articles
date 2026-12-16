# 我如何在 FreeBSD 上安装 Python，并把它准备好跟着在线教程操作

- 原文链接：<https://github.com/possnfiffer/bsd-pw/blob/gh-pages/docs/Install_Python_on_Freebsd.md>
- 作者：Roller Angel
- 译者：飞鱼
- 校对整理：ykla【】部分为 ykla 注解。

## 获取 Python 3.8 和 Pipenv，用来管理虚拟环境并通过 pip 安装软件包

```
sudo pkg install -y python38
sudo -H python3.8 -m ensurepip
sudo -H pip3.8 install --upgrade pip setuptools
sudo -H pip3.8 install pipenv
```

【`-H` 参数会把环境变量 HOME（家目录）设为切换身份后用户的家目录，上面的命令中就是 `/root`。】

## 最后一步配置是在 FreeBSD 上设置 UTF-8。如果还没做，请查看下面链接的 FreeBSD Workshop 简介中的说明

[FreeBSD 简介](https://github.com/possnfiffer/bsd-pw/blob/gh-pages/docs/Intro_to_FreeBSD_Workshop.md#iocage)

## 使用 pipenv 操作 Python 的命令

```
pipenv install b2
```

（这里换成任何包名都可以，不一定是 b2）

pipenv 会替你创建虚拟环境，并把相应的软件包装进去。

或者，你可以使用

```
pipenv shell
```

创建一个虚拟环境并打开其中的 shell，这样就可以像平常一样输入命令，比如：

```
pip install b2
```

这会安装 BackBlaze B2 的 b2 客户端，我用它做异地备份。不过这样装不会记进 Pipfile，所以图省事时我推荐用 pipenv 安装，自动化部署则用普通的 venv 模块。

另外，pipenv 用的是 Pipfile 而不是 `requirements.txt`，所以你也可以导入 `requirements.txt` 文件，比如：

```
pipenv install -r requirements.txt
```

## 普通 Python venv 模块的常用命令

```
python3.8 -m venv venv
source venv/bin/activate.csh
pip install --upgrade pip setuptools
pip install b2
pip install -r requirements.txt
deactivate to exit virtualenv
```

### 装好依赖之后……

日常使用情况是这样的

```
pipenv shell
```

从包含 Pipfile 的项目目录中运行：

```
python
```

你就会看到 `>>>` Python 交互解释器，尽情享受吧！

### 对某些带 setup.py 的项目也同样适用

```
pipenv install -e project_dir/
pipenv shell
cd project_dir/
python setup.py develop
```
