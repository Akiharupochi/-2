# -2
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>工夫とフィードバックの共有アプリ</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Interフォントを読み込み -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', 'Noto Sans JP', sans-serif;
            background-color: #f4f7f9;
        }
        /* アイコン用フォント */
        @import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css');
        .container-content {
            max-width: 768px; /* iPad mini 程度に制限 */
        }
        /* 花火コンテナ: 全画面を覆い、他の要素の上に表示 */
        #fireworks-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none; /* 下の要素を操作できるようにする */
            z-index: 1000;
        }
        /* 花火パーティクル */
        .firework-particle {
            position: absolute;
            width: 8px;
            height: 8px;
            background: radial-gradient(circle, rgba(255,255,255,1) 0%, rgba(255,0,0,1) 100%);
            border-radius: 50%;
            opacity: 0;
            transform: translate(-50%, -50%);
            transition: opacity 0.5s, transform 0.5s;
        }
    </style>
</head>
<body>

<!-- 花火が表示されるコンテナ (いいね！を押したときに一時的に表示) -->
<div id="fireworks-container"></div>

<div class="min-h-screen p-4 sm:p-6 flex flex-col items-center">
    <div class="container-content w-full">
        <!-- ヘッダー -->
        <header class="bg-white p-4 rounded-xl shadow-lg mb-6">
            <h1 class="text-2xl font-bold text-gray-800 flex items-center">
                <i class="fas fa-lightbulb text-yellow-500 mr-2"></i>
                工夫をシェア
            </h1>
            <p id="user-info" class="text-xs mt-1 text-gray-500 truncate">
                <!-- ユーザーIDがここに表示されます -->
            </p>
        </header>

        <!-- 投稿フォーム -->
        <div class="bg-white p-5 rounded-xl shadow-lg mb-6">
            <h2 class="text-lg font-semibold mb-3 text-gray-700">あなたの工夫を入力</h2>
            <textarea id="achievement-text" rows="3" class="w-full p-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 resize-none text-sm" placeholder="例: 非効率な会議を減らすために、アジェンダ必須ルールを導入しました。"></textarea>
            <button id="post-button" class="mt-3 w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 rounded-lg transition duration-200 shadow-md disabled:bg-gray-400" disabled>
                <i class="fas fa-paper-plane mr-1"></i> 投稿する
            </button>
        </div>

        <!-- 投稿リスト -->
        <h2 class="text-xl font-bold mb-4 text-gray-800">みんなの工夫</h2>
        <div id="achievement-list" class="space-y-4">
            <!-- 投稿カードがここに挿入されます -->
            <div id="loading-spinner" class="text-center p-10">
                <i class="fas fa-spinner fa-spin text-blue-500 text-3xl"></i>
                <p class="text-gray-500 mt-2">読み込み中...</p>
            </div>
        </div>
    </div>
</div>

