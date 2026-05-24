import React, { useState, useEffect, useMemo, useRef } from 'react';
import { Play, Square, Pause, Plus, Clock, BarChart3, History, Save, Wifi, WifiOff, Trash2, Download, Settings, DollarSign, Filter, Briefcase, Target, RefreshCw, CalendarDays, Timer, Printer, AlertTriangle, Sprout, ExternalLink, HelpCircle, Flame, ChevronRight, Zap, Moon, Sun, Edit, X, Check } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, onSnapshot, addDoc, deleteDoc, doc, updateDoc, setDoc } from 'firebase/firestore';

// הגדרות פיירבייס האישיות שלך - מוטמעות ישירות בקוד
const firebaseConfig = {
  apiKey: "AIzaSyBf5zMVfWBS7-9iYnDOErGFn_fSbNhOeHU",
  authDomain: "work-time-1f982.firebaseapp.com",
  projectId: "work-time-1f982",
  storageBucket: "work-time-1f982.firebasestorage.app",
  messagingSenderId: "867740761266",
  appId: "1:867740761266:web:8b798bdbb2fa918874ddab",
  measurementId: "G-0ZJ77L4VW0"
};

const appIdentifier = typeof __app_id !== 'undefined' ? __app_id : 'job-timer-app';

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

export default function App() {
  const [user, setUser] = useState(null);
  const [entries, setEntries] = useState([]);
  
  // הגדרות משתמש
  const [settings, setSettings] = useState({
    projects: [
      { id: '1', name: 'סדר כללי', rate: 0, currency: 'ILS' },
      { id: '2', name: 'כולל בוקר', rate: 40, currency: 'ILS' },
      { id: '3', name: 'כולל ערב (מלגת חו"ל)', rate: 15, currency: 'USD' }
    ],
    taskTypes: ['סדר כללי', 'חברותא', 'עיון', 'בקיאות', 'חזרה', 'שיעור'],
    exchangeRates: { usd: 3.75, eur: 4.00 },
    goals: []
  });
  
  // === מצב הטיימר הראשי ===
  const [activeTimer, setActiveTimer] = useState(null);
  const [currentProject, setCurrentProject] = useState('');
  const [currentTaskType, setCurrentTaskType] = useState('סדר כללי');
  const [currentDesc, setCurrentDesc] = useState('');
  const [now, setNow] = useState(Date.now());
  const [liveTime, setLiveTime] = useState(new Date());
  
  // === מצב התמדה (Pomodoro) ===
  const [isFocusModalOpen, setIsFocusModalOpen] = useState(false);
  const [focusState, setFocusState] = useState({
    active: false,
    mode: 'work', // 'work', 'shortBreak', 'longBreak'
    timeLeft: 45 * 60,
    workDuration: 45,
    shortBreakDuration: 5,
    longBreakDuration: 15,
    completedPomodoros: 0
  });
  const focusIntervalRef = useRef(null);

  // === מצב הזנה ידנית ===
  const [isManualMode, setIsManualMode] = useState(false);
  const [manualData, setManualData] = useState({
    date: new Date().toISOString().split('T')[0],
    startTime: '09:00',
    endTime: '13:00',
  });

  // === מצב עריכה בהיסטוריה ===
  const [editingId, setEditingId] = useState(null);
  const [editForm, setEditForm] = useState({ date: '', startTime: '', endTime: '' });

  // סינונים ומצבי מערכת
  const [filters, setFilters] = useState({ project: 'all', status: 'all' });
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  const [activeTab, setActiveTab] = useState('timer'); // timer, dashboard, history, settings, help
  const [toastMessage, setToastMessage] = useState(null);
  const [showDeleteWarning, setShowDeleteWarning] = useState(false);
  const [isDarkMode, setIsDarkMode] = useState(() => {
    const saved = localStorage.getItem('jobTimer-theme-dark');
    return saved !== null ? JSON.parse(saved) : true;
  });

  // 3D Tilt Effect Ref
  const timerCardRef = useRef(null);

  useEffect(() => {
    localStorage.setItem('jobTimer-theme-dark', JSON.stringify(isDarkMode));
  }, [isDarkMode]);

  // סגנונות 3D ו-Glassmorphism (CSS)
  const customStyles = `
    @import url('https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;600;800;900&display=swap');
    
    body {
      font-family: 'Heebo', sans-serif;
      background-color: #0f172a;
    }

    /* Animated Dark Aurora Background */
    .animated-bg {
      background: linear-gradient(-45deg, #020617, #0f172a, #1e1b4b, #0f172a);
      background-size: 400% 400%;
      animation: gradientBG 20s ease infinite;
    }
    @keyframes gradientBG {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* Glassmorphism Panels */
    .glass-panel {
      background: rgba(30, 41, 59, 0.4);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255, 255, 255, 0.08);
      box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.3);
    }
    
    .glass-input {
      background: rgba(15, 23, 42, 0.6);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: white;
    }
    .glass-input:focus {
      background: rgba(30, 41, 59, 0.8);
      border-color: #6366f1;
      outline: none;
      box-shadow: 0 0 15px rgba(99, 102, 241, 0.3);
    }

    /* --- מנגנון מצב בהיר: עיצוב מחדש לחלוטין - נקי ובהיר --- */
    .theme-light { background-color: #f8fafc; color: #0f172a; }
    .theme-light .animated-bg {
      background: linear-gradient(-45deg, #f0f9ff, #e0f2fe, #f1f5f9, #f8fafc);
      background-size: 400% 400%;
    }
    
    .theme-light .glass-panel {
      background: rgba(255, 255, 255, 0.95) !important;
      border: 1px solid #e2e8f0 !important;
      box-shadow: 0 10px 40px -10px rgba(0, 0, 0, 0.08) !important;
    }
    
    .theme-light .text-white { color: #0f172a !important; }
    .theme-light [class*="text-slate-100"], .theme-light [class*="text-slate-200"], .theme-light [class*="text-slate-300"] { color: #1e293b !important; }
    .theme-light [class*="text-slate-400"], .theme-light [class*="text-slate-500"] { color: #475569 !important; }
    
    .theme-light [class*="text-indigo-200"], .theme-light [class*="text-indigo-300"], .theme-light [class*="text-indigo-400"] { color: #4338ca !important; }
    .theme-light [class*="text-emerald-200"], .theme-light [class*="text-emerald-300"], .theme-light [class*="text-emerald-400"] { color: #059669 !important; }
    .theme-light [class*="text-purple-200"], .theme-light [class*="text-purple-300"], .theme-light [class*="text-purple-400"] { color: #7e22ce !important; }
    .theme-light [class*="text-amber-200"], .theme-light [class*="text-amber-300"], .theme-light [class*="text-amber-400"] { color: #d97706 !important; }
    .theme-light [class*="text-rose-200"], .theme-light [class*="text-rose-300"], .theme-light [class*="text-rose-400"] { color: #e11d48 !important; }
    
    .theme-light .glass-input {
      background: #ffffff !important;
      border: 1px solid #cbd5e1 !important;
      color: #0f172a !important;
      box-shadow: inset 0 1px 2px rgba(0,0,0,0.05) !important;
    }
    .theme-light .glass-input:focus { border-color: #6366f1 !important; box-shadow: 0 0 0 3px rgba(99,102,241,0.2) !important; }
    .theme-light .glass-input::placeholder { color: #94a3b8 !important; }
    
    .theme-light [class*="bg-black/"] { background-color: #f1f5f9 !important; border-color: #e2e8f0 !important; }
    .theme-light [class*="bg-white/"] { background-color: #ffffff !important; border-color: #e2e8f0 !important; }
    .theme-light [class*="hover:bg-white/"]:hover { background-color: #f8fafc !important; }
    .theme-light [class*="border-white/"] { border-color: #e2e8f0 !important; }
    
    .theme-light option { background-color: #ffffff !important; color: #0f172a !important; }
    
    .theme-light .text-3d { text-shadow: 0 1px 2px rgba(0,0,0,0.05), 0 1px 0 rgba(255,255,255,1) !important; }
    .theme-light .drop-shadow-2xl { filter: drop-shadow(0 10px 15px rgba(0,0,0,0.05)) !important; }
    
    .theme-light [class*="bg-emerald-500/"] { background-color: #d1fae5 !important; border-color: #10b981 !important; color: #047857 !important;}
    .theme-light [class*="bg-indigo-500/"] { background-color: #e0e7ff !important; border-color: #6366f1 !important; color: #4338ca !important;}
    .theme-light [class*="bg-rose-500/"] { background-color: #ffe4e6 !important; border-color: #f43f5e !important; color: #be123c !important;}
    .theme-light [class*="bg-amber-500/"] { background-color: #fef3c7 !important; border-color: #f59e0b !important; color: #b45309 !important;}
    .theme-light [class*="bg-purple-500/"] { background-color: #f3e8ff !important; border-color: #a855f7 !important; color: #7e22ce !important;}
    
    .theme-light [class*="bg-slate-900/80"] { background-color: rgba(255, 255, 255, 0.8) !important; backdrop-filter: blur(15px); }
    .theme-light [class*="bg-indigo-900/40"] { background-color: #e0e7ff !important; border-color: #c7d2fe !important; }
    .theme-light [class*="bg-rose-950/40"] { background-color: #fff1f2 !important; border-color: #fecdd3 !important; }
    
    .theme-light th { color: #475569 !important; border-bottom: 2px solid #cbd5e1 !important; background: #f8fafc !important; }
    .theme-light tr { border-bottom: 1px solid #e2e8f0 !important; }
    .theme-light [class*="divide-white"] > :not([hidden]) ~ :not([hidden]) { border-color: #e2e8f0 !important; }

    /* Fix buttons to remain white text */
    .theme-light .bg-emerald-500.text-white, .theme-light .bg-indigo-600.text-white, .theme-light .bg-rose-600.text-white, .theme-light .bg-amber-500.text-white, .theme-light [class*="bg-gradient"].text-white,
    .theme-light .bg-emerald-500 .text-white, .theme-light .bg-indigo-600 .text-white, .theme-light .bg-rose-600 .text-white, .theme-light [class*="bg-gradient"] .text-white {
      color: #ffffff !important;
    }
    
    .theme-light .glow-active { box-shadow: 0 10px 40px rgba(16, 185, 129, 0.2), inset 0 0 0 2px rgba(16, 185, 129, 0.5) !important; border-color: transparent !important; }
    .theme-light .glow-paused { box-shadow: 0 10px 40px rgba(245, 158, 11, 0.2), inset 0 0 0 2px rgba(245, 158, 11, 0.5) !important; border-color: transparent !important; }

    /* 3D Float Animation */
    .float-3d {
      animation: float3d 6s ease-in-out infinite;
      transform-style: preserve-3d;
    }
    @keyframes float3d {
      0% { transform: translateY(0) rotateX(2deg) rotateY(0deg); }
      50% { transform: translateY(-15px) rotateX(-2deg) rotateY(10deg); }
      100% { transform: translateY(0) rotateX(2deg) rotateY(0deg); }
    }

    /* Pulse Glow */
    .glow-active {
      box-shadow: 0 0 40px rgba(16, 185, 129, 0.3), inset 0 0 20px rgba(16, 185, 129, 0.1);
      border: 1px solid rgba(16, 185, 129, 0.5);
    }
    .glow-paused {
      box-shadow: 0 0 40px rgba(245, 158, 11, 0.3), inset 0 0 20px rgba(245, 158, 11, 0.1);
      border: 1px solid rgba(245, 158, 11, 0.5);
    }

    /* Smooth transitions */
    .smooth-transition { transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
    
    /* 3D Text */
    .text-3d {
      text-shadow: 0 4px 10px rgba(0,0,0,0.5), 0 1px 1px rgba(255,255,255,0.2);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: rgba(0,0,0,0.1); border-radius: 10px; }
    ::-webkit-scrollbar-thumb { background: rgba(99, 102, 241, 0.5); border-radius: 10px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(99, 102, 241, 0.8); }

    /* Print Styles */
    @media print {
      body { background: white !important; color: black !important; }
      .no-print { display: none !important; }
      .print-only { display: block !important; }
      .glass-panel { background: white !important; border: none !important; box-shadow: none !important; }
      table { width: 100%; border-collapse: collapse; margin-top: 15px; font-size: 14px; }
      th, td { border: 1px solid #ddd; padding: 8px; text-align: right; color: black !important; }
      th { background-color: #f8fafc !important; font-weight: bold; -webkit-print-color-adjust: exact; }
    }
    @media screen { .print-only { display: none !important; } }
    .tabular-nums { font-variant-numeric: tabular-nums; }
  `;

  // 3D Tilt Logic for Timer Card
  const handleMouseMove = (e) => {
    if (!timerCardRef.current || isManualMode) return;
    const card = timerCardRef.current;
    const rect = card.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    
    const centerX = rect.width / 2;
    const centerY = rect.height / 2;
    
    const rotateX = ((y - centerY) / centerY) * -8; // Max 8 degrees
    const rotateY = ((x - centerX) / centerX) * 8;
    
    card.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale3d(1.02, 1.02, 1.02)`;
  };

  const handleMouseLeave = () => {
    if (!timerCardRef.current) return;
    const card = timerCardRef.current;
    card.style.transform = `perspective(1000px) rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)`;
  };

  // שעון זמן אמת
  useEffect(() => {
    const timer = setInterval(() => setLiveTime(new Date()), 1000);
    return () => clearInterval(timer);
  }, []);

  // אתחול נתונים נבחרים מההגדרות
  useEffect(() => {
    if (settings.projects.length > 0 && !currentProject) {
      setCurrentProject(settings.projects[0].name);
    }
  }, [settings]);

  // חיבור פיירבייס - התחברות אוטומטית ואנונימית לגנזך
  useEffect(() => {
    if (!auth) return;
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) { console.error("שגיאת התחברות לגנזך:", err); }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // שליפת נתונים
  useEffect(() => {
    if (!user || !db) return;

    // הגדרות
    const settingsRef = doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'config', 'userSettings');
    const unsubSettings = onSnapshot(settingsRef, (docSnap) => {
      if (docSnap.exists()) {
        const data = docSnap.data();
        setSettings(prev => ({
          ...prev, ...data,
          exchangeRates: data.exchangeRates || prev.exchangeRates,
          goals: data.goals || prev.goals
        }));
      } else {
        setDoc(settingsRef, settings);
      }
    }, (error) => console.error("Error fetching settings:", error));

    // רשומות זמנים
    const entriesRef = collection(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries');
    const unsubEntries = onSnapshot(entriesRef, (snapshot) => {
      const fetchedEntries = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      fetchedEntries.sort((a, b) => b.startTime - a.startTime);
      setEntries(fetchedEntries);
    }, (error) => console.error("Error fetching entries:", error));

    return () => { unsubSettings(); unsubEntries(); };
  }, [user]);

  // שעון עצר ראשי
  useEffect(() => {
    const interval = setInterval(() => {
      if (activeTimer && !activeTimer.isPaused) setNow(Date.now());
    }, 1000);
    return () => clearInterval(interval);
  }, [activeTimer]);

  // ניהול רשת
  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    return () => { window.removeEventListener('online', handleOnline); window.removeEventListener('offline', handleOffline); };
  }, []);

  // פונקציות עזר
  const showToast = (msg) => {
    setToastMessage(msg);
    setTimeout(() => setToastMessage(null), 4000);
  };

  const calculateDuration = (timerState) => {
    if (!timerState) return 0;
    if (timerState.isPaused) return timerState.accumulated;
    return timerState.accumulated + (Date.now() - timerState.lastStartTime);
  };

  const formatTime = (ms) => {
    const totalSeconds = Math.floor(Math.abs(ms) / 1000);
    const hours = Math.floor(totalSeconds / 3600);
    const minutes = Math.floor((totalSeconds % 3600) / 60);
    const seconds = totalSeconds % 60;
    const sign = ms < 0 ? '-' : '';
    if (hours > 0) return `${sign}${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
    return `${sign}${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
  };

  const formatSeconds = (totalSeconds) => {
    const minutes = Math.floor(totalSeconds / 60);
    const seconds = totalSeconds % 60;
    return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
  };

  const getProjectDetails = (projectName) => {
    return settings.projects.find(p => p.name === projectName) || { rate: 0, currency: 'ILS' };
  };

  const calculateILSValue = (amount, currency) => {
    if (currency === 'USD') return amount * settings.exchangeRates.usd;
    if (currency === 'EUR') return amount * settings.exchangeRates.eur;
    return amount;
  };

  const fetchExchangeRates = async () => {
    try {
      showToast("מעדכן שערים בענן...");
      const res = await fetch("https://open.er-api.com/v6/latest/USD");
      const data = await res.json();
      const usdToIls = data.rates.ILS;
      const eurToIls = data.rates.ILS / data.rates.EUR;
      
      const newRates = { usd: parseFloat(usdToIls.toFixed(4)), eur: parseFloat(eurToIls.toFixed(4)) };
      saveSettings({ ...settings, exchangeRates: newRates });
      showToast(`השערים עודכנו בהצלחה בסייעתא דשמיא! USD: ₪${newRates.usd.toFixed(2)}`);
    } catch (e) {
      showToast("שגיאה במשיכת שערים מהרשת, נסה שנית.");
    }
  };

  // === פעולות טיימר ראשי ===
  const handleStartTimer = () => {
    setActiveTimer({
      lastStartTime: Date.now(),
      accumulated: 0,
      isPaused: false,
      project: currentProject,
      taskType: currentTaskType,
      desc: currentDesc
    });
    setNow(Date.now());
  };

  const handlePauseResumeTimer = () => {
    if (!activeTimer) return;
    if (activeTimer.isPaused) {
      setActiveTimer(prev => ({ ...prev, isPaused: false, lastStartTime: Date.now() }));
    } else {
      setActiveTimer(prev => ({ ...prev, isPaused: true, accumulated: prev.accumulated + (Date.now() - prev.lastStartTime), lastStartTime: Date.now() }));
    }
  };

  const handleStopTimer = async () => {
    if (!activeTimer || !user || !db) return;
    
    const finalDuration = calculateDuration(activeTimer);
    const projDetails = getProjectDetails(activeTimer.project);
    const durationHours = finalDuration / 3600000;
    
    const newEntry = {
      project: activeTimer.project,
      taskType: activeTimer.taskType,
      desc: activeTimer.desc,
      startTime: Date.now() - finalDuration,
      endTime: Date.now(),
      duration: finalDuration,
      rate: projDetails.rate,
      currency: projDetails.currency,
      totalEarned: projDetails.rate * durationHours,
      status: 'טרם התקבל'
    };

    try {
      await addDoc(collection(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries'), newEntry);
      showToast("סדר הלימוד נחתם ונשמר בהצלחה בגנזך!");
    } catch (err) { console.error(err); showToast("שגיאה בשמירת הנתונים"); }

    setActiveTimer(null);
    setCurrentDesc('');
    
    // Reset 3D tilt
    if (timerCardRef.current) {
        timerCardRef.current.style.transform = `perspective(1000px) rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)`;
    }
  };

  // === פעולות מצב התמדה (Pomodoro) ===
  const toggleFocusTimer = () => {
    if (focusState.active) {
      clearInterval(focusIntervalRef.current);
      setFocusState(prev => ({ ...prev, active: false }));
    } else {
      setFocusState(prev => ({ ...prev, active: true }));
      focusIntervalRef.current = setInterval(() => {
        setFocusState(prev => {
          if (prev.timeLeft <= 1) {
            clearInterval(focusIntervalRef.current);
            if (prev.mode === 'work') {
               showToast("זמן הסדר הסתיים! צא להפסקה והתרענן. ☕");
               const newPomodoros = prev.completedPomodoros + 1;
               const nextMode = newPomodoros % 4 === 0 ? 'longBreak' : 'shortBreak';
               const nextTime = nextMode === 'longBreak' ? prev.longBreakDuration * 60 : prev.shortBreakDuration * 60;
               return { ...prev, active: false, mode: nextMode, timeLeft: nextTime, completedPomodoros: newPomodoros };
            } else {
               showToast("ההפסקה הסתיימה. שובו אל הסטנדר! 🚀");
               return { ...prev, active: false, mode: 'work', timeLeft: prev.workDuration * 60 };
            }
          }
          return { ...prev, timeLeft: prev.timeLeft - 1 };
        });
      }, 1000);
    }
  };

  const resetFocusTimer = () => {
    clearInterval(focusIntervalRef.current);
    setFocusState(prev => ({
      ...prev, active: false, mode: 'work', timeLeft: prev.workDuration * 60
    }));
  };

  const updateFocusDuration = (type, mins) => {
    setFocusState(prev => {
        const newState = { ...prev, [type]: mins };
        if (!prev.active && ((prev.mode === 'work' && type === 'workDuration') || 
                             (prev.mode === 'shortBreak' && type === 'shortBreakDuration') ||
                             (prev.mode === 'longBreak' && type === 'longBreakDuration'))) {
            newState.timeLeft = mins * 60;
        }
        return newState;
    });
  };
  
  const getTreeIcon = () => {
    const level = focusState.completedPomodoros;
    if (level === 0) return <Sprout className="w-8 h-8 text-emerald-400 float-3d" />; 
    if (level < 3) return <Sprout className="w-10 h-10 text-emerald-300 float-3d" />; 
    if (level < 6) return <div className="text-4xl text-emerald-300 float-3d">🌿</div>; 
    return <div className="text-5xl text-emerald-300 float-3d drop-shadow-[0_0_15px_rgba(16,185,129,0.5)]">🌳</div>; 
  };

  // === שמירה, מחיקה ועריכה ===
  const handleManualSave = async () => {
    if (!user || !db) return;
    const startObj = new Date(`${manualData.date}T${manualData.startTime}`);
    const endObj = new Date(`${manualData.date}T${manualData.endTime}`);
    if (endObj <= startObj) { alert("שגיאה: זמן הסיום חייב להיות מאוחר לזמן ההתחלה"); return; }

    const duration = endObj.getTime() - startObj.getTime();
    const projDetails = getProjectDetails(currentProject);
    const durationHours = duration / 3600000;

    const newEntry = {
      project: currentProject, taskType: currentTaskType, desc: currentDesc,
      startTime: startObj.getTime(), endTime: endObj.getTime(), duration: duration,
      rate: projDetails.rate, currency: projDetails.currency,
      totalEarned: projDetails.rate * durationHours, status: 'טרם התקבל'
    };

    try {
      await addDoc(collection(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries'), newEntry);
      setIsManualMode(false); setCurrentDesc(''); showToast("הרשומה הוזנה ונשמרה בגנזך");
    } catch (err) {}
  };

  const handleDeleteEntry = async (id) => {
    if (!user || !db) return;
    try { await deleteDoc(doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries', id)); showToast("הרשומה נגנזה בהצלחה"); } catch (err) {}
  };

  // עריכת רשומה קיימת (Inline Edit)
  const startEdit = (entry) => {
    const startD = new Date(entry.startTime);
    const endD = new Date(entry.endTime);
    setEditForm({
      date: startD.toISOString().split('T')[0],
      startTime: startD.toTimeString().slice(0,5),
      endTime: endD.toTimeString().slice(0,5)
    });
    setEditingId(entry.id);
  };

  const cancelEdit = () => {
    setEditingId(null);
  };

  const saveEdit = async (entry) => {
    if (!user || !db) return;
    const startObj = new Date(`${editForm.date}T${editForm.startTime}`);
    const endObj = new Date(`${editForm.date}T${editForm.endTime}`);
    
    if (endObj <= startObj) { showToast("שגיאה: סיום קודם להתחלה"); return; }
    
    const newDuration = endObj.getTime() - startObj.getTime();
    const durationHours = newDuration / 3600000;
    const newEarned = entry.rate * durationHours;

    try {
      await updateDoc(doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries', entry.id), {
        startTime: startObj.getTime(),
        endTime: endObj.getTime(),
        duration: newDuration,
        totalEarned: newEarned
      });
      setEditingId(null);
      showToast("הפנקס עודכן וחושב מחדש בהצלחה");
    } catch (err) {
      showToast("שגיאה בעדכון הפנקס");
    }
  };

  const deleteAllUserData = async () => {
    if (!user || !db) return;
    try {
        for (const entry of entries) {
             await deleteDoc(doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries', entry.id));
        }
        await deleteDoc(doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'config', 'userSettings'));
        setEntries([]);
        setSettings({ projects: [], taskTypes: ['סדר כללי'], exchangeRates: { usd: 3.75, eur: 4.00 }, goals: [] });
        setShowDeleteWarning(false);
        showToast("כל הנתונים נגנזו והמערכת אופסה לחלוטין.");
    } catch (err) { showToast("שגיאה במחיקת הנתונים."); }
  };

  const saveSettings = async (newSettings) => {
    if (!user || !db) return;
    try {
      await setDoc(doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'config', 'userSettings'), newSettings);
      setSettings(newSettings); showToast("הנהגות והגדרות נשמרו בענן בהצלחה!");
    } catch (err) {}
  };

  const handleExportCSV = () => {
    if (entries.length === 0) return;
    const headers = ['תאריך', 'מסגרת לימוד', 'סוג סדר', 'תיאור', 'התחלה', 'סיום', 'משך (שעות)', 'תעריף מלגה לשעה', 'מטבע', 'מלגה במקור', 'סך מלגה (₪)', 'סטטוס'];
    const csvRows = [headers.join(',')];
    
    entries.forEach(e => {
      const date = new Date(e.startTime).toLocaleDateString('he-IL');
      const dur = (e.duration / 3600000).toFixed(2);
      const earned = (e.totalEarned || 0);
      const earnedILS = calculateILSValue(earned, e.currency || 'ILS').toFixed(2);
      
      const row = [
        date, `"${e.project}"`, `"${e.taskType}"`, `"${e.desc}"`,
        new Date(e.startTime).toLocaleTimeString('he-IL'), new Date(e.endTime).toLocaleTimeString('he-IL'), 
        dur, e.rate || 0, e.currency || 'ILS', earned.toFixed(2), earnedILS, e.status
      ];
      csvRows.push(row.join(','));
    });
    
    const csvContent = "data:text/csv;charset=utf-8,\uFEFF" + csvRows.join('\n');
    const link = document.createElement("a");
    link.href = encodeURI(csvContent);
    link.download = `פנקס_עמל_התורה_${new Date().toLocaleDateString('he-IL')}.csv`;
    link.click();
  };

  const handlePrint = () => window.print();

  // חישוב הרצף (Streak) וסטטיסטיקות
  const stats = useMemo(() => {
    const todayStart = new Date().setHours(0,0,0,0);
    
    let totalTodayMs = 0;
    let totalAllTimeMs = 0;
    let totalRevenueILS = 0;
    let openRevenueILS = 0;
    
    const projectStatsMap = {};
    const workedDaysSet = new Set();

    entries.forEach(entry => {
      totalAllTimeMs += entry.duration;
      
      const earnedOrigin = entry.totalEarned || 0;
      const earnedILS = calculateILSValue(earnedOrigin, entry.currency || 'ILS');
      
      totalRevenueILS += earnedILS;
      if (entry.status === 'טרם התקבל') openRevenueILS += earnedILS;
      
      const entryDate = new Date(entry.startTime);
      workedDaysSet.add(entryDate.toISOString().split('T')[0]);

      if (entryDate.setHours(0,0,0,0) === todayStart) {
        totalTodayMs += entry.duration;
      }
      
      if (!projectStatsMap[entry.project]) projectStatsMap[entry.project] = { time: 0, revenue: 0 };
      projectStatsMap[entry.project].time += entry.duration;
      projectStatsMap[entry.project].revenue += earnedILS;
    });

    let currentStreak = 0;
    const todayStr = new Date().toISOString().split('T')[0];
    let checkDate = new Date();
    
    if (!workedDaysSet.has(todayStr)) {
      checkDate.setDate(checkDate.getDate() - 1);
      const yesterdayStr = checkDate.toISOString().split('T')[0];
      if (!workedDaysSet.has(yesterdayStr)) {
        currentStreak = 0;
      }
    }
    
    if (currentStreak !== 0 || workedDaysSet.has(todayStr) || workedDaysSet.has(new Date(Date.now() - 86400000).toISOString().split('T')[0])) {
      let tempDate = new Date(workedDaysSet.has(todayStr) ? Date.now() : Date.now() - 86400000);
      while (workedDaysSet.has(tempDate.toISOString().split('T')[0])) {
        currentStreak++;
        tempDate.setDate(tempDate.getDate() - 1);
      }
    }

    return { 
      totalTodayMs, totalAllTimeMs, totalRevenueILS, openRevenueILS, currentStreak,
      projectStats: Object.entries(projectStatsMap).map(([name, data]) => ({ name, ...data })).sort((a, b) => b.time - a.time)
    };
  }, [entries, settings.exchangeRates]);

  return (
    <div dir="rtl" className={`min-h-screen animated-bg text-slate-100 flex flex-col relative overflow-x-hidden selection:bg-indigo-500 selection:text-white ${!isDarkMode ? 'theme-light' : ''}`}>
      <style dangerouslySetInnerHTML={{__html: customStyles}} />
      
      {/* 3D Floating background elements */}
      {isDarkMode ? (
        <>
          <div className="fixed top-20 right-20 w-64 h-64 bg-indigo-600 rounded-full mix-blend-multiply filter blur-3xl opacity-20 float-3d z-0 pointer-events-none"></div>
          <div className="fixed bottom-20 left-20 w-72 h-72 bg-purple-600 rounded-full mix-blend-multiply filter blur-3xl opacity-20 float-3d z-0 pointer-events-none" style={{animationDelay: '2s'}}></div>
          <div className="fixed top-1/2 left-1/3 w-48 h-48 bg-emerald-500 rounded-full mix-blend-multiply filter blur-3xl opacity-10 float-3d z-0 pointer-events-none" style={{animationDelay: '4s'}}></div>
        </>
      ) : (
        <>
          <div className="fixed top-20 right-20 w-64 h-64 bg-blue-300 rounded-full mix-blend-multiply filter blur-3xl opacity-40 float-3d z-0 pointer-events-none"></div>
          <div className="fixed bottom-20 left-20 w-72 h-72 bg-indigo-200 rounded-full mix-blend-multiply filter blur-3xl opacity-40 float-3d z-0 pointer-events-none" style={{animationDelay: '2s'}}></div>
          <div className="fixed top-1/2 left-1/3 w-48 h-48 bg-emerald-200 rounded-full mix-blend-multiply filter blur-3xl opacity-30 float-3d z-0 pointer-events-none" style={{animationDelay: '4s'}}></div>
        </>
      )}

      {/* Toast Notification */}
      {toastMessage && (
        <div className="no-print fixed bottom-8 left-1/2 transform -translate-x-1/2 z-50 glass-panel border-indigo-500/50 text-white px-8 py-4 rounded-2xl shadow-[0_0_30px_rgba(99,102,241,0.4)] font-bold smooth-transition flex items-center gap-3">
          <Zap className="w-5 h-5 text-indigo-400" />
          {toastMessage}
        </div>
      )}

      {/* בועה מרחפת של פומודורו */}
      {focusState.active && !isFocusModalOpen && (
        <div 
          onClick={() => setIsFocusModalOpen(true)}
          className="no-print fixed bottom-8 right-8 z-40 glass-panel border border-indigo-400/30 rounded-full px-6 py-4 shadow-[0_0_30px_rgba(0,0,0,0.5)] cursor-pointer hover:bg-white/10 flex items-center gap-4 float-3d smooth-transition backdrop-blur-xl"
          title="פתח מסך התמדה"
        >
           <Timer className={`w-6 h-6 ${focusState.mode === 'work' ? 'text-indigo-400 animate-pulse drop-shadow-[0_0_8px_rgba(129,140,248,0.8)]' : 'text-emerald-400'}`} />
           <span className={`font-mono font-bold text-xl tabular-nums text-3d ${focusState.mode === 'work' ? 'text-indigo-100' : 'text-emerald-100'}`}>
             {formatSeconds(focusState.timeLeft)}
           </span>
        </div>
      )}

      {/* מודל אזהרת מחיקה */}
      {showDeleteWarning && (
        <div className="no-print fixed inset-0 bg-slate-900/80 backdrop-blur-xl flex items-center justify-center z-50 p-4">
            <div className="glass-panel border-rose-500/30 rounded-3xl p-8 max-w-md w-full shadow-2xl smooth-transition">
                <div className="flex items-center text-rose-400 mb-4">
                    <AlertTriangle className="w-8 h-8 mr-3 animate-pulse" />
                    <h2 className="text-3xl font-black text-white text-3d">אזהרה חמורה</h2>
                </div>
                <p className="text-slate-300 mb-4 text-lg">
                    אתה עומד לגנוז את <b className="text-white">כל</b> נתוני הלימוד והיומנים שלך מהענן (כולל היסטוריה, כוללים, מלגות והנהגות).
                </p>
                <p className="text-rose-400 font-bold mb-6 text-lg">
                    פעולה זו הינה בלתי הפיכה ולא ניתן לשחזר את הנתונים לאחר הגניזה!
                </p>
                <div className="bg-white/5 p-5 rounded-2xl mb-8 border border-white/10 text-sm text-slate-300">
                    💡 <b>המלצה חמה:</b> לפני המחיקה, גש למסך 'פנקס גנזך' ולחץ על כפתור 'ייצוא לאקסל' כדי לשמור עותק מקומי של שעות עמל התורה.
                </div>
                <div className="flex justify-end gap-4">
                    <button onClick={() => setShowDeleteWarning(false)} className="px-6 py-3 rounded-xl font-bold text-slate-300 hover:bg-white/10 transition-colors">חזור בך והמשך</button>
                    <button onClick={deleteAllUserData} className="px-6 py-3 rounded-xl font-black bg-rose-600 hover:bg-rose-500 text-white shadow-[0_0_20px_rgba(225,29,72,0.4)] transition-all">אני מבין, גנוז הכל!</button>
                </div>
            </div>
        </div>
      )}

      {/* מודל מצב התמדה (Pomodoro) */}
      {isFocusModalOpen && (
        <div className="no-print fixed inset-0 bg-slate-900/80 backdrop-blur-xl flex items-center justify-center z-50 p-4 smooth-transition">
            <div className="glass-panel border border-white/10 rounded-[2.5rem] p-10 max-w-md w-full shadow-2xl flex flex-col items-center relative overflow-hidden float-3d">
                
                {/* 3D Ambient Light inside modal */}
                <div className={`absolute -top-32 -right-32 w-64 h-64 rounded-full blur-[80px] opacity-40 pointer-events-none ${focusState.mode === 'work' ? 'bg-indigo-500' : 'bg-emerald-500'}`}></div>

                <button onClick={() => setIsFocusModalOpen(false)} className="absolute top-6 left-6 text-slate-400 hover:text-white bg-white/5 hover:bg-white/10 border border-white/10 rounded-full w-10 h-10 flex items-center justify-center font-bold transition-colors">
                    &times;
                </button>
                
                <h2 className="text-3xl font-black text-white mb-2 flex items-center z-10 text-3d">
                    <Timer className={`w-8 h-8 ml-3 ${focusState.mode === 'work' ? 'text-indigo-400' : 'text-emerald-400'}`} />
                    שעת רצון (התמדה)
                </h2>
                <p className="text-sm text-slate-400 mb-8 text-center z-10 px-4">זמן התמדה נטו. למד, והצמח אילנות של תורה.</p>
                
                <div className={`text-8xl font-black font-mono tabular-nums tracking-tighter mb-4 smooth-transition z-10 text-3d drop-shadow-2xl ${focusState.mode === 'work' ? 'text-indigo-300' : 'text-emerald-300'}`}>
                    {formatSeconds(focusState.timeLeft)}
                </div>
                <div className={`text-sm font-bold uppercase tracking-widest mb-10 z-10 px-6 py-2 rounded-full border ${focusState.mode === 'work' ? 'bg-indigo-500/20 text-indigo-300 border-indigo-500/30' : 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30'}`}>
                    {focusState.mode === 'work' ? 'סדר התמדה פעיל' : 'בין הסדרים - התרעננות'}
                </div>

                {/* עץ התקדמות */}
                <div className="flex flex-col items-center mb-10 p-6 bg-black/20 rounded-3xl w-full border border-white/5 z-10 shadow-inner">
                    {getTreeIcon()}
                    <div className="text-sm text-slate-400 mt-4 text-center">השלמת <b className="text-white">{focusState.completedPomodoros}</b> סדרי התמדה ברצף<br/>המשך לטפח את אילן התורה 🌱</div>
                </div>

                <div className="flex gap-4 w-full mb-8 z-10">
                    <button onClick={toggleFocusTimer} className={`flex-1 py-5 rounded-2xl font-black text-white transition-all transform hover:-translate-y-1 hover:scale-105 ${focusState.active ? 'bg-amber-500 shadow-[0_0_30px_rgba(245,158,11,0.5)]' : (focusState.mode === 'work' ? 'bg-indigo-600 shadow-[0_0_30px_rgba(79,70,229,0.5)]' : 'bg-emerald-500 shadow-[0_0_30px_rgba(16,185,129,0.5)]')}`}>
                        {focusState.active ? 'השהה שעון' : 'התחל שעת רצון'}
                    </button>
                    <button onClick={resetFocusTimer} className="px-6 py-5 rounded-2xl bg-white/10 text-white hover:bg-white/20 font-bold transition-colors border border-white/10">
                        איפוס שעון
                    </button>
                </div>

                {/* הגדרות טיימר פנימיות (עם אפשרות בחירה חופשית) */}
                {!focusState.active && (
                    <div className="w-full text-sm z-10 bg-black/20 p-5 rounded-3xl border border-white/5 space-y-4">
                        <div className="flex justify-between items-center">
                            <span className="text-slate-300 font-medium">זמן סדר רציף (דק'):</span>
                            <input 
                              type="number" min="1" max="300" step="1"
                              value={focusState.workDuration} 
                              onChange={e => updateFocusDuration('workDuration', Number(e.target.value))} 
                              className="glass-input rounded-xl p-2 font-bold font-mono text-center w-20 outline-none"
                            />
                        </div>
                        <div className="flex justify-between items-center">
                            <span className="text-slate-300 font-medium">הפסקת בין הסדרים (דק'):</span>
                            <input 
                              type="number" min="1" max="120" step="1"
                              value={focusState.shortBreakDuration} 
                              onChange={e => updateFocusDuration('shortBreakDuration', Number(e.target.value))} 
                              className="glass-input rounded-xl p-2 font-bold font-mono text-center w-20 outline-none"
                            />
                        </div>
                        <div className="flex justify-between items-center">
                            <span className="text-slate-300 font-medium">הפסקה ארוכה (דק'):</span>
                            <input 
                              type="number" min="1" max="120" step="1"
                              value={focusState.longBreakDuration} 
                              onChange={e => updateFocusDuration('longBreakDuration', Number(e.target.value))} 
                              className="glass-input rounded-xl p-2 font-bold font-mono text-center w-20 outline-none"
                            />
                        </div>
                    </div>
                )}
            </div>
        </div>
      )}

      {/* הדר עליון ושעון חי */}
      <header className="no-print glass-panel sticky top-0 z-30 border-b border-white/10">
        <div className="max-w-7xl mx-auto px-6 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
          <div className="flex items-center space-x-4 space-x-reverse">
            <div className="bg-indigo-500/20 p-3 rounded-2xl border border-indigo-500/30 shadow-[0_0_15px_rgba(99,102,241,0.2)]">
               <Clock className="w-7 h-7 text-indigo-400 float-3d" style={{animationDuration: '3s'}} />
            </div>
            <div>
                <h1 className="text-2xl font-black tracking-wide text-white text-3d">שעון הסדרים <span className="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-purple-400">PRO 3D</span></h1>
                <div className="text-xs font-medium text-slate-400 tracking-wider uppercase">מעקב זמנים ועמל התורה בענן</div>
            </div>
          </div>
          
          <div className="flex items-center gap-4">
            
            <button onClick={() => setIsDarkMode(!isDarkMode)} className="p-2 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 transition-colors" title={isDarkMode ? 'מעבר למצב בהיר' : 'מעבר למצב כהה'}>
              {isDarkMode ? <Sun className="w-5 h-5 text-amber-500" /> : <Moon className="w-5 h-5 text-indigo-600" />}
            </button>

            <button onClick={() => setIsFocusModalOpen(true)} className="hidden lg:flex items-center text-sm font-bold bg-white/5 hover:bg-white/10 px-5 py-2.5 rounded-xl border border-white/10 transition-colors">
                <Timer className="w-4 h-4 ml-2 text-indigo-400" />
                שעת רצון
            </button>

            <div className="hidden sm:flex flex-col text-left items-end text-sm bg-black/30 px-5 py-2 rounded-xl border border-white/5">
              <span className="font-bold font-mono tabular-nums text-white text-lg tracking-wider text-3d">{liveTime.toLocaleTimeString('he-IL')}</span>
              <span className="text-[11px] text-slate-400 font-medium tracking-wide">
                {liveTime.toLocaleDateString('he-IL', {weekday: 'long', day: 'numeric', month: 'long'})}
              </span>
            </div>
            <div className={`flex items-center text-sm px-3 py-2 rounded-xl border ${isOnline ? 'bg-emerald-500/10 text-emerald-400 border-emerald-500/20 shadow-[0_0_10px_rgba(16,185,129,0.1)]' : 'bg-rose-500/10 text-rose-400 border-rose-500/20'}`} title={isOnline ? 'מחובר לענן המשמרת' : 'אופליין (לא מסונכרן)'}>
              {isOnline ? <Wifi className="w-5 h-5" /> : <WifiOff className="w-5 h-5" />}
            </div>
          </div>
        </div>
        
        {/* תפריט ראשי */}
        <div className="max-w-7xl mx-auto px-6 flex overflow-x-auto no-scrollbar relative border-t border-white/5">
          {[
            { id: 'timer', icon: Play, label: 'שעון לימוד נוכחי' },
            { id: 'dashboard', icon: BarChart3, label: 'מאזן וקבלות 3D' },
            { id: 'history', icon: History, label: 'פנקס גנזך' },
            { id: 'settings', icon: Settings, label: 'הנהגות והגדרות' },
            { id: 'help', icon: HelpCircle, label: 'ספר הדרכה' }
          ].map(tab => (
              <button key={tab.id} onClick={() => setActiveTab(tab.id)} className={`px-6 py-5 border-b-2 font-bold whitespace-nowrap transition-all ${activeTab === tab.id ? 'border-indigo-400 text-indigo-300 bg-indigo-500/5' : 'border-transparent text-slate-400 hover:text-white hover:bg-white/5'}`}>
                <div className="flex items-center text-sm tracking-wide"><tab.icon className={`w-4 h-4 ml-2 ${activeTab === tab.id ? 'animate-pulse' : ''}`} /> {tab.label}</div>
              </button>
          ))}
          
          <button onClick={() => setIsFocusModalOpen(true)} className="lg:hidden absolute left-4 top-3 px-4 py-2 bg-indigo-600/50 border border-indigo-500/50 text-white rounded-xl font-bold text-xs flex items-center shadow-[0_0_10px_rgba(79,70,229,0.3)]">
             <Timer className="w-4 h-4 ml-1" /> שעת רצון
          </button>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 sm:px-6 mt-10 print-container flex-grow w-full relative z-10 pb-20">
        
        {/* ====== מסך 1: טיימר תלת מימד והזנה ====== */}
        {activeTab === 'timer' && (
          <div className="no-print max-w-3xl mx-auto">
            {!activeTimer && (
              <div className="flex glass-panel p-2 rounded-2xl mb-8">
                <button onClick={() => setIsManualMode(false)} className={`flex-1 py-3 text-center rounded-xl font-bold transition-all ${!isManualMode ? 'bg-indigo-500/20 border border-indigo-500/30 text-white shadow-[0_0_15px_rgba(99,102,241,0.2)]' : 'text-slate-400 hover:bg-white/5'}`}>
                  שעון לימוד לייב
                </button>
                <button onClick={() => setIsManualMode(true)} className={`flex-1 py-3 text-center rounded-xl font-bold transition-all ${isManualMode ? 'bg-indigo-500/20 border border-indigo-500/30 text-white shadow-[0_0_15px_rgba(99,102,241,0.2)]' : 'text-slate-400 hover:bg-white/5'}`}>
                  הזנת שעות בדיעבד
                </button>
              </div>
            )}

            {/* 3D Glass Timer Card */}
            <div 
              ref={timerCardRef}
              onMouseMove={handleMouseMove}
              onMouseLeave={handleMouseLeave}
              style={{ transition: 'transform 0.1s ease-out', transformStyle: 'preserve-3d' }}
              className={`glass-panel rounded-[3rem] overflow-hidden p-8 sm:p-12 smooth-transition ${activeTimer && !activeTimer.isPaused ? 'glow-active' : activeTimer?.isPaused ? 'glow-paused' : ''}`}
            >
              
              {!isManualMode ? (
                <div className="text-center mb-12 mt-6" style={{ transform: 'translateZ(40px)' }}>
                  <div className={`text-sm font-black uppercase tracking-[0.3em] mb-6 flex items-center justify-center gap-3 ${activeTimer?.isPaused ? 'text-amber-400' : activeTimer ? 'text-emerald-400' : 'text-slate-400'}`}>
                      {activeTimer?.isPaused ? 'הסדר הוקפא זמנית' : activeTimer ? <><div className="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></div> מקליט זמנים לפנקס הענן</> : 'הסטנדר ממתין שתתחיל'}
                  </div>
                  
                  {/* זמני טיימר ראשי - 3D Typography */}
                  <div className={`text-8xl sm:text-9xl font-black tracking-tighter font-mono tabular-nums smooth-transition text-3d drop-shadow-2xl ${activeTimer?.isPaused ? 'text-amber-300' : activeTimer ? 'text-white' : 'text-slate-300'}`}>
                    {formatTime(calculateDuration(activeTimer))}
                  </div>
                  
                  {activeTimer && (
                      <div className="mt-8 text-xl font-bold text-indigo-300 bg-black/20 inline-block px-6 py-2 rounded-full border border-white/5">
                          מסגרת לימוד נוכחית: <span className="text-white">{activeTimer.project}</span>
                      </div>
                  )}
                </div>
              ) : (
                <div className="mb-10 grid grid-cols-2 gap-6 border-b border-white/10 pb-8" style={{ transform: 'translateZ(20px)' }}>
                  <div className="col-span-2 flex flex-col text-right">
                    <label className="text-sm font-bold text-slate-400 mb-2">תאריך ביצוע</label>
                    <input type="date" value={manualData.date} onChange={e => setManualData({...manualData, date: e.target.value})} className="glass-input p-4 rounded-xl outline-none font-medium font-mono text-lg"/>
                  </div>
                  <div className="flex flex-col text-right">
                    <label className="text-sm font-bold text-slate-400 mb-2">שעת התחלה</label>
                    <input type="time" value={manualData.startTime} onChange={e => setManualData({...manualData, startTime: e.target.value})} className="glass-input p-4 rounded-xl outline-none font-medium font-mono text-lg tabular-nums"/>
                  </div>
                  <div className="flex flex-col text-right">
                    <label className="text-sm font-bold text-slate-400 mb-2">שעת סיום</label>
                    <input type="time" value={manualData.endTime} onChange={e => setManualData({...manualData, endTime: e.target.value})} className="glass-input p-4 rounded-xl outline-none font-medium font-mono text-lg tabular-nums"/>
                  </div>
                </div>
              )}

              <div className="space-y-6 bg-black/30 p-8 rounded-[2rem] border border-white/5" style={{ transform: 'translateZ(30px)' }}>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div className="flex flex-col text-right">
                    <label className="text-sm font-bold text-slate-400 mb-2">מסגרת לימוד / כולל</label>
                    <select value={activeTimer ? activeTimer.project : currentProject} onChange={(e) => setCurrentProject(e.target.value)} disabled={!!activeTimer} className="glass-input p-4 rounded-xl outline-none disabled:opacity-50 font-bold text-white appearance-none cursor-pointer">
                      {settings.projects.map(p => {
                        const symbol = p.currency === 'USD' ? '$' : p.currency === 'EUR' ? '€' : '₪';
                        return <option key={p.id} value={p.name} className="bg-slate-800">{p.name} ({symbol}{p.rate}/ש')</option>
                      })}
                    </select>
                  </div>
                  <div className="flex flex-col text-right">
                    <label className="text-sm font-bold text-slate-400 mb-2">סוג הסדר המבוצע</label>
                    <select value={activeTimer ? activeTimer.taskType : currentTaskType} onChange={(e) => setCurrentTaskType(e.target.value)} disabled={!!activeTimer} className="glass-input p-4 rounded-xl outline-none disabled:opacity-50 font-bold text-white appearance-none cursor-pointer">
                      {settings.taskTypes.map(t => <option key={t} value={t} className="bg-slate-800">{t}</option>)}
                    </select>
                  </div>
                </div>

                <div className="flex flex-col text-right">
                  <label className="text-sm font-bold text-slate-400 mb-2">פרטי הסדר (רשות)</label>
                  <input type="text" placeholder="למשל: דף יומי מסכת שבת, חזרות למבחן..." value={activeTimer ? activeTimer.desc : currentDesc} onChange={(e) => setCurrentDesc(e.target.value)} disabled={!!activeTimer} className="glass-input p-4 rounded-xl outline-none disabled:opacity-50 font-medium text-lg placeholder-slate-500"/>
                </div>

                <div className="pt-8 flex justify-center gap-6">
                  {isManualMode ? (
                    <button onClick={handleManualSave} className="flex-1 flex items-center justify-center bg-indigo-600 hover:bg-indigo-500 text-white py-5 rounded-2xl font-black text-xl shadow-[0_0_30px_rgba(79,70,229,0.4)] transition-all transform hover:-translate-y-1">
                      <Save className="w-6 h-6 ml-3" /> חתום רשומה בפנקס הענן
                    </button>
                  ) : !activeTimer ? (
                    <button onClick={handleStartTimer} className="flex-1 flex items-center justify-center bg-emerald-500 hover:bg-emerald-400 text-white py-6 rounded-2xl font-black text-2xl shadow-[0_0_40px_rgba(16,185,129,0.5)] border border-emerald-400/50 transition-all transform hover:-translate-y-2 hover:scale-[1.02]">
                      <Play className="w-8 h-8 ml-3 fill-current" /> התחל סדר לימוד כעת
                    </button>
                  ) : (
                    <>
                      <button onClick={handlePauseResumeTimer} className={`flex-1 flex items-center justify-center py-6 rounded-2xl font-black text-xl transition-all transform hover:-translate-y-1 border ${activeTimer.isPaused ? 'bg-emerald-500 text-white shadow-[0_0_30px_rgba(16,185,129,0.4)] border-emerald-400/50' : 'bg-amber-500 text-white shadow-[0_0_30px_rgba(245,158,11,0.4)] border-amber-400/50'}`}>
                        {activeTimer.isPaused ? <><Play className="w-7 h-7 ml-3 fill-current"/> חזור אל הסטנדר</> : <><Pause className="w-7 h-7 ml-3 fill-current"/> הפסקת בין הסדרים</>}
                      </button>
                      <button onClick={handleStopTimer} className="flex-1 flex items-center justify-center bg-rose-600 hover:bg-rose-500 text-white py-6 rounded-2xl font-black text-xl shadow-[0_0_30px_rgba(225,29,72,0.4)] border border-rose-500/50 transition-all transform hover:-translate-y-1">
                        <Square className="w-7 h-7 ml-3 fill-current" /> סיום הסדר וחישוב מלגה
                      </button>
                    </>
                  )}
                </div>
              </div>
            </div>
          </div>
        )}

        {/* ====== מסך 2: דאשבורד 3D ====== */}
        {activeTab === 'dashboard' && (
          <div className="no-print space-y-8">
            
            {/* מדדים ורצף */}
            <div className="grid grid-cols-2 lg:grid-cols-5 gap-6">
              <div className="glass-panel p-6 rounded-[2rem] shadow-[0_0_20px_rgba(225,29,72,0.2)] border-rose-500/30 relative overflow-hidden group">
                <div className="absolute -right-4 -top-4 text-rose-500/20 group-hover:text-rose-500/40 transition-colors"><Flame className="w-24 h-24 rotate-12 float-3d"/></div>
                <h3 className="text-rose-200 text-sm font-bold mb-2 flex items-center relative z-10">רצף התמדה (ימים) <Flame className="w-4 h-4 mr-2 text-rose-400"/></h3>
                <div className="text-5xl font-black tabular-nums text-white text-3d relative z-10">{stats.currentStreak} <span className="text-xl font-normal opacity-60">ימים</span></div>
              </div>
              
              <div className="glass-panel p-6 rounded-[2rem] relative overflow-hidden group">
                <div className="absolute -left-4 -bottom-4 text-white/5 group-hover:text-white/10 transition-colors"><Clock className="w-20 h-20 float-3d" style={{animationDelay:'1s'}}/></div>
                <h3 className="text-slate-400 text-sm font-bold mb-2 relative z-10">סך שעות עמל התורה</h3>
                <div className="text-4xl font-black text-white tabular-nums text-3d relative z-10">{(stats.totalAllTimeMs / 3600000).toFixed(1)} <span className="text-base text-slate-500 font-medium">ש'</span></div>
              </div>
              
              <div className="glass-panel p-6 rounded-[2rem] border-indigo-500/20 shadow-[0_0_20px_rgba(99,102,241,0.1)] relative overflow-hidden group">
                 <div className="absolute -right-2 -bottom-2 text-indigo-500/10 group-hover:text-indigo-500/20 transition-colors"><CalendarDays className="w-24 h-24 float-3d" style={{animationDelay:'2s'}}/></div>
                <h3 className="text-indigo-300 text-sm font-bold mb-2 relative z-10">שקיעות בתורה היום</h3>
                <div className="text-4xl font-black font-mono text-indigo-100 tabular-nums text-3d relative z-10">{formatTime(stats.totalTodayMs)}</div>
              </div>
              
              <div className="glass-panel p-6 rounded-[2rem] border-emerald-500/20 shadow-[0_0_20px_rgba(16,185,129,0.1)] relative overflow-hidden group">
                 <div className="absolute -left-2 -top-2 text-emerald-500/10 group-hover:text-emerald-500/20 transition-colors"><DollarSign className="w-24 h-24 float-3d" style={{animationDelay:'0.5s'}}/></div>
                <h3 className="text-emerald-300 text-sm font-bold mb-2 relative z-10">סך המלגה המשוער</h3>
                <div className="text-4xl font-black text-emerald-100 tabular-nums text-3d relative z-10"><span className="text-2xl font-light mr-1 opacity-70">₪</span>{Math.round(stats.totalRevenueILS).toLocaleString()}</div>
              </div>
              
              <div className="glass-panel p-6 rounded-[2rem] border-l-4 border-l-amber-500 relative overflow-hidden">
                <h3 className="text-amber-300 text-sm font-bold mb-2 relative z-10">מלגה שטרם שולמה</h3>
                <div className="text-4xl font-black text-amber-100 tabular-nums text-3d relative z-10"><span className="text-2xl font-light mr-1 opacity-70">₪</span>{Math.round(stats.openRevenueILS).toLocaleString()}</div>
              </div>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
              {/* יעדים מפורטים */}
              <div className="glass-panel p-8 sm:p-10 rounded-[3rem]">
                <div className="flex items-center justify-between mb-8">
                   <h3 className="text-2xl font-black text-white flex items-center text-3d"><Target className="w-8 h-8 ml-3 text-purple-400 drop-shadow-[0_0_10px_rgba(192,132,252,0.5)]"/> יעדים וקבלות טובות</h3>
                   <div className="bg-purple-500/20 text-purple-300 text-xs font-bold px-3 py-1 rounded-full border border-purple-500/30">מעקב חי</div>
                </div>
                
                <div className="space-y-6 max-h-[400px] overflow-y-auto pr-2 custom-scrollbar">
                  {settings.goals.length === 0 ? (
                    <div className="text-center text-slate-400 py-12 bg-black/20 rounded-3xl border border-dashed border-white/10">
                        <Target className="w-16 h-16 mx-auto mb-4 text-slate-600 float-3d" />
                        <p className="font-bold text-lg text-slate-300">לא הוגדרו קבלות למעקב</p>
                        <p className="text-sm mt-2 opacity-70">כנסו להגדרות כדי להציב יעדים בלימוד ולקבל על עצמכם שעות!</p>
                    </div>
                  ) : (
                    settings.goals.map((goal, idx) => {
                      const period = goal.period || 'month';
                      const projFilter = goal.project || 'all';
                      
                      const todayStart = new Date().setHours(0,0,0,0);
                      const weekStart = new Date(new Date().setDate(new Date().getDate() - new Date().getDay())).setHours(0,0,0,0);
                      const monthStart = new Date(new Date().getFullYear(), new Date().getMonth(), 1).setHours(0,0,0,0);

                      let currentVal = 0;
                      entries.forEach(e => {
                          if (projFilter !== 'all' && e.project !== projFilter) return;
                          
                          let inPeriod = false;
                          if (period === 'day' && e.startTime >= todayStart) inPeriod = true;
                          if (period === 'week' && e.startTime >= weekStart) inPeriod = true;
                          if (period === 'month' && e.startTime >= monthStart) inPeriod = true;

                          if (inPeriod) {
                              if (goal.type === 'money') {
                                  currentVal += calculateILSValue(e.totalEarned || 0, e.currency || 'ILS');
                              } else {
                                  currentVal += (e.duration / 3600000);
                              }
                          }
                      });

                      const percent = Math.min(100, (currentVal / goal.target) * 100) || 0;
                      
                      const periodNames = { day: 'יומי', week: 'שבועי', month: 'חודשי' };
                      const label = `${goal.name || 'יעד'} (${periodNames[period]}) ${projFilter !== 'all' ? `- ${projFilter}` : ''}`;
                      
                      return (
                        <div key={idx} className="bg-black/40 p-6 rounded-3xl border border-white/5 hover:border-white/10 transition-colors">
                          <div className="flex justify-between items-end mb-4">
                            <span className="font-bold text-slate-200">{label}</span>
                            <span className={`text-2xl font-mono font-black text-3d ${percent >= 100 ? 'text-emerald-400 drop-shadow-[0_0_8px_rgba(16,185,129,0.5)]' : 'text-indigo-400'}`}>{percent.toFixed(1)}%</span>
                          </div>
                          <div className="w-full bg-slate-900 rounded-full h-5 mb-4 overflow-hidden shadow-inner border border-white/5">
                            <div className={`h-full rounded-full transition-all duration-1000 relative overflow-hidden ${percent >= 100 ? 'bg-emerald-500 shadow-[0_0_15px_rgba(16,185,129,0.8)]' : 'bg-gradient-to-l from-indigo-500 to-purple-500'}`} style={{ width: `${Math.max(percent, 2)}%` }}>
                                <div className="absolute top-0 left-0 right-0 bottom-0 bg-white/20" style={{ transform: 'skewX(-45deg)', animation: 'progressShine 2s infinite' }}></div>
                            </div>
                          </div>
                          <div className="text-sm font-bold text-slate-400 text-left tabular-nums">
                            {goal.type === 'money' ? `₪${Math.round(currentVal).toLocaleString()} מתוך ₪${goal.target.toLocaleString()}` : `${currentVal.toFixed(1)} מתוך ${goal.target} שעות`}
                          </div>
                        </div>
                      );
                    })
                  )}
                </div>
              </div>

              {/* הכנסות לפי פרויקט */}
              <div className="glass-panel p-8 sm:p-10 rounded-[3rem]">
                <h3 className="text-2xl font-black text-white mb-6 flex items-center text-3d"><Briefcase className="w-8 h-8 ml-3 text-indigo-400"/> פילוח מלגות לפי כולל/לימוד</h3>
                <p className="text-sm text-slate-400 mb-8">* מוצג בערך מנורמל (₪) לאיחוד המטבעות למול מלגות מחו"ל.</p>
                <div className="space-y-7">
                  {stats.projectStats.map((stat, i) => {
                    const percent = stats.totalRevenueILS > 0 ? (stat.revenue / stats.totalRevenueILS) * 100 : 0;
                    return (
                      <div key={stat.name} className="group">
                        <div className="flex justify-between items-end mb-3 text-sm">
                          <span className="font-bold text-slate-200 group-hover:text-white transition-colors">{stat.name}</span>
                          <span className="text-indigo-300 font-bold tabular-nums text-lg">₪{Math.round(stat.revenue).toLocaleString()}</span>
                        </div>
                        <div className="w-full bg-slate-900/80 rounded-full h-4 border border-white/5">
                          <div className="bg-gradient-to-l from-indigo-400 to-blue-500 h-full rounded-full smooth-transition shadow-[0_0_10px_rgba(99,102,241,0.5)]" style={{ width: `${Math.max(percent, 1)}%` }}></div>
                        </div>
                      </div>
                    );
                  })}
                  {stats.projectStats.length === 0 && <div className="text-slate-500 text-center py-10 font-bold">אין נתונים להצגה. שב ללמוד!</div>}
                </div>
              </div>
            </div>
          </div>
        )}

        {/* ====== מסך 3: היסטוריית ענן ====== */}
        {activeTab === 'history' && (
          <div className="glass-panel rounded-[3rem] overflow-hidden">
            
            <div className="print-only text-center mb-8 pt-8 pb-4 border-b-2 border-black">
              <h2 className="text-4xl font-black text-black mb-2">פנקס שעות עמל התורה</h2>
              <p className="text-slate-700 font-medium">הופק בתאריך: {new Date().toLocaleDateString('he-IL')} | מאובטח בטכנולוגיית ענן</p>
            </div>

            <div className="no-print p-6 sm:p-8 border-b border-white/10 flex flex-wrap gap-5 items-end bg-white/5">
              <div className="flex items-center text-white font-bold ml-2 text-lg text-3d"><Filter className="w-6 h-6 ml-2 text-indigo-400" /> סינון פנקס חכם:</div>
              <select value={filters.project} onChange={e => setFilters({...filters, project: e.target.value})} className="glass-input p-3.5 rounded-xl text-sm font-bold min-w-[180px] cursor-pointer">
                <option value="all" className="bg-slate-800">הצג הכל (מסגרות)</option>
                {settings.projects.map(p => <option key={p.id} value={p.name} className="bg-slate-800">{p.name}</option>)}
              </select>
              <select value={filters.status} onChange={e => setFilters({...filters, status: e.target.value})} className="glass-input p-3.5 rounded-xl text-sm font-bold min-w-[180px] cursor-pointer">
                <option value="all" className="bg-slate-800">הצג הכל (סטטוס)</option>
                <option value="טרם התקבל" className="bg-slate-800">טרם התקבל</option>
                <option value="הוגש לראש הכולל" className="bg-slate-800">הוגש לראש הכולל</option>
                <option value="התקבלה מלגה ✓" className="bg-slate-800">התקבלה מלגה ✓</option>
              </select>
              
              <div className="flex-1"></div>
              
              <div className="flex gap-3 w-full sm:w-auto mt-4 sm:mt-0">
                  <button onClick={handlePrint} className="flex-1 sm:flex-none flex items-center justify-center text-sm font-bold bg-white/10 hover:bg-white/20 text-white py-3.5 px-6 rounded-xl transition-colors border border-white/10">
                    <Printer className="w-5 h-5 ml-2" /> הדפסת גיליון
                  </button>
                  
                  <button onClick={handleExportCSV} className="flex-1 sm:flex-none flex items-center justify-center text-sm font-bold bg-emerald-600/80 hover:bg-emerald-500 text-white py-3.5 px-6 rounded-xl transition-colors shadow-[0_0_15px_rgba(16,185,129,0.3)] border border-emerald-400/50">
                    <Download className="w-5 h-5 ml-2" /> ייצוא לפנקס אקסל
                  </button>
              </div>
            </div>
            
            <div className="overflow-x-auto">
              <table className="w-full text-right border-collapse text-sm">
                <thead>
                  <tr className="bg-black/40 text-slate-300 border-b border-white/10">
                    <th className="p-5 font-black uppercase tracking-wider">תאריך וזמנים</th>
                    <th className="p-5 font-black uppercase tracking-wider">מסגרת לימוד / כולל</th>
                    <th className="p-5 font-black uppercase tracking-wider">תיאור סוגיא/דף</th>
                    <th className="p-5 font-black uppercase tracking-wider text-center">שעות נטו</th>
                    <th className="p-5 font-black uppercase tracking-wider">מקור מלגה</th>
                    <th className="p-5 font-black uppercase tracking-wider">סך מלגה (₪)</th>
                    <th className="p-5 font-black uppercase tracking-wider">סטטוס קבלה</th>
                    <th className="no-print p-5 font-black text-center">פעולות בפנקס</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-white/5 text-slate-200">
                  {entries.filter(e => (filters.project === 'all' || e.project === filters.project) && (filters.status === 'all' || e.status === filters.status)).map(entry => {
                    const earned = entry.totalEarned || 0;
                    const currency = entry.currency || 'ILS';
                    const symbol = currency === 'USD' ? '$' : currency === 'EUR' ? '€' : '₪';
                    const earnedILS = calculateILSValue(earned, currency);
                    
                    if (editingId === entry.id) {
                      return (
                        <tr key={entry.id} className="bg-indigo-500/10 border-indigo-500/30 transition-colors">
                          <td className="p-3">
                            <input type="date" value={editForm.date} onChange={e => setEditForm({...editForm, date: e.target.value})} className="glass-input p-2 rounded-lg text-sm w-full mb-1.5 font-mono" />
                            <div className="flex gap-1 items-center">
                              <input type="time" value={editForm.startTime} onChange={e => setEditForm({...editForm, startTime: e.target.value})} className="glass-input p-2 rounded-lg text-xs w-full text-center font-mono" />
                              <span className="text-slate-500">-</span>
                              <input type="time" value={editForm.endTime} onChange={e => setEditForm({...editForm, endTime: e.target.value})} className="glass-input p-2 rounded-lg text-xs w-full text-center font-mono" />
                            </div>
                          </td>
                          <td className="p-5">
                            <div className="font-black text-indigo-300 text-base">{entry.project}</div>
                            <div className="text-xs font-bold text-slate-300 bg-white/10 border border-white/10 inline-block px-2.5 py-1 rounded-md mt-1.5">{entry.taskType}</div>
                          </td>
                          <td className="p-5 max-w-[250px] truncate text-slate-400 font-medium" title={entry.desc}>{entry.desc || <span className="opacity-30">-</span>}</td>
                          <td colSpan="3" className="p-5 text-center text-indigo-300 text-xs font-bold bg-black/10">הסכומים והשעות יחושבו אוטומטית כשתשמור</td>
                          <td className="p-5">
                            <div className="font-bold text-slate-400 text-xs">לא ניתן לשנות סטטוס בעריכה</div>
                          </td>
                          <td className="no-print p-3 text-center flex items-center justify-center gap-2 h-full min-h-[80px]">
                            <button onClick={() => saveEdit(entry)} className="p-2.5 bg-emerald-500/20 text-emerald-400 hover:bg-emerald-500/40 rounded-xl transition-colors shadow-[0_0_10px_rgba(16,185,129,0.2)]" title="שמור והעדכן"><Check className="w-5 h-5"/></button>
                            <button onClick={cancelEdit} className="p-2.5 bg-rose-500/20 text-rose-400 hover:bg-rose-500/40 rounded-xl transition-colors" title="בטל שינויים"><X className="w-5 h-5"/></button>
                          </td>
                        </tr>
                      );
                    }

                    return (
                      <tr key={entry.id} className="hover:bg-white/5 transition-colors group">
                        <td className="p-5">
                          <div className="font-bold tabular-nums text-white">{new Date(entry.startTime).toLocaleDateString('he-IL')}</div>
                          <div className="text-xs text-slate-400 font-medium tabular-nums mt-1">{new Date(entry.startTime).toLocaleTimeString('he-IL', {hour:'2-digit', minute:'2-digit'})} - {new Date(entry.endTime).toLocaleTimeString('he-IL', {hour:'2-digit', minute:'2-digit'})}</div>
                        </td>
                        <td className="p-5">
                          <div className="font-black text-indigo-300 text-base">{entry.project}</div>
                          <div className="text-xs font-bold text-slate-300 bg-white/10 border border-white/10 inline-block px-2.5 py-1 rounded-md mt-1.5">{entry.taskType}</div>
                        </td>
                        <td className="p-5 max-w-[250px] truncate text-slate-400 font-medium" title={entry.desc}>{entry.desc || <span className="opacity-30">-</span>}</td>
                        <td className="p-5 font-mono font-bold tabular-nums text-center text-white bg-black/20">{formatTime(entry.duration)}</td>
                        <td className="p-5 font-bold text-slate-400 tabular-nums">{symbol}{earned.toFixed(2)}</td>
                        <td className="p-5 font-black text-emerald-400 tabular-nums text-base">₪{earnedILS.toFixed(2)}</td>
                        <td className="p-5">
                          <div className="print-only font-bold">{entry.status || 'טרם התקבל'}</div>
                          <select
                            value={entry.status || 'טרם התקבל'}
                            onChange={async (e) => await updateDoc(doc(db, 'artifacts', appIdentifier, 'users', user.uid, 'timeEntries', entry.id), { status: e.target.value })}
                            className={`no-print text-xs font-bold px-4 py-2 rounded-xl outline-none cursor-pointer transition-all ${
                              entry.status === 'התקבלה מלגה ✓' ? 'bg-emerald-500/20 text-emerald-300 border border-emerald-500/30' : entry.status === 'הוגש לראש הכולל' ? 'bg-indigo-500/20 text-indigo-300 border border-indigo-500/30' : 'bg-amber-500/20 text-amber-300 border border-amber-500/30'
                            }`}
                          >
                            <option value="טרם התקבל" className="bg-slate-800">טרם התקבל</option><option value="הוגש לראש הכולל" className="bg-slate-800">הוגש לראש הכולל</option><option value="התקבלה מלגה ✓" className="bg-slate-800">התקבלה מלגה ✓</option>
                          </select>
                        </td>
                        <td className="no-print p-5 text-center flex justify-center gap-2">
                          <button onClick={() => startEdit(entry)} className="p-2.5 text-slate-400 hover:text-indigo-300 hover:bg-indigo-500/20 rounded-xl transition-colors" title="ערוך שעות מחדש"><Edit className="w-5 h-5" /></button>
                          <button onClick={() => { if(window.confirm('האם לגנוז רשומה זו מהפנקס לחלוטין?')) handleDeleteEntry(entry.id); }} className="p-2.5 text-slate-500 hover:text-rose-400 hover:bg-rose-500/10 rounded-xl transition-colors" title="גנוז רשומה"><Trash2 className="w-5 h-5" /></button>
                        </td>
                      </tr>
                    );
                  })}
                  {entries.length === 0 && (
                     <tr><td colSpan="8" className="p-16 text-center text-slate-400 font-bold text-lg"><History className="w-12 h-12 mx-auto mb-4 opacity-50"/>הגנזך ריק. טרם נרשמו סדרים בפנקס.</td></tr>
                  )}
                </tbody>
              </table>
            </div>
          </div>
        )}

        {/* ====== מסך 4: הגדרות והנהגות ====== */}
        {activeTab === 'settings' && (
          <div className="no-print grid grid-cols-1 xl:grid-cols-2 gap-10">
            
            {/* ניהול פרויקטים */}
            <div className="glass-panel rounded-[3rem] p-10">
              <h3 className="text-2xl font-black text-white mb-8 border-b border-white/10 pb-6 text-3d flex items-center"><Briefcase className="w-6 h-6 ml-3 text-indigo-400"/> ניהול מסגרות לימוד ומלגות</h3>
              <div className="space-y-4 mb-8">
                {settings.projects.map((p, index) => (
                  <div key={p.id} className="flex gap-4 items-center bg-black/20 p-4 rounded-2xl border border-white/5 hover:border-indigo-500/30 transition-colors group">
                    <input type="text" value={p.name} onChange={(e) => { const n = [...settings.projects]; n[index].name = e.target.value; setSettings({...settings, projects: n}); }} className="glass-input w-1/3 p-3 rounded-xl text-sm font-bold placeholder-slate-500" placeholder="שם הכולל/לימוד"/>
                    <input type="number" value={p.rate} onChange={(e) => { const n = [...settings.projects]; n[index].rate = Number(e.target.value); setSettings({...settings, projects: n}); }} className="glass-input w-1/4 p-3 rounded-xl text-sm font-bold tabular-nums placeholder-slate-500" placeholder="תעריף לשעה"/>
                    <select value={p.currency || 'ILS'} onChange={(e) => { const n = [...settings.projects]; n[index].currency = e.target.value; setSettings({...settings, projects: n}); }} className="glass-input w-1/4 p-3 rounded-xl text-sm font-bold cursor-pointer">
                      <option value="ILS" className="bg-slate-800">₪ (ש"ח)</option><option value="USD" className="bg-slate-800">$ (USD לחו"ל)</option><option value="EUR" className="bg-slate-800">€ (EUR)</option>
                    </select>
                    <button onClick={() => setSettings({...settings, projects: settings.projects.filter(proj => proj.id !== p.id)})} className="p-3 text-slate-500 hover:text-rose-400 hover:bg-rose-500/10 rounded-xl transition-colors"><Trash2 className="w-5 h-5" /></button>
                  </div>
                ))}
              </div>
              <button onClick={() => setSettings({...settings, projects: [...settings.projects, { id: Date.now().toString(), name: 'כולל/מסגרת חדשה', rate: 0, currency: 'ILS' }]})} className="w-full bg-indigo-500/10 hover:bg-indigo-500/20 text-indigo-300 border border-indigo-500/30 font-bold py-4 rounded-2xl flex items-center justify-center transition-colors"><Plus className="w-5 h-5 ml-2" /> הוספת מסגרת לימוד לגנזך</button>
            </div>

            {/* ניהול יעדים ומט"ח */}
            <div className="space-y-10">
              
              {/* שערי מטבע */}
              <div className="glass-panel rounded-[3rem] p-10">
                <div className="flex justify-between items-center mb-8 border-b border-white/10 pb-6">
                  <h3 className="text-2xl font-black text-white text-3d flex items-center"><RefreshCw className="w-6 h-6 ml-3 text-emerald-400"/> שערי מט"ח למלגות</h3>
                  <button onClick={fetchExchangeRates} className="text-xs font-bold bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-300 border border-emerald-500/30 py-2 px-4 rounded-xl flex items-center transition-colors"><RefreshCw className="w-4 h-4 ml-2" /> סנכרון שערי בורסה</button>
                </div>
                <div className="flex gap-8">
                  <div className="flex-1 flex flex-col">
                    <label className="text-sm font-bold text-slate-400 mb-3">דולר ארה"ב (USD)</label>
                    <input type="number" step="0.01" value={settings.exchangeRates?.usd || 3.75} onChange={(e) => setSettings({...settings, exchangeRates: {...settings.exchangeRates, usd: parseFloat(e.target.value)}})} className="glass-input p-4 rounded-2xl font-black text-2xl tabular-nums text-white text-center"/>
                  </div>
                  <div className="flex-1 flex flex-col">
                    <label className="text-sm font-bold text-slate-400 mb-3">אירו אירופי (EUR)</label>
                    <input type="number" step="0.01" value={settings.exchangeRates?.eur || 4.00} onChange={(e) => setSettings({...settings, exchangeRates: {...settings.exchangeRates, eur: parseFloat(e.target.value)}})} className="glass-input p-4 rounded-2xl font-black text-2xl tabular-nums text-white text-center"/>
                  </div>
                </div>
              </div>

              {/* יעדים מתקדמים */}
              <div className="glass-panel rounded-[3rem] p-10">
                <h3 className="text-2xl font-black text-white mb-8 border-b border-white/10 pb-6 text-3d flex items-center"><Target className="w-6 h-6 ml-3 text-purple-400"/> מנוע הצבת קבלות</h3>
                
                <div className="space-y-4 mb-8 max-h-[180px] overflow-y-auto pr-1 custom-scrollbar">
                  {settings.goals.map((g, index) => {
                    const periodNames = { day: 'יומי', week: 'שבועי', month: 'חודשי' };
                    return (
                      <div key={index} className="flex justify-between items-center bg-black/20 p-4 rounded-2xl border border-white/5 hover:border-white/10 transition-colors">
                        <div className="flex flex-col">
                          <span className="font-bold text-slate-200">{g.name || 'קבלה'} ({periodNames[g.period || 'month']})</span>
                          <span className="text-xs text-slate-500 font-medium mt-1">פילטר: {g.project === 'all' ? 'הכל' : g.project}</span>
                        </div>
                        <div className="flex items-center gap-5">
                          <span className="font-mono font-black text-purple-300 bg-purple-500/10 border border-purple-500/20 px-4 py-1.5 rounded-xl">{g.type === 'money' ? `₪${g.target}` : `${g.target} שעות`}</span>
                          <button onClick={() => { const ng = [...settings.goals]; ng.splice(index, 1); setSettings({...settings, goals: ng}) }} className="text-rose-400 hover:text-rose-300 bg-white/5 p-2 rounded-lg"><Trash2 className="w-5 h-5"/></button>
                        </div>
                      </div>
                    )
                  })}
                  {settings.goals.length === 0 && <div className="text-slate-500 text-sm font-bold text-center py-4">הרשימה ריקה. הוסף קבלה טובה ראשונה.</div>}
                </div>
                
                <div className="bg-indigo-900/40 p-6 rounded-[2rem] border border-indigo-500/30 space-y-5">
                  <div className="flex gap-4">
                    <select id="new-goal-type" className="glass-input p-3.5 rounded-xl text-sm w-1/2 font-bold cursor-pointer"><option value="hours" className="bg-slate-800">קבלה: יעד שעות לימוד</option><option value="money" className="bg-slate-800">קבלה: סך מלגות (₪)</option></select>
                    <select id="new-goal-period" className="glass-input p-3.5 rounded-xl text-sm w-1/2 font-bold cursor-pointer"><option value="month" className="bg-slate-800">מחזור חודשי</option><option value="week" className="bg-slate-800">מחזור שבועי</option><option value="day" className="bg-slate-800">יעד יומי</option></select>
                  </div>
                  <div className="flex gap-4">
                    <select id="new-goal-project" className="glass-input p-3.5 rounded-xl text-sm w-1/2 font-bold cursor-pointer">
                      <option value="all" className="bg-slate-800">שיוך: לכלל מסגרות הלימוד</option>
                      {settings.projects.map(p => <option key={`goal-proj-${p.id}`} value={p.name} className="bg-slate-800">רק עבור: {p.name}</option>)}
                    </select>
                    <input id="new-goal-val" type="number" placeholder="הגדר כמות" className="glass-input p-3.5 rounded-xl text-sm w-1/2 tabular-nums font-black text-white text-center placeholder-slate-500" />
                  </div>
                  <button onClick={() => {
                    const type = document.getElementById('new-goal-type').value;
                    const period = document.getElementById('new-goal-period').value;
                    const project = document.getElementById('new-goal-project').value;
                    const target = Number(document.getElementById('new-goal-val').value);
                    if(target > 0) {
                      const titleMap = { money: 'יעד סך מלגות', hours: 'יעד השקעת עמל ויגיעה' };
                      setSettings({...settings, goals: [...settings.goals, { name: titleMap[type], type, target, period, project }]});
                      document.getElementById('new-goal-val').value = '';
                    }
                  }} className="w-full bg-indigo-600 hover:bg-indigo-500 text-white py-4 text-base font-black rounded-xl transition-all shadow-[0_0_20px_rgba(79,70,229,0.4)]">קבלת יעד חדש לענן <ChevronRight className="w-5 h-5 inline-block -mt-1"/></button>
                </div>
              </div>
              
              {/* סכנת מחיקה קבועה */}
              <div className="bg-rose-950/40 rounded-[3rem] shadow-[0_0_30px_rgba(225,29,72,0.15)] border border-rose-500/30 p-10 relative overflow-hidden group">
                <div className="absolute -left-10 -bottom-10 text-rose-500/10 group-hover:text-rose-500/20 transition-colors rotate-12"><AlertTriangle className="w-48 h-48"/></div>
                <h3 className="text-2xl font-black text-rose-400 mb-3 flex items-center relative z-10 text-3d"><AlertTriangle className="w-7 h-7 ml-3"/> אזהרה חמורה: גניזה מוחלטת</h3>
                <p className="text-base text-rose-300 font-medium mb-8 relative z-10">פעולה זו גונזת ומנקה את הענן מכל היסטוריית הלימוד, הקבלות והמסגרות שלך. אל תעשה זאת אלא אם זה הכרחי.</p>
                <button onClick={() => setShowDeleteWarning(true)} className="w-full bg-rose-500/10 text-rose-400 border-2 border-rose-500/50 hover:bg-rose-600 hover:text-white hover:border-rose-600 py-4 rounded-2xl font-black transition-all relative z-10 shadow-[0_0_15px_rgba(225,29,72,0.2)]">הפעל פרוטוקול גניזה</button>
              </div>

            </div>
            
            <div className="col-span-1 xl:col-span-2 flex justify-end mt-8 border-t border-white/10 pt-10 relative z-10">
              <button onClick={() => saveSettings(settings)} className="bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 text-white py-5 px-12 rounded-2xl font-black text-xl shadow-[0_0_30px_rgba(139,92,246,0.5)] flex items-center transition-all transform hover:scale-[1.02] border border-white/20">
                <Save className="w-7 h-7 ml-3" /> קביעת הנהגות ושמירה בענן
              </button>
            </div>
          </div>
        )}

        {/* ====== מסך 5: הוראות ומדריך ====== */}
        {activeTab === 'help' && (
           <div className="no-print glass-panel rounded-[3rem] p-10 sm:p-16 max-w-4xl mx-auto space-y-10 relative overflow-hidden">
               {/* 3D decorative background in help section */}
               <div className="absolute top-0 right-0 w-full h-64 bg-gradient-to-b from-indigo-500/10 to-transparent pointer-events-none"></div>

               <div className="text-center mb-16 relative z-10">
                   <h2 className="text-5xl font-black text-white mb-6 text-3d drop-shadow-2xl">שעון הסדרים PRO 3D 🚀</h2>
                   <p className="text-xl text-indigo-300 font-medium">ברוכים הבאים לסביבת הסטנדר הוירטואלית.</p>
               </div>

               <div className="space-y-8 relative z-10">
                   <div className="bg-black/30 p-8 rounded-3xl border border-indigo-500/30 hover:border-indigo-400 transition-colors group">
                       <h3 className="text-2xl font-black text-indigo-300 mb-4 flex items-center group-hover:text-indigo-200 transition-colors"><Play className="w-6 h-6 ml-3 fill-current" /> 1. כיצד מודדים ומחשבים זמן עמל?</h3>
                       <p className="text-slate-300 leading-relaxed font-medium text-lg">
                           נווטו ללשונית <b className="text-indigo-400 bg-indigo-500/10 px-2 py-0.5 rounded-lg border border-indigo-500/20">שעון לימוד נוכחי</b>. מודל התלת-מימד מגיב לתנועות שלכם. בחרו את מסגרת הלימוד ולחצו על <b className="text-emerald-400 bg-emerald-500/10 px-2 py-0.5 rounded-lg border border-emerald-500/20">התחל סדר לימוד כעת</b>.<br/>
                           עם סיום הסדר, המערכת תחשב מיידית את שעות הלימוד (ואת המלגה במידת הצורך) ותגבה את הנתונים ישירות לענן המשמרת.
                       </p>
                   </div>

                   <div className="bg-black/30 p-8 rounded-3xl border border-emerald-500/30 hover:border-emerald-400 transition-colors group">
                       <h3 className="text-2xl font-black text-emerald-300 mb-4 flex items-center group-hover:text-emerald-200 transition-colors"><Timer className="w-6 h-6 ml-3" /> 2. אלגוריתם שעת רצון (התמדה 3D)</h3>
                       <p className="text-slate-300 leading-relaxed font-medium text-lg">
                           לחצו על כפתור ה-<b className="text-amber-400 bg-amber-500/10 px-2 py-0.5 rounded-lg border border-amber-500/20">שעת רצון</b> למעלה. יפתח בפניכם חדר וירטואלי נקי מהסחות דעת לעמל תורה ברצף. המערכת תמדוד סדרי עבודה נטו ותתגמל אתכם בייצוג ויזואלי של צמיחה (עצים אקולוגיים המסמלים את אילן התורה 🌱). 
                       </p>
                   </div>

                   <div className="bg-black/30 p-8 rounded-3xl border border-purple-500/30 hover:border-purple-400 transition-colors group">
                       <h3 className="text-2xl font-black text-purple-300 mb-4 flex items-center group-hover:text-purple-200 transition-colors"><Target className="w-6 h-6 ml-3" /> 3. מנוע הקבלות החכם</h3>
                       <p className="text-slate-300 leading-relaxed font-medium text-lg">
                           הציבו לעצמכם יעדי לימוד. תחת <b className="text-purple-400 bg-purple-500/10 px-2 py-0.5 rounded-lg border border-purple-500/20">הנהגות והגדרות</b> תוכלו לקבל על עצמכם מטרות (למשל: ללמוד 40 שעות בשבוע). המערכת תנתח את העמל שלכם ותציג פסי התקדמות זוהרים ודינמיים בלשונית ה-<b className="text-indigo-400 bg-indigo-500/10 px-2 py-0.5 rounded-lg border border-indigo-500/20">מאזן וקבלות 3D</b>.
                       </p>
                   </div>

                   <div className="bg-black/30 p-8 rounded-3xl border border-slate-500/50 hover:border-slate-300 transition-colors group">
                       <h3 className="text-2xl font-black text-slate-200 mb-4 flex items-center group-hover:text-white transition-colors"><Download className="w-6 h-6 ml-3" /> 4. עריכת הפנקס וייצוא דוחות</h3>
                       <p className="text-slate-300 leading-relaxed font-medium text-lg">
                           כל סדרי הלימוד השמורים בענן זמינים ב-<b className="text-slate-100 bg-white/10 px-2 py-0.5 rounded-lg border border-white/20">פנקס גנזך</b>. תוכלו כעת לערוך כל רשומה ישירות בתוך הטבלה על ידי כפתור ה"עיפרון", לשנות זמני התחלה וסיום - והמערכת תחשב ותעדכן הכל אוטומטית בענן! ניתן גם לייצא הכל לאקסל מסודר.
                       </p>
                   </div>
               </div>

               <div className="mt-16 pt-12 border-t border-white/10 text-center relative z-10">
                   <div className="inline-block bg-black/40 px-12 py-8 rounded-[3rem] border border-white/10 backdrop-blur-md shadow-2xl">
                       <div className="text-sm font-bold text-slate-400 mb-2 uppercase tracking-widest">פיתוח ועיצוב המערכת</div>
                       <div className="text-4xl font-black text-white flex items-center justify-center mb-6 text-3d drop-shadow-[0_0_15px_rgba(255,255,255,0.3)]">
                           לב טוב ❤️
                       </div>
                       <a href="https://lev-good.github.io/Good-heart/" target="_blank" rel="noopener noreferrer" className="inline-flex items-center text-sm font-black text-indigo-900 bg-white hover:bg-indigo-50 px-6 py-3 rounded-xl shadow-[0_0_20px_rgba(255,255,255,0.4)] transition-all transform hover:scale-105">
                           ביקור באתר הבית העולמי <ExternalLink className="w-5 h-5 mr-2" />
                       </a>
                   </div>
               </div>
           </div>
        )}

      </main>

      {/* פוטר - קרדיטים */}
      <footer className="no-print mt-auto py-8 border-t border-white/5 bg-black/20 backdrop-blur-lg text-center relative z-20">
         <div className="text-slate-400 font-medium">
             שעון הסדרים PRO 3D | פיתוח ובנייה: <span className="font-black text-white tracking-wide">לב טוב</span>
         </div>
         <a href="https://lev-good.github.io/Good-heart/" target="_blank" rel="noopener noreferrer" className="inline-flex items-center text-sm font-bold text-slate-500 hover:text-indigo-400 mt-2 transition-colors">
            פורטפוליו ומידע נוסף <ExternalLink className="w-4 h-4 mr-1" />
         </a>
      </footer>

    </div>
  );
}
