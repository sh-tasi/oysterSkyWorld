## ADDED Requirements

### Requirement: Monorepo 目錄結構存在且清楚
專案根目錄 SHALL 包含 `frontend/` 和 `backend/` 兩個子目錄，各自為獨立的子專案，並有 `.gitignore` 和 `README.md`。

#### Scenario: 目錄結構符合規範
- **WHEN** 開發者 clone 此 repository
- **THEN** 根目錄包含 `frontend/`、`backend/`、`.gitignore`、`README.md`

#### Scenario: 環境變數範本存在
- **WHEN** 開發者第一次設定專案
- **THEN** `frontend/.env.example` 和 `backend/appsettings.json` 存在並包含所有必要的環境變數欄位（值可為空白或預設值）
