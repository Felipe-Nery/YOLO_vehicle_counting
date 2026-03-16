# Using YOLO and cv2 for vehicle tracking and counting

Hy everyone, in this project for tracking and counting vehicle I use the YOLO pack from ultralytics and cv2 from opencv, to develop the algoritm I use the Pycharm IDE. 
To explain better the algoritm we need to use the original files from ultralytics, acessed in this website: https://www.ultralytics.com/yolo

First thing we need to explain is wee don't need to train a model because we use the trained model by ultralytics with more a 1000 images, so, to count vehicles like car, motorcycle, bus, train and anothers, don't need to train a new model. To this project wee use the yolo26n.pt model with images from coco dataset. 

With the cv2 pack, wee can't acess the video in our computer, and get the high, width and fps from video and after that transform video in avi in mp4. 

The most important part is the region point. The region point is essential to draw a line in the video to count the vehicles who pass thrue the line. This line depends of the quality from your video and the image size. 

The classes are the type of vehicles, here in this algoritm wee use the [2, 3, 5, 7] classes, they are Car, Motorcycle, Bus and Truck. With you need to count more vehicles, you can't found the specific classe here: https://docs.ultralytics.com/datasets/detect/coco/#dataset-yaml

