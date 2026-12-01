# 📝 Notes App - DEPI Android Assignment

A feature-rich Android application built as an assignment for the **Digital Egypt Pioneers Initiative (DEPI)** Android Development track. This app allows users to create, view, update, and delete notes efficiently with a clean and modern user interface.

---

## ✨ Features

- **View Notes**: Browse through a list of all saved notes stored locally.
- **Add Note**: Create new notes with a title and description.
- **Edit / Update Note**: Modify existing notes easily.
- **Delete Note**: Remove notes when they are no longer needed.
- **Persistent Storage**: All notes are stored securely on the device using Room Database.

---

## 🛠️ Tech Stack & Architecture

- **Language**: [Kotlin](https://kotlinlang.org/)
- **Architecture**: **MVVM (Model-View-ViewModel)** design pattern ensuring separation of concerns.
- **Local Database**: [Room Persistence Library](https://developer.android.com/training/data-storage/room) with Coroutines (`suspend` functions).
- **Jetpack Components**:
  - **ViewModel & LiveData**: For lifecycle-aware state management and reactive UI updates.
  - **Data Binding**: For seamless binding of UI components to data sources.
- **UI Components**: XML Layouts, RecyclerView, ConstraintLayout, and Material Design Components.

---

## 📂 Project Structure

```text
com.example.notesapp/
├── data/
│   ├── local/
│   │   ├── AppDatabase.kt        # Room Database instance
│   │   └── NoteDao.kt            # Data Access Object for CRUD operations
│   └── models/
│       └── Note.kt               # Entity data class representing a Note
└── ui/
    ├── add_note/
    │   ├── view/
    │   │   ├── AddNoteActivity.kt    # Screen for adding a new note
    │   │   └── UpdateNoteActivity.kt # Screen for updating an existing note
    │   └── view_model/
    │       ├── AddNoteViewModel.kt
    │       └── UpdateNoteViewModel.kt
    └── main/
        ├── adapter/
        │   └── NotesAdapter.kt       # RecyclerView adapter for note items
        ├── view/
        │   └── MainActivity.kt       # Main screen listing all notes
        └── view_model/
            └── MainViewModel.kt
```

---

## 🚀 Getting Started

### Prerequisites
- **Android Studio** (Koala, Jellyfish, or newer recommended)
- **JDK 8** or higher
- Android SDK with **minSdk 24** and **compileSdk 34**

### Installation & Setup
1. Clone or download the repository to your local machine.
2. Open **Android Studio**.
3. Select **Open an Existing Project** and navigate to the `NotesApp` folder.
4. Wait for Gradle to sync dependencies.
5. Connect an Android emulator or a physical Android device (running Android 7.0 / API 24 or higher).
6. Click the **Run 'app'** (`▶`) button to build and install the application.

---

## 👨‍💻 Author & Acknowledgments
Developed as part of the **Digital Egypt Pioneers Initiative (DEPI)** Android Development training program.
