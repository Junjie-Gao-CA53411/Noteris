<img type="png" src="./Noteris-BG.png" width=640 align="center">


<div align="center">
    <a href="#English"><img src="https://img.shields.io/badge/English-blue" alt="English"></a>
    <a href="#Chinese"><img src="https://img.shields.io/badge/Chinese-red" alt="Chinese"></a>
    <a href="#German"><img src="https://img.shields.io/badge/German-yellow" alt="German"></a>
    <a href="#Russian"><img src="https://img.shields.io/badge/Russian-brown" alt="Russian"></a>
    <a href="#Korean"><img src="https://img.shields.io/badge/Korean-green" alt="Korean"></a>
    <a href="#French"><img src="https://img.shields.io/badge/French-yellow" alt="French"></a>
    <a href="#Spanish"><img src="https://img.shields.io/badge/Spanish-purple" alt="Spanish"></a>
</div>
<br>

---

<h4 id="English">English</h4>

# Noteris

A personal workspace in a **single HTML file**. No installation, no accounts, no internet required — just double-click to open. All your data stays safely in your own browser.

## Features

- **Dashboard** — Customizable widget homepage: data overview, to-dos, recent notes, calendar, habit tracker, and skill progress.
- **Skill Tree** — Visualize your learning goals as a tree. Track proficiency with sliders. Available in both card and tree views.
- **Notebook** — Markdown notes with folder support, full-text search, math formulas (KaTeX), and `.md` import/export.
- **To-Do List** — Categorize tasks, set priorities and due dates, and sync them to your calendar.
- **Calendar** — Four view modes: Day, Week, Month, and Year.
- **Cloud Drive** — Use your own GitHub repository as cloud storage. Files are stored in the `drive/` directory.
- **Peer Transfer** — Point-to-point data and file transfer between devices on the same LAN. No servers involved.
- **App Modules** — Plugin system: Includes a color palette and more. Easily install and update plugins from the plugin repository.

## Privacy & Data

- All data is saved in the browser's `localStorage`. Nothing is ever uploaded to any server.
- GitHub sync uses **your own configured repository and Token**, and only reads/writes to designated directories (`config.json`, `note/`, `skills/`, `todo/`, `habits/`, `drive/`).
- Use the "Export" button in the bottom left to back up your data as JSON/Markdown, and "Import" to restore or merge.

## Multi-language Support

The interface supports 7 languages: 中文, English, Deutsch, Русский, 한국어, Français, and Español. Switch via the "Language" option in the bottom left corner.

## How to Use

**Browser (Recommended)**
Simply double-click `Noteris.html`, or drag it into any modern browser (Chrome / Edge / Firefox / Safari).

**Desktop EXE (Windows)**
Packaged with Tauri. Please refer to the Tauri configuration in the repository to build it yourself.

**Android APK**
Packaged with Capacitor. Once built, it can be installed and used completely offline.

## Mobile Adaptation

Specially optimized for mobile devices: features include a bottom navigation bar, a navigation drawer (with overlay and close button), fullscreen notebook editing, and a responsive layout for the color palette.

## Plugins

Plugins are standalone single HTML files. Once installed, they appear in the navigation bar. The default plugin repository is `Junjie-Gao-CA53411/Noteris` (in the `plugins/` directory). Check for updates in the "App Modules" section.

## Technical Highlights

- Single-file, zero-dependency runtime (all libraries are embedded). Fully usable offline.
- Three mutually redundant data pathways: Data Export/Import, GitHub incremental sync, and LAN peer transfer.
- Plugins communicate with the main program via `postMessage`, ensuring strict permission control. Your Personal Access Token (PAT) is never exposed externally.

---

<h4 id="Chinese">中文</h4>
# Noteris

一个**单 HTML 文件**的个人工作台。无需安装、无需账号、无需联网 —— 双击打开就能用，所有数据只存在你自己的浏览器里。

## 功能一览

