<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>The Cylops Library | Premium Knowledge Vault</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, 'Roboto', sans-serif;
        }

        body {
            background: radial-gradient(circle at 10% 20%, #0f1219, #03060b);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.5rem;
        }

        /* main container */
        .glass-dashboard {
            width: 100%;
            max-width: 1400px;
            background: rgba(18, 22, 35, 0.65);
            backdrop-filter: blur(16px);
            border-radius: 2.5rem;
            border: 1px solid rgba(59, 130, 246, 0.35);
            box-shadow: 0 25px 45px -12px rgba(0,0,0,0.6), 0 0 0 1px rgba(59,130,246,0.2) inset;
            transition: 0.3s;
            overflow: hidden;
        }

        /* pages */
        .page {
            padding: 2rem 2.2rem;
            transition: opacity 0.4s cubic-bezier(0.2, 0.9, 0.4, 1.1);
        }
        .hidden-page {
            display: none;
        }

        /* typography premium */
        h1, h2, h3 {
            font-weight: 600;
            letter-spacing: -0.02em;
        }
        .gold-accent {
            background: linear-gradient(135deg, #e0e7ff, #3b82f6, #60a5fa);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
        }
        .subhead {
            color: #9ca3af;
            border-left: 3px solid #3b82f6;
            padding-left: 0.75rem;
            margin-top: 0.5rem;
        }

        /* login cards grid */
        .login-dual {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            justify-content: center;
            margin-top: 2rem;
        }
        .card-cy {
            flex: 1;
            min-width: 280px;
            background: rgba(12, 15, 25, 0.7);
            border-radius: 2rem;
            padding: 2rem;
            border: 1px solid rgba(59,130,246,0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .card-cy:hover {
            transform: translateY(-5px);
            border-color: #3b82f6;
            box-shadow: 0 20px 30px -12px rgba(0,0,0,0.5);
        }
        .btn-primary {
            background: linear-gradient(95deg, #1e293b, #0f172a);
            border: 1px solid #3b82f6;
            color: #e2e8f0;
            padding: 0.8rem;
            border-radius: 60px;
            font-weight: 600;
            width: 100%;
            margin-top: 1rem;
            cursor: pointer;
            transition: 0.2s;
        }
        .btn-primary:hover {
            background: #3b82f6;
            color: #0a0c12;
            box-shadow: 0 0 10px #3b82f6;
            border-color: #fff;
        }
        .input-glass {
            background: rgba(0,0,0,0.45);
            border: 1px solid #334155;
            padding: 0.75rem 1rem;
            border-radius: 48px;
            width: 100%;
            margin-top: 0.8rem;
            color: #f1f5f9;
            outline: none;
            transition: 0.2s;
        }
        .input-glass:focus {
            border-color: #3b82f6;
            box-shadow: 0 0 8px rgba(59,130,246,0.4);
        }

        /* dashboard header */
        .dashboard-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            border-bottom: 1px solid rgba(59,130,246,0.3);
            padding-bottom: 1rem;
            margin-bottom: 1.8rem;
        }
        .gear-icon {
            width: 46px;
            height: 46px;
            background: #11131f;
            border-radius: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            border: 1px solid #3b82f6;
            transition: 0.2s;
        }
        .gear-icon svg {
            width: 24px;
            height: 24px;
            stroke: #60a5fa;
            stroke-width: 1.7;
            fill: none;
        }
        .settings-menu {
            position: absolute;
            top: 55px;
            right: 0;
            background: #0f1222e6;
            backdrop-filter: blur(12px);
            border-radius: 1.2rem;
            width: 160px;
            border: 1px solid #3b82f6;
            display: none;
            flex-direction: column;
            z-index: 200;
        }
        .settings-menu button {
            background: none;
            border: none;
            padding: 0.8rem;
            text-align: left;
            color: #cbd5e1;
            font-weight: 500;
            cursor: pointer;
        }
        .settings-menu button:hover {
            background: #3b82f6;
            color: #000;
        }
        .show-menu {
            display: flex;
        }

        /* prompt grid */
        .prompt-grid {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            margin-top: 1.5rem;
            max-height: 550px;
            overflow-y: auto;
            padding-right: 0.5rem;
        }
        .prompt-card {
            background: #0b0e18cc;
            border-radius: 1.5rem;
            padding: 1.2rem;
            border: 1px solid #2d3a5e;
            transition: all 0.2s;
        }
        .prompt-text {
            color: #e2e8f0;
            font-size: 1rem;
            line-height: 1.4;
            word-break: break-word;
        }
        .prompt-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 0.8rem;
            flex-wrap: wrap;
            gap: 0.5rem;
        }
        .copy-count {
            background: #0f172a;
            padding: 0.2rem 0.8rem;
            border-radius: 60px;
            font-size: 0.75rem;
            color: #93c5fd;
            border: 0.5px solid #3b82f6;
        }
        .action-btn {
            background: none;
            border: none;
            color: #94a3b8;
            cursor: pointer;
            font-size: 0.8rem;
            padding: 0.3rem 0.6rem;
            border-radius: 30px;
            transition: 0.1s;
        }
        .action-btn:hover {
            background: #1e293b;
            color: #60a5fa;
        }
        .admin-actions {
            display: flex;
            gap: 0.5rem;
        }
        .btn-sm {
            padding: 0.3rem 0.8rem;
            background: #1e293b;
            border-radius: 40px;
            font-size: 0.7rem;
            border: none;
            color: #cbd5e1;
            cursor: pointer;
        }
        .btn-sm:hover {
            background: #3b82f6;
            color: black;
        }
        .search-bar {
            margin-bottom: 1.2rem;
            display: flex;
            gap: 0.5rem;
        }
        .search-bar input {
            flex: 1;
            background: #0a0c17;
            border: 1px solid #2c3e66;
            border-radius: 60px;
            padding: 0.7rem 1rem;
            color: white;
        }
        .create-btn {
            background: linear-gradient(95deg, #1e2a3a, #0f172a);
            border: 1px solid #3b82f6;
            padding: 0.7rem 1.6rem;
            border-radius: 60px;
            font-weight: bold;
            color: white;
            cursor: pointer;
        }
        .upload-section {
            margin-top: 2rem;
            background: #0b0e18a0;
            border-radius: 1.5rem;
            padding: 1rem;
        }
        .file-list {
            margin-top: 0.8rem;
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
        }
        .file-badge {
            background: #0000004d;
            border-radius: 60px;
            padding: 0.2rem 0.8rem;
            font-size: 0.7rem;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }
        .notification {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            background: #1e293be6;
            backdrop-filter: blur(12px);
            padding: 0.8rem 2rem;
            border-radius: 60px;
            color: #b9e0ff;
            border-left: 4px solid #3b82f6;
            font-weight: 500;
            z-index: 999;
            transition: 0.2s;
            pointer-events: none;
            font-size: 0.9rem;
        }
        .modal-confirm {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(6px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        .modal-card {
            background: #0f1222;
            border-radius: 2rem;
            padding: 2rem;
            width: 320px;
            text-align: center;
            border: 1px solid #3b82f6;
        }
        .btn-grad-green {
            background: linear-gradient(95deg, #10b981, #059669);
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 40px;
            color: white;
            font-weight: bold;
            margin: 0.5rem;
            cursor: pointer;
        }
        .btn-grad-red {
            background: linear-gradient(95deg, #ef4444, #b91c1c);
            border: none;
            padding: 0.6rem 1.2rem;
            border-radius: 40px;
            color: white;
            font-weight: bold;
            margin: 0.5rem;
            cursor: pointer;
        }
        select, option {
            background: #0f1222;
            color: white;
        }
        .lang-selector {
            margin-bottom: 1rem;
            display: flex;
            justify-content: flex-end;
        }
        .pin-modal {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            backdrop-filter: blur(12px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1050;
        }
        @media (max-width: 700px) {
            .page { padding: 1rem; }
        }
        ::-webkit-scrollbar { width: 5px; }
        ::-webkit-scrollbar-track { background: #0a0c17; }
        ::-webkit-scrollbar-thumb { background: #3b82f6; border-radius: 10px; }
    </style>
</head>
<body>
<div class="glass-dashboard" id="appRoot">
    <!-- LOGIN PAGE -->
    <div id="loginPage" class="page">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;">
            <div>
                <h1 style="font-size: 2rem;"><span class="gold-accent">The Cylops</span> Library Organization</h1>
                <p class="subhead">Archives of wisdom · two realms of access</p>
            </div>
            <div class="lang-selector">
                <select id="languageSelect" style="background:#0f1222; border:1px solid #3b82f6; border-radius:60px; padding:0.4rem 1rem;">
                    <option value="en">🇺🇸 English</option>
                    <option value="ms">🇲🇾 Melayu</option>
                    <option value="id" selected>🇮🇩 Indonesia</option>
                    <option value="jv">🌾 Jawa</option>
                </select>
            </div>
        </div>
        <div class="login-dual">
            <!-- MEMBER CARD -->
            <div class="card-cy">
                <h3 style="color:#e2e8f0;">✦ Member Access</h3>
                <p style="color:#9ca3af; margin: 0.8rem 0;">Tanpa password, langsung menikmati perpustakaan prompt mewah.</p>
                <button id="memberDirectBtn" class="btn-primary">Sign in as a member</button>
            </div>
            <!-- ADMIN CARD -->
            <div class="card-cy">
                <h3 style="color:#e2e8f0;">👑 Admin Sovereignty</h3>
                <p style="color:#9ca3af;">Verifikasi dua langkah · kendali penuh atas library</p>
                <input type="text" id="adminUsername" class="input-glass" placeholder="Username (CylopsLibrary)">
                <input type="password" id="adminPassword" class="input-glass" placeholder="Password">
                <button id="stage1AdminBtn" class="btn-primary">Login to stage 2</button>
                <div id="stage2Container" style="margin-top: 0.8rem;"></div>
            </div>
        </div>
    </div>

    <!-- DASHBOARD (member & admin dinamis) -->
    <div id="dashboardPage" class="page hidden-page">
        <div class="dashboard-header">
            <div>
                <h2 id="dashTitle" class="gold-accent">Library Dashboard</h2>
                <small id="dashSub" style="color:#7e8b9f;">Role · </small>
            </div>
            <div style="position: relative;">
                <div id="settingsGear" class="gear-icon">
                    <svg viewBox="0 0 24 24" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z" />
                        <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z" />
                    </svg>
                </div>
                <div id="settingsMenu" class="settings-menu">
                    <button id="logoutBtnAction">🚪 Log out</button>
                </div>
            </div>
        </div>
        <div id="dynamicDashboardContent">Loading...</div>
    </div>
</div>

<script>
    // ---------- MULTI LANGUAGE DICTIONARY ----------
    const translations = {
        en: { searchPlaceholder: "Search prompts...", createPrompt: "+ Create Prompt", copiedNotif: "Has been copied", copyBtn: "Copy", edit: "Edit", delete: "Delete", uploadedFiles: "Uploaded Files", chooseFile: "Choose files", uploadBtn: "Upload", noPrompts: "No prompts yet. Admin can create.", copiedCount: "Copied", settingsLogout: "Log out", confirmTitle: "Do you agree to go out?", yesContinue: "Yes, continue", noCancel: "No, cancel" },
        ms: { searchPlaceholder: "Cari prompt...", createPrompt: "+ Cipta Prompt", copiedNotif: "Telah disalin", copyBtn: "Salin", edit: "Sunting", delete: "Hapus", uploadedFiles: "Fail yang Dimuat", chooseFile: "Pilih fail", uploadBtn: "Muat naik", noPrompts: "Tiada prompt lagi. Admin boleh cipta.", copiedCount: "Disalin", settingsLogout: "Log keluar", confirmTitle: "Adakah anda bersetuju untuk keluar?", yesContinue: "Ya, teruskan", noCancel: "Tidak, batal" },
        id: { searchPlaceholder: "Cari prompt...", createPrompt: "+ Buat Prompt", copiedNotif: "Telah disalin", copyBtn: "Salin", edit: "Edit", delete: "Hapus", uploadedFiles: "File Terupload", chooseFile: "Pilih file", uploadBtn: "Unggah", noPrompts: "Belum ada prompt. Admin dapat membuat.", copiedCount: "Disalin", settingsLogout: "Keluar", confirmTitle: "Apakah Anda setuju untuk keluar?", yesContinue: "Ya, lanjutkan", noCancel: "Tidak, batal" },
        jv: { searchPlaceholder: "Golèk prompt...", createPrompt: "+ Gawe Prompt", copiedNotif: "Wis disalin", copyBtn: "Salin", edit: "Owahi", delete: "Busek", uploadedFiles: "Berkas Diunggah", chooseFile: "Pilih berkas", uploadBtn: "Unggah", noPrompts: "Durung ana prompt. Admin sing bisa gawe.", copiedCount: "Disalin", settingsLogout: "Metu", confirmTitle: "Apa kowe setuju metu?", yesContinue: "Ya, terusno", noCancel: "Ora, batal" }
    };
    let currentLang = "id";
    function t(key) { return translations[currentLang]?.[key] || translations.id[key]; }

    // ---------- STORAGE ----------
    let PROMPTS_KEY = "cylops_prompts";
    let FILES_KEY = "cylops_files";
    function getPrompts() { return JSON.parse(localStorage.getItem(PROMPTS_KEY) || "[]"); }
    function savePrompts(p) { localStorage.setItem(PROMPTS_KEY, JSON.stringify(p)); }
    function getFiles() { return JSON.parse(localStorage.getItem(FILES_KEY) || "[]"); }
    function saveFiles(f) { localStorage.setItem(FILES_KEY, JSON.stringify(f)); }

    // init default prompts
    if(getPrompts().length===0){
        savePrompts([{ id:1001, text:"Apa itu arsitektur hexagon? Jelaskan dengan analogi.", copied:12 },
                    { id:1002, text:"Buatkan kode HTML card premium dengan efek glassmorphism.", copied:5 }]);
    }

    let currentRole = null; // 'member' or 'admin'
    let adminVerified = false; // for 2FA

    // ---------- NOTIFICATION ----------
    function showNotif(msg){
        let notif = document.createElement('div');
        notif.className = 'notification';
        notif.innerText = msg;
        document.body.appendChild(notif);
        setTimeout(()=> notif.remove(), 2000);
    }

    // ---------- COPY PROMPT (increment count) ----------
    function copyPromptText(promptId, text){
        navigator.clipboard.writeText(text).then(()=>{
            let prompts = getPrompts();
            let idx = prompts.findIndex(p=>p.id===promptId);
            if(idx!==-1){
                prompts[idx].copied = (prompts[idx].copied||0)+1;
                savePrompts(prompts);
                showNotif(t("copiedNotif"));
                renderDashboard(); // refresh
            } else showNotif(t("copiedNotif"));
        }).catch(()=>showNotif("Gagal copy"));
    }

    // admin CRUD
    function createPrompt(){
        let newText = prompt("Tulis prompt/library teks baru:");
        if(newText && newText.trim()){
            let prompts = getPrompts();
            prompts.push({ id:Date.now(), text:newText.trim(), copied:0 });
            savePrompts(prompts);
            renderDashboard();
        }
    }
    function editPrompt(id){
        let prompts = getPrompts();
        let p = prompts.find(p=>p.id===id);
        let newText = prompt("Edit prompt:", p.text);
        if(newText && newText.trim()){
            p.text = newText.trim();
            savePrompts(prompts);
            renderDashboard();
        }
    }
    function deletePrompt(id){
        let prompts = getPrompts().filter(p=>p.id!==id);
        savePrompts(prompts);
        renderDashboard();
    }

    // upload file admin
    function handleFileUpload(inputEl){
        let files = Array.from(inputEl.files);
        if(files.length===0) return;
        let current = getFiles();
        files.forEach(f=>{
            if(f.size>4*1024*1024){ alert("File >4MB diabaikan"); return; }
            let reader = new FileReader();
            reader.onload = e=>{
                current.push({ id:Date.now()+f.name, name:f.name, data:e.target.result, size:f.size, type:f.type });
                saveFiles(current);
                renderDashboard();
            };
            reader.readAsDataURL(f);
        });
        inputEl.value='';
    }
    function deleteFile(fileId){
        let newFiles = getFiles().filter(f=>f.id!==fileId);
        saveFiles(newFiles);
        renderDashboard();
    }

    // render dashboard based on role
    function r
