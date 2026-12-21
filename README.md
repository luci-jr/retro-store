<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/LANG-ENGLISH-0969DA?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English" /></a>
  &nbsp;
  <a href="README.pt-BR.md"><img src="https://img.shields.io/badge/LANG-PORTUGU%C3%8AS%20(BR)-24292F?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Português (BR)" /></a>
</p>

<div align="center">

<img src="https://raw.githubusercontent.com/marcusolsson/gophers/master/pixel_gopher.png" width="100" alt="Pixel Gopher">

# 🕹️ R E T R O - S T O R E 🕹️
**[ WEB APP EDITION ]**

<br>
<p><i>>> P R E S S   S T A R T   T O   P L A Y <<</i></p>

---

</div>

```text
🎮 [ B O O T _ S E Q U E N C E ]
> STARTING_SYSTEM..................... [OK]
> LOADING_GO_MODULES.................. [OK]
> CHECKING_HTTP_ROUTES................ [OK]
> CONNECTING_POSTGRESQL............... [OK]
> RETRO_8BIT_MODE_ENABLED............. [OK]
> SYSTEM_READY.
```

<br>

## 👾 [ P R O J E C T _ M I S S I O N ]

**Retro Store** is a web application built in **Go (Golang)** focused on hands-on practice with:
- MVC Architecture
- Full CRUD
- Database operations
- HTTP routing
- HTML templates
- Back-end structure without heavy frameworks
- Lightweight front-end interactions with Vanilla JS

The entire interface is inspired by:
- 🎮 80s arcades
- 🕹️ Retro consoles
- 💾 Classic terminals
- 👾 Pixel Art + Neon UI

<br>

## 🧩 [ S Y S T E M _ E N G I N E ]

```text
╔══════════════════════════════════╗
║        CORE TECHNOLOGIES         ║
╚══════════════════════════════════╝
```

| ⚡ LAYER | 🎯 TECHNOLOGY |
| :--- | :--- |
| 👨‍💻 Language | Go (Golang) |
| 🌐 Front-end | HTML5 + CSS3 + Vanilla JS |
| 🎨 Interface | Retro Pixel UI |
| 🗄️ Database | PostgreSQL |
| 📦 Container | Docker |
| 🔌 SQL Driver | lib/pq |
| 🚨 Alerts | SweetAlert2 |

<br>

## 🏛️ [ M V C _ A R C H I T E C T U R E ]

```text
  [ PLAYER ]
      ↓
[ CONTROLLERS ]
      ↓
  [ MODELS ]
      ↓
[ POSTGRESQL ]
```

### 📂 Project Structure
```text
📦 retro-store
 ┣ 📂 controllers
 ┃ ┗ 📜 produtosController.go
 ┣ 📂 models
 ┃ ┗ 📜 produtosModel.go
 ┣ 📂 routes
 ┃ ┗ 📜 routes.go
 ┣ 📂 templates
 ┃ ┣ 📜 _head.html
 ┃ ┣ 📜 _menu.html
 ┃ ┣ 📜 index.html
 ┃ ┣ 📜 produto.html
 ┃ ┗ 📜 edit.html
 ┣ 📂 static
 ┃ ┗ 📂 css
 ┃   ┗ 📜 retro.css
 ┣ 📜 main.go
 ┗ 📜 go.mod
```

<br>

## 🛠️ [ M O D U L E S _ U S E D ]

*   **⚙️ `net/http`**: Creates the web server, manages routes, listens for HTTP requests, and serves responses to the browser.
*   **📁 `http.FileServer`**: Serves static assets such as `/static/` and `/images/` (CSS, images, and visual assets).
*   **🧠 `html/template`**: Server-Side Rendering (SSR) engine rendering dynamic HTML pages from the Go back-end.
*   **🗄️ `database/sql`**: Database layer talking to PostgreSQL using `db.Query()`, `db.Exec()`, and `db.Prepare()`.
*   **🔢 `strconv`**: Type conversion for HTML form inputs (e.g., `strconv.Atoi(id)` and `strconv.ParseFloat(preco, 64)`).

<br>

## 🐘 [ D A T A B A S E ]

### 🐳 PostgreSQL + Docker
The database runs inside a Docker container for:
- ✅ Isolated environment
- ✅ Easy replication
- ✅ Fast setup
- ✅ Standardized tooling

### 🔒 SQL Security
The application uses `.Prepare()` for *Prepared Statements*, effectively preventing **SQL Injection** attacks.

<br>

## 📦 [ I N S T A L L A T I O N ]

**🎯 1. Clone the repository**
```bash
$ git clone https://github.com/luci-jr/retro-store.git
```

**🎯 2. Enter the folder**
```bash
$ cd retro-store
```

**🎯 3. Install dependencies**
```bash
$ go mod tidy
```

**🎯 4. Run the server**
```bash
$ go run main.go
```

**🎯 5. Open in your browser**  
🔗 [http://localhost:8000](http://localhost:8000)

<br>

## 🕹️ [ G A M E P L A Y ]

### ✅ Features
- [x] Create products
- [x] List products
- [x] Edit products
- [x] Delete products
- [x] 8-bit retro interface
- [x] PostgreSQL integration
- [x] MVC architecture

<br>

### 📸 Screenshots

#### 📊 Main Screen (Inventory)
![Main Screen](images/screenshots/print_inventario.png)

#### 📝 Edit Screen
![Edit Screen](images/screenshots/print_edicao.png)

#### ⚠️ Edit Confirmation
![Edit Confirmation](images/screenshots/print_modal_editar.png)

#### 🗑️ Delete Confirmation
![Delete Confirmation](images/screenshots/print_modal_excluir.png)

<br>

## 🚀 [ P R O J E C T _ G O A L ]

This project was built to solidify skills in Go back-end development, MVC structure, full CRUD, relational databases, Docker, server-side rendering, code organization, and practical HTTP — using mostly the Go standard library to understand how the web works **without heavy abstractions**.

<br>
<div align="center">

```text
█▀▀ ▄▀█ █▀▄▀█ █▀▀   █▀█ █░█ █▀▀ █▀█
█▄█ █▀█ █░▀░█ ██▄   █▄█ ▀▄▀ ██▄ █▀▄
```
<p><b>>> GAME OVER? NEGATIVE.</b></p>
<p><b>>> NEXT LEVEL UNLOCKED...</b></p>

<img src="https://media.giphy.com/media/13HgwGsXF0aiGY/giphy.gif" width="220" alt="Pixel Art GIF"/> 

</div>
