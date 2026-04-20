# NMOS-Feedback-Amplifier

Analysis of voltage-current feedback NMOS amplifier including gain, impedance, bandwidth and linearity using LTSpice
# 🔬 NMOS Feedback Amplifier Analysis



\## 👤 Student Information



\* \*\*Name:\*\* Murat Emre Demirci

\* \*\*Student ID:\*\* 1316180150



\---



\## 📘 Course



Electronics Circuits II – Design Homework



\---



\## 📌 Project Overview



This project analyzes a \*\*voltage-current negative feedback NMOS amplifier\*\*.



The circuit is evaluated in two conditions:



\* Without feedback

\* With feedback



The goal is to observe how negative feedback affects circuit performance.



\---



\## 📄 Assignment Description



👉 



The following parameters are analyzed:



\* Gain

\* Input \& Output Impedance

\* Bandwidth

\* Linearity



\---



\## ⚙️ Circuit Description



The circuit is based on an \*\*NMOS source follower\*\* configuration using:



\* MOSFET: STD95N04

\* Biasing resistors

\* Source resistor (RS)

\* Feedback network (RF, RSF)



With feedback:



\* Output current is sensed

\* Converted into voltage

\* Fed back to the input (series-shunt feedback)



\---



\## 📊 Analysis



\### 🔹 1. Gain



\* Without feedback: \~0.9

\* With feedback: \~0.7



✔️ Feedback reduces gain but increases stability 



\---



\### 🔹 2. Input / Output Impedance



\* Input impedance:



&#x20; \* High → Higher (with feedback)



\* Output impedance:



&#x20; \* Low → Much lower (with feedback)



✔️ Feedback improves impedance matching 



\---



\### 🔹 3. Bandwidth



\* Without feedback: Narrow

\* With feedback: Wide



✔️ Gain-bandwidth tradeoff observed



\---



\### 🔹 4. Linearity



\* Without feedback:



&#x20; \* Distorted output



\* With feedback:



&#x20; \* More sinusoidal output

&#x20; \* Reduced distortion



✔️ Feedback suppresses nonlinearity



\---



\## 📈 Key Observations



From simulation results (see pages 6–9):



\* Feedback stabilizes gain

\* Increases bandwidth

\* Reduces distortion

\* Improves overall performance



The output waveform becomes significantly more accurate after feedback is applied.



\---



\## 📂 Repository Structure



```bash

screenshots/

circuits/

report.pdf

README.md

```



\---



\## 📎 Report



Full report:

👉 



\---



\## 🛠️ Tools Used



\* LTSpice

\* STD95N04 NMOS Model



\---



\## 🚀 Conclusion



This study demonstrates that:



\* Negative feedback is essential in analog design

\* It improves stability and linearity

\* Enhances bandwidth

\* Optimizes impedance characteristics



Although gain decreases, overall system performance improves significantly.



\---



\## 👨‍💻 Author



Murat Emre Demirci



