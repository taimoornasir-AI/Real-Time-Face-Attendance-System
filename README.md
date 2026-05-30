**# 📸 Face Recognition Attendance System

A robust face recognition-based attendance system built for Google Colab that uses computer vision and machine learning to automatically mark attendance by identifying registered faces through the webcam.

## ✨ Features

- 🎯 **Real-time Face Detection** - Instant face recognition through webcam
- 👤 **Multi-Face Registration** - Register multiple users with 5 sample images each
- 📊 **Automated Attendance Logging** - Automatic CSV-based attendance records
- 💾 **Persistent Storage** - Pickle-based face encoding storage
- 🔒 **High Accuracy** - Uses dlib's state-of-the-art face recognition
- 🌐 **Browser-Based** - Runs entirely in Google Colab with webcam access

## 🏗️ Project Structure

```
face-attendance-system/
│
├── attendance.ipynb              # Main Jupyter notebook
│
├── face_encodings.pkl           # Stored face encodings (generated)
├── attendance_log.csv           # Attendance records (generated)
│
└── registered_faces/            # Directory for face images (generated)
    ├── Ahmad_1.jpg
    ├── Ahmad_2.jpg
    ├── Danial_1.jpg
    └── ...
```

## 🚀 Getting Started

### Prerequisites

- Google account (for Google Colab)
- Webcam-enabled device
- Modern web browser with webcam permissions

### Installation

1. Open Google Colab:
   ```
   https://colab.research.google.com/
   ```

2. Upload the notebook — upload `attendance.ipynb` to your Colab workspace, or open directly from GitHub.

3. Install Dependencies (Run the first cell):
   ```python
   !pip install face_recognition opencv-python-headless
   ```

## 📦 Required Libraries

| Library | Version | Purpose |
|---|---|---|
| face_recognition | 1.3.0 | Face detection and recognition |
| opencv-python-headless | 4.x | Image processing |
| numpy | Latest | Numerical computations |
| dlib | 19.x | Face landmark detection |

## 💻 Usage

### 1. Initialize the System
```python
system = FaceAttendanceSystemColab()
```

### 2. Register Users

Register a new user with 5 face samples:
```python
system.register_face("John Doe", samples=5)
```

**Steps during registration:**
- Click the "📸 Capture" button
- Position your face in the camera
- Repeat for all 5 samples
- Face encodings are automatically saved

### 3. Mark Attendance
```python
system.run_attendance()
```

**Process:**
- Click "📸 Capture" to take photo
- System identifies the face
- Attendance is automatically logged with timestamp

### 4. View Attendance Records
```python
system.view_attendance()
```

**Output format:**
```
Name       | Date       | Time     | Status
-----------|------------|----------|--------
Ahmad      | 2026-01-05 | 18:47:10 | Present
Danial     | 2026-01-05 | 18:47:48 | Present
```

## 🔧 Technical Details

### Face Recognition Pipeline

```
Camera Capture → Face Detection → Face Encoding → Compare with Database → Match Found? → Mark Attendance / Unknown Face
```

### Key Parameters

- **Recognition Threshold:** 0.55 (lower = stricter matching)
- **Samples per Person:** 5 (adjustable)
- **Image Format:** JPEG with 80% quality
- **Encoding Model:** dlib's ResNet-based model

### Storage Format

**Face Encodings (`face_encodings.pkl`):**
```python
{
    "Person1": [encoding1, encoding2, ...],
    "Person2": [encoding1, encoding2, ...]
}
```

**Attendance Log (`attendance_log.csv`):**
```csv
Name,Date,Time,Status
Ahmad,2026-01-05,18:47:10,Present
```

## 🎯 How It Works

1. **Registration Phase**
   - Captures multiple face samples
   - Extracts 128-dimensional face encodings using dlib
   - Stores encodings in pickle file for persistence

2. **Recognition Phase**
   - Captures real-time image from webcam
   - Detects and encodes faces
   - Compares against stored encodings using Euclidean distance
   - Marks attendance if distance < 0.55

3. **Logging Phase**
   - Records name, date, time, and status
   - Appends to CSV file for easy export

## 🛡️ Best Practices

### For Better Accuracy
- ✅ Ensure good lighting during registration
- ✅ Capture faces from different angles
- ✅ Maintain consistent distance from camera
- ✅ Avoid occlusions (glasses, masks during registration)
- ✅ Use high-quality webcam

### Security Considerations
- 🔐 Store `face_encodings.pkl` securely
- 🔐 Implement access controls for attendance data
- 🔐 Consider encryption for sensitive face data
- 🔐 Regular backup of attendance logs

## 🐛 Troubleshooting

### "No face detected" error
- Ensure proper lighting
- Move closer to camera
- Check camera permissions

### Face not recognized
- Re-register with more samples
- Adjust recognition threshold
- Ensure similar lighting conditions

### Webcam not working
- Grant browser camera permissions
- Check if camera is in use by another app
- Refresh the Colab page

## 📈 Future Enhancements

- [ ] Multi-face attendance (group photos)
- [ ] Export to Excel with formatting
- [ ] Integration with Google Sheets
- [ ] Email notifications for attendance
- [ ] Dashboard for attendance analytics
- [ ] Anti-spoofing measures
- [ ] Mobile app support

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Taimoor Nasir**

- GitHub: [https://github.com/taimoornasir-AI](https://github.com/taimoornasir-AI)

## 🙏 Acknowledgments

- [face_recognition](https://github.com/ageitgey/face_recognition) by Adam Geitgey
- [dlib](http://dlib.net/) for face detection models
- [Google Colab](https://colab.research.google.com/) for providing free GPU resources

## 📞 Support

For issues and questions:
- 🐛 [Open an issue](https://github.com/taimoornasir-AI/face-attendance-system/issues)
- 💬 [Start a discussion](https://github.com/taimoornasir-AI/face-attendance-system/discussions)

---

<div align="center">
⭐ Star this repository if you find it helpful!

Made with ❤️ by Taimoor Nasir
</div>
**
