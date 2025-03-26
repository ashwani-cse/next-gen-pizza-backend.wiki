# Installing and Switching Between JDK 17 and JDK 24 on macOS

## **Step 1: Download JDK 24**
Go to the official OpenJDK website:

🔗 [[Download JDK 24](https://jdk.java.net/)](https://jdk.java.net/)

Download the **macOS x64 tar.gz** file. It will be saved in the `Downloads` folder by default.

---

## **Step 2: Extract JDK 24**
Move the downloaded JDK 24 tarball to a proper location and extract it.

```bash
mkdir -p ~/Library/Java/JavaVirtualMachines
mv ~/Downloads/openjdk-24_macos-x64_bin.tar.gz ~/Library/Java/JavaVirtualMachines/
cd ~/Library/Java/JavaVirtualMachines/
tar -xzf openjdk-24_macos-x64_bin.tar.gz
```

### **Verify Extraction**
Check if the extracted folder exists:

```bash
ls ~/Library/Java/JavaVirtualMachines/
```
**Expected output:**
```
temurin-17.0.10
jdk-24
```

Find the extracted **JDK 24 path**:

```bash
ls ~/Library/Java/JavaVirtualMachines/jdk-24/
```
It should contain `Contents/Home`, so the **JDK 24 path** is:

```
/Users/ashwanikumar/Library/Java/JavaVirtualMachines/jdk-24/Contents/Home
```

---

## **Step 3: Set JDK 24 as Default**
Since `.zshrc` does not exist, create it and add JDK 24 as the default.

```bash
touch ~/.zshrc
nano ~/.zshrc
```

**Add the following lines:**

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 24)
export PATH=$JAVA_HOME/bin:$PATH
```

Save and exit (**Ctrl + X → Y → Enter**).

Apply changes:

```bash
source ~/.zshrc
```

Verify:

```bash
java -version
```

**Expected output:**
```
openjdk 24 ...
```

---

## **Step 4: Easily Switch Between JDK 17 & JDK 24**
Instead of editing `.zshrc` every time, add alias commands for switching.

```bash
nano ~/.zshrc
```

**Add these lines at the end:**

```bash
alias use_java17="export JAVA_HOME=$(/usr/libexec/java_home -v 17) && export PATH=$JAVA_HOME/bin:$PATH"
alias use_java24="export JAVA_HOME=$(/usr/libexec/java_home -v 24) && export PATH=$JAVA_HOME/bin:$PATH"
```

Save and exit (**Ctrl + X → Y → Enter**).

Apply changes:

```bash
source ~/.zshrc
```

---

## **Step 5: Switching Between JDK Versions**
- **Switch to JDK 17:**
  ```bash
  use_java17
  ```
- **Switch to JDK 24:**
  ```bash
  use_java24
  ```

Verify the version:

```bash
java -version
```

---

## ✅ **Final Setup Summary**
✔ **JDK 24 downloaded from [[jdk.java.net](https://jdk.java.net/)](https://jdk.java.net/)**  
✔ **JDK 24 installed from tar.gz**  
✔ **JDK 24 set as default**  
✔ **One-command switch between JDK 17 & JDK 24 using `java_home`**  

This `.md` file is **GitHub Wiki ready** and fully **copy-paste friendly**. Let me know if you need any modifications! 🚀