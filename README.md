<img src="assets/header.svg" alt="Achmad Fauzan - packets in, insights out" width="100%">

<p align="center">
  <img src="assets/terminal.svg" alt="$ whoami: mahasiswa UNNES, aspiring Android developer" width="680" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/base-Jawa_Tengah,_ID-d29922?style=for-the-badge&labelColor=0d1117" alt="base" />
  <img src="https://img.shields.io/badge/kampus-UNNES-58a6ff?style=for-the-badge&labelColor=0d1117" alt="kampus" />
</p>

<br/>

## 🖥️ `$ neofetch`

```text
        .--.           achmad@fauzan
       |o_o |          ─────────────────────────────────────
       |:_/ |          OS        Mahasiswa · Universitas Negeri Semarang
      //   \ \         Host      Jawa Tengah, Indonesia
     (|     | )        Focus     Android development (Kotlin · Compose)
    /'\_   _/`\        Kernel    networking + hardware
    \___)=(___/        Shell     backend & data processing
                       Uptime    on GitHub since Aug 2024
                       Packages  Kotlin · Go · Python · C++ · JavaScript · SQL
                       Motto     pelan-pelan asal konsisten
```

> **TL;DR** - aspiring **Android developer**. Fokus saya Kotlin & Compose; backend, networking, dan hardware saya kerjakan karena penasaran. Hati di hardware, tangan di software.

<br/>

## 🧬 `$ cat About.kt`

```kotlin
data class Developer(
    val name: String,
    val campus: String,
    val focus: String,
    val alsoInto: List<String>,
    val learning: List<String>,
    val openTo: List<String>,
)

fun main() {
    val me = Developer(
        name = "Achmad Fauzan",
        campus = "Universitas Negeri Semarang",
        focus = "Android development",
        alsoInto = listOf("networking", "hardware", "mikrokontroler", "backend"),
        learning = listOf("Kotlin Multiplatform", "Compose", "Golang", "OpenGL"),
        openTo = listOf("magang Android", "kolaborasi", "project iseng yang serius"),
    )

    while (me.isCurious()) {
        me.learn()
        me.build()
        me.ngeteh() // wajib, bukan opsional
    }
}
```

<br/>

## 📂 `$ ls -l ~/projects`

<table>
  <tr>
    <td valign="top">
      <h3>⭐ <a href="https://github.com/AchmadFauzan1156/StudyFlow">StudyFlow</a> <sub>featured · Android + Windows</sub></h3>
      <p>Offline-first study app for university students: notes per course, assignment deadlines, and AI-generated summaries, quizzes, and PDF Q&amp;A with page citations. One Kotlin Multiplatform codebase ships as an Android APK and a Windows installer.</p>
      <ul>
        <li><b>Shared UI</b> with Compose Multiplatform and Material 3 for Android and desktop.</li>
        <li><b>Offline-first data</b>: writes go to a local Room database first and sync when online; edits to different fields merge automatically, real conflicts are shown for the user to resolve.</li>
        <li><b>Background work</b>: hourly sync with WorkManager and deadline reminders 24 h and 1 h before.</li>
        <li><b>Clean wiring</b>: Koin for DI, Ktor client, coroutines, and kotlinx.serialization.</li>
        <li><b>AI backend</b>: FastAPI + pgvector hybrid search (vector + keyword, RRF) with answers streamed over SSE.</li>
        <li><b>CI</b>: secret scanning, ktlint, shared tests, and instrumentation tests on an Android emulator.</li>
      </ul>
      <img src="https://img.shields.io/badge/Kotlin_Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin Multiplatform" />
      <img src="https://img.shields.io/badge/Compose_Multiplatform-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Compose Multiplatform" />
      <img src="https://img.shields.io/badge/Room-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Room" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
      <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
      <br/>
      <a href="https://github.com/AchmadFauzan1156/StudyFlow/releases/latest"><img src="https://img.shields.io/github/v/release/AchmadFauzan1156/StudyFlow?style=flat-square&color=3fb950&labelColor=0d1117&label=download" alt="latest release" /></a>
      <a href="https://github.com/AchmadFauzan1156/StudyFlow/actions/workflows/ci.yml"><img src="https://github.com/AchmadFauzan1156/StudyFlow/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/StudyFlow?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>☕ <a href="https://github.com/AchmadFauzan1156/SeduhPoint">SeduhPoint</a></h3>
      <p>Loyalty and promo system for a multi-branch coffee shop. The cashier records a sale, points and promos are applied automatically, and the owner monitors every branch from one dashboard.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <img src="https://img.shields.io/badge/html%2Ftemplate-SSR-E34F26?style=flat-square&logo=html5&logoColor=white" alt="SSR" />
      <br/>
      <a href="https://github.com/AchmadFauzan1156/SeduhPoint/actions/workflows/ci.yml"><img src="https://github.com/AchmadFauzan1156/SeduhPoint/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/SeduhPoint?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
    <td width="50%" valign="top">
      <h3>📦 <a href="https://github.com/AchmadFauzan1156/stokaja-backend">StokAja</a> <sub>full-stack</sub></h3>
      <p>Inventory management system. An Express API with JWT auth pushes stock changes to every open dashboard in real time over Socket.IO; the customer app and admin dashboard are both live on Vercel.</p>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
      <br/>
      <a href="https://stokaja-frontend.vercel.app"><img src="https://img.shields.io/badge/demo-user-3fb950?style=flat-square&logo=vercel&logoColor=white&labelColor=0d1117" alt="demo user" /></a>
      <a href="https://stokaja-admin-frontend.vercel.app"><img src="https://img.shields.io/badge/demo-admin-d29922?style=flat-square&logo=vercel&logoColor=white&labelColor=0d1117" alt="demo admin" /></a>
      <a href="https://github.com/AchmadFauzan1156/stokaja-frontend"><img src="https://img.shields.io/badge/repo-frontend-58a6ff?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="repo frontend" /></a>
      <a href="https://github.com/AchmadFauzan1156/stokaja-admin-frontend"><img src="https://img.shields.io/badge/repo-admin-58a6ff?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="repo admin" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 <a href="https://github.com/AchmadFauzan1156/OpenGL">OpenGL</a></h3>
      <p>Computer graphics notes and experiments in modern OpenGL, from a single triangle to textured, moving objects driven by shaders.</p>
      <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
      <img src="https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white" alt="OpenGL" />
      <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
      <br/>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/OpenGL?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
    <td width="50%" valign="top">
      <h3>🐹 <a href="https://github.com/AchmadFauzan1156/Pemrograman-Web-Golang">Go Web Programming</a></h3>
      <p>Eleven step-by-step Go web projects: from the first handler and templates to MySQL CRUD, sessions, role-based access control, and CSRF protection.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
      <img src="https://img.shields.io/badge/net%2Fhttp-00ADD8?style=flat-square&logo=go&logoColor=white" alt="net/http" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <br/>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/Pemrograman-Web-Golang?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
  </tr>
</table>

<br/>

## 🗺️ `$ nmap --topology fauzan`

Kalau yang saya kerjakan digambar sebagai jaringan, kira-kira begini. Satu gateway, tiga switch, tiap project punya VLAN sendiri:

```mermaid
flowchart LR
    GW{{"🛜 fauzan<br/>gateway"}}

    GW --- SW1["🔀 switch-kuliah"]
    GW --- SW2["🔀 switch-project"]
    GW --- SW3["🔀 switch-ngoprek"]

    subgraph V10["VLAN 10 · Grafika Komputer"]
        OGL["🎨 OpenGL<br/>C++ · GLFW · GLAD · stb_image<br/>shader, texture, uniform · CMake"]
    end

    subgraph V20["VLAN 20 · Pemrograman Web"]
        direction TB
        GO["🐹 Golang<br/>net/http · html/template<br/>session, RBAC, CSRF"]
        SP["☕ SeduhPoint<br/>poin member & promo<br/>kedai kopi multi-cabang"]
        SPD[("MySQL / MariaDB")]
        GO --> SP
        SP --> SPD
    end

    subgraph V30["VLAN 30 · StudyFlow"]
        direction TB
        SFC["📱 client<br/>Kotlin Multiplatform · Compose<br/>Room · WorkManager · Koin"]
        SFA["⚙️ backend<br/>Python · FastAPI"]
        SFD[("PostgreSQL + pgvector<br/>Supabase Auth")]
        SFG["✨ Gemini API"]
        SFC --> SFA
        SFA --> SFD
        SFA --> SFG
    end

    subgraph V40["VLAN 40 · StokAja"]
        direction TB
        STF["🛒 frontend<br/>Next.js · React · Tailwind"]
        STB["📦 backend<br/>Express · JWT · Socket.IO"]
        STD[("MongoDB")]
        STF --> STB
        STB --> STD
    end

    subgraph V50["VLAN 50 · Lab"]
        LAB["🔧 networking & hardware<br/>ESP32 · Docker"]
    end

    SW1 --- V10
    SW1 --- V20
    SW2 --- V30
    SW2 --- V40
    SW3 --- V50
```

<br/>

## ⚙️ `$ top`

```text
PID   TASK                              STATE      NOTE
001   mendalami Android (Kotlin)        running    fokus utama
002   StudyFlow (KMP + FastAPI)         running    maintained
003   SeduhPoint (Go + MySQL)           running    semester ini
004   ngulik networking & hardware      running    hobi yang nggak pernah selesai
005   tugas kuliah                      running    priority: realtime
006   tidur cukup                       sleeping   segmentation fault
```

<br/>

## 🧰 `$ ls ~/toolbox`

<p align="center"><b>Bahasa</b></p>

<p align="center">
  <img src="assets/kotlin.svg" alt="Kotlin" width="92" />
  <img src="assets/go.svg" alt="Go" width="92" />
  <img src="assets/cpp.svg" alt="C++" width="92" />
  <img src="assets/javascript.svg" alt="JavaScript" width="92" />
  <img src="assets/python.svg" alt="Python" width="92" />
</p>

<p align="center"><b>Web</b></p>

<p align="center">
  <img src="assets/nextjs.svg" alt="Next.js" width="92" />
  <img src="assets/react.svg" alt="React" width="92" />
  <img src="assets/tailwind.svg" alt="Tailwind" width="92" />
  <img src="assets/express.svg" alt="Express" width="92" />
  <img src="assets/fastapi.svg" alt="FastAPI" width="92" />
</p>

<p align="center"><b>Data</b></p>

<p align="center">
  <img src="assets/postgresql.svg" alt="PostgreSQL" width="92" />
  <img src="assets/mongodb.svg" alt="MongoDB" width="92" />
  <img src="assets/supabase.svg" alt="Supabase" width="92" />
  <img src="assets/mysql.svg" alt="MySQL" width="92" />
</p>

<p align="center"><b>Hardware &amp; Grafis</b></p>

<p align="center">
  <img src="assets/esp32.svg" alt="ESP32" width="92" />
  <img src="assets/arduino.svg" alt="Arduino IDE" width="92" />
  <img src="assets/opengl.svg" alt="OpenGL" width="92" />
</p>

<p align="center"><b>Editor &amp; Tools</b></p>

<p align="center">
  <img src="assets/android-studio.svg" alt="Android Studio" width="92" />
  <img src="assets/git.svg" alt="Git" width="92" />
  <img src="assets/docker.svg" alt="Docker" width="92" />
  <img src="assets/cmake.svg" alt="CMake" width="92" />
  <img src="assets/vercel.svg" alt="Vercel" width="92" />
</p>

<p align="center"><sub>Asisten AI (Claude Code, Codex, Cursor, Antigravity, Gemini, ChatGPT) saya pakai untuk scaffolding, review, dan riset, bukan pengganti paham konsep.</sub></p>

<br/>

## 📈 `$ uptime --stats`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AchmadFauzan1156/AchmadFauzan1156/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AchmadFauzan1156/AchmadFauzan1156/output/snake.svg" />
    <img src="https://raw.githubusercontent.com/AchmadFauzan1156/AchmadFauzan1156/output/snake-dark.svg" alt="ular memakan grafik kontribusi" width="100%" />
  </picture>
</p>

<br/>

## 📡 `$ ping fauzan`

```text
PING fauzan (github.com/AchmadFauzan1156): 56 data bytes
64 bytes: tawaran magang Android?  → achmadfauzan110506@gmail.com
64 bytes: ada ide project?         → buka issue, ayo dibahas
64 bytes: nemu bug?                → kabari, nanti saya benerin
64 bytes: mau ngobrol jaringan?    → Telegram @fzn1156, gas kapan aja

--- fauzan ping statistics ---
4 packets transmitted, 4 received, 0% packet loss
```

<p align="center">
  <a href="https://github.com/AchmadFauzan1156"><img src="https://img.shields.io/badge/follow-@AchmadFauzan1156-3fb950?style=for-the-badge&logo=github&labelColor=0d1117" alt="follow" /></a>
  <a href="mailto:achmadfauzan110506@gmail.com"><img src="https://img.shields.io/badge/Email-achmadfauzan110506-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/achmad-fauzan-1615b52b5"><img src="https://img.shields.io/badge/LinkedIn-Achmad_Fauzan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn" /></a>
  <a href="https://t.me/fzn1156"><img src="https://img.shields.io/badge/Telegram-@fzn1156-26A5E4?style=for-the-badge&logo=telegram&logoColor=white&labelColor=0d1117" alt="Telegram" /></a>
  <a href="https://line.me/ti/p/~fzn0123"><img src="https://img.shields.io/badge/LINE-fzn0123-00C300?style=for-the-badge&logo=line&logoColor=white&labelColor=0d1117" alt="LINE" /></a>
</p>

<img src="assets/footer.svg" alt="exit 0 - terima kasih sudah mampir" width="100%">
