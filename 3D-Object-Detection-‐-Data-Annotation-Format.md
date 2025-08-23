# [KITTI](https://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=3d) Label File Format:

[Column: 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15]           
Pedestrian 0.00 0 0.34 292.37 171.72 326.04 273.63 1.72 0.74 0.56 -5.28 1.71 12.59 -0.05    
Truck 0.70 1 2.38 0.00 88.04 336.98 292.00 3.01 2.60 11.84 -9.76 1.80 13.68 1.77    
Car 0.00 1 2.83 999.37 166.01 1131.52 200.95 1.48 1.65 4.68 20.17 1.22 32.20 -2.90    
Car 0.00 0 1.80 559.05 178.01 587.50 197.46 1.45 1.30 4.04 -2.84 1.86 56.23 1.75    
Car 0.00 0 1.92 511.91 178.85 545.42 198.60 1.50 1.44 3.69 -6.41 1.98 57.02 1.81    
Car 0.00 2 1.83 577.56 176.71 600.59 194.64 1.50 1.14 3.46 -1.80 1.85 62.44 1.80  
Car 0.00 2 1.91 533.53 179.60 561.54 196.32 1.40 1.24 3.80 -5.44 2.00 63.03 1.82    
DontCare -1 -1 -10 605.40 175.02 661.69 190.69 -1 -1 -1 -1000 -1000 -1000 -10   
DontCare -1 -1 -10 706.44 175.02 713.77 180.27 -1 -1 -1 -1000 -1000 -1000 -10    

### Column Definition:    
1. Type: Object category (e.g., 'Car', 'Pedestrian', 'Cyclist')           
2. Truncated: Float indicating truncation level (0-1)           
3. Occluded: Integer indicating occlusion state (0-3)       
4. Alpha: Observation angle of the object      
5. Bbox: 2D bounding box coordinates in the image (left, top, right, bottom)          
11. Dimensions: 3D object dimensions (height, width, length)      
14. Location: 3D object location in camera coordinates (x, y, z)      
15. Rotation_y: Rotation around the Y-axis in camera coordinates        
16. Score (optional): Confidence score for detected objects, typically present in result files rather than ground truth labels   

# KITTI Calibration File:

P0: 7.215377000000e+02 0.000000000000e+00 6.095593000000e+02 0.000000000000e+00 0.000000000000e+00 7.215377000000e+02 1.728540000000e+02 0.000000000000e+00 0.000000000000e+00 0.000000000000e+00 1.000000000000e+00 0.000000000000e+00      
P1: 7.215377000000e+02 0.000000000000e+00 6.095593000000e+02 -3.875744000000e+02 0.000000000000e+00 7.215377000000e+02 1.728540000000e+02 0.000000000000e+00 0.000000000000e+00 0.000000000000e+00 1.000000000000e+00 0.000000000000e+00      
P2: 7.215377000000e+02 0.000000000000e+00 6.095593000000e+02 4.485728000000e+01 0.000000000000e+00 7.215377000000e+02 1.728540000000e+02 2.163791000000e-01 0.000000000000e+00 0.000000000000e+00 1.000000000000e+00 2.745884000000e-03      
P3: 7.215377000000e+02 0.000000000000e+00 6.095593000000e+02 -3.395242000000e+02 0.000000000000e+00 7.215377000000e+02 1.728540000000e+02 2.199936000000e+00 0.000000000000e+00 0.000000000000e+00 1.000000000000e+00 2.729905000000e-03      
R0_rect: 9.999239000000e-01 9.837760000000e-03 -7.445048000000e-03 -9.869795000000e-03 9.999421000000e-01 -4.278459000000e-03 7.402527000000e-03 4.351614000000e-03 9.999631000000e-01      
Tr_velo_to_cam: 7.533745000000e-03 -9.999714000000e-01 -6.166020000000e-04 -4.069766000000e-03 1.480249000000e-02 7.280733000000e-04       -9.998902000000e-01 -7.631618000000e-02 9.998621000000e-01 7.523790000000e-03 1.480755000000e-02 -2.717806000000e-01       
Tr_imu_to_velo: 9.999976000000e-01 7.553071000000e-04 -2.035826000000e-03 -8.086759000000e-01 -7.854027000000e-04 9.998898000000e-01 -1.482298000000e-02 3.195559000000e-01 2.024406000000e-03 1.482454000000e-02 9.998881000000e-01 -7.997231000000e-01        

### Row Definition:    
1. P0, P1, P2, P3: Projection matrices for the four cameras, mapping 3D points in the camera's coordinate system to 2D image coordinates.
2. R0_rect: Rectification matrix for camera 0, used to align the image planes of the stereo cameras.
3. Tr_velo_to_cam: Transformation matrix from the Velodyne LiDAR coordinate system to the camera coordinate system.
4. Tr_imu_to_velo: Transformation matrix from the IMU coordinate system to the Velodyne LiDAR coordinate system.

### References:
[1] https://github.com/pratikac/kitti/blob/master/readme.tracking.txt      
[2] https://github.com/kuangliu/kitti-utils/blob/master/calibration.py