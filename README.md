<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,45:0f5132,100:3fb950&height=210&section=header&text=Achmad%20Fauzan&fontColor=e6edf3&fontSize=58&fontAlignY=36&desc=packets%20in%20%C2%B7%20insights%20out&descSize=17&descAlignY=57&animation=fadeIn" alt="Achmad Fauzan" width="100%">

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=900&color=3FB950&center=true&vCenter=true&width=680&lines=%24+whoami;mahasiswa+UNNES+yang+doyan+ngoprek;%24+cat+interests.txt;networking+%7C+hardware+%7C+data+%7C+software;%24+echo+%22selamat+datang%2C+enjoy+your+stay%22" alt="terminal intro" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-online-3fb950?style=for-the-badge&labelColor=0d1117" alt="status" />
  <img src="https://img.shields.io/badge/base-Jawa_Tengah,_ID-d29922?style=for-the-badge&labelColor=0d1117" alt="base" />
  <img src="https://img.shields.io/badge/kampus-UNNES-58a6ff?style=for-the-badge&labelColor=0d1117" alt="kampus" />
  <img src="https://komarev.com/ghpvc/?username=AchmadFauzan1156&style=for-the-badge&color=3fb950&label=visitors" alt="visitors" />
</p>

<br/>

## 🖥️ `$ neofetch`

