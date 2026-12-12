<p align="center">
  <img src="frontend/banner1.svg" alt="GABAY - Gabay sa Abot-kayang Benepisyong Alagang Yaman" width="100%">
</p>

<p align="center">
  <b>Flutter (Dart)</b> · <b>Supabase</b> · <b>PostgreSQL</b><br>
  Version 1.0.0+1 · Android, iOS, Web and Desktop · English and Tagalog
</p>

---

# 📖 About GABAY

> *Gabay* means "guide." That is exactly what this app is.

Health assistance in the Philippines is spread across many offices: the city government, the 5th Congressional District, the province, PhilHealth, DOH, DSWD, PCSO, and more. Each one has its own rules about who may avail and its own list of documents. Most residents don't know which programs exist, whether they qualify, or what to bring.

**GABAY** gathers these programs in one place and explains them in plain **English and Tagalog**. Create an account, complete a short profile, then browse programs, check which ones you may qualify for, and tick off the requirements before you travel to the office.

It is built with **Flutter (Dart)** from a single codebase, with **Supabase** providing authentication and a PostgreSQL database.

> ⚠️ **GABAY is a guide only.** It does not approve applications or release assistance. Residents still apply at the office that runs each program. **Applying is free.** Report anyone who asks for payment.

<table>
<tr>
<td width="50%">

### 🙋 For Residents

- 🔎 **Search** programs by name, office, or level
- 🎯 **Match** programs to your PhilHealth status
- 📋 **Prepare** with a requirements checklist
- 🔖 **Save** programs and revisit recent ones
- 🌐 **Switch** between English and Tagalog anytime

</td>
<td width="50%">

### 🧑‍💻 For Maintainers

- 🗄️ **Manage** program records in the Supabase `programs` table
- 🧱 **Extend** easily with a feature-first, layered structure
- 🛡️ **Rely on** Supabase Auth and row-level security
- ✅ **Test** with fake repositories, no live backend needed

</td>
</tr>
</table>

### 🎯 Who it's for

Batangas City residents who need help paying for medical care, including indigent households, senior citizens (60+), persons with disability (PWD), and PhilHealth members and non-members. Family members and caregivers searching on behalf of a patient are welcome too.

---

# 📲 Download & Install

<p align="center">
  <a href="https://drive.google.com/file/d/1vWiMEIB9qYMXfjhiqJMj4glSLgIWPIhZ/view"><img src="frontend/install-banner.svg" alt="Install GABAY APK" width="100%"></a>
  <br>
  <a href="https://drive.google.com/file/d/1vWiMEIB9qYMXfjhiqJMj4glSLgIWPIhZ/view"><b>⬇️ Download GABAY (Android APK)</b></a>
</p>

Installing GABAY on your Android phone takes less than a minute:

| | Step | What to do |
|:---:|---|---|
| 1️⃣ | **Click the link** | Tap the **Install GABAY APK** banner (or the download link) above on your phone. |
| 2️⃣ | **Open the file** | When the download finishes, tap the downloaded `.apk` file. |
| 3️⃣ | **Allow the install** | If your phone asks, allow installs from your browser or file manager, then go back. |
| 4️⃣ | **Tap Install** | Wait a few seconds, then tap **Open**. |
| 5️⃣ | **Sign up and explore** | Create an account, complete your profile, and start finding programs. |

> 📶 An internet connection is needed to sign in and load programs.

---

# ✨ Features

| | Feature | What it does |
|:---:|---|---|
| 🔐 | **Accounts & Sessions** | Register and log in with email and password. Sessions persist between launches. |
| 👤 | **Validated Profile** | Name, birthday, gender, civil status, sitio, one of 105 Batangas City barangays, and PhilHealth and PWD status. Age and senior status are computed from the birthday. |
| 🔎 | **Search & Filter** | Search by name, description, office, or level. Filter by City, District, Provincial, or National. |
| 🎯 | **Match My Profile** | Hides programs you likely can't avail, based on your PhilHealth answer. |
| 📋 | **Program Details** | Implementing office, what it covers, who can avail, and a tick-off requirements checklist. |
| 🔖 | **Saved & Recent** | Bookmark programs, see the last 10 viewed, and undo accidental removals. |
| 🏠 | **Home Dashboard** | Setup progress, rotating Spotlight tips (free to apply, scam alert, privacy, how to apply), and quick actions. |
| ❓ | **Bilingual FAQ** | Plain explanations of Indigent, SCSR, Guarantee Letter, Malasakit Center, No Balance Billing, Z Benefits, YAKAP, MAIFIP, and AICS. |
| 🌐 | **EN / TL Toggle** | Every screen switches between English and Tagalog, with English fallback. |
| 👋 | **First-time Tutorial** | A skippable four-slide walkthrough on first launch. |
| ⚡ | **Friendly States** | Skeleton loaders, empty states, offline errors with a *Try again* button, and confirmation dialogs. |

