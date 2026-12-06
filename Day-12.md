Day 12 Notes – Todo List (Basic)

Structure


Input → type task
Button → add task
ul → show all tasks


Select Elements
const input = document.querySelector("#todoInput");
const addBtn = document.querySelector("#addBtn");
const todoList = document.querySelector("#todoList");
Add Task Logic
addBtn.addEventListener("click", function () {
const task = input.value.trim();
if (task === "") return;

const li = document.createElement("li");
li.textContent = task;
const deleteBtn = document.createElement("button");
deleteBtn.textContent = "Delete";
deleteBtn.addEventListener("click", function () {
li.remove();
});
li.appendChild(deleteBtn);
todoList.appendChild(li);
input.value = "";
});

Key Concepts Used


createElement
appendChild
addEventListener
remove()
trim()

Key Point:
Todo List is just: Create element → Add it → Delete it when needed.

Code;
1.Basic HTML structure:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Todo List</title>
  <link rel="stylesheet" href="todo.css">
</head>
<body>
  <div class="container">
    <h1>Todo List</h1>
    <input type="text" id="todoInput" placeholder="Enter a task">
    <button id="addBtn">Add Task</button>
    <ul id="todoList"></ul>
  </div>

  <script src="todo.js"></script>
</body>
</html>
```

2. Basic CSS (simple and clean):
```
body {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
  display: flex;
  justify-content: center;
  padding-top: 50px;
}

.container {
  background: white;
  padding: 30px;
  border-radius: 8px;
  width: 300px;
}

input {
  width: 70%;
  padding: 8px;
}

button {
  padding: 8px 12px;
  cursor: pointer;
}

li {
  margin-top: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

3.JavaScript (Core Logic):
```
const input = document.querySelector("#todoInput");
const addBtn = document.querySelector("#addBtn");
const todoList = document.querySelector("#todoList");

addBtn.addEventListener("click", function () {
  const task = input.value.trim();

  if (task === "") {
    alert("Please enter a task");
    return;
  }

  const li = document.createElement("li");
  li.textContent = task;

  const deleteBtn = document.createElement("button");
  deleteBtn.textContent = "Delete";

  deleteBtn.addEventListener("click", function () {
    li.remove();
  });

  li.appendChild(deleteBtn);
  todoList.appendChild(li);
  input.value = "";
});
```
