<div align="center">

# 💰 Your Pocket

### *Your personal finance tracker - simple, beautiful, and always with you.*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green?style=for-the-badge)](https://docs.python.org/3/library/tkinter.html)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge)](https://github.com)

<br/>

> 🪴 A lightweight, pastel-themed desktop app to track your spending and money owed - no internet, no subscriptions, no fluff.

<br/>

![Dashboard Preview](assets/dashboard.png)

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| 📊 **Live Dashboard** | See your total spent and money owed at a glance |
| ➕ **Add Transactions** | Log expenses or IOUs with category, event tag & type |
| 🔍 **Event Filter** | Search and filter history by event name instantly |
| ✏️ **Edit & Delete** | Modify or remove any past transaction |
| 🗑️ **Clear All** | Wipe your history with a single confirmed action |
| 💾 **Auto-Save** | All data persisted locally to `finance_data.json` |
| 🎨 **Pastel UI** | Clean, minimal aesthetic that's easy on the eyes |

---

## 🖥️ Screenshots

<div align="center">

| Dashboard | History & Filters |
|:---------:|:-----------------:|
| ![Dashboard](assets/dashboard.png) | ![History](assets/history.png) |

</div>

---

## 🚀 Getting Started

### Prerequisites

Make sure you have **Python 3.8+** installed. Tkinter comes bundled with most Python installations.

```bash
python --version   # Should be 3.8 or higher
```

> **Linux users:** If Tkinter isn't available, install it with:
> ```bash
> sudo apt-get install python3-tk
> ```

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/your-pocket.git
cd your-pocket
```

**2. Run the app**
```bash
python your_pocket.py
```

That's it - no external dependencies! 🎉

---

## 📖 How to Use

### ➕ Adding a Transaction

1. Open the **Dashboard** tab
2. Enter the **amount** in ₹
3. Select a **category** (Food, Transport, Shopping, etc.)
4. Optionally add an **event name** (e.g., `Goa Trip`, `Office Party`)
5. Choose the **type** - *"I spent this"* or *"Someone owes me"*
6. Hit **Add Transaction** - you'll be taken straight to History!

### 🔍 Filtering by Event

- Switch to the **History & Filters** tab
- Type any event name in the **Search Event** box
- Click **Filter** to narrow results - totals update automatically
- Click **Clear Filter** to reset the view

### ✏️ Editing a Transaction

- Click any row in the history table to select it
- Press **Edit Selected**
- Update the fields in the popup and click **Save Changes**

### 🗑️ Deleting Records

- **Single entry:** Select a row → click **Delete Selected**
- **Everything:** Click **Clear All History** and confirm the prompt

---

## 🗂️ Project Structure

```
your-pocket/
│
├── assets/
│   ├── dashboard.png        # Dashboard screenshot
│   └── history.png          # History tab screenshot
├── your_pocket.py           # Main application file
├── finance_data.json        # Auto-generated data store (created on first run)
└── README.md                # You're reading this!
```

---

## 🎨 Colour Palette

The app uses a soft, pastel design language for a calm and focused experience.

| Role | Name | Hex |
|---|---|---|
| 🟢 Success / Add | Pastel Mint | `#B5EAD7` |
| 🔵 Tabs / Accents | Pastel Periwinkle | `#C7CEEA` |
| 🩷 Warnings | Pastel Coral | `#FFB7B2` |
| 🔴 Destructive | Pastel Red | `#FF9AA2` |
| 🟡 Filters | Pastel Lemon | `#F9F871` |
| ⚪ Background | Off-White | `#FDFBF7` |

---

## 💡 Roadmap

- [ ] 📈 Monthly spending charts & graphs
- [ ] 📤 Export to CSV / Excel
- [ ] 🏷️ Custom category creation
- [ ] 👥 Split expense tracking (who paid what)
- [ ] 🌙 Dark mode support
- [ ] 🔔 Budget limit alerts

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. **Fork** the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add some amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a **Pull Request**

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">

Made with 💚 and a lot of ₹ tracking in mind.

⭐ **Star this repo** if Your Pocket helps you stay on budget!

</div>