```text
        .--.           achmad@fauzan
       |o_o |          ─────────────────────────────────────
       |:_/ |          OS        Mahasiswa · Universitas Negeri Semarang
      //   \ \         Host      Jawa Tengah, Indonesia
     (|     | )        Kernel    networking + hardware
    /'\_   _/`\        Shell     data processing & software
    \___)=(___/        Uptime    on GitHub since Aug 2024
                       Packages  Go · Kotlin · C++ · JavaScript · Python · SQL
                       Motto     pelan-pelan asal konsisten
```

> **TL;DR** — hati di hardware, tangan di software. I like knowing how things connect, dari kabel sampai kode.

<br/>

## 🧬 `$ cat about.go`

```go
package main

func main() {
    me := Developer{
        Name:      "Achmad Fauzan",
        Campus:    "Universitas Negeri Semarang",
        Interests: []string{"networking", "hardware", "mikrokontroler"},
        DailyWork: []string{"data processing", "software development"},
        Learning:  []string{"Golang", "Kotlin", "OpenGL"},
        OpenTo:    []string{"kolaborasi", "diskusi", "project iseng yang serius"},
    }

    for me.IsCurious() {
        me.Learn()
        me.Build()
        me.Ngeteh() // wajib, bukan opsional
    }
}
```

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
        SFC["📱 client<br/>Kotlin Multiplatform<br/>Android + Desktop"]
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
001   SeduhPoint (Go + MySQL)           running    semester ini
002   ngulik networking & hardware      running    hobi yang nggak pernah selesai
003   tugas kuliah                      running    priority: realtime
004   tidur cukup                       sleeping   segmentation fault
```

<br/>

## 🧰 `$ ls ~/toolbox`

<p align="center"><b>Bahasa</b></p>

<p align="center">
  <img src="assets/go.svg" alt="Go" width="92" />
  <img src="assets/kotlin.svg" alt="Kotlin" width="92" />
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

<p align="center"><b>AI · Asisten</b></p>

<p align="center">
  <img src="assets/claude.svg" alt="Claude" width="92" />
  <img src="assets/gemini.svg" alt="Gemini" width="92" />
  <img src="assets/chatgpt.svg" alt="ChatGPT" width="92" />
</p>

<p align="center"><b>AI · Coding</b></p>

<p align="center">
  <img src="assets/claude-code.svg" alt="Claude Code" width="92" />
  <img src="assets/codex.svg" alt="Codex" width="92" />
  <img src="assets/cursor.svg" alt="Cursor" width="92" />
  <img src="assets/antigravity.svg" alt="Antigravity" width="92" />
</p>

<p align="center"><b>Editor &amp; Tools</b></p>

<p align="center">
  <img src="assets/android-studio.svg" alt="Android Studio" width="92" />
  <img src="assets/notepad.svg" alt="Notepad" width="92" />
  <img src="assets/git.svg" alt="Git" width="92" />
  <img src="assets/docker.svg" alt="Docker" width="92" />
  <img src="assets/cmake.svg" alt="CMake" width="92" />
  <img src="assets/vercel.svg" alt="Vercel" width="92" />
</p>

<br/>

## 📂 `$ ls -l ~/projects`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 <a href="https://github.com/AchmadFauzan1156/StudyFlow">StudyFlow</a></h3>
      <p>Aplikasi belajar untuk mahasiswa: catatan per mata kuliah, deadline tugas, sinkron antar perangkat, plus rangkuman, kuis, dan tanya-jawab PDF dengan AI. Ada APK Android dan installer Windows.</p>
      <img src="https://img.shields.io/badge/Kotlin_Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin Multiplatform" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
      <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
      <br/>
      <a href="https://github.com/AchmadFauzan1156/StudyFlow/releases/latest"><img src="https://img.shields.io/github/v/release/AchmadFauzan1156/StudyFlow?style=flat-square&color=3fb950&labelColor=0d1117&label=unduh" alt="release" /></a>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/StudyFlow?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
    <td width="50%" valign="top">
      <h3>☕ <a href="https://github.com/AchmadFauzan1156/SeduhPoint">SeduhPoint</a></h3>
      <p>Sistem poin member dan promo untuk kedai kopi multi-cabang. Kasir mencatat transaksi, promo dan poin dihitung otomatis, pemilik memantau semuanya dari satu dashboard.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <img src="https://img.shields.io/badge/html%2Ftemplate-SSR-E34F26?style=flat-square&logo=html5&logoColor=white" alt="SSR" />
      <br/>
      <a href="https://github.com/AchmadFauzan1156/SeduhPoint/actions/workflows/ci.yml"><img src="https://github.com/AchmadFauzan1156/SeduhPoint/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/SeduhPoint?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 <a href="https://github.com/AchmadFauzan1156/stokaja-backend">StokAja · Backend</a></h3>
      <p>REST API dan notifikasi real-time di balik sistem manajemen stok StokAja.</p>
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
      <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
      <br/>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/stokaja-backend?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
    <td width="50%" valign="top">
      <h3>🛒 <a href="https://github.com/AchmadFauzan1156/stokaja-frontend">StokAja · Frontend</a></h3>
      <p>Sisi pengguna dan dashboard admin StokAja, dua-duanya sudah live.</p>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
      <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind" />
      <br/>
      <a href="https://stokaja-frontend.vercel.app"><img src="https://img.shields.io/badge/demo-user-3fb950?style=flat-square&logo=vercel&logoColor=white&labelColor=0d1117" alt="demo user" /></a>
      <a href="https://stokaja-admin-frontend.vercel.app"><img src="https://img.shields.io/badge/demo-admin-d29922?style=flat-square&logo=vercel&logoColor=white&labelColor=0d1117" alt="demo admin" /></a>
      <a href="https://github.com/AchmadFauzan1156/stokaja-admin-frontend"><img src="https://img.shields.io/badge/repo-admin-58a6ff?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="repo admin" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 <a href="https://github.com/AchmadFauzan1156/OpenGL">OpenGL</a></h3>
      <p>Catatan dan eksperimen grafika komputer, dari satu segitiga sampai objek yang bergerak.</p>
      <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
      <img src="https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white" alt="OpenGL" />
      <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
      <br/>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/OpenGL?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
    <td width="50%" valign="top">
      <h3>🐹 <a href="https://github.com/AchmadFauzan1156/Pemrograman-Web-Golang">Pemrograman Web Golang</a></h3>
      <p>11 project Go bertahap: dari handler pertama, template, CRUD MySQL, sampai session, RBAC, dan CSRF.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
      <img src="https://img.shields.io/badge/net%2Fhttp-00ADD8?style=flat-square&logo=go&logoColor=white" alt="net/http" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
      <br/>
      <img src="https://img.shields.io/github/last-commit/AchmadFauzan1156/Pemrograman-Web-Golang?style=flat-square&color=3fb950&labelColor=0d1117" alt="last commit" />
    </td>
  </tr>
</table>

<br/>

## 📈 `$ uptime --stats`

<p align="center">
  <img src="https://streak-stats.demolab.com?user=AchmadFauzan1156&hide_border=true&background=0D1117&ring=3FB950&fire=D29922&currStreakLabel=3FB950&sideLabels=C9D1D9&currStreakNum=C9D1D9&sideNums=C9D1D9&dates=8B949E" alt="streak" width="560" />
</p>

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
64 bytes: ada ide project?        → buka issue, ayo dibahas
64 bytes: nemu bug?               → kabari, nanti saya benerin
64 bytes: mau ngobrol jaringan?   → gas, kapan aja

--- fauzan ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

<p align="center">
  <a href="https://github.com/AchmadFauzan1156"><img src="https://img.shields.io/badge/follow-@AchmadFauzan1156-3fb950?style=for-the-badge&logo=github&labelColor=0d1117" alt="follow" /></a>
  <a href="https://www.linkedin.com/in/achmad-fauzan-1615b52b5"><img src="https://img.shields.io/badge/LinkedIn-Achmad_Fauzan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn" /></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3fb950,55:0f5132,100:0d1117&height=110&section=footer&text=exit%200%20%C2%B7%20terima%20kasih%20sudah%20mampir&fontColor=e6edf3&fontSize=15&fontAlignY=72" alt="exit 0" width="100%">
