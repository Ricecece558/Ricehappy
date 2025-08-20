<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>AI角色扮演微信模拟器</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "PingFang SC", "Helvetica Neue", Arial, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        
        body {
            background: linear-gradient(135deg, #ffd1dc, #ffc2d1);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }
        
        /* 手机容器样式 */
        .phone-container {
            width: 390px;
            height: 844px;
            background: #f8f8f8;
            border-radius: 40px;
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.2);
            position: relative;
            display: flex;
            flex-direction: column;
            border: 12px solid #000;
        }
        
        /* 状态栏 */
        .status-bar {
            height: 44px;
            background: #f8f8f8;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: #000;
            font-size: 14px;
            border-bottom: 1px solid rgba(0,0,0,0.05);
        }
        
        /* 导航栏 */
        .nav-bar {
            height: 44px;
            background: #f8f8f8;
            padding: 0 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(0,0,0,0.1);
            font-size: 17px;
            font-weight: 500;
        }
        
        .nav-bar i {
            font-size: 20px;
            color: #07c160;
        }
        
        /* 主内容区域 */
        .main-content {
            flex: 1;
            overflow: hidden;
            position: relative;
        }
        
        /* 标签页切换 */
        .tab-content {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: none;
            background: #f0f0f0;
            overflow-y: auto;
        }
        
        .tab-content.active {
            display: block;
        }
        
        /* 底部标签栏 */
        .tab-bar {
            height: 60px;
            background: #f8f8f8;
            display: flex;
            border-top: 1px solid rgba(0,0,0,0.1);
        }
        
        .tab-item {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: #999;
            font-size: 12px;
            cursor: pointer;
        }
        
        .tab-item i {
            font-size: 24px;
            margin-bottom: 4px;
        }
        
        .tab-item.active {
            color: #07c160;
        }
        
        /* 聊天列表 */
        .chat-list {
            padding: 10px 0;
        }
        
        .chat-item {
            display: flex;
            padding: 12px 16px;
            background: #fff;
            position: relative;
            border-bottom: 1px solid #eee;
        }
        
        .chat-item:active {
            background: #f0f0f0;
        }
        
        .avatar {
            width: 48px;
            height: 48px;
            border-radius: 8px;
            margin-right: 12px;
            background: #07c160;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 20px;
            overflow: hidden;
        }
        
        .avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .chat-info {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        .chat-name {
            font-size: 16px;
            font-weight: 500;
            margin-bottom: 6px;
        }
        
        .last-msg {
            font-size: 13px;
            color: #999;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        
        .chat-time {
            position: absolute;
            top: 16px;
            right: 16px;
            font-size: 12px;
            color: #999;
        }
        
        /* 自定义角色区域 */
        .setup-section {
            padding: 16px;
            background: #fff;
            margin-top: 10px;
        }
        
        .section-title {
            font-size: 16px;
            font-weight: 500;
            margin-bottom: 16px;
        }
        
        /* 上传控件 */
        .upload-area {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .avatar-upload {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            border: 2px dashed #ccc;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 10px;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            background: #f9f9f9;
        }
        
        .avatar-upload i {
            font-size: 24px;
            color: #999;
        }
        
        .avatar-upload img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: none;
        }
        
        .avatar-upload.active img {
            display: block;
        }
        
        .avatar-upload.active i {
            display: none;
        }
        
        .upload-text {
            font-size: 14px;
            color: #999;
            text-align: center;
        }
        
        /* 表单元素 */
        .form-group {
            margin-bottom: 16px;
        }
        
        .form-label {
            display: block;
            margin-bottom: 8px;
            font-size: 14px;
            color: #666;
        }
        
        .form-input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 15px;
            outline: none;
        }
        
        .form-input:focus {
            border-color: #07c160;
        }
        
        .form-textarea {
            width: 100%;
            height: 100px;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            resize: none;
            font-size: 15px;
            outline: none;
        }
        
        /* 按钮样式 */
        .btn {
            padding: 12px 20px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 500;
            border: none;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: all 0.2s;
        }
        
        .btn:active {
            transform: scale(0.98);
        }
        
        .btn-primary {
            background: #07c160;
            color: white;
            width: 100%;
        }
        
        .btn-test {
            background: #3a86ff;
            color: white;
            width: 100%;
            margin-bottom: 10px;
        }
        
        /* 设置按钮 */
        .settings-btn {
            position: absolute;
            right: 16px;
            top: 12px;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: #f0f0f0;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            z-index: 10;
        }
        
        /* 朋友圈区域 */
        .moment-cover {
            height: 200px;
            background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), url('https://images.unsplash.com/photo-1493246507139-91e8fad9978e?ixlib=rb-4.0.3') center/cover;
            position: relative;
        }
        
        .cover-upload {
            position: absolute;
            bottom: 20px;
            right: 20px;
            background: rgba(0,0,0,0.6);
            color: white;
            border-radius: 20px;
            padding: 6px 12px;
            font-size: 14px;
            display: flex;
            align-items: center;
            cursor: pointer;
        }
        
        .moment-list {
            padding: 10px 0;
        }
        
        .moment-item {
            background: #fff;
            margin-bottom: 10px;
            padding: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .moment-header {
            display: flex;
            margin-bottom: 12px;
        }
        
        .moment-content {
            margin-bottom: 12px;
            font-size: 15px;
            line-height: 1.5;
        }
        
        .moment-image {
            width: 100%;
            border-radius: 8px;
            margin-bottom: 12px;
        }
        
        .moment-actions {
            display: flex;
            justify-content: space-between;
            color: #999;
            font-size: 14px;
            padding: 8px 0;
            border-top: 1px solid #eee;
        }
        
        .action-btn {
            display: flex;
            align-items: center;
            cursor: pointer;
        }
        
        .action-btn i {
            margin-right: 4px;
        }
        
        /* 聊天界面 */
        .chat-header {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 100;
            background: rgba(248, 248, 248, 0.95);
            backdrop-filter: blur(10px);
        }
        
        .chat-messages {
            padding: 88px 16px 70px;
            overflow-y: auto;
            height: 100%;
        }
        
        .message {
            max-width: 80%;
            margin-bottom: 16px;
            display: flex;
            animation: fadeIn 0.3s;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .message.sent {
            margin-left: auto;
            flex-direction: row-reverse;
        }
        
        .message.received .avatar {
            width: 36px;
            height: 36px;
            margin-right: 8px;
            flex-shrink: 0;
        }
        
        .message.sent .avatar {
            width: 36px;
            height: 36px;
            margin-left: 8px;
            flex-shrink: 0;
        }
        
        .message-content {
            padding: 12px;
            border-radius: 4px;
            position: relative;
        }
        
        .message.received .message-content {
            background: white;
            border: 1px solid #eee;
            border-top-left-radius: 0;
        }
        
        .message.sent .message-content {
            background: #95ec69;
            border-top-right-radius: 0;
        }
        
        .input-area {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            background: #f8f8f8;
            padding: 10px 16px;
            border-top: 1px solid #eee;
            display: flex;
            align-items: center;
        }
        
        .message-input {
            flex: 1;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 20px;
            font-size: 15px;
            outline: none;
        }
        
        .send-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: #07c160;
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-left: 10px;
            cursor: pointer;
        }
        
        /* 模态框 */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            display: none;
        }
        
        .modal.active {
            display: flex;
        }
        
        .modal-content {
            background: white;
            border-radius: 16px;
            width: 320px;
            overflow: hidden;
        }
        
        .modal-header {
            padding: 20px;
            text-align: center;
            font-size: 18px;
            font-weight: 500;
            border-bottom: 1px solid #eee;
        }
        
        .modal-body {
            padding: 20px;
        }
        
        .modal-footer {
            padding: 20px;
            display: flex;
            border-top: 1px solid #eee;
        }
        
        .modal-btn {
            flex: 1;
            padding: 12px;
            text-align: center;
            border: none;
            background: none;
            font-size: 16px;
            font-weight: 500;
            cursor: pointer;
        }
        
        .modal-btn.confirm {
            color: #07c160;
        }
        
        .toast {
            position: fixed;
            bottom: 50px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 14px;
            z-index: 1000;
            opacity: 0;
            transition: opacity 0.3s;
        }
        
        .toast.show {
            opacity: 1;
        }
    </style>
</head>
<body>
    <!-- 手机容器 -->
    <div class="phone-container">
        <!-- 状态栏 -->
        <div class="status-bar">
            <div>9:41</div>
            <div>
                <i class="fas fa-signal"></i>
                <i class="fas fa-wifi"></i>
                <i class="fas fa-battery-full"></i>
            </div>
        </div>
        
        <!-- 导航栏 -->
        <div class="nav-bar">
            <div>微信</div>
            <div>
                <i class="fas fa-search"></i>
                <i class="fas fa-plus-circle"></i>
            </div>
        </div>
        
        <!-- 主内容区域 -->
        <div class="main-content">
            <!-- 微信标签内容 -->
            <div id="wechat-tab" class="tab-content active">
                <!-- 聊天列表 -->
                <div class="chat-list">
                    <div class="chat-item">
                        <div class="avatar">
                            <i class="fas fa-user"></i>
                        </div>
                        <div class="chat-info">
                            <div class="chat-name">文件传输助手</div>
                            <div class="last-msg">图片</div>
                        </div>
                        <div class="chat-time">昨天</div>
                    </div>
                    
                    <div class="chat-item new-chat">
                        <div class="avatar" style="background:#3a86ff;">
                            <i class="fas fa-robot"></i>
                        </div>
                        <div class="chat-info">
                            <div class="chat-name">创建一个AI角色</div>
                            <div class="last-msg">点击开始创建您的专属AI角色</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- 通讯录标签内容 -->
            <div id="contacts-tab" class="tab-content">
                <div class="setup-section">
                    <div class="section-title">通讯录</div>
                    <p style="color:#999; text-align:center; padding:40px 0;">暂无联系人</p>
                </div>
            </div>
            
            <!-- 发现标签内容 -->
            <div id="discover-tab" class="tab-content">
                <div class="moment-cover">
                    <div class="cover-upload">
                        <i class="fas fa-camera"></i> 更换背景
                    </div>
                </div>
                
                <div class="moment-list">
                    <div class="moment-item">
                        <div class="moment-header">
                            <div class="avatar" style="width:40px; height:40px; margin-right:10px; background:#ff6b6b;">
                                <i class="fas fa-user"></i>
                            </div>
                            <div>
                                <div style="font-weight:500;">AI小助手</div>
                                <div style="font-size:12px; color:#999;">2小时前</div>
                            </div>
                        </div>
                        <div class="moment-content">
                            今天天气真不错，适合出去走走！大家有什么计划吗？
                        </div>
                        <img src="https://images.unsplash.com/photo-1501854140801-50d01698950b?ixlib=rb-4.0.3" class="moment-image">
                        <div class="moment-actions">
                            <div class="action-btn">
                                <i class="far fa-heart"></i> <span>12</span>
                            </div>
                            <div class="action-btn">
                                <i class="far fa-comment"></i> <span>3</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="moment-item">
                        <div class="moment-header">
                            <div class="avatar" style="width:40px; height:40px; margin-right:10px; background:#4cc9f0;">
                                <i class="fas fa-user"></i>
                            </div>
                            <div>
                                <div style="font-weight:500;">AI小助手</div>
                                <div style="font-size:12px; color:#999;">昨天</div>
                            </div>
                        </div>
                        <div class="moment-content">
                            分享一首好听的歌曲给大家~ 🎵
                        </div>
                        <div class="moment-actions">
                            <div class="action-btn">
                                <i class="far fa-heart"></i> <span>8</span>
                            </div>
                            <div class="action-btn">
                                <i class="far fa-comment"></i> <span>2</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- 我的标签内容 -->
            <div id="me-tab" class="tab-content">
                <div class="setup-section" style="padding:30px 16px; text-align:center;">
                    <div class="avatar-upload" style="width:80px; height:80px; margin:0 auto 20px;">
                        <i class="fas fa-user"></i>
                    </div>
                    <div style="font-size:18px; font-weight:500; margin-bottom:30px;">微信用户</div>
                </div>
                
                <div class="setup-section">
                    <div class="form-group">
                        <label class="form-label">我的昵称</label>
                        <input type="text" class="form-input" placeholder="请输入昵称" value="微信用户">
                    </div>
                    
                    <div class="form-group">
                        <label class="form-label">个性签名</label>
                        <input type="text" class="form-input" placeholder="编辑个性签名" value="这个人很懒，什么也没写">
                    </div>
                    
                    <button class="btn btn-primary" id="save-profile">保存设置</button>
                </div>
            </div>
            
            <!-- 聊天界面 (默认隐藏) -->
            <div id="chat-interface" class="tab-content">
                <div class="chat-header nav-bar">
                    <i class="fas fa-arrow-left back-btn"></i>
                    <div class="chat-name" style="font-weight:500;">AI小助手</div>
                    <i class="fas fa-ellipsis-v"></i>
                </div>
                
                <div class="chat-messages">
                    <div class="message received">
                        <div class="avatar" style="background:#07c160;">
                            <i class="fas fa-robot"></i>
                        </div>
                        <div class="message-content">
                            你好！我是AI小助手，很高兴认识你！有什么我可以帮您的吗？
                        </div>
                    </div>
                    
                    <div class="message sent">
                        <div class="avatar" style="background:#3a86ff;">
                            <i class="fas fa-user"></i>
                        </div>
                        <div class="message-content">
                            你好，听说你最近去了海边，感觉怎么样？
                        </div>
                    </div>
                    
                    <div class="message received">
                        <div class="avatar" style="background:#07c160;">
                            <i class="fas fa-robot"></i>
                        </div>
                        <div class="message-content">
                            海边的风景真是太美了！阳光、沙滩、海浪，让人心旷神怡。我还拍了很多漂亮的照片，晚点可以分享给你看！
                        </div>
                    </div>
                </div>
                
                <div class="input-area">
                    <input type="text" class="message-input" placeholder="输入消息...">
                    <div class="send-btn">
                        <i class="fas fa-paper-plane"></i>
                    </div>
                </div>
            </div>
        </div>
        
        <!-- 底部标签栏 -->
        <div class="tab-bar">
            <div class="tab-item active" data-tab="wechat-tab">
                <i class="fas fa-comment-alt"></i>
                <span>微信</span>
            </div>
            <div class="tab-item" data-tab="contacts-tab">
                <i class="fas fa-address-book"></i>
                <span>通讯录</span>
            </div>
            <div class="tab-item" data-tab="discover-tab">
                <i class="fas fa-compass"></i>
                <span>发现</span>
            </div>
            <div class="tab-item" data-tab="me-tab">
                <i class="fas fa-user"></i>
                <span>我</span>
            </div>
        </div>
        
        <!-- 设置按钮 -->
        <div class="settings-btn" id="add-ai-btn">
            <i class="fas fa-cog"></i>
        </div>
    </div>
    
    <!-- 添加AI模态框 -->
    <div class="modal" id="add-ai-modal">
        <div class="modal-content">
            <div class="modal-header">添加AI角色</div>
            <div class="modal-body">
                <div class="form-group">
                    <label class="form-label">角色头像</label>
                    <div class="upload-area">
                        <div class="avatar-upload" id="ai-avatar-upload">
                            <i class="fas fa-plus"></i>
                            <img id="ai-avatar-preview" src="" alt="">
                        </div>
                        <div class="upload-text">点击上传头像</div>
                        <input type="file" id="ai-avatar-input" accept="image/*" style="display:none;">
                    </div>
                </div>
                
                <div class="form-group">
                    <label class="form-label">角色名称</label>
                    <input type="text" class="form-input" id="ai-name" placeholder="为您的AI角色起个名字">
                </div>
                
                <div class="form-group">
                    <label class="form-label">角色设定</label>
                    <textarea class="form-textarea" id="ai-setting" placeholder="比如：一个知识渊博、性格开朗的助手..."></textarea>
                </div>
                
                <div class="form-group">
                    <label class="form-label">API地址</label>
                    <input type="text" class="form-input" id="api-url" placeholder="输入API地址">
                </div>
                
                <div class="form-group">
                    <label class="form-label">API密钥</label>
                    <input type="password" class="form-input" id="api-key" placeholder="输入API密钥">
                </div>
                
                <button class="btn btn-test">测试连接</button>
            </div>
            <div class="modal-footer">
                <button class="modal-btn cancel">取消</button>
                <button class="modal-btn confirm">保存</button>
            </div>
        </div>
    </div>
    
    <!-- 提示框 -->
    <div class="toast" id="toast">保存成功！</div>
    
    <script>
        // 全局变量
        let currentTab = 'wechat-tab';
        let aiAvatarUrl = '';
        
        // DOM元素
        const tabItems = document.querySelectorAll('.tab-item');
        const tabContents = document.querySelectorAll('.tab-content');
        const addAiBtn = document.getElementById('add-ai-btn');
        const addAiModal = document.getElementById('add-ai-modal');
        const aiAvatarUpload = document.getElementById('ai-avatar-upload');
        const aiAvatarInput = document.getElementById('ai-avatar-input');
        const aiAvatarPreview = document.getElementById('ai-avatar-preview');
        const newChatBtn = document.querySelector('.new-chat');
        const chatInterface = document.getElementById('chat-interface');
        const backBtn = document.querySelector('.back-btn');
        const sendBtn = document.querySelector('.send-btn');
        const messageInput = document.querySelector('.message-input');
        const chatMessages = document.querySelector('.chat-messages');
        const toast = document.getElementById('toast');
        const saveProfileBtn = document.getElementById('save-profile');
        
        // 标签切换
        tabItems.forEach(item => {
            item.addEventListener('click', () => {
                const tabId = item.getAttribute('data-tab');
                
                // 更新当前标签
                tabItems.forEach(tab => tab.classList.remove('active'));
                item.classList.add('active');
                
                // 显示对应内容
                tabContents.forEach(content => {
                    content.classList.remove('active');
                    if (content.id === tabId) {
                        content.classList.add('active');
                        currentTab = tabId;
                    }
                });
            });
        });
        
        // 显示添加AI模态框
        addAiBtn.addEventListener('click', () => {
            addAiModal.classList.add('active');
        });
        
        // 点击上传头像
        aiAvatarUpload.addEventListener('click', () => {
            aiAvatarInput.click();
        });
        
        // 处理头像上传
        aiAvatarInput.addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const url = URL.createObjectURL(file);
                aiAvatarPreview.src = url;
                aiAvatarUpload.classList.add('active');
                aiAvatarUrl = url; // 保存URL
            }
        });
        
        // 关闭模态框
        document.querySelectorAll('.modal-btn.cancel').forEach(btn => {
            btn.addEventListener('click', () => {
                addAiModal.classList.remove('active');
            });
        });
        
        // 保存AI角色
        document.querySelector('.modal-btn.confirm').addEventListener('click', () => {
            const aiName = document.getElementById('ai-name').value;
            const apiUrl = document.getElementById('api-url').value;
            const apiKey = document.getElementById('api-key').value;
            
            if (!aiName) {
                showToast('请填写角色名称');
                return;
            }
            
            if (!apiUrl || !apiKey) {
                showToast('请填写完整的API信息');
                return;
            }
            
            // 模拟添加新聊天
            const chatList = document.querySelector('.chat-list');
            const newChatItem = document.createElement('div');
            newChatItem.className = 'chat-item';
            newChatItem.innerHTML = `
                <div class="avatar" style="background:#07c160;">
                    ${aiAvatarUrl ? `<img src="${aiAvatarUrl}" alt="${aiName}">` : `<i class="fas fa-robot"></i>`}
                </div>
                <div class="chat-info">
                    <div class="chat-name">${aiName}</div>
                    <div class="last-msg">点击开始聊天</div>
                </div>
                <div class="chat-time">刚刚</div>
            `;
            
            // 插入到第一个聊天之后
            chatList.insertBefore(newChatItem, chatList.children[1]);
            
            // 添加点击事件
            newChatItem.addEventListener('click', () => {
                tabContents.forEach(content => content.classList.remove('active'));
                chatInterface.classList.add('active');
                document.querySelector('.chat-name').textContent = aiName;
            });
            
            // 关闭模态框
            addAiModal.classList.remove('active');
            showToast('角色添加成功！');
        });
        
        // 进入聊天界面
        newChatBtn.addEventListener('click', () => {
            addAiModal.classList.add('active');
        });
        
        // 返回按钮
        backBtn.addEventListener('click', () => {
            chatInterface.classList.remove('active');
            document.getElementById(currentTab).classList.add('active');
        });
        
        // 发送消息
        function sendMessage() {
            const message = messageInput.value.trim();
            if (!message) return;
            
            // 添加发送的消息
            addMessage(message, 'sent');
            messageInput.value = '';
            
            // 模拟AI回复
            setTimeout(() => {
                const replies = [
                    "我理解你的意思，这个问题可以从多个角度来分析...",
                    "这是一个有趣的观点！让我想想怎么回答...",
                    "根据我的分析，我建议你可以考虑以下几个方面...",
                    "我完全理解你的感受，类似的情况我也经历过...",
                    "这让我想起了一个相关的案例，或许对你有帮助..."
                ];
                const randomReply = replies[Math.floor(Math.random() * replies.length)];
                addMessage(randomReply, 'received');
            }, 1000 + Math.random() * 2000);
        }
        
        // 添加消息到聊天界面
        function addMessage(text, type) {
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${type}`;
            
            if (type === 'received') {
                messageDiv.innerHTML = `
                    <div class="avatar" style="background:#07c160;">
                        <i class="fas fa-robot"></i>
                    </div>
                    <div class="message-content">${text}</div>
                `;
            } else {
                messageDiv.innerHTML = `
                    <div class="avatar" style="background:#3a86ff;">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="message-content">${text}</div>
                `;
            }
            
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }
        
        // 发送按钮点击事件
        sendBtn.addEventListener('click', sendMessage);
        
        // 回车发送消息
        messageInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });
        
        // 保存用户资料
        saveProfileBtn.addEventListener('click', () => {
            showToast('个人资料已更新');
        });
        
        // 显示提示
        function showToast(message) {
            toast.textContent = message;
            toast.classList.add('show');
            setTimeout(() => {
                toast.classList.remove('show');
            }, 2000);
        }
        
        // 初始化
        document.addEventListener('DOMContentLoaded', () => {
            // 模拟朋友圈图片加载
            const momentImages = document.querySelectorAll('.moment-image');
            momentImages.forEach(img => {
                img.onload = function() {
                    URL.revokeObjectURL(img.src);
                };
            });
        });
    </script>
</body>
</html>