<details>
<summary><b>🔎 Feature details</b></summary>
<br>

#### 🔐 Registration & Login
Residents register with full name, birthdate, gender, barangay, optional street/sitio, email, and password. Every input is validated: letters-only names, no future or pre-1900 birthdates, a valid Batangas City barangay, a proper email format, and passwords of 8+ characters with letters and numbers. A database trigger copies sign-up details into the `users` table.

#### 🎯 Profile Matching
Programs are grouped by their level text (City LGU, 5th Congressional District, Provincial, National). When **Match my profile** is on:

| Program type | Shown when |
|---|---|
| Name contains "point-of-care", or eligibility mentions "uninsured" | PhilHealth answer is **not Yes** |
| Level contains "PhilHealth" | PhilHealth answer is **not No** |
| All other programs | Always |

#### 🔖 Saved & Recently Viewed
Saved and recent lists are stored on the device per account, so logging in as another user never shows the previous user's lists. Recent items can be selected and removed, or cleared in one tap.

#### 👤 Profile Management
Leaving the profile with unsaved edits asks you to keep editing or discard, and saving asks for confirmation. A setup card on Home shows progress (personal, address, assistance) until the profile is complete.

</details>

---

# 🛠️ How It Works

| | Step | What you do |
|:---:|---|---|
| 🕵️ | **Sign up & log in** | Create an account (confirm your email if confirmation is on), then log in. Returning users go straight to Home. |
| 🏠 | **Home** | See your setup progress, Spotlight tips, and quick actions: Check Eligibility, Ask GABAY, and FAQ. |
| 👤 | **Profile** | Tap the profile icon, fill in your details and PhilHealth/PWD answers, then save. |
| 🗂️ | **Programs** | Search, filter by level, and switch on **Match my profile**. View All, Saved, or Recently viewed. |
| 📋 | **Program Detail** | Read the office, coverage, and eligibility, then tick the documents you already have. |
| 🏢 | **Apply** | Bring your documents to the implementing office. GABAY never processes applications. |

---

# 🎨 Design & Usability

GABAY uses **Material 3** with a calm green and blue-grey palette. Headings use a serif face for a formal, trustworthy tone, and body text is large and left-aligned for easy reading.

### 🖌️ The Palette

| Name | Hex | Used for |
|---|---|---|
| **Phthalo** | `#19350C` | Headings, primary actions |
| **Mustard (olive)** | `#687D31` | Accents, selected states |
| **Deep Space** | `#406768` | Secondary surfaces, icons |
| **Moonstone** | `#6FA9BB` | Highlights, information |
| **Light Gray** | `#D5D3CC` | Borders, dividers |
| **Background** | `#F6F6F2` | Screen background |

### 📐 Design Focus

| Screen | Design focus |
|---|---|
| 🔐 **Login / Register** | Inline field errors and clear feedback on wrong credentials |
| 🏠 **Home** | Greeting, setup progress, and safety tips up front |
| 🗂️ **Programs** | Level badges, search, filters, and skeleton loading |
| 📋 **Program Detail** | Office, coverage, eligibility, and a reminder-style checklist |
| 👤 **Profile** | Required-field flags, computed age, and unsaved-changes guard |
| ❓ **FAQ** | Topic-grouped answers in both languages |

---

# 🏗️ System Architecture

GABAY follows a **layered, feature-first** structure. State lives in `ChangeNotifier` controllers exposed through `InheritedNotifier` scopes placed above `MaterialApp`. The app listens to Supabase's auth stream: after sign-in it loads the profile and saved lists, and after sign-out it clears them.

**App layering:** `Presentation → State → Domain → Data → Supabase`

| | Layer | Contents |
|:---:|---|---|
| 🖼️ | **Presentation** | Login, Register, Home, Programs, Program Detail, Profile, FAQ, Tutorial, Ask GABAY (placeholder) |
| 🧠 | **State** | `AuthController`, `ProfileController`, `ProgramsController`, `SavedProgramsController`, `LanguageController` |
| 📐 | **Domain** | `Program`, `UserProfile`, `AuthUser`, `ProgramMatcher`, validators |
| 🔌 | **Data** | `SupabaseAuthRepository`, `ProfileRepository`, `ProgramRepository` |
| 💾 | **Device storage** | `shared_preferences` for saved lists, recents, and the tutorial flag |

**Start-up flow:** `main()` loads `.env`, checks the Supabase URL and anon key, initializes Supabase, and starts the app. With an existing session it opens `/home`, otherwise `/login`. Routes: `/login`, `/register`, `/home`, `/profile`.

