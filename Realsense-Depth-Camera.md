### Real one
topics
```
/d435/color/camera_info
/d435/color/image_raw
/d435/color/image_raw/compressed
/d435/color/image_raw/compressed/parameter_descriptions
/d435/color/image_raw/compressed/parameter_updates
/d435/color/image_raw/compressedDepth
/d435/color/image_raw/compressedDepth/parameter_descriptions
/d435/color/image_raw/compressedDepth/parameter_updates
/d435/color/image_raw/theora
/d435/color/image_raw/theora/parameter_descriptions
/d435/color/image_raw/theora/parameter_updates
/d435/depth/camera_info
/d435/depth/color/points
/d435/depth/image_rect_raw
/d435/depth/image_rect_raw/compressed
/d435/depth/image_rect_raw/compressed/parameter_descriptions
/d435/depth/image_rect_raw/compressed/parameter_updates
/d435/depth/image_rect_raw/compressedDepth
/d435/depth/image_rect_raw/compressedDepth/parameter_descriptions
/d435/depth/image_rect_raw/compressedDepth/parameter_updates
/d435/depth/image_rect_raw/theora
/d435/depth/image_rect_raw/theora/parameter_descriptions
/d435/depth/image_rect_raw/theora/parameter_updates
/d435/extrinsics/depth_to_color
/d435/pointcloud/parameter_descriptions
/d435/pointcloud/parameter_updates
/d435/realsense2_camera_manager/bond
/d435/rgb_camera/auto_exposure_roi/parameter_descriptions
/d435/rgb_camera/auto_exposure_roi/parameter_updates
/d435/rgb_camera/parameter_descriptions
/d435/rgb_camera/parameter_updates
/d435/stereo_module/auto_exposure_roi/parameter_descriptions
/d435/stereo_module/auto_exposure_roi/parameter_updates
/d435/stereo_module/parameter_descriptions
/d435/stereo_module/parameter_updates
```



### Camera topic
```
/d435/color/image_raw
/d435/depth/color/points
```
### saving an image from the depth topic
```
mkdir -p ~/Desktop/depth_images
cd ~/Desktop/depth_images
rosrun image_view image_saver image:=/d435/depth/color/points _encoding:=16UC1 _filename_format:="image%04i.png"
```

### saving an image from the rgb topic
```
mkdir -p ~/Desktop/rgb_images
cd ~/Desktop/rgb_images
rosrun image_view image_saver image:=/d435/color/image_raw _encoding:=16UC1 _filename_format:="image%04i.png"
```