<div align="center">
  <img src="docs/assets/screenshots/logo.svg" alt="Yolcu Chat Logo" width="200" height="200" />
  <h1>Yolcu Chat</h1>
</div>

这款移动应用是一个专为围绕特定兴趣建立社区而设计的平台。它简化了基于爱好的聊天室创建流程，为爱好者提供了一个专注的空间，让他们可以实时连接并分享自己的激情。通过消除通用社交网络的冗余，该应用确保每次对话都集中在对用户最重要的爱好上。

## ✨ 功能特性

### 核心能力

- **基于爱好的聊天室：** 创建并加入专门针对你的兴趣和爱好的房间。
- **实时消息：** 由 Supabase Realtime 提供支持的即时通信，实现无缝交互。
- **推送通知：** 通过集成的跨平台通知，随时掌握新消息和动态。
- **房间管理：** 完全控制创建房间并为你的社区自定义设置。
- **用户个人资料：** 个性化的身份标识，以便与志同道合的人建立联系。
- **视频通话：** 发起并加入实时视频通话，与你的社区协作或聚会。
- **文件共享：** 在聊天室中安全地交换文档、项目文件和资源。

### 未来增强

- **活动排期：** 用于在房间社区内组织见面会或定时爱好活动的工具。
- **高级管理：** 为社区负责人提供扩展的角色和权限以管理讨论。
- **兴趣匹配：** 根据你选择的兴趣和资料，智能推荐新房间。

## 📸 屏幕截图

<p align="center">
  <img src="docs/assets/screenshots/rooms.jpeg" width="30%" alt="Rooms Screen" />
  <img src="docs/assets/screenshots/chat.jpeg" width="30%" alt="Chat Screen" />
  <img src="docs/assets/screenshots/live-call.jpeg" width="30%" alt="Live Call" />
  <img src="docs/assets/screenshots/room-settings.jpeg" width="30%" alt="Room Settings" />
  <img src="docs/assets/screenshots/profile.jpeg" width="30%" alt="Profile Screen" />
</p>

## 🚀 技术栈

- **前端：** React Native, Expo, TypeScript, Expo Router
- **后端：** Supabase (PostgreSQL, Auth, Realtime)

## 🛠 安装与配置

1. **安装依赖**

   ```bash
   cd frontend/my-app
   npx expo install
   ```

2. **环境配置**
   确保 `lib/supabase.ts` 已配置你的 Supabase 凭据，或者使用 `.env` 文件（如果已配置）：

   ```env
   EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
   EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
   ```

3. **Firebase 推送通知配置**
   - **google-services.json**: 将你的 Firebase `google-services.json` 文件放置在：
     - `frontend/my-app/google-services.json`（项目根目录）
   - **Firebase 私钥**: 将你的 Firebase 服务账号私钥 (JSON) 上传至 Expo 以实现推送通知：
     ```bash
     npx eas credentials
     ```
     然后选择 "Android" → "Push Notifications: Manage your FCM API key" 并上传你的 Firebase 服务账号密钥。

4. **构建应用**

   ```bash
   npx expo run:android
   ```

5. **运行应用**

   ```bash
   npx expo start
   ```

6. **EAS 构建 (Apk 文件)**
   ```bash
   npx eas build -p android --profile preview
   ```

## 📂 目录结构

- `app/`: Expo Router 页面 (Auth, Tabs 等)
- `lib/`: Supabase 客户端配置
- `components/`: 可复用的 UI 组件

## 注意事项
开发构建需要 Java JDK-17 和 Android Studio。
请将 SDK 添加到环境变量中。
