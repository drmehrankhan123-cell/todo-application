# todo-application
Todo application code html, CSS, JavaScript
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Daily Tasks</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <!-- Page heading -->
    <header class="page-header">
        <h1>My Daily Tasks</h1>
        <p>Plan your day and keep track of your work.</p>
    </header>

    <main class="container">

        <!-- Add a new task -->
        <section class="card">
            <h2>Add New Task</h2>

            <form class="task-form">
                <div class="form-group task-title-group">
                    <label for="task-title">Task Title</label>
                    <input type="text" id="task-title" name="task-title"
                           placeholder="Enter your task" required>
                </div>

                <div class="form-group">
                    <label for="due-date">Due Date</label>
                    <input type="date" id="due-date" name="due-date" required>
                </div>

                <div class="form-group">
                    <label for="priority">Priority</label>
                    <select id="priority" name="priority">
                        <option value="low">Low</option>
                        <option value="medium" selected>Medium</option>
                        <option value="high">High</option>
                    </select>
                </div>

                <button type="submit" class="add-button">Add Task</button>
            </form>
        </section>

        <!-- Task list -->
        <section class="card">
            <div class="list-heading">
                <h2>Task List</h2>

                <div class="filter-buttons">
                    <button type="button" class="active">All</button>
                    <button type="button">Active</button>
                    <button type="button">Completed</button>
                </div>
            </div>

            <ul class="task-list">
                <li class="task-item">
                    <label class="task-name">
                        <input type="checkbox">
                        <span>Complete HTML practice</span>
                    </label>
                    <span class="priority high">High</span>
                    <time datetime="2026-12-27">27 Dec 2026</time>
                    <div class="task-actions">
                        <button type="button" class="edit-button">Edit</button>
                        <button type="button" class="delete-button">Delete</button>
                    </div>
                </li>

                <li class="task-item">
                    <label class="task-name">
                        <input type="checkbox">
                        <span>Revise CSS Flexbox</span>
                    </label>
                    <span class="priority medium">Medium</span>
                    <time datetime="2026-12-28">28 Dec 2026</time>
                    <div class="task-actions">
                        <button type="button" class="edit-button">Edit</button>
                        <button type="button" class="delete-button">Delete</button>
                    </div>
                </li>

                <li class="task-item completed">
                    <label class="task-name">
                        <input type="checkbox" checked>
                        <span>Prepare DigiSkills exercise</span>
                    </label>
                    <span class="priority high">High</span>
                    <time datetime="2026-12-26">26 Dec 2026</time>
                    <div class="task-actions">
                        <button type="button" class="edit-button">Edit</button>
                        <button type="button" class="delete-button">Delete</button>
                    </div>
                </li>

                <li class="task-item">
                    <label class="task-name">
                        <input type="checkbox">
                        <span>Read JavaScript notes</span>
                    </label>
                    <span class="priority low">Low</span>
                    <time datetime="2026-12-30">30 Dec 2026</time>
                    <div class="task-actions">
                        <button type="button" class="edit-button">Edit</button>
                        <button type="button" class="delete-button">Delete</button>
                    </div>
                </li>

                <li class="task-item completed">
                    <label class="task-name">
                        <input type="checkbox" checked>
                        <span>Plan weekly study time</span>
                    </label>
                    <span class="priority medium">Medium</span>
                    <time datetime="2026-12-25">25 Dec 2026</time>
                    <div class="task-actions">
                        <button type="button" class="edit-button">Edit</button>
                        <button type="button" class="delete-button">Delete</button>
                    </div>
                </li>
            </ul>
        </section>
    </main>

    <footer>
        <p>My Daily Tasks - Todo Application</p>
    </footer>

</body>
</html>
/* Basic page style */
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background-color: #eef3f7;
    color: #243447;
}

