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