- **仪表盘** — 自定义小组件主页：数据一览、待办、最近笔记、日历、习惯打卡、技能进展
- **技能树** — 把学习目标画成一棵树，拖动滑杆记录熟练度，卡片/树形两种视图
- **笔记本** — Markdown 笔记，支持文件夹、全文搜索、数学公式（KaTeX）、导入导出 `.md`
- **待办清单** — 分类、优先级、截止日期，可同步显示到日历
- **日历** — 日 / 周 / 月 / 年四种视图
- **云盘** — 用你自己的 GitHub 仓库当网盘，文件存于仓库 `drive/` 目录
- **互传** — 同一局域网内设备点对点传数据与文件，不经过任何服务器
- **应用模块** — 插件系统：调色台、更多插件可从插件仓库一键安装更新

## 隐私与数据

- 所有数据保存在浏览器 `localStorage`，不上传任何服务器
- GitHub 同步使用**你自己配置的仓库和 Token**，只读写约定的目录（`config.json`、`note/`、`skills/`、`todo/`、`habits/`、`drive/`）
- 随时可用左下角「导出」备份为 JSON / Markdown，「导入」恢复或合并

## 多语言

界面支持 7 种语言：中文、English、Deutsch、Русский、한국어、Français、Español（左下角「语言」切换）。

## 使用方式

**浏览器（推荐）**
直接双击 `Noteris.html`，或拖入任意现代浏览器（Chrome / Edge / Firefox / Safari）。

**桌面端 exe（Windows）**
基于 Tauri 打包，请参考工程中的 Tauri 配置自行构建。

**安卓 apk**
基于 Capacitor 打包，构建后即可离线安装使用。

## 移动端适配

针对手机做了专门优化：底部导航栏、导航抽屉（带遮罩与关闭按钮）、笔记本全屏编辑、调色台移动布局等。

## 插件

插件为独立单 HTML 文件，安装后出现在导航栏。插件仓库默认：`Junjie-Gao-CA53411/Noteris`（`plugins/` 目录），在「应用模块」中检查更新。

## 技术特点

- 单文件、零依赖运行时（库均已内嵌）、可完全离线使用
- 数据导出/导入、GitHub 增量同步、局域网互传，三条数据通路互为备份
- 插件通过 `postMessage` 与主程序通信，权限收敛、PAT 绝不外发

以下是为您翻译的六个语言版本。为了方便您直接复制使用，我将它们整理成了标准的 Markdown 格式。

---

<h4 id="Russian">Русский</h4>

# Noteris

Персональное рабочее пространство в **одном HTML-файле**. Без установки, без регистрации, без интернета — просто откройте двойным кликом. Все данные хранятся исключительно в вашем браузере.

## Функционал

- **Дашборд** — Главная страница с настраиваемыми виджетами: обзор данных, задачи, последние заметки, календарь, трекер привычек и прогресс навыков.
- **Дерево навыков** — Визуализируйте учебные цели в виде дерева. Отслеживайте уровень владения с помощью ползунков. Доступны карточный и древовидный режимы.
- **Блокнот** — Заметки в формате Markdown с поддержкой папок, полнотекстового поиска, математических формул (KaTeX), а также импорта/экспорта `.md`.
- **Список задач** — Категории, приоритеты и сроки выполнения с синхронизацией отображения в календаре.
- **Календарь** — Четыре режима просмотра: день, неделя, месяц и год.
- **Облачный диск** — Используйте собственный репозиторий GitHub в качестве облачного хранилища. Файлы сохраняются в папке `drive/`.
- **Локальная передача** — Прямая передача данных и файлов между устройствами в одной локальной сети. Без участия серверов.
- **Модули приложений** — Система плагинов: палитра цветов и другие инструменты. Легкая установка и обновление из репозитория плагинов.

## Конфиденциальность и данные

- Все данные сохраняются в `localStorage` браузера и никогда не загружаются на серверы.
- Синхронизация с GitHub использует **ваш собственный репозиторий и Токен**, работая только с указанными директориями (`config.json`, `note/`, `skills/`, `todo/`, `habits/`, `drive/`).
- В любой момент можно сделать резервную копию в формате JSON/Markdown (кнопка «Экспорт» внизу слева) или восстановить/объединить данные («Импорт»).

## Мультиязычность

Интерфейс поддерживает 7 языков: 中文, English, Deutsch, Русский, 한국어, Français и Español. Переключение через пункт «Язык» в левом нижнем углу.

## Как использовать

**Браузер (Рекомендуется)**
Просто дважды кликните по `Noteris.html` или перетащите файл в любой современный браузер (Chrome / Edge / Firefox / Safari).

