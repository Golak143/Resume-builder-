<html lang="en" class="scroll-smooth">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>ResumeCraft — Build, Preview & Export Professional Resumes</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Merriweather:wght@400;700;900&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'ui-sans-serif', 'system-ui'],
            serif: ['Merriweather', 'Georgia', 'serif']
          },
          boxShadow: {
            glow: '0 0 0 1px rgba(255,255,255,0.08), 0 10px 30px -10px rgba(2,6,23,0.5)'
          }
        }
      }
    }
  </script>
  <style>
    :root { --primary: #2563eb; }
    * { -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
    .glass { backdrop-filter: saturate(180%) blur(14px); -webkit-backdrop-filter: saturate(180%) blur(14px); }
    .scrollbar-thin::-webkit-scrollbar { height: 8px; width: 8px; }
    .scrollbar-thin::-webkit-scrollbar-thumb { background: rgba(100,116,139,.4); border-radius: 8px; }
    .scrollbar-thin::-webkit-scrollbar-track { background: transparent; }
    .chip { transition: transform .15s ease, background .2s ease; }
    .chip:hover { transform: translateY(-1px); }
    .step-dot { transition: all .3s ease; }
    .toast-enter { opacity: 0; transform: translateY(8px) scale(.98); }
    .toast-enter-active { opacity: 1; transform: translateY(0) scale(1); transition: all .25s ease; }
    .toast-exit { opacity: 1; }
    .toast-exit-active { opacity: 0; transform: translateY(6px) scale(.98); transition: all .2s ease; }
    @media print {
      body * { visibility: hidden !important; }
      .print-area, .print-area * { visibility: visible !important; }
      .print-area { position: absolute !important; left: 0; top: 0; width: 100%; }
      @page { margin: 12mm; }
    }
    .skeleton { background: linear-gradient(90deg, rgba(148,163,184,.12) 25%, rgba(148,163,184,.22) 37%, rgba(148,163,184,.12) 63%); background-size: 400% 100%; animation: shimmer 1.2s infinite; }
    @keyframes shimmer { 0% { background-position: 100% 0; } 100% { background-position: 0 0; } }
  </style>
  <script defer src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js" integrity="sha512-GsLlZN/3F2ErC5ifS5QtgpiJtWd43JWSuIgh7mbzZ8zBps+dvLusV+eNQATqgA/HdeKFVgA5v3S/cIrLF7QnIg==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 antialiased selection:bg-indigo-500/20 selection:text-indigo-900 dark:selection:text-indigo-100">
  <div id="app" class="min-h-screen flex flex-col">
    <!-- App shell will be rendered by JS -->
  </div>

  <!-- Toast container -->
  <div id="toast-root" class="fixed bottom-4 right-4 z-[100] space-y-2"></div>

  <!-- Delete modal -->
  <div id="modal-root" class="fixed inset-0 z-[90] hidden items-center justify-center p-4">
    <div class="absolute inset-0 bg-slate-900/60"></div>
    <div class="relative w-full max-w-md rounded-2xl bg-white dark:bg-slate-900 shadow-glow border border-slate-200/60 dark:border-slate-800 p-6">
      <h3 class="text-lg font-semibold">Delete resume?</h3>
      <p class="mt-2 text-sm text-slate-600 dark:text-slate-300">This action cannot be undone. The resume will be permanently removed from this device.</p>
      <div class="mt-6 flex items-center justify-end gap-3">
        <button data-action="modal-cancel" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-medium">Cancel</button>
        <button data-action="modal-confirm" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-sm font-semibold">Delete</button>
      </div>
    </div>
  </div>

  <script type="module">
    // ---------- Utilities ----------
    const $ = (sel, el=document) => el.querySelector(sel);
    const $$ = (sel, el=document) => Array.from(el.querySelectorAll(sel));
    const uid = () => Math.random().toString(36).slice(2) + Date.now().toString(36);
    const debounce = (fn, delay=400) => { let t; return (...a)=>{ clearTimeout(t); t=setTimeout(()=>fn(...a), delay); }; };
    const fmtDate = (d) => d ? new Date(d + '-01').toLocaleDateString(undefined, { month:'short', year:'numeric' }) : 'Present';
    const saveLocal = (k, v) => localStorage.setItem(k, JSON.stringify(v));
    const loadLocal = (k, def=null) => { try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : def; } catch { return def; } };

    const defaultResume = (title='Untitled Resume') => ({
      id: uid(),
      title,
      updatedAt: new Date().toISOString(),
      template: 'modern',
      theme: '#2563eb',
      font: 'Inter',
      personal: {
        fullName: '',
        email: '',
        phone: '',
        address: '',
        linkedin: '',
        summary: '',
        photo: ''
      },
      education: [
        { id: uid(), school: '', degree: '', start: '', end: '', description: '' }
      ],
      experience: [
        { id: uid(), company: '', role: '', start: '', end: '', description: '' }
      ],
      skills: [],
      projects: [
        { id: uid(), name: '', link: '', description: '', tech: [] }
      ],
      certifications: [
        { id: uid(), name: '', issuer: '', date: '' }
      ]
    });

    // ---------- App State ----------
    const state = {
      user: loadLocal('rc_user', null),
      users: loadLocal('rc_users', []),
      view: 'auth', // auth | dashboard | builder
      resumes: [],
      currentResume: null,
      step: 0,
      saveStatus: 'saved', // saved | saving | error
      suggestionsOpen: false,
      dark: loadLocal('rc_dark', false)
    };

    const steps = [
      { key:'personal', label:'Personal' },
      { key:'experience', label:'Experience' },
      { key:'education', label:'Education' },
      { key:'skills', label:'Skills' },
      { key:'projects', label:'Projects' },
      { key:'certifications', label:'Certifications' },
      { key:'customize', label:'Customize' }
    ];

    // ---------- Persistence ----------
    const resumesKey = () => state.user ? `rc_resumes_${state.user.id}` : null;
    const loadResumes = () => {
      if (!state.user) return [];
      return loadLocal(resumesKey(), []);
    };
    const persistResumes = () => {
      if (!state.user) return;
      saveLocal(resumesKey(), state.resumes);
    };
    const persistUsers = () => saveLocal('rc_users', state.users);
    const persistUser = () => saveLocal('rc_user', state.user);

    const updateResumeTimestamp = () => {
      if (state.currentResume) state.currentResume.updatedAt = new Date().toISOString();
    };

    const autoSave = debounce(() => {
      if (!state.currentResume || !state.user) return;
      state.saveStatus = 'saving';
      renderSaveIndicator();
      // upsert
      const idx = state.resumes.findIndex(r => r.id === state.currentResume.id);
      if (idx >= 0) state.resumes[idx] = state.currentResume;
      else state.resumes.unshift(state.currentResume);
      state.resumes.sort((a,b) => new Date(b.updatedAt) - new Date(a.updatedAt));
      persistResumes();
      setTimeout(() => { state.saveStatus = 'saved'; renderSaveIndicator(); }, 300);
    }, 800);

    // ---------- Toast ----------
    const showToast = (msg, type='success') => {
      const root = $('#toast-root');
      const el = document.createElement('div');
      el.className = `toast-enter pointer-events-auto w-[320px] rounded-xl border px-4 py-3 shadow-lg glass ${type==='error' ? 'bg-rose-50/90 dark:bg-rose-950/70 border-rose-200 dark:border-rose-900 text-rose-900 dark:text-rose-100' : 'bg-white/90 dark:bg-slate-900/80 border-slate-200 dark:border-slate-800'}`;
      el.innerHTML = `
        <div class="flex items-start gap-3">
          <div class="mt-0.5">${type==='error' ? '⚠️' : '✅'}</div>
          <div class="text-sm">${msg}</div>
          <button class="ml-auto text-slate-500 hover:text-slate-800 dark:hover:text-slate-200" data-action="toast-close">✕</button>
        </div>
      `;
      root.appendChild(el);
      requestAnimationFrame(()=> el.classList.add('toast-enter-active'));
      const close = () => {
        el.classList.remove('toast-enter-active');
        el.classList.add('toast-exit-active');
        setTimeout(()=> el.remove(), 200);
      };
      el.querySelector('[data-action="toast-close"]').addEventListener('click', close);
      setTimeout(close, 3000);
    };

    // ---------- Auth ----------
    const handleSignup = (email, password) => {
      const exists = state.users.some(u => u.email.toLowerCase() === email.toLowerCase());
      if (exists) { showToast('An account with this email already exists.', 'error'); return; }
      const user = { id: uid(), email, password, name: email.split('@')[0] };
      state.users.push(user); persistUsers();
      state.user = user; persistUser();
      state.resumes = loadResumes();
      state.view = 'dashboard'; render();
      showToast('Welcome! Your account was created.');
    };
    const handleLogin = (email, password) => {
      const user = state.users.find(u => u.email.toLowerCase() === email.toLowerCase() && u.password === password);
      if (!user) { showToast('Invalid email or password.', 'error'); return; }
      state.user = user; persistUser();
      state.resumes = loadResumes();
      state.view = 'dashboard'; render();
      showToast('Signed in successfully.');
    };
    const handleGoogleLogin = () => {
      // Mocked Google login
      const user = { id: uid(), email: 'demo.user@gmail.com', password: '', name: 'Demo User', provider: 'google' };
      if (!state.users.some(u => u.email === user.email)) { state.users.push(user); persistUsers(); }
      state.user = user; persistUser();
      state.resumes = loadResumes();
      state.view = 'dashboard'; render();
      showToast('Signed in with Google (mock).');
    };
    const logout = () => {
      state.user = null; persistUser();
      state.view = 'auth'; state.currentResume = null; render();
    };

    // ---------- Rendering ----------
    const app = $('#app');

    const render = () => {
      document.documentElement.classList.toggle('dark', !!state.dark);
      if (!state.user) state.view = 'auth';
      app.innerHTML = `
        ${renderHeader()}
        <main class="flex-1">
          ${state.view === 'auth' ? renderAuth() : ''}
          ${state.view === 'dashboard' ? renderDashboard() : ''}
          ${state.view === 'builder' ? renderBuilder() : ''}
        </main>
        ${renderFooter()}
      `;
      attachGlobalHandlers();
      if (state.view === 'builder') {
        renderFormStep();
        renderPreviewDebounced();
      }
    };

    const renderHeader = () => `
      <header class="sticky top-0 z-40 border-b border-slate-200/70 dark:border-slate-800 bg-white/70 dark:bg-slate-950/60 glass">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="h-9 w-9 rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 grid place-items-center text-white font-black">R</div>
            <div class="leading-tight">
              <div class="font-extrabold tracking-tight text-lg">ResumeCraft</div>
              <div class="-mt-1 text-[11px] uppercase tracking-widest text-slate-500">Build • Preview • Export</div>
            </div>
          </div>
          <div class="hidden md:flex items-center gap-2">
            <button data-action="toggle-dark" class="px-3 py-2 rounded-xl text-sm font-medium bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700">${state.dark ? '☀️ Light' : '🌙 Dark'}</button>
            ${state.user ? `
              <div class="flex items-center gap-3 pl-3 ml-2 border-l border-slate-200 dark:border-slate-800">
                <span class="text-sm text-slate-600 dark:text-slate-300 hidden sm:block">${state.user.name || state.user.email}</span>
                <button data-action="go-dashboard" class="px-3 py-2 rounded-xl text-sm font-medium bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700">Dashboard</button>
                <button data-action="logout" class="px-3 py-2 rounded-xl text-sm font-semibold bg-rose-600 hover:bg-rose-500 text-white">Logout</button>
              </div>` : ''
            }
          </div>
          <button data-action="menu-toggle" class="md:hidden p-2 rounded-xl bg-slate-100 dark:bg-slate-800">☰</button>
        </div>
        <div id="mobile-menu" class="md:hidden hidden border-t border-slate-200 dark:border-slate-800 bg-white/90 dark:bg-slate-950/90">
          <div class="px-4 py-3 flex items-center justify-between">
            <button data-action="toggle-dark" class="px-3 py-2 rounded-xl text-sm font-medium bg-slate-100 dark:bg-slate-800 w-full">${state.dark ? '☀️ Light mode' : '🌙 Dark mode'}</button>
          </div>
          ${state.user ? `
          <div class="px-4 pb-4 flex gap-2">
            <button data-action="go-dashboard" class="flex-1 px-3 py-2 rounded-xl text-sm font-medium bg-slate-100 dark:bg-slate-800">Dashboard</button>
            <button data-action="logout" class="flex-1 px-3 py-2 rounded-xl text-sm font-semibold bg-rose-600 text-white">Logout</button>
          </div>` : '' }
        </div>
      </header>
    `;

    const renderFooter = () => `
      <footer class="border-t border-slate-200 dark:border-slate-800">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-8 text-sm text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-3">
          <div>© ${new Date().getFullYear()} ResumeCraft. All data stays in your browser (demo).</div>
          <div class="flex items-center gap-4">
            <a class="hover:text-slate-800 dark:hover:text-slate-200" href="#" data-action="mock-link">Privacy</a>
            <a class="hover:text-slate-800 dark:hover:text-slate-200" href="#" data-action="mock-link">Terms</a>
            <a class="hover:text-slate-800 dark:hover:text-slate-200" href="#" data-action="mock-link">Help</a>
          </div>
        </div>
      </footer>
    `;

    const renderAuth = () => `
      <section class="relative overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-br from-indigo-600/10 via-violet-600/10 to-fuchsia-600/10 dark:from-indigo-900/20 dark:via-violet-900/20 dark:to-fuchsia-900/20 pointer-events-none"></div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-14 lg:py-20 grid lg:grid-cols-2 gap-10 items-center">
          <div>
            <h1 class="text-4xl sm:text-5xl font-black tracking-tight leading-[1.05]">
              Build a job-winning resume in minutes.
            </h1>
            <p class="mt-4 text-lg text-slate-600 dark:text-slate-300 max-w-xl">
              Craft, preview and export polished resumes with live editing, beautiful templates, and one-click PDF export.
              No backend required for the demo—everything saves locally.
            </p>
            <ul class="mt-6 grid sm:grid-cols-2 gap-3 text-sm">
              <li class="flex items-center gap-2"><span class="text-emerald-600">✓</span> Real-time preview</li>
              <li class="flex items-center gap-2"><span class="text-emerald-600">✓</span> Multiple templates</li>
              <li class="flex items-center gap-2"><span class="text-emerald-600">✓</span> Auto-save & edit anytime</li>
              <li class="flex items-center gap-2"><span class="text-emerald-600">✓</span> Dark mode & custom colors</li>
            </ul>
            <div class="mt-8 flex items-center gap-3">
              <button data-action="demo-login" class="px-5 py-3 rounded-xl bg-slate-900 text-white dark:bg-white dark:text-slate-900 font-semibold hover:opacity-90">Try demo account</button>
              <button data-action="scroll-auth" class="px-5 py-3 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium">Create account</button>
            </div>
            <p class="mt-3 text-xs text-slate-500">By continuing, you agree to our Terms and acknowledge the demo stores data in your browser.</p>
          </div>
          <div id="auth-card" class="relative">
            <div class="rounded-[28px] border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shadow-glow p-6 sm:p-8">
              <div class="flex items-center justify-between">
                <h2 class="text-xl font-bold">Sign in to ResumeCraft</h2>
                <span class="text-xs px-2 py-1 rounded-lg bg-slate-100 dark:bg-slate-800">Secure (mock)</span>
              </div>
              <div class="mt-6 grid gap-4">
                <button data-action="google-login" class="w-full flex items-center justify-center gap-3 px-4 py-3 rounded-xl border border-slate-200 dark:border-slate-800 hover:bg-slate-50 dark:hover:bg-slate-800 font-medium">
                  <svg width="20" height="20" viewBox="0 0 48 48"><path fill="#FFC107" d="M43.6 20.5h-1.9V20H24v8h11.3C33.7 32.6 29.2 36 24 36c-6.6 0-12-5.4-12-12s5.4-12 12-12c3 0 5.7 1.1 7.8 2.9l5.7-5.7C34.3 6.1 29.4 4 24 4 12.9 4 4 12.9 4 24s8.9 20 20 20 20-8.9 20-20c0-1.3-.1-2.2-.4-3.5z"/><path fill="#FF3D00" d="M6.3 14.7l6.6 4.8C14.5 16.1 18.9 13 24 13c3 0 5.7 1.1 7.8 2.9l5.7-5.7C34.3 6.1 29.4 4 24 4 16.3 4 9.6 8.3 6.3 14.7z"/><path fill="#4CAF50" d="M24 44c5.2 0 10-2 13.5-5.2l-6.2-5.2C29.2 35.1 26.7 36 24 36c-5.1 0-9.5-3.3-11.1-7.9l-6.5 5C9.6 39.7 16.3 44 24 44z"/><path fill="#1976D2" d="M43.6 20.5h-1.9V20H24v8h11.3c-1 2.9-3.1 5.3-5.9 6.6l6.2 5.2c3.6-3.3 5.8-8.1 5.8-13.8 0-1.3-.1-2.2-.4-3.5z"/></svg>
                  Continue with Google
                </button>
                <div class="relative text-center text-xs text-slate-500">
                  <span class="bg-white dark:bg-slate-900 px-3 relative z-10">or use email</span>
                  <div class="absolute left-0 right-0 top-1/2 h-px bg-slate-200 dark:bg-slate-800"></div>
                </div>
                <form id="auth-form" class="grid gap-3" autocomplete="on">
                  <div class="grid gap-1.5">
                    <label class="text-sm font-medium">Email</label>
                    <input name="email" type="email" required placeholder="you@example.com" class="px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950 focus:outline-none focus:ring-2 focus:ring-indigo-500" />
                  </div>
                  <div class="grid gap-1.5">
                    <label class="text-sm font-medium">Password</label>
                    <div class="relative">
                      <input name="password" type="password" required minlength="6" placeholder="••••••••" class="w-full px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950 focus:outline-none focus:ring-2 focus:ring-indigo-500 pr-12" />
                      <button type="button" data-action="toggle-pass" class="absolute right-2 top-1/2 -translate-y-1/2 px-3 py-1.5 text-xs rounded-lg bg-slate-100 dark:bg-slate-800">Show</button>
                    </div>
                    <p class="text-[11px] text-slate-500">Demo only — do not use real passwords.</p>
                  </div>
                  <div class="flex gap-3 pt-2">
                    <button data-action="login" type="submit" class="flex-1 px-4 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-semibold">Sign in</button>
                    <button data-action="signup" type="button" class="flex-1 px-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-800 font-semibold">Create account</button>
                  </div>
                </form>
                <p class="text-[11px] text-slate-500">This demo stores accounts in your browser's localStorage.</p>
              </div>
            </div>
            <div class="absolute -z-10 -top-10 -right-10 h-40 w-40 rounded-full bg-indigo-500/20 blur-3xl"></div>
            <div class="absolute -z-10 -bottom-10 -left-10 h-40 w-40 rounded-full bg-fuchsia-500/20 blur-3xl"></div>
          </div>
        </div>
      </section>
    `;

    const renderDashboard = () => {
      const resumes = state.resumes || [];
      return `
        <section class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-8">
          <div class="flex flex-col sm:flex-row sm:items-end sm:justify-between gap-4">
            <div>
              <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">Your resumes</h2>
              <p class="text-slate-600 dark:text-slate-300 mt-1">Create, edit and export. Everything autosaves.</p>
            </div>
            <div class="flex items-center gap-3">
              <button data-action="new-resume" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-semibold">＋ New resume</button>
            </div>
          </div>

          ${resumes.length === 0 ? `
            <div class="mt-10 grid place-items-center text-center py-20 border border-dashed border-slate-300 dark:border-slate-700 rounded-2xl bg-white/50 dark:bg-slate-900/40">
              <div class="h-14 w-14 rounded-2xl bg-slate-100 dark:bg-slate-800 grid place-items-center mb-4">📄</div>
              <h3 class="text-lg font-semibold">No resumes yet</h3>
              <p class="text-slate-600 dark:text-slate-300 mt-1 max-w-md">Start with a blank canvas or import a sample to see the magic.</p>
              <div class="mt-6 flex gap-3">
                <button data-action="new-resume" class="px-4 py-2.5 rounded-xl bg-indigo-600 text-white font-semibold">Create resume</button>
                <button data-action="sample-resume" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-semibold">Load sample</button>
              </div>
            </div>
          ` : `
            <div class="mt-8 grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
              ${resumes.map(r => `
                <div class="group relative rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 p-5 shadow-sm hover:shadow-md transition">
                  <div class="flex items-start justify-between gap-3">
                    <div>
                      <div class="font-semibold truncate max-w-[200px]">${escapeHtml(r.title || 'Untitled')}</div>
                      <div class="text-xs text-slate-500 mt-1">Updated ${new Date(r.updatedAt).toLocaleString()}</div>
                    </div>
                    <span class="text-[10px] px-2 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 uppercase tracking-widest">${r.template}</span>
                  </div>
                  <div class="mt-4 aspect-[4/3] rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 overflow-hidden">
                    <div class="scale-[0.38] origin-top-left w-[260%] h-[260%] pointer-events-none">
                      ${renderTemplateHTML(r)}
                    </div>
                  </div>
                  <div class="mt-4 flex items-center gap-2">
                    <button data-action="edit-resume" data-id="${r.id}" class="px-3 py-2 rounded-xl bg-slate-900 text-white dark:bg-white dark:text-slate-900 text-sm font-semibold">Edit</button>
                    <button data-action="duplicate-resume" data-id="${r.id}" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-medium">Duplicate</button>
                    <button data-action="download-resume" data-id="${r.id}" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-medium">PDF</button>
                    <button data-action="delete-resume" data-id="${r.id}" class="ml-auto px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-200 text-sm font-semibold">Delete</button>
                  </div>
                </div>
              `).join('')}
            </div>
          `}
        </section>
      `;
    };

    const renderBuilder = () => `
      <section class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-6 grid lg:grid-cols-[1.1fr_0.9fr] gap-6">
        <!-- Left: Form -->
        <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shadow-sm">
          <div class="p-5 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <button data-action="go-dashboard" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-medium">← Dashboard</button>
              <input id="resume-title" value="${escapeAttr(state.currentResume.title)}" class="px-3 py-2 rounded-xl bg-transparent border border-transparent focus:border-slate-300 dark:focus:border-slate-700 focus:outline-none font-semibold" />
              <span id="save-indicator" class="text-xs px-2 py-1 rounded-lg bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-200">Saved</span>
            </div>
            <div class="flex items-center gap-2">
              <button data-action="print-resume" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-medium">Print</button>
              <button data-action="export-pdf" class="px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold">Export PDF</button>
            </div>
          </div>

          <!-- Stepper -->
          <div class="px-5 pt-5">
            <div class="flex items-center gap-2 overflow-x-auto scrollbar-thin pb-2">
              ${steps.map((s, i) => `
                <button data-action="go-step" data-step="${i}" class="flex items-center gap-2 px-3 py-2 rounded-xl ${i===state.step ? 'bg-slate-900 text-white dark:bg-white dark:text-slate-900' : 'bg-slate-100 dark:bg-slate-800'} text-sm font-medium">
                  <span class="step-dot h-2 w-2 rounded-full ${i<=state.step ? 'bg-emerald-500' : 'bg-slate-400'}"></span>
                  ${s.label}
                </button>
              `).join('')}
            </div>
            <div class="h-1.5 w-full bg-slate-100 dark:bg-slate-800 rounded-full mt-3 overflow-hidden">
              <div class="h-full bg-indigo-600 transition-all" style="width:${(state.step/(steps.length-1))*100}%"></div>
            </div>
          </div>

          <!-- Form body -->
          <div class="p-5">
            <div id="form-step"></div>
            <div class="mt-6 flex items-center justify-between">
              <button data-action="prev-step" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium ${state.step===0 ? 'opacity-50 pointer-events-none' : ''}">← Back</button>
              <div class="flex items-center gap-2">
                <button data-action="linkedin-import" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm">Import LinkedIn (mock)</button>
                <button data-action="toggle-suggestions" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm">AI suggestions</button>
                <button data-action="next-step" class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white font-semibold">${state.step === steps.length-1 ? 'Finish' : 'Next →'}</button>
              </div>
            </div>
          </div>
        </div>

        <!-- Right: Preview -->
        <div class="rounded-2xl border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shadow-sm overflow-hidden">
          <div class="p-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
            <div class="font-semibold">Live preview</div>
            <div class="flex items-center gap-2 text-xs text-slate-500">
              <span class="hidden sm:inline">A4 • 1 page (demo)</span>
            </div>
          </div>
          <div class="p-4 bg-slate-50 dark:bg-slate-950">
            <div class="mx-auto bg-white dark:bg-slate-900 shadow print-area" style="width: 794px; max-width:100%;">
              <div id="resume-preview" style="--primary: ${state.currentResume.theme}" class="${state.currentResume.font === 'Merriweather' ? 'font-serif' : 'font-sans'}"></div>
            </div>
          </div>
        </div>
      </section>
    `;

    // ---------- Form step rendering ----------
    const renderFormStep = () => {
      const stepKey = steps[state.step].key;
      const r = state.currentResume;
      const el = $('#form-step');
      if (!el) return;

      const commonHead = (title, desc) => `
        <div class="mb-4">
          <h3 class="text-lg font-bold">${title}</h3>
          <p class="text-sm text-slate-600 dark:text-slate-300">${desc}</p>
        </div>
      `;

      if (stepKey === 'personal') {
        el.innerHTML = `
          ${commonHead('Personal details', 'This information appears at the top of your resume.')}
          <div class="grid sm:grid-cols-2 gap-4">
            ${input('Full name', 'personal.fullName', r.personal.fullName, 'text', 'Ada Lovelace', true)}
            ${input('Email', 'personal.email', r.personal.email, 'email', 'ada@history.com', true)}
            ${input('Phone', 'personal.phone', r.personal.phone, 'tel', '+1 555 0100')}
            ${input('Location', 'personal.address', r.personal.address, 'text', 'London, UK')}
            ${input('LinkedIn', 'personal.linkedin', r.personal.linkedin, 'url', 'https://linkedin.com/in/adalovelace')}
            <div class="sm:col-span-2 grid gap-1.5">
              <label class="text-sm font-medium">Professional summary</label>
              <textarea data-field="personal.summary" rows="4" placeholder="Enthusiastic computing pioneer with a passion for..." class="px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950">${escapeHtml(r.personal.summary)}</textarea>
              <div class="flex items-center justify-between">
                <p class="text-xs text-slate-500">Tip: 2–3 sentences highlighting impact and strengths.</p>
                <button data-action="suggest-summary" class="text-xs px-2 py-1 rounded-lg bg-slate-100 dark:bg-slate-800">Suggest</button>
              </div>
            </div>
            <div class="sm:col-span-2 grid gap-1.5">
              <label class="text-sm font-medium">Photo (optional)</label>
              <input type="file" accept="image/*" data-action="upload-photo" class="block w-full text-sm" />
              ${r.personal.photo ? `<img src="${r.personal.photo}" alt="photo" class="mt-2 h-20 w-20 rounded-xl object-cover border border-slate-200 dark:border-slate-800" />` : ''}
            </div>
          </div>
        `;
      }

      if (stepKey === 'experience') {
        el.innerHTML = `
          ${commonHead('Work experience', 'Add roles that showcase impact. Use concise bullets.')}
          <div class="space-y-4" id="experience-list">
            ${r.experience.map((e, idx) => `
              <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-4">
                <div class="grid sm:grid-cols-2 gap-3">
                  ${input('Company', `experience.${idx}.company`, e.company, 'text', 'Analytical Engine Co.')}
                  ${input('Role', `experience.${idx}.role`, e.role, 'text', 'Mathematician & Programmer')}
                  ${input('Start', `experience.${idx}.start`, e.start, 'month')}
                  ${input('End', `experience.${idx}.end`, e.end, 'month', '', false, 'Leave empty if current')}
                </div>
                <div class="mt-3 grid gap-1.5">
                  <label class="text-sm font-medium">Description (bullets)</label>
                  <textarea data-field="experience.${idx}.description" rows="4" placeholder="• Built... • Led... • Improved..." class="px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950">${escapeHtml(e.description)}</textarea>
                  <div class="flex items-center justify-end">
                    <button data-action="suggest-bullets" data-idx="${idx}" class="text-xs px-2 py-1 rounded-lg bg-slate-100 dark:bg-slate-800">Suggest bullets</button>
                  </div>
                </div>
                <div class="mt-3 flex justify-end">
                  <button data-action="remove-experience" data-idx="${idx}" class="text-sm px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-200">Remove</button>
                </div>
              </div>
            `).join('')}
          </div>
          <button data-action="add-experience" class="mt-3 px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium">＋ Add experience</button>
        `;
      }

      if (stepKey === 'education') {
        el.innerHTML = `
          ${commonHead('Education', 'List your most relevant qualifications.')}
          <div class="space-y-4">
            ${r.education.map((e, idx) => `
              <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-4">
                <div class="grid sm:grid-cols-2 gap-3">
                  ${input('School', `education.${idx}.school`, e.school, 'text', 'University of London')}
                  ${input('Degree', `education.${idx}.degree`, e.degree, 'text', 'BSc Mathematics')}
                  ${input('Start', `education.${idx}.start`, e.start, 'month')}
                  ${input('End', `education.${idx}.end`, e.end, 'month')}
                </div>
                <div class="mt-3">
                  ${textarea(`education.${idx}.description`, 'Description', e.description, 'Relevant coursework, honors, etc.')}
                </div>
                <div class="mt-3 flex justify-end">
                  <button data-action="remove-education" data-idx="${idx}" class="text-sm px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-200">Remove</button>
                </div>
              </div>
            `).join('')}
          </div>
          <button data-action="add-education" class="mt-3 px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium">＋ Add education</button>
        `;
      }

      if (stepKey === 'skills') {
        el.innerHTML = `
          ${commonHead('Skills', 'Add tags. Press Enter to add.')}
          <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-4">
            <div class="flex flex-wrap gap-2 mb-3" id="skills-chips">
              ${r.skills.map((s, i) => `
                <span class="chip inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-100 dark:bg-slate-800 text-sm">
                  ${escapeHtml(s)}
                  <button data-action="remove-skill" data-i="${i}" class="text-slate-500 hover:text-rose-600">✕</button>
                </span>
              `).join('')}
            </div>
            <div class="flex gap-2">
              <input id="skill-input" placeholder="e.g., React, TypeScript, Leadership" class="flex-1 px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" />
              <button data-action="add-skill" class="px-4 py-2.5 rounded-xl bg-indigo-600 text-white font-semibold">Add</button>
              <button data-action="suggest-skills" class="px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm">Suggest</button>
            </div>
            <p class="mt-2 text-xs text-slate-500">Tip: include a mix of technical and soft skills.</p>
          </div>
        `;
      }

      if (stepKey === 'projects') {
        el.innerHTML = `
          ${commonHead('Projects', 'Showcase relevant work with links and tech stack.')}
          <div class="space-y-4">
            ${r.projects.map((p, idx) => `
              <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-4">
                <div class="grid sm:grid-cols-2 gap-3">
                  ${input('Project name', `projects.${idx}.name`, p.name, 'text', 'Analytical Engine Simulator')}
                  ${input('Link', `projects.${idx}.link`, p.link, 'url', 'https://example.com')}
                </div>
                <div class="mt-3">${textarea(`projects.${idx}.description`, 'Description', p.description, 'What it does and your impact')}</div>
                <div class="mt-3">
                  <label class="text-sm font-medium">Tech stack</label>
                  <div class="flex flex-wrap gap-2 my-2">
                    ${(p.tech || []).map((t, i) => `
                      <span class="chip inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-100 dark:bg-slate-800 text-sm">
                        ${escapeHtml(t)}
                        <button data-action="remove-proj-tech" data-idx="${idx}" data-i="${i}" class="text-slate-500 hover:text-rose-600">✕</button>
                      </span>
                    `).join('')}
                  </div>
                  <div class="flex gap-2">
                    <input data-action="proj-tech-input" data-idx="${idx}" placeholder="Add tech and press Enter" class="flex-1 px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" />
                    <button data-action="add-proj-tech" data-idx="${idx}" class="px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium">Add</button>
                  </div>
                </div>
                <div class="mt-3 flex justify-end">
                  <button data-action="remove-project" data-idx="${idx}" class="text-sm px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-200">Remove</button>
                </div>
              </div>
            `).join('')}
          </div>
          <button data-action="add-project" class="mt-3 px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium">＋ Add project</button>
        `;
      }

      if (stepKey === 'certifications') {
        el.innerHTML = `
          ${commonHead('Certifications & Achievements', 'Add credentials that strengthen your profile.')}
          <div class="space-y-4">
            ${r.certifications.map((c, idx) => `
              <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-4 grid sm:grid-cols-3 gap-3">
                ${input('Name', `certifications.${idx}.name`, c.name, 'text', 'AWS Certified Developer')}
                ${input('Issuer', `certifications.${idx}.issuer`, c.issuer, 'text', 'Amazon Web Services')}
                ${input('Date', `certifications.${idx}.date`, c.date, 'month')}
                <div class="sm:col-span-3 flex justify-end">
                  <button data-action="remove-cert" data-idx="${idx}" class="text-sm px-3 py-2 rounded-xl bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-200">Remove</button>
                </div>
              </div>
            `).join('')}
          </div>
          <button data-action="add-cert" class="mt-3 px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 font-medium">＋ Add certification</button>
        `;
      }

      if (stepKey === 'customize') {
        el.innerHTML = `
          ${commonHead('Customize template', 'Choose a template, color and font.')}
          <div class="grid lg:grid-cols-3 gap-4">
            <div class="lg:col-span-2 rounded-2xl border border-slate-200 dark:border-slate-800 p-4">
              <label class="text-sm font-medium">Template</label>
              <div class="mt-3 grid sm:grid-cols-3 gap-3">
                ${['modern','classic','minimal'].map(t => `
                  <button data-action="set-template" data-t="${t}" class="group text-left rounded-2xl border ${r.template===t ? 'border-indigo-600 ring-2 ring-indigo-500/30' : 'border-slate-200 dark:border-slate-800'} p-3 hover:shadow">
                    <div class="aspect-[4/3] rounded-xl bg-slate-50 dark:bg-slate-950 overflow-hidden border border-slate-200 dark:border-slate-800">
                      <div class="scale-[0.35] origin-top-left w-[285%] h-[285%] pointer-events-none">
                        ${renderTemplateHTML({...r, template:t})}
                      </div>
                    </div>
                    <div class="mt-2 font-semibold capitalize">${t}</div>
                    <div class="text-xs text-slate-500">Clean and professional</div>
                  </button>
                `).join('')}
              </div>
            </div>
            <div class="rounded-2xl border border-slate-200 dark:border-slate-800 p-4 grid gap-4">
              <div>
                <label class="text-sm font-medium">Primary color</label>
                <div class="mt-2 flex items-center gap-3">
                  <input type="color" data-field="theme" value="${r.theme}" class="h-11 w-14 rounded-xl border border-slate-300 dark:border-slate-700 p-1 bg-white dark:bg-slate-950" />
                  <input data-field="theme" value="${r.theme}" class="flex-1 px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950" />
                </div>
              </div>
              <div>
                <label class="text-sm font-medium">Font</label>
                <select data-field="font" class="mt-2 w-full px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950">
                  <option ${r.font==='Inter' ? 'selected' : ''}>Inter</option>
                  <option ${r.font==='Merriweather' ? 'selected' : ''}>Merriweather</option>
                </select>
              </div>
              <div class="text-xs text-slate-500">Tip: high-contrast colors print better.</div>
            </div>
          </div>
        `;
      }

      attachFormHandlers();
    };

    const input = (label, field, value='', type='text', placeholder='', required=false, hint='') => `
      <div class="grid gap-1.5">
        <label class="text-sm font-medium">${label} ${required ? '<span class="text-rose-600">*</span>' : ''}</label>
        <input data-field="${field}" type="${type}" value="${escapeAttr(value)}" placeholder="${escapeAttr(placeholder)}" ${required ? 'required' : ''} class="px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950 focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        ${hint ? `<p class="text-xs text-slate-500">${hint}</p>` : ''}
      </div>
    `;
    const textarea = (field, label, value='', placeholder='') => `
      <div class="grid gap-1.5">
        <label class="text-sm font-medium">${label}</label>
        <textarea data-field="${field}" rows="3" placeholder="${escapeAttr(placeholder)}" class="px-4 py-3 rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-950">${escapeHtml(value)}</textarea>
      </div>
    `;

    // ---------- Templates ----------
    const renderTemplateHTML = (r) => {
      const primary = r.theme || 'var(--primary)';
      const fontClass = r.font === 'Merriweather' ? 'font-serif' : 'font-sans';
      if (r.template === 'classic') return templateClassic(r, primary, fontClass);
      if (r.template === 'minimal') return templateMinimal(r, primary, fontClass);
      return templateModern(r, primary, fontClass);
    };

    const templateModern = (r, primary, fontClass) => {
      const p = r.personal;
      return `
        <div class="${fontClass} text-[13px] leading-[1.5] text-slate-800" style="--primary:${primary}">
          <div class="px-8 pt-8 pb-6 bg-slate-900 text-white">
            <div class="flex items-start gap-5">
              ${p.photo ? `<img src="${p.photo}" class="h-20 w-20 rounded-2xl object-cover border-2 border-white/20" />` : `<div class="h-20 w-20 rounded-2xl bg-white/10 grid place-items-center text-2xl font-black">${(p.fullName||' ').split(' ').map(s=>s[0]).slice(0,2).join('')}</div>`}
              <div class="flex-1">
                <div class="text-[28px] font-extrabold tracking-tight">${escapeHtml(p.fullName || 'Your Name')}</div>
                <div class="text-white/80 mt-1">${escapeHtml(p.email)} • ${escapeHtml(p.phone)} • ${escapeHtml(p.address)}${p.linkedin ? ` • ${escapeHtml(p.linkedin)}` : ''}</div>
              </div>
            </div>
          </div>
          <div class="px-8 py-6">
            ${p.summary ? `<p class="text-slate-700">${escapeHtml(p.summary)}</p>` : ''}
            <div class="mt-6 grid grid-cols-1 md:grid-cols-3 gap-6">
              <div class="md:col-span-2">
                <h3 class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-3">Experience</h3>
                <div class="space-y-4">
                  ${r.experience.map(e => `
                    <div>
                      <div class="flex items-baseline justify-between gap-3">
                        <div class="font-semibold">${escapeHtml(e.role || 'Role')} — ${escapeHtml(e.company || 'Company')}</div>
                        <div class="text-slate-500 text-[11px]">${fmtDate(e.start)} – ${fmtDate(e.end)}</div>
                      </div>
                      <div class="mt-1 whitespace-pre-line text-slate-700">${escapeHtml(e.description || '')}</div>
                    </div>
                  `).join('')}
                </div>
                <h3 class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mt-6 mb-3">Projects</h3>
                <div class="space-y-3">
                  ${r.projects.map(p => `
                    <div>
                      <div class="font-semibold">${escapeHtml(p.name)} ${p.link ? `<a class="text-[var(--primary)]" href="${escapeAttr(p.link)}">${escapeHtml(p.link)}</a>` : ''}</div>
                      <div class="text-slate-700">${escapeHtml(p.description)}</div>
                      ${p.tech?.length ? `<div class="mt-1 text-[11px] text-slate-500">Tech: ${p.tech.map(escapeHtml).join(', ')}</div>` : ''}
                    </div>
                  `).join('')}
                </div>
              </div>
              <div>
                <h3 class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-3">Skills</h3>
                <div class="flex flex-wrap gap-2">
                  ${r.skills.map(s => `<span class="px-2.5 py-1 rounded-full text-white" style="background:var(--primary)">${escapeHtml(s)}</span>`).join('')}
                </div>
                <h3 class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mt-6 mb-3">Education</h3>
                <div class="space-y-3">
                  ${r.education.map(e => `
                    <div>
                      <div class="font-semibold">${escapeHtml(e.degree || 'Degree')} — ${escapeHtml(e.school || 'School')}</div>
                      <div class="text-[11px] text-slate-500">${fmtDate(e.start)} – ${fmtDate(e.end)}</div>
                      <div class="text-slate-700">${escapeHtml(e.description || '')}</div>
                    </div>
                  `).join('')}
                </div>
                <h3 class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mt-6 mb-3">Certifications</h3>
                <ul class="list-disc pl-5 text-slate-700">
                  ${r.certifications.map(c => `<li>${escapeHtml(c.name)} — ${escapeHtml(c.issuer)} (${fmtDate(c.date)})</li>`).join('')}
                </ul>
              </div>
            </div>
          </div>
        </div>
      `;
    };

    const templateClassic = (r, primary, fontClass) => {
      const p = r.personal;
      return `
        <div class="${fontClass} text-[13px] leading-[1.55] text-slate-800" style="--primary:${primary}">
          <div class="grid grid-cols-3">
            <aside class="col-span-1 bg-slate-100 p-6">
              ${p.photo ? `<img src="${p.photo}" class="h-28 w-28 rounded-xl object-cover mb-4 border border-slate-300" />` : ''}
              <div class="text-[22px] font-extrabold">${escapeHtml(p.fullName || 'Your Name')}</div>
              <div class="mt-2 text-slate-700 text-[12px]">${escapeHtml(p.email)}<br>${escapeHtml(p.phone)}<br>${escapeHtml(p.address)}${p.linkedin ? `<br>${escapeHtml(p.linkedin)}` : ''}</div>
              <div class="mt-6">
                <div class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-2">Skills</div>
                <div class="flex flex-wrap gap-1.5">
                  ${r.skills.map(s => `<span class="px-2 py-0.5 rounded bg-white border border-slate-300 text-[11px]">${escapeHtml(s)}</span>`).join('')}
                </div>
              </div>
              <div class="mt-6">
                <div class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-2">Education</div>
                ${r.education.map(e => `
                  <div class="mb-3">
                    <div class="font-semibold">${escapeHtml(e.degree)}</div>
                    <div class="text-[12px]">${escapeHtml(e.school)}</div>
                    <div class="text-[11px] text-slate-500">${fmtDate(e.start)} – ${fmtDate(e.end)}</div>
                  </div>
                `).join('')}
              </div>
            </aside>
            <main class="col-span-2 p-8">
              ${p.summary ? `<p class="text-slate-700 border-l-4 pl-4" style="border-color:var(--primary)">${escapeHtml(p.summary)}</p>` : ''}
              <div class="mt-6">
                <div class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-3">Experience</div>
                ${r.experience.map(e => `
                  <div class="mb-4">
                    <div class="flex justify-between">
                      <div class="font-semibold">${escapeHtml(e.role)} — ${escapeHtml(e.company)}</div>
                      <div class="text-[11px] text-slate-500">${fmtDate(e.start)} – ${fmtDate(e.end)}</div>
                    </div>
                    <div class="text-slate-700 whitespace-pre-line">${escapeHtml(e.description)}</div>
                  </div>
                `).join('')}
              </div>
              <div class="mt-6">
                <div class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-3">Projects</div>
                ${r.projects.map(p => `
                  <div class="mb-3">
                    <div class="font-semibold">${escapeHtml(p.name)} ${p.link ? `<span class="text-[var(--primary)]">${escapeHtml(p.link)}</span>` : ''}</div>
                    <div class="text-slate-700">${escapeHtml(p.description)}</div>
                    ${p.tech?.length ? `<div class="text-[11px] text-slate-500">Tech: ${p.tech.map(escapeHtml).join(', ')}</div>` : ''}
                  </div>
                `).join('')}
              </div>
              <div class="mt-6">
                <div class="uppercase tracking-widest text-[11px] font-bold text-slate-500 mb-3">Certifications</div>
                <ul class="list-disc pl-5 text-slate-700">
                  ${r.certifications.map(c => `<li>${escapeHtml(c.name)} — ${escapeHtml(c.issuer)} (${fmtDate(c.date)})</li>`).join('')}
                </ul>
              </div>
            </main>
          </div>
        </div>
      `;
    };

    const templateMinimal = (r, primary, fontClass) => {
      const p = r.personal;
      return `
        <div class="${fontClass} text-[13px] leading-[1.6] text-slate-800" style="--primary:${primary}">
          <div class="px-8 pt-8">
            <div class="text-[30px] font-black tracking-tight">${escapeHtml(p.fullName || 'Your Name')}</div>
            <div class="text-slate-600">${[p.email, p.phone, p.address, p.linkedin].filter(Boolean).map(escapeHtml).join(' • ')}</div>
            <div class="mt-3 h-1 w-24 rounded-full" style="background:var(--primary)"></div>
          </div>
          <div class="px-8 py-6">
            ${p.summary ? `<p class="text-slate-700">${escapeHtml(p.summary)}</p>` : ''}
            <div class="mt-6">
              <div class="text-[11px] uppercase tracking-widest font-bold text-slate-500 mb-2">Experience</div>
              ${r.experience.map(e => `
                <div class="mb-4">
                  <div class="flex justify-between gap-3">
                    <div class="font-semibold">${escapeHtml(e.role)} @ ${escapeHtml(e.company)}</div>
                    <div class="text-[11px] text-slate-500">${fmtDate(e.start)} – ${fmtDate(e.end)}</div>
                  </div>
                  <div class="text-slate-700 whitespace-pre-line">${escapeHtml(e.description)}</div>
                </div>
              `).join('')}
            </div>
            <div class="grid grid-cols-2 gap-6">
              <div>
                <div class="text-[11px] uppercase tracking-widest font-bold text-slate-500 mb-2">Education</div>
                ${r.education.map(e => `
                  <div class="mb-3">
                    <div class="font-semibold">${escapeHtml(e.degree)}</div>
                    <div class="text-slate-700">${escapeHtml(e.school)}</div>
                    <div class="text-[11px] text-slate-500">${fmtDate(e.start)} – ${fmtDate(e.end)}</div>
                  </div>
                `).join('')}
                <div class="text-[11px] uppercase tracking-widest font-bold text-slate-500 mt-4 mb-2">Certifications</div>
                <ul class="list-disc pl-5 text-slate-700">
                  ${r.certifications.map(c => `<li>${escapeHtml(c.name)} — ${escapeHtml(c.issuer)} (${fmtDate(c.date)})</li>`).join('')}
                </ul>
              </div>
              <div>
                <div class="text-[11px] uppercase tracking-widest font-bold text-slate-500 mb-2">Skills</div>
                <div class="flex flex-wrap gap-2">
                  ${r.skills.map(s => `<span class="px-2.5 py-1 rounded-full bg-slate-100 border border-slate-200 text-[12px]">${escapeHtml(s)}</span>`).join('')}
                </div>
                <div class="text-[11px] uppercase tracking-widest font-bold text-slate-500 mt-4 mb-2">Projects</div>
                ${r.projects.map(p => `
                  <div class="mb-3">
                    <div class="font-semibold">${escapeHtml(p.name)} ${p.link ? `<span class="text-[var(--primary)]">${escapeHtml(p.link)}</span>` : ''}</div>
                    <div class="text-slate-700">${escapeHtml(p.description)}</div>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        </div>
      `;
    };

    // ---------- Preview ----------
    const renderPreview = () => {
      const holder = $('#resume-preview');
      if (!holder || !state.currentResume) return;
      holder.innerHTML = renderTemplateHTML(state.currentResume);
      holder.style.setProperty('--primary', state.currentResume.theme);
      holder.className = state.currentResume.font === 'Merriweather' ? 'font-serif' : 'font-sans';
    };
    const renderPreviewDebounced = debounce(renderPreview, 200);

    const renderSaveIndicator = () => {
      const el = $('#save-indicator');
      if (!el) return;
      el.textContent = state.saveStatus === 'saving' ? 'Saving…' : (state.saveStatus === 'error' ? 'Error' : 'Saved');
      el.className = `text-xs px-2 py-1 rounded-lg ${state.saveStatus==='saving' ? 'bg-amber-50 dark:bg-amber-950/40 text-amber-700 dark:text-amber-200' : state.saveStatus==='error' ? 'bg-rose-50 dark:bg-rose-950/50 text-rose-700 dark:text-rose-200' : 'bg-emerald-50 dark:bg-emerald-950/40 text-emerald-700 dark:text-emerald-200'}`;
    };

    // ---------- Event Handling ----------
    const attachGlobalHandlers = () => {
      // Header toggles
      $$('[data-action="menu-toggle"]').forEach(b => b.addEventListener('click', () => {
        $('#mobile-menu').classList.toggle('hidden');
      }));
      $$('[data-action="toggle-dark"]').forEach(b => b.addEventListener('click', () => {
        state.dark = !state.dark; saveLocal('rc_dark', state.dark); render();
      }));
      $$('[data-action="logout"]').forEach(b => b.addEventListener('click', logout));
      $$('[data-action="go-dashboard"]').forEach(b => b.addEventListener('click', () => { state.view='dashboard'; render(); }));

      // Auth
      const authForm = $('#auth-form');
      if (authForm) {
        authForm.addEventListener('submit', (e) => {
          e.preventDefault();
          const email = authForm.email.value.trim();
          const password = authForm.password.value;
          handleLogin(email, password);
        });
        $('[data-action="signup"]').addEventListener('click', () => {
          const email = authForm.email.value.trim();
          const password = authForm.password.value;
          if (password.length < 6) return showToast('Password must be at least 6 characters.', 'error');
          handleSignup(email, password);
        });
        $('[data-action="google-login"]').addEventListener('click', handleGoogleLogin);
        $('[data-action="toggle-pass"]').addEventListener('click', (e) => {
          const input = authForm.password;
          const showing = input.type === 'text';
          input.type = showing ? 'password' : 'text';
          e.target.textContent = showing ? 'Show' : 'Hide';
        });
        $('[data-action="demo-login"]').addEventListener('click', () => {
          handleSignup(`demo_${Math.floor(Math.random()*1000)}@example.com`, 'demo1234');
        });
        $('[data-action="scroll-auth"]').addEventListener('click', () => {
          document.getElementById('auth-card').scrollIntoView({ behavior:'smooth', block:'start' });
        });
      }

      // Dashboard actions
      $$('[data-action="new-resume"]').forEach(b => b.addEventListener('click', () => {
        const r = defaultResume('Untitled Resume');
        state.currentResume = r;
        state.resumes.unshift(r); persistResumes();
        state.view = 'builder'; state.step = 0; render();
      }));
      $$('[data-action="sample-resume"]').forEach(b => b.addEventListener('click', () => {
        const r = sampleData(); state.currentResume = r; state.resumes.unshift(r); persistResumes();
        state.view='builder'; state.step=0; render();
        showToast('Loaded a sample resume. Customize it!');
      }));
      $$('[data-action="edit-resume"]').forEach(b => b.addEventListener('click', () => {
        const id = b.dataset.id;
        const r = state.resumes.find(x => x.id === id);
        if (r) { state.currentResume = JSON.parse(JSON.stringify(r)); state.view='builder'; state.step=0; render(); }
      }));
      $$('[data-action="duplicate-resume"]').forEach(b => b.addEventListener('click', () => {
        const id = b.dataset.id;
        const r = state.resumes.find(x => x.id === id);
        if (!r) return;
        const copy = JSON.parse(JSON.stringify(r));
        copy.id = uid(); copy.title = r.title + ' (copy)'; copy.updatedAt = new Date().toISOString();
        state.resumes.unshift(copy); persistResumes(); render();
        showToast('Duplicated resume.');
      }));
      let pendingDeleteId = null;
      $$('[data-action="delete-resume"]').forEach(b => b.addEventListener('click', () => {
        pendingDeleteId = b.dataset.id;
        $('#modal-root').classList.remove('hidden'); $('#modal-root').classList.add('flex');
      }));
      $('[data-action="modal-cancel"]')?.addEventListener('click', () => {
        $('#modal-root').classList.add('hidden'); $('#modal-root').classList.remove('flex'); pendingDeleteId = null;
      });
      $('[data-action="modal-confirm"]')?.addEventListener('click', () => {
        if (pendingDeleteId) {
          state.resumes = state.resumes.filter(r => r.id !== pendingDeleteId);
          persistResumes(); render();
          showToast('Resume deleted.');
        }
        $('#modal-root').classList.add('hidden'); $('#modal-root').classList.remove('flex'); pendingDeleteId = null;
      });
      $$('[data-action="download-resume"]').forEach(b => b.addEventListener('click', async () => {
        const id = b.dataset.id;
        const r = state.resumes.find(x => x.id === id);
        if (!r) return;
        await exportPdfForResume(r);
      }));

      // Builder actions
      const titleInput = $('#resume-title');
      if (titleInput) {
        titleInput.addEventListener('input', (e) => {
          state.currentResume.title = e.target.value || 'Untitled Resume';
          updateResumeTimestamp(); autoSave();
        });
      }
      $$('[data-action="go-step"]').forEach(b => b.addEventListener('click', () => {
        state.step = parseInt(b.dataset.step, 10); render();
      }));
      $('[data-action="prev-step"]')?.addEventListener('click', () => { if (state.step > 0) { state.step--; render(); } });
      $('[data-action="next-step"]')?.addEventListener('click', () => {
        if (state.step < steps.length - 1) { state.step++; render(); }
        else { state.view = 'dashboard'; render(); showToast('All set! Your resume is saved.'); }
      });
      $('[data-action="export-pdf"]')?.addEventListener('click', () => exportPdfForResume(state.currentResume));
      $('[data-action="print-resume"]')?.addEventListener('click', () => window.print());
      $('[data-action="linkedin-import"]')?.addEventListener('click', () => {
        const sample = sampleData();
        state.currentResume.personal = sample.personal;
        state.currentResume.experience = sample.experience.slice(0,2);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
        showToast('Imported sample LinkedIn data (mock).');
      });
      $('[data-action="toggle-suggestions"]')?.addEventListener('click', () => {
        state.suggestionsOpen = !state.suggestionsOpen;
        showToast(state.suggestionsOpen ? 'Suggestions on' : 'Suggestions off');
      });
    };

    const attachFormHandlers = () => {
      // Generic field binding
      $$('#form-step [data-field]').forEach(el => {
        const handler = (e) => {
          setByPath(state.currentResume, el.dataset.field, el.type === 'checkbox' ? el.checked : e.target.value);
          updateResumeTimestamp(); autoSave(); renderPreviewDebounced();
        };
        el.addEventListener('input', handler);
        el.addEventListener('change', handler);
      });

      // Photo upload
      const photoInput = $('[data-action="upload-photo"]');
      if (photoInput) {
        photoInput.addEventListener('change', (e) => {
          const file = e.target.files[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = () => {
            state.currentResume.personal.photo = reader.result;
            updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
          };
          reader.readAsDataURL(file);
        });
      }

      // Experience add/remove
      $('[data-action="add-experience"]')?.addEventListener('click', () => {
        state.currentResume.experience.push({ id: uid(), company: '', role: '', start: '', end: '', description: '' });
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      });
      $$('[data-action="remove-experience"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx, 10);
        state.currentResume.experience.splice(idx, 1);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));
      $$('[data-action="suggest-bullets"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx,10);
        const suggestions = [
          '• Shipped feature X, increasing activation by 18% in 2 months.',
          '• Led a cross-functional team of 5; improved release cadence from 4 to 2 weeks.',
          '• Reduced API latency by 35% through caching and query optimization.'
        ].join('\n');
        const cur = state.currentResume.experience[idx].description || '';
        state.currentResume.experience[idx].description = (cur ? cur + '\n' : '') + suggestions;
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
        showToast('Added suggested bullets.');
      }));

      // Education
      $('[data-action="add-education"]')?.addEventListener('click', () => {
        state.currentResume.education.push({ id: uid(), school: '', degree: '', start: '', end: '', description: '' });
        updateResumeTimestamp(); autoSave(); renderFormStep();
      });
      $$('[data-action="remove-education"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx, 10);
        state.currentResume.education.splice(idx, 1);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));

      // Skills
      const skillInput = $('#skill-input');
      const addSkill = () => {
        if (!skillInput) return;
        const val = skillInput.value.trim();
        if (!val) return;
        const parts = val.split(',').map(s => s.trim()).filter(Boolean);
        state.currentResume.skills.push(...parts);
        skillInput.value = '';
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      };
      $('[data-action="add-skill"]')?.addEventListener('click', addSkill);
      skillInput?.addEventListener('keydown', (e) => { if (e.key === 'Enter') { e.preventDefault(); addSkill(); } });
      $$('[data-action="remove-skill"]').forEach(b => b.addEventListener('click', () => {
        const i = parseInt(b.dataset.i,10);
        state.currentResume.skills.splice(i,1);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));
      $('[data-action="suggest-skills"]')?.addEventListener('click', () => {
        const suggestions = ['TypeScript','React','Node.js','SQL','System Design','Communication','Leadership'];
        const set = new Set(state.currentResume.skills);
        suggestions.forEach(s => set.add(s));
        state.currentResume.skills = Array.from(set);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
        showToast('Added suggested skills.');
      });

      // Projects
      $('[data-action="add-project"]')?.addEventListener('click', () => {
        state.currentResume.projects.push({ id: uid(), name: '', link: '', description: '', tech: [] });
        updateResumeTimestamp(); autoSave(); renderFormStep();
      });
      $$('[data-action="remove-project"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx,10);
        state.currentResume.projects.splice(idx,1);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));
      $$('[data-action="add-proj-tech"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx,10);
        const input = $(`[data-action="proj-tech-input"][data-idx="${idx}"]`);
        const val = (input.value || '').trim();
        if (!val) return;
        state.currentResume.projects[idx].tech.push(val);
        input.value = ''; updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));
      $$('[data-action="proj-tech-input"]').forEach(inp => inp.addEventListener('keydown', (e) => {
        if (e.key === 'Enter') { e.preventDefault(); const idx = parseInt(inp.dataset.idx,10); $(`[data-action="add-proj-tech"][data-idx="${idx}"]`).click(); }
      }));
      $$('[data-action="remove-proj-tech"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx,10); const i = parseInt(b.dataset.i,10);
        state.currentResume.projects[idx].tech.splice(i,1);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));

      // Certifications
      $('[data-action="add-cert"]')?.addEventListener('click', () => {
        state.currentResume.certifications.push({ id: uid(), name: '', issuer: '', date: '' });
        updateResumeTimestamp(); autoSave(); renderFormStep();
      });
      $$('[data-action="remove-cert"]').forEach(b => b.addEventListener('click', () => {
        const idx = parseInt(b.dataset.idx,10);
        state.currentResume.certifications.splice(idx,1);
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
      }));

      // Customize
      $$('[data-action="set-template"]').forEach(b => b.addEventListener('click', () => {
        state.currentResume.template = b.dataset.t;
        updateResumeTimestamp(); autoSave(); renderPreviewDebounced(); renderFormStep();
      }));

      // Suggest summary
      $('[data-action="suggest-summary"]')?.addEventListener('click', () => {
        const s = 'Results-driven software engineer with 5+ years building scalable web apps. Passionate about clean architecture, performance, and delightful UX. Proven track record of leading projects from concept to launch.';
        state.currentResume.personal.summary = s;
        updateResumeTimestamp(); autoSave(); renderFormStep(); renderPreviewDebounced();
        showToast('Suggested summary added.');
      });
    };

    // ---------- Helpers ----------
    const setByPath = (obj, path, value) => {
      const parts = path.split('.');
      let cur = obj;
      for (let i=0;i<parts.length-1;i++) {
        const p = parts[i];
        const idx = Number(p);
        if (!isNaN(idx)) cur = cur[idx];
        else {
          if (!(p in cur)) cur[p] = {};
          cur = cur[p];
        }
      }
      const last = parts[parts.length-1];
      const idx = Number(last);
      if (!isNaN(idx)) cur[idx] = value; else cur[last] = value;
    };

    const escapeHtml = (str='') => String(str).replace(/[&<>"']/g, s => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[s]));
    const escapeAttr = (str='') => escapeHtml(str).replace(/"/g,'&quot;');

    const sampleData = () => {
      const r = defaultResume('Ada Lovelace — Sample');
      r.template = 'modern'; r.theme = '#7c3aed'; r.font = 'Inter';
      r.personal = {
        fullName: 'Ada Lovelace',
        email: 'ada@history.com',
        phone: '+44 20 7946 0958',
        address: 'London, UK',
        linkedin: 'https://linkedin.com/in/adalovelace',
        summary: 'Mathematician and writer known for work on the Analytical Engine. Passionate about translating complex ideas into clear, actionable designs.',
        photo: ''
      };
      r.experience = [
        { id: uid(), company: 'Analytical Engine Project', role: 'Consulting Mathematician', start: '1842-06', end: '1843-08', description: '• Published the first algorithm intended for machine processing.\n• Collaborated with Charles Babbage to refine concepts and notation.' },
        { id: uid(), company: 'Self-directed Research', role: 'Researcher', start: '1840-01', end: '', description: '• Authored notes on computation and looping.\n• Advocated for machines beyond calculation.' }
      ];
      r.education = [
        { id: uid(), school: 'Private Tutors', degree: 'Mathematics & Science', start: '1828-01', end: '1834-12', description: 'Focused on mathematics; mentorship from Mary Somerville.' }
      ];
      r.skills = ['Analytical thinking','Technical writing','Mathematics','Algorithms','Communication'];
      r.projects = [
        { id: uid(), name: 'Notes on the Analytical Engine', link: '', description: 'Detailed annotation of Menabrea’s memoir with original insights.', tech: ['Mathematics','Algorithms'] }
      ];
      r.certifications = [
        { id: uid(), name: 'Royal Society Recognition', issuer: 'Royal Society', date: '1843-01' }
      ];
      return r;
    };

    const exportPdfForResume = async (r) => {
      // Build a temporary offscreen container to render the chosen template
      const container = document.createElement('div');
      container.style.position = 'fixed'; container.style.left = '-10000px'; container.style.top = '0'; container.style.width = '794px'; container.style.background = '#fff';
      container.innerHTML = `<div class="${r.font === 'Merriweather' ? 'font-serif' : 'font-sans'}">${renderTemplateHTML(r)}</div>`;
      document.body.appendChild(container);
      const opt = {
        margin:       0,
        filename:     `${(r.title || 'resume').replace(/\s+/g,'_')}.pdf`,
        image:        { type: 'jpeg', quality: 0.98 },
        html2canvas:  { scale: 2, useCORS: true, backgroundColor: '#ffffff' },
        jsPDF:        { unit: 'mm', format: 'a4', orientation: 'portrait' }
      };
      try {
        if (!window.html2pdf) throw new Error('PDF engine not loaded');
        await window.html2pdf().set(opt).from(container).save();
        showToast('PDF exported.');
      } catch (err) {
        console.error(err);
        showToast('Could not export PDF. Please try again.', 'error');
      } finally {
        container.remove();
      }
    };

    // ---------- Init ----------
    const init = () => {
      state.dark = loadLocal('rc_dark', window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches);
      state.resumes = loadResumes();
      render();
    };

    document.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
