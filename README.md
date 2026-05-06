# 📝 Todo App (LocalStorage)

A clean, responsive Todo App built with vanilla JavaScript that persists data using localStorage.



# 🚀 Live Demo
https://todo-app-with-local-storage-gamma.vercel.app/



# 📦 Features

- ✅ Add new todos
- ✏️ Edit existing todos (double-click)
- 🗑️ Delete todos
- ✔️ Mark todos as complete/incomplete
- 🔍 Filter todos:
  - All
  - Active
  - Completed
- 💾 Persistent storage with localStorage
- ⌨️ Keyboard accessible (Enter, Escape)
- 📱 Responsive design
- 🧘 Empty state UI


# 🧠 Tech Stack

- HTML5
- CSS3 (Flexbox, variables)
- JavaScript (Vanilla)
- localStorage API


# ⚙️ How It Works

- Todos are stored in `localStorage` as a JSON array
- On page load, stored todos are retrieved and rendered
- Every action (add/edit/delete/toggle) updates both UI and storage

# Example Todo Object

```js
{
  id: 1710000000000,
  text: "Build a todo app",
  completed: false
}