# 🧩 Age Calculator with Exact Calendar Math

A modern and accurate **Age Calculator** built using **HTML, CSS, and Vanilla JavaScript**. This project calculates a person's exact age in **years, months, and days**, includes **strong client-side validation**, and displays a **next birthday countdown** within a clean and responsive user interface.

---

## 🗝️ Introduction

Age calculation may seem simple, but true accuracy requires respecting real calendar rules such as **different month lengths** and **leap years**. This project demonstrates how to implement precise calendar-based logic instead of relying on unreliable millisecond approximations.

---

## 🧩 Project Overview

This is a **single-page web application** with a split layout:

- 🔹 **Left Side**
  - Date of birth input
  - Action buttons (Calculate, Use Today, Clear)
  - User feedback messages

- 🔹 **Right Side**
  - Exact age displayed as **Years / Months / Days**
  - Additional information such as the **next birthday countdown**

The application is fully responsive and works seamlessly on both desktop and mobile devices.

---

## ✨ Features

### ✅ Exact Age Calculation
- Calculates age using **year, month, and day components**.
- Implements **borrowing logic** when days or months become negative.
- Correctly handles **leap years** and **different month lengths**.

### 🛡️ Strong Client-Side Validation
- Prevents empty input.
- Blocks **future birth dates**.
- Restricts unrealistic years (e.g., before 1900).
- Displays clear **success (✅)** and **error (❌)** messages.

### 🎂 Next Birthday Countdown
- Determines the upcoming birthday.
- Calculates the **number of days remaining**.
- Uses **date-only comparisons** to avoid timezone issues.

### 🎨 Modern & Responsive UI
- Dark theme with **card-based layout**.
- **Chips** for status and date display.
- **Responsive grid** that adapts from two columns to one on smaller screens.

### ⚡ Enhanced User Experience
- **Ready status** when the date changes.
- **"Use Today"** button for quick testing.
- **Clear** button to reset the interface.

---

## 🧬 Core Concepts Demonstrated

- **Responsive Design** using CSS Grid and Flexbox.
- **DOM Manipulation** with `getElementById()` for efficient UI updates.
- **Calendar-Based Date Math** for precise age calculations.
- **Client-Side Validation** to ensure reliable input.
- **User Experience (UX)** improvements through clear feedback.

---

## 🛠️ Technologies Used

- **HTML5** – Structure of the application.
- **CSS3** – Styling, dark theme, and responsive layout.
- **Vanilla JavaScript (ES6)** – Logic for validation and calculations.

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/age-calculator.git