**Десктоп EXE (Windows)**
Сборка выполнена на базе Tauri. Для самостоятельной сборки обратитесь к конфигурации Tauri в репозитории.

**Android APK**
Сборка выполнена на базе Capacitor. После сборки приложение можно установить и использовать полностью офлайн.

## Адаптация для мобильных устройств

Специальная оптимизация для смартфонов: нижняя панель навигации, выдвижное меню (с затемнением фона и кнопкой закрытия), полноэкранный режим редактирования заметок и мобильная раскладка палитры.

## Плагины

Плагины представляют собой отдельные HTML-файлы. После установки они отображаются на панели навигации. Репозиторий плагинов по умолчанию: `Junjie-Gao-CA53411/Noteris` (папка `plugins/`). Обновления проверяются в разделе «Модули приложений».

## Технические особенности

- Один файл, среда выполнения без зависимостей (все библиотеки встроены), полная автономная работа.
- Три взаимодополняющих канала передачи данных: экспорт/импорт, инкрементальная синхронизация с GitHub и локальная передача.
- Плагины взаимодействуют с основным приложением через `postMessage`, что обеспечивает строгий контроль прав доступа. Ваш PAT (Personal Access Token) никогда не покидает локальную среду.

---

<h4 id="Deutsch">Deustch</h4>

# Noteris

Ein persönlicher Arbeitsplatz in einer **einzigen HTML-Datei**. Keine Installation, keine Konten, kein Internet erforderlich – einfach per Doppelklick öffnen. Alle Daten verbleiben sicher in Ihrem eigenen Browser.

## Funktionen

- **Dashboard** — Anpassbare Widget-Startseite: Datenübersicht, Aufgaben, letzte Notizen, Kalender, Gewohnheitstracker und Kompetenzfortschritt.
- **Skill Tree** — Visualisieren Sie Lernziele als Baum. Verfolgen Sie den Kenntnisstand mit Schiebereglern. Verfügbar in Karten- und Baumansicht.
- **Notizbuch** — Markdown-Notizen mit Ordnerunterstützung, Volltextsuche, mathematischen Formeln (KaTeX) sowie `.md`-Import/Export.
- **Aufgabenliste** — Kategorien, Prioritäten und Fälligkeitsdaten, die mit dem Kalender synchronisiert werden.
- **Kalender** — Vier Ansichten: Tag, Woche, Monat und Jahr.
- **Cloud-Laufwerk** — Nutzen Sie Ihr eigenes GitHub-Repository als Cloud-Speicher. Dateien werden im `drive/`-Verzeichnis gespeichert.
- **Peer-Transfer** — Punkt-zu-Punkt-Daten- und Dateiübertragung zwischen Geräten im selben LAN. Keine Server beteiligt.
- **App-Module** — Plugin-System: Farbpalette und mehr. Einfache Installation und Aktualisierung von Plugins aus dem Plugin-Repository.

## Datenschutz & Daten

- Alle Daten werden im `localStorage` des Browsers gespeichert. Es werden keine Daten auf Server hochgeladen.
- Die GitHub-Synchronisation verwendet **Ihr eigenes konfiguriertes Repository und Token** und liest/schreibt nur in festgelegte Verzeichnisse (`config.json`, `note/`, `skills/`, `todo/`, `habits/`, `drive/`).
- Sichern Sie Ihre Daten jederzeit als JSON/Markdown über die Schaltfläche „Exportieren“ unten links und stellen Sie sie über „Importieren“ wieder her oder führen Sie sie zusammen.

## Mehrsprachigkeit

Die Benutzeroberfläche unterstützt 7 Sprachen: 中文, English, Deutsch, Русский, 한국어, Français und Español. Wechseln Sie die Sprache über die Option „Sprache“ in der unteren linken Ecke.

## Verwendung

**Browser (Empfohlen)**
Doppelklicken Sie einfach auf `Noteris.html` oder ziehen Sie die Datei in einen beliebigen modernen Browser (Chrome / Edge / Firefox / Safari).

**Desktop-EXE (Windows)**
Verpackt mit Tauri. Bitte beziehen Sie sich auf die Tauri-Konfiguration im Repository, um es selbst zu erstellen.

