# index.html<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Admission Dual Study Tracker</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --accent: #38bdf8;
            --text: #f8fafc;
            --text-sub: #94a3b8;
            --green: #22c55e;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text);
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        header h1 {
            color: var(--accent);
            margin-bottom: 5px;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .user-card {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            border: 1px solid #334155;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        .user-card h3 {
            margin-top: 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .streak {
            font-size: 0.9em;
            background: #ca8a04;
            color: #fff;
            padding: 3px 8px;
            border-radius: 12px;
        }

        .progress-bar-bg {
            background: #334155;
            height: 12px;
            border-radius: 6px;
            overflow: hidden;
            margin: 15px 0;
        }

        .progress-fill {
            background: var(--green);
            height: 100%;
            width: 0%;
            transition: width 0.4s ease;
        }

        .task-section {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 12px;
            border: 1px solid #334155;
        }

        .add-task-form {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        input[type="text"], select {
            flex: 1;
            padding: 10px;
            border-radius: 6px;
            border: 1px solid #334155;
            background: #0f172a;
            color: var(--text);
        }

        button {
            padding: 10px 20px;
            background: var(--accent);
            color: #000;
            font-weight: bold;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }

        button:hover {
            opacity: 0.9;
        }

        .task-list {
            list-style: none;
            padding: 0;
        }

        .task-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #0f172a;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 10px;
        }

        .task-item.completed span {
            text-decoration: line-through;
            color: var(--text-sub);
        }

        .tag {
            font-size: 0.8em;
            padding: 2px 6px;
            border-radius: 4px;
            background: #334155;
            margin-left: 8px;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🎯 Admission Battle Tracker</h1>
        <p style="color: var(--text-sub);">দুই বন্ধুর একসাথে প্রিপারেশন ও ডেইলি টার্গেট ট্র্যাকার</p>
    </header>

    <!-- ড্যাশবোর্ড ওভারভিউ -->
    <div class="dashboard">
        <div class="user-card" id="user1-card">
            <h3>আমি <span class="streak">🔥 <span id="u1-streak">0</span> দিন</span></h3>
            <p>দৈনিক অগ্রগতি:</p>
            <div class="progress-bar-bg">
                <div class="progress-fill" id="u1-progress"></div>
            </div>
            <p><small id="u1-stats">0/0 টাস্ক সম্পন্ন</small></p>
        </div>

        <div class="user-card" id="user2-card">
            <h3>আমার বন্ধু <span class="streak">🔥 <span id="u2-streak">0</span> দিন</span></h3>
            <p>দৈনিক অগ্রগতি:</p>
            <div class="progress-bar-bg">
                <div class="progress-fill" id="u2-progress"></div>
            </div>
            <p><small id="u2-stats">0/0 টাস্ক সম্পন্ন</small></p>
        </div>
    </div>

    <!-- টাস্ক ম্যানেজমেন্ট -->
    <div class="task-section">
        <h3>📚 আজকের স্টাডি গোল যোগ করুন</h3>
        <form class="add-task-form" id="taskForm">
            <input type="text" id="taskInput" placeholder="অধ্যায় বা টপিকের নাম (যেমন: Physics - Vector)" required>
            <select id="userSelect">
                <option value="user1">আমার তালিকায়</option>
                <option value="user2">বন্ধুর তালিকায়</option>
            </select>
            <button type="submit">যোগ করুন</button>
        </form>

        <h3>📋 আজকের টাস্ক লিস্ট</h3>
        <ul class="task-list" id="taskList">
            <!-- টাস্কসমূহ এখানে ডাইনামিকভাবে দেখাবে -->
        </ul>
    </div>
</div>

<script>
    // লোকাল স্টোরেজ ডাটা স্ট্রাকচার (রিয়েলটাইম সিন্কের জন্য Firebase দিয়ে কানেক্ট করা যাবে)
    let studyData = JSON.parse(localStorage.getItem('admissionTrackerData')) || {
        tasks: [],
        u1Streak: 0,
        u2Streak: 0
    };

    const taskForm = document.getElementById('taskForm');
    const taskInput = document.getElementById('taskInput');
    const userSelect = document.getElementById('userSelect');
    const taskList = document.getElementById('taskList');

    function saveData() {
        localStorage.setItem('admissionTrackerData', JSON.stringify(studyData));
        renderUI();
    }

    function addTask(title, assignedTo) {
        studyData.tasks.push({
            id: Date.now(),
            title: title,
            assignedTo: assignedTo,
            completed: false
        });
        saveData();
    }

    function toggleTask(id) {
        studyData.tasks = studyData.tasks.map(task => {
            if(task.id === id) task.completed = !task.completed;
            return task;
        });
        saveData();
    }

    function deleteTask(id) {
        studyData.tasks = studyData.tasks.filter(task => task.id !== id);
        saveData();
    }

    function updateProgress() {
        const u1Tasks = studyData.tasks.filter(t => t.assignedTo === 'user1');
        const u2Tasks = studyData.tasks.filter(t => t.assignedTo === 'user2');

        const u1Done = u1Tasks.filter(t => t.completed).length;
        const u2Done = u2Tasks.filter(t => t.completed).length;

        const u1Percent = u1Tasks.length ? (u1Done / u1Tasks.length) * 100 : 0;
        const u2Percent = u2Tasks.length ? (u2Done / u2Tasks.length) * 100 : 0;

        document.getElementById('u1-progress').style.width = u1Percent + '%';
        document.getElementById('u2-progress').style.width = u2Percent + '%';

        document.getElementById('u1-stats').innerText = `${u1Done}/${u1Tasks.length} টাস্ক সম্পন্ন (${Math.round(u1Percent)}%)`;
        document.getElementById('u2-stats').innerText = `${u2Done}/${u2Tasks.length} টাস্ক সম্পন্ন (${Math.round(u2Percent)}%)`;
    }

    function renderUI() {
        taskList.innerHTML = '';
        studyData.tasks.forEach(task => {
            const li = document.createElement('li');
            li.className = `task-item ${task.completed ? 'completed' : ''}`;
            li.innerHTML = `
                <div>
                    <input type="checkbox" ${task.completed ? 'checked' : ''} onchange="toggleTask(${task.id})">
                    <span>${task.title}</span>
                    <span class="tag">${task.assignedTo === 'user1' ? 'আমি' : 'বন্ধু'}</span>
                </div>
                <button onclick="deleteTask(${task.id})" style="background:#ef4444; color:#fff; padding:4px 8px; font-size:0.8em;">মুছুন</button>
            `;
            taskList.appendChild(li);
        });
        updateProgress();
    }

    taskForm.addEventListener('submit', (e) => {
        e.preventDefault();
        if(taskInput.value.trim() !== '') {
            addTask(taskInput.value.trim(), userSelect.value);
            taskInput.value = '';
        }
    });

    // প্রাথমিক রেন্ডার
    renderUI();
</script>

</body>
</html>
