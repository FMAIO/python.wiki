Welcome to the python wiki!
### 配置jupyter默认打开文件夹
打开anaconda prompt
jupyter notebook --generate-config ### 找到jupyter config.py 打开
找到 #c.NotebookApp.notebook_dir = ''，去掉该行前面的“#” ''间输入自己的工作盘地址 如 D:\py
打开jupyter notebook 属性-路径输入D:\py
回到config文件 c.NotebookApp.notebook_dir = 'D:\py' 修改路路径
完成
