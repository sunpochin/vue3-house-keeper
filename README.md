# House Keeper Web Dashboard

這是一個基於 Vue 3 + Vite 開發的房產監控儀表板，專為監測舊家房產資訊而設計。

## 核心功能

- **即時狀態監控**：顯示爬蟲服務的運行狀態。
*   **警報歷史清單**：列出所有抓取到的疑似房產物件。
- **目標物件追蹤**：專注監控特定地址與特徵的物件。
*   **Premium UI**：使用玻璃擬態 (Glassmorphism) 與深色模式設計。

## 技術棧

- **前端框架**: Vue 3 (Composition API)
- **建構工具**: Vite
- **樣式**: Vanilla CSS (具備 Glassmorphism 特效)
- **圖標**: Lucide Vue Next
- **API 通訊**: Axios

## 如何運行

1.  **安裝依賴**:
    ```bash
    npm install
    ```

2.  **啟動開發伺服器**:
    ```bash
    npm run dev
    ```

3.  **編譯正式版本**:
    ```bash
    npm run build
    ```

## API 整合

預設連接至 `http://localhost:3000/api/v1`。請確保 `service-house-keeper` 服務已啟動。
