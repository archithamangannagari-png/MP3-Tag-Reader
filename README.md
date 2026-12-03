# 🎵 MP3 Tag Reader and Editor

## 📌 Project Overview

The MP3 Tag Reader and Editor is a menu-driven application developed using C programming. It allows users to read, display, and modify metadata information stored in MP3 audio files.

The project works with the ID3v2 tagging format, which stores information about audio files, including song title, artist, album, year, genre, and comments.

It provides two major operations: viewing existing MP3 tags and editing selected metadata fields without changing the actual audio content.

## 🎯 Project Objectives

- Understand MP3 file structure and ID3v2 metadata.
- Implement file handling operations in C.
- Read and modify binary file data.
- Work with structures, pointers, and command-line arguments.
- Develop a modular and reusable C application.
- Gain practical experience in handling real-time file operations.

## ✨ Key Features

### 1. View MP3 Tags
- Reads metadata from an MP3 file.
- Displays the available ID3v2 tag information.
- Extracts individual tag frames.
- Displays song information in a readable format.

### 2. Edit MP3 Tags
- Allows users to modify existing metadata.
- Updates selected tag information.
- Preserves other metadata fields.
- Writes the modified information back into the MP3 file.

### Supported Metadata

| Option | Tag Information |
|---|---|
| `-t` | Title |
| `-a` | Artist |
| `-A` | Album |
| `-y` | Year |
| `-g` | Genre |
| `-c` | Comments |

## ⚙️ Technologies and Concepts Used

- **C Programming:** Core implementation.
- **File Handling:** Opening, reading, writing, and closing files.
- **Structures:** Organizing MP3 metadata.
- **Pointers:** Managing memory and file data.
- **Command-Line Arguments:** Handling user inputs using `argc` and `argv`.
- **Binary File Operations:** Processing MP3 file contents.
- **File Positioning:** Using `fseek()` and `ftell()`.
- **Dynamic Memory Allocation:** Managing variable-sized data where required.
- **Modular Programming:** Separating operations into multiple source files.

## 🔄 Project Workflow

1. Accept command-line arguments from the user.
2. Identify whether the requested operation is View or Edit.
3. Validate the input arguments and MP3 filename.
4. Open the MP3 file in the appropriate mode.
5. Read and identify the ID3v2 header.
6. Extract metadata frames.
7. Display the tag information or update the selected field.
8. Write the modified metadata back to the file.
9. Close the file and display the operation status.

## 🧩 Understanding ID3v2

ID3v2 is a metadata tagging format used in MP3 audio files.

It stores information in a header followed by individual frames.

Some commonly used ID3v2 frames are:

| Frame ID | Description |
|---|---|
| `TIT2` | Song Title |
| `TPE1` | Artist |
| `TALB` | Album |
| `TYER` / `TDRC` | Year / Recording Time |
| `TCON` | Genre |
| `COMM` | Comments |

Each frame contains metadata related to a particular field.

## 💻 Compilation

```bash
gcc *.c -o mp3_reader
```

## ▶️ Execution

**View MP3 details:**

```bash
./mp3_reader -v sample.mp3
```

**Edit song title:**

```bash
./mp3_reader -e sample.mp3 -t "New Title"
```

**Edit artist:**

```bash
./mp3_reader -e sample.mp3 -a "New Artist"
```

**Edit album:**

```bash
./mp3_reader -e sample.mp3 -A "New Album"
```

**Edit year:**

```bash
./mp3_reader -e sample.mp3 -y "2026"
```

**Edit genre:**

```bash
./mp3_reader -e sample.mp3 -g "Pop"
```

**Edit comments:**

```bash
./mp3_reader -e sample.mp3 -c "New Comment"
```

## 🧠 Challenges Faced

- Understanding the ID3v2 tag structure.
- Extracting metadata from binary files.
- Handling different frame sizes.
- Managing file pointers and offsets.
- Updating metadata while preserving other frames.
- Validating command-line arguments and handling errors.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Advanced C programming concepts.
- Binary file handling and manipulation.
- Working with MP3 metadata.
- Understanding file formats and frame structures.
- Debugging and error handling.
- Developing modular applications.

## 🔮 Future Enhancements

- Support for additional ID3v2 versions.
- Add support for album artwork.
- Provide a graphical user interface.
- Support batch editing of multiple MP3 files.
- Improve metadata validation and error handling.

## 👩‍💻 Author

**Architha Mangannagari**

C Programming | Embedded Systems Enthusiast

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