<script type="module">
    // Firebaseモジュールをインポート
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { 
        getFirestore, collection, doc, addDoc, updateDoc, onSnapshot, arrayUnion, arrayRemove,
        query, orderBy, setLogLevel, serverTimestamp
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // グローバル変数（Canvas環境から提供されるもの）
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
    const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
    const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

    // Firebaseサービス変数
    let app, db, auth;
    let currentUserId = null;
    let isAuthReady = false;

    // UI要素
    const achievementTextarea = document.getElementById('achievement-text');
    const postButton = document.getElementById('post-button');
    const achievementList = document.getElementById('achievement-list');
    const loadingSpinner = document.getElementById('loading-spinner');
    const userInfo = document.getElementById('user-info');
    const fireworksContainer = document.getElementById('fireworks-container'); // 花火コンテナ
    
    // Firestoreのデータパス (公開データとして全員が閲覧・操作できるようにする)
    const COLLECTION_PATH = `/artifacts/${appId}/public/data/achievements`;

    // ========== 花火エフェクトの実装 ==========

    /**
     * @brief ランダムな色を取得する
     * @returns {string} CSSカラーコード (hsl形式)
     */
    function getRandomColor() {
        const hue = Math.floor(Math.random() * 360);
        return `hsl(${hue}, 80%, 60%)`;
    }

    /**
     * @brief 指定された座標に花火を打ち上げる
     * @param {number} x - 画面上のX座標 (ピクセル)
     * @param {number} y - 画面上のY座標 (ピクセル)
     */
    function launchFireworks(x, y) {
        const particlesCount = 30; // 粒子の数
        const duration = 1500; // アニメーション時間 (ms)

        for (let i = 0; i < particlesCount; i++) {
            const particle = document.createElement('div');
            particle.className = 'firework-particle';
            fireworksContainer.appendChild(particle);

            // 花火の初期位置 (ボタン中央)
            particle.style.left = `${x}px`;
            particle.style.top = `${y}px`;
            
            // ランダムな方向と距離を計算
            const angle = Math.random() * 2 * Math.PI;
            const distance = Math.random() * 80 + 50; // 50pxから130pxの距離
            const targetX = x + Math.cos(angle) * distance;
            const targetY = y + Math.sin(angle) * distance;

            // ランダムな色を設定
            const color = getRandomColor();
            particle.style.backgroundColor = color;
            particle.style.boxShadow = `0 0 5px ${color}`;

            // アニメーション設定 (setTimeoutを使って非同期に実行)
            setTimeout(() => {
                // 初期の透明度を上げる
                particle.style.opacity = '1';
                
                // 拡散アニメーション
                particle.style.transition = `all ${duration / 1000}s ease-out, opacity 0.5s`;
                particle.style.transform = `translate(-50%, -50%) translate(${targetX - x}px, ${targetY - y}px) scale(0)`;
                particle.style.opacity = '0';
            }, 10);

            // アニメーション完了後に要素を削除
            setTimeout(() => {
                particle.remove();
            }, duration);
        }
    }


    // ========== FirebaseとUIのロジック (前バージョンとほぼ同じ) ==========

    /**
     * @brief Firebaseの初期化と認証処理を行う
     */
    async function initializeFirebase() {
        try {
            if (Object.keys(firebaseConfig).length === 0) {
                console.error("Firebase Configが見つかりません。アプリを初期化できません。");
                return;
            }

            // デバッグログレベル設定 (開発時に推奨)
            setLogLevel('debug'); 

            app = initializeApp(firebaseConfig);
            auth = getAuth(app);
            db = getFirestore(app);

            // 認証状態の変更を監視
            onAuthStateChanged(auth, async (user) => {
                if (user) {
                    currentUserId = user.uid;
                    isAuthReady = true;
                    userInfo.innerHTML = `現在のユーザーID: <span class="font-mono text-xs text-blue-600">${currentUserId}</span>`;
                    console.log("認証完了。ユーザーID:", currentUserId);
                    
                    // 認証完了後に投稿ボタンを有効化
                    postButton.disabled = false;
                    
                    // データ監視を開始
                    subscribeToAchievements();
                } else {
                    // 認証トークンがあればカスタム認証、なければ匿名認証
                    if (initialAuthToken) {
                        await signInWithCustomToken(auth, initialAuthToken);
                    } else {
                        await signInAnonymously(auth);
                    }
                }
            });

        } catch (error) {
            console.error("Firebaseの初期化中にエラーが発生しました:", error);
            loadingSpinner.innerHTML = '<p class="text-red-500">初期化エラー: コンソールを確認してください。</p>';
        }
    }

    /**
     * @brief 投稿データを作成してFirestoreに保存する
     */
    async function postAchievement() {
        if (!isAuthReady || !currentUserId) {
            console.warn("認証が完了していません。投稿できません。");
            return;
        }

        const text = achievementTextarea.value.trim();
        if (text === "") {
            showNotification('工夫の内容を入力してください。', 'bg-red-500');
            return;
        }

        try {
            await addDoc(collection(db, COLLECTION_PATH), {
                text: text,
                posterId: currentUserId,
                likes: 0,
                likedBy: [], // いいねしたユーザーIDの配列
                comments: [], // コメントの配列
                createdAt: serverTimestamp()
            });
            
            achievementTextarea.value = '';
            showNotification('新しい工夫を投稿しました！', 'bg-green-500');

        } catch (e) {
            console.error("投稿の追加エラー:", e);
            showNotification('投稿中にエラーが発生しました。', 'bg-red-500');
        }
    }

    /**
     * @brief Firestoreの投稿コレクションをリアルタイムで監視し、UIを更新する
     */
    function subscribeToAchievements() {
        if (!db) return;

        const q = query(collection(db, COLLECTION_PATH), orderBy('createdAt', 'desc'));
        
        onSnapshot(q, (snapshot) => {
            loadingSpinner.style.display = 'none'; // ロード完了
            achievementList.innerHTML = ''; // リストをクリア
            
            snapshot.forEach((doc) => {
                const data = doc.data();
                const achievementId = doc.id;
                achievementList.appendChild(createAchievementCard(achievementId, data));
            });
            
            if (snapshot.empty) {
                achievementList.innerHTML = '<p class="text-center text-gray-500 p-8 bg-white rounded-xl shadow-lg">まだ投稿がありません。最初の工夫を投稿しましょう！</p>';
            }
        }, (error) => {
            console.error("リアルタイム更新の取得エラー:", error);
            loadingSpinner.innerHTML = '<p class="text-red-500">データの読み込みエラー。</p>';
        });
    }

    /**
     * @brief 投稿カードのHTML要素を作成する
     * @param {string} id - ドキュメントID
     * @param {object} data - 投稿データ
     * @returns {HTMLElement} - 投稿カードのDOM要素
     */
    function createAchievementCard(id, data) {
        const card = document.createElement('div');
        card.className = 'bg-white p-5 rounded-xl shadow-lg border-t-4 border-blue-500';

        // いいねボタンの状態
        const likedByUser = data.likedBy.filter(uid => uid === currentUserId).length > 0;
        const isLiked = likedByUser;
        const likeButtonClass = isLiked 
            ? 'bg-red-500 text-white' 
            : 'bg-gray-200 text-gray-700 hover:bg-gray-300';
        const likeIcon = isLiked ? 'fas fa-heart' : 'far fa-heart';

        // 投稿日時フォーマット
        const datePosted = data.createdAt ? 
            new Date(data.createdAt.seconds * 1000).toLocaleString('ja-JP', {
                year: 'numeric', month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit'
            }) : '---';

        card.innerHTML = `
            <div class="flex justify-between items-start mb-3">
                <div class="flex items-center">
                    <i class="fas fa-user-circle text-blue-500 text-2xl mr-2"></i>
                    <div>
                        <p class="text-sm font-semibold text-gray-700">投稿者:</p>
                        <p class="text-xs font-mono text-gray-600 truncate">${data.posterId}</p>
                    </div>
                </div>
                <p class="text-xs text-gray-400 mt-1">${datePosted}</p>
            </div>
            
            <p class="text-gray-800 text-base mb-4 whitespace-pre-wrap">${data.text}</p>

            <!-- いいね！アクションエリア -->
            <div class="flex items-center space-x-4 border-t pt-3 border-gray-100">
                <button data-id="${id}" class="like-button flex items-center px-3 py-1 rounded-full text-sm font-semibold transition duration-200 ${likeButtonClass}">
                    <i class="${likeIcon} mr-2"></i> 
                    いいね！
                </button>
                <span class="text-sm text-gray-600 font-semibold">
                    <i class="fas fa-thumbs-up text-blue-500 mr-1"></i> ${data.likedBy ? data.likedBy.length : 0}
                </span>
            </div>

            <!-- コメントエリア -->
            <div class="mt-4 border-t pt-4 border-gray-100">
                <h3 class="text-md font-semibold text-gray-700 mb-2">フィードバック (${data.comments ? data.comments.length : 0})</h3>
                <div class="space-y-3 max-h-40 overflow-y-auto pr-2" id="comments-container-${id}">
                    ${(data.comments || []).map(comment => `
                        <div class="bg-gray-50 p-3 rounded-lg border border-gray-200">
                            <div class="flex justify-between items-start">
                                <p class="text-xs font-mono text-blue-600 truncate mb-1">@${comment.commenterId}</p>
                                <p class="text-xs text-gray-400">${new Date(comment.createdAt.seconds * 1000).toLocaleTimeString('ja-JP', { hour: '2-digit', minute: '2-digit' })}</p>
                            </div>
                            <p class="text-sm text-gray-800 whitespace-pre-wrap">${comment.text}</p>
                        </div>
                    `).join('')}
                </div>
                
                <!-- コメント投稿フォーム -->
                <div class="flex mt-3 space-x-2">
                    <input type="text" id="comment-input-${id}" placeholder="フィードバックを入力..." class="w-full p-2 border border-gray-300 rounded-lg text-sm focus:ring-blue-500 focus:border-blue-500">
                    <button data-id="${id}" class="comment-button bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-semibold transition duration-200 shadow-sm">
                        <i class="fas fa-comment-dots"></i>
                    </button>
                </div>
            </div>
        `;

        // イベントリスナーの追加
        const likeButton = card.querySelector('.like-button');
        likeButton.addEventListener('click', () => toggleLike(id, isLiked, likeButton));
        card.querySelector('.comment-button').addEventListener('click', () => postComment(id));

        return card;
    }

    /**
     * @brief いいねの状態をトグルする
     * @param {string} achievementId - 投稿ID
     * @param {boolean} isCurrentlyLiked - 現在いいねしているかどうか
     * @param {HTMLElement} likeButtonElement - いいねボタンのDOM要素
     */
    async function toggleLike(achievementId, isCurrentlyLiked, likeButtonElement) {
        if (!isAuthReady || !currentUserId) {
            showNotification('認証が必要です。', 'bg-red-500');
            return;
        }

        const docRef = doc(db, COLLECTION_PATH, achievementId);
        
        try {
            if (isCurrentlyLiked) {
                // いいねを解除 (likedByからIDを削除)
                await updateDoc(docRef, {
                    likedBy: arrayRemove(currentUserId)
                });
                showNotification('いいね！を解除しました。', 'bg-gray-500');
            } else {
                // いいねを付ける (likedByにIDを追加)
                await updateDoc(docRef, {
                    likedBy: arrayUnion(currentUserId)
                });
                
                showNotification('いいね！しました！🎉', 'bg-red-500');
                
                // 【花火の起動】: いいね！が成功したら、ボタンの位置に花火を打ち上げる
                const rect = likeButtonElement.getBoundingClientRect();
                const centerX = rect.left + rect.width / 2;
                const centerY = rect.top + rect.height / 2;
                launchFireworks(centerX, centerY);
            }
        } catch (e) {
            console.error("いいね処理エラー:", e);
            showNotification('いいね！処理中にエラーが発生しました。', 'bg-red-500');
        }
    }


    /**
     * @brief コメントを投稿する
     * @param {string} achievementId - 投稿ID
     */
    async function postComment(achievementId) {
        if (!isAuthReady || !currentUserId) {
            showNotification('認証が必要です。', 'bg-red-500');
            return;
        }

        const inputElement = document.getElementById(`comment-input-${achievementId}`);
        const commentText = inputElement.value.trim();

        if (commentText === "") {
            showNotification('コメントを入力してください。', 'bg-red-500');
            return;
        }

        const docRef = doc(db, COLLECTION_PATH, achievementId);
        
        const newComment = {
            commenterId: currentUserId,
            text: commentText,
            createdAt: serverTimestamp() // サーバーのタイムスタンプを使用
        };

        try {
            await updateDoc(docRef, {
                comments: arrayUnion(newComment)
            });
            
            inputElement.value = '';
            showNotification('フィードバックを送信しました。', 'bg-blue-500');
        } catch (e) {
            console.error("コメント投稿エラー:", e);
            showNotification('コメント投稿中にエラーが発生しました。', 'bg-red-500');
        }
    }


    /**
     * @brief UI通知メッセージを表示する
     * @param {string} message - 表示するメッセージ
     * @param {string} bgColorClass - 背景色クラス
     */
    function showNotification(message, bgColorClass) {
        let notification = document.getElementById('notification-message');
        if (!notification) {
            notification = document.createElement('div');
            notification.id = 'notification-message';
            notification.className = 'fixed bottom-4 left-1/2 transform -translate-x-1/2 p-3 rounded-lg text-white font-semibold shadow-xl opacity-0 transition-opacity duration-300 z-50';
            document.body.appendChild(notification);
        }
        
        notification.className = `fixed bottom-4 left-1/2 transform -translate-x-1/2 p-3 rounded-lg text-white font-semibold shadow-xl opacity-0 transition-opacity duration-300 z-50 ${bgColorClass}`;
        notification.textContent = message;

        // 表示
        setTimeout(() => {
            notification.style.opacity = '1';
        }, 10); // 小さな遅延でトランジションを開始

        // 非表示
        setTimeout(() => {
            notification.style.opacity = '0';
        }, 3000);
    }
    
    // イベントリスナー設定
    postButton.addEventListener('click', postAchievement);
    achievementTextarea.addEventListener('input', () => {
        // テキストが空でなければボタンを有効化
        postButton.disabled = achievementTextarea.value.trim() === '';
    });

    // アプリケーション開始
    initializeFirebase();

</script>
</body>
</html>

