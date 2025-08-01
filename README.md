本專案利用 NVIDIA Jetson 嵌入裝置Jetson進行貓品種辨識，
使用訓練好的分類模型 和 jetson-inference 套件來實現高效能的影像分類任務。使用者可以輸入任意貓咪圖片，程式將預測其品種與。
 
使用的技術
jetson_inference.imageNet: 進行影像分類

jetson_utils.loadImage: 載入圖片

argparse: 解析命令列參數

程式功能解說:
#!/usr/bin/python3
指定用 Python3 執行。

python
```
import jetson_inference
import jetson_utils
```
這是 Jetson 特有的套件，用來做 影像分類、物體偵測、語音處理 等工作。
你必須在 Jetson 上，且安裝過 JetPack SDK 和 jetson-inference 套件才能使用。

python
```
parser = argparse.ArgumentParser()
parser.add_argument("filename", type=str, help="圖片檔案路徑")
parser.add_argument("--model", type=str, default="模型路徑", help="ONNX 模型路徑")
parser.add_argument("--labels", type=str, default="標籤路徑", help="分類標籤")
opt = parser.parse_args()
```
從指令列讀取圖片路徑、模型路徑、標籤檔路徑。

python
```
img = jetson_utils.loadImage(opt.filename)
載入圖片。

python
```
net = jetson_inference.imageNet(model=opt.model, labels=opt.labels, input_blob="input_0", output_blob="output_0")
```
載入你自己訓練的模型（此處是 resnet18.onnx），並指定 ONNX 的輸入/輸出 blob 名稱。

python
```
class_idx, confidence = net.Classify(img)
class_desc = net.GetClassDesc(class_idx)
進行分類並取得結果。

python
```
print("image is recognized as "+ str(class_desc) +" (class #"+ str(class_idx) +") with " + str(confidence*100)+"% confidence")
```
印出預測的貓咪品種及信心度。




Terminal

python3 cat_breed_classifier.py 貓咪圖片檔案 --model=模型路徑 --labels=標籤檔案


Cat Breed Recognition with NVIDIA Jetson
This project uses the NVIDIA Jetson embedded device to perform cat breed recognition.
It utilizes a pre-trained classification model and the jetson-inference library to carry out high-performance image classification.
Users can input any cat image, and the program will predict its breed.

Technologies Used
jetson_inference.imageNet: Performs image classification

jetson_utils.loadImage: Loads images

argparse: Parses command-line arguments

Program Function Explanation
python
```
#!/usr/bin/python3
Specifies the script should be executed with Python 3.

python
```
import jetson_inference
import jetson_utils
These are Jetson-specific libraries used for image classification, object detection, speech processing, etc.
You must run this on a Jetson device with JetPack SDK and jetson-inference installed.

python
```
parser = argparse.ArgumentParser()
parser.add_argument("filename", type=str, help="Path to the image file")
parser.add_argument("--model", type=str, default="model path", help="Path to the ONNX model")
parser.add_argument("--labels", type=str, default="label path", help="Path to the classification labels")
opt = parser.parse_args()
```
Reads the image path, model path, and label file path from the command line.

python
```
img = jetson_utils.loadImage(opt.filename)
```
Loads the image specified in the command-line argument.

python
```
net = jetson_inference.imageNet(model=opt.model, labels=opt.labels, input_blob="input_0", output_blob="output_0")
```
Loads your custom-trained model (e.g., resnet18.onnx) and specifies the ONNX model’s input/output blob names.

python
```
class_idx, confidence = net.Classify(img)
class_desc = net.GetClassDesc(class_idx)
Performs classification and retrieves the result.

python
```
print("image is recognized as " + str(class_desc) + " (class #" + str(class_idx) + ") with " + str(confidence*100) + "% confidence")
```
Prints the predicted class and confidence score.




Terminal
```
cd my-recognition
```

```
python3 my-recognition.py {image_file} --model={model_path} --labels={labels_path}
```






