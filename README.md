<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NPC Elementary Division Portal</title>
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.23/jspdf.plugin.autotable.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>

    <style>
        :root {
            --npc-blue: #2c3e50; --npc-dark-blue: #1d2a36; --npc-gold: #f39c12;
            --light-gray: #ecf0f1; --dark-text: #34495e; --light-text: #ffffff;
            --border-color: #bdc3c7; --danger-red: #e74c3c;
        }
        body { margin: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; background-color: var(--light-gray); color: var(--dark-text); }
        .app-container { display: flex; }
        .sidebar { width: 260px; background-color: var(--npc-blue); color: var(--light-text); min-height: 100vh; padding: 20px; box-sizing: border-box; display: flex; flex-direction: column; }
        .sidebar-header { text-align: center; margin-bottom: 30px; }
        .sidebar-header .logo { width: 90px; height: 90px; margin: 0 auto 15px auto; border-radius: 10px; }
        .sidebar-header h2 { color: var(--npc-gold); margin: 0; font-size: 1.1em; }
        .sidebar-header p { margin: 5px 0 0 0; font-size: 0.8em; opacity: 0.8; }
        .nav-links { list-style: none; padding: 0; margin: 0; flex-grow: 1; }
        .nav-links a { display: block; color: var(--light-text); text-decoration: none; padding: 15px; border-radius: 8px; margin-bottom: 10px; transition: background-color 0.3s; }
        .nav-links a:hover, .nav-links a.active { background-color: var(--npc-dark-blue); }
        .logout-button { background: var(--npc-gold); color: var(--npc-blue); border: none; padding: 15px; width: 100%; border-radius: 8px; cursor: pointer; font-size: 16px; font-weight: bold; }
        .main-content { flex-grow: 1; padding: 30px; max-height: 100vh; overflow-y: auto; }
        .page { display: none; } .page.active { display: block; }
        h1, h3 { border-bottom: 2px solid var(--npc-blue); padding-bottom: 10px; color: var(--npc-blue); }
        #login-page { display: flex; justify-content: center; align-items: center; height: 100vh; background-color: var(--npc-blue); }
        .login-box { background: white; padding: 40px; border-radius: 12px; box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1); width: 350px; text-align: center; }
        .login-box .logo { width: 80px; margin: 0 auto 20px auto; }
        .login-box h2 { margin-bottom: 20px; color: var(--npc-blue); }
        .login-box input { width: 100%; padding: 12px; margin-bottom: 15px; border: 1px solid var(--border-color); border-radius: 8px; box-sizing: border-box; }
        .login-box button { width: 100%; padding: 12px; background-color: var(--npc-blue); color: white; border: none; border-radius: 8px; cursor: pointer; font-size: 16px; }
        #login-error { color: red; margin-top: 10px; font-size: 0.9em; display: none; }
        .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.05); margin-bottom: 20px; }
        button { background-color: var(--npc-blue); color: white; border: none; padding: 10px 15px; border-radius: 8px; cursor: pointer; font-size: 14px; transition: background-color 0.3s; }
        button:hover { opacity: 0.9; }
        .print-button { background-color: #27ae60; } .action-button { background-color: var(--npc-gold); color: var(--npc-dark-blue); } .remove-button { background-color: var(--danger-red); }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { padding: 12px; text-align: left; border-bottom: 1px solid var(--border-color); }
        th { background-color: var(--light-gray); font-weight: bold; }
        .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .form-group { display: flex; flex-direction: column; }
        .form-group.full-width { grid-column: 1 / -1; }
        .form-group label { margin-bottom: 8px; font-weight: bold; }
        .form-group input, .form-group select, .form-group textarea { padding: 10px; border: 1px solid var(--border-color); border-radius: 8px; font-size: 14px; }
        .form-group input[readonly] { background-color: var(--light-gray); cursor: not-allowed; }
        .form-group textarea { min-height: 100px; resize: vertical; }
        .pdf-options { background-color: var(--light-gray); padding: 15px; border-radius: 8px; margin-top: 20px; }
        .hidden { display: none !important; }
        .instructions { font-size: 0.9em; background-color: #eaf5ff; padding: 15px; border-left: 4px solid #3498db; margin-bottom: 15px; border-radius: 4px; }
        .instructions code { background-color: #d6eaf8; padding: 2px 5px; border-radius: 3px; font-family: monospace; }
        input[type="file"] { border: 1px solid var(--border-color); padding: 8px; border-radius: 8px; }
    </style>
</head>
<body>
    <div id="login-page">
        <div class="login-box">
            <img id="login-logo" class="logo" alt="NPC Logo">
            <h2>NPC Elementary Portal</h2>
            <input type="text" id="username" placeholder="Username">
            <input type="password" id="password" placeholder="Password">
            <button id="login-button">Log In</button>
            <p id="login-error">Invalid username or password.</p>
        </div>
    </div>

    <div id="app" class="app-container hidden">
        <nav class="sidebar">
            <div class="sidebar-header">
                <img id="sidebar-logo" class="logo" alt="NPC Logo">
                <h2>Elementary Division</h2>
                <p>Academic Year 2025-2026</p>
            </div>
            <ul class="nav-links"></ul>
            <button class="logout-button">Logout</button>
        </nav>

        <main class="main-content">
            <div id="page-comm-log" class="page">
                <h1>Communication Log</h1>
                <div class="card">
                    <h3>New Communication Log Entry</h3>
                    <form id="comm-log-form" class="form-grid">
                        <div class="form-group">
                            <label for="comm-grade-filter">Filter by Grade:</label>
                            <select id="comm-grade-filter"></select>
                        </div>
                        <div class="form-group">
                            <label for="comm-student-select">Student Name:</label>
                            <select name="studentId" id="comm-student-select" required></select>
                        </div>
                        <div class="form-group">
                            <label for="comm-initiated-by">Contact Initiated By:</label>
                            <select name="initiatedBy" id="comm-initiated-by">
                                <option>Parents contacted us</option>
                                <option>School called</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="comm-received-via">Message Received Via:</label>
                            <select name="receivedVia" id="comm-received-via">
                                <option>Call</option>
                                <option>Email</option>
                                <option>Message</option>
                                <option>In-person</option>
                                <option value="other">Other</option>
                            </select>
                        </div>
                        <div class="form-group hidden" id="comm-received-via-other-group">
                            <label for="comm-received-via-other">Please Specify:</label>
                            <input type="text" name="receivedViaOther" id="comm-received-via-other">
                        </div>
                        <div class="form-group"><label>Date:</label><input type="date" name="date" required></div>
                        <div class="form-group">
                            <label for="comm-log-topic">Topic:</label>
                            <select name="topic" id="comm-log-topic">
                                <option value="general">General Inquiry</option>
                                <option value="academic">Academic</option>
                                <option value="non-academic">Non-Academic</option>
                                <option value="medical">Medical</option>
                                <option value="incident">Incident</option>
                            </select>
                        </div>
                        <div class="form-group hidden" id="comm-academic-subject-group">
                            <label for="comm-academic-subject">Subject:</label>
                            <select name="subject" id="comm-academic-subject">
                                <option>Arabic</option><option>English</option><option>Math</option>
                                <option>Science</option><option>French</option><option>Social Studies</option>
                                <option>PE</option><option>Art</option><option>Drama</option>
                                <option>Protect Ed</option><option>Music</option>
                            </select>
                        </div>
                        <div class="form-group full-width"><label>Details of Communication:</label><textarea name="details"></textarea></div>
                        <div class="form-group"><input type="checkbox" name="followUpNeeded" style="width: auto; margin-right: 10px;"><label>Follow-up Needed?</label></div>
                        <div class="form-group full-width"><button type="submit">Save Log</button></div>
                    </form>
                </div>
            </div>
            
            <div id="page-meetings" class="page">
                <h1>Meeting Minutes</h1>
                <div class="card">
                    <h3>New Meeting Minute Entry</h3>
                    <form id="meeting-form" class="form-grid">
                        <div class="form-group">
                            <label for="meeting-grade-filter">Filter by Grade:</label>
                            <select id="meeting-grade-filter"></select>
                        </div>
                        <div class="form-group">
                            <label for="meeting-student-select">Student Name:</label>
                            <select name="studentId" id="meeting-student-select" required></select>
                        </div>
                        <div class="form-group">
                            <label>Grade & Section:</label>
                            <input type="text" id="meeting-grade-section" name="gradeSection" readonly>
                        </div>
                        <div class="form-group">
                            <label for="meeting-called-by">Meeting Called By:</label>
                            <select name="calledBy" id="meeting-called-by">
                                <option>School</option>
                                <option>Parents</option>
                            </select>
                        </div>
                        <div class="form-group"><label>Date of Meeting:</label><input type="date" name="date" required></div>
                        <div class="form-group"><label>Meeting Type:</label><select name="type"><option>Academic</option><option>Non-Academic</option><option>Follow-up</option></select></div>
                        <div class="form-group full-width"><label>Notes:</label><textarea name="notes"></textarea></div>
                        <div class="form-group full-width"><label>To-Do for School:</label><textarea name="schoolTodo"></textarea></div>
                        <div class="form-group full-width"><label>To-Do for Parent:</label><textarea name="parentTodo"></textarea></div>
                        <div class="form-group"><input type="checkbox" name="followUpNeeded" style="width: auto; margin-right: 10px;"><label>Follow-up Needed?</label></div>
                        <div class="form-group full-width"><button type="submit">Save Meeting Minute</button></div>
                    </form>
                </div>
            </div>

            <div id="page-pending" class="page">
                <h1>Pending Follow-up Tasks</h1>
                <div class="card"><table id="pending-tasks-table">
                    <thead><tr><th>Date</th><th>Student</th><th>Type</th><th>Source</th><th>Action</th></tr></thead>
                    <tbody></tbody>
                </table></div>
            </div>
            
            <div id="page-students" class="page">
                <h1>Manage Students</h1>
                <div class="card">
                    <h3>Import Students from Excel File</h3>
                    <div class="instructions">
                        <p>Create an Excel file (.xlsx) with columns for <b>ID</b>, <b>Name</b>, and <b>Grade</b> (in that order). Do not include a header row.</p>
                    </div>
                    <input type="file" id="excel-file-input" accept=".xlsx, .xls">
                </div>
                <div class="card">
                    <h3>Add New Student Manually</h3>
                    <form id="add-student-form" class="form-grid">
                        <div class="form-group"><label>Full Name:</label><input type="text" name="name" required></div>
                        <div class="form-group"><label>Grade & Section:</label><input type="text" name="grade" required></div>
                        <div class="form-group full-width"><button type="submit">Add Student</button></div>
                    </form>
                </div>
                <div class="card">
                    <h3>Current Student List</h3>
                    <table id="student-list-table">
                        <thead><tr><th>ID</th><th>Name</th><th>Grade</th><th>Actions</th></tr></thead>
                        <tbody></tbody>
                    </table>
                </div>
            </div>
            
            <div id="page-student-profile" class="page">
                <h1>Student Profile</h1>
                <div class="card">
                    <h3>All Records for <span id="profile-student-name-span"></span></h3>
                    <div id="student-records-container"></div>
                    <div class="pdf-options">
                        <h3>Download Reports</h3>
                        <p>Select signature options and click the button to generate a PDF.</p>
                        <input type="checkbox" id="pdf-hod-sig" checked> <label>Head of Division Signature</label><br>
                        <input type="checkbox" id="pdf-parent-sig"> <label>Parent Signature</label><br><br>
                        <button class="print-button" id="pdf-all-logs-btn">Download Student Record as PDF</button>
                    </div>
                </div>
            </div>
            
            <div id="page-dashboard" class="page">
                 <h1 id="dashboard-title">Dashboard</h1>
                 <div class="card">
                    <h3>Recent Communication Logs</h3>
                    <table id="dashboard-comm-log-table">
                        <thead><tr><th>Date</th><th>Student</th><th>Topic</th><th>Added By</th></tr></thead><tbody></tbody>
                    </table>
                 </div>
            </div>
        </main>
    </div>

    <script>
        (function() {
            // --- App State, DB, and Logo ---
            let currentUser = null;
            let db = {};
            const logoBase64 = "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAYEBQYFBAYGBQYHBwYIChAKCgkJChQODwwQFxQYGBcUFhYaHSUfGhsjHBYWICwgIyYnKSopGR8tMC0oMCUoKSj/2wBDAQcHBwoIChMKChMoGhYaKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCj/wgARCAA+AEADASIAAhEBAxEB/8QAGwABAQEBAQEBAQAAAAAAAAAAAAQDBQYBAgf/xAAUAQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIQAxAAAAH7gAAAAAAAAAPM9F50h1Q813nXAtdQAAAAAAAAA//EABsQAQACAwEBAAAAAAAAAAAAAAADBQECBAYR/9oACAEBAAEFAvZOaRmoeS84zWNN1uujNozT9n//xAAUEQEAAAAAAAAAAAAAAAAAAABg/9oACAEDAQE/Bb//xAAUEQEAAAAAAAAAAAAAAAAAAABg/9oACAECAQE/Bb//xAAlEAACAQMCBQUAAAAAAAAAAAABAgMEEQUAEhMhIjFBUXGBwdH/2gAIAQEABj8C7pXU9JG01RKEjUZYnwF3rftNUvRStHTQ9xGuGb1a/wBFrw9xS1kQmpZVkQ8MpBBuCCCCLEHgixB8j//EABsQAQEBAAMBAQEAAAAAAAAAAAERACExQVFh/9oACAEBAAE/Ie/4gQ5wIMw1PrAGBo2vOFq+sCCMBow+cNsbXnB2+sCCMBow+cNsG15w1frAgjAaMPnDbBteUNX6wIIwGjD5w2wsu+sAYGja84Wr6wIIwGjD5w2wLMCbA/CeUZgQbD+E8r//aAAwDAQACAAMAAAAQ/wD/xAAVEQEBAAAAAAAAAAAAAAAAAAAAYP/aAAgBAwEBPxB//8QAFBEBAAAAAAAAAAAAAAAAAAAAYP/aAAgBAgEBPxB//8QAHRABAQACAgMBAAAAAAAAAAAAAREAITFBYVFxkf/aAAgBAQABPxDwjwCBIw0ePGGDBte8Hb6wIIwGjD5w2xtesHY+sCCMBow+cNsG15w1frAgjAaMPnDbBteUNX6wIIwGjD5w2wsu+sAYGja84Wr6wIIwGjD5w2wLMD4CBMQIZgTwE8r//2Q==";
            
            const initDB = () => {
                const defaultDB = {
                    users: { head: { password: 'admin', role: 'head' }, nurse: { password: 'nurse', role: 'nurse' }, receptionist: { password: '123', role: 'receptionist' }},
                    students: [ { id: 101, name: 'Alex Johnson', grade: 'Grade 4A' }, { id: 102, name: 'Maria Garcia', grade: 'Grade 5B' } ],
                    commLogs: [], meetingMinutes: []
                };
                db = JSON.parse(localStorage.getItem('npcPortalDB')) || defaultDB;
                saveDB();
            };
            const saveDB = () => localStorage.setItem('npcPortalDB', JSON.stringify(db));

            // --- Core App Logic: Navigation, Login/Logout ---
            const showPage = (pageId) => {
                document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
                const targetPage = document.getElementById(pageId);
                if (targetPage) {
                    targetPage.classList.add('active');
                    document.querySelectorAll('.nav-links a').forEach(link => {
                        link.classList.remove('active');
                        if (link.dataset.page === pageId) link.classList.add('active');
                    });
                    if (pageId === 'page-comm-log') {
                        setupStudentFilters('comm-grade-filter', 'comm-student-select');
                    } else if (pageId === 'page-meetings') {
                        setupStudentFilters('meeting-grade-filter', 'meeting-student-select', 'meeting-grade-section');
                    }
                }
            };

            const setupNavLinks = (role) => {
                const navLinksContainer = document.querySelector('.nav-links');
                navLinksContainer.innerHTML = '';
                const links = {
                    head: [{ label: 'Pending Tasks', page: 'page-pending' }, { label: 'Manage Students', page: 'page-students' }, { label: 'Meeting Minutes', page: 'page-meetings' }, { label: 'Communication Log', page: 'page-comm-log' }],
                    nurse: [{ label: 'Dashboard', page: 'page-dashboard' }, { label: 'Communication Log', page: 'page-comm-log' }],
                    receptionist: [{ label: 'Dashboard', page: 'page-dashboard' }, { label: 'Communication Log', page: 'page-comm-log' }]
                };
                links[role].forEach(link => {
                    const a = document.createElement('a'); a.href = '#'; a.textContent = link.label; a.dataset.page = link.page;
                    a.onclick = e => { e.preventDefault(); showPage(link.page); };
                    navLinksContainer.appendChild(a);
                });
            };

            const login = () => {
                const username = document.getElementById('username').value.toLowerCase();
                const user = db.users[username];
                if (user && user.password === document.getElementById('password').value) {
                    currentUser = { username, ...user };
                    document.getElementById('login-page').classList.add('hidden'); document.getElementById('app').classList.remove('hidden');
                    setupNavLinks(currentUser.role);
                    showPage(currentUser.role === 'head' ? 'page-pending' : 'page-dashboard');
                    renderAll();
                } else { document.getElementById('login-error').style.display = 'block'; }
            };
            
            const logout = () => {
                currentUser = null;
                document.getElementById('app').classList.add('hidden'); document.getElementById('login-page').classList.remove('hidden');
                document.getElementById('username').value = ''; document.getElementById('password').value = '';
            };

            const setupStudentFilters = (gradeFilterId, studentSelectId, gradeSectionId = null) => {
                const gradeFilter = document.getElementById(gradeFilterId);
                const studentSelect = document.getElementById(studentSelectId);
                const gradeSectionInput = gradeSectionId ? document.getElementById(gradeSectionId) : null;
                const grades = ['All Grades', ...new Set(db.students.map(s => s.grade))];
                gradeFilter.innerHTML = grades.map(g => `<option value="${g}">${g}</option>`).join('');
                const populateStudents = (selectedGrade) => {
                    studentSelect.innerHTML = '<option value="">-- Select a Student --</option>';
                    const filteredStudents = (selectedGrade === 'All Grades') ? db.students : db.students.filter(s => s.grade === selectedGrade);
                    studentSelect.innerHTML += filteredStudents.map(s => `<option value="${s.id}">${s.name}</option>`).join('');
                    if (gradeSectionInput) gradeSectionInput.value = '';
                };
                gradeFilter.onchange = () => populateStudents(gradeFilter.value);
                studentSelect.onchange = () => {
                    if (gradeSectionInput) {
                        const student = db.students.find(s => s.id == studentSelect.value);
                        gradeSectionInput.value = student ? student.grade : '';
                    }
                };
                populateStudents('All Grades');
            };

            const renderAll = () => {
                if (!currentUser) return;
                if (currentUser.role === 'head') { renderStudentList(); renderPendingTasks(); }
                if (currentUser.role === 'nurse' || currentUser.role === 'receptionist') { renderDashboardLogs(); }
            };

            const renderStudentList = () => {
                const tableBody = document.querySelector('#student-list-table tbody');
                tableBody.innerHTML = '';
                db.students.forEach(s => {
                    const row = document.createElement('tr');
                    row.innerHTML = `<td>${s.id}</td><td>${s.name}</td><td>${s.grade}</td><td><button class="action-button" data-studentid="${s.id}">View</button> <button class="remove-button" data-studentid="${s.id}">Remove</button></td>`;
                    tableBody.appendChild(row);
                });
            };
            
            const renderStudentProfile = (studentId) => {
                const student = db.students.find(s => s.id == studentId);
                if (!student) return;
                document.getElementById('profile-student-name-span').textContent = student.name;
                const container = document.getElementById('student-records-container');
                container.innerHTML = ''; 
                container.dataset.studentid = studentId; 
                const meetings = db.meetingMinutes.filter(m => m.studentId == studentId);
                const comms = db.commLogs.filter(c => c.studentId == studentId);
                let html = '';
                if (meetings.length > 0) { html += `<h4>Meeting Minutes</h4>` + meetings.map(m => `<div class="card"><b>Date: ${m.date}</b><p>${m.notes}</p></div>`).join(''); }
                if (comms.length > 0) { html += `<h4>Communication Logs</h4>` + comms.map(c => `<div class="card"><b>Date: ${c.date}</b><p><b>Topic:</b> ${c.topic}</p><p>${c.details}</p></div>`).join('');}
                container.innerHTML = (html === '') ? '<p>No records found for this student.</p>' : html;
                showPage('page-student-profile');
            };

            const renderPendingTasks = () => {
                const tableBody = document.querySelector('#pending-tasks-table tbody');
                tableBody.innerHTML = '';
                const tasks = [...db.meetingMinutes.filter(m => m.status === 'pending'), ...db.commLogs.filter(c => c.status === 'pending')].sort((a,b) => new Date(b.date) - new Date(a.date));
                if (tasks.length === 0) { tableBody.innerHTML = '<tr><td colspan="5" style="text-align:center;">No pending tasks!</td></tr>'; return; }
                tasks.forEach(task => {
                    const student = db.students.find(s => s.id == task.studentId);
                    const source = task.hasOwnProperty('schoolTodo') ? 'Meeting' : 'Comm. Log';
                    const row = document.createElement('tr');
                    row.innerHTML = `<td>${task.date}</td><td>${student ? student.name : 'N/A'}</td><td>${task.type || task.topic}</td><td>${source}</td><td><button class="action-button" data-id="${task.id}" data-source="${source}">Resolve</button></td>`;
                    tableBody.appendChild(row);
                });
            };

            const renderDashboardLogs = () => {
                const tableBody = document.querySelector('#dashboard-comm-log-table tbody');
                document.getElementById('dashboard-title').textContent = `${currentUser.role.charAt(0).toUpperCase() + currentUser.role.slice(1)} Dashboard`;
                tableBody.innerHTML = '';
                db.commLogs.slice(-10).reverse().forEach(log => {
                    const student = db.students.find(s => s.id == log.studentId);
                    const row = document.createElement('tr');
                    row.innerHTML = `<td>${log.date}</td><td>${student ? student.name : 'N/A'}</td><td>${log.topic}</td><td>${log.author}</td>`;
                    tableBody.appendChild(row);
                });
            };

            const handleFormSubmit = (form, dbKey, extraData = {}) => {
                const formData = new FormData(form); 
                const entry = Object.fromEntries(formData.entries());
                const student = db.students.find(s => s.id == entry.studentId);
                if (!student) { alert("Error: Please select a valid student."); return; }
                entry.studentName = student.name;
                entry.gradeSection = student.grade;
                entry.id = Date.now(); 
                Object.assign(entry, extraData);
                entry.status = formData.get('followUpNeeded') ? 'pending' : 'closed';
                db[dbKey].push(entry); 
                saveDB(); 
                alert('Entry saved successfully!'); 
                form.reset(); 
                renderAll();
                if (dbKey === 'commLogs') {
                    setupStudentFilters('comm-grade-filter', 'comm-student-select');
                    document.getElementById('comm-academic-subject-group').classList.add('hidden');
                    document.getElementById('comm-received-via-other-group').classList.add('hidden');
                } else if (dbKey === 'meetingMinutes') {
                    setupStudentFilters('meeting-grade-filter', 'meeting-student-select', 'meeting-grade-section');
                }
            };
            
            // --- PDF Generation with jsPDF-AutoTable ---
            const generatePdfWithTable = () => {
                const { jsPDF } = window.jspdf;
                const studentId = document.getElementById('student-records-container').dataset.studentid;
                const student = db.students.find(s => s.id == studentId);
                if (!student) { alert("Could not find student data."); return; }

                const addHodSig = document.getElementById('pdf-hod-sig').checked;
                const addParentSig = document.getElementById('pdf-parent-sig').checked;
                const doc = new jsPDF('p', 'mm', 'a4');
                const margin = 15;
                const pageWidth = doc.internal.pageSize.getWidth();
                
                doc.addImage(logoBase64, 'JPEG', margin, margin, 20, 20);
                doc.setFontSize(12).setFont(undefined, 'bold');
                doc.text("Elementary Division", pageWidth / 2, margin + 10, { align: 'center' });
                doc.setFontSize(10).setFont(undefined, 'normal');
                doc.text("Academic Year 2025-2026", pageWidth / 2, margin + 16, { align: 'center' });
                doc.setFontSize(14).setFont(undefined, 'bold');
                doc.text("Student Record", pageWidth / 2, margin + 30, { align: 'center' });
                doc.setFontSize(11).setFont(undefined, 'normal');
                doc.text(`Student: ${student.name}`, margin, margin + 38);
                doc.text(`Grade: ${student.grade}`, margin, margin + 44);

                const meetings = db.meetingMinutes.filter(m => m.studentId == studentId);
                const comms = db.commLogs.filter(c => c.studentId == studentId);
                const records = [...meetings, ...comms].sort((a,b) => new Date(a.date) - new Date(b.date));
                
                const tableBody = records.map(r => {
                    const type = r.notes ? `Meeting: ${r.type}` : `Log: ${r.topic}`;
                    const details = r.notes || r.details;
                    const resolution = r.resolution || 'N/A';
                    const resolutionDate = r.resolutionDate || 'N/A';
                    return [r.date, type, details, resolution, resolutionDate];
                });

                doc.autoTable({
                    head: [['Date Created', 'Type', 'Details', 'Resolution', 'Date Resolved']],
                    body: tableBody,
                    startY: margin + 50,
                    theme: 'grid',
                    headStyles: { fillColor: [44, 62, 80] },
                    columnStyles: { 2: { cellWidth: 60 }, 3: { cellWidth: 40 } }
                });
                
                const finalY = doc.lastAutoTable.finalY || margin + 60;
                let footerY = finalY + 20;
                if (footerY > doc.internal.pageSize.getHeight() - 30) {
                     doc.addPage();
                     footerY = margin;
                }

                if (addHodSig && addParentSig) {
                    doc.text('Head of Division', margin, footerY);
                    doc.line(margin, footerY + 2, margin + 60, footerY + 2);
                    doc.text('Parent Signature', pageWidth - margin - 60, footerY);
                    doc.line(pageWidth - margin - 60, footerY + 2, pageWidth - margin, footerY + 2);
                } else if (addHodSig) {
                    doc.text('Head of Division', margin, footerY);
                    doc.line(margin, footerY + 2, margin + 60, footerY + 2);
                }

                doc.save(`${student.name}_Record.pdf`);
            };
            
            // --- Event Listeners Setup ---
            document.addEventListener('DOMContentLoaded', () => {
                initDB();
                document.getElementById('login-logo').src = logoBase64;
                document.getElementById('sidebar-logo').src = logoBase64;

                document.getElementById('login-button').onclick = login;
                document.querySelector('.logout-button').onclick = logout;

                document.getElementById('add-student-form').addEventListener('submit', e => {
                    e.preventDefault(); const formData = new FormData(e.target); const newStudent = Object.fromEntries(formData.entries());
                    newStudent.id = Date.now(); db.students.push(newStudent); saveDB();
                    alert(`Student "${newStudent.name}" added.`); e.target.reset(); renderStudentList();
                });

                document.getElementById('excel-file-input').addEventListener('change', (e) => {
                    const file = e.target.files[0]; if (!file) return;
                    const reader = new FileReader();
                    reader.onload = (event) => {
                        const data = new Uint8Array(event.target.result);
                        const workbook = XLSX.read(data, { type: 'array' });
                        const firstSheet = workbook.Sheets[workbook.SheetNames[0]];
                        const studentsData = XLSX.utils.sheet_to_json(firstSheet, { header: ['id', 'name', 'grade'] });
                        let addedCount = 0;
                        studentsData.forEach(student => {
                            if (student.id && student.name && student.grade && !db.students.find(s => s.id == student.id)) {
                                db.students.push({ id: Number(student.id), name: String(student.name), grade: String(student.grade) });
                                addedCount++;
                            }
                        });
                        saveDB();
                        alert(`${addedCount} new students were successfully imported.`);
                        e.target.value = ''; renderStudentList();
                    };
                    reader.readAsArrayBuffer(file);
                });

                document.getElementById('student-list-table').addEventListener('click', e => {
                    const studentId = Number(e.target.dataset.studentid); if (!studentId) return;
                    if (e.target.classList.contains('action-button')) { renderStudentProfile(studentId); }
                    else if (e.target.classList.contains('remove-button')) {
                        const student = db.students.find(s => s.id === studentId);
                        if (confirm(`Remove ${student.name}?`)) { db.students = db.students.filter(s => s.id !== studentId); saveDB(); alert(`${student.name} removed.`); renderStudentList(); }
                    }
                });
                
                document.getElementById('pending-tasks-table').addEventListener('click', e => {
                    if (e.target.classList.contains('action-button')) {
                        const id = parseInt(e.target.dataset.id); const source = e.target.dataset.source;
                        const resolution = prompt("Resolution notes:");
                        if (resolution) {
                            const key = source === 'Meeting' ? 'meetingMinutes' : 'commLogs';
                            const task = db[key].find(item => item.id === id);
                            if (task) { 
                                task.status = 'closed';
                                task.resolution = resolution;
                                task.resolutionDate = new Date().toISOString().split('T')[0];
                                saveDB(); 
                                alert('Task resolved.'); 
                                renderPendingTasks(); 
                            }
                        }
                    }
                });

                document.getElementById('comm-log-topic').addEventListener('change', (e) => {
                    const subjectGroup = document.getElementById('comm-academic-subject-group');
                    subjectGroup.classList.toggle('hidden', e.target.value !== 'academic');
                });
                
                document.getElementById('comm-received-via').addEventListener('change', (e) => {
                    const otherGroup = document.getElementById('comm-received-via-other-group');
                    otherGroup.classList.toggle('hidden', e.target.value !== 'other');
                });

                document.getElementById('comm-log-form').addEventListener('submit', e => { e.preventDefault(); handleFormSubmit(e.target, 'commLogs', { author: currentUser.role }); });
                document.getElementById('meeting-form').addEventListener('submit', e => { e.preventDefault(); handleFormSubmit(e.target, 'meetingMinutes'); });
                document.getElementById('pdf-all-logs-btn').onclick = generatePdfWithTable;
            });
        })();
    </script>
</body>
</html>
