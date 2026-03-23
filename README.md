<p align="center">
  <h1 align="center">⚡ DiscordSRVLink</h1>
  <p align="center">
    <b>The most powerful Discord-Minecraft integration plugin!</b>
    <br>
    <i>by Varnox</i>
  </p>
<p align="center">
  Made with ❤️ by <b>Varnox</b>
  <br><br>
  <a href="https://discord.com/users/1289581696995561495">💬 My Discord Profile</a>
</p>

  <p align="center">
    <img src="https://img.shields.io/badge/Minecraft-1.20--1.21.1-brightgreen?style=for-the-badge&logo=mojang-studios" alt="MC Versions">
    <img src="https://img.shields.io/badge/Java-21+-orange?style=for-the-badge&logo=openjdk" alt="Java">
    <img src="https://img.shields.io/badge/Platform-Paper%20%7C%20Folia-blue?style=for-the-badge" alt="Platform">
    <img src="https://img.shields.io/badge/License-GPLv3-red?style=for-the-badge" alt="License">
  </p>
</p>

---

<details>
<summary>🇬🇧 English</summary>

## 📖 About

**DiscordSRVLink** is a powerful add-on plugin for [DiscordSRV](https://modrinth.com/plugin/discordsrv) that supercharges your Discord-Minecraft integration with **30+ features**, multi-language support, and a fully interactive Discord setup panel.

## ✨ Features

### Core Features (Built-in)
| Feature | Description |
|---------|-------------|
| 🎫 **Ticket System** | Full-featured tickets with panels, buttons, categories, priorities, claim, transfer, and transcripts |
| 📊 **Leveling System** | XP-based leveling with leaderboards, role rewards, and Discord/in-game messages |
| 💡 **Suggestions** | Community suggestions with voting, approval/denial, and admin notes |
| 📡 **Server Status** | Live server status embeds showing player count, TPS, and more |
| 👋 **Welcomer & Goodbye** | Custom welcome/goodbye messages with invite tracking |
| 🔗 **Invite Tracking** | Track who invited each member to your Discord |
| ⚖️ **Punishment Messages** | Ban/mute/kick/warn messages to Discord (LiteBans, LibertyBans, AdvancedBan) |
| 💤 **AFK Messages** | AFK status notifications (Essentials, CMI, AFKPlus) |
| 🌍 **Multi-Language** | Full localization (English, العربية, Français, Español) |
| 🔌 **PlaceholderAPI** | Full PAPI support for leveling placeholders |
| ⚡ **Slash Commands** | Native Discord slash command integration |
| 🍃 **Folia Support** | Compatible with Paper's Folia multi-threaded server |

### Advanced Features (Configurable)
| Feature | Description |
|---------|-------------|
| 🔐 **Discord 2FA** | Two-factor authentication via Discord — verify logins with ✅/❌ buttons, freeze players, lock accounts |
| 📋 **Whitelist Management** | Manage whitelist from Discord: `!whitelist add/remove/list` with auto-whitelist on account link |
| ✅ **Verification System** | Require players to link Discord account to play, auto-assign verified role |
| 🔧 **Custom Commands** | Create custom Discord commands (`!ip`, `!rules`, `!vote`, `!store`) |
| 📢 **Restart Alerts** | Send countdown alerts to Discord before server restart |
| 🔄 **Nickname Sync** | Sync nicknames between Minecraft and Discord (both directions) |
| 📊 **Event Logger** | Log joins/leaves/chat/commands to dedicated Discord channels |
| 📊 **Player Card** | Generate player stat cards with skin, kills, deaths, playtime, and level |
| 🎒 **Inventory Preview** | Share inventory screenshots in Discord with NBT data details |
| 🗺️ **Mini Live Map** | `!whereis` command to generate 128×128 player location maps |
| 🔍 **Player Finder** | `!seen` command showing last activity and status icons |
| 📈 **Server Stats Channels** | Auto-updating voice channels with live server stats |
| 🎁 **Giveaway System** | Built-in giveaway system with reactions and auto-winner selection |
| 🎭 **Reaction Roles** | Reaction-based role assignment |
| 🚀 **Boost Rewards** | In-game rewards for Discord Nitro boosters |
| 📋 **Moderation Logging** | Log all mod actions to a dedicated Discord channel |
| 🛡️ **Anti-Raid Protection** | Auto-detect mass joins/spam and lock channels |
| ⏰ **Scheduled Messages** | Automated announcements at specific times (cron-based) |
| 💀 **Death Messages** | Send player death messages to Discord with coordinates |
| 🏆 **Achievement Announcements** | Auto-post player achievements to Discord |

### Interactive Discord Setup
Use `!setup` in Discord to configure all features interactively with buttons — no need to edit config files!

## 📥 Installation

1. Download and install [DiscordSRV](https://modrinth.com/plugin/discordsrv) (v1.27.0+)
2. Download **DiscordSRVLink** from [Modrinth](https://modrinth.com/plugin/discordsrvlink)
3. Place the `.jar` file in your server's `plugins/` folder
4. Restart your server
5. Use `!setup` in Discord or edit `plugins/DiscordSRVLink/config.yml`

## ⚙️ Requirements

- Minecraft **1.20 - 1.21.1**
- Java **21+**
- Paper / Folia server
- [DiscordSRV](https://modrinth.com/plugin/discordsrv) v1.27.0+

## 📁 Configuration

```
plugins/DiscordSRVLink/
├── config.yml          # Main configuration (all features)
├── sql.yml             # Database settings
├── tickets.yml         # Ticket system config
├── leveling.yml        # Leveling system config
├── suggestions.yml     # Suggestions config
├── status.yml          # Server status config
└── lang/               # Language files
    ├── en.yml
    ├── ar.yml
    ├── fr.yml
    └── es.yml
```

## 🔧 Commands

| Command | Description |
|---------|-------------|
| `!help` | Show all available commands |
| `!setup` | Open interactive setup panel |
| `!status` | Show server status |
| `!level [player]` | View level stats |
| `!leaderboard` | Leveling leaderboard |
| `!seen <player>` | Last online info |
| `!whereis <player>` | Player location map |
| `!playercard <player>` | Player stats card |
| `!whitelist add/remove` | Manage whitelist |
| `!suggest <idea>` | Submit a suggestion |
| `!giveaway` | Create a giveaway |
| `/discordsrvutils reload` | Reload config |
| `/dsu` | Alias |

</details>

---

<details>
<summary>🇸🇦 العربية</summary>

## 📖 حول البلوجن

**DiscordSRVLink** هو أقوى إضافة لبلوجن [DiscordSRV](https://modrinth.com/plugin/discordsrv) مع **30+ ميزة**، دعم متعدد اللغات، ولوحة إعداد تفاعلية في ديسكورد.

## ✨ المميزات

### الميزات الأساسية
| الميزة | الوصف |
|--------|-------|
| 🎫 **نظام التذاكر** | تذاكر كاملة مع لوحات وأزرار وتصنيفات وأولويات واستلام ونقل وسجلات |
| 📊 **نظام المستويات** | XP مع لوحة متصدرين ومكافآت رتب ورسائل |
| 💡 **الاقتراحات** | اقتراحات مع تصويت وقبول/رفض وملاحظات |
| 📡 **حالة السيرفر** | عرض حالة السيرفر مباشرة |
| 👋 **ترحيب ووداع** | رسائل مخصصة مع تتبع الدعوات |
| 🔗 **تتبع الدعوات** | تتبع من دعا كل عضو |
| ⚖️ **رسائل العقوبات** | حظر/كتم/طرد/تحذير |
| 💤 **رسائل AFK** | حالة AFK للاعبين |
| 🌍 **متعدد اللغات** | EN, AR, FR, ES |

### الميزات المتقدمة
| الميزة | الوصف |
|--------|-------|
| 🔐 **المصادقة الثنائية** | تأكيد الدخول بأزرار ✅/❌ + تجميد + قفل حساب |
| 📋 **إدارة الوايت لست** | `!whitelist add/remove/list` + أوتو وايت لست عند ربط الحساب |
| ✅ **نظام التحقق** | إجبار ربط ديسكورد + رول تلقائي |
| 🔧 **أوامر مخصصة** | `!ip`, `!rules`, `!vote`, `!store` |
| 📢 **تنبيهات ريستارت** | عد تنازلي قبل إعادة التشغيل |
| 🔄 **مزامنة الأسماء** | مزامنة أسماء ماينكرافت ↔ ديسكورد |
| 📊 **سجل الأحداث** | دخول/خروج/تشات/أوامر في قنوات ديسكورد |
| 📊 **بطاقة اللاعب** | إحصائيات مع سكن وقتلات ووفيات ووقت لعب |
| 🎒 **معاينة المخزون** | مشاركة المخزون في ديسكورد مع NBT |
| 🗺️ **الخريطة الحية** | `!whereis` خريطة 128×128 لموقع اللاعب |
| 🔍 **البحث عن لاعب** | `!seen` آخر نشاط + أيقونة حالة |
| 📈 **قنوات إحصائيات** | قنوات صوتية تتحدث تلقائياً |
| 🎁 **نظام Giveaway** | جوائز مع تفاعلات واختيار فائز |
| 🎭 **Reaction Roles** | أدوار بالتفاعل |
| 🚀 **مكافآت Boost** | مكافآت داخل اللعبة |
| 📋 **Mod Logging** | تسجيل كل إجراءات الإدارة |
| 🛡️ **Anti-Raid** | كشف هجمات + قفل تلقائي |
| ⏰ **رسائل مجدولة** | إعلانات تلقائية بمواعيد |
| 💀 **رسائل الموت** | وفيات اللاعبين مع الإحداثيات |
| 🏆 **الإنجازات** | نشر إنجازات تلقائياً |

### إعداد تفاعلي
استخدم `!setup` في ديسكورد لإعداد كل الميزات بالأزرار — بدون تعديل ملفات!

## 📥 التثبيت

1. حمّل [DiscordSRV](https://modrinth.com/plugin/discordsrv) (v1.27.0+)
2. حمّل **DiscordSRVLink** من [Modrinth](https://modrinth.com/plugin/discordsrvlink)
3. ضع ملف `.jar` في مجلد `plugins/`
4. أعد تشغيل السيرفر
5. استخدم `!setup` أو عدّل `config.yml`

## ⚙️ المتطلبات

- ماينكرافت **1.20 - 1.21.1** | جافا **21+** | Paper / Folia | DiscordSRV v1.27.0+

</details>

---

<details>
<summary>🇫🇷 Français</summary>

## 📖 À Propos

**DiscordSRVLink** est le plugin d'intégration Discord-Minecraft le plus puissant avec **30+ fonctionnalités**, support multilingue, et un panneau de configuration interactif Discord.

## ✨ Fonctionnalités

### Fonctionnalités de Base
| Fonctionnalité | Description |
|----------------|-------------|
| 🎫 **Tickets** | Système complet avec panneaux, boutons, priorités, transfert et transcriptions |
| 📊 **Niveaux** | XP avec classements, récompenses et messages |
| 💡 **Suggestions** | Votes, approbation/refus et notes |
| 📡 **Statut Serveur** | Embeds en direct du serveur |
| 👋 **Accueil** | Messages personnalisés + suivi des invitations |
| ⚖️ **Punitions** | Bans/mutes/kicks/warns sur Discord |
| 🌍 **Multilingue** | EN, AR, FR, ES |

### Fonctionnalités Avancées
| Fonctionnalité | Description |
|----------------|-------------|
| 🔐 **Discord 2FA** | Vérification de connexion avec boutons ✅/❌ |
| 📋 **Gestion Whitelist** | `!whitelist add/remove/list` depuis Discord |
| ✅ **Vérification** | Lier Discord obligatoirement + rôle auto |
| 🔧 **Commandes Custom** | `!ip`, `!rules`, `!vote`, `!store` |
| 📢 **Alertes Redémarrage** | Compte à rebours avant restart |
| 🔄 **Sync Pseudos** | Synchronisation MC ↔ Discord |
| 📊 **Logger** | Connexions/déconnexions/chat/commandes |
| 📊 **Carte Joueur** | Stats avec skin, kills, morts, temps de jeu |
| 🗺️ **Carte Live** | `!whereis` carte 128×128 |
| 📈 **Chaînes Stats** | Canaux vocaux auto-actualisés |
| 🎁 **Giveaway** | Système de cadeaux intégré |
| 🛡️ **Anti-Raid** | Détection automatique + verrouillage |
| 💀 **Messages Mort** | Morts des joueurs avec coordonnées |

## 📥 Installation

1. Installez [DiscordSRV](https://modrinth.com/plugin/discordsrv) (v1.27.0+)
2. Téléchargez **DiscordSRVLink** depuis [Modrinth](https://modrinth.com/plugin/discordsrvlink)
3. Placez le `.jar` dans `plugins/` → Redémarrez → `!setup`

## ⚙️ Prérequis

- Minecraft **1.20 - 1.21.1** | Java **21+** | Paper / Folia | DiscordSRV v1.27.0+

</details>

---

<details>
<summary>🇪🇸 Español</summary>

## 📖 Acerca de

**DiscordSRVLink** es el plugin de integración Discord-Minecraft más potente con **30+ características**, soporte multi-idioma, y un panel de configuración interactivo en Discord.

## ✨ Características

### Características Base
| Característica | Descripción |
|----------------|-------------|
| 🎫 **Tickets** | Sistema completo con paneles, botones, prioridades, transferencia y transcripciones |
| 📊 **Niveles** | XP con tablas, recompensas y mensajes |
| 💡 **Sugerencias** | Votación, aprobación/rechazo y notas |
| 📡 **Estado Servidor** | Embeds en vivo del servidor |
| 👋 **Bienvenida** | Mensajes personalizados + seguimiento de invitaciones |
| ⚖️ **Castigos** | Bans/mutes/kicks/warns en Discord |
| 🌍 **Multi-idioma** | EN, AR, FR, ES |

### Características Avanzadas
| Característica | Descripción |
|----------------|-------------|
| 🔐 **Discord 2FA** | Verificación de login con botones ✅/❌ |
| 📋 **Gestión Whitelist** | `!whitelist add/remove/list` desde Discord |
| ✅ **Verificación** | Vincular Discord obligatorio + rol auto |
| 🔧 **Comandos Custom** | `!ip`, `!rules`, `!vote`, `!store` |
| 📢 **Alertas Reinicio** | Cuenta regresiva antes del restart |
| 🔄 **Sync Nombres** | Sincronización MC ↔ Discord |
| 📊 **Logger** | Conexiones/desconexiones/chat/comandos |
| 📊 **Tarjeta Jugador** | Stats con skin, kills, muertes, tiempo de juego |
| 🗺️ **Mapa Live** | `!whereis` mapa 128×128 |
| 📈 **Canales Stats** | Canales de voz auto-actualizados |
| 🎁 **Giveaway** | Sistema de sorteos integrado |
| 🛡️ **Anti-Raid** | Detección automática + bloqueo |
| 💀 **Mensajes Muerte** | Muertes de jugadores con coordenadas |

## 📥 Instalación

1. Instala [DiscordSRV](https://modrinth.com/plugin/discordsrv) (v1.27.0+)
2. Descarga **DiscordSRVLink** desde [Modrinth](https://modrinth.com/plugin/discordsrvlink)
3. Coloca el `.jar` en `plugins/` → Reinicia → `!setup`

## ⚙️ Requisitos

- Minecraft **1.20 - 1.21.1** | Java **21+** | Paper / Folia | DiscordSRV v1.27.0+

</details>

