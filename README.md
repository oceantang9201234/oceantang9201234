<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Eisenhower Matrix</title>

    <!-- iOS Standalone Web App Meta Tags -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Eisenhower">
    <meta name="theme-color" content="#f4f6f9">

    <!-- Inline Web App Manifest -->
    <link rel="manifest" href='data:application/manifest+json,{"name":"Eisenhower Matrix","short_name":"Eisenhower","start_url":".","display":"standalone","background_color":"#f4f6f9","theme_color":"#007aff"}'>

    <!-- App Touch Icon (Minimalist Canvas-Generated Icon) -->
    <link rel="apple-touch-icon" id="apple-icon">

    <style>
        :root {
            --bg-color: #f4f6f9;
            --q1-color: #ffebee; --q1-border: #ef5350;
            --q2-color: #e8f5e9; --q2-border: #66bb6a;
            --q3-color: #fff8e1; --q3-border: #ffee58;
            --q4-color: #f3e5f5; --q4-border: #ab47bc;
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            margin: 0;
            padding: 12px;
            padding-top: env(safe-area-inset-top, 20px); /* Respect iOS Notch / Status Bar */
            padding-bottom: env(safe-area-inset-bottom, 20px);
            user-select: none;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            margin-top: 10px;
        }

        h1 { margin: 0; font-size: 22px; color: #1c1c1e; font-weight: 700; }

        .status-indicator {
            font-size: 11px;
            padding: 4px 10px;
            border-radius: 12px;
            background: #e5e5ea;
            color: #3a3a3c;
            font-weight: 600;
        }

        .toolbar {
            background: white;
            padding: 10px 12px;
            border-radius: 12px;
            box-shadow: 0 1px 4px rgba(0,0,0,0.06);
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
        }

        .filter-group { display: flex; align-items: center; width: 100%; }

        select, input {
            padding: 12px;
            border: 1px solid #d1d1d6;
            border-radius: 10px;
            font-size: 15px;
            width: 100%;
            background-color: #fff;
            -webkit-appearance: none;
        }

        .add-btn {
            background-color: #007aff;
            color: white;
            border: none;
            border-radius: 10px;
            padding: 12px 16px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            white-space: nowrap;
        }

        .matrix {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
        }

        @media (min-width: 768px) {
            .matrix {
                grid-template-columns: 1fr 1fr;
                grid-template-rows: 1fr 1fr;
                height: calc(100vh - 160px);
            }
        }

        .quadrant {
            background: white;
            border-radius: 12px;
            padding: 12px;
            border-top: 5px solid;
            display: flex;
            flex-direction: column;
            box-shadow: 0 2px 5px rgba(0,0,0,0.03);
            min-height: 160px;
        }

        .q1 { border-color: var(--q1-border); background: var(--q1-color); }
        .q2 { border-color: var(--q2-border); background: var(--q2-color); }
        .q3 { border-color: var(--q3-border); background: var(--q3-color); }
        .q4 { border-color: var(--q4-border); background: var(--q4-color); }

        .quadrant h2 {
            margin: 0 0 8px 0;
            font-size: 13px;
            text-transform: uppercase;
            color: #48484a;
            letter-spacing: 0.5px;
        }

        .task-list {
            flex-grow: 1;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .task-card {
            background: white;
            padding: 12px;
            border-radius: 10px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .task-header {
            font-size: 15px;
            font-weight: 600;
            color: #1c1c1e;
        }

        .badges { display: flex; gap: 4px; flex-wrap: wrap; }

        .badge {
            font-size: 10px;
            padding: 3px 8px;
            border-radius: 10px;
            color: white;
            font-weight: 600;
        }

        .badge-project { background-color: #34c759; }
        .badge-tag { background-color: #8e8e93; }

        /* Modal Overlay */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.4);
            align-items: center;
            justify-content: center;
            padding: 16px;
            z-index: 1000;
        }

        .modal-content {
            background: white;
            padding: 20px;
            border-radius: 16px;
            width: 100%;
            max-width: 400px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.12);
        }

        .modal-actions {
            display: flex;
            justify-content: space-between;
            gap: 8px;
            margin-top: 8px;
        }

        .btn-cancel { background: #e5e5ea; color: #000; }
        .btn-delete { background: #ff3b30; color: #fff; }
    </style>
</head>
<body>

    <header>
        <h1>Eisenhower</h1>
        <span id="syncStatus" class="status-indicator">Connecting...</span>
    </header>

    <div class="toolbar">
        <div class="filter-group">
            <select id="projectFilter">
                <option value="ALL">All Projects</option>
            </select>
        </div>
        <button class="add-btn" onclick="openModal()">+ Add</button>
    </div>

    <div class="matrix">
        <div class="quadrant q1" id="drop-q1">
            <h2>DO FIRST <small>(Urgent & Important)</small></h2>
            <div class="task-list" id="q1"></div>
        </div>
        <div class="quadrant q2" id="drop-q2">
            <h2>SCHEDULE <small>(Important, Not Urgent)</small></h2>
            <div class="task-list" id="q2"></div>
        </div>
        <div class="quadrant q3" id="drop-q3">
            <h2>DELEGATE <small>(Urgent, Not Important)</small></h2>
            <div class="task-list" id="q3"></div>
        </div>
        <div class="quadrant q4" id="drop-q4">
            <h2>ELIMINATE <small>(Not Urgent & Important)</small></h2>
            <div class="task-list" id="q4"></div>
        </div>
    </div>

    <!-- Edit/Add Modal -->
    <div class="modal" id="taskModal">
        <div class="modal-content">
            <h3 id="modalTitle" style="margin:0;">Add Task</h3>
            <input type="hidden" id="editTaskId">
            
            <input type="text" id="taskInput" placeholder="Task Name..." required>
            <input type="text" id="projectInput" placeholder="Project (e.g. Work)">
            <input type="text" id="tagInput" placeholder="Tags (comma separated)">
            
            <select id="quadrantInput">
                <option value="q1">Q1: Do First (Urgent & Important)</option>
                <option value="q2">Q2: Schedule (Important, Not Urgent)</option>
                <option value="q3">Q3: Delegate (Urgent, Not Important)</option>
                <option value="q4">Q4: Eliminate (Not Urgent & Important)</option>
            </select>

            <div class="modal-actions">
                <button class="add-btn btn-cancel" onclick="closeModal()">Cancel</button>
                <button class="add-btn btn-delete" id="deleteBtn" style="display:none;" onclick="handleDelete()">Delete</button>
                <button class="add-btn" onclick="handleSave()">Save</button>
            </div>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
        import { 
            getFirestore, 
            collection, 
            addDoc, 
            deleteDoc, 
            doc, 
            updateDoc, 
            onSnapshot 
        } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

        // REPLACE THIS WITH YOUR FIREBASE CONFIGURATION
        const firebaseConfig = {
            apiKey: "YOUR_API_KEY",
            authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT_ID.appspot.com",
            messagingSenderId: "YOUR_SENDER_ID",
            appId: "YOUR_APP_ID"
        };

        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);
        const tasksCollection = collection(db, "eisenhower_tasks");

        let tasks = [];

        // Real-Time Listener
        onSnapshot(tasksCollection, (snapshot) => {
            tasks = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            document.getElementById('syncStatus').innerText = 'Synced';
            document.getElementById('syncStatus').style.background = '#d1e7dd';
            updateProjectFilterOptions();
            renderTasks();
        }, (error) => {
            document.getElementById('syncStatus').innerText = 'Offline';
            document.getElementById('syncStatus').style.background = '#f8d7da';
        });

        window.openModal = function(taskId = null) {
            const modal = document.getElementById('taskModal');
            modal.style.display = 'flex';

            if (taskId) {
                const task = tasks.find(t => t.id === taskId);
                document.getElementById('modalTitle').innerText = 'Edit Task';
                document.getElementById('editTaskId').value = task.id;
                document.getElementById('taskInput').value = task.title;
                document.getElementById('projectInput').value = task.project || '';
                document.getElementById('tagInput').value = task.tags ? task.tags.join(', ') : '';
                document.getElementById('quadrantInput').value = task.quadrant;
                document.getElementById('deleteBtn').style.display = 'block';
            } else {
                document.getElementById('modalTitle').innerText = 'Add Task';
                document.getElementById('editTaskId').value = '';
                document.getElementById('taskInput').value = '';
                document.getElementById('projectInput').value = '';
                document.getElementById('tagInput').value = '';
                document.getElementById('deleteBtn').style.display = 'none';
            }
        };

        window.closeModal = function() {
            document.getElementById('taskModal').style.display = 'none';
        };

        window.handleSave = async function() {
            const taskId = document.getElementById('editTaskId').value;
            const title = document.getElementById('taskInput').value.trim();
            const project = document.getElementById('projectInput').value.trim() || 'General';
            const tags = document.getElementById('tagInput').value.split(',').map(t => t.trim()).filter(t => t);
            const quadrant = document.getElementById('quadrantInput').value;

            if (!title) return alert('Task title is required!');

            if (taskId) {
                await updateDoc(doc(db, "eisenhower_tasks", taskId), { title, project, tags, quadrant });
            } else {
                await addDoc(tasksCollection, { title, project, tags, quadrant });
            }

            closeModal();
        };

        window.handleDelete = async function() {
            const taskId = document.getElementById('editTaskId').value;
            if (taskId && confirm("Delete this task?")) {
                await deleteDoc(doc(db, "eisenhower_tasks", taskId));
                closeModal();
            }
        };

        function updateProjectFilterOptions() {
            const filterSelect = document.getElementById('projectFilter');
            const currentFilter = filterSelect.value;
            const projects = ['ALL', ...new Set(tasks.map(t => t.project))];
            
            filterSelect.innerHTML = projects.map(p => 
                `<option value="${p}" ${p === currentFilter ? 'selected' : ''}>Project: ${p}</option>`
            ).join('');
        }

        function renderTasks() {
            const selectedProject = document.getElementById('projectFilter').value;
            ['q1', 'q2', 'q3', 'q4'].forEach(q => document.getElementById(q).innerHTML = '');

            tasks.forEach(task => {
                if (selectedProject !== 'ALL' && task.project !== selectedProject) return;

                const card = document.createElement('div');
                card.className = 'task-card';
                card.onclick = () => openModal(task.id);

                card.innerHTML = `
                    <div class="task-header">${task.title}</div>
                    <div class="badges">
                        <span class="badge badge-project">${task.project}</span>
                        ${task.tags ? task.tags.map(tag => `<span class="badge badge-tag">#${tag}</span>`).join('') : ''}
                    </div>
                `;

                document.getElementById(task.quadrant).appendChild(card);
            });
        }

        // Dynamically Generate iOS App Icon
        (function generateIcon() {
            const canvas = document.createElement('canvas');
            canvas.width = 180; canvas.height = 180;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#007aff';
            ctx.fillRect(0,0,180,180);
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(30, 30, 55, 55);
            ctx.fillRect(95, 30, 55, 55);
            ctx.fillRect(30, 95, 55, 55);
            ctx.fillRect(95, 95, 55, 55);
            document.getElementById('apple-icon').href = canvas.toDataURL();
        })();

        document.getElementById('projectFilter').addEventListener('change', renderTasks);
    </script>
</body>
</html>