.page-header {
    padding: 36px 20px;
    text-align: center;
    color: #ffffff;
    background: linear-gradient(135deg, #0f766e, #2563eb);
}

.page-header h1 {
    margin: 0 0 8px;
    font-size: 40px;
}

.page-header p {
    margin: 0;
    font-size: 17px;
}

.container {
    width: min(920px, 92%);
    margin: 30px auto;
}

.card {
    margin-bottom: 24px;
    padding: 24px;
    background-color: #ffffff;
    border-radius: 14px;
    box-shadow: 0 8px 24px rgba(36, 52, 71, 0.10);
}

.card h2 {
    margin-top: 0;
    color: #17456b;
}

/* Add-task form */
.task-form {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr auto;
    gap: 14px;
    align-items: end;
}

.form-group label {
    display: block;
    margin-bottom: 7px;
    font-weight: bold;
}

.form-group input,
.form-group select {
    width: 100%;
    padding: 11px 12px;
    font-size: 15px;
    border: 1px solid #b8c6d3;
    border-radius: 8px;
}

.add-button {
    padding: 12px 20px;
    border: none;
    border-radius: 8px;
    background-color: #0f766e;
    color: #ffffff;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
}

.add-button:hover {
    background-color: #115e59;
}

/* Filter buttons */
.list-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
}

.filter-buttons {
    display: flex;
    gap: 8px;
}

.filter-buttons button {
    padding: 8px 14px;
    border: 1px solid #9fb3c8;
    border-radius: 20px;
    background-color: #ffffff;
    color: #31546f;
    cursor: pointer;
}

.filter-buttons button.active {
    border-color: #2563eb;
    background-color: #2563eb;
    color: #ffffff;
}

/* Task list */
.task-list {
    margin: 18px 0 0;
    padding: 0;
    list-style: none;
}

.task-item {
    display: grid;
    grid-template-columns: 1fr auto 110px auto;
    gap: 14px;
    align-items: center;
    padding: 15px 6px;
    border-top: 1px solid #e1e9f0;
}

.task-name {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: bold;
}

.task-name input {
    width: 18px;
    height: 18px;
}

.task-item time {
    color: #64748b;
    font-size: 14px;
}

.priority {
    min-width: 72px;
    padding: 5px 10px;
    border-radius: 20px;
    text-align: center;
    font-size: 13px;
    font-weight: bold;
}

.priority.low {
    background-color: #dcfce7;
    color: #166534;
}

.priority.medium {
    background-color: #fef3c7;
    color: #92400e;
}

.priority.high {
    background-color: #fee2e2;
    color: #991b1b;
}

.completed .task-name span {
    color: #7c8a99;
    text-decoration: line-through;
}

.task-actions {
    display: flex;
    gap: 7px;
}

.task-actions button {
    padding: 7px 12px;
    border: none;
    border-radius: 7px;
    font-weight: bold;
    cursor: pointer;
}

.edit-button {
    background-color: #dbeafe;
    color: #1d4ed8;
}

.delete-button {
    background-color: #fee2e2;
    color: #b91c1c;
}

footer {
    padding: 22px;
    text-align: center;
    color: #64748b;
}

/* Tablet and mobile screens */
@media (max-width: 760px) {
    .page-header {
        padding: 28px 16px;
    }

    .page-header h1 {
        font-size: 32px;
    }

    .container {
        width: 94%;
        margin: 20px auto;
    }

    .card {
        padding: 18px;
    }

    /* Form fields come one below another on small screens */
    .task-form {
        grid-template-columns: 1fr;
    }

    .add-button {
        width: 100%;
    }

    .list-heading {
        flex-direction: column;
        align-items: flex-start;
    }

    .task-item {
        grid-template-columns: 1fr auto;
    }

    .task-item time {
        padding-left: 28px;
    }

    .task-actions {
        justify-content: flex-end;
    }
}

