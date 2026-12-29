# Unitree_GMR_PPO

## Documentation

- **[仿真指南](Documents/仿真软件使用指南.md)** - mujoco安装方法与按钮快捷键使用教程

## 使用MuJoco导入xml文件

打开mujoco和导入方法：
```bash
conda activate gmr

cd ~/zyh/GMR

python -m mujoco.viewer \
    --mjcf=full/path/to/g1.xml
```
