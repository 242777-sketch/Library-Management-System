Project: Library Management system — quick orientation for AI coding agents

Summary
- Hybrid desktop app: Java Swing frontend + C++ backend. JSON files in `data/` are the IPC mechanism.

Key files and entry points
- Frontend Java UI: `frontend_java/src/app/Main.java` (starts Swing UI and modules).
- JSON utilities: `frontend_java/src/app/util/JsonHandler.java` (create/parse helpers) and `frontend_java/src/app/util/PathsUtil.java` (backend & data paths).
- Backend C++: `backend_cpp/main.cpp` (dispatcher) and module folders under `backend_cpp/` (`book/`, `member/`, `issue_return/`, `sales/`).
- Shared data: `data/` and `frontend_java/data/` contain `*.json` used for requests and `result.json` responses.
- Build/run helpers: `run_project.bat` and `run_with_jdk17.bat` (Windows wrappers used by developers).

Important patterns and conventions (do not invent behaviour)
- IPC: Frontend writes a JSON request file (see `JsonHandler.create*Json()` helpers) then launches the backend executable as a separate process. The backend reads the request file, updates datastore files (e.g. `data/books_data.json`), and writes the outcome to `data/result.json` which the frontend reads.
- Backend discovery: frontend expects `backend_cpp/main.exe` under project root (see `PathsUtil.backendPath()`); ProcessBuilder calls frequently use arguments like `("backend_cpp/main.exe","book",op)`.
- JSON shapes: use `JsonHandler` helpers to match expected key names. Example: Book request keys `operation`, `id`, `title`, `author`. Issue keys use `bookId`, `memberId`.
- C++ constraints: backend is intentionally implemented without STL for most modules; the Book module now uses an internal AVL (`BookAVL`) wrapped by `BookService` to preserve JSON API compatibility. Follow existing data struct formats when editing C++ logic.

Build and run (Windows, project root)
- Compile C++ backend (MinGW/g++ expected):
  g++ -o backend_cpp/main.exe backend_cpp/main.cpp backend_cpp/book/BookService.cpp backend_cpp/book/BookAVL.cpp backend_cpp/member/MemberList.cpp backend_cpp/issue_return/IssueQueue.cpp backend_cpp/sales/SalesList.cpp backend_cpp/util/FileUtils.cpp -std=c++11
- Compile Java frontend (requires `frontend_java/lib/gson.jar`):
  javac -cp ".;frontend_java/lib/gson.jar" -d . frontend_java/src/app/Main.java frontend_java/src/app/Modules/*.java frontend_java/src/app/util/*.java frontend_java/src/app/Components/*.java frontend_java/src/app/models/*.java
- Run app (after compile):
  java -cp ".;frontend_java/lib/gson.jar" app.Main
- Shortcut: `run_project.bat` performs the compile+run sequence; `run_with_jdk17.bat` sets `JAVA_HOME` to JDK17 and calls it.

How to add a new frontend→backend operation (practical checklist)
1. Add/extend a JSON helper in `JsonHandler.java` for the exact request shape.
2. In the relevant module (e.g., `frontend_java/src/app/Modules/BookModule.java`), write the JSON to the appropriate file (use relative path `frontend_java/data/` or `data/` as other modules do) and call the backend via `ProcessBuilder(backendPath, "<module>", "<operation>")`.
3. Update `backend_cpp/main.cpp` dispatcher to handle the new `<module>` or `<operation>` and implement handling in the matching backend module folder following existing data structure formats.
4. Ensure backend writes results into `data/result.json` and frontend reads it (search for `parse...("frontend_java/data/result.json")` usage patterns).

Notes for AI agents editing code
- Preserve JSON key names and file locations found in `JsonHandler` and `PathsUtil` to keep interoperability intact.
- When changing backend data formats, update `JsonHandler` and all modules that read/write that JSON (both Java and C++). Cross-language changes must be synchronized.
- Follow existing C++ style: manual memory/struct usage, explicit file I/O, no STL containers unless a clear repo-wide change is approved.
- Use `run_project.bat` to verify a full build+run locally on Windows. For targeted checks, compile only the changed language (g++ for C++, javac for Java).

Quick examples (from codebase)
- Launch backend from BookModule:
  new ProcessBuilder("backend_cpp/main.exe", "book", op)
- Parse sales results (frontend fallback paths):
  JsonHandler.parseSales("frontend_java/data/result.json");
  if empty -> JsonHandler.parseSales("data/result.json");

If anything here is unclear or you want additional, concrete examples (e.g., a sample JSON request for each module, or pointers to exact lines to edit for adding operations), tell me which module you want and I will expand the doc accordingly.
