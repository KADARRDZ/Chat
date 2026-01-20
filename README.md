<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>دردشة حقيقية مع الأصدقاء</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-auth-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            color: #333;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            height: 95vh;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        /* إضافة نمط الشاشة المدمجة */
        .auth-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 40px;
            height: 100%;
        }

        .auth-box {
            background: white;
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 400px;
        }

        .auth-tabs {
            display: flex;
            margin-bottom: 30px;
            border-bottom: 2px solid #eee;
        }

        .auth-tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            font-weight: 600;
            color: #666;
            transition: all 0.3s;
        }

        .auth-tab.active {
            color: #4a54e1;
            border-bottom: 3px solid #4a54e1;
        }

        .auth-form {
            display: none;
        }

        .auth-form.active {
            display: block;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #555;
            font-weight: 600;
        }

        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            transition: border 0.3s;
        }

        .form-control:focus {
            outline: none;
            border-color: #4a54e1;
        }

        .auth-btn {
            width: 100%;
            padding: 15px;
            background: #4a54e1;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.3s;
            margin-top: 10px;
        }

        .auth-btn:hover {
            background: #1a2a6c;
        }

        .error-message {
            background: #ffebee;
            color: #c62828;
            padding: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
            text-align: center;
            display: none;
        }

        header {
            background: linear-gradient(to right, #1a2a6c, #4a54e1);
            color: white;
            padding: 20px;
            text-align: center;
            border-bottom: 5px solid #fdbb2d;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .user-avatar-header {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: #fdbb2d;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 18px;
        }

        .logout-btn {
            background: #f44336;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
        }

        .main-content {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        .users-sidebar {
            width: 250px;
            background-color: #f5f5f5;
            border-left: 2px solid #e0e0e0;
            padding: 20px;
            overflow-y: auto;
        }

        .chat-area {
            flex: 1;
            display: flex;
            flex-direction: column;
            padding: 20px;
        }

        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            background-color: #f9f9f9;
            border-radius: 15px;
            margin-bottom: 20px;
            border: 1px solid #e0e0e0;
        }

        .message {
            margin-bottom: 20px;
            display: flex;
            flex-direction: column;
            max-width: 70%;
        }

        .message.sent {
            align-self: flex-end;
            align-items: flex-end;
        }

        .message.received {
            align-self: flex-start;
            align-items: flex-start;
        }

        .message-content {
            padding: 15px;
            border-radius: 18px;
            font-size: 1rem;
            line-height: 1.5;
            word-wrap: break-word;
        }

        .message.sent .message-content {
            background-color: #4a54e1;
            color: white;
            border-bottom-right-radius: 5px;
        }

        .message.received .message-content {
            background-color: #e0e0e0;
            color: #333;
            border-bottom-left-radius: 5px;
        }

        .message-info {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 5px;
            font-size: 0.85rem;
            color: #666;
        }

        .input-area {
            display: flex;
            gap: 15px;
            padding: 15px;
            background-color: white;
            border-radius: 15px;
            border: 1px solid #e0e0e0;
        }

        .message-input {
            flex: 1;
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 10px;
            font-size: 1rem;
            resize: none;
            height: 60px;
            outline: none;
            transition: border 0.3s;
        }

        .btn {
            padding: 15px 25px;
            border: none;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-send {
            background-color: #4a54e1;
            color: white;
        }

        .btn-send:hover {
            background-color: #1a2a6c;
            transform: translateY(-3px);
        }

        .user-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 15px;
            margin-bottom: 10px;
            background-color: white;
            border-radius: 10px;
            border: 1px solid #e0e0e0;
            transition: all 0.3s;
            cursor: pointer;
        }

        .user-item.active {
            border-color: #4a54e1;
            background-color: #eef2ff;
        }

        .online-dot {
            width: 12px;
            height: 12px;
            background-color: #4CAF50;
            border-radius: 50%;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.5; }
            100% { opacity: 1; }
        }

        .typing-indicator {
            color: #666;
            font-style: italic;
            padding: 10px;
            display: none;
        }

        @media (max-width: 768px) {
            .main-content {
                flex-direction: column;
            }
            
            .users-sidebar {
                width: 100%;
                border-left: none;
                border-bottom: 2px solid #e0e0e0;
                max-height: 200px;
            }
            
            .input-area {
                flex-direction: column;
            }
            
            .message {
                max-width: 85%;
            }
        }
    </style>
