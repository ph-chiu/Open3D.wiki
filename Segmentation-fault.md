## Segmentation fault
### Open3D, Python and System information
- Operating system: Windows 11 64-bit
- Python version: Python 3.8.10
- Open3D version: 0.18.0
- System architecture: x86
- Is this a remote workstation?: no
- How did you install Open3D?: pip
***
- Operating system: Ubuntu22.04 (WSL2)
- Python version: Python 3.10.12
- Open3D version: 0.18.0
- System architecture: x86
- Is this a remote workstation?: no
- How did you install Open3D?: pip
- Compiler version (if built from source): gcc 11.4.0

### Issue
Function: `o3d.geometry.PointCloud.create_from_rgbd_image`  
Error message: `Segmentation fault (core dumped)`  

### Solution
#### Change numpy version from 2.X to 1.X
Tested numpy version:  
`numpy==1.24.4`  
`numpy==1.26.4`  

https://github.com/isl-org/Open3D/issues/6840
