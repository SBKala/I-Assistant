# I-Assistant 👁️

[TR](#tr) | [EN](#en)

---

## TR

Telefon kamerasını kullanarak gerçek zamanlı nesne tespiti yapan bir Android uygulaması. Kamera görüntüsü üzerinde nesneleri tespit eder, çerçeve içine alır ve isimlerini gösterir.

### Özellikler

- Gerçek zamanlı nesne tespiti (canlı kamera akışı üzerinde)
- 80+ nesne sınıfı tanıma (COCO dataset)
- Tespit edilen nesneler etrafında bounding box ve etiket gösterimi
- GPU delegate ile hızlandırılmış çıkarım

### Kullanılan Teknolojiler

- **Java / Android Studio** — Android uygulaması
- **TensorFlow Lite** — SSD MobileNet (COCO) modeli ile nesne tespiti
- **OpenCV 3.4** — Canlı kamera işleme ve görsel çıktı

### Proje Yapısı

```
├── app/
│   ├── src/main/java/com/scala/cameraapp2/
│   │   ├── MainActivity.java      # Giriş noktası
│   │   ├── ShowCamera.java        # Kamera akışı yönetimi
│   │   └── Detector.java          # TFLite model + OpenCV çerçeve çizimi
│   └── src/main/assets/
│       ├── ssd_mobilenet.tflite   # Nesne tespit modeli
│       └── labelmap.txt           # COCO sınıf etiketleri
└── openCVLibrary3416/             # OpenCV Android kütüphanesi
```

### Model

- **Model:** SSD MobileNet V1 (pre-trained, COCO)
- **Giriş boyutu:** 300x300
- **Güven eşiği:** 0.5

---

## EN

<a name="en"></a>

An Android application that performs real-time object detection using the phone's rear camera. It detects objects in the camera feed, draws bounding boxes around them, and displays their labels.

### Features

- Real-time object detection on live camera stream
- Recognizes 80+ object classes (COCO dataset)
- Bounding box and label rendering on detected objects
- GPU delegate for accelerated inference

### Technologies Used

- **Java / Android Studio** — Android application
- **TensorFlow Lite** — Object detection with SSD MobileNet (COCO) model
- **OpenCV 3.4** — Live camera processing and visual output

### Project Structure

```
├── app/
│   ├── src/main/java/com/scala/cameraapp2/
│   │   ├── MainActivity.java      # Entry point
│   │   ├── ShowCamera.java        # Camera stream management
│   │   └── Detector.java          # TFLite model + OpenCV bounding box rendering
│   └── src/main/assets/
│       ├── ssd_mobilenet.tflite   # Object detection model
│       └── labelmap.txt           # COCO class labels
└── openCVLibrary3416/             # OpenCV Android library
```

### Model

- **Model:** SSD MobileNet V1 (pre-trained, COCO)
- **Input size:** 300x300
- **Confidence threshold:** 0.5