</head>
<body>
    <div class="container" id="app-container">
        <!-- واجهة تسجيل الدخول/التسجيل -->
        <div class="auth-container" id="auth-container">
            <div class="auth-box">
                <div class="auth-tabs">
                    <div class="auth-tab active" id="login-tab">تسجيل الدخول</div>
                    <div class="auth-tab" id="register-tab">إنشاء حساب</div>
                </div>
                
                <div class="error-message" id="auth-error"></div>
                
                <form id="login-form" class="auth-form active">
                    <div class="form-group">
                        <label for="login-email">البريد الإلكتروني</label>
                        <input type="email" id="login-email" class="form-control" required>
                    </div>
                    <div class="form-group">
                        <label for="login-password">كلمة المرور</label>
                        <input type="password" id="login-password" class="form-control" required>
                    </div>
                    <button type="submit" class="auth-btn">تسجيل الدخول</button>
                </form>
                
                <form id="register-form" class="auth-form">
                    <div class="form-group">
                        <label for="register-name">الاسم الكامل</label>
                        <input type="text" id="register-name" class="form-control" required>
                    </div>
                    <div class="form-group">
                        <label for="register-email">البريد الإلكتروني</label>
                        <input type="email" id="register-email" class="form-control" required>
                    </div>
                    <div class="form-group">
                        <label for="register-password">كلمة المرور (6 أحرف على الأقل)</label>
                        <input type="password" id="register-password" class="form-control" required minlength="6">
                    </div>
                    <button type="submit" class="auth-btn">إنشاء حساب</button>
                </form>
            </div>
        </div>

        <!-- واجهة الدردشة الرئيسية -->
        <div id="chat-container" style="display: none;">
            <header>
                <h1><i class="fas fa-comments"></i> دردشة حقيقية مع الأصدقاء</h1>
                <div class="user-info">
                    <div class="user-avatar-header" id="user-avatar">?</div>
                    <span id="user-name">مستخدم</span>
                    <button class="logout-btn" id="logout-btn">
                        <i class="fas fa-sign-out-alt"></i> خروج
                    </button>
                </div>
            </header>
            
            <div class="main-content">
                <div class="chat-area">
                    <div class="chat-messages" id="chat-messages">
                        <!-- الرسائل تظهر هنا من Firebase -->
                    </div>
                    
                    <div class="typing-indicator" id="typing-indicator"></div>
                    
                    <div class="input-area">
                        <textarea class="message-input" id="message-input" placeholder="اكتب رسالتك هنا..."></textarea>
                        <button class="btn btn-send" id="send-btn">
                            <i class="fas fa-paper-plane"></i> إرسال
                        </button>
                    </div>
                    
                    <div class="instructions">
                        <h3>معلومات عن الدردشة:</h3>
                        <p>• جميع الرسائل يتم حفظها في قاعدة بيانات حقيقية</p>
                        <p>• يمكن لأصدقائك رؤية الرسائل فور إرسالها</p>
                        <p>• الرابط: <span id="chat-link"></span></p>
                    </div>
                </div>
                
                <div class="users-sidebar">
                    <h3><i class="fas fa-users"></i> المستخدمون المتصلون</h3>
                    <div id="online-users">
                        <!-- المستخدمون المتصلون يظهرون هنا -->
                    </div>
                    <div style="margin-top: 20px;">
                        <h3>إضافة صديق</h3>
                        <div class="form-group" style="margin-top: 10px;">
                            <input type="email" id="friend-email" class="form-control" placeholder="بريد الصديق">
                            <button class="auth-btn" id="add-friend-btn" style="margin-top: 10px;">إضافة صديق</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // 🔥 إعدادات Firebase - الإعدادات الخاصة بك
        const firebaseConfig = {
            apiKey: "AIzaSyDDWBEDOZnrv6EzN4bW1aBu_FOG9Qe_aZE",
            authDomain: "chat-voix-93d9c.firebaseapp.com",
            databaseURL: "https://chat-voix-93d9c-default-rtdb.firebaseio.com",
            projectId: "chat-voix-93d9c",
            storageBucket: "chat-voix-93d9c.firebasestorage.app",
            messagingSenderId: "346552619961",
            appId: "1:346552619961:web:5e4fc5116d26621dacdc68",
            measurementId: "G-2B7ZX20FEL"
        };

        // تهيئة Firebase
        firebase.initializeApp(firebaseConfig);
        const auth = firebase.auth();
        const database = firebase.database();

        // متغيرات التطبيق
        let currentUser = null;
        let currentChatId = null;
        let friendsList = [];
        let onlineUsers = {};

        // عناصر DOM
        const authContainer = document.getElementById('auth-container');
        const chatContainer = document.getElementById('chat-container');
        const loginForm = document.getElementById('login-form');
        const registerForm = document.getElementById('register-form');
        const loginTab = document.getElementById('login-tab');
        const registerTab = document.getElementById('register-tab');
        const authError = document.getElementById('auth-error');
        const logoutBtn = document.getElementById('logout-btn');
        const userNameElement = document.getElementById('user-name');
        const userAvatarElement = document.getElementById('user-avatar');
        const chatMessages = document.getElementById('chat-messages');
        const messageInput = document.getElementById('message-input');
        const sendBtn = document.getElementById('send-btn');
        const onlineUsersElement = document.getElementById('online-users');
        const friendEmailInput = document.getElementById('friend-email');
        const addFriendBtn = document.getElementById('add-friend-btn');
        const typingIndicator = document.getElementById('typing-indicator');
        const chatLinkElement = document.getElementById('chat-link');

        // تبديل بين تسجيل الدخول والتسجيل
        loginTab.addEventListener('click', () => {
            loginTab.classList.add('active');
            registerTab.classList.remove('active');
            loginForm.classList.add('active');
            registerForm.classList.remove('active');
            authError.style.display = 'none';
        });

        registerTab.addEventListener('click', () => {
            registerTab.classList.add('active');
            loginTab.classList.remove('active');
            registerForm.classList.add('active');
            loginForm.classList.remove('active');
            authError.style.display = 'none';
        });

        // تسجيل الدخول
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const email = document.getElementById('login-email').value;
            const password = document.getElementById('login-password').value;
            
            auth.signInWithEmailAndPassword(email, password)
                .then((userCredential) => {
                    currentUser = userCredential.user;
                    loadUserData();
                })
                .catch((error) => {
                    showAuthError(error.message);
                });
        });

        // إنشاء حساب جديد
        registerForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('register-name').value;
            const email = document.getElementById('register-email').value;
            const password = document.getElementById('register-password').value;
            
            auth.createUserWithEmailAndPassword(email, password)
                .then((userCredential) => {
                    currentUser = userCredential.user;
                    // حفظ بيانات المستخدم في قاعدة البيانات
                    return database.ref('users/' + currentUser.uid).set({
                        name: name,
                        email: email,
                        createdAt: firebase.database.ServerValue.TIMESTAMP
                    });
                })
                .then(() => {
                    loadUserData();
                })
                .catch((error) => {
                    showAuthError(error.message);
                });
        });

        // تسجيل الخروج
        logoutBtn.addEventListener('click', () => {
            // تحديث حالة الاتصال قبل الخروج
            if (currentUser) {
                database.ref('users/' + currentUser.uid + '/online').set(false);
                database.ref('users/' + currentUser.uid + '/lastSeen').set(firebase.database.ServerValue.TIMESTAMP);
            }
            
            auth.signOut().then(() => {
                currentUser = null;
                authContainer.style.display = 'flex';
                chatContainer.style.display = 'none';
                chatMessages.innerHTML = '';
                onlineUsersElement.innerHTML = '';
            });
        });

        // عرض رسالة الخطأ
        function showAuthError(message) {
            authError.textContent = message;
            authError.style.display = 'block';
        }

        // تحميل بيانات المستخدم
        function loadUserData() {
            database.ref('users/' + currentUser.uid).once('value')
                .then((snapshot) => {
                    const userData = snapshot.val();
                    userNameElement.textContent = userData.name || 'مستخدم';
                    userAvatarElement.textContent = userData.name ? userData.name.charAt(0) : '?';
                    
                    // تحديث حالة الاتصال
                    updateOnlineStatus();
                    
                    // إظهار واجهة الدردشة
                    authContainer.style.display = 'none';
                    chatContainer.style.display = 'flex';
                    
                    // عرض رابط الدردشة
                    const chatUrl = window.location.href;
                    chatLinkElement.textContent = chatUrl;
                    chatLinkElement.innerHTML = `<a href="${chatUrl}" target="_blank">${chatUrl}</a>`;
                    
                    // تحميل الأصدقاء
                    loadFriends();
                    
                    // تحميل الرسائل العامة
                    loadMessages();
                    
                    // الاستماع للمستخدمين المتصلين
                    listenToOnlineUsers();
                });
        }

        // تحديث حالة الاتصال
        function updateOnlineStatus() {
            const userStatusRef = database.ref('users/' + currentUser.uid);
            
            // تعيين المستخدم كمتصفح
            userStatusRef.update({
                online: true,
                lastSeen: firebase.database.ServerValue.TIMESTAMP,
                name: userNameElement.textContent
            });
            
            // تحديث حالة الاتصال عند الخروج
            const disconnectRef = database.ref('.info/connected');
            disconnectRef.on('value', (snap) => {
                if (snap.val() === false) {
                    userStatusRef.update({
                        online: false,
                        lastSeen: firebase.database.ServerValue.TIMESTAMP
                    });
                }
            });
        }

        // تحميل قائمة الأصدقاء
        function loadFriends() {
            database.ref('friends/' + currentUser.uid).on('value', (snapshot) => {
                friendsList = [];
                onlineUsersElement.innerHTML = '<h4>الأصدقاء</h4>';
                
                snapshot.forEach((friendSnap) => {
                    const friendId = friendSnap.key;
                    const friendData = friendSnap.val();
                    
                    friendsList.push({
                        id: friendId,
                        ...friendData
                    });
                    
                    // عرض حالة الصديق
                    database.ref('users/' + friendId).on('value', (userSnap) => {
                        const userData = userSnap.val();
                        if (userData) {
                            updateFriendDisplay(friendId, userData);
                        }
                    });
                });
                
                // إذا لم يكن لديك أصدقاء
                if (friendsList.length === 0) {
                    onlineUsersElement.innerHTML += '<p>لا يوجد أصدقاء بعد. أضف أصدقاء باستخدام البريد الإلكتروني.</p>';
                }
            });
        }

        // تحديث عرض الصديق
        function updateFriendDisplay(friendId, userData) {
            let friendElement = document.getElementById('friend-' + friendId);
            
            if (!friendElement) {
                friendElement = document.createElement('div');
                friendElement.className = 'user-item';
                friendElement.id = 'friend-' + friendId;
                friendElement.innerHTML = `
                    <div class="user-avatar">${userData.name ? userData.name.charAt(0) : '?'}</div>
                    <div>
                        <div class="user-name">${userData.name || 'مستخدم'}</div>
                        <div class="user-status">${userData.online ? 'متصل الآن' : 'غير متصل'}</div>
                    </div>
                    ${userData.online ? '<span class="online-dot"></span>' : '<i class="fas fa-times" style="color:#f44336"></i>'}
                `;
                
                friendElement.addEventListener('click', () => {
                    startPrivateChat(friendId, userData.name);
                });
                
                onlineUsersElement.appendChild(friendElement);
            }
        }

        // الاستماع للمستخدمين المتصلين
        function listenToOnlineUsers() {
            database.ref('users').on('value', (snapshot) => {
                onlineUsers = {};
                snapshot.forEach((userSnap) => {
                    const userData = userSnap.val();
                    if (userSnap.key !== currentUser.uid && userData.online) {
                        onlineUsers[userSnap.key] = userData;
                    }
                });
            });
        }

        // إضافة صديق
        addFriendBtn.addEventListener('click', () => {
            const friendEmail = friendEmailInput.value.trim();
            if (!friendEmail) {
                alert('الرجاء إدخال بريد صديقك');
                return;
            }
            
            // البحث عن المستخدم بالبريد الإلكتروني
            database.ref('users').orderByChild('email').equalTo(friendEmail).once('value')
                .then((snapshot) => {
                    if (snapshot.exists()) {
                        snapshot.forEach((userSnap) => {
                            const friendId = userSnap.key;
                            const friendData = userSnap.val();
                            
                            // إضافة الصديق لكلا الطرفين
                            database.ref('friends/' + currentUser.uid + '/' + friendId).set({
                                name: friendData.name,
                                email: friendData.email,
                                addedAt: firebase.database.ServerValue.TIMESTAMP
                            });
                            
                            database.ref('friends/' + friendId + '/' + currentUser.uid).set({
                                name: userNameElement.textContent,
                                email: currentUser.email,
                                addedAt: firebase.database.ServerValue.TIMESTAMP
                            });
                            
                            alert(`تمت إضافة ${friendData.name} إلى قائمة أصدقائك`);
                            friendEmailInput.value = '';
                        });
                    } else {
                        alert('لم يتم العثور على مستخدم بهذا البريد الإلكتروني');
                    }
                })
                .catch((error) => {
                    alert('حدث خطأ: ' + error.message);
                });
        });

        // بدء محادثة خاصة
        function startPrivateChat(friendId, friendName) {
            currentChatId = [currentUser.uid, friendId].sort().join('_');
            chatMessages.innerHTML = `<div class="message received">
                <div class="message-content">بدء محادثة مع ${friendName}</div>
                <div class="message-info">
                    <span class="message-time">الآن</span>
                    <span class="message-sender">النظام</span>
                </div>
            </div>`;
            
            // تحميل رسائل المحادثة
            loadPrivateMessages();
        }

        // تحميل الرسائل العامة
        function loadMessages() {
            if (!currentChatId) {
                // عرض الرسائل العامة
                database.ref('messages/public').limitToLast(50).on('value', (snapshot) => {
                    chatMessages.innerHTML = '';
                    snapshot.forEach((messageSnap) => {
                        const message = messageSnap.val();
                        displayMessage(message, message.userId !== currentUser.uid);
                    });
                    scrollToBottom();
                });
            }
        }

        // تحميل الرسائل الخاصة
        function loadPrivateMessages() {
            if (currentChatId) {
                database.ref('messages/private/' + currentChatId).limitToLast(50).on('value', (snapshot) => {
                    chatMessages.innerHTML = chatMessages.querySelector('.message.received')?.outerHTML || '';
                    snapshot.forEach((messageSnap) => {
                        const message = messageSnap.val();
                        displayMessage(message, message.senderId !== currentUser.uid);
                    });
                    scrollToBottom();
                });
            }
        }

        // عرض رسالة
        function displayMessage(message, isReceived) {
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${isReceived ? 'received' : 'sent'}`;
            
            const time = new Date(message.timestamp).toLocaleTimeString('ar-EG', { 
                hour: '2-digit', 
                minute: '2-digit' 
            });
            
            messageDiv.innerHTML = `
                <div class="message-content">${message.text}</div>
                <div class="message-info">
                    <span class="message-time">${time}</span>
                    ${isReceived ? `<span class="message-sender">${message.senderName || 'مستخدم'}</span>` : ''}
                </div>
            `;
            
            chatMessages.appendChild(messageDiv);
        }

        // إرسال رسالة
        sendBtn.addEventListener('click', sendMessage);
        messageInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                sendMessage();
            }
        });

        function sendMessage() {
            const text = messageInput.value.trim();
            if (!text || !currentUser) return;
            
            const messageData = {
                text: text,
                senderId: currentUser.uid,
                senderName: userNameElement.textContent,
                timestamp: firebase.database.ServerValue.TIMESTAMP
            };
            
            if (currentChatId) {
                // رسالة خاصة
                database.ref('messages/private/' + currentChatId).push(messageData);
            } else {
                // رسالة عامة
                messageData.userId = currentUser.uid;
                database.ref('messages/public').push(messageData);
            }
            
            messageInput.value = '';
            scrollToBottom();
        }

        // التمرير لأسفل
        function scrollToBottom() {
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        // الاستماع لحالة المصادقة
        auth.onAuthStateChanged((user) => {
            if (user) {
                currentUser = user;
                loadUserData();
            } else {
                authContainer.style.display = 'flex';
                chatContainer.style.display = 'none';
            }
        });

        // إضافة بعض الرسائل الأولية عند أول دخول
        function addWelcomeMessages() {
            database.ref('messages/public').limitToLast(1).once('value')
                .then((snapshot) => {
                    if (!snapshot.exists()) {
                        const welcomeMessage = {
                            text: "مرحباً بالجميع في الدردشة! ابدأوا بالتواصل مع أصدقائكم.",
                            senderName: "النظام",
                            timestamp: firebase.database.ServerValue.TIMESTAMP,
                            userId: "system"
                        };
                        database.ref('messages/public').push(welcomeMessage);
                    }
                });
        }

        // تشغيل عند تحميل الصفحة
        window.addEventListener('load', () => {
            setTimeout(addWelcomeMessages, 1000);
        });
    </script>
</body>
</html>
