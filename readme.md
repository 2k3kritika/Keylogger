# ⌨️ Keylogger with GUI (Python)

A simple Python-based keylogger that records keystrokes and stores them in both **JSON** and **TXT** formats. The project includes a minimal graphical user interface (GUI) built using Tkinter for controlled execution.

---

## 🚀 Features

* 🔹 Records keyboard input (press, hold, release)
* 🔹 Saves logs in:

  * `logs.json` (structured format)
  * `logs.txt` (readable format)
* 🔹 Real-time logging of keystrokes
* 🔹 Simple GUI to start the keylogger
* 🔹 Lightweight and easy to run

---

## 🛠️ Technologies Used

* **Python**
* `pynput` – keyboard event listening
* `json` – structured data storage
* `tkinter` – GUI interface

---

## 📌 How It Works

### 1. Keyboard Listener

* Uses `pynput.keyboard.Listener`
* Captures:

  * Key Press
  * Key Hold
  * Key Release

---

### 2. Data Storage

#### 🔸 JSON File (`logs.json`)

* Stores structured logs:

```json
[
  {"Pressed": "'a'"},
  {"Held": "'a'"},
  {"Released": "'a'"}
]
```

---

#### 🔸 TXT File (`logs.txt`)

* Stores continuous keystroke stream:

```
abcde...
```

---

### 3. Logging Logic

* **on_press()**

  * Detects first press vs hold
  * Stores event in JSON

* **on_release()**

  * Logs release event
  * Updates both JSON and TXT files

---

### 4. GUI Control

* Simple Tkinter window
* Button: **Start Keylogger**
* Starts listener when clicked

---

## 🖥️ Installation & Usage

### 1. Install Dependencies

```bash id="kl1"
pip install pynput
```

---

### 2. Run the Program

```bash id="kl2"
python keylogger.py
```

---

### 3. Start Logging

* Click **"Start Keylogger"**
* Keystrokes will begin recording
* Logs saved in project directory

---

## 📊 Example Output

### logs.json

```json id="kl3"
[
  {"Pressed": "'h'"},
  {"Released": "'h'"},
  {"Pressed": "'i'"},
  {"Released": "'i'"}
]
```

---

### logs.txt

```id="kl4"
hi
```

---

## 🧠 Key Concepts Demonstrated

* Event-driven programming
* Keyboard input interception
* File handling (JSON & TXT)
* GUI interaction using Tkinter
* Real-time data logging

---

## 🎯 Use Cases (Educational)

* Understanding how input monitoring works
* Learning event listeners in Python
* Demonstrating risks of unsecured systems
* Cybersecurity awareness and defense concepts

---

## ⚠️ Ethical & Legal Disclaimer

This project is created **strictly for educational purposes only**.

* Do NOT use this tool on systems without explicit permission
* Unauthorized keylogging is illegal and unethical
* Always follow cybersecurity laws and ethical guidelines

---

## ⚠️ Limitations

* No encryption for stored logs
* Logs everything (no filtering of sensitive fields)
* Easily detectable by antivirus/security tools
* No stealth or persistence mechanism

---

## 👩‍💻 Author

**Kritika**

---

## 🙌 Acknowledgment

Built as part of a cybersecurity learning journey to understand how keystroke monitoring works and why it is a critical security concern.

---
