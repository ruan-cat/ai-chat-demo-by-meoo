# ai-chat-demo-by-meoo

- 单页 Vue 聊天入口在 [ChatInterface.vue](src/components/ChatInterface.vue)。[requestLLMStream](src/services/ai.ts) 读取 Supabase Edge Function `/functions/v1/ai-chat` 的 SSE 响应并逐块追加文本。
- 消息布局由聊天组件维护，Markdown 和代码块交给 `markstream-vue`。`vue-element-plus-x` 不提供 `ChatBubble`、`Typewriter`、`Message` 这三个具名导出。
- 使用 pnpm，开发、构建和预览命令见 [package.json](package.json)。
