# <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>DuoChat — Private 2-Person Persistent Chat</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Font: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    }
                }
            }
        };
    </script>
    <style>
        body { font-family: 'Inter', system-ui, sans-serif; }
        /* Custom subtle scrollbar */
        #messages-container::-webkit-scrollbar { width: 6px; }
        #messages-container::-webkit-scrollbar-track { background: transparent; }
        #messages-container::-webkit-scrollbar-thumb {
            background-color: rgba(148, 163, 184, 0.45);
            border-radius: 9999px;
        }
    </style>
</head>
<body class="bg-slate-100 dark:bg-slate-950 text-slate-900 dark:text-slate-100 min-h-screen flex items-center justify-center p-0 sm:p-4 transition-colors duration-200">

    <!-- Main Chat App Container -->
    <div class="w-full max-w-3xl h-screen sm:h-[90vh] bg-white dark:bg-slate-900 sm:rounded-3xl shadow-2xl border border-slate-200 dark:border-slate-800 flex flex-col overflow-hidden">

        <!-- Header -->
        <header class="px-4 py-3 bg-white/90 dark:bg-slate-900/90 backdrop-blur border-b border-slate-200 dark:border-slate-800 flex items-center justify-between gap-2">
            <div class="flex items-center gap-3 min-w-0">
                <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center text-white font-bold shadow-md shrink-0">
                    D
                </div>
                <div class="min-w-0">
                    <div class="flex items-center gap-2">
                        <h1 class="font-bold text-base truncate">DuoChat</h1>
                        <span id="sync-badge" class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-medium bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                            Local Ready
                        </span>
                    </div>
                    <p class="text-xs text-slate-500 dark:text-slate-400 truncate">
                        Room: <span id="room-label" class="font-semibold text-indigo-600 dark:text-indigo-400">loading...</span>
                        • <span id="user-name-btn" class="underline cursor-pointer hover:text-indigo-500" title="Click to change your name">Set name</span>
                    </p>
                </div>
            </div>

            <!-- Action Buttons -->
            <div class="flex items-center gap-1.5 shrink-0">
                <button id="theme-toggle-btn" type="button" title="Toggle dark/light mode" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition text-sm">
                    🌙
                </button>
                <button id="new-room-btn" type="button" title="Create or join custom room" class="px-2.5 py-1.5 rounded-xl text-xs font-medium bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition">
                    + Room
                </button>
                <button id="copy-link-btn" type="button" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-indigo-600 hover:bg-indigo-700 text-white shadow-sm transition">
                    Copy Invite Link
                </button>
                <button id="logout-btn" type="button" class="px-3 py-1.5 rounded-xl text-xs font-medium bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 transition">
                    Log Out
                </button>
            </div>
        </header>

        <!-- Messages Area -->
        <main id="messages-container" class="flex-1 overflow-y-auto p-4 space-y-3 bg-slate-50 dark:bg-slate-950/60">
            <div id="empty-state" class="h-full flex flex-col items-center justify-center text-center px-6 text-slate-400 dark:text-slate-500">
                <div class="text-4xl mb-3">💬</div>
                <p class="font-medium text-slate-600 dark:text-slate-300">Your private 2-person chat is ready</p>
                <p class="text-xs mt-1 max-w-xs">
                    Click <strong>Copy Invite Link</strong> and send it to the other person. All messages stay saved forever whenever you reopen the same link.
                </p>
            </div>
        </main>

        <!-- Toast Notification -->
        <div id="toast" class="hidden fixed bottom-20 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-xl bg-slate-900 text-white text-xs font-medium shadow-lg"></div>

        <!-- Message Input Bar -->
        <footer class="p-3 bg-white dark:bg-slate-900 border-t border-slate-200 dark:border-slate-800">
            <form id="message-form" class="flex items-end gap-2">
                <textarea
                    id="message-input"
                    rows="1"
                    placeholder="Write a message..."
                    class="flex-1 resize-none max-h-32 px-4 py-2.5 rounded-2xl bg-slate-100 dark:bg-slate-800 text-slate-900 dark:text-white placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm"
                ></textarea>
                <button
                    type="submit"
                    class="px-5 py-2.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white font-semibold text-sm shadow-md transition shrink-0"
                >
                    Send
                </button>
            </form>
        </footer>
    </div>

    <!-- Main Script (Supports Firebase Cloud Sync + Automatic Local Fallback) -->
    <script type="module">
        // =========================================================================
        // OPTIONAL: PASTE YOUR FIREBASE CONFIG BELOW FOR LIVE ONLINE CLOUD SYNC
        // 1. Go to https://console.firebase.google.com/ -> Create free project
        // 2. Enable Firestore Database (Start in test mode for quick setup)
        // 3. Copy your Web App firebaseConfig and paste it below:
        // =========================================================================
        const firebaseConfig = {
            apiKey: "",
            authDomain: "",
            projectId: "",
            storageBucket: "",
            messagingSenderId: "",
            appId: ""
        };

        // Check if Firebase is configured
        const isFirebaseConfigured = Boolean(firebaseConfig.apiKey && firebaseConfig.projectId);

        let db = null;
        let firestoreApi = null;

        // DOM Elements
        const messagesContainer = document.getElementById('messages-container');
        const emptyState = document.getElementById('empty-state');
        const messageForm = document.getElementById('message-form');
        const messageInput = document.getElementById('message-input');
        const roomLabel = document.getElementById('room-label');
        const userNameBtn = document.getElementById('user-name-btn');
        const copyLinkBtn = document.getElementById('copy-link-btn');
        const newRoomBtn = document.getElementById('new-room-btn');
        const logoutBtn = document.getElementById('logout-btn');
        const themeToggleBtn = document.getElementById('theme-toggle-btn');
        const syncBadge = document.getElementById('sync-badge');
        const toast = document.getElementById('toast');

        // Helper: Toast message (replaces alert())
        function showToast(text) {
            toast.textContent = text;
            toast.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => toast.classList.add('hidden'), 2600);
        }

        // Helper: Generate random room or user ID
        function randomId(prefix = 'id') {
            return `${prefix}-${Math.random().toString(36).slice(2, 8)}`;
        }

        // Load or create persistent User ID & Name
        let currentUserId = localStorage.getItem('duochat_uid');
        if (!currentUserId) {
            currentUserId = randomId('u');
            localStorage.setItem('duochat_uid', currentUserId);
        }
        let currentUserName = localStorage.getItem('duochat_name') || '';

        // Load Room ID from URL (?room=...)
        const urlParams = new URLSearchParams(window.location.search);
        let roomId = urlParams.get('room') || localStorage.getItem('duochat_last_room') || randomId('duo');
        roomId = roomId.toLowerCase().replace(/[^a-z0-9-_]/g, '-');
        localStorage.setItem('duochat_last_room', roomId);
        roomLabel.textContent = roomId;

        function updateUrlRoom(newRoomId) {
            try {
                if (window.location.protocol === 'blob:') return;
                const url = new URL(window.location.href);
                url.searchParams.set('room', newRoomId);
                window.history.replaceState({}, '', url.toString());
            } catch (err) {
                console.warn('Could not update URL:', err);
            }
        }
        updateUrlRoom(roomId);

        // Dark/Light Mode
        if (localStorage.getItem('duochat_theme') === 'dark') {
            document.documentElement.classList.add('dark');
            themeToggleBtn.textContent = '☀️';
        }
        themeToggleBtn.addEventListener('click', () => {
            const isDark = document.documentElement.classList.toggle('dark');
            localStorage.setItem('duochat_theme', isDark ? 'dark' : 'light');
            themeToggleBtn.textContent = isDark ? '☀️' : '🌙';
        });

        // Update Name Display
        function refreshNameUI() {
            userNameBtn.textContent = currentUserName || 'Set name';
        }
        refreshNameUI();

        // Modal: Ask for display name
        function openNameModal(force = false) {
            if (document.getElementById('name-modal')) return;
            const modal = document.createElement('div');
            modal.id = 'name-modal';
            modal.className = 'fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm p-4';
            modal.innerHTML = `
                <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-2xl max-w-sm w-full p-6 border border-slate-200 dark:border-slate-700">
                    <h2 class="text-lg font-bold mb-1">Welcome to DuoChat</h2>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">Enter your name so the other person knows who sent each message.</p>
                    <input id="modal-name-input" type="text" maxlength="24" value="${currentUserName.replace(/"/g, '&quot;')}" placeholder="Your name (e.g., Alex)"
                        class="w-full px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 mb-4" />
                    <div class="flex gap-2 justify-end">
                        ${!force ? '<button id="cancel-name-btn" class="px-4 py-2 rounded-xl text-sm bg-slate-100 dark:bg-slate-800">Cancel</button>' : ''}
                        <button id="save-name-btn" class="px-5 py-2 rounded-xl text-sm font-semibold bg-indigo-600 hover:bg-indigo-700 text-white">Save</button>
                    </div>
                </div>
            `;
            document.body.appendChild(modal);
            const input = modal.querySelector('#modal-name-input');
            input.focus();

            const save = () => {
                const val = input.value.trim();
                if (!val) return;
                currentUserName = val;
                localStorage.setItem('duochat_name', val);
                refreshNameUI();
                modal.remove();
            };

            modal.querySelector('#save-name-btn').addEventListener('click', save);
            input.addEventListener('keydown', (e) => { if (e.key === 'Enter') save(); });
            const cancelBtn = modal.querySelector('#cancel-name-btn');
            if (cancelBtn) cancelBtn.addEventListener('click', () => modal.remove());
        }
        userNameBtn.addEventListener('click', () => openNameModal(false));

        // Modal: Custom Room
        newRoomBtn.addEventListener('click', () => {
            const modal = document.createElement('div');
            modal.className = 'fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm p-4';
            modal.innerHTML = `
                <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-2xl max-w-sm w-full p-6 border border-slate-200 dark:border-slate-700">
                    <h2 class="text-lg font-bold mb-1">Create or Join Room</h2>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">Enter a custom room word to generate your personal shareable link.</p>
                    <input id="modal-room-input" type="text" maxlength="32" value="${roomId}" placeholder="e.g. alex-and-sam"
                        class="w-full px-4 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 mb-4" />
                    <div class="flex gap-2 justify-end">
                        <button id="cancel-room-btn" class="px-4 py-2 rounded-xl text-sm bg-slate-100 dark:bg-slate-800">Cancel</button>
                        <button id="join-room-btn" class="px-5 py-2 rounded-xl text-sm font-semibold bg-indigo-600 hover:bg-indigo-700 text-white">Open Room</button>
                    </div>
                </div>
            `;
            document.body.appendChild(modal);
            const input = modal.querySelector('#modal-room-input');
            input.focus();
            input.select();

            modal.querySelector('#cancel-room-btn').addEventListener('click', () => modal.remove());
            modal.querySelector('#join-room-btn').addEventListener('click', () => {
                const nextRoom = input.value.trim().toLowerCase().replace(/[^a-z0-9-_]/g, '-');
                if (!nextRoom) return;
                roomId = nextRoom;
                localStorage.setItem('duochat_last_room', roomId);
                roomLabel.textContent = roomId;
                updateUrlRoom(roomId);
                modal.remove();
                subscribeToRoom();
                showToast(`Switched to room: ${roomId}`);
            });
        });

        // Copy Invite Link (uses execCommand fallback for iframe safety)
        copyLinkBtn.addEventListener('click', () => {
            let shareUrl = window.location.href;
            try {
                const url = new URL(window.location.href);
                url.searchParams.set('room', roomId);
                shareUrl = url.toString();
            } catch (_) {}
            const tempInput = document.createElement('input');
            tempInput.value = shareUrl;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast('Invite link copied! Share it with the other person.');
        });

        // Log Out WITHOUT deleting any messages
        logoutBtn.addEventListener('click', () => {
            const overlay = document.createElement('div');
            overlay.className = 'fixed inset-0 z-50 flex items-center justify-center bg-black/60 backdrop-blur-sm p-4';
            overlay.innerHTML = `
                <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-2xl max-w-sm w-full p-6 text-center border border-slate-200 dark:border-slate-700">
                    <h3 class="text-lg font-bold mb-2">You have logged out</h3>
                    <p class="text-sm text-slate-600 dark:text-slate-300 mb-5">
                        Your chat history is permanently saved. Reopen this exact room link anytime to continue chatting.
                    </p>
                    <button id="rejoin-btn" class="w-full py-2.5 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold transition">
                        Re-enter Chat Room
                    </button>
                </div>
            `;
            document.body.appendChild(overlay);
            overlay.querySelector('#rejoin-btn').addEventListener('click', () => overlay.remove());
        });

        // Room Full (2/2) Modal
        function showRoomFullModal() {
            if (document.getElementById('room-full-overlay')) return;
            const overlay = document.createElement('div');
            overlay.id = 'room-full-overlay';
            overlay.className = 'fixed inset-0 z-50 flex items-center justify-center bg-black/70 backdrop-blur-sm p-4';
            overlay.innerHTML = `
                <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-2xl max-w-sm w-full p-6 text-center border border-rose-200 dark:border-rose-800">
                    <h3 class="text-lg font-bold text-rose-600 dark:text-rose-400 mb-2">Room Full (2/2)</h3>
                    <p class="text-sm text-slate-600 dark:text-slate-300">
                        This private chat is strictly for 2 people only. Ask one of the participants for a new room link.
                    </p>
                </div>
            `;
            document.body.appendChild(overlay);
        }

        // Delete Message Confirmation Modal
        function confirmDeleteMessage(messageId) {
            const modal = document.createElement('div');
            modal.className = 'fixed inset-0 z-50 flex items-center justify-center bg-black/50 backdrop-blur-sm p-4';
            modal.innerHTML = `
                <div class="bg-white dark:bg-slate-900 rounded-2xl shadow-xl max-w-xs w-full p-5 text-center border border-slate-200 dark:border-slate-700">
                    <h4 class="font-semibold mb-2">Delete message?</h4>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">This will permanently remove only this message.</p>
                    <div class="flex gap-2 justify-center">
                        <button id="cancel-del-btn" class="px-4 py-2 rounded-xl text-sm bg-slate-100 dark:bg-slate-800">Cancel</button>
                        <button id="confirm-del-btn" class="px-4 py-2 rounded-xl text-sm font-medium bg-rose-600 text-white hover:bg-rose-700">Delete</button>
                    </div>
                </div>
            `;
            document.body.appendChild(modal);
            modal.querySelector('#cancel-del-btn').addEventListener('click', () => modal.remove());
            modal.querySelector('#confirm-del-btn').addEventListener('click', async () => {
                await deleteMessage(messageId);
                modal.remove();
            });
        }

        // Format Date / Time
        function formatTime(ts) {
            return new Date(ts).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
        }
        function formatDateLabel(ts) {
            const d = new Date(ts);
            const today = new Date();
            if (d.toDateString() === today.toDateString()) return 'Today';
            const yesterday = new Date();
            yesterday.setDate(today.getDate() - 1);
            if (d.toDateString() === yesterday.toDateString()) return 'Yesterday';
            return d.toLocaleDateString([], { month: 'short', day: 'numeric', year: 'numeric' });
        }

        // Render Messages
        function renderMessages(list) {
            messagesContainer.innerHTML = '';
            if (!list.length) {
                messagesContainer.appendChild(emptyState);
                return;
            }
            let lastDate = '';
            list.forEach((msg) => {
                const dateLabel = formatDateLabel(msg.createdAt || Date.now());
                if (dateLabel !== lastDate) {
                    lastDate = dateLabel;
                    const divider = document.createElement('div');
                    divider.className = 'flex justify-center my-2';
                    divider.innerHTML = `<span class="px-3 py-1 rounded-full text-[11px] font-medium bg-slate-200/80 dark:bg-slate-800 text-slate-600 dark:text-slate-300">${dateLabel}</span>`;
                    messagesContainer.appendChild(divider);
                }

                const isMine = msg.senderId === currentUserId;
                const row = document.createElement('div');
                row.className = `flex flex-col ${isMine ? 'items-end' : 'items-start'} group`;

                const safeText = (msg.text || '')
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/\n/g, '<br>');

                row.innerHTML = `
                    <span class="text-[11px] text-slate-400 mb-1 px-1">${isMine ? 'You' : (msg.senderName || 'Partner')}</span>
                    <div class="flex items-end gap-1.5 max-w-[85%] sm:max-w-[72%]">
                        ${isMine ? `<button class="delete-btn opacity-0 group-hover:opacity-100 text-[11px] text-rose-500 hover:underline px-1 transition" title="Delete message">Delete</button>` : ''}
                        <div class="px-4 py-2.5 rounded-2xl text-sm shadow-sm leading-relaxed ${
                            isMine
                                ? 'bg-indigo-600 text-white rounded-br-md'
                                : 'bg-white dark:bg-slate-800 text-slate-900 dark:text-slate-100 border border-slate-200 dark:border-slate-700 rounded-bl-md'
                        }">
                            ${safeText}
                        </div>
                    </div>
                    <span class="text-[10px] text-slate-400 mt-1 px-1">${formatTime(msg.createdAt || Date.now())}</span>
                `;

                const delBtn = row.querySelector('.delete-btn');
                if (delBtn) delBtn.addEventListener('click', () => confirmDeleteMessage(msg.id));
                messagesContainer.appendChild(row);
            });
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        // LocalStorage Fallback Store (used when Firebase config is empty)
        const getLocalKey = () => `duochat_messages_${roomId}`;
        function loadLocalMessages() {
            try { return JSON.parse(localStorage.getItem(getLocalKey()) || '[]'); }
            catch { return []; }
        }
        function saveLocalMessages(arr) {
            localStorage.setItem(getLocalKey(), JSON.stringify(arr));
        }

        // Cloud / Local Operations
        let unsubscribe = null;

        async function subscribeToRoom() {
            if (unsubscribe) { unsubscribe(); unsubscribe = null; }

            if (isFirebaseConfigured && db && firestoreApi) {
                const { collection, doc, getDoc, setDoc, onSnapshot, query, orderBy } = firestoreApi;
                // Enforce 2-person limit
                try {
                    const metaRef = doc(db, 'duochat_rooms', roomId);
                    const snap = await getDoc(metaRef);
                    const participants = snap.exists() && Array.isArray(snap.data().participants) ? snap.data().participants : [];
                    const alreadyIn = participants.some((p) => p.uid === currentUserId);
                    if (!alreadyIn && participants.length >= 2) {
                        showRoomFullModal();
                        return;
                    }
                    if (!alreadyIn) {
                        await setDoc(metaRef, {
                            participants: [...participants, { uid: currentUserId, name: currentUserName || 'User', joinedAt: Date.now() }]
                        }, { merge: true });
                    }
                } catch (err) {
                    console.warn('Room limit check skipped:', err);
                }

                const q = query(collection(db, 'duochat_rooms', roomId, 'messages'), orderBy('createdAt', 'asc'));
                unsubscribe = onSnapshot(q, (snapshot) => {
                    const msgs = snapshot.docs.map((d) => ({ id: d.id, ...d.data() }));
                    renderMessages(msgs);
                });
            } else {
                renderMessages(loadLocalMessages());
            }
        }

        async function sendMessage(text) {
            const payload = {
                text,
                senderId: currentUserId,
                senderName: currentUserName || 'Anonymous',
                createdAt: Date.now()
            };

            if (isFirebaseConfigured && db && firestoreApi) {
                const { collection, addDoc } = firestoreApi;
                await addDoc(collection(db, 'duochat_rooms', roomId, 'messages'), payload);
            } else {
                const msgs = loadLocalMessages();
                msgs.push({ id: randomId('m'), ...payload });
                saveLocalMessages(msgs);
                renderMessages(msgs);
            }
        }

        async function deleteMessage(messageId) {
            if (isFirebaseConfigured && db && firestoreApi) {
                const { doc, deleteDoc } = firestoreApi;
                await deleteDoc(doc(db, 'duochat_rooms', roomId, 'messages', messageId));
            } else {
                const msgs = loadLocalMessages().filter((m) => m.id !== messageId);
                saveLocalMessages(msgs);
                renderMessages(msgs);
            }
            showToast('Message deleted');
        }

        // Form Submit
        messageForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            const text = messageInput.value.trim();
            if (!text) return;
            messageInput.value = '';
            messageInput.style.height = 'auto';
            try {
                await sendMessage(text);
            } catch (err) {
                console.error(err);
                showToast('Could not send message. Check connection.');
            }
        });

        // Submit on Enter (Shift+Enter for new line)
        messageInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                messageForm.requestSubmit();
            }
        });

        // Auto-grow textarea
        messageInput.addEventListener('input', () => {
            messageInput.style.height = 'auto';
            messageInput.style.height = Math.min(messageInput.scrollHeight, 128) + 'px';
        });

        // Boot App
        async function init() {
            if (isFirebaseConfigured) {
                try {
                    const { initializeApp } = await import('https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js');
                    firestoreApi = await import('https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js');
                    const app = initializeApp(firebaseConfig);
                    db = firestoreApi.getFirestore(app);
                    syncBadge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Cloud Synced`;
                } catch (err) {
                    console.error('Firebase init failed, using local fallback:', err);
                }
            }
            if (!currentUserName) openNameModal(true);
            subscribeToRoom();
        }
        init();
    </script>
</body>
</html>