**Android-APK**
Verpackt mit Capacitor. Nach dem Erstellen kann es offline installiert und verwendet werden.

## Mobile Anpassung

Speziell für mobile Geräte optimiert: Untere Navigationsleiste, Navigationsleiste (mit Overlay und Schließen-Schaltfläche), Vollbildbearbeitung für Notizen und mobiles Layout für die Farbpalette.

## Plugins

Plugins sind eigenständige einzelne HTML-Dateien. Nach der Installation erscheinen sie in der Navigationsleiste. Das Standard-Plugin-Repository ist `Junjie-Gao-CA53411/Noteris` (im `plugins/`-Verzeichnis). Überprüfen Sie Updates im Bereich „App-Module“.

## Technische Merkmale

- Einzelne Datei, Laufzeit ohne Abhängigkeiten (Bibliotheken sind eingebettet), vollständig offline nutzbar.
- Drei redundante Datenpfade: Datenexport/-import, inkrementelle GitHub-Synchronisation und LAN-Peer-Transfer.
- Plugins kommunizieren über `postMessage` mit dem Hauptprogramm, was eine strenge Rechteverwaltung gewährleistet. Ihr PAT wird niemals extern weitergegeben.

---

<h4 id="French">Français</h4>

# Noteris

Un espace de travail personnel dans un **fichier HTML unique**. Aucune installation, aucun compte, aucune connexion Internet requise — il suffit de double-cliquer pour ouvrir. Toutes vos données restent en sécurité dans votre propre navigateur.

## Fonctionnalités

- **Tableau de bord** — Page d'accueil avec widgets personnalisables : aperçu des données, tâches, notes récentes, calendrier, suivi des habitudes et progression des compétences.
- **Arbre de compétences** — Visualisez vos objectifs d'apprentissage sous forme d'arbre. Suivez votre maîtrise à l'aide de curseurs. Disponible en vue carte et vue arbre.
- **Bloc-notes** — Notes en Markdown avec prise en charge des dossiers, recherche en texte intégral, formules mathématiques (KaTeX) et import/export `.md`.
- **Liste de tâches** — Catégories, priorités et dates d'échéance, synchronisables avec le calendrier.
- **Calendrier** — Quatre modes d'affichage : Jour, Semaine, Mois et Année.
- **Disque Cloud** — Utilisez votre propre dépôt GitHub comme stockage cloud. Les fichiers sont stockés dans le répertoire `drive/`.
- **Transfert Peer-to-Peer** — Transfert de données et de fichiers point à point entre appareils sur le même réseau local. Aucun serveur impliqué.
- **Modules d'application** — Système de plugins : palette de couleurs et autres. Installez et mettez à jour facilement les plugins depuis le dépôt.

## Confidentialité & Données

- Toutes les données sont enregistrées dans le `localStorage` du navigateur. Rien n'est jamais téléchargé sur un serveur.
- La synchronisation GitHub utilise **votre propre dépôt et Token configurés**, et ne lit/écrit que dans les répertoires désignés (`config.json`, `note/`, `skills/`, `todo/`, `habits/`, `drive/`).
- Sauvegardez vos données à tout moment en JSON/Markdown via le bouton « Exporter » en bas à gauche, et « Importer » pour restaurer ou fusionner.

## Multilingue

L'interface prend en charge 7 langues : 中文, English, Deutsch, Русский, 한국어, Français et Español. Changez de langue via l'option « Langue » en bas à gauche.

## Comment utiliser

**Navigateur (Recommandé)**
Double-cliquez simplement sur `Noteris.html` ou faites-le glisser dans n'importe quel navigateur moderne (Chrome / Edge / Firefox / Safari).

**EXE Desktop (Windows)**
Empaqueté avec Tauri. Veuillez vous référer à la configuration Tauri dans le dépôt pour le compiler vous-même.

**APK Android**
Empaqueté avec Capacitor. Une fois compilé, il peut être installé et utilisé entièrement hors ligne.

## Adaptation Mobile

Spécialement optimisé pour les appareils mobiles : barre de navigation inférieure, tiroir de navigation (avec overlay et bouton de fermeture), édition plein écran du bloc-notes et mise en page mobile pour la palette de couleurs.

## Plugins

