# Mujoco简介

MuJoCo全称为 Multi-Joint dynamics with Contact，是一个支持多关节刚体动力学和接触计算的物理仿真引擎。你可以将它理解为一个虚拟的机器人实验室。

在这个实验室中，你可以：加载一台机器人。手动调整机器人的关节角度。查看各个关节的旋转轴。查看机器人各个部件的坐标系。查看机器人质心。观察碰撞和接触力。
给机器人施加外力。控制电机运动。验证强化学习控制策略。


## 下载与打开方式：

### 方式1：通过pip安装
```bash
conda create -n mujoco python=3.10 -y
conda activate mujoco

pip install mujoco

清华镜像安装
pip install mujoco==3.17.0 -i https://pypi.tuna.tsinghua.edu.cn/simple

验证安装：
python -c "import mujoco; print(mujoco.__version__)"

启动MuJoCo：
python -m mujoco.viewer
```

### 方式2：下载独立版MuJoCo

这种方式可以直接运行独立的仿真程序，无需每次激活Conda环境。下载官方的Mujoco并解压：
```bash
启动独立版MuJoCo：

cd ~/Software/mujoco-3.17.0/bin

./simulate

直接加载你的G1机器人：
~/Software/mujoco-3.17.0/bin/simulate \

    ~/zyh/GMR/assets/unitree_g1/g1_mocap_29dof.xml

使用RTX 5080独显启动：
__NV_PRIME_RENDER_OFFLOAD=1 \

__GLX_VENDOR_LIBRARY_NAME=nvidia \

~/Software/mujoco-3.17.0/bin/simulate
```

## 按钮快捷键介绍
```bash
Space	暂停/运行
Backspace	恢复初始状态
F1	快捷键帮助
F6	切换坐标系
F7	切换名称标签
J	显示关节
T	半透明
M	显示质心
I	显示惯性模型
C	显示接触点
F	显示接触力
W	线框显示
0、1	切换几何体分组
-、=	减速、加速
←、→	历史回退、单步前进
Ctrl + L	重新加载模型
Ctrl + P	截图
Tab	左侧面板
Shift + Tab	右侧面板
```