### 🧰 Tech Stack

| Layer | Technology | Used for |
|---|---|---|
| **Language** | Dart, SDK `^3.14.0` | All app logic and UI |
| **Framework** | Flutter | One codebase for Android, iOS, web, and desktop |
| **UI** | `material_ui ^1.1.0`, `cupertino_icons ^1.0.8` | Material 3 screens and icons |
| **Backend client** | `supabase_flutter` | Auth and database access |
| **Backend** | Supabase (Auth, PostgreSQL, row-level security) | Accounts, `users` and `programs` tables |
| **Config** | `flutter_dotenv` | Loading `SUPABASE_URL` and `SUPABASE_ANON_KEY` |
| **Local storage** | `shared_preferences` | Saved and recently viewed programs |
| **Testing** | `flutter_test`, `flutter_lints ^6.0.0` | Automated tests and linting |

<details>
<summary><b>📁 Project structure</b></summary>

<pre>
frontend/
│
├── 📁 lib/
│   │
│   ├── 📁 core/                    # shared code
│   │   ├── routing/
│   │   ├── theme/
│   │   ├── validators/
│   │   ├── strings/                # EN / TL text
│   │   └── widgets/                # common widgets
│   │
│   ├── 📁 features/
│   │   └── &lt;feature&gt;/
│   │       ├── presentation/       # screens &amp; widgets
│   │       ├── state/              # controllers (ChangeNotifier)
│   │       ├── domain/             # models &amp; rules
│   │       └── data/               # repositories (Supabase)
│   │
│   └── main.dart
│
├── 📁 test/                        # validators, barangays, auth screens
├── 📄 .env                         # SUPABASE_URL, SUPABASE_ANON_KEY
└── 📄 pubspec.yaml
</pre>

*Simplified overview. Adjust folder names to match the repository.*

</details>

<details>
<summary><b>🗄️ Database overview</b></summary>
<br>

Supabase Auth keeps its own `auth.users` table. A trigger copies sign-up metadata into `public.users`, so both share the same `id` (one-to-one). The `programs` table is a separate catalogue.

**`users`**

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key, same as the auth user id |
| `email` | text | Copied from the auth account |
| `full_name` | text | Letters, spaces, `. ' -` |
| `birthday` | date | Stored as `YYYY-MM-DD` |
| `gender_status` | text | Male or Female |
| `civil_status` | text | single, married, widowed, separated |
| `sitio` | text | Optional street / purok |
| `barangay` | text | One of 105 Batangas City barangays |
| `is_philhealth_member` | boolean | Null until answered |
| `is_pwd` | boolean | Null until answered |

**`programs`**

| Column | Type | Notes |
|---|---|---|
| `id` | integer | Primary key, list ordered by id |
| `level` | text | e.g. City LGU, 5th Congressional District, Provincial, National / PhilHealth |
| `office` | text | Implementing office or facility |
| `name` | text | Program name |
| `description` | text | What the program covers |
| `who_can_avail` | text | Eligible groups |
| `requirements` | list / array | One item per document or step |

**On-device keys:** `saved_programs_<uid>`, `recent_programs_<uid>`, `tutorial_seen_<uid>`

> The tables above are reconstructed from the app code. The SQL scripts are not in the repository yet, so confirm data types in your Supabase dashboard.

</details>

---

# 🧑‍💻 Run It Yourself (For Developers)

