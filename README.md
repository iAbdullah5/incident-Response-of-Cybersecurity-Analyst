# 🛡️ تحليل الاستجابة لحوادث الأمن السيبراني | Cybersecurity Incident Response Analysis

هذا المستودع يوثق المهام التقنية والتحديات التي واجهتها خلال برنامج التدريب الافتراضي (Misk & STC) ومسار التطوير الشخصي في الأمن السيبراني.

---

## 🔍 سجل المهام والتحديات التقنية | Technical Case Study

### 1. مراقبة سجلات النظام | SIEM Analysis (Splunk)
* **المشكلة (The Problem):** مواجهة كمية هائلة من البيانات والتنبيهات (False Positives) التي تشتت الانتباه عن الهجوم الحقيقي.
    * *Faced a high volume of noise and false positives in logs, making it difficult to isolate real threats.*
* **الحل (The Solution):** استخدام استعلامات دقيقة للبحث عن رموز الفشل (Status Codes) وربطها بعناوين الـ IP لتحديد نمط الهجوم.
    * *Filtered results using targeted search queries to identify failed login patterns and correlate them with source IPs for timeline analysis.*

---

### 2. فحص البريد الإلكتروني | Email Phishing Analysis
* **المشكلة (The Problem):** وصول رسالة تحتوي على رابط مختصر (Shortened URL) يخفي وجهة التصيد الحقيقية.
    * *Encountered a phishing email with a shortened URL masking a malicious landing page.*
* **الحل (The Solution):** فحص الـ Header يدوياً لكشف مصدر البريد، واستخدام بيئة معزولة (Sandbox) لفحص الرابط دون خطر.
    * *Analyzed email headers to reveal the true sender and used sandbox tools to safely inspect the URL, uncovering a fake STC login page.*

---

### 3. تحليل حركة الشبكة | Network Traffic Analysis (Wireshark)
* **المشكلة (The Problem):** صعوبة تتبع سيناريو الاختراق يدوياً وسط آلاف الحزم في ملف الـ PCAP.
    * *Manually tracing an attack path within thousands of packets was time-consuming and inefficient.*
* **الحل (The Solution):** استخدام فلاتر متقدمة وميزة **Follow TCP Stream** لرؤية الأوامر والبيانات المسربة بوضوح.
    * *Applied SYN Scan filters `tcp.flags.syn == 1 && tcp.flags.ack == 0` and used "Follow TCP Stream" to reconstruct the attacker's commands and session data.*

---

## 💡 ملاحظة إضافية | Learning Philosophy

* **التحدي (Challenge):** وجدت أن مسار **Pre Security** في TryHackMe يغلب عليه الجانب النظري، مما لا يكفي لبناء مهارة تقنية عميقة.
    * *Found the TryHackMe "Pre Security" path to be heavily theoretical, which wasn't enough for deep technical proficiency.*
* **الحل (Solution):** انتقلت فوراً للتطبيق العملي على أدوات مثل **Nmap** و **Burp Suite** لتعزيز المهارات اليدوية وفهم آلية العمل الفعلي.
    * *Shifted focus to hands-on practice with Nmap and Burp Suite to gain real-world technical experience.*

---
**Prepared by: Abdullah Alshammari**
*Applied Network Systems Engineering Specialist*
