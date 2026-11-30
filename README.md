# Plane Sweep Multi-View Stereo
This repository is for the assignment of the course **CO3057 - Digital Image Processing and Computer Vision** at HCMUT semester 261.
The repository includes 3 Jupyter notebooks, each demonstrates a method to reconstruct the 3D point cloud of an object from images of it.

## `demo_cpu.ipynb`
The pipeline of `demo_cpu.ipynb` is as follow:
1. Take images of the object on a chArUco board from a range of angles.
2. Compute the camera paramters of each image from the board in the image.
3. Undistort the images, and find the mask of the object in each image using the convolutional neural network **U-2-Netp**.
4. Compute the depthmap of the object in each image using a simple implementation of the **Plane Sweep Multi-view Stereo** method.
5. Convert the depthmaps into a 3D point cloud.

## `demo_gpu.ipynb`
Mostly the same as `demo_cpu.ipynb`, except it ultilizes GPU hardware when performing plane sweep.

## `demo_vggt.ipynb`
Feed the images into the ViT model **VGGT** and get an output 3D point cloud. The result is used to compare against the plane sweep method.

## Performance
| File | Hardware | Runtime |
| :- | - | -: |
| `demo_cpu.ipynb` | a laptop CPU | 2159.92 sec |
| `demo_gpu.ipynb` | T4 GPU | 65.26 sec |
| `demo_vggt.ipynb` | T4 GPU | 4.25 sec |

For visual result, check each notebook.

# Reference
1. X. Qin, Z. Zhang, C. Huang, M. Dehghan, O. R. Zaiane, and M. Jagersand, "U²-Net: Going deeper with nested U-structure for salient object detection," *Pattern Recognition*, vol. 106, 107404, 2020.
2. J. Wang, M. Chen, N. Karaev, A. Vedaldi, C. Rupprecht, and D. Novotny, "VGGT: Visual Geometry Grounded Transformer," *Proc. IEEE/CVF CVPR*, 2025.