Just want to use the app? See [Download & Install](#-download--install). The steps below are for building GABAY from source.

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart `^3.14.0`
- Android Studio or VS Code with the Flutter plugin
- A [Supabase](https://supabase.com/) project with `users` and `programs` tables

### Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd <your-repo-folder>/frontend

# 2. Install dependencies
flutter pub get
```

Create a `.env` file in `frontend/`:

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

> 🔒 Only the **anon key** belongs in `.env`. Keep the file out of version control and never use the service-role key in the app.

```bash
# 3. Run the app
flutter run
```

---

# 🧪 Testing

Testing combines automated tests with manual black-box testing of the main user flows.

| Category | Total | Passed | Failed |
|---|:---:|:---:|:---:|
| Automated (`flutter_test`) | 27 | 27 | 0 |
| Manual functional | 12 | 12 | 0 |

```bash
flutter test
```

Automated tests cover input validators, the barangay list, and the Login and Register screens, using fake repositories so **no live Supabase project is needed**. Manual tests cover registration, login, session persistence, profile matching, search and filters, saved programs, offline handling, language toggle, and switching users.

**Not covered yet:** the Profile screen, Programs screen, `ProgramMatcher`, saved-program storage, and the FAQ.

---

# 🖥️ System Requirements

Suggested values for building and running a Flutter app. The repository does not set minimum device specifications.

| | Role | Suggested specification |
|:---:|---|---|
| 💻 | **Development computer** | 64-bit Windows, macOS, or Linux; 8 GB RAM (16 GB recommended); 10 GB free storage; multi-core processor |
| 🤖 | **Android** | Smartphone or emulator with Google Play services and internet access |
| 🍏 | **iOS (optional)** | iPhone or simulator; a Mac with Xcode is needed to build |
| 🌐 | **Web / desktop users** | Any computer with a current browser and a stable connection |
| 📶 | **Network** | Wi-Fi or mobile data, since the app reads and writes data on Supabase |

---

# ⚠️ Limitations

- Supports **Batangas City only**, and the address is fixed to the city.
- Eligibility matching is **indicative** and currently uses **PhilHealth status only**, although PWD, age, and civil status are collected.
- Program data is maintained manually in Supabase and may become outdated. Always confirm with the office first.
- Saved and recent lists and the tutorial flag are stored on the device and **not synced**. Checklist ticks are not stored.
- An internet connection is required to sign in and load programs.
- Gender is limited to Male and Female.
- Tagalog text should still be reviewed by a native speaker.
- The **Ask GABAY** tab and the **Open map** button for nearby offices are placeholders, in progress by 4th year group members.

---

# 🌱 Future Enhancements

| | Idea | What it would add |
|:---:|---|---|
| 🤖 | **Ask GABAY** | A question-and-answer AI assistant *(in progress by 4th year group members)* |
| 🗺️ | **Nearby Offices Map** | Connect the *Open map* button to show offices near you *(in progress by 4th year group members)* |
| 🎯 | **Smarter Matching** | Use age (senior), PWD status, and civil status, which are already collected |
| ☁️ | **Cloud Sync** | Store saved programs and the tutorial flag in Supabase, keyed by program id instead of name |
| 🛠️ | **Admin Tool** | Maintain and publish program records without editing the table directly |
| 🔑 | **Forgot Password** | A password reset flow |
| 🧪 | **More Tests & CI** | Cover the matcher, profile, and Programs screens, and run tests in CI |
| 📴 | **Offline Mode** | Cache programs for offline reading |
| 🏙️ | **More Cities** | Expand coverage once Batangas City data is stable |

---

<a id="the-developers"></a>
# 👥 The Developers

From first sketch to first install, meet the people behind GABAY.

<table>
<tr>
<td align="center" width="25%">
<a href="https://github.com/danirchvs"><img src="https://github.com/danirchvs.png?size=110" width="110" alt="Balilla, Danielle A."></a><br>
<b>Danielle Balilla</b><br>
<a href="https://github.com/danirchvs">@danirchvs</a><br>
</td>
<td align="center" width="25%">
<a href="https://github.com/Brandon-JYB"><img src="https://github.com/Brandon-JYB.png?size=110" width="110" alt="Brandon Bernal"></a><br>
<b>Brandon Bernal</b><br>
<a href="https://github.com/Brandon-JYB">@Brandon-JYB</a><br>
</td>
<td align="center" width="25%">
<a href="https://github.com/rexanthonyyy"><img src="https://github.com/rexanthonyyy.png?size=110" width="110" alt="Rex Anthony C. Castillano"></a><br>
<b>Rex Anthony Castillano</b><br>
<a href="https://github.com/rexanthonyyy">@rexanthonyyy</a><br>
</td>
<td align="center" width="25%">
<a href="https://github.com/dp30-sub"><img src="https://github.com/dp30-sub.png?size=110" width="110" alt="Dave Rowan Paunil"></a><br>
<b>Dave Rowan Paunil</b><br>
<a href="https://github.com/dp30-sub">@dp30-sub</a><br>
</td>
</tr>
</table>

---

# 📚 References

Built with guidance from the [Department of Health](https://doh.gov.ph/), [DSWD](https://www.dswd.gov.ph/), [PCSO](https://www.pcso.gov.ph/), and [PhilHealth](https://www.philhealth.gov.ph/), along with the [Data Privacy Act of 2012 (RA 10173)](https://www.officialgazette.gov.ph/2012/08/15/republic-act-no-10173/) and the [Universal Health Care Act (RA 11223)](https://www.officialgazette.gov.ph/2019/02/20/republic-act-no-11223/). Documentation for [Flutter](https://docs.flutter.dev/), [Dart](https://dart.dev/), [Material Design 3](https://m3.material.io/), and [Supabase](https://supabase.com/docs).

---

<div align="center">

<i>Made with Flutter, for the people of Batangas City.</i>
<br><br>
<b>Find. Check. Prepare.</b>

</div>
