# ⌨️ Simple Keylogger (Educational Use Only) | Aatheka Abdul Kadar

This is a simple Python-based **keylogger** created using the [`pynput`](https://pypi.org/project/pynput/) library.  
It captures keystrokes and saves them into a log file (`keylog.txt`).

⚠️ **Disclaimer:**  
This project is strictly for **educational purposes only** (e.g., learning about cybersecurity, penetration testing, or how attackers might exploit such tools).  
**Do not use it for malicious purposes** such as spying, stealing credentials, or violating privacy. Misuse of this code may be **illegal** in your country.

---

## ⚙️ Features

- Logs every key pressed on the keyboard
- Saves output to a file (`keylog.txt`)
- Captures both characters and special keys (e.g., `Enter`, `Space`, `Shift`)
- Runs until **ESC key** is pressed

---

## 📦 Requirements

- Python 3.x  
- [`pynput`](https://pypi.org/project/pynput/) library  

Install `pynput` with:

```bash
pip install pynput
```

---

##▶️ Usage

1. Save the script as keylogger.py

2. Run the program:

```bash
python keylogger.py
```

3. The program will:

	- Start logging keystrokes immediately

	- Save them to keylog.txt in the same folder

	- Stop when ESC is pressed

---

##⚠️ Ethical Use Only

- This project is for learning how keyloggers work in cybersecurity.

- Use it only on your own machine or in an authorized environment (like a lab setup).

- Do not use it to monitor others without consent — this may be illegal.

---

##📜 License

- This project is available under the MIT License.
- By using it, you agree to use it only for ethical and educational purposes.