Les plugins sont des fichiers HTML uniques et autonomes. Une fois installés, ils apparaissent dans la barre de navigation. Le dépôt de plugins par défaut est `Junjie-Gao-CA53411/Noteris` (dans le répertoire `plugins/`). Vérifiez les mises à jour dans la section « Modules d'application ».

## Caractéristiques Techniques

- Fichier unique, environnement d'exécution sans dépendances (bibliothèques intégrées), entièrement utilisable hors ligne.
- Trois chemins de données mutuellement redondants : Export/Import de données, synchronisation incrémentielle GitHub et transfert LAN peer-to-peer.
- Les plugins communiquent avec le programme principal via `postMessage`, garantissant un contrôle strict des autorisations. Votre PAT n'est jamais exposé à l'extérieur.

---

<h4 id="Korean">한국어</h4>

# Noteris

**단일 HTML 파일**로 구성된 개인 워크스페이스. 설치, 계정 생성, 인터넷 연결 불필요 — 더블 클릭으로 바로 열 수 있으며, 모든 데이터는 사용자의 브라우저에만 안전하게 저장됩니다.

## 주요 기능

- **대시보드** — 위젯 기반 커스텀 홈페이지: 데이터 개요, 할 일, 최근 노트, 캘린더, 습관 트래커, 스킬 진행 상황.
- **스킬 트리** — 학습 목표를 트리 형태로 시각화. 슬라이더를 통해 숙련도를 추적하며, 카드 및 트리 뷰 제공.
- **노트북** — 폴더 지원, 전체 검색, 수학 공식(KaTeX), `.md` 파일 가져오기/내보내기를 지원하는 Markdown 노트.
- **할 일 목록** — 카테고리, 우선순위, 마감일 설정 및 캘린더 연동 표시.
- **캘린더** — 일 / 주 / 월 / 년 4가지 뷰 모드.
- **클라우드 드라이브** — 본인의 GitHub 저장소를 클라우드 드라이브로 활용. 파일은 `drive/` 디렉터리에 저장.
- **P2P 전송** — 동일 LAN 내 장치 간 서버를 거치지 않는点对点 데이터 및 파일 전송.
- **앱 모듈** — 플러그인 시스템: 컬러 팔레트 등 포함. 플러그인 저장소에서 원클릭 설치 및 업데이트 지원.

## 개인정보 보호 및 데이터

- 모든 데이터는 브라우저의 `localStorage`에 저장되며, 어떠한 서버에도 업로드되지 않음.
- GitHub 동기화는 **사용자가 직접 구성한 저장소와 토큰**을 사용하며, 지정된 디렉터리(`config.json`, `note/`, `skills/`, `todo/`, `habits/`, `drive/`)만 읽고 씀.
- 좌측 하단 '내보내기' 버튼을 통해 JSON/Markdown으로 백업하거나, '가져오기'를 통해 데이터를 복원/병합 가능.

## 다국어 지원

인터페이스는 7개 언어(中文, English, Deutsch, Русский, 한국어, Français, Español)를 지원합니다. 좌측 하단의 '언어' 메뉴에서 전환할 수 있습니다.

## 사용 방법

**브라우저 (권장)**
`Noteris.html`을 더블 클릭하거나 최신 브라우저(Chrome / Edge / Firefox / Safari)에 끌어다 놓으세요.

**데스크톱 EXE (Windows)**
Tauri 기반으로 패키징되었습니다. 직접 빌드하려면 저장소의 Tauri 구성을 참조하세요.

**안드로이드 APK**
Capacitor 기반으로 패키징되었습니다. 빌드 후 오프라인 설치 및 사용이 가능합니다.

## 모바일 최적화

모바일 환경에 맞춰 특별히 최적화되었습니다: 하단 내비게이션 바, 내비게이션 드로어(오버레이 및 닫기 버튼 포함), 노트북 전체 화면 편집, 컬러 팔레트 모바일 레이아웃 등.

## 플러그인

플러그인은 독립적인 단일 HTML 파일입니다. 설치 후 내비게이션 바에 표시됩니다. 기본 플러그인 저장소는 `Junjie-Gao-CA53411/Noteris`(`plugins/` 디렉터리)이며, '앱 모듈'에서 업데이트를 확인할 수 있습니다.

