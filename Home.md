
Welcome to the QR-Code-Based-Vehicle-Rental-System wiki!

Here’s a structured **Wiki** for your **QR-Code-Based Vehicle Rental System** GitHub repository. This will help organize project documentation efficiently.

---

# **QR-Code-Based Vehicle Rental System Wiki**

## **Home**
Welcome to the **QR-Code-Based Vehicle Rental System** wiki! This project provides a streamlined rental process by generating and scanning QR codes for vehicles. It ensures accurate rental tracking and cost calculation using Python, Tkinter, and OpenCV.

---

## **1. Overview**
### **Purpose**
The system automates vehicle rental management by:
- Generating QR codes with rental details.
- Scanning QR codes to retrieve and calculate rental costs.
- Providing a user-friendly GUI for ease of use.

### **Technologies Used**
- **Python** (Core Logic)
- **Tkinter** (GUI)
- **OpenCV** (QR Code Scanning)
- **JSON** (Data Handling)
- **PIL (Pillow)** (Image Processing)
- **Datetime Module** (Time Calculation)

---

## **2. Features**
- **QR Code Generation**: Embeds vehicle ID, rental rate, and timestamp.
- **QR Code Scanning**: Extracts and calculates rental cost based on duration.
- **Real-Time Cost Calculation**: Computes cost based on rental rate per minute.
- **GUI Interface**: Intuitive Tkinter-based interface for both generator and scanner.
- **Error Handling**: Ensures smooth user experience with validations and pop-up messages.

---

## **3. Installation**
### **Prerequisites**
Ensure you have the following installed:
- Python 3.x
- Required dependencies:
  ```sh
  pip install qrcode[pil] opencv-python tkinter pillow
  ```

### **Clone Repository**
```sh
git clone https://github.com/yourusername/QR-Code-Based-Vehicle-Rental-System.git
cd QR-Code-Based-Vehicle-Rental-System
```

### **Run the Application**
To generate a QR Code:
```sh
python qr_generator.py
```
To scan and validate a QR Code:
```sh
python qr_scanner.py
```

---

## **4. Usage Guide**
### **Step 1: Generate a QR Code**
1. Enter Vehicle ID and Rental Rate (per minute).
2. Click **"Generate QR Code"**.
3. Save the generated QR Code image.

### **Step 2: Scan a QR Code**
1. Run the scanner application.
2. Hold the QR Code in front of the webcam.
3. The system calculates rental duration and total cost.
4. A pop-up displays rental details.

---

![Screenshot 2025-02-08 182738](https://github.com/user-attachments/assets/df777041-acf4-40f2-9cb2-8aea5b60915e)
![Screenshot 2025-02-08 182810](https://github.com/user-attachments/assets/4f68da3f-63dd-4957-89f4-7dd38d7eb720)


## **5. Applications**
- **Vehicle Rental Management**
- **Car & Bike Sharing Systems**
- **Parking Ticketing Systems**
- **Digital Asset Tracking**

---

## **6. Future Enhancements**
- Integration with databases for storing rental records.
- Mobile app compatibility for QR scanning.
- Enhanced security features using encrypted QR codes.

---

## **7. Contributors**
- **[Rishik kumar]** - Developer


---

## **8. License**
This project is licensed under the **MIT License**. See the [[LICENSE](https://chatgpt.com/LICENSE)](../LICENSE) file for details.

