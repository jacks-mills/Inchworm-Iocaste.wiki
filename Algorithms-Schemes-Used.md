# Machine Learning Approach

YOLO v# architecture will be used for detection on camera frames. 
The model will be trained using the Ultralytics library. 

CUDA C++ will be used on the Jetson to offload to the GPU for model inference on the camera frames. TensorRT will be used on the GPU for running the inference. 

# Sensor Fusion Approach

On post processing the bounding boxes will be --- to determine at what 45 degree quadrant from the LiDARs scan will be used for closest distance detection. The closest distance will be the measure of distance to the detected object and used to determine when to brake and as a measure of validation of the model detection.  