/* Small mobile screens */
@media (max-width: 460px) {
    .filter-buttons {
        width: 100%;
    }

    .filter-buttons button {
        flex: 1;
 /* Basic page style */
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background-color: #eef3f7;
    color: #243447;
}

.page-header {
    padding: 36px 20px;
    text-align: center;
    color: #ffffff;
    background: linear-gradient(135deg, #0f766e, #2563eb);
}

.page-header h1 {
    margin: 0 0 8px;
    font-size: 40px;
}

.page-header p {
    margin: 0;
    font-size: 17px;
}

.container {
    width: min(920px, 92%);
    margin: 30px auto;
}

.card {
    margin-bottom: 24px;
    padding: 24px;
    background-color: #ffffff;
    border-radius: 14px;
    box-shadow: 0 8px 24px rgba(36, 52, 71, 0.10);
}

.card h2 {
    margin-top: 0;
    color: #17456b;
}

/* Add-task form */
.task-form {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr auto;
    gap: 14px;
    align-items: end;
}

.form-group label {
    display: block;
    margin-bottom: 7px;
    font-weight: bold;
}

.form-group input,
.form-group select {
    width: 100%;
    padding: 11px 12px;
    font-size: 15px;
    border: 1px solid #b8c6d3;
    border-radius: 8px;
}

.add-button {
    padding: 12px 20px;
    border: none;
    border-radius: 8px;
    background-color: #0f766e;
    color: #ffffff;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
}

.add-button:hover {
    background-color: #115e59;
}

/* Filter buttons */
.list-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
}

.filter-buttons {
    display: flex;
    gap: 8px;
}

.filter-buttons button {
    padding: 8px 14px;
    border: 1px solid #9fb3c8;
    border-radius: 20px;
    background-color: #ffffff;
    color: #31546f;
    cursor: pointer;
}

.filter-buttons button.active {
    border-color: #2563eb;
    background-color: #2563eb;
    color: #ffffff;
}

/* Task list */
.task-list {
    margin: 18px 0 0;
    padding: 0;
    list-style: none;
}

.task-item {
    display: grid;
    grid-template-columns: 1fr auto 110px auto;
    gap: 14px;
    align-items: center;
    padding: 15px 6px;
    border-top: 1px solid #e1e9f0;
}

.task-name {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: bold;
}

.task-name input {
    width: 18px;
    height: 18px;
}

.task-item time {
    color: #64748b;
    font-size: 14px;
}

.priority {
    min-width: 72px;
    padding: 5px 10px;
    border-radius: 20px;
    text-align: center;
    font-size: 13px;
    font-weight: bold;
}

.priority.low {
    background-color: #dcfce7;
    color: #166534;
}

.priority.medium {
    background-color: #fef3c7;
    color: #92400e;
}

.priority.high {
    background-color: #fee2e2;
    color: #991b1b;
}

.completed .task-name span {
    color: #7c8a99;
    text-decoration: line-through;
}

.task-actions {
    display: flex;
    gap: 7px;
}

.task-actions button {
    padding: 7px 12px;
    border: none;
    border-radius: 7px;
    font-weight: bold;
    cursor: pointer;
}

.edit-button {
    background-color: #dbeafe;
    color: #1d4ed8;
}

.delete-button {
    background-color: #fee2e2;
    color: #b91c1c;
}

footer {
    padding: 22px;
    text-align: center;
    color: #64748b;
}

/* Tablet and mobile screens */
@media (max-width: 760px) {
    .page-header {
        padding: 28px 16px;
    }

    .page-header h1 {
        font-size: 32px;
    }

    .container {
        width: 94%;
        margin: 20px auto;
    }

    .card {
        padding: 18px;
    }

    /* Form fields come one below another on small screens */
    .task-form {
        grid-template-columns: 1fr;
    }

    .add-button {
        width: 100%;
    }

    .list-heading {
        flex-direction: column;
        align-items: flex-start;
    }

    .task-item {
        grid-template-columns: 1fr auto;
    }

    .task-item time {
        padding-left: 28px;
    }

    .task-actions {
        justify-content: flex-end;
    }
}

/* Small mobile screens */
@media (max-width: 460px) {
    .filter-buttons {
        width: 100%;
    }

    .filter-buttons button {
        flex: 1;
        padding: 8px 5px;
    }

    .task-item {
        gap: 10px;
    }

    .priority {
        min-width: 64px;
    }
}       padding: 8px 5px;
    }

    .task-item {
        gap: 10px;
    }

    .priority {
        min-width: 64px;
    }
}