## 기술적 특징

- 단일 파일, 의존성 없는 런타임(모든 라이브러리 내장), 완전한 오프라인 사용 가능.
- 데이터 내보내기/가져오기, GitHub 증분 동기화, LAN P2P 전송의 3가지 데이터 경로가 상호 백업 역할.
- 플러그인은 `postMessage`를 통해 메인 프로그램과 통신하며, 권한이 엄격히 제한됩니다. PAT는 절대 외부로 유출되지 않음.

---

<h4 id="Spanish">Español</h4>

# Noteris

Un espacio de trabajo personal en un **único archivo HTML**. Sin instalación, sin cuentas, sin necesidad de internet — solo haz doble clic para abrir. Todos tus datos se mantienen seguros en tu propio navegador.

## Funcionalidades

- **Panel de control** — Página de inicio con widgets personalizables: resumen de datos, tareas pendientes, notas recientes, calendario, rastreador de hábitos y progreso de habilidades.
- **Árbol de habilidades** — Visualiza tus objetivos de aprendizaje como un árbol. Rastrea tu dominio mediante controles deslizantes. Disponible en vista de tarjetas y vista de árbol.
- **Bloc de notas** — Notas en Markdown con soporte de carpetas, búsqueda de texto completo, fórmulas matemáticas (KaTeX) e importación/exportación de `.md`.
- **Lista de tareas** — Categorías, prioridades y fechas de vencimiento, sincronizables con el calendario.
- **Calendario** — Cuatro modos de vista: Día, Semana, Mes y Año.
- **Unidad en la nube** — Usa tu propio repositorio de GitHub como almacenamiento en la nube. Los archivos se guardan en el directorio `drive/`.
- **Transferencia Peer-to-Peer** — Transferencia de datos y archivos punto a punto entre dispositivos en la misma red LAN. Sin servidores involucrados.
- **Módulos de aplicaciones** — Sistema de plugins: paleta de colores y más. Instala y actualiza fácilmente los plugins desde el repositorio.

## Privacidad y Datos

- Todos los datos se guardan en el `localStorage` del navegador. Nunca se sube nada a ningún servidor.
- La sincronización con GitHub utiliza **tu propio repositorio y Token configurados**, y solo lee/escribe en los directorios designados (`config.json`, `note/`, `skills/`, `todo/`, `habits/`, `drive/`).
- Haz una copia de seguridad de tus datos en cualquier momento como JSON/Markdown usando el botón "Exportar" en la esquina inferior izquierda, y usa "Importar" para restaurar o fusionar.

## Multilingüe

La interfaz es compatible con 7 idiomas: 中文, English, Deutsch, Русский, 한국어, Français y Español. Cámbialo a través de la opción "Idioma" en la esquina inferior izquierda.

## Cómo usar

**Navegador (Recomendado)**
Simplemente haz doble clic en `Noteris.html` o arrástralo a cualquier navegador moderno (Chrome / Edge / Firefox / Safari).

**EXE de escritorio (Windows)**
Empaquetado con Tauri. Consulta la configuración de Tauri en el repositorio para compilarlo tú mismo.

**APK para Android**
Empaquetado con Capacitor. Una vez compilado, se puede instalar y usar completamente sin conexión.

## Adaptación Móvil

Optimizado especialmente para dispositivos móviles: barra de navegación inferior, cajón de navegación (con superposición y botón de cierre), edición de bloc de notas a pantalla completa y diseño móvil para la paleta de colores.

## Plugins

Los plugins son archivos HTML únicos e independientes. Una vez instalados, aparecen en la barra de navegación. El repositorio de plugins predeterminado es `Junjie-Gao-CA53411/Noteris` (en el directorio `plugins/`). Busca actualizaciones en la sección "Módulos de aplicaciones".

## Características Técnicas

- Archivo único, entorno de ejecución sin dependencias (bibliotecas integradas), totalmente utilizable sin conexión.
- Tres vías de datos mutuamente redundantes: Exportación/Importación de datos, sincronización incremental de GitHub y transferencia LAN peer-to-peer.
- Los plugins se comunican con el programa principal a través de `postMessage`, garantizando un control estricto de permisos. Tu PAT nunca se expone externamente.


---