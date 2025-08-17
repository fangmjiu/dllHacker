# dllHacker
白加黑自动化挖掘，多人运动快人一步

觉得有用的点点start吧

# 前言

手工找白加黑过程重复，枯燥且浪费时间，所有搓了这个自动化

python3写的，本项目只适用于x64

# 环境配置
## Visual Studio

首先机器上安好Visual Studio，因为这里需要Visual Studio中的cl.exe 用来编译cpp源码，且相关变量也需要配好

## 将cl.exe添加到环境变量

这里有x64和x86的，选x64的

<img width="1432" height="355" alt="image" src="https://github.com/user-attachments/assets/ddd6a236-f6b6-4565-b72b-9107d29b6727" />

<img width="1455" height="790" alt="image" src="https://github.com/user-attachments/assets/5bf15dd4-b6d4-4e4c-961a-2a541f9dac52" />

# 使用
直接运行main.py，有两个参数
```
-p：指定需要检测的目录
-tmp: 指定临时目录（用于存在exe和测试文件），测试完后记得删除目录下的文件
```
例如：
> python3 main.py -p C:\software\adcccctest -tmp C:\Users\fr\Desktop\tmp

<img width="1420" height="396" alt="image" src="https://github.com/user-attachments/assets/d2400719-a62c-48c4-87a7-e4096fc11e47" />

# 测试效果
坐等运行完了后，如果有可劫持的dll，就会在临时目录下生成一个result.txt

<img width="1269" height="733" alt="image" src="https://github.com/user-attachments/assets/89703237-fc47-47aa-a297-53d632c2936d" />

然后根据里面的结果，找到测试源码即可

<img width="2034" height="579" alt="image" src="https://github.com/user-attachments/assets/59a84cf1-a5aa-49ce-af82-7ffe8b5bfd50" />

<img width="1419" height="514" alt="image" src="https://github.com/user-attachments/assets/1c712903-dba2-4e51-9ea8-6f18dc55db16" />

后面根据cpp文件中的源码，这里用visual stdio新建一个项目，然后替换cpp中的函数即可








