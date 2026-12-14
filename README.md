# Folio

Handwriting-first study workspace. Live at https://ruthlesshake55-beep.github.io/folio/

- Drawing canvas with pressure, stabilization, highlighter, eraser, lasso, scribble-to-erase, hold-for-straight-line, zoom, multiple pages per question
- Gestures: two-finger tap undo, three-finger tap redo, finger double tap toggles eraser, pinch zoom (Apple Pencil only mode turns on automatically)
- AI (Google Gemini): pulls questions out of PDFs and photos, generates questions, grades handwritten work and underlines wrong steps in red and right steps in green, hints, worked solutions, diagrams, multiple choice
- Storage: IndexedDB on the device, synced to the hidden Google Drive appDataFolder (scope drive.appdata) through Google Identity Services
- Progress view of weak topics with an AI coach summary

Google Cloud project: folio-study-517720 (OAuth app in Testing mode; add test users under Google Auth Platform > Audience).
